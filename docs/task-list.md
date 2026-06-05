# 📝 Task List — Pembagian Kerja Tim StokWarung

> **Jumlah Anggota**: 3 orang  
> **Durasi MVP**: 4 Minggu  
> **Referensi**: [PRD_StokWarung.md](./PRD_StokWarung.md)

---

## 👥 Pembagian Anggota & Tanggung Jawab

| Anggota | Peran | Modul Tanggung Jawab |
|---|---|---|
| **Anggota 1** | Foundation & Auth Lead | Setup Project, Autentikasi, Dashboard, Pengaturan |
| **Anggota 2** | Inventory Lead | Manajemen Barang, Barcode Scanner, Reminder & Notifikasi |
| **Anggota 3** | Transaction Lead | Transaksi POS, Buku Utang, Laporan & Export PDF |

---

## 📊 Diagram Pembagian Modul

```
┌─────────────────────────────────────────────────────────────┐
│                      STOKWARUNG APP                         │
├───────────────────┬───────────────────┬─────────────────────┤
│    ANGGOTA 1      │    ANGGOTA 2      │     ANGGOTA 3       │
│   🏗️ Foundation   │   📦 Inventory    │    🛒 Transaction   │
├───────────────────┼───────────────────┼─────────────────────┤
│ • Project Setup   │ • CRUD Barang     │ • POS / Kasir       │
│ • Theme & Design  │ • Scan Barcode    │ • Keranjang Belanja │
│ • Routing         │ • Kategori Barang │ • Pembayaran        │
│ • Auth (Login/    │ • Update Stok     │ • Buku Utang        │
│   Register)       │ • Reminder Stok   │ • Data Pelanggan    │
│ • Role Management │ • Reminder Exp    │ • Laporan Harian    │
│ • Dashboard Owner │ • Notifikasi      │ • Laporan Mingguan  │
│ • Dashboard Kasir │ • Alert Page      │ • Grafik & Chart    │
│ • Pengaturan Toko │                   │ • Export PDF        │
│ • Manajemen Kasir │                   │                     │
└───────────────────┴───────────────────┴─────────────────────┘
```

---

## 📅 MINGGU 1 — Setup & Foundation

### Anggota 1 — Project Setup, Theme, Auth

- [ ] **Setup project Flutter & struktur folder**
  - [ ] Buat folder structure sesuai PRD (features/, core/, app/)
  - [ ] Setup `pubspec.yaml` dengan semua dependencies
  - [ ] Jalankan `flutter pub get`
- [ ] **Design System & Theme**
  - [ ] Buat `app/theme.dart` — warna, typography, spacing
  - [ ] Buat color palette (primary, secondary, error, success, warning)
  - [ ] Buat shared widgets: `AppButton`, `AppTextField`, `AppCard`
  - [ ] Setup Google Fonts
- [ ] **Routing / Navigasi**
  - [ ] Setup `go_router` dengan semua routes
  - [ ] Buat route guard berdasarkan role (Owner/Kasir)
  - [ ] Buat Bottom Navigation Bar (Owner: 4 tab, Kasir: 3 tab)
- [ ] **Firebase Setup**
  - [ ] Setup Firebase project (console)
  - [ ] Integrasi `firebase_core` ke Flutter
  - [ ] Setup Firestore database & security rules
  - [ ] Setup Firebase Auth
- [ ] **Autentikasi — AUTH-01 s/d AUTH-06**
  - [ ] Halaman Login (email & password)
  - [ ] Halaman Register Owner (nama toko, email, password)
  - [ ] Fitur Lupa Password
  - [ ] Auth service (login, register, logout, cek session)
  - [ ] Role-based redirect setelah login
  - [ ] Splash screen + cek auth state

### Anggota 2 — Data Model & Barang Foundation

- [ ] **Data Models**
  - [ ] Buat model `Barang` (entity + model + fromJson/toJson)
  - [ ] Buat model `Kategori`
  - [ ] Buat repository interface `BarangRepository`
- [ ] **Firestore Collections Setup**
  - [ ] Desain struktur koleksi: `toko/{tokoId}/barang`
  - [ ] Desain struktur koleksi: `toko/{tokoId}/kategori`
  - [ ] Buat seed data untuk testing
- [ ] **Barcode Scanner Service**
  - [ ] Setup `mobile_scanner` package
  - [ ] Buat `BarcodeService` wrapper
  - [ ] Buat widget `BarcodeScannerView` reusable
  - [ ] Handle permissions kamera

### Anggota 3 — Data Model Transaksi & Utang

- [ ] **Data Models**
  - [ ] Buat model `Transaksi` + `TransaksiItem`
  - [ ] Buat model `Pelanggan`
  - [ ] Buat model `Utang`
  - [ ] Buat repository interfaces
- [ ] **Firestore Collections Setup**
  - [ ] Desain struktur koleksi: `toko/{tokoId}/transaksi`
  - [ ] Desain struktur koleksi: `toko/{tokoId}/pelanggan`
  - [ ] Desain struktur koleksi: `toko/{tokoId}/utang`
- [ ] **Utility Functions**
  - [ ] Format currency Rupiah (`Rp 1.000.000`)
  - [ ] Format tanggal Indonesia (`Kamis, 5 Juni 2026`)
  - [ ] Kalkulasi margin, laba, kembalian

---

## 📅 MINGGU 2 — Core Features (Barang & Transaksi)

### Anggota 1 — Dashboard

- [ ] **Dashboard Owner**
  - [ ] Card: Laba Hari Ini
  - [ ] Card: Total Barang
  - [ ] Card: Transaksi Hari Ini
  - [ ] Card: Total Piutang
  - [ ] Section: Alert barang perlu perhatian (stok rendah & kedaluwarsa)
  - [ ] Pull-to-refresh
- [ ] **Dashboard Kasir**
  - [ ] Tombol besar "Mulai Transaksi"
  - [ ] Info transaksi hari ini
  - [ ] Quick access: Cari Barang, Buku Utang
- [ ] **Tambah Kasir — AUTH-03**
  - [ ] Halaman form tambah kasir (username, password)
  - [ ] Simpan kasir ke Firestore dengan role `kasir`
  - [ ] Daftar kasir di halaman pengaturan

### Anggota 2 — Manajemen Barang (CRUD)

- [ ] **Daftar Barang — STK-05**
  - [ ] Halaman list barang dengan search bar
  - [ ] Filter berdasarkan kategori
  - [ ] Sorting (nama, stok, harga)
  - [ ] Empty state jika belum ada barang
- [ ] **Tambah Barang — STK-01**
  - [ ] Form: nama, barcode (manual / scan), kategori, satuan
  - [ ] Form: harga beli, harga jual (auto-hitung margin)
  - [ ] Form: stok awal, stok minimum
  - [ ] Form: tanggal kedaluwarsa (date picker, opsional)
  - [ ] Validasi input
  - [ ] Simpan ke Firestore
- [ ] **Edit Barang — STK-03**
  - [ ] Pre-fill form dengan data existing
  - [ ] Update ke Firestore
- [ ] **Hapus Barang — STK-04**
  - [ ] Konfirmasi dialog sebelum hapus
  - [ ] Soft delete / hard delete
- [ ] **Detail Barang — STK-06**
  - [ ] Tampilkan semua info barang
  - [ ] Tampilkan margin (Rp & %)
  - [ ] Tombol edit & hapus (hanya Owner)
- [ ] **Update Stok — STK-07**
  - [ ] Dialog tambah/kurangi stok (restock)
  - [ ] Catat riwayat perubahan stok
- [ ] **Kategori Barang — STK-09**
  - [ ] CRUD kategori
  - [ ] Default kategori: Makanan, Minuman, Sembako, Rokok, Lainnya

### Anggota 3 — Transaksi Penjualan (POS)

- [ ] **Halaman POS / Kasir — TRX-01**
  - [ ] Layout kasir: search bar + list barang + keranjang
  - [ ] Tambah item ke keranjang via search — TRX-02
  - [ ] Tambah item ke keranjang via scan barcode — TRX-02
- [ ] **Keranjang Belanja**
  - [ ] List item di keranjang
  - [ ] Atur jumlah (+ / −) — TRX-03
  - [ ] Hapus item dari keranjang — TRX-04
  - [ ] Total otomatis — TRX-05
- [ ] **Pembayaran — TRX-06, TRX-07**
  - [ ] Halaman pembayaran
  - [ ] Pilih metode: Tunai / Utang
  - [ ] Input jumlah bayar (tunai) → hitung kembalian
  - [ ] Pilih pelanggan (utang) → catat piutang
- [ ] **Simpan Transaksi — TRX-08**
  - [ ] Simpan ke Firestore
  - [ ] Otomatis kurangi stok barang
  - [ ] Tampilkan struk/ringkasan transaksi
  - [ ] Reset keranjang setelah selesai

---

## 📅 MINGGU 3 — Utang, Reminder & Laporan

### Anggota 1 — Pengaturan & Polish Auth

- [ ] **Halaman Pengaturan — SET-01 s/d SET-05**
  - [ ] Profil toko (nama, alamat, no HP)
  - [ ] Manajemen kasir (daftar, nonaktifkan, hapus)
  - [ ] Ubah password
  - [ ] Set stok minimum default
  - [ ] Pengaturan reminder (H-7, H-3, H-1)
- [ ] **Polish & Integrasi**
  - [ ] Pastikan role guard bekerja di semua halaman
  - [ ] Kasir tidak bisa akses halaman terlarang
  - [ ] Loading states & error handling di Auth
  - [ ] Session management (auto logout)
- [ ] **Offline Support (Dasar)**
  - [ ] Setup Hive untuk local caching
  - [ ] Cache data barang untuk offline access
  - [ ] Sync strategy saat kembali online

### Anggota 2 — Reminder & Notifikasi

- [ ] **Reminder Stok Hampir Habis — REM-01**
  - [ ] Query barang dengan stok ≤ stok minimum
  - [ ] Tampilkan badge count di ikon notifikasi
  - [ ] Card alert di dashboard Owner
- [ ] **Reminder Kedaluwarsa — REM-02**
  - [ ] Query barang dengan kedaluwarsa ≤ 7 hari
  - [ ] Klasifikasi: 🟢 7 hari, 🟡 3 hari, 🔴 1 hari / lewat
  - [ ] Push notification (local notification)
- [ ] **Halaman Alert — REM-03, REM-04**
  - [ ] Daftar semua barang yang perlu perhatian
  - [ ] Tab: Stok Rendah | Kedaluwarsa
  - [ ] Quick action: langsung ke restock / detail barang
- [ ] **Local Notification Service**
  - [ ] Setup `flutter_local_notifications`
  - [ ] Schedule daily check untuk stok & kedaluwarsa
  - [ ] Notification channel & permission handling

### Anggota 3 — Buku Utang Pelanggan

- [ ] **Tambah Pelanggan — UTG-01**
  - [ ] Form: nama, nomor HP (opsional)
  - [ ] Simpan ke Firestore
- [ ] **Daftar Pelanggan — UTG-04**
  - [ ] List pelanggan dengan total utang masing-masing
  - [ ] Search pelanggan
  - [ ] Sorting: nama / total utang
- [ ] **Detail Utang Pelanggan — UTG-05**
  - [ ] Riwayat utang & pembayaran per pelanggan
  - [ ] Total utang saat ini
  - [ ] Timeline: tanggal, jumlah, keterangan
- [ ] **Bayar Utang — UTG-03**
  - [ ] Form: jumlah bayar, keterangan
  - [ ] Bayar sebagian / lunas
  - [ ] Update sisa utang
- [ ] **Riwayat Transaksi — TRX-09, TRX-10**
  - [ ] Daftar transaksi hari ini (semua user)
  - [ ] Filter berdasarkan tanggal
  - [ ] Detail transaksi (Owner only)

---

## 📅 MINGGU 4 — Laporan, Polish & Testing

### Anggota 1 — Final Integration & Testing

- [ ] **Integrasi Antar Modul**
  - [ ] Pastikan dashboard Owner menampilkan data real dari semua modul
  - [ ] Pastikan dashboard Kasir terintegrasi dengan transaksi
  - [ ] Test flow lengkap: Login → Dashboard → Fitur → Logout
- [ ] **UI Polish**
  - [ ] Konsistensi design di semua halaman
  - [ ] Animasi transisi antar halaman
  - [ ] Loading skeleton / shimmer effect
  - [ ] Empty states untuk semua list
  - [ ] Snackbar & toast untuk feedback user
- [ ] **Bug Fixes & Testing**
  - [ ] Test semua flow Owner
  - [ ] Test semua flow Kasir
  - [ ] Test permission (kasir tidak bisa akses fitur owner)
  - [ ] Fix bugs yang ditemukan

### Anggota 2 — Polish Inventory & Testing

- [ ] **Polish Manajemen Barang**
  - [ ] Optimasi pencarian barang (debounce search)
  - [ ] Gambar barang (opsional, foto dari kamera)
  - [ ] Batch update stok
  - [ ] Konfirmasi & validasi di semua form
- [ ] **Polish Reminder**
  - [ ] Pastikan notifikasi muncul tepat waktu
  - [ ] Handle edge cases (barang tanpa tanggal exp, stok 0)
  - [ ] Test notification di berbagai kondisi
- [ ] **Testing Modul Inventory**
  - [ ] Test CRUD barang lengkap
  - [ ] Test scan barcode di berbagai produk
  - [ ] Test reminder stok & kedaluwarsa
  - [ ] Fix bugs yang ditemukan

### Anggota 3 — Laporan & Export

- [ ] **Laporan Laba Harian — LAP-01**
  - [ ] Total penjualan, total modal, laba bersih
  - [ ] Jumlah transaksi, rata-rata per transaksi
  - [ ] Breakdown: tunai vs utang
- [ ] **Laporan Penjualan Harian — LAP-02**
  - [ ] Daftar transaksi per hari
  - [ ] Date picker untuk pilih tanggal
- [ ] **Laporan Mingguan — LAP-03**
  - [ ] Grafik tren penjualan 7 hari (line chart)
  - [ ] Grafik tren laba 7 hari (bar chart)
  - [ ] Setup `fl_chart` package
- [ ] **Laporan Bulanan — LAP-04**
  - [ ] Ringkasan per bulan
  - [ ] Perbandingan dengan bulan sebelumnya
- [ ] **Barang Terlaris & Margin Tertinggi — LAP-05, LAP-06**
  - [ ] Ranking top 10 barang terlaris
  - [ ] Ranking top 10 barang margin tertinggi
- [ ] **Export PDF — LAP-07**
  - [ ] Generate laporan harian ke PDF
  - [ ] Share / simpan PDF
  - [ ] Setup `pdf` + `printing` package
- [ ] **Testing Modul Transaksi & Laporan**
  - [ ] Test flow transaksi lengkap (tunai & utang)
  - [ ] Test buku utang (catat, bayar sebagian, lunas)
  - [ ] Test laporan dengan data nyata
  - [ ] Fix bugs yang ditemukan

---

## 🔗 Dependencies Antar Anggota

Berikut ketergantungan antar task yang perlu diperhatikan:

```
MINGGU 1:
  Anggota 1 (Setup + Auth) ──HARUS SELESAI DULUAN──► Anggota 2 & 3
  │                                                    (butuh project 
  │                                                     structure & Firebase)
  │
MINGGU 2:
  Anggota 2 (Data Barang) ──────────────────────────► Anggota 3 
  │                                                    (POS butuh data barang
  │                                                     untuk keranjang)
  │
MINGGU 3:
  Anggota 3 (Transaksi) ───────────────────────────► Anggota 3 
  │                                                    (Utang & Laporan butuh
  │                                                     data transaksi)
  │
  Anggota 2 (Reminder) ────────────────────────────► Anggota 1 
                                                       (Dashboard butuh data
                                                        alert untuk ditampilkan)
```

### ⚠️ Koordinasi Penting

| Waktu | Yang Harus Dilakukan |
|---|---|
| **Akhir Minggu 1** | Anggota 1 push project structure + Auth ke Git, Anggota 2 & 3 pull |
| **Awal Minggu 2** | Semua anggota sepakat format data model (JSON structure) |
| **Akhir Minggu 2** | Anggota 2 push modul Barang, Anggota 3 bisa integrasikan ke POS |
| **Awal Minggu 3** | Code review bersama, merge semua branch |
| **Akhir Minggu 3** | Semua fitur core selesai, mulai integrasi & testing |
| **Minggu 4** | Testing bersama, bug fixing, polish UI |

---

## 📋 Git Branching Strategy

```
main
 ├── develop
 │    ├── feature/auth          ← Anggota 1
 │    ├── feature/dashboard     ← Anggota 1
 │    ├── feature/settings      ← Anggota 1
 │    ├── feature/barang        ← Anggota 2
 │    ├── feature/barcode       ← Anggota 2
 │    ├── feature/reminder      ← Anggota 2
 │    ├── feature/transaksi     ← Anggota 3
 │    ├── feature/utang         ← Anggota 3
 │    └── feature/laporan       ← Anggota 3
 │
 └── release/v1.0.0
```

**Aturan Git:**
1. Setiap anggota kerja di branch masing-masing
2. Pull request ke `develop` setelah fitur selesai
3. Minimal 1 anggota lain review sebelum merge
4. `main` branch hanya untuk release yang sudah stabil

---

## ✅ Checklist Sebelum Release

- [ ] Semua fitur MVP berfungsi
- [ ] Login & register berjalan normal
- [ ] Role Owner & Kasir bekerja sesuai permission
- [ ] CRUD barang tidak ada bug
- [ ] Scan barcode berfungsi
- [ ] Transaksi (tunai & utang) berjalan lancar
- [ ] Buku utang tercatat dan bisa dibayar
- [ ] Laporan laba harian menampilkan data benar
- [ ] Reminder stok & kedaluwarsa muncul
- [ ] Tidak ada crash / error fatal
- [ ] UI konsisten dan responsif
- [ ] Tested di minimal 2 device Android berbeda
- [ ] Tested di Chrome (web)

---

*Dibuat pada: 5 Juni 2026*  
*Update terakhir: —*
