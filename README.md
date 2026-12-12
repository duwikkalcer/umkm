# Stok UMKM

Program catat stok barang untuk UMKM, jalan di terminal, dibuat pakai bahasa C.

## 1. Anggota Kelompok

| No | Nama | NIM | Bagian |
|----|------|-----|--------|
| 1 | Israfil | 261402109 | Struct, konstanta, simpan dan muat file (`muatData`, `simpanData`) |
| 2 | Widi | 261402125 | Tambah barang (`tambahBarang`) |
| 3 | Marcel | 261402063 | Lihat barang dan menu utama (`lihatBarang`, `main`) |
| 4 | Rajam | 261402005 | Cari, hapus, urutkan barang (`cariIndex`, `hapusBarang`, `urutkanBarang`) |
| 5 | Rizky Dwi | 261402115 | Barang masuk dan terjual (`ubahStok`, `prosesStok`) |
| 6 | Rizky Rahmadhansyah | 261402023 | Hitung modal dan laba kotor pakai rekursi (`hitungModal`, `hitungLabaKotor`) |

## 2. Deskripsi & Skenario Program

Banyak pemilik UMKM masih mencatat stok barang di buku. Kalau catatannya salah atau hilang, stok jadi tidak jelas. Sering juga baru ketahuan barang habis pas ada pembeli yang nyari. Pemilik juga susah ngitung berapa modal yang sudah keluar buat stok dan berapa untung kalau semua stok terjual.

Program ini dibuat untuk bantu hal itu. Cara pakainya:

1. Pemilik input barang baru lengkap dengan harga beli, harga jual, dan stok awal.
2. Kalau barang datang dari supplier, pilih menu Barang Masuk. Kalau barang laku, pilih Barang Terjual. Stok akan bertambah atau berkurang otomatis.
3. Menu Lihat Barang menampilkan semua barang dalam tabel. Barang yang stoknya tinggal 5 atau kurang diberi peringatan restock. Di bawah tabel ada modal, laba kotor, dan laba bersih.
4. Barang bisa dihapus atau diurutkan berdasarkan nama.
5. Setiap perubahan langsung disimpan ke file, jadi datanya masih ada waktu program dibuka lagi.

Rumus yang dipakai:
- Modal = jumlah (harga beli x stok) semua barang
- Laba kotor = jumlah (harga jual x stok) semua barang
- Laba bersih = laba kotor dikurangi modal

## 3. Alur Program

```mermaid
flowchart TD
    A([Mulai]) --> B[muatData: baca data_barang.dat]
    B --> C[Tampilkan menu]
    C --> D[/Input pilihan menu/]
    D --> E{Pilihan?}
    E -->|1| F[lihatBarang]
    E -->|2| G[tambahBarang]
    E -->|3| H[prosesStok - barang masuk]
    E -->|4| I[prosesStok - barang terjual]
    E -->|5| J[hapusBarang]
    E -->|6| K[urutkanBarang]
    E -->|lainnya| L[Menu belum ada]
    E -->|0| M[Pesan keluar]
    F --> N{Pilihan = 0?}
    G --> N
    H --> N
    I --> N
    J --> N
    K --> N
    L --> N
    N -->|Tidak| C
    M --> O([Selesai])
```

Secara singkat:

1. Program mulai, lalu membaca data lama dari `data_barang.dat`. Kalau file belum ada, datanya kosong.
2. Menu ditampilkan dan pengguna memilih nomor menu.
3. Fungsi yang sesuai dijalankan. Kalau ada data yang berubah, langsung disimpan ke file.
4. Menu muncul lagi terus sampai pengguna memilih 0, lalu program selesai.

## 4. Struktur Data & Variabel Utama

Konstanta di `umkm.h`:

| Konstanta | Nilai | Kegunaan |
|-----------|-------|----------|
| `MAX_BARANG` | `100` | Jumlah maksimal barang di array |
| `FILE_DATA` | `"data_barang.dat"` | Nama file tempat data disimpan |

`struct Barang` menyimpan data satu barang:

| Atribut | Tipe | Keterangan |
|---------|------|------------|
| `id` | `int` | Nomor barang, dibuat otomatis (ID terbesar + 1) |
| `nama` | `char[30]` | Nama barang, maksimal 29 karakter |
| `hargaBeli` | `int` | Harga beli dari supplier |
| `harga` | `int` | Harga jual |
| `stok` | `int` | Jumlah stok sekarang |

Variabel utama di `main`:

| Variabel | Tipe | Keterangan |
|----------|------|------------|
| `daftar` | `struct Barang[MAX_BARANG]` | Array yang menampung semua barang |
| `jumlah` | `int` | Jumlah barang yang ada sekarang |
| `pilih` | `int` | Nomor menu yang dipilih pengguna |

## 5. Daftar Fungsi & Prosedur

Kode dibagi jadi dua file. `umkm.h` berisi konstanta, `struct Barang`, dan prototype semua fungsi. `umkm.c` berisi isi semua fungsi dan `main`.

| Fungsi | Parameter | Kegunaan | Dikerjakan |
|--------|-----------|----------|------------|
| `muatData` | `struct Barang daftar[]`, `int *jumlah` | Baca data dari file ke array waktu program mulai | Israfil |
| `simpanData` | `struct Barang daftar[]`, `int jumlah` | Tulis isi array ke file | Israfil |
| `tambahBarang` | `struct Barang daftar[]`, `int *jumlah` | Tambah barang baru, buat ID otomatis, cek input tidak boleh minus | Widi |
| `lihatBarang` | `struct Barang daftar[]`, `int jumlah` | Tampilkan tabel barang, peringatan stok menipis, modal, laba kotor, dan laba bersih | Marcel |
| `cariIndex` | `struct Barang daftar[]`, `int jumlah`, `int id` | Cari posisi barang dari ID, hasilnya `-1` kalau tidak ketemu | Rajam |
| `hapusBarang` | `struct Barang daftar[]`, `int *jumlah` | Hapus barang dari ID, elemen setelahnya digeser ke kiri | Rajam |
| `urutkanBarang` | `struct Barang daftar[]`, `int jumlah` | Urutkan barang berdasarkan nama (A-Z) pakai bubble sort | Rajam |
| `ubahStok` | `struct Barang *b`, `int jumlah` | Tambah atau kurangi stok satu barang, hasilnya `0` kalau stok tidak cukup | Rizky Dwi |
| `prosesStok` | `struct Barang daftar[]`, `int jumlah`, `int masuk` | Minta ID dan jumlah, lalu proses barang masuk (`masuk = 1`) atau terjual (`masuk = 0`) | Rizky Dwi |
| `hitungModal` | `struct Barang daftar[]`, `int n` | Hitung total (harga beli x stok) secara rekursif | Rizky Rahmadhansyah |
| `hitungLabaKotor` | `struct Barang daftar[]`, `int n` | Hitung total (harga jual x stok) secara rekursif | Rizky Rahmadhansyah |
| `main` | - | Muat data, tampilkan menu, panggil fungsi sesuai pilihan | Marcel |

## 6. Implementasi Teknis Tambahan

| Konsep | Letak di `umkm.c` | Penjelasan |
|--------|-------------------|------------|
| File handling | `muatData` (baris 9-17), `simpanData` (baris 19-27) | Pakai `fopen` mode `"rb"` dan `"wb"`, `fread` dan `fwrite` untuk baca/tulis array struct ke file biner, lalu `fclose` |
| Pointer | `ubahStok` (baris 159), dipanggil di `prosesStok` (baris 189) | Parameter `struct Barang *b` mengubah stok barang yang asli di array. Dipanggil dengan `&daftar[idx]` |
| Pointer | `muatData`, `tambahBarang`, `hapusBarang` | Parameter `int *jumlah` supaya perubahan jumlah barang ikut berubah di `main` |
| Nested loop | `lihatBarang` (baris 84-95) | Loop luar jalan per barang, loop dalam mencetak tanda `!` sebanyak stok untuk barang yang stoknya 5 atau kurang |
| Nested loop | `urutkanBarang` (baris 141-149) | Bubble sort, loop luar untuk putaran, loop dalam untuk membandingkan dan menukar dua nama yang bersebelahan |
| Rekursi | `hitungModal` (baris 201-206), `hitungLabaKotor` (baris 208-213) | Menjumlahkan harga x stok dari barang terakhir sampai pertama, berhenti kalau `n == 0` |

## 7. Cara Menjalankan Program

`umkm.c` dan `umkm.h` harus ada di folder yang sama.

Kompilasi:

```bash
gcc umkm.c -o umkm
```

`umkm.h` tidak perlu ditulis di perintah karena sudah dipanggil lewat `#include "umkm.h"` di dalam `umkm.c`.

Jalankan:

```bash
./umkm        # Linux / macOS
umkm.exe      # Windows
```

File `data_barang.dat` akan terbuat sendiri di folder yang sama setelah ada data yang disimpan.

Contoh tampilan menu Lihat Barang:

```
ID    Nama                 H.Beli     H.Jual     Stok
------------------------------------------------------
1     Indomie              3000       3500       3      (restock dong stok dah mau abis tuh) !!!
------------------------------------------------------
Modal       : Rp9000
Laba kotor  : Rp10500
Laba bersih : Rp1500
```

## Batasan

- Maksimal 100 barang.
- Nama barang maksimal 29 karakter.
- Kalau kolom angka diisi huruf, program belum bisa menanganinya.
