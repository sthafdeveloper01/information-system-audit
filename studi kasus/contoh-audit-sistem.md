# Studi Kasus: Audit Sistem Aplikasi Keuangan Internal

---

## Latar Belakang
PT Maju Bersama menggunakan aplikasi berbasis web untuk memproses pengajuan dan pencairan dana operasional harian. Manajemen meminta dilakukan audit sistem informasi setelah ditemukan selisih pencatatan kas kecil pada kuartal sebelumnya.

## Ruang Lingkup Audit
1. Kontrol akses pengguna dan pemisahan tugas (*Segregation of Duties*).
2. Validasi input transaksi dan pencatatan *audit trail*.
3. Prosedur pencadangan basis data (*database backup*).

## Hasil Pemeriksaan & Temuan Utama

### 1. Lemahnya Pemisahan Tugas (Risiko: Tinggi)
- **Temuan:** Staf bagian keuangan memiliki hak akses untuk membuat pengajuan dana sekaligus menyetujui pencairannya sendiri pada sistem.
- **Rekomendasi:** Memisahkan peran (*role*) di dalam sistem sehingga pembuat pengajuan (*maker*) berbeda dengan penyetuju (*checker/approver*).

### 2. Tidak Ada Pembatasan Nominal Input (Risiko: Sedang)
- **Temuan:** Kolom input nominal pengajuan menerima angka negatif maupun nilai tanpa batas maksimal, sehingga rawan kesalahan ketik (*human error*).
- **Rekomendasi:** Menambahkan aturan validasi input pada aplikasi agar menolak angka negatif dan menerapkan batas persetujuan berjenjang.

### 3. File Backup Disimpan di Server yang Sama (Risiko: Tinggi)
- **Temuan:** File hasil *backup* harian disimpan di partisi hard disk yang sama dengan aplikasi utama. Jika server rusak total, data cadangan akan ikut hilang.
- **Rekomendasi:** Menerapkan strategi penyimpanan cadangan di lokasi terpisah (*off-site* atau penyimpanan *cloud* terenkripsi).

## Kesimpulan Studi Kasus
Aplikasi belum memiliki kontrol internal yang memadai untuk mencegah kesalahan transaksi dan kehilangan data. Penerapan pemisahan hak akses serta perbaikan manajemen *backup* menjadi prioritas utama perbaikan.

---
