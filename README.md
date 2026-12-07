# iLab — Sistem Informasi Laboratorium Universitas Gunadarma

Aplikasi chatbot berbasis AI dan manajemen tiket untuk membantu mahasiswa Universitas Gunadarma mengakses informasi serta layanan laboratorium (iLab). Mahasiswa dapat berkonsultasi melalui antarmuka chat, membuat tiket pengaduan dengan lampiran gambar atau PDF KRS, serta mengecek status tiket secara mandiri, sementara admin dapat mengelola tiket dan knowledge base melalui dashboard khusus.

## Fitur Utama

### Untuk Mahasiswa (`/`)
- **Chat AI Asisten iLab** — Percakapan berbahasa Indonesia natural dengan riwayat chat tersimpan berdasarkan NPM (8 digit) dan dapat dihapus kapan saja.
- **Pembuatan Tiket Otomatis** — AI mengumpulkan dan memvalidasi data yang dibutuhkan sebelum membuat tiket berkode unik (`TKT-xxx`) untuk 5 kategori:
  - `Registrasi Praktikum`
  - `Pendaftaran Pengulangan Praktikum`
  - `Komplain Nilai`
  - `Kendala Akun`
  - `Lainnya`
- **Lampiran File (maks. 10 MB)** — Mendukung upload **PDF KRS** (wajib untuk pengulangan praktikum; isi PDF diekstrak dan diverifikasi oleh AI terhadap Nama, NPM, dan mata kuliah sebelum disimpan ke Supabase Storage) serta **Gambar** (JPG, PNG, WEBP) untuk membantu menjelaskan kendala.
- **Cek Status & Riwayat Tiket** — Cek progres tiket berdasarkan nomor tiket (`TKT-xxx`) atau NPM langsung melalui chat.
- **Informasi Layanan iLab** — Menjawab pertanyaan faktual seputar prosedur, jadwal, dan aturan laboratorium langsung dari knowledge base yang dikelola admin.

### Untuk Admin (`/admin/login` & `/admin/dashboard`)
- **Autentikasi Admin** — Login aman menggunakan Supabase Auth (JWT) dengan proteksi route dan auto-redirect jika sesi habis.
- **Manajemen Tiket** — Ringkasan statistik status (`Menunggu`, `Diproses`, `Selesai`, `Ditolak`), auto-refresh setiap 30 detik, pencarian (Nama, NPM, kode tiket), dan filter berdasarkan status.
- **Tindak Lanjut Tiket** — Ubah status tiket, tambahkan catatan untuk mahasiswa, hapus tiket (beserta file KRS di storage), dan lihat lampiran KRS melalui signed URL (berlaku 5 menit).
- **Manajemen Knowledge Base** — Tambah, edit, dan hapus topik informasi iLab yang langsung dibaca oleh AI pada setiap percakapan.

## Teknologi

| Layer | Stack |
|-------|-------|
| Frontend | React 18, Vite 5, Tailwind CSS 3, Axios, React Router v6 |
| Backend | Node.js (>=20), Express.js, Groq SDK, Supabase JS, `pdf-parse` |
| AI | Groq API dengan Function Calling (dual-model: Reasoning & Vision) |
| Database | Supabase (PostgreSQL: `tickets`, `chat_sessions`, `knowledge_base`) |
| Storage | Supabase Storage (bucket `KRS-File`) |
| Auth | Supabase Auth + JWT |
| Deployment | Railway & Vercel |

## Arsitektur

- **Dual-Model AI**:
  - **Model Reasoning (`MODEL_REASONING`)** — Menangani percakapan, verifikasi data, dan pemanggilan tool (`buat_tiket`, `cek_status`) dengan dukungan chained tool calling.
  - **Model Vision (`MODEL_VISION`)** — Mendeskripsikan gambar yang dilampirkan mahasiswa agar dapat dipahami oleh model reasoning.
- **Context-Augmented Generation (CAG)** — Seluruh isi tabel `knowledge_base` beserta waktu saat ini (WIB) diinjeksi ke system prompt pada setiap request, sehingga jawaban AI selalu mengikuti pembaruan terbaru dari admin tanpa perlu training ulang.
- **Function Calling** — Saat mahasiswa membuat tiket atau mengecek status, AI memanggil tool backend yang terhubung langsung ke Supabase.

## Struktur Proyek

```text
.
├── backend/
│   ├── src/
│   │   ├── index.js                  # Entry point Express & konfigurasi CORS
│   │   ├── lib/
│   │   │   ├── groq.js               # Inisialisasi client Groq SDK
│   │   │   ├── supabase.js           # Inisialisasi client Supabase
│   │   │   └── fileUpload.js         # Ekstraksi PDF, analisis Vision, & upload KRS
│   │   ├── middleware/
│   │   │   └── authMiddleware.js     # Validasi JWT admin
│   │   ├── prompts/
│   │   │   └── systemPrompt.js       # Aturan perilaku & alur percakapan AI
│   │   ├── routes/
│   │   │   ├── auth.js               # POST /auth/login
│   │   │   ├── chat.js               # POST /chat
│   │   │   ├── history.js            # GET & DELETE /history/:npm
│   │   │   ├── knowledge-base.js     # CRUD /knowledge-base
│   │   │   └── tickets.js            # Manajemen /tickets & signed URL KRS
│   │   └── tools/
│   │       ├── index.js              # Definisi schema Function Calling
│   │       ├── buatTiket.js          # Validasi & pembuatan tiket baru
│   │       └── cekStatus.js          # Cek status tiket by ID/NPM
│   ├── .env.example
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── App.jsx                   # Routing (/, /admin/login, /admin/dashboard)
│   │   ├── pages/                    # Chat, AdminLogin, AdminDashboard
│   │   ├── components/               # ChatBubble, NpmPopup, WelcomeScreen, TicketCard, dll.
│   │   └── lib/                      # Konfigurasi Axios (api.js) & helper status tiket
│   ├── railway.json
│   ├── vercel.json
│   └── package.json
└── railway.json
```

## Ringkasan Endpoint API

| Endpoint | Method | Akses | Keterangan |
|----------|--------|-------|------------|
| `/chat` | `POST` | Publik | Kirim pesan chat (beserta NPM & lampiran opsional) ke AI |
| `/history/:npm` | `GET`, `DELETE` | Publik | Ambil atau hapus riwayat chat berdasarkan NPM |
| `/auth/login` | `POST` | Publik | Login admin menggunakan email & password |
| `/tickets` | `GET` | Admin | Ambil seluruh daftar tiket |
| `/tickets/:id` | `PATCH`, `DELETE` | Admin | Update status/catatan admin atau hapus tiket |
| `/tickets/:id/krs` | `GET` | Admin | Generate signed URL file KRS (berlaku 5 menit) |
| `/knowledge-base` | `GET` | Publik | Ambil seluruh topik knowledge base |
| `/knowledge-base` | `POST` | Admin | Tambah atau upsert topik knowledge base |
| `/knowledge-base/:id` | `PUT`, `DELETE` | Admin | Edit atau hapus topik knowledge base |

## Cara Menjalankan Secara Lokal

### Prasyarat
- **Node.js** versi `>= 20`
- Akun **Groq** (API Key)
- Proyek **Supabase** dengan tabel `tickets`, `chat_sessions`, `knowledge_base`, serta Storage bucket `KRS-File`

### 1. Setup Backend
```bash
cd backend
npm install
```

Salin `.env.example` menjadi `.env` lalu lengkapi variabel berikut:
```env
GROQ_API_KEY=your_groq_api_key
MODEL_REASONING=nama_model_reasoning_groq
MODEL_VISION=nama_model_vision_groq
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_KEY=your_supabase_service_role_key
PORT=3000
```

Jalankan server backend:
```bash
npm run dev
```
Backend akan berjalan di `http://localhost:3000`.

### 2. Setup Frontend
```bash
cd frontend
npm install
```

*(Opsional)* Buat file `frontend/.env` jika backend berjalan di URL selain `http://localhost:3000`:
```env
VITE_API_URL=http://localhost:3000
```

Jalankan aplikasi frontend:
```bash
npm run dev
```
Frontend akan berjalan di `http://localhost:5173`.
