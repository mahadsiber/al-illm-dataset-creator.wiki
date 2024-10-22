### **Mockup UI untuk Pembuat Chunk**

#### **1. Halaman Utama (Dashboard)**
```
-------------------------------------------------
| Dashboard Pembuat Chunk                       |
-------------------------------------------------
| Welcome, [Nama Pengguna]!                      |
|                                               |
| Quick Actions:                                |
| - Create New Chunk                            |
| - View My Chunks                              |
|                                               |
| Recent Chunks:                                |
| - Chunk 1 (In Progress)                       |
| - Chunk 2 (Completed)                         |
| - Chunk 3 (Completed)                         |
| - Chunk 4 (In Progress)                       |
| - Chunk 5 (Completed)                         |
-------------------------------------------------
| Home | Create Chunk | My Chunks | Help | Logout|
-------------------------------------------------
```

#### **2. Halaman Pembuatan Chunk Baru**
```
-------------------------------------------------
| Create New Chunk                              |
-------------------------------------------------
| Upload Text Source:                           |
| - File Upload: [Browse]                       |
| - Text Area:                                  |
|   [______________________________]            |
|                                               |
| Chunk Details:                                |
| - Book Title: [____________________]          |
| - Start Index: [____]                         |
| - End Index: [____]                           |
| - Text Chunk:                                 |
|   [______________________________]            |
| - Chunk ID: [____________________]            |
|                                               |
| Actions:                                      |
| - Save                                        |
| - Cancel                                      |
-------------------------------------------------
| Home | Create Chunk | My Chunks | Help | Logout|
-------------------------------------------------
```

#### **3. Halaman Daftar Chunk yang Dibuat**
```
-------------------------------------------------
| My Chunks                                     |
-------------------------------------------------
| Chunk ID | Book Title | Start Index | End Index | Status       | Actions |
|-----------------------------------------------|
| 1        | Book A     | 10          | 20        | In Progress  | Edit    |
| 2        | Book B     | 30          | 40        | Completed    | Delete  |
| 3        | Book C     | 50          | 60        | Completed    | View    |
| 4        | Book D     | 70          | 80        | In Progress  | Edit    |
| 5        | Book E     | 90          | 100       | Completed    | Delete  |
-------------------------------------------------
| Home | Create Chunk | My Chunks | Help | Logout|
-------------------------------------------------
```

#### **4. Halaman Detail Chunk**
```
-------------------------------------------------
| Chunk Details                                 |
-------------------------------------------------
| Chunk ID: 1                                   |
| Book Title: Book A                            |
| Start Index: 10                               |
| End Index: 20                                 |
| Text Chunk:                                   |
| [______________________________]              |
|                                               |
| Actions:                                      |
| - Edit                                        |
| - Delete                                      |
| - Back                                        |
-------------------------------------------------
| Home | Create Chunk | My Chunks | Help | Logout|
-------------------------------------------------
```

### **Penjelasan Mockup UI**

#### **1. Halaman Utama (Dashboard)**
- **Quick Actions**: Tombol cepat untuk mengakses fitur utama seperti membuat chunk baru dan melihat daftar chunk yang telah dibuat.
- **Recent Chunks**: Daftar chunk terakhir yang dibuat dengan status (e.g., "In Progress", "Completed").

#### **2. Halaman Pembuatan Chunk Baru**
- **Upload Text Source**: Tombol untuk mengunggah file teks atau area teks untuk mengetik atau menempelkan teks.
- **Chunk Details**: Formulir untuk menentukan detail chunk seperti `book_title`, `start_index`, `end_index`, `text_chunk`, dan `chunk_id`.
- **Actions**: Tombol untuk menyimpan atau membatalkan.

#### **3. Halaman Daftar Chunk yang Dibuat**
- **Tabel**: Menampilkan daftar chunk dengan ID, judul buku, indeks awal, indeks akhir, status, dan aksi (Edit, Delete, View).

#### **4. Halaman Detail Chunk**
- **Informasi Chunk**: Menampilkan informasi lengkap tentang chunk tertentu.
- **Actions**: Tombol untuk mengedit, menghapus, atau kembali ke halaman daftar chunk.