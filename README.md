# Voice Lens — Phase 1

Synchronized bilingual transcript viewer for audio and video files.

## Tech stack

| Layer | Choice |
|-------|--------|
| Framework | Next.js 14 App Router |
| Language | TypeScript strict |
| Styling | Tailwind CSS |
| Database ORM | Drizzle ORM + PostgreSQL |
| Validation | Zod |
| File storage | Local filesystem (`./storage/`) |

---

## Chạy lần đầu (First-time setup)

### 1. Cài Node dependencies

```bash
cd voice-lens
npm install
```

### 2. Cấu hình môi trường

```bash
cp .env.example .env.local
```

Sửa `.env.local`:

```env
DATABASE_URL=postgresql://postgres@localhost:5432/voice_lens
STORAGE_PATH=./storage
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

> Nếu PostgreSQL của bạn có password thì dùng:
> `DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/voice_lens`

---

### 3. Cài và khởi động PostgreSQL

#### Ubuntu / Debian

```bash
# Cài PostgreSQL (nếu chưa có)
sudo apt install -y postgresql postgresql-client-16

# Khởi động service
sudo systemctl start postgresql
sudo systemctl enable postgresql          # tự khởi động khi boot

# Kiểm tra đang chạy
sudo systemctl status postgresql
```

#### macOS (Homebrew)

```bash
brew install postgresql@16
brew services start postgresql@16
```

---

### 4. Tạo database

```bash
# Cách 1 – dùng user postgres (phổ biến nhất trên Ubuntu)
sudo -u postgres createdb voice_lens

# Cách 2 – nếu user hệ thống của bạn đã có quyền postgres
createdb voice_lens

# Cách 3 – qua psql
sudo -u postgres psql -c "CREATE DATABASE voice_lens;"
```

> **Lỗi hay gặp:** `You must install at least one postgresql-client-<version> package`
> → Chạy: `sudo apt install -y postgresql-client-16`

> **Lỗi hay gặp:** `No existing cluster is suitable as a default target`
> → Chạy: `sudo pg_createcluster 16 main --start`

---

### 5. (Tuỳ chọn) Tạo user riêng

Nếu muốn dùng user khác thay vì `postgres`:

```bash
sudo -u postgres psql << 'SQL'
CREATE USER voicelens WITH PASSWORD 'voicelens';
CREATE DATABASE voice_lens OWNER voicelens;
GRANT ALL PRIVILEGES ON DATABASE voice_lens TO voicelens;
SQL
```

Rồi cập nhật `.env.local`:

```env
DATABASE_URL=postgresql://voicelens:voicelens@localhost:5432/voice_lens
```

---

### 6. Chạy migration

```bash
# Cách 1 – raw SQL (nhanh nhất, không cần DB_URL đúng trước)
psql $DATABASE_URL -f src/db/migrations/0000_initial.sql

# Cách 2 – Drizzle push (tự tạo bảng từ schema)
npm run db:push
```

---

### 7. Khởi động dev server

```bash
npm run dev
# → http://localhost:3000
```

---

## Chạy lại sau khi đã setup (Subsequent runs)

```bash
# Đảm bảo PostgreSQL đang chạy
sudo systemctl start postgresql   # Ubuntu
# hoặc: brew services start postgresql@16   # macOS

cd voice-lens
npm run dev
```

---

## Nếu không muốn cài PostgreSQL local

Dùng **[Neon](https://neon.tech)** (free tier, Postgres cloud):

1. Tạo project tại https://neon.tech
2. Copy connection string (dạng `postgresql://user:pass@host/dbname`)
3. Dán vào `.env.local` → `DATABASE_URL=...`
4. Chạy migration: `npm run db:push`
5. Xong, không cần bất kỳ bước nào ở trên

---

## Project structure

```
src/
├── app/
│   ├── page.tsx                   # Landing page
│   ├── upload/page.tsx            # Upload form
│   ├── sessions/page.tsx          # Session list
│   ├── viewer/[id]/page.tsx       # Synchronized viewer
│   └── api/
│       ├── upload/route.ts        # POST multipart upload
│       └── assets/[...key]/       # Serve stored files
├── components/
│   ├── upload/
│   │   ├── FileDropzone.tsx       # Drag-and-drop file input
│   │   └── UploadForm.tsx         # Full upload form with validation
│   └── viewer/
│       ├── ViewerClient.tsx       # Root client component
│       ├── MediaPlayer.tsx        # <video> / <audio> wrapper
│       ├── TranscriptPanel.tsx    # Scrollable bubble list
│       ├── TranscriptBubble.tsx   # Single segment bubble
│       ├── SpeakerLegend.tsx      # Colour-coded speaker pills
│       └── ViewerControls.tsx     # Display / content mode toggles
├── db/
│   ├── schema.ts                  # Drizzle table definitions
│   ├── index.ts                   # DB client singleton (lazy init)
│   ├── queries.ts                 # Server-side query functions
│   └── migrations/
│       └── 0000_initial.sql       # Raw SQL migration
├── hooks/
│   ├── useMediaSync.ts            # Media time → React state (throttled)
│   └── useTranscriptScroll.ts     # Smart auto-scroll
└── lib/
    ├── srt-parser.ts              # parseSrt() + mergeSrtEntries()
    ├── speaker-detector.ts        # Speaker prefix detection (5 patterns)
    ├── color-tokens.ts            # Stable 10-colour speaker palette
    ├── storage.ts                 # Local file I/O
    ├── validations.ts             # Zod schemas + MIME helpers
    └── utils.ts                   # cn(), formatTime(), formatDuration()
```

---

## Routes

| Route | Mô tả |
|-------|-------|
| `/` | Landing page |
| `/upload` | Upload media + 2 file SRT |
| `/sessions` | Danh sách sessions |
| `/viewer/[id]` | Viewer đồng bộ transcript |
| `POST /api/upload` | Endpoint nhận file upload |
| `GET /api/assets/[...key]` | Phục vụ media / subtitle đã lưu |

---

## SRT speaker format được hỗ trợ

| Pattern | Ví dụ |
|---------|-------|
| `SPEAKER_XX:` | `SPEAKER_00: Hello` |
| `Speaker N:` | `Speaker 1: Hello` |
| `[Speaker N]` | `[Speaker 2] Hello` |
| `Người nói N:` | `Người nói 1: Xin chào` |
| ALL_CAPS role | `HOST: Welcome` |
| Không có prefix | → gán "Unknown Speaker" |

---

## Tính năng Viewer

### Chế độ hiển thị (Display mode)
- **Full** – hiện toàn bộ transcript; bubble hiện tại được highlight
- **Rolling** – bubble xuất hiện dần theo tiến độ phát

### Chế độ nội dung (Content mode)
- **Original** – chỉ ngôn ngữ gốc
- **Translation** – chỉ tiếng Việt
- **Bilingual** – song ngữ, bản dịch in nghiêng

### Tương tác
- Click bubble → seek media tới timestamp đó
- Highlight bubble theo `currentTime` (binary search O(log n))
- Auto-scroll tạm dừng 2 giây sau khi người dùng scroll thủ công
- Màu speaker ổn định (lưu trong DB, không random khi reload)

---

## npm scripts

```bash
npm run dev          # Dev server
npm run build        # Production build
npm run type-check   # TypeScript check
npm run lint         # ESLint
npm run db:push      # Sync schema → DB (dev)
npm run db:generate  # Tạo migration files từ schema
npm run db:studio    # Mở Drizzle Studio (GUI xem DB)
```

---

## Manual test checklist

### Upload flow
- [ ] Upload MP4 + 2 file SRT hợp lệ → redirect sang viewer
- [ ] Bỏ trống title → hiện lỗi inline
- [ ] Upload file không phải .srt → hiện "Must be a .srt file"
- [ ] Drag-and-drop file vào dropzone
- [ ] Xoá file đã chọn bằng nút ✕ rồi chọn lại
- [ ] Upload 2 SRT có số segment khác nhau → hiện warning, không crash
- [ ] Upload SRT không có speaker prefix → bubble hiện "Unknown Speaker"

### Sessions page
- [ ] Liệt kê session theo thứ tự mới nhất trước
- [ ] Hiện title, media type, duration, số speakers, số segments
- [ ] Nút "Open" mở đúng viewer
- [ ] Empty state khi chưa có session nào

### Viewer – layout
- [ ] Video: player hiện với controls
- [ ] Audio: audio player hiện với controls
- [ ] Speaker legend hiện đủ màu
- [ ] Nút back arrow quay về /sessions

### Viewer – sync
- [ ] Play → bubble highlight theo thời gian thực
- [ ] Bubble highlight tự scroll vào vùng nhìn thấy
- [ ] Click bubble → media seek tới timestamp
- [ ] Kéo thanh seek của player → bubble highlight cập nhật
- [ ] Scroll tay → auto-scroll tạm dừng 2 giây

### Viewer – display modes
- [ ] Full: tất cả bubble hiện, active được highlight
- [ ] Rolling: chỉ bubble đã qua + hiện tại hiện, cập nhật khi play
- [ ] Chuyển mode trong khi đang play → không duplicate bubble

### Viewer – content modes
- [ ] Original: chỉ hiện văn bản gốc
- [ ] Translation: chỉ hiện tiếng Việt
- [ ] Bilingual: cả hai, bản dịch in nghiêng
- [ ] Segment không có bản dịch → hiện "No translation available"

### Speaker colours
- [ ] Reload viewer → speaker vẫn cùng màu
- [ ] Upload session mới → SPEAKER_00 luôn nhận màu blue

---

## Mở rộng lên Phase 2 & 3

- **Phase 2 (AI batch)** – Thêm bảng `transcription_jobs`; worker gọi Whisper / pyannote rồi insert vào `transcript_segments`. Viewer và parser hoàn toàn tách biệt với nguồn dữ liệu.
- **Phase 3 (Realtime)** – Thay `useMediaSync` bằng WebSocket. `TranscriptPanel` đã nhận `currentTimeMs` qua prop nên không cần refactor viewer.
# voice-lens
# voice-lens
