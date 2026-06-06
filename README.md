# 🖼️ Konverter PDF ke Gambar

> Ubah PDF jadi gambar PNG, JPG, atau WebP. Pilih halaman, atur kualitas & resolusi, lalu unduh per halaman atau sekaligus (ZIP).

Tool berbasis **satu file HTML** (HTML + CSS + JavaScript jadi satu). Seluruh proses konversi berjalan **di browser kamu** — file PDF **tidak diunggah ke server mana pun**, jadi privat dan aman.

## 🔗 Demo

**https://zuseto.github.io/pdf-to-image/**

## ✨ Fitur

- Konversi PDF → **PNG / JPG / WebP**
- Pratinjau semua halaman sebagai thumbnail
- Pilih halaman tertentu atau **Pilih Semua**
- Atur **kualitas** dan **resolusi** output
- Putar halaman 90° (hasil unduhan ikut terputar)
- Unduh **per halaman** atau **sekaligus dalam ZIP**
- Drag & drop file
- 100% **client-side** — PDF tidak pernah meninggalkan perangkatmu

## 🚀 Cara Penggunaan

1. Klik atau seret file **PDF** ke kotak input.
2. Semua halaman tampil sebagai thumbnail — centang halaman yang ingin dikonversi (atau **Pilih Semua**).
3. Atur **Format** (PNG/JPG/WebP), **Kualitas**, dan **Resolusi** sesuai kebutuhan.
4. (Opsional) Klik ikon putar pada thumbnail untuk memutar halaman 90°.
5. Klik tombol **Unduh** pada thumbnail untuk menyimpan satu halaman saja.
6. Klik **Unduh Terpilih** untuk menyimpan semua halaman (1 gambar, atau ZIP jika lebih dari satu).
7. Gunakan tombol **Konversi Lagi** untuk memproses PDF lainnya.

## 🧩 Cara Menempel di Blogger / Blogspot

1. Buka **Blogger → Halaman / Entri baru → mode HTML**.
2. Salin isi `index.html` (bagian `<div id="p2i-app">...</div>` beserta `<script>`-nya).
3. Tempel ke editor HTML.

> ⚠️ **Penting:** Blogger sering menyisipkan `<br>` di setiap baris kode sehingga JavaScript bisa rusak. Jika tampilan kacau, pakai **versi minified 1 baris** dari kode tersebut, lalu tempel sebagai satu baris utuh.

## 🛠️ Teknologi

- HTML + CSS inline + Vanilla JavaScript (tanpa framework)
- [PDF.js](https://mozilla.github.io/pdf.js/) — render PDF
- [JSZip](https://stuk.github.io/jszip/) — buat arsip ZIP
- [FileSaver.js](https://github.com/eligrey/FileSaver.js/) — simpan file
- Font: Inter (Google Fonts)

## ⚠️ Catatan

- Semua library dimuat via CDN (jsDelivr/Cloudflare), jadi butuh koneksi internet saat dipakai.
- Konversi berjalan sepenuhnya di sisi klien — cocok untuk dokumen yang bersifat privat.

## 📄 Lisensi

[MIT](LICENSE) © [zuseto](https://github.com/zuseto)
