# Keraton Senja Jawa (Wayang & Gebyok Kertas) — Referensi Template Animasi 2.5D

Template referensi undangan digital berbasis **2.5D Multiplane Papercut Parallax** dengan tema budaya **Adat Jawa (Solo/Yogyakarta)** (**Sogan Keraton** & **Malam Kraton**). Dapat langsung dijalankan lewat `file://` (klik dua kali `index.html`) tanpa build step.

## Struktur Berkas

| Berkas | Fungsi |
|---|---|
| `index.html` | Sampul (`#dl-cover`), panggung `390×844` (`#dl-content`), pengalih tema, tombol musik, HUD kontrol timeline, dan container modal. |
| `css/stage.css` | Token palet `sogan` (*Sogan Keraton*) & `kraton` (*Malam Kraton*), `scroll-behavior: auto`, tata letak `dl-stage` / `dl-box` / `dl-frame`, HUD, dan modal. |
| `css/animations.css` | Animasi mikro GPU: sprite 2-frame `step-end` (`.jw-fr` Abdi Dalem & pasangan), langkah (`.jw-langkah`), ayunan Lampu Robyong & Janur (`.jw-ayun-atas`), napas (`.jw-napas`), kepak Perkutut (`.jw-kepak`), dan kabut gradasi (`.jw-kabut`). |
| `js/assets.js` | Aset SVG berlapis khas Jawa (*Prambanan Horizon*, *Mega Mendung*, *Joglo & Gebyok*, *Lampu Robyong*, *Janur Kuning*, *Paes Ageng Cunduk Mentul*, *Abdi Dalem Payung Songsong 2-frame*, *Krobongan*, *Kembar Mayang*, *Candi Prambanan Senja*, *Tirai Batik Parang*, *Gunungan Wayang*, *Melati Emas*). |
| `js/scene-data.js` | Konfigurasi `1060vh`, `bakeCurve()`, 5 babak (`0%–100%`), dan 9 layer transisi global daur ulang (`z=60..63`). |
| `js/timeline-engine.js` | Mesin interpolasi `sampleTl()`, *layer culling*, penskalaan `stageScale()`, *virtual auto-scroll*, dan sinkronisasi scroll manual. |
| `js/app.js` | Parameter tamu `?to=Nama+Tamu`, Web Audio API tangga nada *Gamelan Slendro*, pengalih tema, HUD, dan 5 modal interaktif penutup. |

## Ciri Khas Mekanik Template Ini

1. **Pendopo Joglo, Gebyok & Lampu Robyong**: Pada Babak 1, bingkai *Gebyok* membesar (`scale: 1 → 1.72`) menembus ke pelataran, sementara *Lampu Robyong* dan *Janur Kuning* berayun halus.
2. **Transisi Tirai Batik Parang + Gunungan Wayang (`z=60..63`)**: Dua tirai motif *Batik Parang* menutup di batas babak (`20.1%`, `42.1%`, `62.1%`, `82.1%`), disambut *Gunungan Wayang* pohon *Kalpataru* dan 6 kelopak Melati Emas.
3. **Penggantian Aset ke PNG/WebP**: Ganti string SVG di `js/assets.js` menjadi `<img src="assets/layer.webp" style="width:100%;height:100%;object-fit:cover;display:block">`.
