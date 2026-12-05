---
{"dg-publish":true,"dg-path":"Prometheus.md","permalink":"/prometheus/","title":"Prometheus","hideInFiletree":true,"tags":["references","monitoring","metrics","devops","products"],"noteIcon":"","dg-note-properties":{"title":"Prometheus","aliases":["Prometheus Server","PromQL"],"categories":["DevOps","Software Systems"],"type":"reference","tags":["references","monitoring","metrics","devops","products"],"sources":["_raw/articles/prometheus-homepage-2026-12-05.md"],"created":"2026-12-05","updated":"2026-12-05","confidence":"high"}}
---

Prometheus adalah toolkit monitoring dan alerting open source untuk metrik numerik. Proyek ini dimulai di SoundCloud pada 2012, menjadi proyek kedua yang bergabung dengan CNCF setelah Kubernetes, dan seluruh komponennya memakai Apache 2.0. Fokusnya metrik, bukan log atau trace.
## Model data

Data disimpan sebagai time series. Setiap seri unik ditentukan oleh **nama metrik** dan pasangan **label** key-value.

- Nama metrik menjelaskan fitur yang diukur, misalnya `http_requests_total`.
- Label membedakan instance, metode, status, dan dimensi lain.
- Satu sample berisi nilai `float64` atau native histogram dan timestamp presisi milidetik.
- Mengubah nilai label, menambah label, atau menghapus label membuat time series baru.
- Label dengan nilai kosong dianggap tidak ada.
- Nama metrik dan label boleh UTF-8 sejak v3.0, tetapi karakter di luar regex yang disarankan memerlukan quoting di PromQL. Untuk kompatibilitas, pakai `[a-zA-Z_:][a-zA-Z0-9_:]*` untuk metrik dan `[a-zA-Z_][a-zA-Z0-9_]*` untuk label.
- Titik dua `:` dalam nama metrik disediakan untuk recording rule, bukan untuk exporter atau instrumentasi langsung.

Nama metrik secara internal adalah label `__name__`. Karena itu selector dapat ditulis `http_requests_total{method="POST"}` atau `{__name__="http_requests_total", method="POST"}`.

## Model pull

Prometheus mengambil metrik dengan melakukan scrape HTTP ke endpoint `/metrics` pada target. Server menentukan kapan dan target mana yang diambil. Pendekatan ini membuat target yang tidak merespons terlihat sebagai kegagalan scrape, bukan diam-diam hilang. Prinsipnya dibahas di [[Pull monitoring turns reachability into a metric\|Pull monitoring turns reachability into a metric]].

Target ditemukan lewat konfigurasi statis atau service discovery: Kubernetes, Consul, DNS, EC2, dan lainnya. Untuk job singkat yang tidak hidup cukup lama untuk di-scrape, tersedia Pushgateway. Pushgateway bukan pengganti push untuk semua kasus; ia menyimpan seri terakhir dan tidak otomatis menghapusnya, jadi perlu pembersihan.

## Komponen

- **Prometheus server** melakukan scrape, menyimpan data, mengevaluasi rule, dan menyajikan query.
- **Client library** melakukan instrumentasi di kode aplikasi.
- **Exporter** menerjemahkan metrik sistem atau layanan pihak ketiga ke format Prometheus.
- **Pushgateway** menerima metrik dari job singkat.
- **Alertmanager** menangani routing, grouping, deduplication, inhibition, dan silence untuk alert.

Prometheus sendiri mengevaluasi alerting rule, tetapi tidak mengirim notifikasi. Pemisahan ini disengaja: Prometheus fokus pada evaluasi, Alertmanager pada pengiriman.

## PromQL dan rule

PromQL bekerja pada selector, range vector, dan fungsi. Contoh yang umum:

```promql
rate(http_requests_total[5m])
sum by (status) (rate(http_requests_total[5m]))
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

- **Recording rule** menyimpan hasil query sebagai seri baru untuk mempercepat query berulang.
- **Alerting rule** menghasilkan alert saat ekspresi benar dalam jangka waktu tertentu.
- **Alertmanager** mengelompokkan alert sejenis, menahan alert turunan dengan inhibition, dan membungkam alert yang diketahui lewat silence.

## Penyimpanan dan skala

Prometheus menyimpan data di local TSDB. Server berjalan mandiri tanpa distributed storage, sehingga tetap bisa dipakai saat bagian lain infrastruktur rusak. Ini kekuatan sekaligus batas:

- Retensi dibatasi disk lokal dan konfigurasi retensi.
- Tidak ada clustering bawaan. HA dilakukan dengan menjalankan beberapa server yang scrape target sama, bukan dengan satu cluster terdistribusi.
- Skala horizontal memakai sharding, federation, atau remote write ke sistem penyimpanan jangka panjang seperti Thanos atau Grafana Mimir.
- Remote write mengirim sample ke backend lain; remote read dapat mengambil data historis, tetapi bukan solusi gratis untuk semua pola query.

## Kapan cocok

Prometheus cocok untuk metrik numerik, monitoring mesin, layanan dinamis, dan diagnosis saat insiden. Integrasi Kubernetes dan service discovery membuatnya kuat di lingkungan yang targetnya sering berubah. [[References/Grafana Loki\|Grafana Loki]] memakai ide label yang sama untuk log, tetapi Loki mengindeks label dan menyimpan isi log, bukan metrik.

Prometheus tidak cocok untuk data yang menuntut akurasi 100%, seperti billing per request. Metrik bisa tidak lengkap atau tidak sedetail yang dibutuhkan. Prometheus juga bukan pengganti log, trace, atau analitik bisnis.

Risiko operasional terbesar biasanya **cardinality**: label dengan nilai tak terbatas seperti user ID, request ID, atau URL mentah dapat meledakkan jumlah time series. Batasi label pada dimensi yang memang dipakai untuk query dan agregasi.

## Versi

- Rilis terbaru: **3.16.0**, 5 November 2026.
- LTS yang didukung: **3.13**, dirilis 1 Juli 2026, dukungan sampai 31 Juli 2027.
- LTS sebelumnya, 3.5, berakhir 31 Juli 2026.
- Siklus minor setiap 6 minggu; LTS menerima perbaikan bug, keamanan, dan dokumentasi selama satu tahun.
- Alertmanager terbaru: **0.35.1**, 24 November 2026.

## Sumber

- `_raw/articles/prometheus-homepage-2026-12-05.md` (beranda prometheus.io, diambil 5 Desember 2026).
- https://prometheus.io/docs/introduction/overview/ (fitur, komponen, pull model, kapan cocok dan tidak).
- https://prometheus.io/docs/concepts/data_model/ (metrik, label, sample, UTF-8, `__name__`).
- https://prometheus.io/docs/prometheus/latest/getting_started/ (scrape, PromQL, recording rule, reload).
- https://prometheus.io/docs/introduction/release-cycle/ (LTS 3.13 dan jadwal rilis).
- https://github.com/prometheus/prometheus/releases (3.16.0) dan https://github.com/prometheus/alertmanager/releases (0.35.1).
