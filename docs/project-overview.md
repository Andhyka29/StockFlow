# Khwarizmi StockFlow
## Project Overview

**Project Type:** Inventory & Procurement Management System  
**Challenge:** Khwarizmi Advanced Engineering Challenge 02  
**Development Mode:** Individual  
**Duration:** 4 Weeks  
**Target Level:** Intermediate to Advanced

## 1. Project Description

Khwarizmi StockFlow merupakan aplikasi web untuk mengelola persediaan barang dan proses pengadaan pada perusahaan yang memiliki dua gudang.

Sistem dirancang untuk mencatat seluruh aktivitas inventaris, meliputi barang masuk, barang keluar, transfer antargudang, permintaan pembelian, penerimaan barang, dan koreksi stok.

Aplikasi harus menjaga konsistensi saldo persediaan melalui pencatatan transaksi yang dapat ditelusuri dan diaudit.

## 2. Background

Proyek ini didasarkan pada studi kasus perusahaan produksi yang menghadapi beberapa permasalahan operasional:

- Perbedaan antara stok fisik dan data aplikasi.
- Permintaan pengeluaran barang yang dapat terjadi secara bersamaan.
- Keterlambatan proses pembelian bahan.
- Kebutuhan untuk menelusuri histori setiap perubahan stok.

StockFlow dikembangkan untuk membantu mengatasi permasalahan tersebut melalui sistem inventaris dan procurement yang terintegrasi.

## 3. Project Objectives

1. Mengelola persediaan barang pada dua gudang secara terpisah.
2. Mencatat seluruh pergerakan barang.
3. Menyediakan proses pengajuan dan persetujuan pembelian.
4. Menjaga konsistensi data persediaan.
5. Mencegah transaksi stok menghasilkan saldo negatif.
6. Menyediakan histori mutasi yang dapat diaudit.
7. Menyediakan laporan stok dan pergerakan barang.

## 4. Main System Modules

- Authentication & Role-Based Access Control.
- Master Data Management.
- Warehouse Management.
- Inventory Management.
- Procurement Management.
- Stock Ledger.
- Stock Adjustment.
- Reporting & CSV Export.

## 5. Advanced Engineering Challenges

- Atomic Stock Transfer.
- Race Condition Prevention.
- Idempotent Transaction Processing.
- Immutable Stock Ledger and Auditable Correction.

Seluruh tantangan tersebut harus dibuktikan melalui implementasi dan automated tests.

## 6. Technology Direction

Teknologi yang direncanakan:

- Next.js App Router.
- TypeScript.
- MySQL.
- Drizzle ORM.
- mysql2.
- Vercel sebagai kandidat deployment platform.

Technology stack merupakan keputusan teknis proyek dan bukan ketentuan eksplisit dari brief.

## 7. Project Constraints

- Dikerjakan secara individual.
- Durasi pengerjaan empat minggu.
- Minimal 15 automated tests.
- Sistem harus memiliki minimal dua gudang, 20 produk, tiga supplier, dan tiga role dalam seed data.
- Aplikasi harus dapat dijalankan dan diuji.
- Repository harus memiliki riwayat commit yang jelas.
- Sistem harus dapat didemonstrasikan dan dijelaskan saat presentasi.

## 8. Success Criteria

Proyek dianggap memenuhi target apabila:

- Fitur utama berjalan sesuai kebutuhan.
- Saldo stok tidak pernah menjadi negatif akibat transaksi yang berhasil.
- Transfer berhasil penuh atau dibatalkan penuh.
- Request berulang tidak menggandakan perubahan stok.
- Saldo stok dapat dicocokkan dengan stock ledger.
- Operator tidak dapat menyetujui pembelian sendiri.
- Minimal 15 automated tests berhasil dijalankan.
- Seluruh output pengumpulan tersedia.
