# Tugas Minggu 11: CI untuk Repo Compose

![CI](https://github.com/sevthreeanasamosir-max/tugas_ci_cd_minggu11/actions/workflows/compose-check.yml/badge.svg)

**Nama:** Sevthreeana R. Samosir
**NIM:** 202557201006
**Mata kuliah:** Teknologi Open Source

## Deskripsi
Workflow CI ini memvalidasi sintaks file docker-compose.yml (stack WordPress + MariaDB dari tugas minggu 10) dengan perintah docker compose config -q. 
Workflow berjalan otomatis setiap ada push ke branch main dan setiap ada Pull Request.

## Isi repositori
- .github/workflows/compose-check.yml : workflow CI
- docker-compose.yml : stack WordPress + MariaDB (tugas minggu 10)
- .env.example : contoh variabel lingkungan tanpa rahasia asli
- .gitignore : mengabaikan .env

## Cara kerja workflow
Pemicunya ada dua: push ke main dan pull_request. Workflow punya satu job bernama validate yang berjalan di runner ubuntu-latest. Job itu punya tiga step: 
(1) actions/checkout mengambil kode repo ke runner, 
(2) cp .env.example .env membuat file .env sementara karena .env asli sengaja tidak ada di repo, 
(3) docker compose config -q memeriksa sintaks file Compose tanpa menjalankan container. 
Jika sintaks salah, step 3 gagal dan check berwarna merah.

## Bukti
## Bukti
1. Run hijau di tab Actions

   ![Run hijau](bukti/1-run-hijau.png)

2. Pull Request dengan check gagal (merah)

   ![PR merah](bukti/2-pr-merah.png)

3. Badge status di README

   ![Badge](bukti/3-badge.png)


Tautan Pull Request (sudah hijau dan di-merge): https://github.com/sevthreeanasamosir-max/tugas_ci_cd_minggu11/pull/1

## Kendala dan cara mengatasinya
Kendala 1 : Peringatan variable is not set dan error invalid interpolation format ... ${123}.
Saat menjalankan docker compose config -q, muncul pesan bahwa variabel sevthreeana dan sev123 tidak ditemukan, serta ${123} ditolak. 
Penyebabnya, bagian ${NAMA_VARIABEL} di docker-compose.yml ikut kuganti dengan nilai (nama dan password), padahal isinya harus nama variabel seperti ${DB_PASSWORD}. 
Nilainya hanya boleh ada di .env. 
Aku mengembalikan semua ${...} ke nama variabel dan menaruh nilainya di .env.example sebagai contoh. 
Setelah itu docker compose config -q tidak mengeluarkan pesan apa pun.

Kendala 2 : Error yaml: line 39: could not find expected ':'.
Pesan ini menunjuk baris 39, padahal docker-compose.yml yang benar hanya 37 baris. 
Artinya ada baris tambahan di file yang bukan bagian YAML, sehingga parser tidak menemukan titik dua. 
Aku menulis ulang file dengan isi yang bersih, memeriksa jumlah barisnya dengan wc -l, 
lalu menjalankan docker compose config -q lagi sampai tidak ada error.

## Refleksi singkat
Pada tugas Compose-ku, CI memeriksa file docker-compose.yml secara otomatis setiap kali aku push atau membuka Pull Request.
Kesalahan seperti indentasi atau variabel yang salah jadi ketahuan sebelum masuk ke main, 
dan aku tidak perlu mengeceknya manual setiap kali. 
Lewat Pull Request uji-gagal, aku melihat sendiri check berubah merah saat file rusak lalu hijau setelah diperbaiki, sehingga aku yakin hanya perubahan yang valid yang bisa di-merge.
Untuk proyek berikutnya, terutama yang dikerjakan bersama, 
kebiasaan ini menghemat waktu dan menjaga file konfigurasi tetap benar tanpa kerja tambahan.
# tugas_ci_cd_minggu11
## Bukti
1. Run hijau di tab Actions

   ![Run hijau](bukti/1-run-hijau.png)

2. Pull Request dengan check gagal (merah)

   ![PR merah](bukti/2-pr-merah.png)

3. Badge status di README

   ![Badge](bukti/3-badge.png)
