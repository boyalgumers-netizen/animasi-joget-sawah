# Alat Video AI (Grok) — Cara Pakai

Alat ini mengubah foto menjadi **video AI 9:16** — gerakannya dibuat AI
(Grok Imagine dari xAI), bukan efek zoom/goyang seperti alat video
otomatis biasa.

Jujur dulu: GitHub hanya menjalankan alatnya. Videonya dibuat di server
Grok lewat internet, dan itu **berbayar** — setiap video yang berhasil
dibuat akan memotong saldo API Anda.

## Biaya

Tarif Grok Imagine (per Mei 2026):

- Video 720p: sekitar **$0,07 per detik**
- Video 8 detik: sekitar **$0,56**
- Video 10 detik: sekitar **$0,70**
- Video 15 detik: sekitar **$1,05**

Percobaan yang ditolak filter Grok tidak jadi video dan tidak ditagih.
Harga bisa berubah — cek di https://docs.x.ai.

## Langkah 1 — Buat kunci API Grok

1. Buka https://console.x.ai dan masuk/dafatar dengan akun xAI.
2. Buat API key baru (menu API Keys).
3. Isi saldo/kredit di akun xAI dulu — tanpa saldo, video tidak akan dibuat.
4. Salin kuncinya. **Jangan dibagikan ke siapa pun** — kunci ini seperti
   password yang bisa memakai saldo Anda.

## Langkah 2 — Simpan kunci sebagai Secret di repo

1. Buka repo ini di GitHub (masuk sebagai pemilik repo).
2. Buka **Settings** → **Secrets and variables** → **Actions**.
3. Tekan **New repository secret**.
4. Name: `XAI_API_KEY`
5. Secret: tempel kunci API dari Langkah 1.
6. Tekan **Add secret**.

Tanpa Secret ini, alat akan berhenti dan memberi tahu bahwa kunci
belum dipasang.

## Langkah 3 — Unggah foto

1. Buka folder `photos-ai/` di repo.
2. Tekan **Add file** → **Upload files**.
3. Pilih foto (JPG, PNG, atau WebP). Sebaiknya nama file tanpa spasi,
   contoh: `joget-sawah.jpg`.
4. Tekan **Commit changes**.
5. Tunggu 1–3 menit. Videonya muncul di folder `videos-ai/` dan di
   halaman situs, dengan judul "Video AI: ...".

Prompt bawaan: orang di foto menari goyang dangdut (9:16). Kalau mau
gerakan lain, jalankan manual (lihat bawah) dan isi prompt sendiri
(dalam bahasa Inggris).

## Menjalankan manual (prompt dan durasi sendiri)

1. Buka tab **Actions** di repo.
2. Pilih **Buat Video AI dari Foto (Grok)** di kiri.
3. Tekan **Run workflow**.
4. Isi:
   - **foto**: nama file foto di `photos-ai/`, contoh `joget-sawah.jpg`
   - **prompt**: perintah gerakan dalam bahasa Inggris (kosong = joget dangdut)
   - **durasi**: 5–15 detik (bawaan 8)
5. Tekan **Run workflow** dan tunggu sampai selesai.

## Kalau gagal

Buka tab **Actions**, klik proses yang gagal, dan baca pesannya:

- **"Kunci API Grok belum dipasang"** → ulangi Langkah 2.
- **Grok menolak permintaan awal** → kunci salah, saldo habis, atau
  akun belum aktif. Cek di https://console.x.ai.
- **"Grok gagal/menolak video ini"** → filter kebijakan Grok menolak
  prompt atau foto tersebut (sama seperti yang terjadi di Flow).
  Coba prompt yang lebih lembut, atau foto lain.
- **"Waktu tunggu habis"** → Grok lambat; coba jalankan lagi.

## Catatan

- Video AI hasil Grok bisa berbeda dari foto asli — wajah, pakaian,
  atau latar bisa sedikit berubah. Itu sifat video AI.
- File video disimpan di folder `videos-ai/`, terpisah dari video efek
  di folder `videos/`.
- Foto yang diunggah harus ada di repo (publik) karena Grok mengambil
  foto lewat alamat publiknya.
