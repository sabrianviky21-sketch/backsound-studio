# Backsound Studio

Koleksi musik latar instrumental (tanpa vokal) untuk video edukasi & presentasi, dipakai oleh aplikasi **Studio Video Otomatis** dan **Studio Backsound** di Gemini Canvas.

- `playlist.json` — daftar lagu: judul, kategori, durasi, volume (LUFS) dan titik loop.
- `musik/edukasi/` — 10 lagu edukasi (playful, marimba, pizzicato…).
- `musik/presentasi/` — 10 lagu presentasi / bisnis.

## Menambah lagu baru
1. Simpan MP3 di folder kategorinya, nama huruf kecil dengan tanda `-` (mis. `musik/edukasi/lagu-baru.mp3`).
2. Tambahkan satu baris di `"lagu"` pada `playlist.json`:
   `{"id": "edukasi/lagu-baru", "judul": "Lagu Baru", "kategori": "edukasi", "file": "musik/edukasi/lagu-baru.mp3", "durasi": 175}`
3. Commit. Aplikasi otomatis membaca daftar terbaru (jsDelivr bisa butuh beberapa menit untuk memperbarui cache).

Lagu dibuat dengan Lyria (Gemini) oleh pemilik repo.
