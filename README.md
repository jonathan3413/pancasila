# Pancasila Digital

Platform belajar Pancasila: sejarah perumusan, materi, tokoh, kuis (306 soal), komentar global, dan Admin Dashboard.
Frontend statis (HTML/CSS/JS) untuk **GitHub Pages**, backend **Supabase** (Database, Auth, RLS, Realtime).

- Repository: https://github.com/jonathan3413/website-pancasila
- Website: https://jonathan3413.github.io/website-pancasila/

## Teknologi
HTML5, CSS3, JavaScript ES6+, Supabase JS Client (CDN, versi dipatok 2.45.4), Supabase Auth + RLS + Realtime, Node.js/npm (hanya untuk pengembangan lokal, validasi, dan skrip admin awal). Tidak ada server Express yang wajib berjalan.

## Struktur folder
```
index.html sejarah.html materi.html tokoh.html kuis.html   halaman publik
admin/        login, dashboard, komentar, materi, sejarah, tokoh, bank soal, statistik, pengaturan
css/          style, responsive, dan css per halaman, admin.css
js/           config.js (URL + publishable key), supabase.js, main.js, comments.js, quiz.js, questions.js, ...
js/admin/     auth.js (login, guard, layout), crud.js, dan skrip tiap halaman admin
data/         events/materials/figures/questions .json  (konten bawaan + cadangan bila Supabase belum aktif)
supabase/     schema.sql, seed.sql (dibuat otomatis), functions/bootstrap-admin (opsional)
scripts/      build.js (validasi + buat seed.sql), create-admin.js (buat akun admin awal)
```

## Menjalankan secara lokal
```bash
npm install          # hanya dibutuhkan untuk create-admin
npm test             # validasi soal, tautan, dan pemindaian rahasia
npm run build        # validasi + buat ulang supabase/seed.sql dari data/*.json
npm start            # server statis di http://localhost:8080
```
Tanpa Supabase, semua halaman konten dan kuis tetap berjalan memakai `data/*.json`. Komentar dan admin membutuhkan Supabase.

## Mengatur Supabase (sekali saja)
1. Buka Supabase Dashboard proyek `uqkmofjyzosqaogydvos`.
2. **Project Settings > API Keys**: salin **Publishable key** (`sb_publishable_...`) dan tempel ke `SUPABASE_KEY` di `js/config.js`. Key ini aman berada di frontend.
3. **Authentication > Sign In / Providers > Email**: matikan **Allow new users to sign up** supaya tidak ada pendaftaran publik.
4. **SQL Editor**: jalankan seluruh isi `supabase/schema.sql`, lalu `supabase/seed.sql` (mengisi materi, peristiwa, tokoh, dan 306 soal). Keduanya aman dijalankan ulang.
5. **Database > Replication**: pastikan tabel `comments` ada di publikasi `supabase_realtime` (schema.sql sudah mencoba menambahkannya) agar komentar muncul tanpa reload.

## Membuat akun admin awal (aman)
Supabase Auth memakai email, bukan username. Aplikasi memetakan username `jonathansiregar` ke email `jonathansiregar@admin.pancasila-digital.test` (domain bisa diubah di `js/config.js` dan `.env`, keduanya harus sama). Password tidak pernah ada di kode frontend dan ditangani Supabase Auth (di-hash).

Akun dibuat dari komputer Anda memakai Secret key yang **tidak pernah masuk repository**:
```bash
cp .env.example .env      # lalu isi SUPABASE_SERVICE_ROLE_KEY dengan Secret key dari dashboard
npm install
npm run create-admin
```
Skrip membuat pengguna, memberi role `admin` di tabel `profiles`, dan menandainya **wajib ganti password**. Login di `/admin/login.html` dengan username `jonathansiregar` dan password sementara `admin123`; Anda langsung diarahkan ke Pengaturan dan tidak dapat memakai menu lain sebelum password diganti (min. 10 karakter, huruf + angka). Setelah itu hapus `.env` atau simpan dengan aman.

Alternatif: deploy Edge Function `supabase/functions/bootstrap-admin` (`supabase functions deploy bootstrap-admin`, set secret `BOOTSTRAP_TOKEN`) lalu panggil dengan header `x-bootstrap-token`. Fungsi hanya berjalan bila belum ada admin.

## Keamanan
- Role admin disimpan di `profiles.role`; pengguna biasa tidak punya hak INSERT/UPDATE pada tabel itu, sehingga tidak bisa menaikkan role. Pemeriksaan di JavaScript hanya untuk kenyamanan; yang menegakkan keamanan adalah RLS dan fungsi `is_admin()`.
- `comments`: publik boleh SELECT dan INSERT (dengan validasi panjang di database), tidak boleh UPDATE/DELETE. Hanya admin yang dapat DELETE, dan record benar-benar terhapus.
- Anti-spam: jeda 30 detik dan maksimal 5 komentar/jam di browser, honeypot, serta batas 5 komentar/nama/menit dan penolakan duplikat di database. Ini perlindungan sederhana, bukan pengganti CAPTCHA.
- Semua teks pengguna ditampilkan lewat escaping HTML (anti-XSS).
- Aktivitas admin (login, hapus komentar, ubah materi/sejarah/tokoh/soal, impor, ganti password) dicatat di `admin_activity_logs` oleh trigger database, dan tabel log tidak bisa ditulis lewat API.
- Jangan pernah meletakkan Secret/service key di frontend, repository, atau ZIP. `.env` sudah masuk `.gitignore`.

## Mengelola konten
- **Komentar**: Admin > Komentar. Cari, filter tanggal, hapus satu atau banyak (dengan konfirmasi).
- **Materi, Sejarah, Tokoh**: tambah, edit, hapus, atur urutan dan status terbit; tampil di halaman publik.
- **Bank soal**: tambah/edit/hapus, aktif/nonaktif, pratinjau, ekspor JSON, impor JSON. Format impor: array objek `{code?, category, difficulty (mudah|sedang|sulit), question, options[4], correct_index 0-3, explanation}`. Impor dibatalkan bila ada soal tidak valid atau duplikat.
- Foto tokoh: kolom URL foto opsional; bila kosong dipakai ilustrasi inisial.

## Deploy ke GitHub Pages
```bash
git init && git add . && git commit -m "Pancasila Digital"
git branch -M main
git remote add origin https://github.com/jonathan3413/website-pancasila.git
git push -u origin main
```
Di GitHub: **Settings > Pages > Source: Deploy from a branch > main / (root)**. Semua path relatif, jadi berjalan di subdirektori `/website-pancasila/`. Admin: `.../website-pancasila/admin/login.html`.

## Catatan jujur
- Pengujian yang dilakukan: validasi data dan tautan (`npm test`), uji perilaku halaman dan kuis di jsdom, uji `schema.sql` + RLS di PostgreSQL (PGlite) dengan stub skema `auth`, serta uji alur admin/komentar dengan klien Supabase tiruan. **Belum diuji** di browser sungguhan, di proyek Supabase Anda yang live, maupun di GitHub Pages; lakukan pengecekan manual setelah deploy (login admin, kirim dan hapus komentar, Realtime).
- Jawaban benar kuis dikirim ke browser (cukup untuk kuis belajar, bukan ujian berstakes tinggi).
- "Pengunjung" dihitung dari sesi browser unik, jadi berupa perkiraan.
- Domain email admin `.test` bisa ditolak validator tertentu; bila terjadi ganti dengan domain lain yang valid di `js/config.js` dan `.env`.
- Isi sejarah disusun dengan hati-hati dari pengetahuan umum; verifikasi ulang dengan buku teks resmi sebelum dipakai untuk keperluan akademik. Beberapa detail (mis. jumlah suara bentuk negara) sengaja tidak dicantumkan karena sumber berbeda-beda.
