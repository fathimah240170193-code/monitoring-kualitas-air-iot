# Sistem Monitoring Kualitas Air Berbasis IoT

## Deskripsi
Sistem Monitoring Kualitas Air Berbasis IoT merupakan alat yang digunakan untuk memantau kualitas air hasil filtrasi menggunakan sensor pH, sensor TDS, dan sensor suhu DS18B20. Sistem ini menggunakan ESP32 sebagai mikrokontroler utama dan aplikasi Blynk sebagai media monitoring secara real-time.

Air yang akan diuji terlebih dahulu melewati dua tahap filtrasi menggunakan media penyaring sebelum dilakukan pengukuran kualitas air. Hasil pengukuran ditampilkan pada LCD 16x2 dan aplikasi Blynk.

---

## Tujuan
- Memantau kualitas air secara real-time.
- Mengetahui nilai pH air.
- Mengetahui nilai TDS (Total Dissolved Solids).
- Mengetahui suhu air.
- Menentukan status kelayakan air berdasarkan parameter yang diukur.

---

## Komponen yang Digunakan

### Hardware
- ESP32
- Sensor pH
- Sensor TDS
- Sensor Suhu DS18B20
- LCD I2C 16x2
- Breadboard
- Kabel Jumper
- Media Filtrasi (Pasir dan Kerikil)
- 2 Tabung Penyaring

### Software
- Arduino IDE
- Blynk IoT
- Library Blynk
- Library DallasTemperature
- Library OneWire
- Library LiquidCrystal_I2C

---

## Wiring

### Sensor pH
| Sensor pH | ESP32 |
|------------|--------|
| PO | GPIO34 |
| VCC | 3.3V |
| GND | GND |

### Sensor TDS
| Sensor TDS | ESP32 |
|------------|--------|
| AO | GPIO33 |
| VCC | 3.3V |
| GND | GND |

### Sensor Suhu DS18B20
| DS18B20 | ESP32 |
|----------|--------|
| DATA | GPIO4 |
| VCC | 3.3V |
| GND | GND |

### LCD I2C
| LCD I2C | ESP32 |
|-----------|--------|
| SDA | GPIO21 |
| SCL | GPIO22 |
| VCC | 5V |
| GND | GND |

---

## Cara Kerja Sistem

1. Air kotor dimasukkan ke Tabung 1 yang berisi media filtrasi berupa pasir dan kerikil.
2. Air hasil penyaringan dari Tabung 1 dialirkan menuju Tabung 2 untuk proses filtrasi lanjutan.
3. Setelah melewati Tabung 2, air hasil filtrasi ditampung dan dibagi ke dalam dua wadah pengujian:
   - Wadah pertama untuk sensor pH.
   - Wadah kedua untuk sensor TDS dan sensor suhu DS18B20.
4. Sensor pH mengukur tingkat keasaman air.
5. Sensor TDS mengukur jumlah zat terlarut dalam air.
6. Sensor DS18B20 mengukur suhu air.
7. Data sensor dikirim ke ESP32 untuk diproses.
8. Hasil pengukuran ditampilkan pada LCD dan aplikasi Blynk.
9. Sistem menentukan status air Layak atau Tidak Layak berdasarkan parameter yang telah ditentukan.

---

## Parameter Kelayakan Air

### Layak
- pH : 6.5 – 8.5
- TDS : < 500 ppm

### Tidak Layak
- pH < 6.5 atau pH > 8.5
- TDS ≥ 500 ppm

---

## Tampilan Blynk

| Virtual Pin | Data |
|-------------|------|
| V0 | pH |
| V1 | Suhu |
| V2 | TDS |
| V4 | Status Air |

---

## Hasil Output

Sistem menampilkan:
- Nilai pH
- Nilai TDS
- Suhu Air
- Status Air (Layak / Tidak Layak)

Contoh:

pH : 7.5
TDS : 450 ppm
Suhu : 27°C
Status : Layak

---

## Pengembang

Proyek Monitoring Kualitas Air Berbasis IoT menggunakan ESP32, Sensor pH, Sensor TDS, dan Sensor Suhu DS18B20 sebagai tugas dan implementasi sistem monitoring kualitas air secara real-time.