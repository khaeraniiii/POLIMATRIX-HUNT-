# 🧭 Polimatrix Hunt

Game kuis edukatif **Matematika Lanjutan Kelas XI** dengan materi **Polinomial dan Matriks**. Siswa mempelajari materi, mengerjakan kuis 25 soal, mengumpulkan poin dan lencana, lalu bersaing di peringkat kelas.

## Fitur
- 📐 **Materi Polinomial** (5 topik) dan 🔢 **Materi Matriks** (7 topik), lengkap dengan rumus dan contoh
- 🎯 **Kuis 25 soal** dengan tiga bentuk soal: pilihan ganda kompleks, benar/salah, dan isian singkat
- ⭐ **Sistem poin**: 10 poin per jawaban benar, bonus kecepatan (maks. +5), dan bonus beruntun (+2 setelah 3 benar berturut-turut)
- 🏅 **8 lencana** yang bisa dikumpulkan
- 📊 **Skor pribadi**: nilai terbaik, poin terbaik, dan 10 percobaan terakhir
- 🏆 **Peringkat kelas** yang diperbarui langsung (lihat catatan di bawah)
- 📝 Pembahasan langkah demi langkah setelah setiap soal

## Cara Menjalankan
**Lokal:** buka file `index.html` langsung di browser (Chrome, Edge, Firefox, Safari). Tidak perlu instalasi.

**GitHub Pages:**
1. Buat repositori baru di GitHub (Public).
2. Unggah `index.html` dan `README.md`.
3. Buka **Settings → Pages**, pilih **Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
4. Tunggu 1–2 menit. Game bisa dibuka di `https://USERNAME.github.io/NAMA-REPO/`.

## Catatan Penting: Peringkat Kelas
Peringkat bersama antar siswa memakai penyimpanan data milik platform **claude.ai Artifact**, dan **hanya berfungsi bila game dibuka lewat link artifact claude.ai**. Syaratnya, siswa masuk ke akun claude.ai dan diberi akses Contributor oleh pemilik link.

Jika game dibuka dari GitHub Pages atau file lokal:
- Kuis, materi, poin, skor pribadi, dan lencana **tetap berfungsi** (tersimpan di perangkat masing-masing).
- Peringkat kelas tampil dalam **mode offline** (tidak tersedia).

## Mengubah Soal
Semua soal ada pada array `Qs` di dalam `index.html`. Ada tiga jenis soal:

```js
// Pilihan ganda kompleks: P(pertanyaan, [pilihan], [indeks jawaban benar], pembahasan)
P('Diketahui ...', ['a','b','c','d','e'], [0,2], 'Pembahasan...')

// Benar/Salah: B(pernyataan, true/false, pembahasan)
B('Derajat polinomial ... adalah 3.', false, 'Pembahasan...')

// Isian singkat: I(pertanyaan, [jawaban diterima], jawaban tampil, pembahasan, 1 jika angka persis)
I('Nilai P(2) adalah ....', ['24'], '24', 'Pembahasan...', 1)
```
- Indeks jawaban pilihan ganda dimulai dari 0 (a = 0, b = 1, dan seterusnya).
- Untuk isian, tulis jawaban yang diterima tanpa spasi dan huruf kecil (contoh: `'segitigaatas'`, `'-19'`). Angka negatif memakai tanda minus biasa.
- Matriks ditulis dengan `mg([[1,2],[3,4]])`.

## Mengubah Materi
Isi materi ada pada array `POL` (polinomial) dan `MAT` (matriks) di dalam `index.html`. Tiap topik berbentuk `{t:'Judul', h:'isi HTML'}`.

## Aturan Poin dan Nilai
| Komponen | Nilai |
|---|---|
| Jawaban benar | 10 poin |
| Bonus kecepatan (≤10 / ≤20 / ≤40 detik) | +5 / +3 / +1 |
| Bonus beruntun (benar ≥ 3 kali berturut-turut) | +2 per soal |
| Nilai akhir | 4 poin per soal benar (maks. 100) |

## Teknologi
HTML, CSS, dan JavaScript dalam satu file, tanpa pustaka luar.
