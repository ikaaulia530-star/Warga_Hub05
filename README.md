# WargaHub P05

**Aplikasi Pengaduan Warga Berbasis Android**

## 1. Deskripsi Project

WargaHub merupakan aplikasi Android sederhana yang dikembangkan menggunakan Kotlin. Aplikasi ini dibuat sebagai implementasi Praktikum 05 dengan materi SharedPreferences, SQLite, Room Database, Repository Pattern, dan ViewModel.

Aplikasi ini menyediakan fitur untuk membuat dan menampilkan laporan pengaduan warga serta menyimpan nama pengguna secara lokal pada perangkat.

## 2. Tujuan Praktikum

Praktikum ini bertujuan untuk:
- Memahami penggunaan SharedPreferences untuk menyimpan data sederhana.
- Memahami penggunaan SQLite melalui Room Database.
- Menerapkan operasi pengelolaan data (CRUD).
- Memahami penggunaan Entity, DAO, dan Database.
- Menerapkan Repository Pattern sebagai penghubung antara sumber data dan ViewModel.
- Menggunakan ViewModel untuk mengelola data dan memisahkan logika aplikasi dari tampilan.

## 3. Fitur Aplikasi

### A. Halaman Utama
- Menampilkan judul aplikasi WargaHub.
- Menampilkan daftar laporan yang tersimpan.
- Menyediakan tombol untuk membuat laporan.
- Menyediakan tombol menuju halaman pengaturan.

### B. Form Laporan
- Memasukkan judul laporan.
- Memasukkan kategori laporan.
- Memasukkan deskripsi laporan.
- Memvalidasi data sebelum disimpan.
- Menyimpan laporan ke Room Database.

### C. Pengelolaan Laporan
- Menampilkan data laporan menggunakan RecyclerView.
- Menyimpan data laporan secara lokal.
- Menghapus laporan yang dipilih.

### D. Pengaturan Pengguna
- Memasukkan nama pengguna.
- Menyimpan nama menggunakan SharedPreferences.
- Menampilkan kembali nama yang telah disimpan.

## 4. Teknologi yang Digunakan

- **Bahasa Pemrograman:** Kotlin
- **IDE:** Android Studio
- **Database:** SQLite dengan Room Database
- **Penyimpanan Preferensi:** SharedPreferences
- **Arsitektur:** MVVM
- **Pola Desain:** Repository Pattern
- **Tampilan:** XML Layout dan ViewBinding
- **Komponen UI:** RecyclerView
- **Asynchronous Programming:** Kotlin Coroutines dan Flow
- **Build System:** Gradle Kotlin DSL

## 5. Arsitektur Aplikasi

Aplikasi menggunakan arsitektur MVVM dengan Repository Pattern.

Alur pengelolaan data laporan:

```text
UI (Activity)
     |
     v
ViewModel
     |
     v
Repository
     |
     v
DAO
     |
     v
Room Database
     |
     v
SQLite
```

Penjelasan komponen:

- **Entity:** Merepresentasikan struktur tabel laporan.
- **DAO:** Menyediakan fungsi untuk mengambil, menambahkan, mengubah, dan menghapus data.
- **Database:** Mengatur database lokal menggunakan Room.
- **Repository:** Menjadi penghubung antara ViewModel dan DAO.
- **ViewModel:** Mengelola data dan logika aplikasi agar tidak bergantung langsung pada Activity.

## 6. Struktur Project

```text
Warga_Hub05/
│
├── app/
│   └── src/
│       └── main/
│           ├── java/
│           │   └── id/antasari/p05/wargahub/
│           │       ├── data/
│           │       │   ├── LaporanEntity.kt
│           │       │   ├── LaporanDao.kt
│           │       │   ├── WargaHubDatabase.kt
│           │       │   └── LaporanRepository.kt
│           │       │
│           │       ├── ui/
│           │       │   ├── MainViewModel.kt
│           │       │   ├── FormViewModel.kt
│           │       │   ├── AppViewModelFactory.kt
│           │       │   └── Insets.kt
│           │       │
│           │       ├── adapter/
│           │       │   └── LaporanAdapter.kt
│           │       │
│           │       ├── MainActivity.kt
│           │       ├── FormActivity.kt
│           │       ├── PengaturanPreferences.kt
│           │       └── WargaHubApp.kt
│           │
│           ├── res/
│           │   └── layout/
│           │       ├── activity_main.xml
│           │       ├── activity_form.xml
│           │       ├── activity_pengaturan.xml
│           │       └── item_laporan.xml
│           │
│           └── AndroidManifest.xml
│
├── gradle/
├── schemas/
├── Bukti Foto/
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

## 7. Cara Menjalankan Aplikasi

1. Clone repository ini:

   ```bash
   git clone https://github.com/ikaaulia530-star/Warga_Hub05.git
   ```

2. Buka Android Studio.
3. Pilih **Open** dan arahkan ke folder project Warga_Hub05.
4. Tunggu proses Gradle Sync hingga selesai.
5. Siapkan emulator Android dengan minimum SDK API 26.
6. Jalankan aplikasi menggunakan tombol **Run** di Android Studio.

## 8. Pengujian Aplikasi

Pengujian dilakukan melalui emulator Android dengan mencoba beberapa fungsi berikut:

1. Membuka halaman utama WargaHub.
2. Membuat laporan pengaduan melalui form.
3. Menyimpan laporan dan memastikan data muncul di halaman utama.
4. Menghapus laporan yang telah dibuat.
5. Membuka halaman pengaturan.
6. Menyimpan nama pengguna menggunakan SharedPreferences.
7. Menutup dan membuka kembali aplikasi untuk memeriksa penyimpanan data.

## 9. Repository GitHub

Source code dan dokumentasi project dapat dilihat melalui tautan berikut:

https://github.com/ikaaulia530-star/Warga_Hub05

---

**Project Praktikum 05 – SharedPreferences, SQLite, Room, Repository, dan ViewModel.**
