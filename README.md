# Ticket Ops Dashboard

Dashboard tiketing IT support yang berjalan sepenuhnya di browser. Upload file Excel hasil ekspor sistem tiketing, dashboard otomatis menampilkan:

- Volume & status tiket
- Performa tim dan distribusi beban per engineer
- Tiket berulang dengan skor "purity" dan rekomendasi kelayakan SOP (first-level resolution)

## Cara pakai

Buka halaman GitHub Pages repo ini, lalu upload file `.xlsx` dengan struktur kolom standar (Task ID, Summary, Status, Task Team, Engineer, Category, Sub Category, dst).

## Privasi

Semua pemrosesan terjadi di browser kamu sendiri (JavaScript + SheetJS). Tidak ada data yang dikirim ke server manapun — file Excel tidak pernah meninggalkan device kamu.
