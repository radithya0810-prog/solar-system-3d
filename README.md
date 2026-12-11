# Tata Surya 3D

Simulasi Tata Surya interaktif satu file (`solar-system.html`), dibuat dengan Three.js. Gravitasi Newton sungguhan (hukum Kepler), orbit elips, dan beberapa skenario "bagaimana jika" untuk belajar fisika orbit.

## Jalankan

Buka `solar-system.html` langsung di browser (butuh internet untuk memuat Three.js dari unpkg), atau lewat server statis:

```powershell
python -m http.server 8777
```

Lalu buka `http://localhost:8777/solar-system.html`.

## Fitur

- **Fisika**: gravitasi Newton Matahari (μ = 4π²·M), integrasi velocity-Verlet 16 sub-langkah per frame, periode dari sumbu semi-mayor (Kepler III).
- **Vektor**: panah hijau = kecepatan sesaat (linear terhadap |v|), panah biru = tarikan gravitasi (∝ 1/r², selalu ke pusat Matahari).
- **Panel planet**: jarak (AU + km), periode putaran, suhu, gravitasi relatif terhadap Bumi, status zona layak huni.
- **Zona layak huni**: cincin hijau, batas ∝ √L dengan L = M^3,5, ikut melebar/menyempit saat massa Matahari diubah.
- **Penanda perihelion/aphelion**: label "Terdekat & Tercepat" dan "Terjauh & Terlambat" beserta kecepatan km/s.
- **Bar kecepatan** semua planet (km/s), garis tengah = kecepatan edar.
- **Skenario "Bagaimana Jika..."**: Matahari 2× lebih berat, gravitasi mati, planet kehilangan kecepatan, normal/reset.
- **Slider massa Matahari** ×0,5–×2,0 (luminositas, suhu, dan zona layak huni ikut berubah).
- **Skala linear**: tampilan jarak proporsional murni (1 AU = 3 unit), Matahari dan glow ikut diperkecil.
- **Interaksi**: drag planet untuk memindahkan orbit, tabrakkan planet = hancur, klik planet untuk memilih.

## Kontrol

| Tombol | Fungsi |
| --- | --- |
| Drag planet | Pindahkan ke orbit lain |
| Klik planet | Pilih planet (panel + vektor) |
| `Space` | Jeda / lanjut |
| `M` | Buka / tutup panel |
| `R` | Reset orbit |
| `1x`–`4x` | Kecepatan simulasi |

## Catatan skala

Ukuran planet dan jarak di layar **tidak** memakai skala asli:

- Jarak default: `4 + 7·ln(1 + au)` (logaritmik, agar Neptunus tetap terlihat).
- Ukuran: `0,4·(r/6371)^0,4`.
- Mode "Skala asli (linear)": `3·au` per AU, tetap bukan skala asli.
