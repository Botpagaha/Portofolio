# design.md — Portofolio Glassmorphism Teal

Dokumen ini menjelaskan sistem desain portofolio (Next.js + Tailwind v4 + GSAP) supaya
tampilannya konsisten saat dikembangkan lebih lanjut, oleh manusia maupun AI.
Sumber kebenaran nilai ada di `src/app/globals.css`; dokumen ini merangkumnya.

---

## 1. Konsep

**Futuristic glassmorphism.** Panel kaca buram melayang di atas latar gelap bercahaya teal,
dengan kristal kaca dan orb cahaya di belakangnya. Kesan: modern, bersih, sedikit sci-fi,
tetap mudah dibaca.

Prinsip:
1. **Kedalaman lewat lapisan.** Latar (orb, kristal) → panel kaca → konten. Kaca harus
   selalu punya sesuatu berwarna di belakangnya agar efek blur terlihat.
2. **Cahaya hanya untuk hal penting.** Glow neon dipakai pada panel utama, tombol aksi,
   tautan aktif, dan fokus input. Jangan beri glow pada semua elemen.
3. **Keterbacaan di atas segalanya.** Setiap kaca diberi tint gelap agar teks tetap kontras
   di atas orb yang terang.
4. **Gerak seperlunya.** Animasi memperkuat hierarki, bukan hiasan; hanya `transform` dan
   `opacity`; semuanya mati di `prefers-reduced-motion`.

---

## 2. Token warna

Didefinisikan sebagai CSS variable di `:root` dan dipetakan ke Tailwind lewat `@theme inline`
(`bg-accent`, `text-muted`, dst.).

| Token | Nilai | Pemakaian |
|---|---|---|
| `--bg` | `#040f18` | Latar dasar (navy-teal sangat gelap) |
| `--fg` | `#eefcff` | Teks utama |
| `--muted` | `#b2cfd8` | Teks sekunder, deskripsi, label |
| `--line` | `rgba(140,255,245,.14)` | Garis pemisah halus |
| `--accent` | `#2de2e6` | Aksen utama (cyan-teal): tautan aktif, ikon, glow |
| `--accent-2` | `#38bdf8` | Aksen biru langit: ujung gradien |
| `--accent-3` | `#5eead4` | Aksen teal terang: awal gradien |
| `--glass-border` | `rgba(150,255,248,.2)` | Tepi semua panel kaca |
| `--glass-blur` | `20px` | Tingkat blur panel kaca |

**Gradien aksen:** `accent-3 → accent → accent-2` (kiri ke kanan) untuk teks beraksen
(`.text-gradient`) dan tombol solid (`.btn-gradient`, sudut 120°).

**Latar `<html>`** (bukan `<body>`, agar elemen ber-`z-index` negatif tetap terlihat):
tiga radial-gradient teal/biru di atas `--bg`, `background-attachment: fixed`.

**Orb** (`Background.tsx`): teal-500, cyan-500, sky-600; `blur(80px)`, `opacity .38`.
Jangan menaikkan opacity di atas ~0.45 karena teks di atas kaca jadi sulit dibaca.

---

## 3. Tipografi

| Peran | Font | Catatan |
|---|---|---|
| Display / judul | **Space Grotesk** 500–700 | `font-display`; judul besar `font-bold`/`font-semibold`, `tracking-tight` |
| Isi / UI | **Inter** 400–600 | `font-sans`; dimuat dari Google Fonts di `layout.tsx` |

Skala yang dipakai:

| Elemen | Ukuran |
|---|---|
| H1 hero | `clamp(2.1rem, 4.6vw, 4.2rem)`, UPPERCASE, `leading-[1.05]` |
| H2 section | `text-4xl` → `md:text-5xl`, `font-semibold` |
| H3 kartu | `text-xl`–`text-3xl` |
| Isi | `text-lg`, `leading-relaxed`, warna `muted` |
| Kicker (label kecil di atas judul) | `text-sm`, UPPERCASE, `tracking-[0.25em]`, warna `accent` |
| Label tombol | `text-xs/sm`, UPPERCASE, `font-semibold`, `tracking-wider` |

Kata kunci pada judul diberi `.text-gradient` (satu frasa per judul, jangan lebih).

---

## 4. Permukaan kaca

Semua panel memakai kelas utilitas di `globals.css`:

| Kelas | Dipakai untuk | Resep |
|---|---|---|
| `.glass` | Kartu & panel umum | Gradien putih 10%→2.5% + tint `rgba(4,16,26,.42)`, `backdrop-filter: blur(20px) saturate(170%)`, border `--glass-border`, bayangan dalam (highlight atas 24%) + bayangan jatuh |
| `.glass-glow` | Panel utama (hero, About, form, navbar) | Tambahan tepi neon `rgba(45,226,230,.38)` + glow `0 0 48px` |
| `.glass-pill` | Chip, input, tombol sekunder, ikon sosial | Versi ringan: blur 14px, tint `rgba(4,16,26,.3)` |
| `.glass-hover` | Kartu interaktif | Saat hover: border menjadi `rgba(45,226,230,.5)` + glow 36px |

Radius: panel besar `rounded-[2rem]`, kartu `rounded-3xl`, chip `rounded-full`,
tombol `rounded-xl`, navbar `rounded-2xl`.

Fallback: bila `backdrop-filter` tidak didukung, kaca diganti warna solid `rgba(8,26,40,.9)`.

---

## 5. Tombol

| Varian | Kelas | Pemakaian |
|---|---|---|
| Neon outline | `.btn-glow` | Aksi utama di panel (Lihat Proyek, Demo, Kirim Pesan, Unduh CV). Teks `accent`, border `accent/70`, glow luar + dalam |
| Solid gradien | `.btn-gradient` | Aksi paling penting per layar (CTA email, tombol Kontak di mobile). Teks gelap `#03121a` |
| Kaca sekunder | `.glass-pill` | Aksi pendamping (Hubungi Saya, Kode) |

Aturan: **satu aksi dominan per panel.** Label selalu UPPERCASE kecil dengan `tracking-wider`.

---

## 6. Elemen dekoratif

### Kristal kaca — `Crystal.tsx`
SVG polygon tiga bentuk: `cube`, `pyramid`, `gem`. Tiap sisi punya opasitas isi berbeda
(0.1–0.52) dengan gradien `#c8fbff → #2de2e6 → #1d6fd6`, stroke putih-cyan tipis, dan
`drop-shadow` cyan. Dipakai di dua tempat:
- **Hero** (di depan, tajam): 3 kristal dengan animasi masuk `back.out` + parallax mouse.
- **Latar** (`Background.tsx`, di belakang kaca, tampil buram): 4 kristal, parallax scroll.

### Heksagon skill
Dua lapis `.hex` (`clip-path` heksagon): lapisan luar bergradien = garis tepi (padding 1.5px),
lapisan dalam `#08202c/90` = isi. Ikon berupa glyph teks bergradien (bukan logo resmi).
Ukuran 80×92px (heksagon beraturan). Hover: naik 8px + skala 1.1.

### Bingkai browser mini (kartu proyek)
Jendela gelap `#04121c/85` berisi skeleton (titik, baris, 3 blok) di atas gradien warna
proyek. Ganti dengan screenshot asli bila sudah ada.

---

## 7. Layout & section

Kontainer: `mx-auto`, lebar maks `5xl` (konten padat), `6xl` (grid kartu), `7xl` (hero).
Padding horizontal `px-6` (mobile) → `md:px-12`. Jarak vertikal section `py-28` → `md:py-40`.
Judul section selalu **rata tengah** (`SectionTitle`: kicker + H2 + frasa gradien).

| # | Section | id | Isi |
|---|---|---|---|
| 1 | Hero | `top` | Grid 2 kolom (`1.1fr / 1fr`). Kiri: panel kaca-glow berisi badge, H1, intro, 2 tombol. Kanan: foto dalam bingkai kaca, kartu profil & kartu teknologi mengambang, 3 kristal |
| 2 | Tentang | `tentang` | Satu panel kaca-glow: foto (240px) + bio + 3 statistik + tombol CV |
| 3 | Proyek | `proyek` | **Pin + geser horizontal** di desktop. Kartu 860px: pratinjau 46% kiri, teks kanan. Progress bar gradien di bawah. Mobile: ditumpuk vertikal |
| 4 | Skill | `skill` | Satu panel kaca berisi grid heksagon (wrap, rata tengah) |
| 5 | Layanan | `layanan` | 3 kartu: ikon SVG garis 1.6px dalam kotak kaca, judul, deskripsi |
| 6 | Alur Kerja | `proses` | 5 langkah; desktop horizontal dengan garis penghubung yang terisi saat scroll, mobile vertikal |
| 7 | Testimoni | `testimoni` | 3 kartu kutipan + avatar inisial |
| 8 | Kontak | `kontak` | Form (nama, email, pesan) + tombol Kirim/CV, strip CTA email "magnetik", footer |

**Navbar:** kaca-glow melayang `top-4`, maks `6xl`. Tautan UPPERCASE kecil; tautan aktif
(IntersectionObserver) mendapat garis neon di bawahnya. Di bawah `lg` tautan disembunyikan,
tersisa logo + tombol Kontak.

**Breakpoint:** `sm 640` (kartu mengambang hero muncul), `md 768` (pin horizontal & layout
dua kolom aktif), `lg 1024` (grid hero 2 kolom, tautan navbar tampil).

---

## 8. Gerak (GSAP)

Semua animasi dibungkus `gsap.matchMedia()` dan hanya jalan pada
`prefers-reduced-motion: no-preference`. Plugin: ScrollTrigger + `useGSAP` (cleanup otomatis).
Smooth scroll: Lenis, disambung ke ticker GSAP (`SmoothScroll.tsx`).

| Efek | Detail |
|---|---|
| Intro hero | Timeline `power4.out`: panel naik → kata judul naik dari mask (`yPercent 115`, stagger .07) → teks/tombol fade-up → foto → kartu → kristal (`back.out(1.6)`) |
| Hero keluar | `.hero-inner` bergeser −8% & memudar ke 0.25 (scrub) |
| Parallax mouse | Elemen `.parallax` dengan `data-depth` 0.035–0.08 bergerak berlawanan arah kursor (`quickTo`, 0.9s) — hanya perangkat mouse |
| Reveal scroll | `useReveal`: elemen `[data-reveal]` naik 48px + fade, 0.9s `power3.out`, sekali, trigger `top 88%`; `data-delay` untuk berurutan |
| Pin proyek | Track bergeser `-(scrollWidth − innerWidth)`, `scrub: 1`, `pin: true`, hanya ≥768px |
| Garis proses | `scaleX 0→1` terikat scroll (desktop) |
| Latar | Orb: keyframe `drift-a/b/c` 18–26s; kristal & kartu: keyframe `bob` 6–9s; elemen `data-speed` bergeser vertikal mengikuti scroll |
| Kursor kustom | Titik 12px `mix-blend-difference`, membesar ×3.5 di atas tautan/tombol — hanya mouse |
| Progress scroll | Garis 3px `accent` di puncak halaman |
| Tombol CTA | "Magnetik": mengikuti mouse dalam area sekitarnya (×0.2/0.3) |

Aturan: durasi 0.6–1.2s, easing `power3/power4.out`; animasikan hanya `transform` dan `opacity`.

---

## 9. Aksesibilitas

- Semua animasi & kursor kustom nonaktif pada `prefers-reduced-motion: reduce`.
- Elemen dekoratif (orb, kristal, garis) memakai `aria-hidden`.
- Input form memiliki `aria-label`; ikon sosial punya `aria-label` penuh.
- Kontras: teks utama `#eefcff` dan sekunder `#b2cfd8` di atas kaca bertint gelap.
  Cek ulang setiap mengubah opacity orb atau tint kaca.
- Fokus input: border + glow `accent` (jangan dihilangkan tanpa pengganti).
- Bahasa dokumen `lang="id"`.

---

## 10. Do & Don't

**Do**
- Letakkan kaca di atas latar berwarna; pertahankan tint gelap pada kaca.
- Satu frasa gradien per judul, satu aksi dominan per panel.
- Pakai `.glass-glow` hanya untuk panel yang ingin ditonjolkan.
- Uji teks di atas posisi orb paling terang setelah mengubah warna latar.

**Don't**
- Jangan menumpuk `backdrop-filter` bertingkat (kaca di dalam kaca besar) di perangkat
  lemah; satu level kaca di dalam panel cukup (chip/pill).
- Jangan menaikkan opacity orb di atas ~0.45 atau menghapus tint gelap kaca.
- Jangan menganimasikan `width/height/top/left`; gunakan `transform`/`opacity`.
- Jangan menaruh `background` solid di `<body>` — orb ber-`z-index` negatif akan tertutup.
- Jangan memakai warna di luar palet teal–cyan–biru; hindari merah muda/ungu pekat.

---

## 11. Peta file

| Hal | File |
|---|---|
| Token, kelas kaca, tombol, keyframe | `src/app/globals.css` |
| Semua konten & data | `src/lib/data.ts` |
| Registrasi GSAP | `src/lib/gsap.ts` |
| Hook reveal scroll | `src/lib/useReveal.ts` |
| Latar (orb + kristal) | `src/components/Background.tsx`, `Crystal.tsx` |
| Foto/monogram | `src/components/Avatar.tsx` (membaca `public/photo.jpg`) |
| Section | `Hero`, `About`, `Projects`, `Skills`, `Services`, `Process`, `Testimonials`, `Contact` di `src/components/` |
| Judul section seragam | `src/components/SectionTitle.tsx` |
