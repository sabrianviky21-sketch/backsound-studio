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

## Pustaka mulut (lip-sync)

`mulut/perempuan/lib.json` + `M-01.webp` … `M-10.webp`

- Tiap `.webp` = lembar sprite 16 kolom, frame 320×180, latar sudah transparan (asal: klip Veo green screen 24 fps).
- `lib.json` → `klip[].f[i] = [buka 0-1, lebar 0-1, x0, y0, x1, y1]` per frame; `ref.tutup` = bbox bibir tertutup sebagai patokan.
- Dipakai Studio Video Otomatis untuk menempel mulut ke karakter tanpa mulut.

## Pustaka SFX

`sfx/sfx.json` + `sfx/<kategori>/*.mp3`

- Tiap file sudah dipotong (tanpa jeda di awal, supaya pas waktunya), mono 44,1 kHz, volume disamakan (−16 LUFS).
- `sfx.json` → `kategori.<nama>[] = {file, dur, nama}` dan `keterangan` per kategori.
- Kategori: angin, zoom, riser, pop, ui, klik, mengetik, spidol, digital, hentakan, mekanik, lucu, momen, telepon, teriak, suasana.
- Dipakai Studio Video Otomatis untuk bunyi transisi, kartu muncul, teks mengetik, dll. Kategori yang kosong memakai bunyi sintesis bawaan aplikasi.
