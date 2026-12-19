<a id="top"></a>

# Pixel Room Desktop (Lively Wallpaper & Web Background)

![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla%20ES6+-F7DF1E?logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-CSS3-E34F26?logo=html5&logoColor=white)
![Storage](https://img.shields.io/badge/Persistence-IndexedDB%20%2B%20LocalStorage-4A90E2)
![Lively](https://img.shields.io/badge/Lively%20Wallpaper-Ready-8A2BE2)

> 🇬🇧 **English** | [🇹🇷 Türkçe](#-türkçe)

A high-performance, retro 16-bit pixel-art interactive desktop wallpaper built for **Windows Lively Wallpaper** and full-screen web browsers — with **zero external JS frameworks**.

## Features

1. **Interactive Wall Frame (Top Left):**
   - Supports images (`PNG`, `JPG`, `GIF`, `WebP`) and looping videos (`MP4`, `WebM`).
   - **IndexedDB Persistence:** Large media files remain saved locally even after restarts or refreshes.
   - Drag-and-drop or click to pick media, with hover controls to replace or reset.
2. **Corkboard / Sticky-Note To-Do List (Top Right):**
   - Nostalgic pushpin & post-it layout with custom pixel scrollbar.
   - Add tasks (`Enter` or `+`), toggle completion, and delete individual items.
   - Persisted via **LocalStorage**.
3. **Wall Shelf & Pixel Folders (Below Corkboard):**
   - 4 interactive archive folders: **Red Leather (Projects)**, **Green Study (Courses & Resources)**, **Blue (Notes & Docs)**, and **Vintage Book Stack (Personal Archive)**.
   - Attach local PC files (`PDF`, `PNG`, `JPG`, `TXT`, code, `ZIP`, etc.) via drag-and-drop or file picker (stored in **IndexedDB**) plus web URL bookmarks.
   - **Interactive Easter Eggs:** Swaying ivy plant with rustle sound, retro wooden desk clock (live system time + tick-tock audio), and retro analog camera (flash + 35mm shutter sound).
4. **Desk Notebooks / Quick Shortcuts (Bottom Left):**
   - Opens a retro OS modal with quick links (GitHub, Notes, Docs, Lo-Fi Music, etc.) and custom user-defined shortcuts.
5. **Trash Can (Bottom Right):**
   - Pixel-shake animation displaying a badge count of completed tasks; clears all completed to-dos in one click.
6. **Retro 8-Bit Sound Engine (Web Audio API):**
   - Synthesizes chiptune sound effects in-browser with zero external audio assets (toggleable from the bottom-right dock).
7. **Live Coordinate Calibrator:**
   - Accessible from the `⚙ CALIBRATION` dock button to reposition overlay components over a custom `background.png` using sliders and copy generated CSS variables.

## Installation & Usage

### Lively Wallpaper
1. Open **Lively Wallpaper**.
2. Drag and drop the `pixel-wallpaper` folder onto the Lively window (`LivelyInfo.json` configures it automatically), **or** choose **+ Add Wallpaper** and select `index.html`.

### Web Browser
Open `index.html` in Chrome, Edge, or Firefox and press **`F11`** for borderless 16:9 full-screen mode.

## Customizing Layout & Background

Place a custom `1920×1080` image named `background.png` in the folder and adjust CSS variables at the top of `style.css` (or use the live calibrator):

```css
:root {
  --frame-top: 8.5%;    --frame-left: 6.2%;   --frame-width: 22.0%;  --frame-height: 27.5%;
  --todo-top: 12.0%;    --todo-left: 73.0%;   --todo-width: 22.5%;   --todo-height: 32.5%;
  --shelf-top: 48.0%;   --shelf-left: 72.5%;  --shelf-width: 23.5%;  --shelf-height: 16.0%;
  --notebook-top: 74.0%;--notebook-left: 7.8%;--notebook-width: 16.5%;--notebook-height: 20.0%;
  --trash-top: 84.5%;   --trash-left: 68.5%;  --trash-width: 11.5%;  --trash-height: 15.0%;
}
```

## Performance
- **Zero JS dependencies** — pure Vanilla JavaScript (`app.js`, `sw.js`).
- No heavy canvas loops or idle `setInterval` timers; GPU-accelerated CSS transforms keep CPU usage near `0%–0.1%`.

---

## 🇹🇷 Türkçe

[⬆️ Back to English / İngilizce'ye Dön](#top)

Windows Lively Wallpaper veya tam ekran web tarayıcıları için tasarlanmış, retro 16-bit piksel temalı, yüksek performanslı ve etkileşimli masaüstü arka planı.

### Özellikler
1. **Duvardaki İnteraktif Çerçeve (Sol Üst):** Resim (`PNG`, `JPG`, `GIF`, `WebP`) ve döngüsel video (`MP4`, `WebM`) desteği; sürükle-bırak ve **IndexedDB** kalıcılığı.
2. **Mantar Pano / Post-It To-Do Listesi (Sağ Üst):** Görev ekleme, tamamlama, silme ve **LocalStorage** kalıcılığı.
3. **Duvar Rafı ve 4 Piksel Klasör:** Kırmızı (Projeler), Yeşil (Dersler & Kaynaklar), Mavi (Notlar & Belgeler) ve Eski Ciltli Kitap Seti (Kişisel Arşiv). Bilgisayardan dosya (`IndexedDB`) ve web linki ekleme. **Sürprizler:** Sarmaşık bitki, canlı retro saat ve flaşlı analog kamera.
4. **Masadaki Defterler / Kısayollar:** Retro işletim sistemi penceresi içinde dinamik web kısayolları.
5. **Çöp Kutusu:** Tamamlanmış görev sayacı ve tek tıkla temizleme.
6. **Retro 8-Bit Ses Motoru (Web Audio API):** Harici ses dosyası olmadan tarayıcı içi sentezlenen chiptune sesler.
7. **Canlı Koordinat Kalibratörü:** Özel `background.png` görseline göre bileşen konumlarını slider ile ayarlayıp hazır CSS kopyalama aracı.

### Kurulum
- **Lively Wallpaper:** `pixel-wallpaper` klasörünü Lively penceresine sürükleyip bırakın (`LivelyInfo.json` sayesinde otomatik tanınır) veya **+ Add Wallpaper** ile `index.html` dosyasını seçin.
- **Tarayıcı:** `index.html` dosyasını açıp **F11** ile tam ekran kullanın.

### Performans
Harici JS kütüphanesi (React, jQuery, Vue vb.) kullanılmamıştır; GPU hızlandırmalı CSS dönüşümleri ile arka planda minimum RAM ve **%0–%0.1 CPU** tüketir.
