# Google Drive API Native Uploader (PHP)

Repositori ini berisi panduan dan implementasi untuk mengunggah file ke Google Drive secara langsung dari aplikasi PHP menggunakan autentikasi **Service Account** secara native (cURL & OpenSSL) tanpa memerlukan pustaka eksternal/library Google Client API SDK (Composer).

Metode ini sangat berguna untuk lingkungan hosting atau server lokal (seperti Laragon/XAMPP) yang memiliki keterbatasan koneksi SSL/TLS ke repository packagist atau tidak mendukung instalasi composer.

## Fitur Utama

- **OAuth2 Token Generator**: Menghasilkan JWT token secara native via enkripsi RS256 OpenSSL PHP untuk bertukar akses token Google.
- **Two-Step Raw Upload**: Menghindari masalah limitasi / limit kuota penyimpanan Service Account (`HTTP 403 Storage Quota`) dengan mengunggah file dalam bentuk raw binary langsung ke Shared Drive (Drive Bersama).
- **Supports All Drives**: Mendukung penyimpanan file secara kolaboratif ke Shared Drives Google Drive.

## Persiapan Awal

### 1. Dapatkan File Kredensial (JSON)
1. Buka [Google Cloud Console](https://console.cloud.google.com/).
2. Buat proyek baru dan aktifkan **Google Drive API**.
3. Masuk ke halaman **Credentials** -> **Create Credentials** -> **Service Account**.
4. Setelah Service Account dibuat, pilih Service Account tersebut -> tab **Keys** -> **Add Key** -> **Create new key** -> Pilih format **JSON**.
5. Simpan file `.json` tersebut ke dalam direktori aplikasi Anda.

### 2. Konfigurasi Shared Drive (Drive Bersama)
Karena Service Account default tidak memiliki kuota storage pribadi, file harus disimpan ke dalam Shared Drive milik Anda sendiri:
1. Buka Google Drive Anda.
2. Klik **Shared Drives (Drive Bersama)** di menu sebelah kiri.
3. Buat Shared Drive baru, lalu tambahkan email Service Account Anda (misal: `aplikasi@proyek.iam.gserviceaccount.com`) sebagai member dengan akses minimal **Contributor** atau **Content Manager**.
4. Buat folder di dalamnya dan salin ID Folder tersebut dari URL browser.

> [!CAUTION]
> **Penting Mengenai Hak Akses File:**
> Jika Anda atau pengguna lain mengklik link Google Drive hasil upload dan mendapati pesan *"Anda memerlukan akses. Minta akses atau beralih ke akun yang memiliki akses"*, pastikan email Gmail pribadi orang tersebut sudah ditambahkan ke dalam **Shared Drive / Folder** Google Drive Anda dengan peran yang sesuai:
> - **Pelihat (Viewer):** Hanya bisa membuka dan mengunduh file.
> - **Pengomentar (Commenter):** Bisa membuka, mengunduh, dan memberikan komentar pada file.
> - **Editor (Writer/Contributor):** Memiliki hak penuh untuk membuka, mengedit, mengunggah, dan menghapus file.

## Cara Penggunaan

### Inisialisasi Class Uploader

```php
require_once 'gdrive_uploader.php';

try {
    // Parameter 1: Path ke file json kredensial
    // Parameter 2: ID Folder Shared Drive tujuan
    $uploader = new GoogleDriveUploader('path/to/credentials.json', 'FOLDER_ID_SHARED_DRIVE');

    // Mulai Upload
    $fileId = $uploader->uploadFile('berkas_lokal.pdf', 'nama_di_gdrive.pdf', 'application/pdf');
    echo "Upload Berhasil! ID File Google Drive: " . $fileId;
} catch (Exception $e) {
    echo "Gagal: " . $e->getMessage();
}
```

## Dokumentasi Interaktif

Untuk melihat dokumentasi interaktif yang mencakup kode lengkap dan alur kerja aplikasi secara visual, silakan buka file:
- **[panduan_gdrive.html](panduan_gdrive.html)** di browser Anda.

## Persyaratan Sistem

- PHP 7.4 ke atas
- Extension PHP `openssl` diaktifkan
- Extension PHP `curl` diaktifkan

## Lisensi
[MIT License](LICENSE)
