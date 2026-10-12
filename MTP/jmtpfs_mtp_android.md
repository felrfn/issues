# Solusi Mengakses Perangkat MTP (Android) via Terminal Linux (KDE Plasma)

Dokumentasi ini berisi langkah-langkah untuk mengatasi error `libusb_claim_interface() reports device is busy` dan `Input/output error` saat mencoba masuk (`cd`) ke folder MTP ponsel Android menggunakan `jmtpfs` di environment desktop KDE Plasma.

---

## ❌ Masalah yang Terjadi
1. **Device is Busy:** Layanan latar belakang KDE (`kiod` / `kio-fuse`) otomatis mengunci koneksi USB ponsel sehingga `jmtpfs` gagal melakukan inisialisasi.
2. **Input/Output Error:** Akibat proses *mount* yang menggantung atau terputus di tengah jalan, direktori tujuan (*mountpoint*) menjadi rusak sementara dan tidak bisa diakses (`cd`).

---

## 🛠️ Langkah Penyelesaian (Fix)

### Langkah 1: Reset & Bersihkan Mountpoint yang Rusak
Jika terminal Anda memunculkan pesan `Input/output error` pada folder lama, lepas paksa (*force unmount*) folder tersebut terlebih dahulu:

```bash
cd ~
# Melepas paksa mountpoint lama
fusermount -u ~/mtp 2>/dev/null
sudo umount -f ~/mtp 2>/dev/null
```

### Langkah 2: Matikan Layanan Pengunci dari KDE Plasma
KDE sangat agresif mengambil alih perangkat USB baru. Hentikan layanannya untuk sementara agar terminal mendapatkan hak akses penuh:

```bash
# 1. Cabut kabel USB ponsel dari komputer
# 2. Jalankan perintah ini untuk menghentikan daemon KIO
systemctl --user stop kde-kiod6.service kde-kiod5.service 2>/dev/null
killall -9 kiod6 kiod5 kio-mtp gvfsd-mtp 2>/dev/null
```

### Langkah 3: Siapkan Kondisi Ponsel
1. **Colokkan kembali** kabel USB ponsel ke komputer.
2. Pastikan **layar ponsel menyala dan tidak terkunci** (buka PIN/Pola).
3. Ubah mode USB di notifikasi ponsel menjadi **Transfer File (MTP)**.

### Langkah 4: Buat Folder Baru & Mount Perangkat
Gunakan folder tujuan (*mountpoint*) yang benar-benar baru untuk menghindari sisa-sisa *cache* error sebelumnya:

```bash
# Buat folder bersih baru
mkdir -p ~/ponsel

# Lakukan mount menggunakan jmtpfs
jmtpfs ~/ponsel
```
*Pastikan muncul teks `Android device detected, assigning default bug flags` tanpa ada pesan error lanjutan di bawahnya.*

### Langkah 5: Masuk ke Folder Ponsel
Sekarang folder virtual MTP sudah terhubung secara fisik dan bisa diakses via terminal:

```bash
cd ~/ponsel
ls -l
```

---

## 🔄 Cara Mengembalikan Fitur Otomatis File Manager (Dolphin)
Setelah Anda selesai melakukan transfer data melalui terminal dan sudah keluar dari foldernya, lepas perangkat dengan aman dan hidupkan kembali layanan KDE Anda:

```bash
# Keluar dari folder ponsel ke direktori home
cd ~

# Unmount perangkat dengan aman
fusermount -u ~/ponsel

# Aktifkan kembali layanan grafis Dolphin/KDE
systemctl --user start kde-kiod6.service kde-kiod5.service 2>/dev/null
```
