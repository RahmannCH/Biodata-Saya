<p align="center">
  <img src="docs/readme/readme-banner.svg" alt="Banner Biodata Saya" width="100%" />
</p>

<h1 align="center">Biodata Saya</h1>

<p align="center">
  <strong>Arsip portfolio biodata interaktif bertema futuristik.</strong><br>
  <em>HTML, CSS, dan JavaScript murni dengan animasi dan easter egg.</em>
</p>

<p align="center">
  <a href="https://biodata-saya-one.vercel.app/"><strong>Buka Live Demo</strong></a> •
  <a href="#fitur-utama">Fitur</a> •
  <a href="#cara-memakai">Cara Memakai</a> •
  <a href="#menjalankan-lokal">Menjalankan Lokal</a> •
  <a href="#status-dan-batasan">Status dan Batasan</a>
</p>

## Tentang

Biodata Saya adalah website biodata dan portfolio interaktif versi lama bertema futuristik gelap dengan aksen neon. Halamannya menampilkan profil, skills, dan perjalanan dalam satu halaman panjang berbahasa visual cyber. Repo ini berstatus arsip belajar, bukan portfolio yang aktif dikembangkan.

Demo publik berjalan di [biodata-saya-one.vercel.app](https://biodata-saya-one.vercel.app/).

## Visualisasi

![Tampilan Hero](docs/readme/01-hero.svg)

*Hero dari demo publik.*

![Tampilan Skills](docs/readme/02-skills.svg)

*Skills dari demo publik.*

![Tampilan Timeline](docs/readme/03-timeline.svg)

*Timeline dari demo publik.*

![Tampilan Rainbow Mode](docs/readme/04-rainbow-mode.svg)

*Rainbow Mode dari demo publik.*

![Tampilan Mobile](docs/readme/05-mobile.svg)

*Mobile dari demo publik.*

Screenshot asli dari demo publik, diurutkan dari layar utama ke layar pendukung.

## Fitur Utama

### 1. Hero dan Navigasi Interaktif

- Typing animation dan parallax pada bagian pembuka.
- Navigasi smooth scrolling dengan hamburger menu untuk layar kecil.

### 2. Profil, Skills, dan Timeline

- Bagian about dengan animated counters.
- Skills dengan progress bar dan timeline perjalanan.

### 3. Efek dan Easter Egg

- Background particles, mouse trail, dan sound effects menurut README lama.
- Konami code membuka rainbow mode sebagai easter egg.

## Cara Memakai

1. Buka live demo dan gulir halamannya dari hero sampai timeline.
2. Arahkan kursor dan klik elemen interaktif untuk melihat efeknya.
3. Coba Konami code, atas atas bawah bawah kiri kanan kiri kanan B A, untuk rainbow mode.
4. Untuk versi lokal, buka `index.html` langsung di browser.

## Teknologi

| Bagian | Teknologi | Kegunaan |
|---|---|---|
| Halaman | HTML5 | index.html |
| Tampilan | CSS3 | style.css, tema gelap neon |
| Interaksi | JavaScript | script.js, animasi dan easter egg |
| Pustaka tampilan | Particles.js, Font Awesome, Google Fonts | Disebut pada README lama, verifikasi dari source |
| Deployment | Vercel | Domain biodata-saya-one.vercel.app |

## Arsitektur

Situs statis tiga file. `index.html` memuat struktur section, `style.css` mengatur tema futuristik dan responsifnya, dan `script.js` menangani animasi serta interaksi. Tidak ada backend atau database.

## Struktur Direktori

```text
Biodata-Saya/
├── index.html   # Struktur halaman
├── style.css    # Tema futuristik dan responsif
└── script.js    # Animasi dan interaksi
```

## Menjalankan Lokal

```bash
git clone https://github.com/RahmannCH/Biodata-Saya.git
cd Biodata-Saya
```

Buka `index.html` di browser modern. Tidak ada instalasi dan tidak ada environment variable.

## Status dan Batasan

- Status: arsip portfolio lama, isi profilnya potret masa pembuatan.
- README ini sengaja tanpa bagian kontak pribadi.
- Project lama ini dibuat dengan bantuan AI, sesuai pengakuan pada README sebelumnya.
- Klaim performa dan dukungan semua perangkat tidak dipertahankan tanpa bukti uji.

## Lisensi

MIT untuk kode, lihat file [LICENSE](LICENSE). Isi profil dan aset pribadi tidak ikut dilisensikan untuk dipakai ulang.
