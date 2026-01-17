# Blueprint: Daily Tasks App

## Ringkasan

**Daily Tasks** adalah aplikasi Flutter seluler yang dirancang untuk membantu pengguna mengelola tugas harian mereka secara efisien. Aplikasi ini akan memberikan pengalaman pengguna yang bersih dan intuitif, dengan fungsionalitas penting untuk manajemen tugas, termasuk operasi CRUD (Create, Read, Update, Delete), persistensi data lokal, dan tema yang dapat disesuaikan.

## Fitur Utama

- **Autentikasi Pengguna**: Halaman login sederhana untuk mengontrol akses ke aplikasi.
- **Manajemen Tugas**: Kemampuan untuk menambah, melihat, mengedit, dan menghapus tugas.
- **Penyimpanan Lokal**:
  - **SQLite**: Untuk menyimpan dan mengelola daftar tugas secara persisten.
  - **SharedPreferences**: Untuk menyimpan preferensi pengguna, seperti mode tema.
- **Tema Terang/Gelap**: Kemampuan untuk beralih antara mode terang dan gelap untuk kenyamanan visual.
- **UI Responsif**: Antarmuka pengguna yang dibangun dengan widget dasar Flutter untuk memastikan pengalaman yang lancar dan konsisten.
- **Daftar Dalam Memori**: Sinkronisasi antara database dan daftar dalam memori untuk pembaruan UI yang cepat.

## Arsitektur

Aplikasi ini akan mengikuti arsitektur berbasis fitur untuk memastikan pemisahan masalah dan skalabilitas.

- **`lib/`**:
  - **`main.dart`**: Titik masuk aplikasi, inisialisasi, dan routing.
  - **`src/`**:
    - **`core/`**: Komponen inti yang dibagikan di seluruh aplikasi.
      - **`database/`**: Logika helper SQLite.
      - **`models/`**: Model data (misalnya, `Task`).
      - **`services/`**: Layanan untuk `SharedPreferences`.
    - **`features/`**: Folder khusus untuk setiap fitur.
      - **`auth/`**: Fitur login.
      - **`tasks/`**: Fitur manajemen tugas.
      - **`theme/`**: Logika penyedia tema.
    - **`utils/`**: Utilitas dan konstanta (misalnya, definisi tema).

## Rencana Implementasi

1.  **Pengaturan Proyek**:
    - Tambahkan dependensi yang diperlukan: `provider`, `sqflite`, `path_provider`, `shared_preferences`, dan `google_fonts`.
    - Buat struktur direktori proyek.

2.  **Model & Lapisan Data**:
    - Tentukan model `Task`.
    - Implementasikan `DatabaseHelper` dengan operasi CRUD untuk SQLite.

3.  **Manajemen Status & Tema**:
    - Buat `ThemeProvider` menggunakan `ChangeNotifier` untuk beralih antara tema terang dan gelap.
    - Simpan preferensi tema menggunakan `SharedPreferences`.

4.  **Fitur Otentikasi**:
    - Buat halaman login sederhana. Untuk versi awal, login akan bersifat tiruan.

5.  **Fitur Tugas**:
    - Kembangkan `TaskViewModel` untuk mengelola status tugas.
    - Buat `HomeScreen` untuk menampilkan daftar tugas.
    - Implementasikan UI untuk menambah, mengedit, dan menghapus tugas menggunakan dialog.

6.  **Integrasi & Penyempurnaan**:
    - Integrasikan semua fitur.
    - Jalankan `dart format .` untuk memastikan kualitas kode.
    - Tinjau dan perbaiki UI untuk pengalaman pengguna yang lebih baik.

