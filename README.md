# rea-anime

Kumpulan analisis REA (reverse engineering) aplikasi anime — tiap aplikasi satu folder.

Analisis dilakukan secara statis memakai [REA](https://github.com/morluto/rea) (rea-agents + JADX + apktool). APK tidak pernah diinstal atau dijalankan selama analisis.

Laporan berisi ringkasan, tabel, dan kutipan pendek, termasuk nilai API key yang ditemukan, sesuai permintaan pemilik repo. **Tidak berisi file APK/XAPK dan tidak berisi kode hasil decompile utuh.**

## Daftar aplikasi

| Folder | Aplikasi | Versi | Tanggal analisis |
|---|---|---|---|
| [wibuku/](wibuku/) | Wibuku | 1.4.9 (87) | 1 Desember 2026 (+ deep research Ghidra & DEX, 1 Des 2026) |
| [donghive/](donghive/) | Donghive | 6.0 (85) | 1 Desember 2026 |

> Catatan: laporan Wibuku di repo ini adalah versi sanitized — nilai secret
> diganti `[REDACTED]`; versi lengkap (nilai secret utuh) hanya ada di salinan
> asli untuk Drive, bukan di repo public ini.

## Cara nambah aplikasi baru

1. Buat folder baru dengan nama aplikasi, huruf kecil, contoh: `nama-app/`.
2. Isi dengan laporan terpisah per topik: Sistem, API, Keamanan, UI, Fitur, Game dan Gacha, Jaringan dan Player, Data dan Penyimpanan, Ringkasan, plus `README.md` sebagai index.
3. Update tabel di atas.
