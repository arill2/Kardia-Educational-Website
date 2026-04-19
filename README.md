# Kardia — Sistem Peredaran Darah Manusia 🫀

**Kardia** adalah platform belajar interaktif berbasis web yang didedikasikan untuk mempelajari anatomi dan fisiologi sistem peredaran darah manusia. Dirancang dengan UI/UX yang modern, *vibrant*, dan kaya akan animasi, platform ini membuat proses belajar biologi menjadi lebih visual, menyenangkan, dan mudah dipahami.

## ✨ Fitur Utama

*   **🫀 Anatomi Jantung Interaktif:** Visualisasi SVG detail mengenai serambi, bilik, katup jantung, beserta penjelasannya lengkap dengan animasi detak jantung.
*   **🩸 Komponen Darah:** Penjelasan komprehensif yang menampilkan peran spesifik sel darah merah (Eritrosit), sel darah putih (Leukosit), keping darah (Trombosit), dan Plasma Darah.
*   **🧬 Perbandingan Pembuluh Darah:** Tabulasi interaktif yang membandingkan karakteristik pembuluh Nadi (Arteri), Balik (Vena), dan Kapiler.
*   **🔄 Alur Peredaran Darah:** Visualisasi panduan *step-by-step* untuk memahami peredaran darah besar (Sistemik) dan peredaran darah kecil (Pulmonal).
*   **🧪 Simulator Transfusi Darah:** Modul interaktif *real-time* yang mensimulasikan reaksi aglutinasi (penggumpalan darah) berdasarkan kecocokan antigen dan antibodi dalam sistem ABO dan Rhesus. Modul ini juga dilengkapi dengan tabel kompatibilitas Universal Donor-Resipien.

## 🛠️ Teknologi yang Digunakan

Kardia sengaja dibangun seringan mungkin menggunakan teknologi web *native* untuk performa yang cepat dan bebas *bloatware*:

*   **HTML5** untuk struktur markup *semantic*.
*   **CSS3 (Vanilla)** untuk kustomisasi *styling* bernuansa gelap (*Dark Mode/Glassmorphism*), desain responsif (Media Queries), dan seluruh elemen animasi (Keyframes & Transisi CSS).
*   **JavaScript (Vanilla ES6+)** untuk manipulasi DOM, interaktivitas *accordion*, dan memproses algoritma/animasi komputasi simulator transfusi darah.
*   **Google Fonts:** *Playfair Display* (untuk kesan estetik dan anatomi klasik) dan *DM Sans* (untuk keterbacaan yang modern).

## 🚀 Cara Menjalankan Secara Lokal

Situs web ini berformat statis dan *front-end* murni, jadi Anda tidak memerlukan *backend server* atau instalasi Node.js.

1.  **Clone repositori ini:**
    ```bash
    git clone https://github.com/arill2/Kardia-Educational-Website.git
    ```
2.  Masuk ke direktori proyek:
    ```bash
    cd Kardia-Educational-Website
    ```
3.  Cukup buka / *double-click* pada file `index.html` menggunakan browser modern pilihan Anda (Chrome, Firefox, Edge, Safari).
    *(Tip: Gunakan ekstensi seperti **Live Server** di VS Code untuk me-*reload* halaman secara otomatis saat Anda mengubah kode).*

## 📱 Desain Responsif

Kardia mendukung aksesibilitas dari layar ukuran manapun:
*   🖥️ Desktop / Layar Lebar
*   💻 Laptop / Tablet
*   📱 Smartphone (Navigasi *Drawer* khusus untuk layar ponsel *touch-friendly*)

## 🤝 Kontribusi

Kami sangat menyambut kontribusi (*Pull Requests*)! Jika Anda ingin memperbaiki bug, typo, atau menambahkan ide edukasi interaktif baru, silakan lakukan proses Git standar:

1.  *Fork* *repository* proyek.
2.  Buat *branch* fitur/perbaikan baru (`git checkout -b fitur/EdukasiBaru`).
3.  Simpan dan *commit* perubahan (`git commit -m 'Membuat fitur XYZ'`).
4.  *Push* ke branch asal (`git push origin fitur/EdukasiBaru`).
5.  Kirim / *Buka Pull Request*.

## 📄 Lisensi

Proyek ini menggunakan lisensi **MIT** - lihat *file* `LICENSE` untuk detailnya. Bebas digunakan, diubah, dan dikembangkan untuk kepentingan pembelajaran!

---
*Dibuat dengan ❤️ untuk menggabungkan coding, desain edukasi, dan ilmu anatomi.*
