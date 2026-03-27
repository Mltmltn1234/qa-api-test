# QA Automation Technical Test - JSONPlaceholder

Repositori ini berisi dokumentasi pengujian dan koleksi tes API untuk `jsonplaceholder.typicode.com` sebagai bagian dari seleksi Internship QA Automation Engineer.

## Tool yang Digunakan
**Postman Desktop App**: Digunakan untuk pembuatan *request*, manajemen koleksi, dan penulisan script uji otomatis pada tab *Scripts*. [cite: 6, 40]

## Pendekatan Pengujian (Approach)
Saya menggunakan pendekatan **Behavior-Driven Testing** untuk memastikan fungsionalitas utama API berjalan dengan baik:
1.  **Status Code Validation**: Memastikan setiap respons memberikan kode status HTTP yang tepat (200 untuk GET, 201 untuk POST). [cite: 36]
2.  **Data Integrity**: Memvalidasi bahwa data yang dikembalikan oleh API memiliki tipe data yang benar (misalnya, memastikan `/posts` mengembalikan *array*). [cite: 37]
3.  **Value Assertions**: Memastikan konten spesifik (seperti ID atau Title) sesuai dengan parameter yang diminta. [cite: 38]

## Cara Menjalankan Tes
1.  **Clone Repositori**: Clone repo ini ke komputer lokal Anda.
2.  **Import ke Postman**:
    * Buka aplikasi Postman.
    * Klik tombol **Import** di pojok kiri atas.
    * Pilih file JSON koleksi (misal: `QA_Test_JSONPlaceholder.postman_collection.json`) yang ada di folder ini.
3.  **Run Collection**:
    * Klik kanan pada folder koleksi `qa-api-test` atau `QA Test JSONPlaceholder`.
    * Pilih **Run Collection**.
    * Klik **Run qa-api-test**.
4.  Hasil pengujian (*Passed/Failed*) akan muncul pada tab **Test Results** di setiap *request*.

## Temuan (Bugs/Issues)
Tidak ditemukan bug fungsional selama pengujian