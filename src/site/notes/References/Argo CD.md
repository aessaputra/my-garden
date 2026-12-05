---
{"dg-publish":true,"dg-path":"Argo CD.md","permalink":"/argo-cd/","title":"Argo CD","hideInFiletree":true,"tags":["references","devops","deployment","ci-cd","configuration","git"],"noteIcon":"","dg-note-properties":{"title":"Argo CD","aliases":["ArgoCD"],"categories":["Software Systems"],"type":"reference","tags":["references","devops","deployment","ci-cd","configuration","git"],"sources":["_raw/articles/argo-cd-overview-2026-12-06.md","_raw/articles/argo-cd-architecture-2026-12-06.md","_raw/articles/argo-cd-automated-sync-2026-12-06.md","_raw/articles/argo-cd-tracking-strategies-2026-12-06.md","_raw/articles/argo-cd-declarative-setup-2026-12-06.md"],"created":"2026-12-06","updated":"2026-12-06","confidence":"high"}}
---

Argo CD adalah controller Kubernetes untuk continuous delivery dengan pola GitOps. Sebuah `Application` mendeklarasikan repository, revisi, path, dan cluster tujuan; controller membandingkan manifest yang dirender dari Git dengan state yang benar-benar berjalan di cluster. Argo CD tidak membangun image dan tidak menggantikan CI. Perannya dijelaskan sebagai pola di [[GitOps turns deployment into reconciliation against a declared desired state\|GitOps turns deployment into reconciliation against a declared desired state]].

## Cara kerja

Sumber kebenaran Argo CD adalah **desired state** di Git, bukan state live. Repo dapat berisi Kustomize, Helm chart, Jsonnet, direktori YAML/JSON biasa, atau output config management plugin. `Application` menghubungkan source itu ke sebuah cluster dan namespace.

Controller terus memantau aplikasi. Jika manifest yang diinginkan berbeda dari state live, aplikasi ditandai `OutOfSync`. Argo CD menampilkan perbedaan tersebut dan dapat menyinkronkannya secara manual atau otomatis. Health resource dinilai terpisah dari status sinkronisasi: resource bisa sudah `Synced` tetapi belum sehat.

Manifest dapat dilacak dari branch/HEAD, tag, rentang SemVer, atau commit SHA. Perubahan pada Git dapat langsung diterapkan bila auto-sync aktif. Jika tidak, operator memilih kapan sync dijalankan.

## Arsitektur

| Komponen | Tanggung jawab |
|---|---|
| **API server** | API gRPC/REST untuk UI, CLI, dan sistem CI/CD; manajemen aplikasi dan status; operasi sync/rollback; kredensial repo dan cluster; autentikasi dan RBAC; webhook Git. |
| **Repository server** | Cache lokal repository Git; menghasilkan manifest Kubernetes dari URL, revisi, path, serta parameter dan values Helm. |
| **Application controller** | Controller Kubernetes yang memantau Application, membandingkan live state dengan desired state, mendeteksi `OutOfSync`, menjalankan koreksi, dan memanggil hook lifecycle. |

API server tidak merender manifest sendiri; ia meminta repository server. Application controller tidak menyimpan source code; ia memakai hasil render dan state cluster. Pemisahan ini penting saat scaling dan troubleshooting: masalah render berada di repo server, masalah perbandingan atau sync berada di application controller.

## Objek dan batas

- **Application**: satu instance aplikasi yang dipasang di environment tertentu. `source` menunjuk Git, `destination` menunjuk cluster dan namespace.
- **AppProject**: pengelompokan logis yang membatasi `sourceRepos`, `destinations`, jenis resource, dan role RBAC. Project adalah batas keamanan utama, bukan sekadar folder.
- **ApplicationSet**: menghasilkan banyak Application dari generator. Untuk Application yang dikelola ApplicationSet, mengubah `spec.syncPolicy.automated` langsung pada Application tidak berpengaruh; perubahan harus dilakukan melalui mekanisme ApplicationSet.
- **App of Apps**: satu Application yang membuat Application lain, dipakai untuk bootstrapping cluster.

Project yang mengizinkan deployment ke namespace tempat Argo CD terpasang memberi akses setara admin. Batasi project seperti itu dan batasi siapa yang boleh menulis ke `sourceRepos` yang diizinkan.

Menghapus Application tidak otomatis menghapus resource yang dikelolanya, kecuali finalizer `resources-finalizer.argocd.argoproj.io` dipasang. Tanpa finalizer, resource bisa tertinggal sebagai orphan.

## Sinkronisasi otomatis

Auto-sync tidak aktif secara default. Saat diaktifkan, Argo CD hanya menyinkronkan aplikasi yang `OutOfSync`. Satu commit dan kombinasi parameter hanya disinkronkan sekali; percobaan yang gagal tidak diulang otomatis kecuali kebijakan retry diaktifkan.

| Opsi | Default | Efek |
|---|---|---|
| `automated` | mati | Sync otomatis saat terdeteksi perbedaan. |
| `prune` | mati | Menghapus resource yang sudah tidak ada di Git. |
| `selfHeal` | mati | Mengembalikan perubahan manual pada live cluster ke state Git. |
| `allowEmpty` | mati | Mengizinkan aplikasi memiliki nol resource saat prune. |
| `retry` | tidak ada | Retry dengan exponential backoff dan batas jumlah percobaan. |

`prune` dan `selfHeal` bersifat destruktif. `selfHeal` dapat menimpa perubahan darurat yang dilakukan langsung dengan `kubectl`; `prune` dapat menghapus resource yang masih dibutuhkan jika manifest di Git salah. Rollback tidak dapat dilakukan pada aplikasi dengan auto-sync aktif.

Interval rekonsiliasi default adalah `120s` ditambah jitter `60s`, sehingga maksimum sekitar tiga menit. Self-heal memakai timeout default lima detik setelah perubahan live terdeteksi.

## Strategi tracking

| Strategi | Cocok untuk | Risiko |
|---|---|---|
| Branch atau `HEAD` | Development, pre-production. | Setiap commit ke branch langsung menjadi kandidat deploy. |
| Tag | Rilis yang diberi makna manual. | Tag dapat dipindahkan ke commit lain. |
| Rentang SemVer | Memilih patch atau minor otomatis. | Hanya cocok untuk tag, bukan branch; prerelease butuh suffix `-0`. |
| Commit SHA | Produksi yang harus benar-benar pinned. | Setiap perubahan manifest memerlukan update revisi Application. |
| `tagPrefix` | Monorepo atau banyak cluster/environment. | Prefix harus konsisten; salah prefix membuat versi tidak ditemukan. |

Parameter override selalu menang atas state Git. Ini berarti Application yang tampak "GitOps" bisa berjalan dengan nilai yang tidak ada di repository. Branch dan tag dengan nama sama juga dapat menyebabkan loop rekonsiliasi; gunakan referensi lengkap seperti `refs/heads/release-1.0` atau `refs/tags/release-1.0`.

## Keamanan dan operasi

- Kredensial repository dan cluster disimpan sebagai Secret Kubernetes. Argo CD bukan secret manager untuk secret aplikasi; gunakan Sealed Secrets, External Secrets, atau mekanisme enkripsi lain.
- Hak menulis ke branch yang dilacak praktis setara dengan hak deploy. Lindungi branch dan batasi `sourceRepos` pada AppProject.
- SSO didukung melalui OIDC, OAuth2, LDAP, SAML 2.0, GitHub, GitLab, Microsoft, dan LinkedIn; otorisasi tetap memakai RBAC Argo CD.
- Pemasangan CRD berukuran besar memerlukan `--server-side --force-conflicts`; ini disebut juga sebagai syarat saat Argo CD mengelola dirinya sendiri.
- Argo CD menyediakan UI, CLI, webhook Git, access token, audit trail, dan metrik Prometheus. Ini adalah alat operasi, bukan pengganti pipeline build atau policy engine.

## Versi dan adopsi

Rilis stabil terbaru per 6 Desember 2026 adalah **v3.6.4** (2 Desember 2026). Jalur patch lain yang tersedia pada periode yang sama adalah **v3.5.10** dan **v3.4.16** (1 Desember 2026).

Repository GitHub `argoproj/argo-cd` memakai lisensi **Apache-2.0**, dibuat 9 Februari 2018, dan memiliki 24.758 bintang serta 8.167 fork pada 6 Desember 2026. Angka ini adalah snapshot, bukan ukuran adopsi produksi.

## Kapan cocok

Argo CD cocok ketika Kubernetes adalah target deploy, desired state sudah tersimpan di Git, ada beberapa cluster atau tim, dan organisasi membutuhkan audit serta deteksi drift. Ia juga berguna ketika pipeline CI tidak seharusnya memegang kredensial cluster.

Argo CD berlebihan untuk satu aplikasi kecil tanpa Kubernetes yang sudah cukup dengan deploy push sederhana. Ia juga bukan jawaban untuk build image, manajemen secret, atau validasi kebijakan; bagian itu tetap dimiliki CI, secret manager, dan policy engine. Jika commit ke Git tidak melalui review, GitOps hanya mengotomatiskan kesalahan dengan lebih rapi.

## Sumber

- `_raw/articles/argo-cd-overview-2026-12-06.md` — overview resmi Argo CD.
- `_raw/articles/argo-cd-architecture-2026-12-06.md` — architectural overview.
- `_raw/articles/argo-cd-automated-sync-2026-12-06.md` — automated sync policy, prune, self-heal, retry, semantik.
- `_raw/articles/argo-cd-tracking-strategies-2026-12-06.md` — branch, tag, SemVer, commit pinning.
- `_raw/articles/argo-cd-declarative-setup-2026-12-06.md` — Application, AppProject, repository, finalizer.
- https://api.github.com/repos/argoproj/argo-cd/releases/latest dan `releases?per_page=8` — versi dan tanggal rilis, diakses 6 Desember 2026.
- https://api.github.com/repos/argoproj/argo-cd — lisensi, tanggal pembuatan, bintang, dan fork, diakses 6 Desember 2026.
