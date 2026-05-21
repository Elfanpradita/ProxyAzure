
---

# DOKUMENTASI INSTALASI MULTI-PROTOCOL PROXY SERVER (GOST)

* **Sistem Operasi:** Ubuntu 22.04 LTS / 24.04 LTS
* **Aplikasi Proxy:** GOST (Go Simple Tunnel) v2.11.5
* **Metode Keamanan:** Private Network via Tailscale (Port Terkunci dari Publik)

---

## 1. Topologi Jaringan & Alokasi Port

Mesin GOST dikonfigurasi untuk berjalan di latar belakang (*background service*) menggunakan dua port berbeda untuk mendukung kompatibilitas multi-device:

| Protokol | Port | Peruntukan Perangkat | Aksesibilitas |
| --- | --- | --- | --- |
| **SOCKS5** | `7860` | Laptop (SwitchyOmega) / Android / iOS Client | Private IP (Tailscale Only) |
| **HTTP** | `7870` | Native Wi-Fi Proxy iOS (iPhone Settings) | Private IP (Tailscale Only) |

---

## 2. Langkah-Langkah Instalasi Binari GOST

Jalankan perintah berikut di dalam terminal SSH setelah masuk ke dalam server:

### Langkah A: Elevasi Akses ke Super User (Root)

Untuk menghindari kendala *Permission Denied* saat menulis data ke direktori sistem `/opt`, masuk ke mode root:

```bash
sudo su

```

### Langkah B: Unduh dan Ekstrak GOST

Berpindah ke direktori `/opt`, unduh arsip binari GOST untuk arsitektur Linux AMD64, lalu ekstrak secara instan:

```bash
cd /opt
curl -L https://github.com/ginuerzh/gost/releases/download/v2.11.5/gost-linux-amd64-2.11.5.gz | gunzip > gost

```

### Langkah C: Pemberian Izin Eksekusi (Execution Privilege)

Ubah atribut berkas agar binari `gost` dapat dieksekusi oleh sistem:

```bash
chmod +x gost

```

---

## 3. Eksekusi Service di Background (Permanen)

Gunakan utilitas `nohup` agar proses proxy tetap berjalan 24/7 di latar belakang meskipun sesi SSH/Terminal ke laptop ditutup.

### Menyala Jalur SOCKS5 (Port 7860)

```bash
nohup /opt/gost -L=socks5://:7860 > /dev/null 2>&1 &

```

### Menyala Jalur HTTP Proxy (Port 7870)

```bash
nohup /opt/gost -L=http://:7870 > /dev/null 2>&1 &

```

---

## 4. Validasi Status Port

Untuk memastikan kedua mesin proxy telah aktif dan siaga (*LISTEN*) menerima koneksi, jalankan perintah pengecekan soket:

```bash
ss -tulpn | grep -E '7860|7870'

```

**Output Sukses yang Diharapkan:**

```text
tcp   LISTEN 0      4096               *:7860             *:*
tcp   LISTEN 0      4096               *:7870             *:*

```

Setelah dipastikan aktif, keluar dari mode root:

```bash
exit

```

---

## 5. Panduan Konfigurasi pada Sisi Klien (Client-Side)

> ⚠️ **Syarat Mutlak:** Aplikasi **Tailscale** pada perangkat klien harus dalam status **Connected** sebelum melakukan konfigurasi di bawah ini.

### A. Setelan Laptop/PC (SOCKS5 via Port 7860)

Jika menggunakan ekstensi browser seperti *Proxy SwitchyOmega*, gunakan parameter berikut:

* **Protocol:** `SOCKS5`
* **Server/Host:** `IP_Tailscale_Azure_Kamu` (Contoh: `100.115.x.x`)
* **Port:** `7860`

### B. Setelan iPhone/iOS Native (HTTP via Port 7870)

Tanpa aplikasi tambahan, langsung manfaatkan fitur bawaan Wi-Fi iOS:

1. Masuk ke **Settings** -> **Wi-Fi** -> Klik ikon **(i)** pada Wi-Fi aktif.
2. Gulir ke bawah -> **Configure Proxy** -> Pilih **Manual**.
3. Isi parameter:
* **Server:** `IP_Tailscale_Azure_Kamu` (Contoh: `100.115.x.x`)
* **Port:** `7870`
* **Authentication:** `Off`


4. Klik **Save**.

---

## 6. Penanganan Masalah (Troubleshooting) Jika Server Restart

Karena dieksekusi menggunakan `nohup` secara manual, apabila VPS Azure kamu melakukan *reboot* atau *restart*, kamu hanya perlu masuk kembali via SSH dan mengetikkan satu baris perintah gabungan ini untuk menghidupkan kembali layanannya:

```bash
sudo nohup /opt/gost -L=socks5://:7860 -L=http://:7870 > /dev/null 2>&1 &

```