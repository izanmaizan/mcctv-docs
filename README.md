# MCCTV — Mobile & Web CCTV Sumatera Barat

Platform pemantauan kamera CCTV publik real-time untuk seluruh wilayah kota dan kabupaten di **Sumatera Barat**. Terdiri dari aplikasi berbasis web (progressive/responsive) dan aplikasi Android native (via Capacitor).

## Arsitektur & Teknologi

- **Frontend Core**: React 19, TypeScript, Vite 8
- **UI & Styling**: Tailwind CSS v4, DaisyUI v5, Lucide React
- **Mobile Wrapper**: Capacitor v8 (`com.mcctv.app`)
- **Streaming Protocol**: HLS (`hls.js`), Embedded YouTube Streams
- **Data Source**: JSON-based regional stream catalog (`/assets/streams.json`)

---

## Fitur Utama

1. **Region Picker (9 Wilayah Sumbar)**:
   - Kota Padang, Kab. Pesisir Selatan, Kota Solok, Kota Padang Panjang, Kota Bukittinggi, Kota Payakumbuh, Kab. Padang Pariaman, Kab. Padang Sidempuan, Koto Baru.
   - Status indikator aktif/offline secara real-time (`131 / 139` kamera aktif).
2. **Stream Player Lanjutan**:
   - Pemutaran HLS live stream & YouTube embed.
   - Kontrol interaktif: Zoom In/Out, Flip Horizontal, Rotate, Fullscreen, Navigation Next/Prev.
3. **Tampilan Fleksibel**:
   - Mode Grid (Card) dan Mode List (Daftar).
   - Pencarian kamera instan (`search filter`).
   - Dukungan penuh **Dark Mode** & Light Mode.
4. **Deteksi AI di Perangkat (Client-Side)**:
   - Model COCO-SSD (`lite_mobilenet_v2`) dimuat sekali lalu disimpan di memori; tidak ada backend.
   - **Detection**: toggle utama untuk mengaktifkan deteksi objek.
   - **Bounding Box**: toggle di samping Detection, mengaktifkan tampilan kotak tepi objek.
   - **Filter**: hanya muncul bila Bounding Box = ON, pilih kelas (orang, mobil, motor, bus, truk).
   - **Confidence**: rentang `20%–90%`, mengatur threshold minimal score deteksi.
   - **Score toggle**: ikon ✓/✕ di samping confidence, mengaktifkan/menonaktifkan label skor pada bounding box.
   - **Heatmap**: overlay berwarna gradien per sel grid (biru→kuning→oranye→merah) menunjukkan kepadatan orang. Toggle independen, hanya aktif bila ada orang terdeteksi.
   - **Heatmap Threshold**: kontrol +/- orang di bawah heatmap, tentukan banyak orang minimal untuk menampilkan heatmap.
5. **PWA & Android APK Native**:
   - PWA dengan manifest, service worker, ikon maskable, dan mode standalone.
   - Dibungkus Capacitor; StatusBar integrasi, Safe Area insets, icon launcher kustom.

---

## Tampilan Antarmuka (Screenshots)

Screenshot di bawah diambil dari versi web (viewport mobile). Tampilan identik dengan APK karena keduanya memakai source React yang sama.

### 1. Beranda (Light & Dark Mode)
Menampilkan statistik total kamera aktif dan 9 pilihan wilayah di Sumatera Barat.

<p align="center">
  <img src="docs/screenshots/01-beranda-light.png" width="32%" alt="Beranda Light">
  <img src="docs/screenshots/02-beranda-dark.png" width="32%" alt="Beranda Dark">
</p>

### 2. Daftar Kamera (Card & List View)
Navigasi ke dalam wilayah (contoh: Kota Solok) dengan pencarian dan pilihan tata letak grid kartu atau daftar.

<p align="center">
  <img src="docs/screenshots/03-daftar-kamera-kartu.png" width="32%" alt="Daftar Kamera Kartu">
  <img src="docs/screenshots/04-daftar-kamera-list.png" width="32%" alt="Daftar Kamera List">
</p>

### 3. Pemutar CCTV Live — Polos vs Deteksi AI
Kiri: player polosan. Kanan: deteksi AI aktif dengan kotak objek dan label skor.

<p align="center">
  <img src="docs/screenshots/05-player-plain.png" width="45%" alt="Player CCTV polosan">
  <img src="docs/screenshots/06-player-vision.png" width="45%" alt="Player CCTV dengan deteksi AI">
</p>

### 4. Kontrol Deteksi AI
Panel kontrol ringkas: toggle aktif, confidence, filter kelas, tombol skor ikon, dan ambang Aura.

<p align="center">
  <img src="docs/screenshots/07-player-controls.png" width="45%" alt="Kontrol deteksi AI">
</p>

---

## Cara Build & Pengembangan

### Web Development
```bash
# Install dependencies
npm install

# Jalankan dev server lokal
npm run dev

# Build produksi web
npm run build
```

### Android APK Build
```bash
# Sinkronisasi Capacitor Android
npx cap sync android

# Buka Android Studio untuk build APK / Run
npx cap open android
```

---

## Lisensi
MIT License © 2026 Izan Maizan