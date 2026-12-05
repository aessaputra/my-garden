---
{"dg-publish":true,"dg-path":"Ansible.md","permalink":"/ansible/","title":"Ansible","hideInFiletree":true,"tags":["references","devops","deployment","configuration"],"noteIcon":"","dg-note-properties":{"title":"Ansible","aliases":["Ansible Automation Platform","Red Hat Ansible Automation Platform","ansible-core"],"categories":["Software Systems"],"type":"reference","tags":["references","devops","deployment","configuration"],"sources":["_raw/articles/ansible-homepage-2026-12-05.md","_raw/articles/ansible-how-ansible-works-2026-12-05.md","_raw/articles/ansible-release-maintenance-2026-12-05.md","_raw/articles/ansible-concepts-2026-12-05.md","_raw/articles/ansible-introduction-2026-12-05.md"],"created":"2026-12-05","updated":"2026-12-05","confidence":"high"}}
---

Ansible adalah mesin otomasi IT open source yang ditulis dengan Python. Ia mengonfigurasi sistem, men-deploy perangkat lunak, dan mengorkestrasi alur kerja memakai playbook YAML, tanpa memasang agen di host yang dikelola. Karena itu ia sering dipakai untuk configuration management dan bagian akhir [[References/Provisioning\|Provisioning]], meskipun tetap bergantung pada akses [[References/SSH\|SSH]] dan kredensial sistem operasi yang sudah ada.

## Model eksekusi

Ansible berjalan dari control node, komputer tempat perintah seperti `ansible-playbook` dijalankan. Managed node atau host adalah perangkat yang diotomasi, biasanya server, appliance jaringan, atau komputer lain. Inventory memberi daftar host beserta grup dan variabelnya; sumbernya bisa berkas statis atau plugin dinamis yang menarik data dari AWS, Azure, Google Cloud, VMware, dan layanan lain.

Untuk Linux dan Windows, Ansible mengirim modul kecil ke managed node, menjalankannya, lalu menghapusnya. Modul ditulis sebagai model desired state dan diusahakan idempoten, sehingga sistem yang sudah sesuai tidak diubah lagi. Untuk perangkat jaringan dan appliance yang tidak bisa menjalankan modul, modul dieksekusi di control node. Untuk cloud dan web service, modul berjalan lokal dan memanggil API. Pola tanpa agen ini dibahas lebih umum di [[Agentless automation trades installed agents for existing OS access\|Agentless automation trades installed agents for existing OS access]].

## Konsep dan bahasa

- Playbook berisi plays; play memetakan host ke daftar task berurutan, dengan variabel dan role.
- Task adalah satu aksi pada managed host. Handler hanya berjalan ketika dinotifikasi oleh task yang berstatus berubah.
- Role mengemas task, handler, variabel, plugin, template, dan berkas agar bisa dipakai ulang.
- Module adalah kode yang dijalankan untuk mencapai state; plugin memperluas koneksi, filter data, atau callback.
- Collection mendistribusikan playbook, role, module, dan plugin; Ansible Galaxy menjadi tempat berbagi dan memasangnya.

Playbook ditulis dalam YAML dan dibaca seperti dokumentasi. Modul dapat ditulis dalam bahasa apa pun yang mengembalikan JSON, sehingga ekstensi tidak terikat pada Python.

## Ansible Core dan paket komunitas

`ansible-core` adalah mesin inti berisi bahasa, runtime, dan builtin plugin. Paket komunitas Ansible membungkus core dengan puluhan collection pilihan; dokumentasi menyebut lebih dari 85 collection berisi ribuan module dan plugin. Pengguna yang hanya membutuhkan sebagian collection dapat memasang `ansible-core` saja.

Rilis komunitas mengikuti pola: major `ansible-core` baru, pembekuan collection, lalu major paket komunitas baru yang bergantung pada core tersebut. Paket komunitas biasanya naik major dua kali setahun dan minor setiap empat minggu; hanya satu major paket komunitas yang dipelihara. `ansible-core` memelihara tiga major terakhir. Versi yang sudah EOL dapat memuat CVE yang tidak diperbaiki, jadi pin versi dan rencanakan upgrade.

## Versi per Desember 2026

PyPI mencantumkan paket komunitas Ansible 15.1.0 (unggah 1 Desember 2026) dan `ansible-core` 2.22.1 (30 November 2026). Halaman dokumentasi "latest" masih menulis 15.0.0 dalam pengembangan dan 14.x sebagai rilis terkini, jadi halaman rilis itu tertinggal dari artefak yang sudah terbit. `ansible-core` 2.21 mendukung control node Python 3.12-3.14 dan target Python 3.9-3.14; target Windows memakai PowerShell 5.1, dan mulai 2.21 juga PowerShell 7.x LTS.

## Komunitas versus platform enterprise

Red Hat Ansible Automation Platform adalah produk berlangganan yang dibangun di atas proyek upstream. Ia menggabungkan lebih dari selusin proyek menjadi satu platform, termasuk automation controller berbasis AWX sebagai WebUI dan API, automation hub untuk collection tersertifikasi, execution environment, automation mesh untuk menyebarkan job ke banyak node, Event-Driven Ansible, dashboard dan analytics, serta self-service portal. Dokumentasi how-it-works menyebut penagihan per node, bukan per user; harga aktual tetap perlu dicek di halaman pricing sebelum memutuskan.

Platform ini masuk akal ketika organisasi butuh konten tersertifikasi, otomasi lintas banyak situs, kontrol akses terpusat, dan dukungan siklus hidup. Untuk satu tim kecil dengan beberapa host, paket komunitas dan playbook di Git biasanya cukup.

## Batas dan jebakan

- Agentless bukan berarti tanpa prasyarat: host Linux perlu Python dan SSH yang terjangkau; Windows memakai WinRM dan PowerShell; kredensial serta hak akses tetap harus disiapkan.
- Idempotensi adalah sifat modul dan playbook yang harus dirancang serta diuji. Task `shell` atau `command` tidak otomatis idempoten.
- Model push dari satu control node punya batas skala; platform enterprise menambah controller dan mesh, bukan menghilangkan kebutuhan desain.
- Playbook YAML mudah dibaca, tetapi logika bercabang yang rumit lebih baik dipindahkan ke role, plugin, atau bahasa pemrograman.
- Collection dari Galaxy dapat berubah antar versi; pin versi dan tinjau sumbernya seperti dependensi lain.
- Klaim "gratis" berlaku untuk proyek komunitas; fitur enterprise, dukungan, dan konten tersertifikasi adalah produk berbayar.

## Koreksi klaim sumber

1. Halaman rilis dokumentasi menyebut 15.0.0 belum terbit dan 14.x masih terkini, sedangkan PyPI sudah memuat 15.1.0 dan 14.7.0 per 1 Desember 2026. Artefak PyPI dipakai sebagai bukti versi, bukan tabel dokumentasi yang tertinggal.
2. "Ribuan kontributor" dan "lebih dari selusin proyek upstream" adalah framing vendor tanpa angka yang dapat diverifikasi dari halaman itu.
3. "Free to use" hanya untuk proyek open source; Ansible Automation Platform adalah langganan.
4. Klaim penagihan per node berasal dari halaman how-it-works dan bisa berubah; jangan dipakai sebagai dasar anggaran tanpa cek halaman harga.
5. "Tanpa agen" tidak menghapus kebutuhan Python, SSH, WinRM, atau kredensial di sisi target.

## Sumber

- [Ansible Collaborative](https://www.ansible.com/): definisi mesin otomasi open source, ekosistem Ansible Core, Event-Driven Ansible, developer tools, Galaxy, dan posisi Red Hat Ansible Automation Platform.
- [How Ansible works](https://www.ansible.com/overview/how-ansible-works/): control node dan managed node, modul, inventory, playbook, kredensial, serta perbedaan komunitas dan platform.
- [Releases and maintenance](https://docs.ansible.com/ansible/latest/reference_appendices/release_and_maintenance.html): siklus rilis paket komunitas dan ansible-core, dukungan Python dan PowerShell, serta tabel versi.
- [Ansible concepts](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html): control node, managed node, inventory, playbook, play, role, task, handler, module, plugin, dan collection.
- [Introduction to Ansible](https://docs.ansible.com/ansible/latest/getting_started/introduction.html): prinsip desain, playbook YAML, desentralisasi SSH, dan idempotensi.
