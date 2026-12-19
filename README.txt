LINKVIRAL — BLUE DARK EDITION
Starter website untuk Cloudflare Pages + Cloudflare D1
Disiapkan agar file dapat diunggah dari HP Android.

APA YANG SUDAH ADA
- Tampilan responsif biru gelap untuk Android.
- Daftar dan login dengan kata sandi yang di-hash PBKDF2.
- Sesi login disimpan sebagai token acak yang di-hash di database; cookie HttpOnly, Secure, SameSite=Lax.
- Buat shortlink tujuan HTTP/HTTPS.
- Halaman perantara sebelum pengunjung melanjutkan ke tujuan.
- Statistik jumlah link dan klik.
- Saldo hanya dari earnings berstatus approved.
- Form permintaan penarikan (belum membayar otomatis).
- Panel laporan admin.

PENTING: INI STARTER / PROTOTIPE, BUKAN SISTEM MONETISASI SIAP PRODUKSI.
Belum ada jaringan iklan yang terhubung, pendapatan nyata, pembayaran otomatis, verifikasi email, reset password, rate limiting, CAPTCHA, deteksi bot/fraud, audit keamanan, atau mekanisme impor laporan iklan. Slot iklan hanya placeholder. Klik bukan otomatis uang. Jangan gunakan untuk mengumpulkan uang atau data sensitif sebelum audit keamanan dan pengujian.

CARA ONLINE DARI ANDROID (SUBDOMAIN GRATIS PAGES.DEV)
A. Siapkan GitHub
1. Buka Chrome dan masuk ke https://github.com/ . Jika belum punya akun, daftar dan verifikasi email.
2. Di GitHub tekan tombol + lalu New repository.
3. Nama repository: linkviral. Pilih Public atau Private, lalu Create repository.
4. Buka repository > Add file > Upload files.
5. Ekstrak ZIP ini di HP menggunakan Files / ZArchiver.
6. Unggah ISI folder LINKVIRAL_FULL (folder functions, folder public, schema.sql, wrangler.toml, README.txt) ke root repository. Jangan unggah folder pembungkus LINKVIRAL_FULL sebagai satu folder bersarang.
7. Tekan Commit changes.

B. Buat website Cloudflare Pages
1. Buka https://dash.cloudflare.com/ dan masuk/daftar.
2. Pilih Workers & Pages > Create application > Pages > Connect to Git.
3. Hubungkan GitHub dan pilih repository linkviral.
4. Framework preset: None. Build command: kosongkan. Build output directory: public.
5. Tekan Save and Deploy.
6. Cloudflare akan memberi alamat gratis seperti https://NAMA-PROJECT.pages.dev .

C. Buat database D1
1. Di Cloudflare dashboard buka Storage & Databases > D1 SQL Database (nama menu bisa sedikit berbeda).
2. Create database dengan nama linkviral-db.
3. Buka database > Console.
4. Salin seluruh isi file schema.sql dan jalankan di Console.
5. Buka Workers & Pages > project linkviral > Settings > Functions > D1 database bindings.
6. Add binding: Variable name harus DB, pilih database linkviral-db.
7. Save lalu lakukan Deployments > Retry deployment / redeploy.
8. Buka alamat pages.dev dan coba daftar menggunakan email sendiri.

D. Jadikan akun sendiri sebagai admin (opsional)
Setelah akun berhasil didaftarkan:
1. Buka D1 > linkviral-db > Console.
2. Jalankan query berikut, ganti email dengan email akunmu:
UPDATE users SET role='admin' WHERE email='emailkamu@gmail.com';
3. Keluar lalu masuk lagi. Menu Admin akan dapat digunakan.
Jangan jadikan orang lain admin.

CATATAN PENTING UNTUK SUBDOMAIN
Subdomain pages.dev gratis disediakan Cloudflare setelah project berhasil dideploy. Nama subdomain mengikuti nama project dan ketersediaannya.

MONETISASI & PEMBAYARAN
- Belum ada iklan aktif di paket ini. Jangan tempel kode iklan sembarangan.
- Daftar hanya ke jaringan iklan yang secara jelas mengizinkan situs shortlink/halaman perantara. Banyak jaringan melarang halaman tipis, traffic insentif, atau pengalihan yang menyesatkan.
- Pasang tag iklan resmi hanya setelah situs ditinjau dan disetujui.
- Jangan mengklik iklan sendiri, membeli klik palsu, atau memaksa pengunjung mengklik iklan.
- Saldo hanya boleh ditambah dari laporan pendapatan resmi yang diverifikasi; jangan berdasarkan klik mentah.
- Permintaan penarikan hanya tercatat di database; admin belum dapat memproses pembayaran dari website ini.
- Jika pemilik masih di bawah 18 tahun, minta orang tua/wali membantu urusan akun iklan, pembayaran, dan persetujuan sesuai ketentuan layanan. Jangan memalsukan umur atau identitas.

KEAMANAN SEBELUM DIPAKAI PUBLIK
Minta developer melakukan audit dan menambahkan verifikasi email, reset password, rate limiting, CAPTCHA, proteksi abuse/bot, validasi domain tujuan, log audit, kebijakan privasi, syarat layanan, moderasi link, dan proses pembayaran yang sesuai hukum. Jangan meminta PIN, OTP, atau password rekening.
