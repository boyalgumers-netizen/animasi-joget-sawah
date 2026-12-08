# Animasi Joget di Sawah

Halaman web sederhana yang menggerakkan foto (perempuan joget di tengah sawah)
dengan efek animasi CSS mengikuti irama. Buka `index.html` di browser, tekan
Putar, pilih gerakan (Joget TikTok, Goyang Dangdut, Santai), atur kecepatan,
lalu rekam layar untuk menyimpan hasilnya sebagai video.

Gerakan dibuat dengan efek animasi pada foto, bukan pelacakan pose AI.

File `video-sawah-batu-joget.mp4` adalah video 10 detik (9:16) dari foto yang
sama, dengan gerakan zoom dan goyang halus plus musik dangdut koplo — bisa
diputar langsung di halaman ini.

## Alat Video Otomatis

Unggah foto ke folder `photos/` dan GitHub otomatis mengubahnya menjadi
video bergerak 10 detik (9:16) dengan musik dangdut koplo, lalu videonya
muncul di folder `videos/` dan di halaman ini. Caranya ada di
[`CARA-PAKAI.md`](CARA-PAKAI.md). Alurnya diatur di
`.github/workflows/buat-video.yml`.

Gerakan video hasil alat ini efek zoom dan goyang dari foto — bukan video AI.

## Video AI (Grok)

Unggah foto ke folder `photos-ai/` dan GitHub memanggil API Grok Imagine
(xAI) untuk mengubahnya menjadi video AI 9:16 — gerakannya dibuat AI dari
foto + prompt, bukan efek. Caranya ada di
[`CARA-PAKAI-AI.md`](CARA-PAKAI-AI.md). Alurnya diatur di
`.github/workflows/buat-video-ai.yml`.

Butuh Secret repo `XAI_API_KEY` (kunci API xAI, berbayar — sekitar $0,07
per detik video 720p, jadi video 8 detik sekitar $0,56).

## Video AI (Gemini Omni)

Unggah foto ke folder `photos-omni/` dan GitHub memanggil API Gemini Omni
Flash (`gemini-omni-1.2-flash`) untuk mengubahnya menjadi video AI 9:16
dengan motion control — pilih gerakan (goyang dangdut, joget TikTok,
santai, berlari, berjalan, melambai), bagian tubuh, arah, dan kecepatan.
Caranya ada di [`CARA-PAKAI-OMNI.md`](CARA-PAKAI-OMNI.md). Alurnya diatur
di `.github/workflows/buat-video-omni.yml`.

Ini pengganti Veo 3: Veo 3.1 Preview di Gemini API dimatikan Google pada
22 Oktober 2026. Butuh Secret repo `GEMINI_API_KEY` (kunci API Gemini,
tier berbayar — sekitar $0,07 per detik video 720p, jadi video 8 detik
sekitar $0,56).
