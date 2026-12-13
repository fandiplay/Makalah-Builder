# Makalah Builder

Aplikasi web sederhana untuk menyusun makalah sekolah (SMA) dan perguruan tinggi langsung dari browser, dengan format dokumen yang konsisten dan pratinjau sebelum diekspor.

## Fitur

- **Dua template dokumen:** format makalah SMA dan kuliah.
- **Form terstruktur:** cover, kata pengantar, pendahuluan, pembahasan, penutup, dan daftar pustaka.
- **Penyimpanan otomatis:** draf disimpan secara lokal di browser pada perangkat pengguna.
- **Pratinjau dokumen:** lihat tata letak halaman sebelum mencetak atau mengekspor.
- **Ekspor PDF dan DOCX:** hasilkan dokumen untuk disimpan atau dibagikan.
- **Bantuan penulisan AI:** gunakan provider API yang kompatibel dengan OpenAI atau Anthropic melalui pengaturan aplikasi.
- **Kompres gambar ke PDF:** halaman `imgtopdf.html` mengubah beberapa gambar menjadi satu file PDF langsung di browser.

## Template Makalah

| Pengaturan | Format |
| --- | --- |
| Kertas | A4 |
| Font utama | Times New Roman, 12 pt |
| Spasi | 1,5 baris |
| Margin | 4 / 3 / 3 / 3 cm |

## Menjalankan

Aplikasi ini berupa halaman web statis. Tidak memerlukan proses build atau instalasi dependency.

1. Clone repository:

   ```bash
   git clone https://github.com/fandiplay/Makalah-Builder.git
   cd Makalah-Builder
   ```

2. Buka `index.html` di browser, atau jalankan server lokal statis, misalnya:

   ```bash
   python -m http.server 8000
   ```

3. Buka [http://localhost:8000](http://localhost:8000).

Untuk alat kompres gambar, buka `imgtopdf.html`.

## Penggunaan AI

Fitur penulisan AI bersifat opsional. Pengguna perlu mengisi konfigurasi provider, Base URL, model, dan API key sendiri melalui pengaturan AI di aplikasi. Koneksi langsung dari browser bergantung pada dukungan CORS dari provider yang digunakan.

API key disimpan di `localStorage` browser pada perangkat tersebut. Jangan gunakan perangkat bersama atau browser yang tidak tepercaya untuk menyimpan kredensial pribadi. Penggunaan API dapat dikenakan biaya sesuai ketentuan provider.

## Penyimpanan Data

Draf dan konfigurasi AI disimpan di penyimpanan lokal browser, bukan di server aplikasi. Data dapat hilang jika pengguna menghapus data situs atau penyimpanan browser. Ekspor dan simpan dokumen penting secara berkala.

## Struktur Proyek

```text
.
├── index.html          # Dashboard dan editor makalah
├── imgtopdf.html       # Alat kompres gambar menjadi PDF
├── template-makalah.pdf
├── css/
│   ├── app.css         # Tampilan aplikasi
│   └── print.css       # Tata letak dokumen untuk cetak
└── js/
    ├── app.js          # UI, form, pratinjau, dan ekspor
    ├── ai.js           # Integrasi provider AI
    ├── doc.js          # Model dan struktur dokumen
    ├── pager.js        # Pembagian halaman
    └── store.js        # Penyimpanan draf lokal
```

## Teknologi

- HTML, CSS, dan JavaScript (vanilla).
- Font Awesome untuk ikon.
- API AI eksternal yang kompatibel dengan format OpenAI atau Anthropic (opsional).

## Kontribusi dan Masukan

Bug report, saran, dan kontribusi dapat disampaikan melalui [GitHub Issues](https://github.com/fandiplay/Makalah-Builder/issues) atau Pull Request.

## Lisensi

Didistribusikan di bawah [MIT License](LICENSE).
