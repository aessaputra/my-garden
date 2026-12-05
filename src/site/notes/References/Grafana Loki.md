---
{"dg-publish":true,"dg-path":"Grafana Loki.md","permalink":"/grafana-loki/","title":"Grafana Loki","hideInFiletree":true,"tags":["references","devops","monitoring","metrics","storage"],"noteIcon":"","dg-note-properties":{"title":"Grafana Loki","aliases":["Loki","Grafana Loki OSS","Cloud Logs"],"categories":["Software Systems"],"type":"reference","tags":["references","devops","monitoring","metrics","storage"],"sources":["_raw/articles/grafana-loki-homepage-2026-12-05.md","_raw/articles/grafana-loki-overview-2026-12-05.md","_raw/articles/grafana-loki-architecture-2026-12-05.md","_raw/articles/grafana-loki-deployment-modes-2026-12-05.md","_raw/articles/grafana-loki-components-2026-12-05.md","_raw/articles/grafana-loki-promtail-2026-12-05.md","_raw/articles/grafana-loki-query-2026-12-05.md"],"created":"2026-12-05","updated":"2026-12-05","confidence":"high"}}
---

Grafana Loki adalah sistem agregasi log yang horizontally scalable, highly available, dan multi-tenant, terinspirasi Prometheus. Proyek ini dimulai di Grafana Labs pada 2018 dan dirilis dengan lisensi AGPLv3. Berbeda dari [[References/Prometheus\|Prometheus]] yang menarik metrik, Loki menerima log lewat push dari agen. Loki juga bukan antarmuka: query dijalankan lewat [[References/Grafana\|Grafana]], LogCLI, atau API langsung.

## Model data

Loki tidak mengindeks isi log. Ia hanya mengindeks label untuk setiap log stream, yaitu sekumpulan log dengan label yang sama. Log lines dikompresi menjadi chunk, sedangkan indeks kecil mencatat di mana chunk berada. Keduanya disimpan di object storage seperti S3, GCS, atau Azure Blob melalui mekanisme index shipper. Format indeks TSDB adalah yang direkomendasikan; BoltDB sudah deprecated. Filesystem hanya cocok untuk pengembangan atau proof of concept.

Konsekuensinya, kualitas label menentukan kecepatan query. Stream diidentifikasi oleh tenant dan label set yang unik, sehingga label dengan cardinality tinggi seperti request ID atau user ID memecah data menjadi terlalu banyak stream. Detail dan trade-off-nya dibahas di [[Index labels not log content\|Index labels not log content]]. Biaya penyimpanan dan tulis menjadi rendah, tetapi query harus memilih stream lewat label lalu memindai chunk yang cocok.

## Jalur tulis dan baca

Distributor menerima push HTTP, memvalidasi label dan batas tenant, menormalkan urutan label, lalu mengirim setiap stream ke sejumlah ingester sesuai replication factor, umumnya 3. Distributor menunggu quorum, yaitu `floor(replication_factor / 2) + 1` atau dua dari tiga, sebelum menjawab sukses. Ingester menyusun chunk di memori, menulis write-ahead log, dan mem-flush chunk ke object storage. Querier menggabungkan data in-memory dari ingester dengan data lama di object storage, lalu melakukan deduplikasi berdasarkan timestamp, label, dan isi log.

| Komponen | Peran |
|---|---|
| Distributor | Menerima push, validasi, rate limit, dan meneruskan stream ke ingester |
| Ingester | Menyimpan chunk sementara, WAL, dan mengirim ke object storage |
| Query frontend | Memecah query besar, mengantrekan, dan menggabungkan hasil |
| Query scheduler | Antrean per tenant untuk fair scheduling (opsional) |
| Querier | Menjalankan LogQL terhadap ingester dan object storage |
| Index gateway | Melayani query metadata indeks untuk shipper store |
| Compactor | Menggabungkan file indeks, mengatur retensi dan penghapusan log |
| Ruler | Mengevaluasi aturan alert dan mengirim ke Alertmanager |

Satu binary Loki memuat semua komponen; flag `-target` menentukan komponen mana yang berjalan.

## Mode deployment

| Mode | Skala praktis | Catatan |
|---|---|---|
| Monolithic (`-target=all`) | sekitar 20 GB log per hari | Paling sederhana; bisa dibuat HA dengan dua instance, memberlist, object store bersama, dan replication factor 3 |
| Simple Scalable (SSD) | mendekati 1 TB per hari | Memisahkan read, write, dan backend; deprecated dan tidak bisa dipakai di Loki 4.0 |
| Microservices | cluster sangat besar | Setiap komponen berjalan sendiri; paling fleksibel tetapi paling kompleks, ditujukan untuk Kubernetes |

Dokumentasi menyebut HA monolithic sebagai pengganti yang direkomendasikan untuk sebagian besar kasus SSD. Karena semua mode memakai object storage yang sama, cluster dapat dipindahkan antar mode dengan perubahan konfigurasi minimal.

## LogQL

LogQL punya dua bentuk query. **Log query** memilih aliran log dan mengembalikan baris yang cocok. **Metric query** menghitung nilai dari log dalam rentang waktu, sehingga hasilnya dapat dipakai untuk grafik dan alert.

Log query dimulai dengan *stream selector* yang memilih label, misalnya:

```logql
{service_name="api", level="error"}
```

Selector dapat diikuti pipeline untuk menyaring atau mengolah baris. Operator `|=` mencari teks literal, `|~` mencari pola regex; `!=` dan `!~` mengecualikan kecocokan. Parser seperti `| json` atau `| logfmt` membaca field dari baris terstruktur. Contoh:

```logql
{service_name="api"} |= "timeout" | json | status >= 500
```

Selector label mempersempit stream lebih dulu; pipeline kemudian memeriksa isi atau field baris. Karena isi log tidak diindeks, gunakan label yang selektif dan batasi rentang waktu agar query tidak memindai terlalu banyak chunk. `line_format` dan `label_format` hanya mengubah bentuk hasil query, bukan data yang tersimpan.

Metric query menggunakan fungsi rentang seperti `rate` atau `count_over_time` untuk menghasilkan deret nilai numerik dari log. LogQL terinspirasi PromQL, tetapi tidak memerlukan pengetahuan PromQL untuk mulai menulis query.

## Agen dan versi

Grafana Alloy adalah agen yang direkomendasikan. Halaman beranda masih memasang Promtail sebagai kolektor utama, tetapi dokumentasi Promtail menyatakan Promtail end of life pada 2 Maret 2026; dukungan komersial berakhir dan pengembangan berpindah ke Alloy. Pengecualiannya adalah klien lambda-promtail. Pengguna Promtail perlu bermigrasi ke Alloy atau klien lain.

Per 5 Desember 2026, GitHub mencatat rilis stabil v3.7.11 (27 November 2026) dan pra-rilis v4.0.0-rc.6 (27 November 2026). Beranda mengklaim 12 ribu lebih bintang GitHub, sedangkan API GitHub pada tanggal yang sama menunjukkan 29.350 bintang; angka di beranda tertinggal. Klaim 66 ribu pengguna aktif dan 400 lebih kontributor juga berasal dari beranda dan tidak diverifikasi independen. Grafana Cloud Logs dibangun di atas Loki dan menawarkan hingga 50 GB log pada tier gratis menurut halaman yang sama.

## Kapan cocok

Loki cocok ketika volume log besar, query umumnya dimulai dari label yang sudah dikenal, dan tim sudah memakai Grafana, Prometheus, atau Kubernetes. Ia kurang cocok jika kebutuhan utamanya pencarian teks bebas atas seluruh isi log tanpa label yang memadai, karena tidak ada indeks penuh dan beban pindah ke pemindaian chunk. Catatan operasional [[Mengumpulkan log Coolify di Grafana Cloud\|Mengumpulkan log Coolify di Grafana Cloud]] memakai Grafana Cloud Logs, jadi Loki berjalan sebagai layanan terkelola dan tidak di-deploy sendiri.

## Sumber

1. https://grafana.com/oss/loki/ - posisi produk, fitur, lisensi, dan klaim adopsi.
2. https://grafana.com/docs/loki/latest/get-started/overview/ - definisi, stream, chunk, object storage, dan fitur.
3. https://grafana.com/docs/loki/latest/get-started/architecture/ - format indeks dan chunk, jalur tulis/baca, multi-tenancy.
4. https://grafana.com/docs/loki/latest/get-started/deployment-modes/ - monolithic, SSD, dan microservices.
5. https://grafana.com/docs/loki/latest/get-started/components/ - tanggung jawab setiap komponen.
6. https://grafana.com/docs/loki/latest/send-data/promtail/ - status EOL Promtail dan migrasi ke Alloy.
7. https://grafana.com/docs/loki/latest/query/ - LogQL, selector, pipeline, dan jenis query.

Verifikasi versi: `api.github.com/repos/grafana/loki/releases` dan metadata repositori per 5 Desember 2026 (v3.7.11 stabil, v4.0.0-rc.6 pra-rilis, 29.350 bintang, lisensi AGPL-3.0).
