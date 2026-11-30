# 🎯 Simulasi Filter FYP TikTok — Operasi Himpunan

Aplikasi web interaktif sederhana yang mensimulasikan cara kerja sistem rekomendasi **For You Page (FYP) TikTok** menggunakan konsep dasar **Operasi Himpunan (Set Theory)** dalam Matematika Diskrit.

---

## 📖 Deskripsi Proyek

Dalam algoritma media sosial seperti TikTok, konten yang muncul di beranda pengguna sering kali merupakan titik temu antara apa yang **disukai pengguna** dan apa yang **sedang populer (trending)**. Aplikasi ini memvisualisasikan logika tersebut ke dalam dua himpunan utama:

- **Himpunan $A$ (Minat Pengguna):** Kumpulan tag atau topik konten yang diminati oleh pengguna.
- **Himpunan $B$ (Konten Trending):** Kumpulan tag atau topik yang sedang viral atau banyak ditonton secara umum.

---

## ✨ Fitur Utama

1. **Pemilihan Tag Interaktif:** Pengguna dapat mencentang atau menghapus centang tag (`#coding`, `#musik`, `#kuliner`, `#komedi`, `#edukasi`, `#film`) untuk Himpunan $A$ dan Himpunan $B$.
2. **Perhitungan Operasi Himpunan Otomatis:**
   - **Irisan ($A \cap B$):** Menampilkan tag yang ada di minat pengguna sekaligus sedang trending (prioritas tertinggi untuk masuk FYP).
   - **Gabungan ($A \cup B$):** Menampilkan keseluruhan cakupan tag dari kedua himpunan tanpa duplikasi.
   - **Selisih ($B - A$):** Menampilkan tag yang sedang trending namun belum menjadi minat pengguna (potensi rekomendasi eksplorasi).
3. **Simulasi Status Video:** Tabel daftar video contoh yang secara otomatis memperbarui status kecocokan FYP berdasarkan kombinasi himpunan yang dipilih.
4. **Reset Cepat:** Tombol untuk mengembalikan pilihan tag ke pengaturan awal (*default*).

---

## 🛠️ Teknologi yang Digunakan

Proyek ini dibangun sepenuhnya menggunakan teknologi web standar tanpa *framework* eksternal sehingga ringan dan mudah dijalankan:

- **HTML5** — Struktur semantik halaman.
- **CSS3** — Desain antarmuka responsif menggunakan CSS Grid, Flexbox, dan palet warna hangat (*Cream, Cokelat Tua, Emas, dan Pink*).
- **JavaScript (Vanilla JS)** — Logika operasi himpunan (`filter`, `Set`, `includes`) dan manipulasi DOM secara *real-time*.

---

## 🚀 Cara Menjalankan Proyek

Karena proyek ini hanya terdiri dari satu berkas HTML mandiri, Anda tidak memerlukan proses instalasi atau *server* khusus:

1. **Unduh atau Clone Repositori:**
   ```bash
   git clone https://github.com/username-anda/nama-repositori.git
   ```
2. **Buka Aplikasi:**
   - Masuk ke folder proyek.
   - Klik dua kali pada file `filter fyp tiktok.html` (atau buka melalui *browser* seperti Chrome, Edge, atau Firefox).

---

## 📂 Struktur File

```text
├── filter fyp tiktok.html   # Berkas utama aplikasi (HTML, CSS, & JS)
└── README.md                # Dokumentasi proyek
```

---

## 🎓 Kegunaan Edukatif

Aplikasi ini sangat cocok digunakan sebagai media pembelajaran visual untuk mata pelajaran Matematika atau mata kuliah **Matematika Diskrit**, khususnya dalam memahami penerapan nyata dari diagram Venn dan operasi himpunan pada sistem rekomendasi modern.
