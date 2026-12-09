# Website PPDB — Pondok Pesantren Nurul Huda Tegalsambi, Jepara

Website resmi Penerimaan Peserta Didik Baru (PPDB) **Pondok Pesantren Nurul Huda Tegalsambi**, Kecamatan Tahunan, Kabupaten Jepara, Jawa Tengah (berdiri sejak 1988, diasuh oleh **KH. Mahbub Junaidi**).

Website ini dibangun sebagai *static landing page* yang ringan, responsif untuk desktop maupun perangkat mobile, serta siap di-deploy ke hosting statis seperti Vercel.

---

## Teknologi yang Digunakan

- **HTML5 & Vanilla JavaScript** — Tanpa *build step*, langsung dapat dijalankan di browser atau server statis.
- **Tailwind CSS (Play CDN)** — Styling responsif dengan palet warna utama hijau-putih (`#006e26` & variasi emerald/surface).
- **Google Fonts & Material Symbols Outlined** — Tipografi `Inter` dan ikon UI modern.
- **thesvg.org** — Ikon resmi media sosial (Instagram, YouTube, WhatsApp).
- **Google Maps Embed** — Peta lokasi interaktif berdasarkan koordinat pesantren (`-6.618350, 110.655175`).

---

## Struktur Direktori

```text
Web PPDB Nurul Huda Jepara/
├── index.html          # Halaman utama website PPDB (markup, konfigurasi Tailwind, & script interaktif)
├── redaksi.md          # Dokumen referensi redaksi dan konten resmi website
├── README.md           # Dokumentasi proyek dan struktur direktori
├── .gitignore          # Aturan file yang diabaikan Git
├── .vercel/            # Konfigurasi proyek deployment Vercel
└── media/              # Aset gambar lokal berformat .webp (19 file)
    ├── LOGO.webp
    ├── Aula utama (tempat jamaa_ah)_.webp
    ├── Ekstra b. Inggris.webp
    ├── Ekstra qiro.webp
    ├── Fotbar santri putra.webp
    ├── Fotbar santri putri.webp
    ├── Fotbar ustadz.webp
    ├── Fotbar ustadzah.webp
    ├── Gedung asrama putra.webp
    ├── Gedung putri.webp
    ├── Hadroh ASKARUL muhibbin.webp
    ├── Khitobah.webp
    ├── Lapangan olahraga.webp
    ├── Ngaji kitab.webp
    ├── Ngaji setelah jamaah subuh.webp
    ├── PRAKTEK JAMIYYAH IBU IBU.webp
    ├── Praktek khutbah.webp
    ├── Praktek madrasah diniyyah.webp
    └── Simak an santri tahfidz.webp
```

---

## Struktur Bagian Halaman (`index.html`)

| Section ID | Nama Bagian | Keterangan |
| :--- | :--- | :--- |
| `<header>` / `#mobile-menu` | **Navbar & Drawer Mobile** | Logo pondok, tautan navigasi, dan *Scroll Spy* otomatis (garis bawah hijau mengikuti section aktif). |
| `#beranda` | **Hero Banner** | Redaksi utama PPDB dengan *fade slideshow* 5 foto kegiatan + indikator titik (`#hero-dots`), CTA ke portal pendaftaran & YouTube. |
| `#profil` | **Profil & Visi Pesantren** | Sejarah singkat (1988), pengasuh, manhaj Ahlussunnah wal Jamaah, serta pasangan foto bertumpuk dewan ustadz & ustadzah. |
| `#keunggulan` | **Keunggulan Pesantren** | 4 pilar utama: Ekstrakurikuler, Kegiatan Khusus, Sistem Modern (transaksi saldo & aplikasi pantau), dan Laundry Internal. |
| `#program` | **Program Pendidikan** | Carousel interaktif 5 kartu program (*Kitab Kuning*, *Tahfidz Al-Qur'an*, *Madrasah Diniyyah*, *Praktek Dakwah*, *Ekskul*) dengan slideshow foto otomatis. |
| `#galeri` | **Galeri & Dokumentasi** | Layout *Bento Grid* 12-kolom dengan slideshow foto otomatis per kategori dari folder `media/`. |
| `#testimoni` | **Testimoni Alumni & Walisantri** | Grid 3 kolom di desktop dan *slider* interaktif (tombol prev/next, dots, & *touch swipe*) di mode mobile. |
| `#pendaftaran` | **CTA Pendaftaran** | Ajakan pendaftaran santri baru dengan logo pondok, tombol **Daftar Online Sekarang**, dan tombol WhatsApp panitia. |
| `#lokasi` | **Lokasi & Kontak** | Alamat lengkap, koordinat, kontak WhatsApp panitia, tautan profil `dkm.or.id`, serta embed Google Maps interaktif. |
| `<footer>` | **Footer** | Identitas pondok, tautan cepat program & informasi PPDB, serta ikon media sosial resmi. |

---

## Pengelolaan Media (`var MEDIA`)

Daftar foto untuk **Hero Banner**, **Program Pendidikan**, dan **Galeri Bento Grid** diatur secara terpusat di dalam objek `var MEDIA` pada tag `<script>` di bagian bawah `index.html`. Untuk menambah atau mengganti foto:
1. Letakkan file gambar di dalam folder `media/`.
2. Sesuaikan nama file di `MEDIA.hero`, `MEDIA.program`, atau `MEDIA.galeri` pada `index.html`.

---

## Tautan Penting

- **Portal Pendaftaran Online:** https://pendaftaran.enhategalsambi.ponpes.id
- **WhatsApp Panitia PPDB (Ustadz Aldy):** https://wa.me/6285602641634 (`+62 856-0264-1634`)
- **Instagram:** https://www.instagram.com/nurulhudategalsambi?mdxt=cW53NDdndjFja2Fl
- **YouTube (Enha Media):** https://youtube.com/@enha_media?si=Khc5vjqy5IHhW7eg
- **Direktori DKM:** https://dkm.or.id/pesantren/pp-nurul-huda-jepara-jawa-tengah
- **Google Maps:** https://share.google/CF8tIPyVbL5ZcLvN7

---

## Cara Menjalankan Secara Lokal

Karena seluruh aset dimuat dengan path relatif (`media/...`), disarankan menjalankan melalui server lokal (atau langsung membuka `index.html` di browser):

- Menggunakan VS Code **Live Server**, atau
- Menggunakan Node.js (`npx serve .`), atau
- Menggunakan Python (`python -m http.server 8000`) lalu akses `http://localhost:8000`.
