---
{"dg-publish":true,"dg-path":"Fluentd vs Logstash.md","permalink":"/fluentd-vs-logstash/","title":"Fluentd vs Logstash","hideInFiletree":true,"tags":["references","devops","monitoring","architecture"],"noteIcon":"","dg-note-properties":{"title":"Fluentd vs Logstash","aliases":["Fluentd","Logstash"],"categories":["Software Systems"],"type":"reference","tags":["references","devops","monitoring","architecture"],"sources":["_raw/articles/fluentd-vs-logstash-logz-2026-12-05.md","_raw/articles/logstash-persistent-queues-elastic-2026-12-05.md","_raw/articles/fluentd-routing-examples-2026-12-05.md","_raw/articles/fluentd-buffer-section-2026-12-05.md"],"created":"2026-12-05","updated":"2026-12-05","confidence":"medium"}}
---

Fluentd dan Logstash sama-sama log collector open source: menerima event, mengubahnya, lalu mengirim ke tujuan. Logstash adalah bagian dari [[References/Elastic Stack\|Elastic Stack]] dan paling sering dipakai bersama Elasticsearch. Fluentd lahir di Treasure Data dan sekarang menjadi proyek CNCF; artikel sumber mencatat pemakaiannya di lingkungan Docker, GCP, dan Elasticsearch.

Perbandingan ini berangkat dari artikel Logz.io tanggal 18 November 2015. Klaim artikel yang sudah usang ditandai sebagai potret 2015, sedangkan perilaku routing, buffer, dan versi saat ini dicek ke dokumentasi resmi dan GitHub.

## Ringkasan

| Aspek | Logstash | Fluentd |
|---|---|---|
| Runtime | JRuby di JVM | Ruby; Fluent Bit ditulis C untuk edge |
| Routing | if/else di filter dan output | tag, `<match>`, label, route/rewrite filter |
| Buffer | memory default; persistent queue opsional di disk | buffer memory atau file di core, chunk key, retry |
| Plugin | repo `logstash-plugins` terpusat | gem tersebar, sebagian di repo resmi |
| Shipper edge | Beats atau Elastic Agent | Fluent Bit |
| Versi per 5 Desember 2026 | 9.5.7 | 1.20.1 |

## Routing

Artikel menggambarkan Logstash mengalirkan semua data ke satu stream lalu memakai kondisi if-then untuk memilih tujuan. Contohnya, event dengan `loglevel` ERROR dan `deployment` production dikirim ke PagerDuty. Model ini prosedural dan akrab bagi programmer, tetapi aturan yang banyak menjadi rantai kondisi panjang.

Fluentd memakai tag. Setiap event membawa tag, dan blok `<match>` mengikat pola tag ke output. Label memisahkan pipeline, sedangkan `fluent-plugin-route` dan `fluent-plugin-rewrite-tag-filter` dapat menulis ulang tag atau record sebelum event diteruskan. Dokumentasi routing menunjukkan bahwa pemisahan pipeline dengan label mengurangi penanganan tag yang rumit. Model ini lebih deklaratif dan lebih mudah dipakai untuk routing bercabang.

Perbedaan prosedural versus deklaratif adalah preferensi tim, bukan pemenang mutlak. Logstash lebih mudah dibaca jika tim sudah terbiasa dengan kondisi; Fluentd lebih ringkas jika topologi routing mengikuti tag dan label.

## Buffer dan transport

Artikel 2015 menyatakan Logstash hanya punya antrean memori berukuran 20 event dan perlu Redis untuk persistensi. Klaim itu sudah tidak berlaku. Dokumentasi Logstash sekarang menyediakan persistent queue yang menyimpan antrean in-flight ke disk, menyerap burst tanpa Redis atau Kafka, dan memutar ulang event setelah restart.

Namun persistent queue tidak aktif secara default; nilai awalnya `queue.type: memory`. Queue ini juga tidak mereplikasi data, tidak didukung di NFS, dan tidak melindungi input yang tidak punya mekanisme acknowledgment. Data yang belum di-checkpoint dapat hilang saat kegagalan mendadak.

Fluentd menaruh buffer di core. Output dapat memakai buffer memory atau file, dengan chunk key, batas ukuran, retry, dan output secondary. Dokumentasi menyarankan buffer file untuk beban umum karena lebih tahan terhadap kegagalan. Sama seperti Logstash, buffer Fluentd melindungi event setelah event mencapai collector; ia tidak menciptakan acknowledgment dari sumber yang tidak memilikinya.

## Ekosistem plugin

Artikel mencatat 199 plugin Logstash dan 516 plugin Fluentd, dengan hanya 10 di repo resmi Fluentd, per 2015. Angka itu adalah potret lama dan tidak layak dipakai sebagai patokan sekarang.

Yang lebih tahan lama adalah model pengelolaannya. Logstash memusatkan plugin di satu organisasi GitHub, sehingga penemuan dan standar terasa lebih seragam. Fluentd mendesentralisasi plugin sebagai gem, sehingga siapa pun dapat merilis, tetapi kualitas dan pemeliharaan tersebar. Jumlah plugin bukan ukuran kualitas; yang perlu dicek adalah plugin untuk sumber, filter, dan tujuan yang benar-benar dipakai, plus aktivitas pemeliharaannya.

## Performa dan edge

Artikel mengutip presentasi OpenStack Summit 2015: keduanya menangani 10.000+ event per detik, dengan memori sekitar 120 MB untuk Logstash dan 40 MB untuk Fluentd. Angka itu bukan benchmark versi sekarang.

Yang masih relevan adalah pembagian peran. Collector penuh lebih berat daripada shipper edge. Untuk node dalam jumlah besar, jalankan Beats atau Elastic Agent di sisi Elastic, dan Fluent Bit di sisi Fluentd. Fluent Bit 5.2.1 adalah versi terbaru per 5 Desember 2026. Fluentd Forwarder yang disebut artikel sudah tidak aktif; repo terakhir dipush pada 2018.

## Kapan memilih

Pilih Fluentd bila routing berbasis tag, buffer file bawaan, dan ekosistem CNCF lebih cocok dengan topologi. Pilih Logstash bila tim sudah memakai Elastic Stack, menginginkan kondisi pipeline yang eksplisit, dan membutuhkan output Elasticsearch dengan persistent queue.

Keduanya sama-sama collector, bukan pengganti analisis log. Pilihan collector hanya menentukan jalur masuk; tempat data diindeks dan dicari tetap ditentukan oleh sistem seperti [[References/Elastic Stack\|Elastic Stack]] atau [[References/Grafana Loki\|Grafana Loki]]. Prinsip keputusannya dibahas di [[Routing and buffering decide log collector choice, not plugin count\|Routing and buffering decide log collector choice, not plugin count]], dan contoh pemakaian Fluent Bit sebagai log drain ada di [[Mengumpulkan log Coolify di Grafana Cloud\|Mengumpulkan log Coolify di Grafana Cloud]].

## Sumber

1. https://logz.io/blog/fluentd-logstash/ - artikel Noni Peri, 18 November 2015; perbandingan routing, plugin, transport, dan performa.
2. https://www.elastic.co/docs/reference/logstash/persistent-queues - persistent queue Logstash, status default, batas durability, dan dukungan NFS.
3. https://docs.fluentd.org/configuration/routing-examples - routing berbasis tag, label, route, dan rewrite-tag.
4. https://docs.fluentd.org/configuration/buffer-section - buffer memory/file, chunk key, retry, dan parameter durability.

Verifikasi versi dan status: GitHub API per 5 Desember 2026 menunjukkan Fluentd v1.20.1 (26 Oktober 2026) dan Fluent Bit v5.2.1 (25 November 2026); Logstash 9.5.7 diambil dari dokumentasi Elastic Stack. Repo `fluent/fluentd-forwarder` terakhir dipush 5 Desember 2018.
