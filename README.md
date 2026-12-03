# Not Angka Player

Pemutar not angka berbasis satu file HTML statis. Ketik not angka (atau huruf), dengarkan bunyinya, dan lihat padanannya dalam not balok. Dibuat untuk membantu belajar membaca not angka: bunyi nadanya, titik di atas/bawah, nilai not, dan birama.

Tidak perlu server, build, atau instalasi. Cukup buka `index.html` di browser.

## Fitur

- **Putar not angka** dengan tempo yang bisa diatur (40-200 ketukan/menit).
- **Transpose** lewat pilihan nada dasar (Do = C, G, D, A, E, B, F♯, F, B♭, E♭, A♭, D♭, G♭) dan geser oktaf.
- **Not balok otomatis** dengan kunci G, tanda mula sesuai nada dasar, birama, garis birama, dan not berikat bila nada melewati garis birama.
- **Tiga baris sejajar**: not balok, not angka, dan huruf, sehingga mudah membandingkan ketiganya. Setiap baris bisa ditampilkan atau disembunyikan.
- **Sorotan saat diputar**: nada yang sedang berbunyi menyala di semua baris.
- **Pilihan suara**: piano, organ, suling, gitar, dan synth (dihasilkan dengan Web Audio API, tanpa file audio).
- **Metronom** dan **ketukan awal (anakrusis)**.
- **Tema** Normal dan Dark.
- Birama: 2/4, 3/4, 4/4, 5/4, 6/4, 2/2, 3/8, 6/8, 9/8, 12/8.

## Cara menulis not

| Tulisan | Arti |
| --- | --- |
| `1 2 3 4 5 6 7` | Do sampai Si |
| `0` | Jeda |
| `1,` / `1,,` | Titik di bawah (oktaf rendah), satu atau dua titik |
| `1'` | Titik di atas (oktaf tinggi) |
| `1/` , `1//` | Garis bawah: ⅛ ketuk (setengah), 1/16 (dua garis) |
| `1.` | Titik di kanan: nilai ×1,5 |
| `1 - - -` | Tanda perpanjang, tiap `-` menambah 1 ketuk |
| `#4` , `b7` | Kres dan mol |
| `C D E F G A B` | Nada dengan huruf besar (`C#`, `Bb`, `C'`, `C,`) |
| `\|` | Garis birama (opsional, hanya penanda) |

Contoh (3/4, Do = C, ketukan awal 1):

```
5, | 1 3/ 1/ 3 | 2 1 6, | 5, - 5, | 1 3/ 1/ 3 | 2 5 - | 5 3 5 | 1 - -
```

Catatan:

- Satu angka tanpa tanda dihitung satu ketuk berbentuk not seperempat, termasuk di birama berpenyebut 8. Tempo dihitung per ketukan seperempat.
- Birama dihitung otomatis dari pilihan birama; tanda `|` di teks tidak mengubah pembagian birama.
- Huruf bersifat mutlak: `C` selalu C tengah dan tidak mengikuti pilihan Do =. Huruf dan angka boleh dicampur.

## Menjalankan

Unduh atau clone repo ini, lalu buka `index.html` di browser. Satu-satunya sumber dari luar adalah font Noto Music dari Google Fonts (untuk simbol kunci G dan tanda kres/mol). Tanpa koneksi internet, aplikasi tetap berjalan tetapi simbol tersebut bisa tampil memakai font cadangan.

## Publikasi dengan GitHub Pages

1. Pastikan file utama bernama `index.html`.
2. Buka **Settings → Pages** di repo.
3. Pilih sumber **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Setelah beberapa menit, halaman tersedia di `https://<username>.github.io/not-angka-player/`.

## Batasan saat ini

- Hanya satu nada pada satu waktu (tanpa chord).
- Hanya tangga nada mayor, kunci G (treble), dan tanpa syair.
- Not bernilai kecil digambar dengan bendera, belum dengan balok penghubung (beam).
- Mengubah tempo saat lagu sedang diputar baru berlaku pada pemutaran berikutnya.

## Lisensi

Tentukan sendiri sesuai kebutuhan, misalnya MIT.
