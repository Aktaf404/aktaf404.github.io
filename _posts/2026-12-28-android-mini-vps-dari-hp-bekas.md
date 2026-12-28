---
title: "HP Bekas Jadi Mini VPS: Dashboard, Tunnel, dan Watchdog di Termux"
date: 2026-12-28 09:39:00 +0700
categories: [Homelab, Android]
tags: [termux, android, mini-vps, cloudflare-tunnel, tailscale, nodejs, watchdog]
image: /assets/img/android-mini-vps-dashboard.png
---

HP lama yang nganggur di laci itu sebenarnya komputer kecil yang lengkap: CPU 8 core, RAM beberapa GB, storage, Wi-Fi, plus baterai bawaan yang berfungsi seperti UPS. Jadi kemarin aku ubah Redmi Note 9 Pro-ku jadi **mini VPS** yang jalan 24 jam dari Termux — lengkap dengan dashboard monitoring, akses publik lewat tunnel, dan watchdog yang nyalain ulang semuanya sendiri kalau ada yang mati.

Sumber awalnya proyek open source ini:

> **Source GitHub:** [wongsxs/android-mini-vps](https://github.com/wongsxs/android-mini-vps)

Dari repo itu aku ambil fondasinya — server Node.js satu file dengan dashboard dan hosting situs statis — lalu aku rombak sesuai kebutuhan sendiri.

## Arsitekturnya

| Lapisan | Isinya |
|---|---|
| Runtime | Termux + Node.js v24 |
| Server | `server.js` satu file, jalan di port 3000 |
| Dashboard | Monitoring CPU, RAM, storage, baterai, dan daftar situs |
| Akses privat | Tailscale + SSH ke Termux |
| Akses publik | Cloudflare Tunnel (`cloudflared`) ke port 3000 |
| Penjaga | Watchdog tiap 30 detik + Termux:Boot buat auto-start |

Dashboard dan API-nya wajib login, tapi folder `/sites/<nama>/` bisa dibuka publik tanpa login — jadi HP ini bisa sekalian jadi hosting situs statis kecil-kecilan.

![Dashboard Mini VPS: CPU, memory, storage, baterai 88%, dan uptime server](/assets/img/mini-vps-dashboard.png)
_Dashboard-nya langsung dari HP: kartu CPU, memory, storage, baterai, dan uptime, plus grafik, daftar website statis, dan info sistem._

![Dashboard Android Mini VPS](/assets/img/android-mini-vps-dashboard.png)
*Dashboard-nya: uptime, RAM, CPU load, dan storage HP yang jadi server, plus form upload situs statis.*

## Yang aku ubah dari aslinya

### 1. Login PIN diganti password beneran

Versi aslinya pakai PIN 5 digit. Buat sesuatu yang bisa diakses dari internet, itu terlalu tipis. Aku ganti jadi password yang disimpan sebagai hash **scrypt** di file `.env` — password aslinya tidak pernah ditulis di kode. Rate limit login tetap dipertahankan: 5 kali salah, dikunci 15 menit. Halaman loginnya juga sekarang menampilkan pesan error dan sisa percobaan, bukan diam saja.

![Halaman login Mini VPS](/assets/img/mini-vps-login.png)
_Halaman loginnya: satu password, tanpa PIN lagi._

### 2. Metrik CPU yang tadinya bohong

Di Android, cara standar Node.js membaca CPU itu tidak bekerja: `os.cpus()` kosong dan `/proc/stat` diblokir sistem. Hasilnya dashboard menampilkan angka asal. Perbaikannya: hitung dari selisih sampel load average per core, dan ambil nama prosesor dari `/proc/cpuinfo` — sekarang terbaca benar sebagai Qualcomm ATOLL-AB 8 core.

### 3. Dashboard dark dan kartu baterai

Tampilannya aku rombak total jadi tema gelap: sidebar di desktop, grafik CPU/RAM, tabel situs dan sistem, tanpa gradasi dan glow berlebihan. Yang paling seru kartu baterainya: persen dan status ngecas dibaca langsung dari sistem Android. Pas dicas, ikon petirnya berdenyut, bar-nya jadi garis-garis berjalan, dan badge-nya berubah jadi "NGECAS". Pas dicabut, semua animasi mati dan bar balik polos sesuai persen. Karena servernya HP, baterai ini sekaligus jadi indikator UPS — kelihatan jelas kapan dia hidup dari listrik dan kapan dari baterai.

### 4. Akses publik lewat Cloudflare Tunnel

Supaya dashboard bisa dibuka dari mana saja tanpa IP publik dan tanpa buka port di router, aku pasang `cloudflared` di Termux dan arahkan quick tunnel-nya ke port 3000. Catatan penting: URL quick tunnel itu **sementara** — tiap tunnel restart, alamatnya ganti dan yang lama mati permanen. Buat pemakaian serius nanti, langkah berikutnya adalah tunnel bernama dengan domain sendiri.

### 5. Watchdog dan auto-start: bagian yang bikin tenang

Awalnya semua ini rapuh: HP restart sekali, server dan tunnel ikut mati, harus dinyalakan manual. Solusinya dua lapis:

- **Watchdog** memeriksa tiap 30 detik apakah server Node dan `cloudflared` masih hidup. Kalau salah satu mati, dia menyalakannya lagi sendiri. Sudah aku tes beneran: server aku kill, sekitar 20 detik kemudian dia nyala lagi sendiri dengan URL tunnel yang sama. Kalau tunnel sampai restart, URL barunya otomatis tercatat di file `tunnel-url.txt`.
- **Termux:Boot** menjalankan script auto-start tiap HP selesai booting: `termux-wake-lock` supaya proses tidak dibunuh sistem, `sshd` buat akses jarak jauh, jeda sebentar, lalu watchdog yang mengambil alih sisanya.

Hasilnya: HP restart pun tidak masalah. Tunggu satu-dua menit, semuanya nyala sendiri.

![Hasil tes di terminal Termux: login ditolak tanpa password, situs publik terbuka, dan data /api/stats](/assets/img/mini-vps-test-terminal.png)
_Bukti tesnya di terminal: tanpa login ditolak (303/401), password benar masuk (200), situs publik terbuka tanpa login, dan `/api/stats` mengembalikan data sistem aslinya._

![Hasil tes server di Termux](/assets/img/android-mini-vps-test.png)
*Tes dari dalam HP-nya sendiri: tanpa login ditolak/dialihkan ke login, password salah ditolak, password benar masuk, dan situs publik bisa dibuka tanpa login.*

## Pelajaran dari oprekan ini

- **HP bekas itu server yang sah.** Buat dashboard, hosting statis, dan layanan ringan, performanya lebih dari cukup, dan konsumsi listriknya jauh di bawah PC bekas.
- **Keamanan jangan ditawar begitu sesuatu online.** PIN 5 digit mungkin cukup buat jaringan lokal, tapi begitu ada tunnel publik, password ber-hash dan rate limit itu wajib.
- **Android bukan Linux biasa.** Banyak asumsi standar (baca `/proc/stat`, proses background yang awet) patah di sini. Wake-lock dan watchdog bukan aksesori — mereka yang bikin setup ini bisa dipercaya.
- **Otomatisasi pemulihan lebih penting dari uptime sempurna.** Server kecil pasti sesekali mati; yang penting dia bangun sendiri tanpa aku sentuh.

## Selanjutnya

Dua hal yang masih di daftar: tunnel bernama dengan domain sendiri supaya URL-nya tidak ganti-ganti, dan merapikan semua perubahan ini jadi commit yang bersih. Selebihnya, mini VPS dari HP bekas ini sudah jalan dan menjaga dirinya sendiri — persis seperti yang aku mau dari homelab.

Kalau mau coba bikin sendiri, mulai dari repo aslinya: **[github.com/wongsxs/android-mini-vps](https://github.com/wongsxs/android-mini-vps)**.
