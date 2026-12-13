# NES Launcher Compiler (Mesen) — Windows GUI

<p align="center">
  <img src="./preview.jpg" alt="NES Launcher Compiler GUI" width="700" />
</p>

Aplikasi Windows GUI standalone untuk membuat file launcher executable (`.exe`) yang menjalankan file ROM **NES / Famicom** (`.nes`, `.fds`, `.nsf`, `.nsfe`, `.unf`, `.unif`, `.zip`, `.7z`) secara langsung melalui emulator **Mesen** menggunakan path relatif.

> **Catatan:** Repositori ini hanya berisi utilitas pembuat launcher (compiler GUI & skrip rebuild). Tidak ada file game atau ROM berhak cipta yang disertakan.

---

## Fitur Utama

- **Standalone (Tanpa File `.cs` Terpisah):** Template sumber C# untuk Mesen sudah tertanam langsung di dalam `Launcher_kompilasi.exe`. *(Jika ingin kustomisasi, letakkan `NESLauncher.cs` di folder yang sama sebagai override opsional.)*
- **3 Mode Lokasi Konten (Dukung Subfolder):**
  - **Folder Games (`games\`):** Memindai secara rekursif file ROM di dalam `games\` (`games\[NamaFile.nes]`).
  - **Folder Roms (`roms\`):** Untuk struktur `roms\[NamaFile.nes]`.
  - **Path Relatif Kustom:** Input bebas atau browse langsung file target di dalam folder Mesen.
- **Opsi Peluncuran Mesen & Proteksi Resolusi Desktop:**
  - `Fullscreen (-fullscreen)`
  - `Keluar via Stik (Select + Start)` — mengirim sinyal tutup jendela halus (`CloseMainWindow()`) sebelum fallback `Kill()`, serta otomatis memulihkan resolusi desktop jika berubah.
- **Icon Multi-Resolusi Hybrid (Fit Tanpa Crop):** Mengonversi `.png`, `.jpg`, `.bmp`, atau `.ico` menjadi `.ico` berisi 7 ukuran (`16–48 px` DIB/BMP 32-bit + AND mask, dan `64–256 px` PNG) secara proporsional tanpa memotong gambar.
- **Rincian Properti Program Windows (Tab Details):** Mengisi *File Description*, *File Version*, *Product Name*, *Product Version*, *Copyright*, *Language* (LCID resmi seperti Indonesia `0x0421`, English US `0x0409`, Bahasa Netral `0x0000`, dll.), *Company*, dan *Comments*.
- **Drag & Drop & Auto-Save Preset:** Seret gambar atau file ROM langsung ke jendela GUI; pengaturan terakhir tersimpan di `%LocalAppData%\NESLauncherCompiler\settings.ini`.

---

## Daftar File

| File | Fungsi |
| :--- | :--- |
| `Launcher_kompilasi.exe` | Aplikasi GUI utama (standalone) untuk mengompilasi launcher `.exe`. |
| `Rebuild_Launcher_kompilasi.bat` | Skrip opsional untuk mengompilasi ulang `Launcher_kompilasi.exe` dari kode sumber. |
| `icon.png` | Ikon default dari folder root yang otomatis dimuat oleh GUI. |
| `Launcher_readme.pdf` | Panduan pemakaian versi PDF. |

---

## Persyaratan Sistem

- Windows 10 / Windows 11 (64-bit atau 32-bit).
- **.NET Framework v4.0.30319** (bawaan Windows) dengan `csc.exe` di `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe` (atau `Framework\`).
- Saat menjalankan file `.exe` hasil kompilasi, tempatkan bersama `Mesen.exe` di folder root Mesen:

```text
Folder_Mesen/
├── Mesen.exe
├── MyAppLauncher.exe                <-- Output launcher hasil kompilasi
├── settings.xml
└── games/
    └── MyHomebrew.nes               <-- File ROM (.nes / .fds / .zip)
```

---

## Cara Pakai

1. Jalankan **`Launcher_kompilasi.exe`**.
2. Pilih mode lokasi (`Folder Games`, `Folder Roms`, atau `Path Relatif Kustom`) lalu ketik atau pilih file ROM.
3. Masukkan nama output `.exe` (atau klik **`= Nama Game`**) dan pilih opsi Mesen (`-fullscreen`, `Select + Start`).
4. Atur ikon (default `icon.png` atau `Browse...`) serta isi properti program Windows.
5. Klik **`Kompilasi Launcher (.exe)`**, lalu pindahkan file `.exe` hasil kompilasi ke folder root Mesen.

### Rebuild GUI Compiler (Opsional)

Jika Anda memodifikasi kode sumber di dalam `Rebuild_Launcher_kompilasi.bat`:
1. Tutup `Launcher_kompilasi.exe` jika sedang terbuka.
2. Jalankan `Rebuild_Launcher_kompilasi.bat` (mendukung flag CLI `--launch` dan `--no-pause`).

---

## Disclaimer

Proyek ini dibuat semata-mata sebagai alat bantu kompilasi launcher untuk emulator Mesen. Pengguna bertanggung jawab penuh atas legalitas konten dan file cadangan pribadi yang digunakan bersama emulator.
