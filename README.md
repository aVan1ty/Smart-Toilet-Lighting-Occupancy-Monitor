# Smart Toilet Lighting & Occupancy Monitor

> Proyek Mata Kuliah **Sistem Tertanam (SISNAM)** — Kelompok 8

[![Course](https://img.shields.io/badge/Mata%20Kuliah-Sistem%20Tertanam%20(SISNAM)-6A1B9A)](#-kontributor)
[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/Hardware-ESP32-E7352C?logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Dependencies](https://img.shields.io/badge/Dependencies-Zero%20External%20Libs-00C853)](#-panduan-menjalankan)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Smart Toilet Lighting & Occupancy Monitor** adalah proyek kuliah mata kuliah **Sistem Tertanam (SISNAM)** berbasis **ESP32**, sensor radar presensi **HLK-LD2410C (mmWave)**, dan modul **Relay**. Sistem ini dilengkapi server jembatan Python lokal serta antarmuka web modern untuk memantau keterisian bilik/ruang toilet secara real-time dan mengontrol lampu secara otomatis maupun manual.

---

## ✨ Fitur Utama

- **Monitoring Keterisian Multi-Ruang Real-Time** — Pantau banyak unit ESP32 sekaligus dalam satu dashboard (status kamar mandi terisi/kosong, kondisi lampu nyala/mati, durasi status, jumlah deteksi, dan status koneksi).
- **3 Mode Kontrol Lampu** — Pilih **Otomatis** (lampu menyala saat ada orang berdasarkan sensor radar), **Nyalakan** (manual ON), atau **Matikan** (manual OFF) langsung dari dashboard.
- **Mode Simulasi Uji Coba** — Uji seluruh alur deteksi keterisian dan otomatisasi lampu langsung dari browser tanpa perlu perangkat keras ESP32 terpasang.
- **Riwayat Aktivitas Langsung** — Mencatat perubahan kehadiran pengguna toilet dan pergantian mode lampu beserta waktu kejadian.
- **Studio Tema & Kustomisasi Tampilan** — Tersedia **8 tema bawaan** (*Manga/Komik*, *Cyberpunk Neon*, *Modern Slate*, *Clean Studio*, *Retro 8-Bit Arcade*, *Matrix Hacker Terminal*, *Nordic Frost*, dan *Dracula*) serta pembuat tema kustom (*color picker*, tipografi, sudut, bayangan, pola latar, gaya indikator, *live preview*, dan Ekspor/Impor JSON).
- **Tab Teknis & Kode Terintegrasi** — Dokumentasi pinout wiring dan kode firmware `.ino` siap salin tersedia langsung di tab teknis antarmuka web.

---

## 🏗️ Arsitektur Sistem

```mermaid
flowchart LR
    ESP["ESP32 + Radar HLK-LD2410C + Relay<br/>(HTTP /status & /control)"]
    PY["web_bridge.py<br/>(Local Server & Poller :8080)"]
    JSON[("rooms.json<br/>(State Ruangan)")]
    UI["sisnam.html<br/>(Web Dashboard & Theme Studio)"]

    ESP <-->|"Polling 1s & Perintah Mode"| PY
    PY <-->|"Simpan / Muat State"| JSON
    PY <-->|"HTTP GET /state & POST API"| UI
```

---

## 🔌 Kebutuhan Perangkat Keras & Pinout

| Komponen | Pin Modul | Pin ESP32 | Keterangan |
| :--- | :--- | :--- | :--- |
| **HLK-LD2410C (mmWave Radar)** | `VCC`, `GND`, `OUT` | `5V`, `GND`, `GPIO 27` | Logika `HIGH` (3.3V) saat terdeteksi presensi manusia (`INPUT_PULLDOWN`). |
| **Modul Relay 1-Channel** | `VCC`, `GND`, `IN` | `5V`, `GND`, `GPIO 26` | Konfigurasi *Active LOW* (`RELAY_ON = LOW`, `RELAY_OFF = HIGH`). |

---

## 📁 Struktur Proyek

```text
.
├── sisnam.html          # Antarmuka web dashboard, log aktivitas, panduan teknis & Studio Tema
├── web_bridge.py        # Server HTTP lokal & background poller ESP32 (port 8080)
├── sisnam_esp32.ino     # Firmware Arduino IDE untuk node ESP32
├── rooms.example.json   # Contoh template konfigurasi ruangan (mode simulasi)
├── .gitignore           # Daftar file lokal/sementara yang diabaikan Git
└── LICENSE              # Lisensi MIT
```

> **Catatan:** File `rooms.json` dibuat otomatis oleh `web_bridge.py` saat server berjalan untuk menyimpan daftar ruangan lokal Anda dan diabaikan oleh Git agar konfigurasi pribadi tidak ikut ter-commit.

---

## 🚀 Panduan Menjalankan

### 1. Persiapan Server Lokal

Pastikan **Python 3** sudah terpasang di komputer Anda. Server jembatan hanya menggunakan *Python Standard Library* sehingga **tidak memerlukan instalasi library tambahan (`pip install`)**.

```bash
git clone https://github.com/aVan1ty/Sisnam.git
cd Sisnam
```

### 2. Jalankan Server & Buka Dashboard

```bash
python web_bridge.py
```

Setelah server aktif, buka browser dan akses:

```text
http://localhost:8080
```

> Saat pertama kali dijalankan tanpa `rooms.json`, server otomatis menyalin data contoh dari `rooms.example.json` sehingga Anda bisa langsung mencoba **Mode Simulasi** di dashboard.

### 3. Upload Firmware ke ESP32 (Opsional untuk Perangkat Fisik)

1. Buka file `sisnam_esp32.ino` di **Arduino IDE**.
2. Ubah konfigurasi WiFi pada bagian awal kode sesuai jaringan Anda:
   ```cpp
   const char* ssid = "NAMA_WIFI_ANDA";
   const char* pass = "PASSWORD_WIFI_ANDA";
   ```
3. Rangkai sensor **HLK-LD2410C** ke `GPIO 27` dan **Relay** ke `GPIO 26`.
4. Upload kode ke board ESP32, lalu buka **Serial Monitor** (`115200 baud`) untuk melihat alamat IP ESP32.
5. Tambahkan ruangan baru di dashboard dengan memasukkan IP tersebut dan memilih mode **Perangkat Asli (Live)**.

---

## 📡 Referensi Endpoint API

### Server Jembatan (`web_bridge.py` — Port `8080`)

| Method | Endpoint | Deskripsi |
| :--- | :--- | :--- |
| `GET` | `/` | Menampilkan halaman utama `sisnam.html` |
| `GET` | `/state` | Mengambil status seluruh ruangan dalam format JSON |
| `POST` | `/rooms/add` | Menambah ruangan baru (`{ name, ip, source }`) |
| `POST` | `/rooms/edit` | Mengubah nama, IP, atau mode koneksi (`{ id, name?, ip?, source? }`) |
| `POST` | `/rooms/delete` | Menghapus ruangan (`{ id }`) |
| `POST` | `/control` | Mengubah mode lampu (`{ id, mode: "AUTO" \| "ON" \| "OFF" }`) |
| `POST` | `/sim` | Mengubah status kehadiran pada mode simulasi (`{ id, presence }`) |

### Node ESP32 (`sisnam_esp32.ino` — Port `80`)

| Method | Endpoint | Deskripsi |
| :--- | :--- | :--- |
| `GET` | `/status` | Mengembalikan `{ presence, lamp, mode, rssi, ip }` |
| `GET` | `/control?mode=AUTO\|ON\|OFF` | Mengatur mode relay ESP32 secara langsung |

---

## 👥 Kontributor

Dikembangkan oleh **Kelompok 8** untuk proyek tugas mata kuliah **Sistem Tertanam (SISNAM)**.

## 📄 Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE).
