# Alat Video AI (Gemini Omni) — Cara Pakai

Alat ini mengubah foto menjadi **video AI 9:16** dengan gerakan yang bisa
diatur (motion control). Videonya dibuat AI dari foto + perintah gerakan —
bukan efek zoom/goyang seperti Alat Video Otomatis.

## Penting dulu

- **Ini pengganti Veo 3.** Veo 3.1 Preview di Gemini API sudah **dimatikan
  Google pada 22 Oktober 2026**. Penggantinya di Gemini API adalah
  **Gemini Omni Flash** (`gemini-omni-1.2-flash`) — itulah yang dipakai
  alat ini. Jadi jangan cari Veo 3 di API lagi; jalurnya sekarang Omni.
- **Berbayar.** Omni video hanya ada di **tier berbayar (paid tier)**
  Gemini API — free tier tidak bisa membuat video.
- **Biaya (tarif resmi Google, Desember 2026):** sekitar **$0,07 per detik**
  video 720p. Video 8 detik ≈ **$0,56**; 10 detik ≈ **$0,70**;
  15 detik ≈ **$1,04**. Setiap video yang berhasil jadi akan ditagih.
- **Kredit Flow tidak bisa dipakai di sini.** Kredit Flow (38 kredit)
  hanya untuk website Flow; API ini pakai penagihan Gemini API sendiri.
- Google punya **filter kebijakan** seperti Flow: foto/perintah tertentu
  bisa ditolak dan videonya tidak jadi.

## Langkah 1 — Buat kunci API Gemini (sekali saja)

1. Buka https://aistudio.google.com (masuk sebagai akun Google kamu).
2. Buka **Get API key** / **API keys**.
3. Buat kunci baru, lalu **upgrade ke paid tier** (aktifkan billing di
   proyek Google Cloud yang terhubung). Tanpa billing, video akan ditolak.
4. Salin kuncinya. **Jangan tempel kunci di chat** — kunci disimpan
   sebagai Secret GitHub di langkah 2.

## Langkah 2 — Simpan kunci sebagai Secret repo (sekali saja)

1. Buka repo **boyalgumers-netizen/animasi-joget-sawah** di GitHub.
2. Masuk ke **Settings > Secrets and variables > Actions**.
3. Tekan **New repository secret**, namanya: `GEMINI_API_KEY`,
   isinya kunci dari langkah 1. Simpan.

## Langkah 3 — Buat video dari foto

### Cara cepat (otomatis)

1. Buka folder **`photos-omni/`** di repo.
2. Tekan **Add file > Upload files**, pilih foto (JPG/PNG/WebP).
3. Commit. Tunggu **beberapa menit** — videonya dibuat Google, lalu
   GitHub menyimpannya.
4. Videonya ada di folder **`videos-omni/`** dan muncul di halaman
   situs sebagai **"Video Omni: ..."**.

Cara cepat memakai gerakan bawaan: **goyang dangdut**, durasi **8 detik**.

### Cara manual (atur gerakan / motion control)

1. Buka tab **Actions** di repo.
2. Pilih workflow **"Buat Video AI dari Foto (Gemini Omni)"**.
3. Tekan **Run workflow**, lalu isi:
   - **foto**: nama file foto di `photos-omni/` (contoh: `foto1.jpg`)
   - **gerakan**: `goyang-dangdut`, `joget-tiktok`, `santai`, `berlari`,
     `berjalan`, `melambai`, atau `custom`
   - **prompt**: perintah gerakan sendiri — dipakai kalau gerakan
     `custom`, atau ditambahkan ke gerakan pilihan
   - **bagian_tubuh**: `semua`, `kepala`, `tangan`, `pinggul`, `kaki`
   - **arah**: `diam`, `kiri`, `kanan`, `maju`
   - **kecepatan**: `normal`, `lambat`, `cepat`
   - **durasi**: 3–15 detik (bawaan 8)
4. Tekan **Run workflow**. Tunggu sampai selesai (biasanya beberapa
   menit), lalu lihat videonya di folder `videos-omni/` dan di halaman.

## Motion control — cara kerjanya

Pilihan di atas digabung menjadi satu perintah untuk AI, contohnya
gerakan `goyang-dangdut` + bagian `pinggul` + arah `kiri` + kecepatan
`cepat` menjadi: orang di foto menari goyang dangdut, pinggul bergoyang
mengikuti irama, bergerak ke kiri, dengan tempo cepat dan energik,
latar dan pakaian sama, gerakan halus dan realistis, video vertikal
9:16. Kalau mau gerakan yang tidak ada di daftar, pilih `custom` lalu
tulis gerakanmu sendiri di kolom **prompt**.

## Kalau gagal

- **"Kunci API Gemini belum dipasang"** → kerjakan langkah 2.
- **HTTP 400 / 403** → biasanya billing belum aktif atau kunci salah.
  Periksa langkah 1 (paid tier + billing).
- **Tidak ada video di jawaban Gemini** → filter Google menolak
  foto/perintahnya. Coba foto atau gerakan yang lebih lembut.
- **Timeout** → pembuatan video kadang lama; jalankan lagi.
