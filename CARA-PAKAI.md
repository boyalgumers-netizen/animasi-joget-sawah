# Cara Pakai Alat Video Otomatis

Alat ini mengubah foto menjadi video bergerak 10 detik (9:16) dengan musik
dangdut koplo, otomatis di GitHub. Caranya mudah, cukup dari HP.

## Cara 1 — Unggah foto (otomatis)

1. Buka repo **boyalgumers-netizen/animasi-joget-sawah** di aplikasi GitHub
   atau browser HP, pastikan masuk sebagai **boyalgumers-netizen**.
2. Buka folder **photos/**.
3. Tekan **Add file > Upload files**, pilih foto dari HP, lalu tekan
   **Commit changes**.
4. Tunggu 1–2 menit. GitHub membuat videonya sendiri.
5. Videonya muncul di folder **videos/** dan di situs
   https://boyalgumers-netizen.github.io/animasi-joget-sawah/
   (tunggu 1–2 menit lagi sampai situsnya diperbarui).

## Cara 2 — Jalankan manual dari tab Actions

1. Buka repo, tekan tab **Actions**.
2. Pilih workflow **Buat Video dari Foto**, tekan **Run workflow**.
3. Isi **foto**: nama file foto di folder photos/ (contoh: `foto1.jpg`).
4. Isi **durasi** kalau mau selain 10 detik (5–30 detik).
5. Tekan **Run workflow**, tunggu 1–2 menit sampai selesai (tanda hijau).
6. Videonya muncul di folder **videos/** dan di situs.

## Yang perlu diperhatikan

- Foto harus ada di folder **photos/**. Nama file sebaiknya tanpa spasi
  (contoh: `foto-sawah.jpg`, bukan `foto sawah.jpg`).
- Format foto yang didukung: JPG, PNG, WebP.
- Video hasilnya 720x1280 (9:16), durasi 10 detik kalau tidak diubah.
- Musiknya lagu "Dangdut Koplo Music Instrumental" dari Pixabay
  (bebas royalti). Kalau unduhan musik gagal, video tetap dibuat tanpa suara.
- Gerakannya efek zoom dan goyang halus dari foto — **bukan video AI**,
  jadi fotonya tidak benar-benar joget seperti orang.
- Repo ini publik: foto dan video yang diunggah bisa dilihat siapa saja
  yang punya tautannya.
- GitHub Actions gratis untuk repo publik, jadi tidak ada biaya.
