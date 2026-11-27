# CBT Enterprise — Versi 100% Cloudflare (Pages + Functions + D1)

Paket ini berjalan **100% di Cloudflare** menggunakan **Cloudflare Pages** (hosting HTML/JS) + **Cloudflare Pages Functions** (`functions/api/rpc.js`) + **Cloudflare D1** (database SQLite serverless).
**Tidak memakai Firebase** dan **tidak memakai Google Apps Script / Spreadsheet**.

## Isi File Hasil Ekstrak ZIP
- `index.html` — Portal Ujian Siswa (Chrome Auto CBT Lockdown)
- `Admin.html` — Dashboard Admin CBT (Kelola Soal, Peserta, Jadwal, Kartu, Hasil & Rekap)
- `Proktor.html` — Portal Pengawas / Proktor
- `cf-bridge.js` — Penghubung frontend ke API Cloudflare Pages Functions (`/api/rpc`)
- `functions/api/rpc.js` — Backend RPC serverless Cloudflare Pages Functions + Cloudflare D1
- `functions/api/health.js` — Endpoint cek koneksi database D1 (`/api/health`)
- `schema.sql` — Skema tabel SQLite Cloudflare D1 (otomatis dibuat saat pertama kali diakses, atau bisa dijalankan manual)
- `wrangler.toml` — Konfigurasi Cloudflare Pages & binding D1 `DB`

## Cara Upload ke GitHub & Hubungkan ke Cloudflare Pages
1. **Ekstrak** file `CBT-Cloudflare-D1.zip`.
2. **Upload semua isi folder hasil ekstrak** (termasuk folder `functions/`, `index.html`, `Admin.html`, `Proktor.html`, `cf-bridge.js`, `schema.sql`, `wrangler.toml`) ke repository GitHub baru (misal: `cbt-cloudflare`).
3. **Buat Database Cloudflare D1** di `dash.cloudflare.com`:
   - Masuk menu **Storage & Databases → D1 SQL Database → Create**.
   - Beri nama misalnya `cbt-db` lalu klik **Create**.
4. **Hubungkan GitHub ke Cloudflare Pages**:
   - Masuk menu **Workers & Pages → Create → Pages → Connect to Git**.
   - Pilih repository `cbt-cloudflare`.
   - Pengaturan Build:
     - **Framework preset**: `None`
     - **Build command**: *(kosongkan)*
     - **Build output directory**: `/`
   - Klik **Save and Deploy**.
5. **Sambungkan Binding D1 `DB` ke Pages**:
   - Buka project Pages Anda → **Settings → Bindings** (atau **Settings → Functions → D1 database bindings**).
   - Klik **Add** → pilih **D1 database**:
     - **Variable name**: `DB` *(wajib huruf besar `DB`)*
     - **D1 database**: pilih `cbt-db`
   - (Opsional disarankan) Tambahkan juga Environment Variable **Secret** bernama `ADMIN_PASSCODE` untuk mengunci passcode Admin dari dashboard Cloudflare. Jika tidak diisi di dashboard, saat pertama kali membuka `Admin.html` akan muncul form pengaturan **Passcode Admin Pertama Kali** langsung ke D1.
   - Buka tab **Deployments → Retry deployment** agar binding `DB` aktif.
6. **Selesai!**
   - Halaman Siswa: `https://nama-project.pages.dev/`
   - Halaman Admin: `https://nama-project.pages.dev/Admin.html`
   - Halaman Proktor: `https://nama-project.pages.dev/Proktor.html` *(login bawaan awal: username `proktor1`, password `123456` — ubah segera di Panel Admin)*.
