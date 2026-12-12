<div align="center">

# Struko POS — Official Releases

**Aplikasi kasir (Point of Sale) offline-first untuk UMKM.**
Cetak struk thermal & PDF, kelola stok, dan pantau kas — tetap jalan tanpa internet.

[![Versi Terbaru](https://img.shields.io/github/v/release/struko/struko-releases?label=versi%20terbaru&color=2ea44f)](https://github.com/struko/struko-releases/releases/latest)
[![Unduhan](https://img.shields.io/github/downloads/struko/struko-releases/total?label=unduhan)](https://github.com/struko/struko-releases/releases)
[![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)](https://github.com/struko/struko-releases/releases/latest)
[![Website](https://img.shields.io/badge/website-struko.app-0A66C2)](https://www.struko.app)

### [⬇️ Unduh APK Terbaru](https://github.com/struko/struko-releases/releases/latest)

</div>

---

## Tentang Repository Ini

Repository ini adalah **mirror rilis resmi** Struko POS untuk Android. Isinya hanya:

- File instalasi `.apk` (di halaman [Releases](https://github.com/struko/struko-releases/releases))
- Catatan rilis — lihat [CHANGELOG.md](CHANGELOG.md)
- Checksum SHA-256 untuk verifikasi file

Repository ini **tidak** berisi source code aplikasi.

## Fitur Utama

- **Offline-first** — transaksi tetap tercatat tanpa koneksi internet.
- **Cetak struk** — printer thermal Bluetooth (58 mm / 80 mm) dan ekspor PDF.
- **Manajemen stok** — produk, varian, dan peringatan stok menipis.
- **Kas & laporan** — arus kas masuk/keluar dan rekap penjualan harian.

## Cara Instalasi

1. Buka halaman [**Latest Release**](https://github.com/struko/struko-releases/releases/latest) dari HP Android Anda.
2. Di bagian **Assets**, unduh file `struko-pos-vX.Y.Z.apk`.
3. Buka file APK yang sudah terunduh.
4. Jika muncul peringatan, izinkan instalasi dari sumber tidak dikenal:
   - **Android 8.0 ke atas:** ketuk **Setelan** pada peringatan, lalu aktifkan **Izinkan dari sumber ini** untuk browser atau file manager yang Anda pakai.
   - **Android 7.x ke bawah:** buka **Setelan → Keamanan**, lalu aktifkan **Sumber tidak dikenal** (*Unknown Sources*).
5. Kembali ke file APK, ketuk **Instal**, lalu **Buka**.

> **Update versi:** instal APK versi baru di atas versi lama. Data Anda tetap tersimpan.
> Jangan uninstall aplikasi sebelum membuat backup, karena data lokal akan terhapus.

> **Keamanan:** unduh APK hanya dari halaman Releases ini atau dari [www.struko.app](https://www.struko.app).
> Setelah instalasi selesai, Anda boleh menonaktifkan kembali izin sumber tidak dikenal.

## Verifikasi Checksum SHA-256

Setiap rilis menyertakan file `SHA256SUMS.txt`. Cocokkan hash APK Anda dengan isi file tersebut.
Jika hash **tidak sama**, jangan instal file itu — unduh ulang dari halaman Releases.

**Windows (PowerShell):**

```powershell
Get-FileHash .\struko-pos-vX.Y.Z.apk -Algorithm SHA256
```

**macOS:**

```bash
shasum -a 256 struko-pos-vX.Y.Z.apk
```

**Linux:**

```bash
sha256sum -c SHA256SUMS.txt
```

**Android:** gunakan aplikasi pemeriksa hash (misalnya *Hash Droid*), pilih algoritma SHA-256, lalu bandingkan hasilnya.

## Dukungan

- Email: [support@struko.id](mailto:support@struko.id)
- Website: [www.struko.app](https://www.struko.app)
- Laporkan bug: [buka Issue baru](https://github.com/struko/struko-releases/issues/new/choose)

## Lisensi

© 2026 Struko. All rights reserved.

Struko POS adalah perangkat lunak **proprietary**, bukan open-source. File APK dan aset di repository ini hanya boleh digunakan sesuai ketentuan lisensi resmi di [www.struko.app](https://www.struko.app). Lihat [LICENSE](LICENSE).
