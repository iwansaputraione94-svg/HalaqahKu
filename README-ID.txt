HALAQAHKU — Paket PWA
======================

Paket ini membuat pintasan aplikasi HalaqahKu dapat dipasang dari browser
di Android, iPhone, Windows, dan macOS. Tampilan aplikasi yang sudah ada
tetap dijalankan dari Google Apps Script; Google Sheets tetap menjadi database.

LANGKAH 1 — Siapkan URL aplikasi
1. Buka proyek Google Apps Script yang terhubung ke Google Spreadsheet.
2. Pastikan file HTML utama bernama Index dan kode server yang Anda kirim
   sudah ada di proyek.
3. Klik Deploy > New deployment > Web app.
4. Pilih pengaturan akses yang sesuai kebutuhan Anda, lalu deploy.
5. Salin URL Web App yang berakhiran /exec.

LANGKAH 2 — Masukkan URL
1. Buka file config.js.
2. Ganti TEMPEL_URL_WEB_APP_DI_SINI dengan URL /exec hasil deployment.
3. Simpan.

LANGKAH 3 — Hosting PWA dengan HTTPS
Unggah SELURUH isi folder ini ke hosting statis yang mendukung HTTPS,
misalnya GitHub Pages, Cloudflare Pages, atau Netlify.
Jangan hanya mengunggah index.html; file manifest, sw.js, config.js,
dan folder icons juga harus ikut diunggah.

LANGKAH 4 — Pasang di perangkat
- Android: buka alamat PWA di Chrome > menu ⋮ > Install app / Tambahkan ke layar utama.
- iPhone/iPad: buka alamat PWA di Safari > Bagikan > Tambahkan ke Layar Utama.
- Windows/macOS: buka alamat PWA di Chrome atau Edge > ikon Install di bilah alamat
  (atau menu browser > Install HalaqahKu).

CATATAN PENTING
- Paket ini adalah PWA shell yang membungkus web app Apps Script di dalam iframe.
  Karena kode asli menggunakan google.script.run, cara ini mempertahankan
  koneksi ke backend Apps Script tanpa menulis ulang seluruh fungsi.
- Aplikasi dan data tetap memerlukan internet. Service worker hanya menyimpan
  file shell PWA; ia TIDAK menyimpan atau menyinkronkan data setoran secara offline.
- URL deployment Apps Script harus dapat dibuka oleh akun/perangkat pengguna.
  Pengaturan akses deployment menentukan siapa yang bisa masuk.
- Untuk penggunaan lintas akun/perangkat, uji login, simpan/hapus setoran,
  riwayat, logo, dan laporan WhatsApp setelah hosting.
- Jika iframe menolak dimuat karena pengaturan deployment/akun Google,
  kirimkan pesan error yang muncul; konfigurasi akses perlu diperiksa.
