# Sistem Monitoring Kualitas, Level Air, dan Pengusir Hama Berbasis ESP32, Blynk, dan MQTT

Proyek akhir mata kuliah Internet of Things (IoT) — **Kelompok 03 (TI V-B)**, Program Studi Teknologi Informasi, Fakultas Sains dan Teknologi, Institut Agama Kristen Negeri Tarutung (2026).

## Fitur Utama
- **Pengukuran Level Air:** Sensor ultrasonik HC-SR04 pada wadah uji silinder setinggi 10 cm (pembacaan cm dan persentase 0–100%).
- **Deteksi Kekeruhan Air (Turbidity):** Pembacaan ADC 12-bit yang dipetakan ke skala 0–99 (`AIR_BERSIH`) dan 100–1000 (`SANGAT_KERUH_PEKAT`), disertai indikator LED hijau.
- **Deteksi Gangguan Hewan / Hama:** Sensor inframerah (IR, aktif LOW) yang memicu LED merah dan alarm buzzer putus-putus (`150 ms` ON/OFF), serta kontrol manual buzzer dari dashboard (`V5`).
- **Telemetri & Dashboard Real-Time:** Pengiriman data ke **MQTT Broker (`broker.emqx.io`, port `1883`)** dan **Blynk Cloud** menggunakan loop *non-blocking* berbasis `millis()` serta fitur *auto-reconnect*.

## Pinout ESP32
| Komponen | Pin Komponen | GPIO ESP32 | Tipe Sinyal | Catatan |
| :--- | :--- | :--- | :--- | :--- |
| HC-SR04 | TRIG | GPIO 5 | Digital output | Pemicu gelombang ultrasonik |
| HC-SR04 | ECHO | GPIO 18 | Digital input | Pembacaan durasi gema |
| Sensor Turbidity | AO | GPIO 34 | Analog (ADC1) | Hanya input; aman saat Wi-Fi aktif |
| Sensor IR | OUT | GPIO 19 | Digital input | Aktif LOW saat objek terdeteksi |
| LED Hijau | Anoda | GPIO 21 | Digital output | Menyala jika air keruh (skala ≥ 100) |
| LED Merah | Anoda | GPIO 22 | Digital output | Menyala saat gangguan hewan terdeteksi |
| Buzzer | Positif (+) | GPIO 23 | Digital output | Berbunyi putus-putus 150 ms ON/OFF |

## Topik MQTT & Virtual Pin Blynk
**Topik MQTT** (`Client ID: ESP32_ProjectUasKel03`):
- `monitoring/air/level_cm`
- `monitoring/air/level_persen`
- `monitoring/air/turbidity`
- `monitoring/air/status_kekeruhan`
- `monitoring/air/gangguan_hewan`

**Virtual Pin Blynk:**
- `V0`: Level air (cm)
- `V1`: Level air (%)
- `V2`: Nilai turbidity (skala 0–1000)
- `V3`: Status kekeruhan air
- `V4`: Status gangguan hewan (IR)
- `V5`: Kontrol manual buzzer dari dashboard

## Anggota Kelompok 03
- **Kasih Damayanti Simanjuntak** — Hardware
- **Yohana Lestari Hutasoit** — Firmware
- **Fessy Alya Simanjuntak** — Network / Backend
- **Flora Elisabet Hutauruk** — Dashboard
- **Cahaya** — Dokumentasi / QA
