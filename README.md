# Hirosaki Castle · 弘前城 — Four Seasons in Voxels

An interactive four-season voxel-art diorama of **Hirosaki-jō** in Aomori, Japan — cherry blossoms, lotus, autumn maples, and snow lanterns rendered across sixteen lighting moods.

Dibuat sebagai eksperimen visual interaktif: satu file HTML mandiri yang berjalan langsung di browser dengan **Three.js** dan **WebGL 2**.

## Fitur

- **4 musim** — Spring (sakura), Summer (teratai), Autumn (maple merah), Winter (lantern salju)
- **4 waktu pencahayaan × 4 musim = 16 suasana** — dari subuh hingga malam
- **5 preset kamera** untuk menjelajahi diorama kastil, gunung Iwaki, dan taman
- **Mode breeze** — angin lembut yang menggerakkan kelopak sakura dan dedaunan
- **Auto-orbit** untuk tur sinematik tanpa henti
- **Voxel 3D** yang dibangun prosedural — kastil, jembatan, pohon, dan lanskap

## Cara Menjalankan

1. Buka `index.html` di browser desktop modern (Chrome, Edge, Firefox, atau Safari) dengan **hardware acceleration** aktif.
2. Klik layar/pilih suasana untuk mulai menjelajah.
3. Atau lihat versi live di portofolio:  
   https://website-portofolio-eosin.vercel.app/ai-projects/hirosaki-castle.html

> **Catatan:** project ini memuat Three.js 0.170.0 dari CDN jsDelivr, sehingga membutuhkan koneksi internet saat pertama kali dibuka.

## Teknologi

- Three.js 0.170.0 (CDN jsDelivr)
- WebGL 2
- Vanilla JavaScript & CSS — tanpa build step, tanpa framework UI

## Struktur

```
index.html   # seluruh aplikasi: kode, gaya, dan logika diorama
```

---

© 2026 Faqihudin Ghilbani Akhmad
