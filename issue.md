# Project Initiative: Vibe Coding Project

## Objective

Membangun sebuah aplikasi web (Vibe Coding Project) dari nol menggunakan arsitektur yang rapi dan terstruktur. Dokumen ini berisi instruksi high-level yang harus diimplementasikan secara bertahap oleh developer/model agent.

## Technology Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MySQL
- **Template Engine:** EJS
- **CSS Framework:** Tailwind CSS

---

## High-Level Implementation Plan

### Phase 1: Project Setup & Scaffolding

- [ ] Inisialisasi project Node.js (`package.json`).
- [ ] Install dependencies utama (`express`, `ejs`, driver `mysql2` atau sejenisnya) dan dev dependencies (Tailwind CLI, Nodemon).
- [ ] Siapkan struktur folder (misal: memisahkan direktori untuk `routes`, `controllers`, `models`, `views`, dan file statis `public`).
- [ ] Siapkan npm scripts untuk environment development (menjalankan server dan build CSS file dari Tailwind).

### Phase 2: Database Configuration

- [ ] Siapkan database MySQL dan rancang skema tabel dasar (jika ada).
- [ ] Buat modul koneksi database di dalam node.js (sangat disarankan menggunakan sistem *Connection Pool*).
- [ ] Amankan kredensial database menggunakan environment variables (`.env`).

### Phase 3: Backend Setup (Express.js)

- [ ] Buat entry point server (misal: `server.js` atau `app.js`).
- [ ] Pasang middleware esensial (seperti body parser untuk form data/JSON, static file handler untuk folder `public`).
- [ ] Konfigurasi EJS sebagai view engine default untuk merender template.
- [ ] Buat routing dasar untuk memvalidasi bahwa server berjalan dengan lancar.

### Phase 4: Frontend Setup (EJS + TailwindCSS)

- [ ] Inisialisasi dan konfigurasi Tailwind CSS (`tailwind.config.js`). Set alur build dari input CSS file ke `public/css/style.css`.
- [ ] Susun kerangka template HTML (layouting EJS) yang dapat digunakan berulang (seperti *header*, *footer*, *navigation*).
- [ ] Buat halaman antarmuka (UI) menggunakan styling Tailwind CSS yang responsive dan modern.

### Phase 5: Integration & Data Flow

- [ ] Hubungkan proses routing Express, Controller logic, dan Model (query ke MySQL).
- [ ] Lakukan *binding* / lempar data interaktif dari Controller langsung ke tampilan muka (file `.ejs`).
- [ ] Terapkan fungsionalitas CRUD secara bertahap jika diperlukan, pastikan tiap interaksi menangani error (*error handling*) dengan semestinya.

## Guidelines for Implementer
- Lakukan implementasi fase per fase. Jangan lompat-lompat sebelum fase sebelumnya stabil.
- Prioritaskan *Clean Code*: pisahkan antara logika bisnis, query database, dan rute server.
- Pastikan tidak ada kredensial hardcode; selalu gunakan variabel lingkungan (*env vars*).
