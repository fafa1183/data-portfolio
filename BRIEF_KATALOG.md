# BRIEF — Landing Page Jasa Katalog Perpustakaan (execute exactly as written)

Project folder: /home/hatch/workspace/data-portfolio-site
Build ONE new file: katalog.html in the same folder.
Do NOT modify index.html or any other existing file.

## What this page is

A single-purpose sales landing page (Bahasa Indonesia) for a library cataloguing
service: "Jasa Katalogisasi & Klasifikasi DDC Perpustakaan" — messy library
catalogues turned into clean, standard, SLiMS-ready records.
Visitors come from Fastwork / LinkedIn / Lynk and must end at one action:
order via Fastwork or email.

## Design — same family as index.html V8 (read it first for the system)

- Paper white #FAFAF8, ink #141414, ONE accent deep teal #0E5F56; dark theme
  #101211 / #EDEDE6 / accent #3EC6B4, with the same dark-mode toggle behaviour.
- Fonts: Space Grotesk (display), Inter (body), JetBrains Mono (labels/prices).
- Hairline rules, square corners, oversized headline, uppercase micro-labels.
- Single self-contained HTML file, inline CSS/JS, Google Fonts allowed.
- Fully responsive, mobile-first, tap targets ≥44px, prefers-reduced-motion respected.

## Content (locked — use exactly, Bahasa Indonesia)

Header: PORTFAFA · JASA KATALOG (link back to index.html) + EN/ID NOT needed — ID only.

1. HERO
   Label: JASA KATALOGISASI PERPUSTAKAAN
   Headline: "Katalog berantakan masuk — katalog rapi standar DDC keluar."
   Sub: Katalogisasi & klasifikasi DDC untuk perpustakaan sekolah, kampus, dan
   komunitas. Hasilnya bersih, konsisten, dan siap impor ke SLiMS.
   Buttons: LIHAT PAKET (scroll to #paket) + BUKA DEMO INTERAKTIF
   (https://portfafa.eu.cc/demo.html)
   Stats row: 9.692 baris data terverifikasi · 1.653 rekod katalog · akurasi QC 100%

2. BEFORE/AFTER slider (reuse the V8 slider component, images V2_1a_Katalog_Sebelum.jpg
   and V2_1b_Katalog_Sesudah.jpg, badges SEBELUM · MENTAH / SESUDAH · TERVERIFIKASI)

3. YANG ANDA TERIMA — one sample record card showing the fixed field order:
   Judul → Edisi → Penerbit → Halaman → Monograf → Keywords → Nomor DDC,
   plus bullet points: tajuk & deskripsi bibliografis konsisten; nomor klasifikasi
   DDC tervalidasi; format siap impor SLiMS (CSV); laporan QC per batch.

4. PAKET (#paket) — three cards:
   - 100 Judul — Rp149.000 — katalogisasi + DDC, format CSV siap SLiMS
   - 500 Judul — Rp499.000 — (badge TERPOPULER) same scope, prioritas antrean
   - 1.000 Judul — Rp899.000 — same scope, prioritas antrean, laporan QC lengkap
   Add-on strip: Instalasi & penyiapan SLiMS +Rp99.000
   Note: Harga Fastwork mulai Rp119.000 untuk paket perkenalan — tombol tiap kartu:
   PESAN VIA FASTWORK → https://fastwork.id/user/v9phnd4s

5. CARA KERJA — 3 steps: 01 Kirim daftar/foto katalog Anda · 02 Kami katalogkan &
   klasifikasikan (QC dua lapis) · 03 Terima CSV rapi + laporan, siap impor SLiMS.

6. FAQ — 4 items (accordion, same as V8):
   - Format file apa yang saya terima? (CSV siap impor SLiMS + PDF laporan QC)
   - Saya belum pakai SLiMS, bisa? (Bisa — ada add-on penyiapan SLiMS +Rp99.000)
   - Berapa lama pengerjaannya? (100 judul ±3 hari kerja; paket besar menyesuaikan antrean)
   - Datanya dari foto/scan, bisa? (Bisa — kirim foto atau scan yang terbaca)

7. CTA + FOOTER: PESAN VIA FASTWORK button + KIRIM EMAIL
   (mailto:ongisnadefafa@gmail.com) + link "Kembali ke portofolio" → index.html.
   Footer line: © 2026 Mochammad Nur Fakhruddin — Malang, Jawa Timur.

Rules: no testimonials, no fake numbers beyond the stats given, no stock photos,
no contact form. Images allowed: V2_1a_Katalog_Sebelum.jpg, V2_1b_Katalog_Sesudah.jpg,
Porto_1_Katalog.jpg (in section 3 as proof plate).

## After building

- Take screenshots (desktop 1440 + mobile 390, light theme) into qc-katalog/.
- Report: file size, sections built, any locked content you could NOT use and why.
Do not ask questions. Just execute and report.
