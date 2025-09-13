# 🎨 Template Website Creative Agency

Template website profesional satu halaman untuk studio kreatif atau agensi, dengan desain premium dan fitur modern.

![Preview](https://images.unsplash.com/photo-1499951360447-b19be8fe80f5?auto=format&fit=crop&w=1200&q=80)

## ✨ Fitur Utama

- **🎨 Desain Premium** - Efek glassmorphism & gradien neon
- **📱 Responsif Penuh** - Optimal di desktop, tablet, dan mobile
- **💬 Integrasi WhatsApp** - Komunikasi langsung dengan klien
- **🖼️ Lightbox Gallery** - Portfolio interaktif
- **📧 Formulir Kontak** - Dengan fungsi download brief
- **⚡ SEO Optimized** - Meta tags dan schema markup
- **🎭 Animasi Halus** - Pengalaman pengguna yang lebih baik
- **🔧 Mudah Dikustomisasi** - Sistem konfigurasi terpusat

## 🚀 Cara Mulai

### 1. Download Template

```bash
# Download file index.html
# atau clone repository jika tersedia
```

### 2. Konfigurasi Dasar

Edit bagian konfigurasi di dalam file HTML:

```html
<script>
window.AGENCY = {
  COMPANY_NAME: 'Nama Perusahaan Anda',
  TAGLINE: 'Tagline perusahaan Anda',
  EMAIL: 'email@perusahaananda.com',
  WHATSAPP: '6281234567890', // Format internasional tanpa tanda +
  LOGO: 'https://url-gambar-logo-anda',
  SOCIAL: {
    instagram: 'https://instagram.com/username',
    linkedin: 'https://linkedin.com/company/username',
    behance: 'https://behance.net/username'
  }
};
</script>
```

### 3. Deploy ke Hosting

Upload file `index.html` ke hosting website Anda.

## 🎨 Kustomisasi

### Mengubah Warna

Edit variabel warna di bagian `tailwind.config`:

```javascript
tailwind.config = {
  theme: {
    extend: {
      colors: {
        bg: '#0b0f14',          // Background utama
        panel: '#0f1720',       // Warna panel
        neonStart: '#7C3AED',   // Awal gradien neon
        neonEnd: '#06B6D4',     // Akhir gradien neon
        accent: '#FF6B6B'       // Warna aksen
      }
    }
  }
}
```

### Menambah Portfolio

Tambahkan item portfolio baru:

```html
<article class="group card overflow-hidden cursor-pointer" 
         data-full="url-gambar-besar" 
         data-title="Judul Proyek">
  <img src="url-gambar-thumbnail" class="w-full h-56 object-cover" alt="">
  <div class="p-4">
    <div class="text-xs text-slate-400">Kategori • Tahun</div>
    <h4 class="mt-2 font-semibold">Nama Proyek</h4>
    <p class="text-slate-400 mt-2">Deskripsi singkat proyek.</p>
  </div>
</article>
```

### Mengubah Layanan

Edit kartu layanan di bagian Services:

```html
<div class="card p-6 fade-in">
  <div class="flex items-center gap-3">
    <div class="p-3 rounded-md bg-gradient-to-tr dari-warna-ke-warna">
      <i class="fas fa-icon-name"></i>
    </div>
    <div>
      <h4 class="font-semibold">Nama Layanan</h4>
      <p class="text-slate-400 mt-1">Deskripsi layanan.</p>
    </div>
  </div>
</div>
```

## 📞 Integrasi WhatsApp

Template sudah terintegrasi dengan fitur-fitur WhatsApp:

- **Tombol Chat** - Langsung terhubung ke WhatsApp
- **Formulir Otomatis** - Data terkirim via WhatsApp
- **Download Brief** - Unduh data formulir sebagai file teks

## 🔍 Optimasi SEO

Template sudah termasuk:

- ✅ Meta tags description dan keywords
- ✅ Open Graph tags untuk media sosial
- ✅ Schema markup (Organization)
- ✅ Alt text pada semua gambar
- ✅ Struktur heading yang semantic

## 📱 Responsivitas

| Device | Breakpoint | Status |
|--------|------------|--------|
| Desktop | 1200px+ | ✅ Optimal |
| Tablet | 768px - 1199px | ✅ Optimal |
| Mobile | < 768px | ✅ Optimal |

## 🛠️ Teknologi

- [Tailwind CSS](https://tailwindcss.com/) - Framework CSS utility-first
- [Google Fonts](https://fonts.google.com/) - Font Inter & Playfair Display
- [Font Awesome](https://fontawesome.com/) - Ikon library
- [Unsplash](https://unsplash.com/) - Gambar placeholder

## 📁 Struktur File

```
project-folder/
├── index.html          # File utama
└── assets/            # Folder untuk assets (jika ada)
    ├── images/        # Gambar custom
    └── documents/     # Dokumen tambahan
```

## ❓ FAQ

### Bagaimana cara mengganti gambar?
Ganti URL pada atribut `src` di tag `<img>` dengan URL gambar Anda.

### Bagaimana menambah halaman baru?
Template ini adalah single page. Untuk halaman tambahan, buat file HTML baru.

### Apakah template ini gratis?
Ya, template ini gratis untuk penggunaan personal dan komersial.

## 📄 Lisensi

Template ini bebas digunakan untuk proyek personal dan komersial. Attribution tidak wajib tetapi sangat dihargai.

## 🤝 Dukungan

Dikembangkan oleh [MHTeams](https://mhteams.my.id). Untuk pertanyaan dan dukungan, silakan hubungi kami.

---

**⚠️ Catatan Penting**: Pastikan untuk mengganti semua placeholder text dan gambar dengan konten asli sebelum publish website.