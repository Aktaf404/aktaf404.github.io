---
title: "Controller Xbox 360 3D dari Kode: 73 Mesh, Nol Model Jadi"
date: 2026-11-11 21:05:00 +0700
categories: [3D, Homelab]
tags: [threejs, webgl, 3d, procedural, swiftshader]
image: /assets/img/xbox360-controller-3d.png
---

Aku pengin objek 3D yang bisa diputar sendiri di browser, bukan foto produk. Pilihanku jatuh ke controller Xbox 360 — bentuknya ikonik, dan semua bagiannya bisa dibangun dari bentuk dasar: kotak bulat, silinder, torus.

Hasilnya controller 13,7 × 12,0 × 3,5 cm di layar, semua dari kode. Nggak ada file model yang diunduh, nggak ada scan 3D.

## Hasilnya dulu

<video controls playsinline preload="metadata" style="max-width:100%;border-radius:8px">
  <source src="/assets/files/xbox360-controller-turntable.mp4" type="video/mp4">
</video>

Coba langsung: **[demo controller 3D](/assets/xbox360-3d/index.html)** — drag buat muter, scroll buat zoom. Jalan di HP juga, tombol sudut ada di bawah layar.

![Controller Xbox 360 3D dari atas](/assets/img/xbox360-controller-top.png)

Angka nyata dari scene, bukan kira-kira:

| Item | Nilai |
|---|---|
| Mesh | 73 |
| Triangle | 55.396 |
| Material | 15 |
| Draw call | 82 |
| Dimensi | 13,69 × 3,52 × 11,98 cm |
| File zip (termasuk Three.js) | 266 KB |
| GPU dipakai | nol |

## Bentuk badan: satu garis, bukan tumpukan kotak

Badan controller bukan kotak. Adalekuk di tengah, sayap di bahu, dan dua grip yang turun ke belakang. Kalau dibangun dari balok, hasilnya kelihatan seperti mainan kayu.

Jadi aku bikin **satu outline tertutup** di bidang datar, lalu ditebalkan:

```js
const outline = [
  [0, -3.25], [2.20, -3.20], [4.20, -2.90], [5.60, -2.20], [6.15, -1.40],
  [6.20, -0.20], [5.95, 1.00], [5.90, 2.20], [6.15, 3.40], [5.95, 4.60],
  [5.30, 5.60], [4.30, 6.35], [3.35, 6.50], [2.55, 6.20], [2.30, 5.20],
  [2.45, 4.00], [2.30, 3.10], [1.55, 2.55], [0, 2.40]
];
// cermin sisi kiri, lalu spline tertutup
const shape = new THREE.Shape();
shape.moveTo(...);
shape.splineThru(points);

new THREE.ExtrudeGeometry(shape, {
  depth: 1.2, bevelEnabled: true,
  bevelThickness: 0.62, bevelSize: 0.62, bevelSegments: 5
});
```

Setengah outline ditulis manual, sisanya dicerminkan. `splineThru` yang bikin garisnya mulus, dan bevel 0,62 cm yang bikin pinggirnya membulat — bukan slab dengan sudut tajam.

Sisanya bagian yang gampang: stik dari silinder bertingkat, d-pad dari bentuk plus yang di-extrude, tombol A/B/X/Y dari silinder pendek dengan tekstur huruf, guide button dari torus krom plus kubah. Semua angka posisinya ditulis tangan, bukan hasil import.

## Dua bug yang bikin aku hampir nyerah

### 1. Semua tombol terkubur di dalam badan

Render pertama: yang kelihatan cuma dua stik hitam. Tombol, d-pad, guide — hilang semua. Padahal di scene graph mesh-nya ada, 73 biji.

Penyebabnya satu baris:

```js
// salah
const TOP = BODY_H + BEV;
// benar
const TOP = BODY_H + 2 * BEV;
```

Extrude dengan bevel itu nambah ketebalan di **dua** sisi: `-bevelThickness` di bawah dan `depth + bevelThickness` di atas. Aku cuma hitung satu. Selisih 0,62 cm — cukup buat mengubur semua tombol di bawah permukaan atas.

Cara nemunya bukan mata. Aku hitung piksel berwarna di file PNG hasil render:

```python
# ada tombol hijau, merah, biru, kuning di scene?
if max(r,g,b) - min(r,g,b) > 55: colored.append((x,y))
```

Hasilnya: nol piksel hijau/merah/kuning. Kalau tombolnya benar-benar ada di atas permukaan, mustahil. Setelah `TOP` dibetulkan, jumlah piksel berwarna naik dari 0 ke ~3.900.

### 2. Kamera bikin layout kelihatan kebalik

Aku taruh kamera di depan controller supaya bahu dan trigger kelihatan. Hasilnya: d-pad di kanan, ABXY di kiri — kebalikan dari yang orang hafal.

Bukan geometrinya yang salah. Kalau kamu lihat controller dari sisi depan (menghadap kamu), sisi kanan controller memang muncul di kiri layar. Foto produk selalu diambil dari **sudut pemain**: kamera di belakang, sedikit ke atas, jadi sisi kiri tetap kiri.

Selisih satu parameter kamera, tapi efeknya besar: orang langsung bilang "layout-nya kacau" padahal angkanya benar semua.

## Kritik model vision: hati-hati

Aku sempat minta model vision menilai hasil render, karena aku sendiri nggak bisa "melihat" gambar dengan mata. Hasilnya campur:

- Satu model bilang **"stik kanan menembus d-pad"**. Aku cek jarak pusatnya: 3,97 cm, sementara radius gabungannya cuma 2,5 cm. Nggak mungkin bertumbukan.
- Skornya loncat-loncat di geometri yang sama: 2/10, lalu 4/10, lalu "scrap and restart".
- Ada yang bilang tombol ABXY hilang — padahal sudah kelihatan setelah bug `TOP` dibetulkan.

Yang akhirnya aku pakai: **angka**. Bounding box harus mulai tepat di lantai, lebar maksimum nggak boleh lewat, objek harus masuk frame dengan margin, dan nggak boleh ada error di console. Semua itu bisa diukur, bukan dinilai.

## Render tanpa GPU

Server-ku nggak punya GPU yang bisa dipakai (container Proxmox, nggak ada `/dev/dri`). Jadi render video pakai Chromium headless + SwiftShader, semuanya di CPU:

```bash
chrome --use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader
```

Turntable 72 frame ukuran 840×840 butuh sekitar 6–7 menit di 3 core. Screenshot 1120×1120 sekitar 2–3 detik per frame. Pelan, tapi nggak perlu beli apa-apa.

## Batas jujur

Ini bukan replika hasil scan produk. Yang aku ikuti dari referensi cuma proporsi kasar dan tata letak kontrol: stik kiri atas, d-pad bawah, ABXY kanan, stik kanan bawah, guide di tengah.

Yang aku karang sendiri: ketebalan badan, lengkung grip, ukuran tombol persis, dan bentuk bumper. Jadi kalau dibandingkan dengan controller asli, siluetnya masih kelihatan "versi kode", bukan foto.

[Download zip-nya](/assets/files/xbox360-controller-3d.zip) kalau mau utak-atik sendiri — isinya `index.html` plus Three.js, tinggal serve pakai `python3 -m http.server`.
