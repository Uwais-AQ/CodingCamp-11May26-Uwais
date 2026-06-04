# Budget Expense Tracker & Visualizer

Aplikasi manajemen keuangan personal untuk mencatat, mengategorikan, dan memvisualisasikan pengeluaran harian. Proyek ini dibuat sebagai tugas akhir Coding Camp untuk mendemonstrasikan keahlian fundamental frontend web development menggunakan Vanilla JS (tanpa framework).

---

## 🚀 Fitur Utama

1. **CRUD System (Create, Read, Update, Delete):** Menambah, melihat, mengedit, dan menghapus data pengeluaran secara real-time.
2. **Data Visualizer (Pie Chart):** Grafik lingkaran dinamis yang otomatis terupdate berdasarkan proporsi kategori pengeluaran.
3. **Sorting Expense:** Fitur untuk mengurutkan daftar pengeluaran berdasarkan nominal (terbesar/terkecil) atau tanggal input.
4. **Dark Mode Toggle:** Perpindahan tema visual (terang/gelap) yang responsif menggunakan CSS Variables.

---

## 🛠️ Keahlian & Teknologi (Skills Showcase)

Proyek ini menggunakan arsitektur minimalis **1 File per Teknologi** untuk membuktikan pemahaman mendalam terhadap dasar arsitektur web:

- **HTML5 (`index.html`):** Penggunaan tag semantik (`<header>`, `<main>`, `<canvas>`) untuk struktur web yang bersih, SEO-friendly, dan aksesibel.
- **CSS3 (`style.css`):** Implementasi layout responsif dengan Flexbox/Grid, transisi tema yang halus, dan manajemen variabel warna.
- **JavaScript ES6+ (`app.js`):**
  - **DOM Manipulation & Event Handling:** Mengubah konten halaman dan merespons aksi pengguna secara dinamis tanpa reload halaman.
  - **State Management:** Mengelola aliran data array objek (pengeluaran) di memori lokal.
  - **Data Processing:** Memanfaatkan method bawaan (`map`, `filter`, `reduce`, `sort`) untuk kalkulasi matematika dan pengurutan data.

---

## 📁 Struktur File

```bash
├── index.html          # Markup & UI utama
├── style.css           # Layout, responsivitas, & CSS Variables (Dark Mode)
└── app.js              # Logika CRUD, manipulasi DOM, sorting, & Chart rendering
```
