### **Mockup UI untuk Manajer Dataset**

#### **1. Halaman Utama (Dashboard)**
```
-------------------------------------------------
| Dashboard Manajer Dataset                     |
-------------------------------------------------
| Welcome, [Nama Pengguna]!                      |
|                                               |
| Quick Actions:                                |
| - Upload Source Text                          |
| - Import Text Documents                       |
| - Manage Dataset                              |
| - Export Dataset                              |
|                                               |
| Recent Datasets:                              |
| - Dataset 1 (In Progress)                     |
| - Dataset 2 (Completed)                       |
| - Dataset 3 (Completed)                       |
| - Dataset 4 (In Progress)                     |
| - Dataset 5 (Completed)                       |
-------------------------------------------------
| Home | Upload | Import | Manage | Export | Logout|
-------------------------------------------------
```

#### **2. Halaman Unggah Sumber Teks**
```
-------------------------------------------------
| Upload Source Text                            |
-------------------------------------------------
| Upload New Text Source:                       |
| - File Upload: [Browse]                       |
| - Text Area:                                  |
|   [______________________________]            |
|                                               |
| Actions:                                      |
| - Upload                                      |
| - Cancel                                      |
-------------------------------------------------
| Home | Upload | Import | Manage | Export | Logout|
-------------------------------------------------
```

#### **3. Halaman Impor Dokumen Teks**
```
-------------------------------------------------
| Import Text Documents                         |
-------------------------------------------------
| Select Text Source:                           |
| - [Dropdown]                                  |
|                                               |
| Import Options:                               |
| - [Checkbox] Auto Generate Chunks             |
| - [Checkbox] Auto Assign Chunk Details        |
|                                               |
| Actions:                                      |
| - Import                                      |
| - Cancel                                      |
-------------------------------------------------
| Home | Upload | Import | Manage | Export | Logout|
-------------------------------------------------
```

#### **4. Halaman Kelola Dataset**
```
-------------------------------------------------
| Manage Dataset                                |
-------------------------------------------------
| Dataset ID | Dataset Name | Status | Actions  |
|-----------------------------------------------|
| 1          | Dataset A     | In Progress  | Edit    |
| 2          | Dataset B     | Completed    | Delete  |
| 3          | Dataset C     | Completed    | View    |
| 4          | Dataset D     | In Progress  | Edit    |
| 5          | Dataset E     | Completed    | Delete  |
-------------------------------------------------
| Home | Upload | Import | Manage | Export | Logout|
-------------------------------------------------
```

#### **5. Halaman Ekspor Dataset**
```
-------------------------------------------------
| Export Dataset                                |
-------------------------------------------------
| Select Dataset:                               |
| - [Dropdown]                                  |
|                                               |
| Export Options:                               |
| - [Checkbox] Include Completed Chunks         |
| - [Checkbox] Include Validated Chunks         |
|                                               |
| Actions:                                      |
| - Export                                      |
| - Cancel                                      |
-------------------------------------------------
| Home | Upload | Import | Manage | Export | Logout|
-------------------------------------------------
```

### **Penjelasan Mockup UI**

#### **1. Halaman Utama (Dashboard)**
- **Quick Actions**: Tombol cepat untuk mengakses fitur utama seperti unggah sumber teks, impor dokumen teks, kelola dataset, dan ekspor dataset.
- **Recent Datasets**: Daftar dataset terakhir yang dikerjakan dengan status (e.g., "In Progress", "Completed").

#### **2. Halaman Unggah Sumber Teks**
- **File Upload**: Tombol untuk mengunggah file teks.
- **Text Area**: Area teks untuk mengetik atau menempelkan teks.
- **Actions**: Tombol untuk mengunggah atau membatalkan.

#### **3. Halaman Impor Dokumen Teks**
- **Select Text Source**: Dropdown untuk memilih sumber teks yang akan diimpor.
- **Import Options**: Opsi untuk mengotomatisasi pembuatan chunk dan penugasan detail chunk.
- **Actions**: Tombol untuk mengimpor atau membatalkan.

#### **4. Halaman Kelola Dataset**
- **Tabel**: Menampilkan daftar dataset dengan ID, nama, status, dan aksi (Edit, Delete, View).

#### **5. Halaman Ekspor Dataset**
- **Select Dataset**: Dropdown untuk memilih dataset yang akan diekspor.
- **Export Options**: Opsi untuk menyertakan chunk yang telah selesai dan divalidasi.
- **Actions**: Tombol untuk mengekspor atau membatalkan.