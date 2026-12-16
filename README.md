# NusaMart Threat Modeling

Repository ini berisi dokumentasi Threat Modeling untuk sistem e-commerce NusaMart sebagai bagian dari Tugas 2 Keamanan Siber.

## Deskripsi Proyek

Threat Modeling dilakukan untuk menggambarkan komponen sistem, aliran data, dan batas kepercayaan (trust boundary) pada platform NusaMart. Pemodelan menggunakan OWASP Threat Dragon dengan pendekatan STRIDE.

## Diagram

Dokumentasi DFD dalam proyek ini terdiri dari:

1. **DFD Level 1 - Platform E-Commerce NusaMart**  
   Menggambarkan proses utama sistem NusaMart beserta trust boundary.

2. **DFD Level 2 - Checkout, Order & Konfirmasi Pembayaran**  
   Menggambarkan rincian proses checkout, pemesanan, dan konfirmasi pembayaran.

3. **DFD Level 2 - Dashboard Internal**  
   Menggambarkan proses pengelolaan katalog, harga, stok, pesanan, dan administrasi.

## Struktur Repository

```text
nusamart-threat-modeling/
│
├── DFD/
│   ├── NusaMart_DFD_ThreatDragon.json
│   └── .gitkeep
│
└── README.md
```

## Tools yang Digunakan

- OWASP Threat Dragon
- GitHub

## File Dokumentasi

File Threat Model dapat ditemukan pada folder `DFD` dengan nama:

`NusaMart_DFD_ThreatDragon.json`

File tersebut dapat diimpor kembali ke OWASP Threat Dragon untuk melihat dan mengedit diagram.

## Tujuan

Repository ini digunakan sebagai tempat penyimpanan dan dokumentasi hasil pemodelan ancaman keamanan pada sistem e-commerce NusaMart.
