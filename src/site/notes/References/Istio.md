---
{"dg-publish":true,"dg-path":"Istio.md","permalink":"/istio/","title":"Istio","hideInFiletree":true,"tags":["references","devops","architecture","networking","security","monitoring"],"noteIcon":"","dg-note-properties":{"title":"Istio","aliases":["Istio service mesh"],"categories":["DevOps","Networking","Security"],"type":"reference","tags":["references","devops","architecture","networking","security","monitoring"],"sources":["_raw/articles/redhat-what-is-istio-2026-12-06.md","_raw/articles/istio-what-is-istio-2026-12-06.md","_raw/articles/istio-architecture-2026-12-06.md","_raw/articles/istio-ambient-overview-2026-12-06.md"],"created":"2026-12-06","updated":"2026-12-06","confidence":"high"}}
---

Istio adalah service mesh open source yang memindahkan sebagian kontrol lalu lintas antar-microservice ke lapisan infrastruktur. Ia tidak menggantikan [[References/Kubernetes\|Kubernetes]], tetapi melengkapi dan memperluasnya: Kubernetes menempatkan Pod dan menyediakan Service, sedangkan Istio menyisipkan proxy untuk mengatur routing, keamanan, dan telemetri pada komunikasi antar-workload. Pola umumnya dijelaskan di [[A service mesh moves cross-service policy into the infrastructure\|A service mesh moves cross-service policy into the infrastructure]].

## Posisi dalam stack

Service mesh berbeda dari ingress atau API gateway. Gateway menangani lalu lintas masuk dari luar ke dalam cluster, sedangkan mesh menangani lalu lintas timur-barat antar-service di dalam dan antar-cluster. Keduanya bisa dipakai bersama: gateway menjadi pintu eksternal, mesh mengamankan dan mengamati komunikasi internal.

Istio dapat mencakup workload di Kubernetes, VM, multi-cloud, hybrid, dan on-premises dalam satu mesh. Control plane-nya umumnya berjalan di Kubernetes, sedangkan data plane dapat menjangkau workload di luar cluster. Ini bukan alat build, bukan database, dan bukan pengganti pipeline CI/CD.

## Arsitektur

Istio membagi arsitektur menjadi control plane dan data plane.

| Bidang | Komponen | Tanggung jawab |
|---|---|---|
| Control plane | `istiod` | Service discovery, distribusi konfigurasi, dan certificate authority untuk mTLS. |
| Data plane sidecar | Envoy | Proxy per Pod yang mencegat lalu lintas masuk dan keluar, lalu menerapkan routing, policy, dan telemetri. |
| Data plane ambient | `ztunnel` | Proxy L3/L4 per node untuk mTLS, autentikasi, otorisasi L4, dan telemetri dasar. |
| Data plane ambient | Waypoint | Envoy per namespace untuk fitur L7 seperti routing HTTP, otorisasi L7, dan telemetri lanjutan. |

`istiod` menerjemahkan aturan tingkat tinggi menjadi konfigurasi khusus Envoy dan menyebarkannya ke proxy saat runtime. Ia juga bertindak sebagai CA yang menerbitkan sertifikat untuk komunikasi mTLS. Envoy adalah satu-satunya komponen yang menyentuh lalu lintas aplikasi.

## Mode data plane

Istio memiliki dua mode data plane yang dapat dicampur.

| Mode | Unit penyisipan | Kemampuan | Biaya utama |
|---|---|---|---|
| Sidecar | Satu Envoy per Pod | L4 sampai L7 penuh, konfigurasi per workload. | Resource per Pod bertambah dan siklus hidup proxy terikat pada Pod. |
| Ambient | `ztunnel` per node, waypoint opsional per namespace | L4 aman secara default; L7 hanya saat waypoint diaktifkan. | Pod aplikasi tidak berubah, tetapi ada proxy node dan waypoint yang harus dioperasikan. |

Mode sidecar adalah model tradisional: setiap Pod mendapatkan container Envoy yang mencegat semua koneksi. Mode ambient menghapus sidecar dari Pod. `ztunnel` menangani overlay L4, sedangkan waypoint menambahkan pemrosesan L7 bila dibutuhkan. Ambient dapat diadopsi bertahap per namespace, dan workload dari kedua mode dapat berinteroperasi.

## Kemampuan utama

- **Traffic management.** Routing berdasarkan header, path, atau bobot; pembagian persentase untuk canary dan A/B testing; blue-green deployment; load balancing antar-instance; retry, timeout, dan circuit breaking.
- **Resiliensi.** Failover, pembatasan koneksi, dan fault injection untuk menguji perilaku saat dependency lambat atau gagal.
- **Keamanan.** Identitas workload, mTLS, autentikasi, otorisasi, RBAC, dan rotasi sertifikat. Policy ditegakkan di proxy, sehingga tidak perlu ditulis ulang di setiap bahasa aplikasi.
- **Observability.** Metrik request, latency, dan error dari proxy; distributed tracing melalui integrasi seperti Jaeger atau Zipkin; integrasi metrik dengan [[References/Prometheus\|Prometheus]] dan dashboard [[References/Grafana\|Grafana]].
- **Ekstensibilitas.** Envoy dapat diperluas dengan WebAssembly, dan Istio dapat terhubung ke sistem policy atau logging eksternal.

Klaim bahwa Istio adalah service mesh "paling populer, paling kuat, dan paling dipercaya" berasal dari halaman proyeknya sendiri, bukan pengukuran independen.

## Batas dan biaya

Service mesh menambah hop dan komponen yang harus dioperasikan. Sidecar memakai CPU dan memori di setiap Pod; ambient mengurangi konsumsi per Pod tetapi tetap membutuhkan `ztunnel` di setiap node dan waypoint untuk L7. Latency bertambah karena lalu lintas melewati proxy, meskipun besarnya bergantung pada beban dan konfigurasi.

Konfigurasi yang salah dapat berdampak pada seluruh mesh, bukan satu service. Sertifikat, rotasi identitas, upgrade control plane, dan kompatibilitas proxy menjadi tanggung jawab operasional baru. Debugging juga berlapis: masalah bisa berasal dari aplikasi, konfigurasi mesh, proxy, atau jaringan di antaranya.

Retry otomatis hanya aman untuk operasi idempotent. Untuk tracing end-to-end, aplikasi masih perlu meneruskan header tracing; proxy tidak otomatis memahami konteks aplikasi. Protokol non-HTTP juga tidak mendapatkan semua fitur L7.

Mesh bukan pengganti API gateway, load balancer eksternal, atau observability backend. Ia juga bukan solusi untuk aplikasi dengan satu atau dua service yang cukup memakai Service Kubernetes dan ingress biasa. Untuk konsep dasarnya, lihat [[References/Proxy Server\|Proxy Server]] dan [[References/Load Balancing\|Load Balancing]].

## Red Hat OpenShift Service Mesh

Red Hat OpenShift Service Mesh adalah distribusi berbasis proyek Istio yang ditawarkan dengan dukungan enterprise, integrasi OpenShift, multi-cluster, dan autentikasi OpenShift OAuth. Red Hat mengklaim distribusinya diuji untuk OpenShift dan menyediakan mTLS default bagi seluruh service. Klaim dukungan, optimasi, dan keamanan default itu adalah klaim vendor; yang berlaku umum adalah arsitektur Istio di atas.

## Versi dan proyek

Rilis terbaru yang terdeteksi per 6 Desember 2026 adalah **1.32.1**, dirilis 2 Desember 2026. Proyek dimulai pada 2016 oleh Google, IBM, dan Lyft, berlisensi **Apache-2.0**, dan berstatus CNCF graduated. Repository `istio/istio` memiliki 38.563 bintang pada tanggal yang sama; angka ini snapshot, bukan ukuran adopsi produksi.

## Kapan cocok

Istio masuk akal ketika jumlah service sudah banyak, komunikasi antar-service perlu dienkripsi dan diidentifikasi, rollout bertahap berbasis persentase dibutuhkan, dan telemetri harus konsisten lintas bahasa serta tim. Ia juga berguna saat organisasi perlu kebijakan yang sama di beberapa cluster atau lingkungan.

Istio berlebihan untuk beberapa service yang cukup dengan ingress, load balancer, dan retry di aplikasi. Jika belum ada tim yang siap mengoperasikan control plane, sertifikat, dan upgrade, mulailah dari gateway serta observability dasar sebelum menambahkan mesh.

## Sumber

- `_raw/articles/redhat-what-is-istio-2026-12-06.md` — artikel Red Hat; definisi, fitur, use case, ambient mode, dan klaim OpenShift Service Mesh.
- `_raw/articles/istio-what-is-istio-2026-12-06.md` — halaman resmi "The Istio service mesh"; posisi proyek, CNCF, mode data plane, dan fitur.
- `_raw/articles/istio-architecture-2026-12-06.md` — dokumentasi arsitektur; data plane, control plane, Envoy, dan `istiod`.
- `_raw/articles/istio-ambient-overview-2026-12-06.md` — overview ambient; `ztunnel`, waypoint, dan pembagian L4/L7.
- https://api.github.com/repos/istio/istio/releases/latest dan repos/istio/istio — versi, tanggal rilis, lisensi, dan jumlah bintang, diakses 6 Desember 2026.
