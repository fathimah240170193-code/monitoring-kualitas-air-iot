# Monitoring Kualitas Air Berbasis IoT

## Preview Alat

Sistem ini digunakan untuk memonitoring kualitas air setelah melewati proses filtrasi dua tahap. Data hasil pembacaan sensor ditampilkan melalui LCD dan aplikasi Blynk.

## Deskripsi

Monitoring Kualitas Air Berbasis IoT adalah alat yang dirancang untuk membaca kualitas air menggunakan sensor pH, TDS, dan suhu DS18B20. Air terlebih dahulu melewati dua tabung filtrasi, kemudian hasil air diuji menggunakan dua wadah terpisah karena sensor pH dan TDS tidak digabung dalam satu wadah.

## Komponen

- ESP32
- Sensor pH
- Sensor TDS
- Sensor suhu DS18B20
- LCD I2C 16x2
- Breadboard
- Kabel jumper
- Tabung filtrasi
- Aplikasi Blynk

## Cara Kerja

1. Air kotor dimasukkan ke Tabung 1 yang berisi media filtrasi pasir dan kerikil.
2. Air dari Tabung 1 dialirkan ke Tabung 2 untuk proses penyaringan lanjutan.
3. Air hasil filtrasi ditampung ke dua wadah pengujian.
4. Wadah pertama digunakan untuk sensor pH.
5. Wadah kedua digunakan untuk sensor TDS dan sensor suhu DS18B20.
6. ESP32 memproses data dari sensor.
7. Data ditampilkan pada LCD dan dikirim ke aplikasi Blynk.
8. Sistem menentukan status air berdasarkan nilai pH dan TDS.

## Kriteria Kelayakan Air

Air dinyatakan layak apabila:

- pH berada pada rentang 6.5 – 8.5
- TDS kurang dari 500 ppm

Jika salah satu parameter tidak memenuhi syarat, maka air dinyatakan tidak layak.

## Wiring

| Komponen | Pin ESP32 |
|---|---|
| Sensor pH | GPIO34 |
| Sensor TDS | GPIO33 |
| DS18B20 | GPIO4 |
| LCD SDA | GPIO21 |
| LCD SCL | GPIO22 |


## Alur Sistem

```text
Air Kotor
   ↓
Tabung 1
(Pasir + Kerikil)
   ↓
Tabung 2
(Filtrasi Lanjutan)
   ↓
Air Hasil Filtrasi
   ↓
Wadah 1: Sensor pH
Wadah 2: Sensor TDS + Suhu
   ↓
ESP32
   ↓
LCD + Blynk
   ↓
Status Layak / Tidak Layak
