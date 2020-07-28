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

4. buat file ``` material.ts ``` pada folder ``` app ``` lalu masukan code berikut
![5](https://user-images.githubusercontent.com/62319376/88667138-2a22f180-d10b-11ea-9c98-d6a179e305f2.png)
![6](https://user-images.githubusercontent.com/62319376/88667201-3e66ee80-d10b-11ea-8af5-13332f84b0ac.png).

5. setelah itu pada ```app.module.ts``` masukan code seperti berikut
![7](https://user-images.githubusercontent.com/62319376/88668244-8e928080-d10c-11ea-861c-7815ef86021b.png)
![8](https://user-images.githubusercontent.com/62319376/88668256-92260780-d10c-11ea-8a1f-6fcd2a952b48.png).

6. atur routingnya seperti berikut
![9](https://user-images.githubusercontent.com/62319376/88668577-006aca00-d10d-11ea-9847-0020a77b63b6.png).

7.pada ```app.component.html``` ubah jadi seperti ini
![10](https://user-images.githubusercontent.com/62319376/88668723-31e39580-d10d-11ea-9c37-8abbcc2fd0cf.png).

8. codingan untuk ```login.component.html```
![11](https://user-images.githubusercontent.com/62319376/88669027-90107880-d10d-11ea-9586-6185b8864919.png).

9. tambahkan fungsi masuk pada ```login.component.ts``` seperti gambar berikut
![12](https://user-images.githubusercontent.com/62319376/88669211-cfd76000-d10d-11ea-824e-19aacc05467c.png).

10. codingan untuk ```login.component.css```
![13](https://user-images.githubusercontent.com/62319376/88669412-10cf7480-d10e-11ea-99cc-d3547d38ebbf.png).

11. tampilan halaman login
![14](https://user-images.githubusercontent.com/62319376/88671879-04005000-d111-11ea-9d79-3847880f9052.png).

12. codingan untuk ```home.component.html```
![15](https://user-images.githubusercontent.com/62319376/88673320-a967f380-d112-11ea-8cb0-d2f6475553c8.png)
![16](https://user-images.githubusercontent.com/62319376/88673339-ae2ca780-d112-11ea-84fc-c2ee5b3d56c6.png).

13. codingan untuk ```home.component.css```
![17](https://user-images.githubusercontent.com/62319376/88673502-e46a2700-d112-11ea-81d2-07bb760a44ee.png).

14. codingn untuk home.component.ts
