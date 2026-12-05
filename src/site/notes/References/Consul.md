---
{"dg-publish":true,"dg-path":"Consul.md","permalink":"/consul/","title":"Consul","hideInFiletree":true,"tags":["references","devops","architecture","networking","security","monitoring"],"noteIcon":"","dg-note-properties":{"title":"Consul","aliases":["HashiCorp Consul"],"categories":["DevOps","Networking","Security"],"type":"reference","tags":["references","devops","architecture","networking","security","monitoring"],"sources":["_raw/articles/consul-intro-2026-12-06.md","_raw/articles/consul-architecture-2026-12-06.md","_raw/articles/consul-control-plane-2026-12-06.md","_raw/articles/consul-data-plane-2026-12-06.md","_raw/articles/consul-connect-2026-12-06.md","_raw/articles/consul-catalog-2026-12-06.md","_raw/articles/consul-service-discovery-2026-12-06.md","_raw/articles/consul-security-2026-12-06.md"],"created":"2026-12-06","updated":"2026-12-06","confidence":"high"}}
---

Consul adalah service networking solution dari HashiCorp untuk menghubungkan service secara aman di on-prem, multi-cloud, dan berbagai runtime. Fiturnya mencakup service discovery, service mesh, traffic management, dan pembaruan otomatis infrastruktur jaringan. Fitur-fitur itu dapat dipakai terpisah atau bersama dalam satu deployment. Consul bukan sekadar service mesh: inti produknya adalah control plane dengan catalog service, sedangkan mesh adalah salah satu lapisan di atasnya. Gagasan dasarnya dijelaskan di [[A service registry separates identity from instance location\|A service registry separates identity from instance location]].

## Posisi dalam stack

Consul dapat dipakai hanya untuk service discovery, tanpa service mesh. Dalam mode itu tidak ada sidecar atau gateway yang diperlukan di data plane. Service mesh menambahkan Envoy sidecar, certificate authority, intentions, dan traffic management L7.

Consul bersifat platform-agnostic: service dapat berjalan di VM, container, Kubernetes, Nomad, AWS ECS, atau AWS Lambda. Ia melengkapi [[References/Kubernetes\|Kubernetes]], bukan menggantikannya. Integrasi Kubernetes dapat menyinkronkan Service Kubernetes dan service non-Kubernetes ke catalog Consul, serta menyuntikkan sidecar ke Pod tanpa mengubah definisi Pod.

Consul juga bukan pengganti [[References/Load Balancing\|Load Balancing]] atau [[References/Proxy Server\|Proxy Server]]. Catalog dan health check menentukan instance mana yang sehat; load balancer, sidecar, atau gateway yang mengarahkan request ke instance tersebut. Consul API Gateway menangani lalu lintas masuk dari klien eksternal ke dalam mesh.

## Arsitektur

Consul terdiri dari control plane dan data plane. Control plane menyimpan registry dan konfigurasi; data plane memproses request aplikasi.

| Komponen | Peran |
|---|---|
| Datacenter | Unit infrastruktur terkecil yang dapat menjalankan operasi Consul; berisi server dan client agent. |
| Server agent | Menyimpan state, service, health check, dan konfigurasi. Deployment nyata memakai tiga atau lima server. |
| Client agent | Berjalan di setiap node, melaporkan kesehatan node dan service, lalu mengirim RPC ke server. |
| Catalog | Registry terpusat berisi service, instance, alamat, health check, datacenter, partition, dan locality. |
| LAN gossip | Anggota cluster bertukar informasi kesehatan lewat Serf pada port `8301`. |
| WAN gossip | Server antar-datacenter bertukar alamat dan kesehatan lewat port `8302`. |

Server memilih satu leader melalui konsensus Raft pada port `8300`. Leader memproses query dan transaksi, sedangkan follower meneruskan request dari client dan mereplikasi state. Semakin banyak server, semakin besar toleransi kegagalan, tetapi konsensus menjadi lebih lambat.

Satu datacenter menyimpan catalog sendiri; secara default catalog tidak direplikasi antar-datacenter. WAN federation menghubungkan datacenter dengan satu primary yang menyimpan informasi otoritatif, sedangkan cluster peering menghubungkan cluster independen tanpa model primary tersebut. Consul memakai Serf untuk gossip dan network coordinates, sehingga dapat memperkirakan RTT dan memilih node atau datacenter terdekat.

## Service discovery

Catalog adalah source of truth untuk service dan lokasinya. Alih-alih menanam alamat IP dan port di aplikasi, konsumen memakai identitas service dan menanyakan catalog melalui DNS Consul atau HTTP API. Instance baru mendaftar, instance yang dihapus atau tidak sehat tidak lagi dikembalikan sebagai tujuan.

Consul mendukung dua pola discovery:

- **Client-side.** Konsumen mengambil daftar instance sehat dari catalog, memilih sendiri instance tujuan, lalu mengirim request langsung. Load balancing berada di sisi konsumen.
- **Server-side.** Konsumen mengirim request ke perantara, dan perantara yang memilih instance sehat. Logika discovery dipusatkan.

DNS Consul adalah antarmuka utama untuk VM saat service mesh dimatikan, karena aplikasi dapat memakai resolusi DNS tanpa mengubah kode. HTTP API dipakai bila konsumen membutuhkan data catalog yang lebih kaya. Consul mendukung IPv4 dan IPv6.

Service discovery berbeda dari load balancer tradisional. Load balancer biasanya tidak dirancang untuk registrasi dan deregistrasi service yang cepat; catalog Consul menyimpan state di beberapa server dan memakai konsensus untuk tetap tersedia saat node gagal. Untuk kesehatan, health check yang gagal mengeluarkan instance dari pool tujuan, tetapi hasilnya bergantung pada interval, timeout, dan definisi check yang benar.

## Service mesh dan keamanan

Service mesh Consul menggunakan Envoy sidecar untuk menangani lalu lintas masuk dan keluar setiap instance. Consul dapat menerbitkan sertifikat melalui certificate authority bawaan dan menegakkan mTLS antar-proxy. Konfigurasi mesh diatur lewat configuration entry, dan policy service-to-service diatur lewat intentions.

Fitur keamanan data plane tidak semuanya aktif secara default. Dokumentasi Consul menyebut service mesh aktif secara default pada server agent, tetapi mTLS, intentions, ACL, dan TLS agent perlu dikonfigurasi. Gossip encryption aktif secara default; ACL, agent TLS, dan SSO tidak. Rujukannya dokumentasi HashiCorp, bukan artikel vendor.

Intentions membatasi komunikasi antar-service; praktik yang dianjurkan adalah kebijakan `default: deny` agar setiap service membutuhkan izin eksplisit. Untuk ingress, Consul API Gateway menangani autentikasi dan routing L7. Ingress gateway lama sudah deprecated dan digantikan API gateway. Terminating gateway menghubungkan service di dalam mesh ke service eksternal, sedangkan mesh gateway menghubungkan antar-datacenter atau antar-partition.

Traffic management L7 memungkinkan pembagian persentase untuk canary, A/B testing, blue-green deployment, dan soft multi-tenancy. Observability L7 menampilkan metrik lalu lintas service di UI Consul.

## Consul dan Istio

| Aspek | Consul | [[References/Istio\|Istio]] |
|---|---|---|
| Cakupan utama | Service discovery, service mesh, API gateway, dan otomasi infrastruktur jaringan. | Service mesh untuk Kubernetes dan workload non-Kubernetes. |
| Service discovery tanpa mesh | Didukung sebagai fitur inti. | Bukan produk discovery mandiri; registry terutama berasal dari platform seperti Kubernetes. |
| Data plane | Envoy sidecar; tersedia juga Consul dataplanes untuk mesh yang lebih ringan. | Envoy sidecar atau ambient `ztunnel` dan waypoint. |
| Identitas dan policy | Catalog, CA, intentions, dan configuration entry. | Workload identity, mTLS, dan authorization policy. |
| Kekuatan khas | Lintas VM, Kubernetes, Nomad, ECS, dan multi-datacenter dengan satu catalog. | Kontrol mesh Kubernetes yang dalam, termasuk ambient mode. |

Keduanya memakai Envoy dan menawarkan mTLS serta traffic management, tetapi titik beratnya berbeda. Consul lebih luas sebagai service networking control plane; Istio lebih fokus pada mesh. Pilihan ditentukan oleh runtime yang harus dicakup, bukan oleh daftar fitur.

## Batas dan biaya

Consul menambah control plane yang harus dijaga quorum-nya. Praktiknya server berjumlah ganjil dan tersebar; kehilangan quorum membuat perubahan catalog dan konfigurasi terhenti. Multi-datacenter menambah latency, replikasi, dan kompleksitas kegagalan.

Sidecar dan gateway menambah CPU, memori, dan hop jaringan. Health check yang terlalu agresif dapat menandai instance sehat sebagai gagal; yang terlalu longgar membiarkan instance rusak tetap menerima traffic. Catalog juga perlu diamankan dengan ACL karena siapa pun yang dapat menulis ke catalog dapat mengubah tujuan traffic.

Consul bukan pilihan pertama untuk satu service statis atau cluster Kubernetes kecil yang sudah cukup dengan Service, Ingress, dan load balancer bawaan. Ia bernilai ketika ada banyak runtime, service yang sering berubah, kebutuhan mTLS dan intentions, atau beberapa datacenter yang harus tetap terhubung.

## Lisensi dan versi

Rilis terbaru yang terdeteksi per 6 Desember 2026 adalah **v2.1.1**, dirilis 1 Desember 2026. Dokumentasi saat ini menampilkan v2.1.x. Repository `hashicorp/consul` dibuat 4 November 2013 dan memiliki 30.141 bintang pada tanggal tersebut; angka ini snapshot, bukan ukuran adopsi produksi.

Consul versi 1.17.0 dan seterusnya memakai **Business Source License 1.1 (BUSL-1.1)**, bukan lisensi open source yang disetujui OSI. Lisensi mengizinkan penggunaan produksi internal, tetapi membatasi penawaran hosted atau embedded yang bersaing dengan versi berbayar IBM. Setiap rilis berubah menjadi **MPL 2.0** empat tahun setelah dipublikasikan.

## Sumber

- `_raw/articles/consul-intro-2026-12-06.md` — "What is Consul?"; definisi, control plane, catalog, fitur, dan edisi Community/Enterprise.
- `_raw/articles/consul-architecture-2026-12-06.md` — arsitektur, Raft, WAL, network coordinates, dan Serf.
- `_raw/articles/consul-control-plane-2026-12-06.md` — datacenter, server/client agent, konsensus, gossip, WAN federation, dan cluster peering.
- `_raw/articles/consul-data-plane-2026-12-06.md` — sidecar, API gateway, ingress, terminating, dan mesh gateway.
- `_raw/articles/consul-connect-2026-12-06.md` — service mesh, Envoy, CA, dan configuration entry.
- `_raw/articles/consul-catalog-2026-12-06.md` — struktur catalog, field instance, dan health check.
- `_raw/articles/consul-service-discovery-2026-12-06.md` — catalog, client-side versus server-side discovery, DNS, dan perbandingan dengan load balancer.
- `_raw/articles/consul-security-2026-12-06.md` — ACL, TLS agent, gossip encryption, mTLS, intentions, dan default keamanan.
- https://api.github.com/repos/hashicorp/consul/releases/latest dan repos/hashicorp/consul — versi, tanggal rilis, lisensi, dan bintang, diakses 6 Desember 2026.
- https://raw.githubusercontent.com/hashicorp/consul/main/LICENSE — teks BUSL-1.1, change date, dan MPL 2.0, diakses 6 Desember 2026.
