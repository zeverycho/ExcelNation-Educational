## Pembaruan 31 Desember 2026 (versi pilihan: pembahasan, rumus, jeda, kalender)

- PDF & Word (Kartu Soal dan naskah): pangkat, pecahan, akar, dan rumus kimia kini tercetak rapi (di Word, pecahan tampil pembilang atas / penyebut bawah).
Ganti di repositori: `ExcelNation-CBT-Edu.html`, `server.js`, `sw.js`, lalu deploy ulang. Volume `/data` jangan dihapus.
Aplikasi baru: ikuti bagian "Error docker VOLUME" di bawah untuk membuat Volume, set `DATA_DIR=/data`, `TRUST_PROXY=1`, dan `TEACHER_CODE` (kode guru rahasia).

## Pembaruan 29 Desember 2026 (intro GIF, karakter level, Kalender Akademik)

Ganti di repositori: `ExcelNation-CBT-Edu.html`, `server.js`, `sw.js`, lalu deploy ulang. Ketiganya wajib diganti bersama. Volume data jangan dihapus.

## Pembaruan 29 Desember 2026 (laporan GO-UTBK & intro baru)

Ganti di repositori: `ExcelNation-CBT-Edu.html`, `server.js`, `sw.js`, lalu deploy ulang. Volume data jangan dihapus.
Untuk hasil lama: buka GO-UTBK, tekan "Hitung ulang skor IRT", lalu "Perbarui publikasi".

# Pembaruan 29 Desember (wajib unggah 3 berkas)

Unggah **ExcelNation-CBT-Edu.html**, **server.js**, dan **sw.js**, lalu tunggu Railway selesai deploy.

Sesudah itu, untuk try out GO-UTBK lama: buka *GO-UTBK → Skor & Laporan*, tekan **Hitung ulang skor IRT**, lalu **Perbarui publikasi**.

---

## Pembaruan Quizzie & Aksara (28 Desember)

Unggah ulang TIGA berkas ke GitHub/Railway: `ExcelNation-CBT-Edu.html`, `server.js`, dan `sw.js`.
Tanpa `server.js` yang baru, kuis live tidak bisa berjalan.

Cara memakai Quizzie:
1. Guru: menu Quizzie > Kuis baru (atau Salin kuis contoh) > Susun soal > Mulai sesi live.
2. Siswa: buka alamat server > menu Quizzie > Masuk ke sesi > Gabung.
3. Sesi live disimpan di memori server. Bila server dimulai ulang, mulai sesi baru (soal tetap tersimpan).
4. Skor GO-UTBK lama perlu ditekan "Hitung ulang skor IRT" lalu dipublikasikan lagi agar memakai aturan baru.

---

# Memperbarui web app Railway ke ExcelNation CBT Edu — Versi Final

Aplikasi ini server Node tanpa dependensi, jadi memperbarui = mengganti file di repo yang tersambung ke Railway. Data siswa/ujian tersimpan di *Volume* (`/data`) dan **tidak ikut terhapus** saat redeploy.

## 1. Cadangkan dulu (1 menit)
Buka web app lama → login guru → Pengaturan → **Unduh cadangan**. Simpan file JSON-nya.

## 2. Ganti file di repo GitHub Railway
Salin isi folder ini (timpa file lama): `ExcelNation-CBT-Edu.html`, `server.js`, `sw.js`, `manifest.webmanifest`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `Dockerfile`, `package.json`.
Commit & push → Railway otomatis build ulang.

## 3. Cek Variables di Railway
- `DATA_DIR=/data` dan Volume ter-mount di `/data` (sudah ada di versi lama; jangan diubah).
- `TRUST_PROXY=1` (Railway berada di belakang proxy).
- `PORT` dibiarkan otomatis.

## 4. Setelah deploy
- Buka alamat web app, tekan refresh keras (Ctrl+Shift+R). Service worker baru aktif sendiri.
- Siswa/guru: tombol **📲 Pasang Aplikasi** (HP Android/laptop) atau Safari → Bagikan → *Tambahkan ke Layar Utama* (iPhone).
- Jika ada yang masih melihat tampilan lama: tutup tab lalu buka lagi.

## 5. Bila perlu kembali ke versi lama
Di Railway → Deployments → pilih deployment sebelumnya → Redeploy. Data tidak berubah.

## Catatan pembaruan 25 Nov 2026
- Salin juga `sw.js` dan `server.js` terbaru (notifikasi & sesi susulan butuh server baru).
- Kunci notifikasi (VAPID) dibuat otomatis dan disimpan di berkas data pada Volume — jangan hapus Volume.
- Notifikasi mensyaratkan https (Railway sudah https) dan siswa menekan "Aktifkan notifikasi" sekali.
- Ujian yang sudah dipublikasikan: klik **Publikasikan ulang** agar fitur Review jawaban memuat kunci.

## Catatan pembaruan 29 Nov 2026 — Sinkronisasi anti-gagal & Pemantauan Live baru
**Wajib** timpa `ExcelNation-CBT-Edu.html`, `server.js` dan `sw.js` (ketiganya), lalu commit & push. Data di Volume tidak berubah.
- Penyebab masalah lama: server memakai jam HP siswa untuk menentukan data mana yang "terbaru", sehingga data siswa bisa dibuang diam-diam. Sekarang **server yang memberi cap waktu**, dan HP baru menganggap data terkirim setelah **server mengakui** (ack).
- **Reset / Susulan / Kumpulkan / Buka blokir / +waktu** kini diproses atomik di server (satu perintah, bukan dua tulisan terpisah). Siswa menerima perintah ≤ 4 detik, bahkan saat sedang ujian.
- **Pemantauan Live**: siswa mengirim denyut ringan tiap 4 detik, jadi langsung terlihat "Mengerjakan" walau jawaban belum terkirim. Ada indikator koneksi, tombol **↻ Sinkronkan ulang**, dan posisi soal siswa.
- **Kumpul jawaban terjamin**: layar selesai menampilkan status "diterima server" dan terus mencoba mengirim ulang bila Wi-Fi putus.
- Server restart / data hilang: HP guru & siswa otomatis sinkron penuh dan mengirim ulang data miliknya. Sesi guru tidak terputus saat redeploy.
- HP/tab lama yang masih memakai versi lama otomatis memuat ulang ke versi terbaru (kecuali sedang ujian).
- Isian singkat dan Esai **dihapus** dari pembuatan soal (soal lama tetap terbaca).
- E-Exam siswa dipisah: **Ujian tersedia** dan **Riwayat & selesai** — riwayat tidak hilang walau batas waktu terlewat.

---
## Pembaruan 13 Des 2026 — Ujian Praktik Tahap 2 (build 2026.12.13-prak2)
Ganti 3 file di repo GitHub: `ExcelNation-CBT-Edu.html`, `sw.js`, `server.js` (server tidak berubah). Data di Railway tidak hilang; HP siswa memuat versi baru otomatis.

Baru: ruang tematik (Masjid, Stadion GBK, Lab Terpadu, Lab Fisika, Farmasi, Klinik, Ruang Seni, Lab Komputer); Lab Bandul dan Gelombang; Farmasi (neraca digital, gelas ukur); Klinik Genetika (Punnett: monohibrid, dihibrid, golongan darah, buta warna); Simulator MS Word (garis ###, tabel, drop cap, kolom, bentuk, gambar); Hafalan Notasi (Cherry Pink); paket PAIBP (jenazah, wudhu, zakat/waris), PJOK (senam lantai, kebugaran).

## Error "docker VOLUME ... is not supported, use Railway Volumes"
Baris `VOLUME` sudah dihapus dari Dockerfile. Buat Volume lewat Railway: tekan lama/klik kanan kanvas proyek → Volume → pilih layanan aplikasi → mount path `/data`. Variabel `DATA_DIR=/data`.

## Pembaruan 27 Des 2026 — The Dream Chaser
- Ganti: ExcelNation-CBT-Edu.html, sw.js, manifest.webmanifest, semua icon-*.png, GoUTBK-Template.docx.
- Folder intro/ hanya salinan video dan lagu (sudah tertanam di aplikasi), tidak perlu diunggah.
- Volume /data jangan dihapus. Ikon di layar utama HP baru berganti setelah aplikasi dipasang ulang.

## Pembaruan 28 Des 2026
- Ganti: ExcelNation-CBT-Edu.html, sw.js, manifest.webmanifest, semua icon-*.png.
- Volume /data jangan dihapus. Ikon di layar utama HP baru berganti setelah aplikasi dipasang ulang.
