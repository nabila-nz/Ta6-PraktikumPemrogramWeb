# Dashboard Cuaca Dinamis

Dashboard Cuaca Dinamis adalah aplikasi web interaktif berbasis **HTML + TailwindCSS + JavaScript** yang menampilkan cuaca real-time, prakiraan 5 hari, serta fitur favorit kota. Aplikasi ini menggunakan API dari **OpenWeatherMap**.

---

## ✨ Fitur Utama

### 🔹 **1. Cuaca Saat Ini**

* Menampilkan suhu terkini
* Menampilkan kondisi cuaca & ikon dinamis
* Menampilkan detail seperti:

  * Kelembaban
  * Kecepatan angin
  * Tekanan udara
* Pembaruan otomatis setiap 5 menit

### 🔹 **2. Prakiraan Cuaca 5 Hari**

* Mengelompokkan data harian dari API OpenWeatherMap
* Menampilkan suhu minimum & maksimum
* Menampilkan ikon cuaca representatif (jam 12 siang)
* Format kartu desain modern & responsif

### 🔹 **3. Fitur Tema (Dark / Light Mode)**

* Mode gelap & terang
* Disimpan ke `localStorage`
* Diatur otomatis jika user memakai dark mode OS

### 🔹 **4. Pilihan Satuan Suhu**

* Pilihan **Celsius (°C)** atau **Fahrenheit (°F)**
* Perhitungan otomatis dari Kelvin
* Tombol toggle desain modern

### 🔹 **5. Fitur Pencarian Kota + Autocomplete**

* Pencarian nama kota
* Daftar saran otomatis (simulasi mock data)
* Tekan Enter untuk memuat cuaca

### 🔹 **6. Favorit Kota**

* Kota favorit tersimpan di `localStorage`
* Tinggal klik untuk melihat cuacanya

---

## 🧩 Struktur File

```
index.html        → Halaman utama aplikasi
Tailwind CDN      → Styling UI
Font Awesome CDN  → Ikon
JavaScript inline → Logic keseluruhan pada tag <script>
```

---

## 🔑 Pengaturan API

Aplikasi menggunakan API gratis dari **OpenWeatherMap**.
Set API key di bagian ini:

```js
const API_KEY = "YOUR_API_KEY_HERE";
```

Kamu bisa mendapatkan API Key dari:
[https://openweathermap.org/api](https://openweathermap.org/api)

---

## 🚀 Cara Menjalankan

1. Download atau copy file `index.html`
2. Buka langsung menggunakan browser apa pun
3. Pastikan jaringan internet aktif (untuk akses API)

Tidak memerlukan Node.js, hosting, atau backend.

---

## ⚙️ Cara Kerja Singkat

### 1. Saat aplikasi dimulai:

* Mengecek tema dari `localStorage`
* Memuat data cuaca untuk kota default
* Menampilkan kota favorit
* Menjalankan auto-refresh per 5 menit

### 2. Ketika user mencari kota:

* Aplikasi memanggil

  ```
  api.openweathermap.org/data/2.5/weather
  api.openweathermap.org/data/2.5/forecast
  ```
* Data di-render ulang ke UI
* Kota otomatis ditambah ke favorit jika berhasil

### 3. Konversi Suhu

Kelvin → Celsius → Fahrenheit (jika dipilih)

---

## 🖼️ Teknologi yang Digunakan

| Teknologi              | Fungsi                   |
| ---------------------- | ------------------------ |
| **HTML5**              | Struktur tampilan        |
| **TailwindCSS CDN**    | Styling modern responsif |
| **Font Awesome**       | Ikon cuaca & UI          |
| **JavaScript DOM API** | Interaksi UI             |
| **OpenWeatherMap API** | Data cuaca dunia         |

---

## 📦 Fitur Tambahan yang Bisa Dikembangkan

* Geolocation otomatis berdasarkan IP / GPS
* Animasi cuaca (hujan, petir, awan)
* Multi-bahasa
* Mode ringkas atau mode profesional (dengan grafik)
* Penyimpanan favorit berbasis akun

---

## 📜 Lisensi

Proyek ini bebas digunakan untuk belajar maupun pengembangan pribadi.

---
