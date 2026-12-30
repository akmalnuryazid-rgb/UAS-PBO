# 🧋 Aplikasi Kasir Es Teh Solo

Aplikasi kasir untuk mencatat menu, stok, dan transaksi penjualan usaha **Es Teh Solo**, dengan database SQLite.

## ✨ Fitur

Fitur berikut didukung oleh rancangan database:

- 🔐 Data kasir dengan username, PIN (disimpan sebagai hash), dan shift Pagi/Sore
- 📋 Data produk: SKU, ukuran, kategori, harga, dan stok
- 🛒 Transaksi penjualan dengan banyak item
- 🏷️ Diskon per item beserta keterangannya
- 💳 Metode pembayaran Tunai, QRIS, dan Grab
- 🧾 Kode struk, uang bayar, dan kembalian

## 🍹 Menu (57 produk)

| Kategori | Jumlah | Harga |
|---|---|---|
| Teh Rasa | 18 | Rp8.000 – Rp10.000 |
| Teh Susu | 12 | Rp8.000 – Rp12.000 |
| Segar | 11 | Rp4.000 – Rp15.000 |
| Kopi | 7 | Rp10.000 – Rp15.000 |
| Teh | 4 | Rp4.000 – Rp10.000 |
| Susu | 3 | Rp8.000 – Rp10.000 |
| Signature | 2 | Rp12.000 – Rp15.000 |

## 🗄️ Struktur Database

```mermaid
erDiagram
    transaksi ||--o{ detail_transaksi : memiliki
    produk ||--o{ detail_transaksi : dijual_dalam

    kasir {
        int id_kasir PK
        text nama_kasir
        text username UK
        text pin_hash
        text shift
        int aktif
    }
    produk {
        int id_produk PK
        text kode_sku UK
        text nama_produk
        text ukuran
        text kategori
        int harga
        int stok
        text satuan
    }
    transaksi {
        int id_transaksi PK
        text kode_struk UK
        text tanggal
        text nama_pelanggan
        text nama_kasir
        text metode_bayar
        int subtotal
        int total_diskon
        int total_akhir
        int uang_bayar
        int kembalian
        text catatan
    }
    detail_transaksi {
        int id_transaksi PK, FK
        int id_produk PK, FK
        int jumlah
        int harga_satuan
        int subtotal_item
        int diskon_item
        text keterangan_diskon
        int total_item
    }
```

## 🚀 Cara Menggunakan

klik file EsTehSoloBrosist.exe yang saya upload di repository
  

## 🛠️ Teknologi

- SQLite

## 👤 Pembuat

**Akmal Nuryazid** (202512004)
Teknik Informatika, Sekolah Tinggi Teknologi Bontang
