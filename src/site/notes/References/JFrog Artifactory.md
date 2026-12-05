---
{"dg-publish":true,"dg-path":"JFrog Artifactory.md","permalink":"/j-frog-artifactory/","title":"JFrog Artifactory","hideInFiletree":true,"tags":["references","devops","products","architecture","ci-cd","package-manager"],"noteIcon":"","dg-note-properties":{"title":"JFrog Artifactory","aliases":["Artifactory"],"categories":["DevOps","Software Systems"],"type":"reference","tags":["references","devops","products","architecture","ci-cd","package-manager"],"sources":["_raw/articles/jfrog-artifactory-homepage-2026-12-05.md"],"created":"2026-12-05","updated":"2026-12-05","confidence":"high"}}
---

JFrog Artifactory adalah binary repository manager: tempat menyimpan, memversi, dan menyajikan artifact build untuk banyak format paket. Ia bukan build tool dan bukan sekadar cache CI. Artifactory menjadi titik resolusi dependency bagi developer dan pipeline, baik untuk paket internal maupun paket publik yang diproksikan. Perannya dijelaskan sebagai trade-off di [[A binary repository makes build outputs addressable and cacheable\|A binary repository makes build outputs addressable and cacheable]].

## Tiga jenis repositori

Artifactory membedakan repositori berdasarkan asal dan cara aksesnya:

| Jenis | Fungsi | Menyimpan artifact? |
|---|---|---|
| **Local** | Menyimpan artifact first-party dan second-party yang dibuat organisasi. | Ya |
| **Remote** | Caching proxy untuk registry di URL lain; artifact diambil saat diminta, bukan di-prefetch. | Ya, sebagai cache |
| **Virtual** | Menggabungkan local, remote, dan virtual lain dengan tipe paket sama di bawah satu URL. | Tidak |
| **Federated** | Menyinkronkan isi dengan repositori federated lain di situs berbeda. | Ya, tersinkron |

Remote repository bisa menunjuk ke registry publik atau ke Artifactory lain. Karena bersifat proxy, cache kosong setelah dibuat dan terisi saat client meminta artifact. Artifact di cache boleh dihapus, tetapi artifact baru tidak bisa di-deploy ke remote repository. Virtual repository menyembunyikan detail lokasi, sehingga admin dapat mengubah repositori di belakangnya tanpa mengubah konfigurasi client.

Urutan resolusi virtual adalah local repository lebih dulu, lalu cache remote, lalu remote asli. Urutan ini penting: paket internal tidak boleh tertutup oleh versi publik yang kebetulan bernama sama. Include dan exclude pattern dapat mempersempit apa yang boleh diresolusikan.

## Model penyimpanan

Artifactory memisahkan metadata dari binary:

- Metadata seperti checksum, path repositori, dan timestamp disimpan di database.
- Binary disimpan di filestore dengan nama berbasis checksum SHA1 dan dikelompokkan menurut dua karakter pertama.
- Karena isi disimpan berdasarkan checksum, file identik tidak disimpan berkali-kali. Ini yang membuat deduplikasi dan replikasi lebih murah.
- Backup harus mencakup database dan filestore sekaligus. Tanpa database, filestore hanya kumpulan file bernama checksum yang tidak bisa diidentifikasi.

Model ini menjelaskan mengapa menghapus file dari filestore secara manual berbahaya: metadata dan binary bisa tidak sinkron.

## Format dan integrasi

Halaman produk mengklaim 60+ tipe artifact, termasuk Maven, npm, PyPI, Docker/OCI, Helm, NuGet, Debian, RPM, Terraform, Ansible, dan model ML. Klaim itu adalah klaim vendor; dukungan kedalaman tiap format berbeda. Beberapa fitur, seperti Xray indexing, juga tidak tersedia untuk semua tipe paket.

Artifactory menyediakan REST API, JFrog CLI, dan Terraform provider. Integrasi CI disebut untuk Jenkins, GitHub Actions, Azure DevOps, dan tool lain. Pola umumnya: build mendownload dependency dari virtual repository, lalu mengunggah artifact hasil build ke local repository dengan metadata build.

## Tata kelola dan keamanan

- **RBAC dan project**: akses per repositori, tim, dan project; repositori dapat menjadi batas keamanan tanpa permission per folder.
- **Autentikasi**: user dan group, LDAP, SAML, SSO.
- **Proxy registry publik**: mencegah build mendownload langsung dari internet dan memberi satu titik audit.
- **Xray**: indexing dan pemindaian komponen untuk kerentanan serta lisensi.
- **Release bundle**: grup artifact bertanda tangan yang dilindungi dari perubahan, tersedia dengan Enterprise+ dan JFrog Distribution.
- **Promotion dan evidence**: artifact dapat dipromosikan antar-stage dengan kebijakan dan catatan audit.

Ini menjadikan Artifactory bagian dari supply chain, bukan hanya tempat menyimpan file. Konsekuensinya, konfigurasi izin, retensi, dan kredensial adalah bagian dari risiko produksi.

## Deployment dan versi

Artifactory tersedia sebagai SaaS (JFrog Cloud) dan self-managed. Self-managed dapat berjalan sebagai cluster HA. Pilihan penyimpanan binary dan database menentukan kebutuhan backup, replikasi, dan kapasitas.

Versi per 5 Desember 2026 menurut dokumentasi rilis:

- **Self-managed**: 7.173.18.
- **SaaS**: 7.174.2.

Keduanya tidak harus sama. Jangan menyimpulkan versi self-managed dari versi SaaS atau sebaliknya.

## Batas dan biaya

Artifactory menyelesaikan masalah resolusi dan tata kelola artifact, tetapi menambah sistem yang harus dijaga:

- Butuh database, filestore, backup, dan monitoring sendiri bila self-managed.
- Metadata dan binary harus konsisten; restore sebagian bisa merusak identitas artifact.
- Cache remote tetap butuh koneksi ke upstream saat artifact belum ada.
- Retensi dan cleanup harus diatur, atau storage tumbuh tanpa batas.
- Integrasi mendalam dengan format tertentu bisa menciptakan lock-in pada layout dan API vendor.
- Untuk proyek kecil dengan satu bahasa dan registry publik, Artifactory sering berlebihan; cache CI atau registry bawaan platform sudah cukup.

## Klaim vendor

Halaman produk mengklaim "60+ artifact types", "hundreds of ecosystem integrations", "over 6,500 DevOps Teams", dan SLA 99.99%. Angka tersebut tidak diverifikasi independen di halaman ini. Fitur AI/agent registry, MCP server, dan Agent Package adalah area baru yang cepat berubah dan perlu diuji sebelum diandalkan.

## Sumber

- `_raw/articles/jfrog-artifactory-homepage-2026-12-05.md` (beranda jfrog.com/artifactory, diambil 5 Desember 2026).
- https://jfrog.com/help/r/jfrog-artifactory-documentation/repository-management (local, remote, virtual, federated).
- https://jfrog.com/help/r/jfrog-artifactory-documentation/local-repositories (first-party artifact, layout, replikasi, checksum policy).
- https://jfrog.com/help/r/jfrog-artifactory-documentation/remote-repositories (caching proxy, on-demand, bukan mirror).
- https://jfrog.com/help/r/jfrog-artifactory-documentation/virtual-repositories (agregasi, urutan resolusi, include/exclude).
- https://jfrog.com/help/r/jfrog-artifactory-documentation/backups (checksum-based filestore, deduplikasi, backup database dan filestore).
- https://docs.jfrog.com/releases/docs/artifactory-release-notes (versi self-managed 7.173.18 dan SaaS 7.174.2).
