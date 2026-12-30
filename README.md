# Final Project Pemodelan 3D


| Anggota | Nama | NRP |
| :--- | :---: | ---: |
| 1 | Seifeldein Akbar | 5054241032 |
| 2 | Nazhif Berlian Nashrullah | 5054241035 |
| 3 | Mohammad Akmal Fayyazi | 5054241045 |

Film animasi sinematik 3D berdurasi satu menit yang dibuat di Blender untuk Final Project mata kuliah Pemodelan 3D, Institut Teknologi Sepuluh Nopember (ITS).

![Cuplikan film: pengejaran Aston Martin DB5](docs/images/chase.jpg)

## Konsep

James Bond menyusup ke sebuah kompleks kastil, menghadapi penjaga, menuruni tangga menuju bunker dan membuka brankas. Aksi berlanjut ke pengejaran Aston Martin DB5. Proyek memadukan pemodelan environment, animasi karakter, kamera sinematik, pencahayaan, efek visual dan tata suara dalam satu alur film.

## Proses Pemodelan 3D

| Tampilan Blender | Hasil render |
| :---: | :---: |
| ![Model kastil di Blender](docs/images/castle-blender.png) | ![Kastil hasil render](docs/images/castle-render.jpg) |
| ![Assembly brankas di Blender](docs/images/vault-blender.png) | ![Brankas hasil render](docs/images/vault-render.jpg) |

- **Kastil dan jembatan:** blockout untuk menentukan skala dan jalur karakter, pemodelan modular, serta penerapan material permukaan.
- **Radar dan gerbang:** pengulangan geometri radial atau panel, pemisahan mesh, serta penempatan pivot untuk pergerakan.
- **Tangga bunker dan brankas:** pengulangan modul pijakan, penyusunan geometri konsentris dan pengaturan sumbu rotasi mekanisme pengunci.
- **Kendaraan:** pengaturan hierarki bodi dan roda, pivot roda, dan drive rig untuk mengontrol gerakan DB5 serta SUV.

## Proses Animasi

| Rigging karakter | Pencahayaan bunker |
| :---: | :---: |
| ![Armature karakter di Blender](docs/images/character-rig.png) | ![Lighting pada tangga bunker](docs/images/lighting.jpg) |
| **Efek ledakan** | **Sound design** |
| ![Ledakan radar pada hasil render](docs/images/explosion.jpg) | ![Timeline audio Blender](docs/images/sound-design.png) |

- **Rigging dan animasi:** retargeting animasi Mixamo, penyesuaian keyframe dan koreksi kontak kaki serta posisi properti.
- **Camera movement:** keyframe posisi dan rotasi untuk tracking dan dolly shot, dengan evaluasi framing per adegan.
- **Lighting:** penempatan sumber cahaya serta pengaturan intensitas, warna cahaya dan roughness material.
- **Visual effects:** animasi pecahan, flash ledakan, serta cache volume asap.
- **Sound design:** penyusunan dan sinkronisasi efek langkah, tembakan, mesin, narasi dan musik pada timeline.

## Hasil dan Optimasi

| Spesifikasi video final | Nilai |
| --- | --- |
| Durasi | 60 detik |
| Resolusi | 1920 × 1080 (Full HD) |
| Frame rate | 24 fps |
| Jumlah frame | 1.440 |
| Render engine utama | EEVEE |
| Format | MP4 |

Optimasi dilakukan menggunakan penyederhanaan vegetasi, instancing objek berulang, cache volume asap, dan rendering per frame agar proses dapat dilanjutkan ketika terhenti. Dalam pengujian optimasi sebelumnya, jumlah poligon vegetasi berkurang dari 103,71 juta menjadi 15,91 juta (84,7%). Kendala utama adalah kompleksitas environment, retargeting rig, clipping antarobjek, sinkronisasi audio, dan keterbatasan waktu render.

## Struktur Proyek

Struktur paket pengumpulan yang direncanakan:

```text
James Bond 007/
├── James Bond.blend
├── James Bond.mp4
├── Assets/
│   ├── Overlays/
│   └── Smoke/
├── Audio/
│   └── Stems/
└── Documentation/
```

Untuk membuka proyek secara lengkap, clone repository dengan Git LFS, jalankan `git lfs pull`, lalu buka `James Bond 007/James Bond.blend` di Blender. Pertahankan susunan folder aset dan audio agar referensi file relatif tetap dapat diakses. Kelengkapan paket bergantung pada kontribusi seluruh anggota kelompok.

## Tim

- Nazhif Berlian Nashrullah
- Fayyazi
- Seif

## Kredit Aset dan Referensi

Model karakter James Bond (hughestech), prajurit Tactical Soldier 02 (Dolphin Studio), dan properti senjata Weapons Sampler (Akuyzer) berasal dari aset pihak ketiga. Animasi karakter memanfaatkan Adobe Mixamo. Referensi teknis: [Blender Manual](https://docs.blender.org/manual/en/latest/), [Mixamo](https://www.mixamo.com/), serta dokumentasi kredit aset dan audio pada paket proyek. 

Seluruh gambar di README merupakan cuplikan render akhir atau tampilan model/pengaturan dari file Blender proyek.
