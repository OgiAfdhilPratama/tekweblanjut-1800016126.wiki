Pada kesempatan kali ini saya akan membuat sebuah web aplikasi menggunakan AngularJs (front-end) dan CodeIgniter (back-end) dengan tema Daftar Kegiatan Alat Berat di PT Indo Lampung Perkasa yang didalamnya terdapat halaman login sebagai tampilan awal dan halaman home sebagai tampilan utama, jadi ketika user melakukan pengisian username & password pada halaman login jika sesuai maka akan masuk kedalam halaman home, tetapi jika salah user akan tetap berada dihalaman login.

1. buat projek angular terlebih dahulu pada local disk C dengan perintah
```html
ng new aplikasidata
```
<img width="960" alt="0" src="https://user-images.githubusercontent.com/62319376/88664176-df06df80-d106-11ea-975a-a0e755ea7afd.png">.

2. install material design pada projek angular kita dengan perintah
```html
ng add @angular/material
```
<img width="931" alt="2" src="https://user-images.githubusercontent.com/62319376/88665721-46be2a00-d109-11ea-822c-baee14577e7e.png">.

3.buat component baru hapus, home, login, tambah dengan perintah
```html
ng g c login // untuk halaman login
ng g c home // untuk halaman home
ng g c tambah // untuk dialog tambah data
ng g c hapus // untuk dialog hapus
```
![4](https://user-images.githubusercontent.com/62319376/88666559-6efa5880-d10a-11ea-89f2-319b11b9f430.png).

4. buat file ```html material.ts ``` pada folder ```html app ``` lalu masukan code berikut
![5](https://user-images.githubusercontent.com/62319376/88667138-2a22f180-d10b-11ea-9c98-d6a179e305f2.png)
![6](https://user-images.githubusercontent.com/62319376/88667201-3e66ee80-d10b-11ea-8af5-13332f84b0ac.png)
