# 🎓 Website MTs Nurul Fajri

Versi ini dibuat mengikuti desain Canva referensi kamu: header dengan dropdown menu, hero foto gedung sekolah, 4 kartu fitur yang "menumpuk" di atas hero, bagian Tentang + Pengumuman Terbaru, Berita, dan Footer hijau 3 kolom.

---

## 📋 Struktur File

```
mts-nurul-fajri-website/
├── index.html
├── style.css
├── script.js
├── README.md
└── images/
    └── logo.webp   ← logo asli sekolah sudah dipasang
```

---

## 📸 PENTING: Ganti Foto Placeholder

Karena saya belum punya foto asli gedung sekolah & kegiatan siswa, di beberapa tempat saya pasang **kotak placeholder bertuliskan "Ganti dengan foto..."**. Ini yang perlu kamu isi:

| Lokasi | Nama file yang dicari di kode | Ukuran ideal |
|---|---|---|
| Hero (background) | `images/gedung-sekolah.jpg` | 1600×900px |
| Tentang MTs Nurul Fajri | `images/kegiatan-siswa.jpg` | 800×600px |
| Berita 1 (Lomba 17 Agustus) | `images/berita-1.jpg` | 600×400px |
| Berita 2 (PPDB) | `images/berita-2.jpg` | 600×400px |
| Berita 3 (Program) | `images/berita-3.jpg` | 600×400px |

**Cara pasang foto hero (background gedung sekolah):**

1. Simpan foto ke folder `images/` dengan nama `gedung-sekolah.jpg`
2. Buka `style.css`, cari class `.hero-photo`, ganti baris `background:` menjadi:
```css
.hero-photo {
    background: url('images/gedung-sekolah.jpg') center/cover no-repeat;
}
```
3. Hapus baris `<span class="photo-placeholder-label">...</span>` di `index.html` bagian hero.

**Cara pasang foto Tentang & Berita:**

Di `index.html`, ganti `<div class="photo-placeholder">...</div>` atau `<div class="news-photo">...</div>` dengan tag `<img>` biasa, contoh:
```html
<img src="images/kegiatan-siswa.jpg" alt="Kegiatan siswa" style="width:100%;height:100%;object-fit:cover;border-radius:14px;">
```

---

## 🎨 Warna & Font

```css
--yellow: #F5B914;   /* kuning emas, tombol & aksen */
--green:  #1B5E3F;   /* hijau tua, header pengumuman & footer */
--cream:  #FBF7EC;   /* background section berita */
```

Font: **Poppins** (judul) + **Inter** (teks) — dimuat otomatis dari Google Fonts, butuh koneksi internet saat dibuka di browser.

---

## 🔧 Update Konten Teks

- **Menu dropdown** (Profil, Akademik, Kesiswaan) → cari `<div class="dropdown">` di `index.html`, isi link asli nanti.
- **Pengumuman** → cari `<ul class="announcement-list">`, tiap `<li>` satu pengumuman.
- **Berita** → cari `<article class="news-card">`, copy blok ini untuk tambah berita baru.
- **Kontak/Footer** → sudah otomatis terisi dari data kamu (alamat, nomor Aik, email).

---

## 🚀 Cara Melihat Hasilnya

1. Buka folder project di VSCode
2. Klik kanan `index.html` → **Open with Live Server**
3. Browser terbuka otomatis menampilkan website

---

## 🚀 Deploy Gratis (GitHub Pages)

```bash
git add .
git commit -m "Update desain sesuai referensi Canva"
git push origin main
```
Lalu di GitHub → **Settings → Pages** → pilih branch `main` → Save. Website online di `https://username.github.io/mts-nurul-fajri-website`.

---

**MTs Nurul Fajri** — Jl. Cisepat-Gunungbatu, Kp. Tegallega, Desa Jayapura, Kec. Cidaun, Cianjur 43275 · 0823-1047-1175 (Thoriq al-fath) · madrasahtsanawiyahnurulfajri@gmail.com
