# REST API Examples

Dua REST API kecil berbasis Node.js dan Express: pengelolaan item berbasis file JSON dan daftar data negara contoh.

## Requirements

- Node.js
- npm

## Install

Jalankan dari root repository:

```bash
npm install
```

## Run the item API

```bash
node app.js
```

Default URL: `http://localhost:5000/items`.

| Method | Endpoint | Action |
|---|---|---|
| GET | `/items` | List seluruh item |
| GET | `/items/:id` | Ambil item berdasarkan ID |
| POST | `/items` | Tambah item |
| PUT | `/items/:id` | Perbarui item |
| DELETE | `/items/:id` | Hapus item |

Data item dibaca dan ditulis ke `data.json`.

## Run the countries API

`server.js` menyediakan endpoint `GET /countries`. Kedua file server menggunakan port default 5000, jadi jalankan salah satunya pada satu waktu atau tentukan port berbeda.

PowerShell:

```powershell
$env:PORT=5001
node server.js
```

macOS / Linux:

```bash
PORT=5001 node server.js
```

Countries API kemudian tersedia di `http://localhost:5001/countries`.

## Scope

Ini adalah contoh API pembelajaran dengan data lokal. Endpoint belum dilengkapi autentikasi atau otorisasi untuk penggunaan produksi.
