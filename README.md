# Redis PubSub
[https://docs.google.com/presentation/d/1EC36KqBaC1G1G464XB5uGFvPYD2XlpFW8pICWnixogQ](https://docs.google.com/presentation/d/1EC36KqBaC1G1G464XB5uGFvPYD2XlpFW8pICWnixogQ)

---

# Pengenalan PubSub

## Integrasi Antar Aplikasi

- Saat kita membuat aplikasi, salah satu yang biasa kita lakukan adalah integrasi antar aplikasi
- Saat kita membutuhkan data dari aplikasi lain, maka kita akan melakukan integrasi antar aplikasi
- Ada banyak cara untuk melakukan integrasi antar aplikasi, dari mulai sharing file, sharing database, menggunakan API sampai menggunakan messaging
- Redis PubSub, adalah salah satu cara melakukan integrasi antar aplikasi menggunakan messaging


## Permasalahan di API
- Saat kita melakukan integrasi antar aplikasi menggunakan API, kadang ada kasus kita harus mengirim data ke lebih dari satu aplikasi
- Saat menggunakan API, kita harus mengirim ke lebih dari satu aplikasi tersebut secara manual satu persatu, semakin banyak aplikasi, semakin lama prosesnya
- Oleh karena itu, dalam kasus seperti ini, menggunakan messaging lebih cocok dibandingkan menggunakan API

## Diagram : Integrasi Menggunakan API
[https://docs.google.com/presentation/d/1EC36KqBaC1G1G464XB5uGFvPYD2XlpFW8pICWnixogQ/edit?slide=id.g2840c59c0eb_0_298#slide=id.g2840c59c0eb_0_298](https://docs.google.com/presentation/d/1EC36KqBaC1G1G464XB5uGFvPYD2XlpFW8pICWnixogQ/edit?slide=id.g2840c59c0eb_0_298#slide=id.g2840c59c0eb_0_298)


## Diagram : Integrasi Menggunakan Messaging
[https://docs.google.com/presentation/d/1EC36KqBaC1G1G464XB5uGFvPYD2XlpFW8pICWnixogQ/edit?slide=id.g2840c59c0eb_0_303#slide=id.g2840c59c0eb_0_303](https://docs.google.com/presentation/d/1EC36KqBaC1G1G464XB5uGFvPYD2XlpFW8pICWnixogQ/edit?slide=id.g2840c59c0eb_0_303#slide=id.g2840c59c0eb_0_303)

---