# Kanagea Desktop

Pilih aplikasi dan sistem operasi untuk langsung mengunduh berkasnya. Klik nomor versi untuk melihat petunjuk pemasangan dan checksum SHA-256.

| Aplikasi | Versi | Windows x64 | macOS · Apple Silicon |
| :--- | :--- | :--- | :--- |
| **Cineva** | [0.2.0](https://github.com/kanagea/releases/releases/tag/cineva-v0.2.0) | [**Unduh .exe**](https://github.com/kanagea/releases/releases/download/cineva-v0.2.0/Cineva-0.2.0-Windows-x64-Setup.exe) · 172 MiB | [**Unduh .dmg**](https://github.com/kanagea/releases/releases/download/cineva-v0.2.0/Cineva-0.2.0-macOS-Apple-Silicon.dmg) · 100 MiB |
| **Cliptra** | [1.0.0](https://github.com/kanagea/releases/releases/tag/v1.0.0) | [**Unduh .exe**](https://github.com/kanagea/releases/releases/download/v1.0.0/Cliptra-Windows-x64.exe) · 67 MiB | [**Unduh .dmg**](https://github.com/kanagea/releases/releases/download/v1.0.0/Cliptra-macOS.dmg) · 69 MiB |
| **Kanagea Manager** | [0.1.22](https://github.com/kanagea/releases/releases/tag/manager-v0.1.22) | Belum tersedia | [**Unduh .dmg**](https://github.com/kanagea/releases/releases/download/manager-v0.1.22/Kanagea-Manager-0.1.22-arm64.dmg) · 74 MiB |
| **Mixora** | [1.2.3](https://github.com/kanagea/releases/releases/tag/mixora-v1.2.3) | [**Unduh .exe**](https://github.com/kanagea/releases/releases/download/mixora-v1.2.3-win/Mixora.exe) · 536 MB | [**Unduh .dmg**](https://github.com/kanagea/releases/releases/download/mixora-v1.2.3/Mixora-Standalone-arm64.dmg) · 269 MiB |
| **Mootion** | [0.2.5](https://github.com/kanagea/releases/releases/tag/mootion-v0.2.5) | Belum tersedia | [**Unduh .dmg**](https://github.com/kanagea/releases/releases/download/mootion-v0.2.5/Mootion-Standalone-arm64.dmg) · 536 MiB |
| **Vectra** | [2.0.4](https://github.com/kanagea/releases/releases/tag/vectra-v2.0.4) | [**Unduh .exe**](https://github.com/kanagea/releases/releases/download/vectra-v2.0.1/Vectra-Windows-Setup.exe) · 70 MiB (v2.0.1) | [**Unduh .dmg**](https://github.com/kanagea/releases/releases/download/vectra-v2.0.4/Vectra-macOS.dmg) · 109 MiB |

## Pilih aplikasi

- **Cineva** untuk mencari film, mengelola unduhan dan subtitle, serta membuat video recap. Siapkan Google Chrome. Gunakan Windows 10/11 dengan WebView2 atau macOS 13 ke atas.
- **Cliptra** untuk mengolah video, menyiapkan metadata, dan menjadwalkan unggahan YouTube Shorts. Versi Mac memerlukan macOS 12 ke atas.
- **Kanagea Manager** untuk mengelola profil Google Chrome, akun, dan orkestrasi sesi engine Kanagea secara terpusat. Versi Mac ditujukan untuk Apple Silicon.
- **Mixora** untuk membuat gambar, menyusun storyboard, serta mengedit dan mengekspor audio dan video. Siapkan FFmpeg dan FFprobe untuk render, serta Google Chrome untuk Google Flow dan Gemini Canvas.
- **Mootion** untuk menganimasikan ilustrasi vektor menjadi video microstock 4K lewat Gemini Canvas Director atau Mootion engine. Sudah menyertakan Python, Chrome, FFmpeg, FFprobe, dan Real-ESRGAN. Versi Mac memerlukan macOS 14 ke atas.
- **Vectra** untuk mengotomatiskan pengolahan grafis vektor. Siapkan koneksi internet dan kunci akses dari admin untuk aktivasi perangkat. Versi Mac memerlukan macOS 12 ke atas.

## Pemasangan

**Windows** — Jalankan berkas `.exe`. Cliptra bisa langsung dijalankan tanpa instalasi. Jika Cineva atau Vectra memerlukan WebView2, pasang [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).

**Mac** — Buka berkas `.dmg`, seret aplikasi ke **Applications**, lalu jalankan dari folder tersebut. Semua DMG di atas ditujukan untuk Mac dengan chip Apple Silicon.

<details>
<summary><strong>Cara memeriksa unduhan dengan SHA-256</strong></summary>

Buka catatan versi lewat tabel di atas. Jalankan perintah berikut dari folder unduhan dan sesuaikan nama berkasnya. Cocokkan hasilnya dengan SHA-256 untuk berkas yang sama. Jika berbeda, jangan jalankan berkas tersebut.

**Windows · PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 .\Cliptra-Windows-x64.exe
```

**macOS · Terminal**

```sh
shasum -a 256 Cliptra-macOS.dmg
```

</details>

---

[Semua rilis](https://github.com/kanagea/releases/releases) · [Riwayat Cineva](https://github.com/kanagea/releases/releases?q=Cineva) · [Riwayat Cliptra](https://github.com/kanagea/releases/releases?q=Cliptra) · [Riwayat Kanagea Manager](https://github.com/kanagea/releases/releases?q=Kanagea+Manager) · [Riwayat Mixora](https://github.com/kanagea/releases/releases?q=Mixora) · [Riwayat Mootion](https://github.com/kanagea/releases/releases?q=Mootion) · [Riwayat Vectra](https://github.com/kanagea/releases/releases?q=Vectra)
