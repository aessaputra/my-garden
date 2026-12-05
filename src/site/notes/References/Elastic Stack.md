---
{"dg-publish":true,"dg-path":"Elastic Stack.md","permalink":"/elastic-stack/","title":"Elastic Stack","hideInFiletree":true,"tags":["references","devops","monitoring","analytics","full-text-search","indexing"],"noteIcon":"","dg-note-properties":{"title":"Elastic Stack","aliases":["Elasticsearch","ELK Stack","Elasticsearch Kibana Logstash Beats"],"categories":["Software Systems"],"type":"reference","tags":["references","devops","monitoring","analytics","full-text-search","indexing"],"sources":["_raw/articles/elastic-stack-homepage-2026-12-05.md","_raw/articles/elastic-stack-the-stack-2026-12-05.md","_raw/articles/elastic-stack-data-store-2026-12-05.md","_raw/articles/elastic-stack-index-basics-2026-12-05.md","_raw/articles/elastic-stack-distributed-architecture-2026-12-05.md","_raw/articles/elastic-stack-near-real-time-search-2026-12-05.md","_raw/articles/elastic-stack-logstash-2026-12-05.md","_raw/articles/elastic-stack-beats-2026-12-05.md","_raw/articles/elasticsearch-license-2026-12-05.md"],"created":"2026-12-05","updated":"2026-12-05","confidence":"high"}}
---

Elastic Stack adalah kumpulan produk untuk mengumpulkan, menyimpan, mencari, dan memvisualisasikan data. Fondasinya adalah Elasticsearch sebagai mesin pencari dan penyimpanan dokumen, serta Kibana sebagai antarmuka pengguna. Elastic Agent, Logstash, Beats, APM, dan OpenTelemetry melengkapi jalur ingest. Istilah ELK hanya mencakup Elasticsearch, Logstash, dan Kibana, sehingga lebih sempit daripada Elastic Stack.

## Arsitektur data

Elasticsearch adalah distributed document store dan search engine di atas Apache Lucene. Data disimpan sebagai dokumen JSON di dalam index, dan mapping menentukan tipe field serta cara field diindeks. Index biasa dipakai untuk data yang perlu diubah per dokumen; data stream dipakai untuk data bertimestamp yang hanya ditambahkan, seperti log, event, dan metrik.

Setiap index dibagi menjadi primary shard yang tersebar antar node dalam cluster. Setiap primary shard dapat memiliki replica untuk ketersediaan saat node gagal dan untuk melayani pembacaan. Jumlah primary shard ditetapkan saat index dibuat dan tidak dapat diubah, sedangkan jumlah replica dapat diubah kapan saja.

Dokumen tidak langsung terlihat oleh pencarian. Dokumen masuk ke buffer, ditulis sebagai segment Lucene, lalu di-refresh. Default-nya Elasticsearch me-refresh index setiap detik, tetapi hanya untuk index yang menerima pencarian dalam 30 detik terakhir. Karena itu pencarian disebut near real-time: perubahan terlihat dalam sekitar satu detik, bukan seketika.

## Indeks dan query

Lucene menyimpan inverted index per segment, sehingga pencarian berbasis term tidak perlu memeriksa setiap dokumen. Analisis teks memecah field `text` menjadi token dan menormalkannya sebelum diindeks; analyzer yang tidak cocok dengan pola query membuat hasil pencarian meleset. Prinsip ini dibahas di [[Inverted index maps terms to documents instead of scanning rows\|Inverted index maps terms to documents instead of scanning rows]].

Elasticsearch menyediakan Query DSL, ES|QL, dan aggregations untuk pencarian, filter, serta analisis. Hampir semua aspek dapat dikelola lewat REST API: index, setting cluster, query, dan keamanan. Client resmi tersedia untuk Java, Python, Go, Ruby, dan bahasa lain.

## Kibana

Kibana adalah antarmuka untuk menjelajah dan mengelola data di Elasticsearch. Discover menampilkan data mentah dengan filter, Lens membangun visualisasi, dan dashboard menggabungkan visualisasi tersebut. Kibana juga menyediakan alerting, cases, Console untuk mengirim request REST, serta pengelolaan index, pipeline, dan data stream. Sebagian besar use case memerlukan Kibana meskipun Elasticsearch dapat dipakai tanpa Kibana.

## Ingest

Elastic Agent adalah satu agen terpadu untuk log, metrik, dan data lain dari sebuah host. Kebijakan agent dan integrations diatur terpusat lewat Fleet. Untuk sebagian besar kasus, Elastic Agent menggantikan Beats karena satu agent dapat mengumpulkan beberapa jenis data.

Beats masih tersedia sebagai shipper khusus: Filebeat untuk log, Metricbeat untuk metrik, Heartbeat untuk ketersediaan, Packetbeat untuk traffic jaringan, Auditbeat untuk audit, dan Winlogbeat untuk event log Windows. Beats dapat mengirim langsung ke Elasticsearch atau lewat Logstash.

Logstash adalah pipeline real-time dengan input, filter, dan output plugin. Ia dipakai ketika transformasi dan pengayaan data lebih kompleks atau sumbernya beragam. Untuk transformasi yang lebih sederhana, Elasticsearch ingest pipeline menjalankan serangkaian processor sebelum dokumen diindeks. APM dan OpenTelemetry menangani traces, metrik, dan log dari aplikasi.

## Deployment dan versi

Elastic Stack dapat berjalan self-managed, di Elastic Cloud Hosted, Elastic Cloud Enterprise, Elastic Cloud on Kubernetes, atau sebagai project Serverless. Semua komponen dalam satu stack harus memakai versi yang sama. Serverless mengelola node, shard, dan replica secara otomatis, sehingga sebagian materi arsitektur cluster tidak berlaku.

Dokumentasi per 5 Desember 2026 memakai Elasticsearch 9.5.7. GitHub mencatat 9.5.7, 9.4.10, dan 8.19.26 sebagai rilis stabil pada 23 November 2026. Repositori memiliki 78.950 bintang dan 26.130 fork pada tanggal yang sama.

## Lisensi

`LICENSE.txt` menyebut lisensi default triple: AGPLv3-only, SSPL v1, dan Elastic License 2.0. Sebagian kode memakai lisensi yang kompatibel Apache 2.0, sedangkan kode yang hanya memakai Elastic License 2.0 berada di folder x-pack. Karena pilihan lisensinya tidak seragam, klaim "open source" perlu dibaca per komponen dan per edition. Fitur Elastic Cloud dan Enterprise tetap mengikuti langganan.

## Posisi dan trade-off

Elasticsearch mengindeks isi dan field, sehingga cocok untuk pencarian teks bebas, aggregations, analitik, observability, dan security analytics. Biayanya ada pada storage dan waktu tulis yang lebih besar, mapping yang perlu direncanakan, serta operasi cluster yang lebih berat.

Pendekatan ini berbeda dari [[References/Grafana Loki\|Grafana Loki]], yang hanya mengindeks label dan memindai chunk saat query. [[Index labels not log content\|Index labels not log content]] menjelaskan sisi murah dari indeks label, sedangkan inverted index menjelaskan sisi mahal tetapi cepat untuk pencarian isi. Pilih Elasticsearch bila query membutuhkan full-text, ranking, aggregations, atau korelasi lintas jenis data. Pilih Loki bila kebutuhan utama adalah log bervolume besar dengan label yang sudah dikenal.

## Sumber

1. https://www.elastic.co/elastic-stack/ - posisi produk dan komponen ELK.
2. https://www.elastic.co/docs/get-started/the-stack - peran Elasticsearch, Kibana, Elastic Agent, Beats, Logstash, pipeline, dan aturan versi.
3. https://www.elastic.co/docs/manage-data/data-store - index, data stream, mapping, analisis teks, dan near real-time search.
4. https://www.elastic.co/docs/manage-data/data-store/index-basics - dokumen, mapping, shard, replica, dan refresh interval.
5. https://www.elastic.co/docs/deploy-manage/distributed-architecture - cluster, node, shard, dan replikasi.
6. https://www.elastic.co/docs/manage-data/data-store/near-real-time-search - segment, refresh, dan jendela satu detik.
7. https://www.elastic.co/docs/reference/logstash - pipeline input, filter, dan output.
8. https://www.elastic.co/docs/reference/beats - jenis Beats dan jalur pengiriman data.
9. https://raw.githubusercontent.com/elastic/elasticsearch/main/LICENSE.txt - lisensi triple dan pengecualian x-pack.
