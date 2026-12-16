<div align="center">

# 📡 Manz Netshare

**Bagi internet HP ke HP lain lewat Wi-Fi Direct, dengan proxy HTTP dan SOCKS5 (TCP + UDP).**

[![Rilis terbaru](https://img.shields.io/github/v/release/USERNAME/manz-netshare-releases?label=versi&color=0D47A1)](https://github.com/USERNAME/manz-netshare-releases/releases/latest)
[![Unduhan](https://img.shields.io/github/downloads/USERNAME/manz-netshare-releases/total?label=unduhan&color=1976D2)](https://github.com/USERNAME/manz-netshare-releases/releases)
![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84)

### [⬇️ Unduh APK terbaru](https://github.com/manz4vps/manz-netshare-releases/releases/latest/download/Netshare.apk)

</div>

---

## ✨ Fitur

- **Wi-Fi Direct** — HP penyedia membuat jaringan, HP kedua tinggal tersambung.
- **Proxy HTTP** (port bawaan `8080`) untuk browser.
- **Proxy SOCKS5 TCP + UDP** (port bawaan `1080`) untuk game dan aplikasi lain, bersama aplikasi VPN/proxy di HP kedua.
- **Batas kecepatan** per perangkat dalam Mbps (unduh dan unggah), berlaku langsung tanpa restart.
- **Monitor perangkat**: daftar perangkat terhubung, total pemakaian, dan kecepatan saat ini.
- **Jalan di latar belakang** lewat service dengan notifikasi tetap.
- **Port, nama, dan password** bisa diatur dan tersimpan permanen.
- **Update otomatis**: aplikasi mengecek rilis baru di halaman ini dan memasangnya langsung.
- Tampilan **sidebar kiri** yang rapi.

## 📲 Pasang

1. Unduh `Netshare.apk` dari tombol di atas atau dari halaman [Releases](../../releases).
2. Buka file APK, izinkan **Pasang aplikasi dari sumber ini** bila diminta.
3. Buka aplikasi dan izinkan izin yang diminta:
   - Android 13 ke atas: **Perangkat Wi-Fi sekitar** dan **Notifikasi**.
   - Android 12 ke bawah: **Lokasi** (aktifkan juga Lokasi di HP).
4. Di menu **Pengaturan**, tekan **Izinkan jalan di latar belakang**.

## 🚀 Cara pakai

**Di HP penyedia (yang punya kuota):**
1. Nyalakan **Wi-Fi** (dan Lokasi di Android 12 ke bawah).
2. Buka Manz Netshare → **Buat Jaringan**.
3. Catat nama jaringan, password, host, dan port di halaman **Beranda**.

**Di HP kedua — hanya browser:**
1. Sambungkan ke jaringan Wi-Fi Direct tadi.
2. Wi-Fi → ubah jaringan → **Proxy: Manual** → isi host dan **port HTTP**.

**Di HP kedua — game dan semua aplikasi:**
1. Pasang aplikasi VPN/proxy yang mendukung SOCKS5, misalnya [v2rayNG](https://github.com/2dust/v2rayNG/releases).
2. Sambungkan ke Wi-Fi Direct, set **Proxy Wi-Fi ke Tidak ada**, dan **matikan data seluler**.
3. Di v2rayNG: **+ → Type manually [SOCKS]** → Address = host, Port = **port SOCKS** → simpan → pilih server → tekan tombol play (VPN).
4. Buka game. Kalau angka Unduh/Unggah di menu **Perangkat** naik, lalu lintas sudah lewat.

> Tulisan "tidak ada koneksi internet" di HP kedua itu normal. Android tidak melihat internet langsung di Wi-Fi Direct; lalu lintas tetap berjalan lewat proxy.

## 🔄 Update otomatis

Tiap aplikasi dibuka, ia mengecek rilis terbaru di repo ini. Kalau ada versi baru, muncul popup berisi catatan update. Tekan **Update**: APK diunduh lalu dipasang (Android tetap meminta konfirmasi). Kamu juga bisa mengecek manual di menu **Pembaruan**.

Versi memakai format `1.0.N` dan naik otomatis di setiap build.

## ❓ Tanya jawab

**Kenapa game tidak jalan dengan proxy Wi-Fi biasa?**
Proxy bawaan Android hanya untuk HTTP, sedangkan game memakai UDP dan sering mengabaikan proxy. Karena itu HP kedua perlu aplikasi VPN/proxy yang diarahkan ke port SOCKS5.

**Nama dan password Wi-Fi Direct tidak berubah?**
Di Android 9 ke bawah, nama dan password ditentukan oleh sistem. Pengaturan nama/password hanya berlaku di Android 10 ke atas.

**Internet sempat berhenti saat layar mati?**
Izinkan aplikasi jalan di latar belakang dan matikan penghemat baterai untuk Manz Netshare. Beberapa HP (terutama Samsung) menidurkan Wi-Fi saat layar mati.

**Aman dari ban game?**
Aplikasi hanya meneruskan data tanpa mengubahnya, tapi keputusan ban ada di pihak game. Tidak ada jaminan. Coba dulu dengan akun cadangan.

## ⚠️ Batasan

- Hasil bergantung pada merek, versi Android, dan dukungan Wi-Fi Direct di HP.
- Membagi internet lewat jaringan ini tidak selalu didukung bersamaan dengan Wi-Fi biasa di semua HP.
- Gunakan hanya pada koneksi yang kamu miliki atau yang kamu punya izin untuk membaginya, dan patuhi aturan operator serta layanan yang kamu pakai.

## 🔐 Verifikasi APK

Semua APK ditandatangani dengan kunci yang sama. Android menolak update dari sumber dengan tanda tangan berbeda, jadi unduh hanya dari halaman Releases resmi ini.

---

<div align="center">

Dibuat oleh **ManzDev**

</div>
