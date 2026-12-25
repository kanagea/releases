# Kanagea Desktop

Pilih aplikasi dan sistem operasi untuk mengunduh installer. Buka nomor versi untuk melihat catatan rilis dan petunjuk pemasangan.

| Aplikasi | Versi | Windows x64 | macOS Apple Silicon | SHA-256 |
| :--- | :--- | :--- | :--- | :--- |
| **Cineva** | [0.2.0](https://github.com/kanagea/releases/releases/tag/cineva-v0.2.0) | [Unduh EXE · 172 MiB](https://github.com/kanagea/releases/releases/download/cineva-v0.2.0/Cineva-0.2.0-Windows-x64-Setup.exe) | [Unduh DMG · 100 MiB](https://github.com/kanagea/releases/releases/download/cineva-v0.2.0/Cineva-0.2.0-macOS-Apple-Silicon.dmg) | [Checksum](https://github.com/kanagea/releases/releases/download/cineva-v0.2.0/SHA256SUMS.txt) |
| **Vectra** | [2.0.1](https://github.com/kanagea/releases/releases/tag/vectra-v2.0.1) | [Unduh EXE · 70 MiB](https://github.com/kanagea/releases/releases/download/vectra-v2.0.1/Vectra-Windows-Setup.exe) | Belum tersedia | [Checksum](https://github.com/kanagea/releases/releases/download/vectra-v2.0.1/SHA256SUMS.txt) |

## Sebelum memasang

- **Cineva** memerlukan Google Chrome. Gunakan Windows 10/11 x64 dengan Microsoft Edge WebView2 atau macOS 13 ke atas dengan chip Apple Silicon.
- **Vectra** memerlukan Windows x64, Microsoft Edge WebView2, koneksi internet, dan aktivasi perangkat. Minta kunci akses melalui jalur privat kepada admin Vectra.

Installer Windows belum ditandatangani dengan sertifikat penerbit. Cineva untuk macOS belum dinotarisasi Apple. Cocokkan hasil pemeriksaan SHA-256 dengan berkas checksum untuk versi yang dipilih.

<details>
<summary>Cara memeriksa SHA-256</summary>

Jalankan perintah dari folder unduhan. Ganti nama berkas sesuai installer yang dipilih.

**Windows · PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 .\Vectra-Windows-Setup.exe
```

**macOS · Terminal**

```sh
shasum -a 256 Cineva-0.2.0-macOS-Apple-Silicon.dmg
```

</details>

## Riwayat versi

[Semua rilis](https://github.com/kanagea/releases/releases) · [Cineva](https://github.com/kanagea/releases/releases?q=cineva) · [Vectra](https://github.com/kanagea/releases/releases?q=vectra)

Setiap aplikasi memiliki urutan versinya sendiri. Gunakan tabel di atas untuk menemukan versi terbaru per aplikasi. Arsip ZIP dan TAR otomatis dari GitHub hanya berisi isi repo unduhan ini.
