# ⚽ FIFA Ranking Points Calculator

Aplikasi web sederhana untuk menghitung perubahan poin dalam **FIFA Men's World Ranking** berdasarkan hasil pertandingan sepak bola menggunakan sistem perhitungan poin FIFA.

## 📖 Deskripsi Proyek

FIFA Ranking Points Calculator merupakan proyek berbasis web yang dirancang untuk membantu pengguna memperkirakan perubahan poin ranking FIFA suatu negara setelah pertandingan sepak bola.

Perhitungan menggunakan formula resmi sistem FIFA World Ranking, yaitu dengan mempertimbangkan poin awal kedua tim, hasil pertandingan, dan tingkat kepentingan pertandingan.

**Formula Perhitungan:**

\[
P = P_{before} + I \times (W-W_e)
\]

Keterangan:
- `P` = Poin baru setelah pertandingan.
- `Pbefore` = Poin sebelum pertandingan.
- `I` = Bobot atau tingkat kepentingan pertandingan.
- `W` = Hasil aktual pertandingan.
- `We` = Hasil pertandingan yang diharapkan (*Expected Result*).

## ✨ Fitur Utama

1. **Input Data Tim**
   - Memasukkan nama negara Home dan Away.
   - Memasukkan poin FIFA masing-masing negara.

2. **Pilihan Jenis Pertandingan**
   - Friendly Match (luar kalender FIFA).
   - Friendly Match (dalam kalender FIFA).
   - Fase Grup Nations League.
   - Play-off & Final Nations League.
   - Kualifikasi Konfederasi & Piala Dunia.
   - Turnamen Konfederasi.
   - Piala Dunia.

3. **Pilihan Hasil Pertandingan**
   - Home Menang.
   - Away Menang.
   - Seri.

4. **Perhitungan Otomatis**
   - Menghitung Expected Result (We).
   - Menghitung poin baru kedua tim.
   - Menghitung perubahan poin masing-masing tim.

5. **Tampilan Hasil**
   - Menampilkan poin sebelumnya.
   - Menampilkan Expected Result.
   - Menampilkan poin setelah pertandingan.
   - Menampilkan perubahan poin positif maupun negatif.

## 🛠️ Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| HTML5 | Membuat struktur halaman web. |
| CSS3 | Mengatur tampilan, warna, layout, dan responsivitas. |
| JavaScript | Mengimplementasikan formula dan proses perhitungan poin FIFA. |

## 📂 Struktur Folder

```text
Projek-Kalkulator-FIFA/
│
├── index.html
│
├── css/
│   └── style.css
│
└── js/
    └── index.js
```

**Penjelasan:**
- `index.html` : Halaman utama aplikasi yang berisi formulir input, pilihan pertandingan, dan area hasil perhitungan.
- `css/style.css` : Mengatur desain antarmuka, warna, tata letak, dan responsivitas halaman.
- `js/index.js` : Berisi fungsi perhitungan Expected Result, poin baru, dan perubahan poin FIFA.

## 🚀 Cara Menjalankan Aplikasi

Aplikasi ini tidak memerlukan instalasi framework atau database tambahan.

1. Clone repository:

   ```bash
   git clone https://github.com/SupRyles/Projek-Kalkulator-FIFA.git
   ```

2. Masuk ke direktori proyek:

   ```bash
   cd Projek-Kalkulator-FIFA
   ```

3. Buka file `index.html` menggunakan browser.

4. Aplikasi siap digunakan!

## 📌 Cara Penggunaan

1. Masukkan nama negara pada bagian **Tim Home** dan **Tim Away**.
2. Masukkan poin FIFA masing-masing negara.
3. Pilih jenis pertandingan sesuai kompetisi yang dimainkan.
4. Tentukan hasil pertandingan, apakah Home Menang, Away Menang, atau Seri.
5. Klik tombol **HITUNG POIN FIFA**.
6. Hasil perhitungan akan ditampilkan secara otomatis untuk kedua tim.

## 📊 Metode Perhitungan

Aplikasi menggunakan fungsi Expected Result dengan rumus:

\[
W_e = \frac{1}{10^{-(R_a-R_b)/600}+1}
\]

Keterangan:
- `Ra` = Poin FIFA tim yang sedang dihitung.
- `Rb` = Poin FIFA tim lawan.

Nilai hasil aktual pertandingan (`W`) ditentukan sebagai berikut:

| Hasil Pertandingan | Nilai W |
|---|---:|
| Menang | 1 |
| Seri | 0.5 |
| Kalah | 0 |

Bobot pertandingan (`I`) ditentukan berdasarkan jenis pertandingan yang dipilih, mulai dari 5 hingga 60 poin.

## 🌐 Referensi

Formula perhitungan mengacu pada sistem FIFA World Ranking.

- [FIFA Men's World Ranking](https://inside.fifa.com/fifa-world-ranking/men)

## 👨‍💻 Developer

**Made by Ryles**

Instagram: [@ryl.hns](https://www.instagram.com/ryl.hns/)

---

<p align="center">
  ⚽ <b>FIFA Ranking Points Calculator</b><br>
  Calculate. Compare. Understand FIFA Rankings.
</p>
