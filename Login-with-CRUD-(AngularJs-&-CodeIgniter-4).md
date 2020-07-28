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
![15](https://user-images.githubusercontent.com/62319376/88688084-34e98080-d123-11ea-8c50-1689d029fc0e.png)
![16](https://user-images.githubusercontent.com/62319376/88673339-ae2ca780-d112-11ea-84fc-c2ee5b3d56c6.png).

13. codingan untuk ```home.component.css```
![17](https://user-images.githubusercontent.com/62319376/88673502-e46a2700-d112-11ea-81d2-07bb760a44ee.png).

14. codingn untuk ```home.component.ts```
![18](https://user-images.githubusercontent.com/62319376/88688722-da9cef80-d123-11ea-991e-c2f395e0e5f2.png)
![19](https://user-images.githubusercontent.com/62319376/88688762-e5578480-d123-11ea-9b90-a7cfeacbd1bf.png)
![20](https://user-images.githubusercontent.com/62319376/88688800-ec7e9280-d123-11ea-81fe-c1d2069bb2d8.png).

15.dan beginilah tampilan home
![21](https://user-images.githubusercontent.com/62319376/88689012-2fd90100-d124-11ea-873f-c523ad137326.png).

16.  berikutnya kita ubah codingan ```tambah.component.html``` menjadi seperti berikut
![22](https://user-images.githubusercontent.com/62319376/88689188-61ea6300-d124-11ea-925e-851b4932fd58.png)

17. ```tambah.component.css```
![23](https://user-images.githubusercontent.com/62319376/88689333-89d9c680-d124-11ea-8657-61792b711369.png)

18. ```tambah.component.ts```
![24](https://user-images.githubusercontent.com/62319376/88689479-b7267480-d124-11ea-80f2-4355ba72e3a9.png)

19. tampilan dialog tambah
![25](https://user-images.githubusercontent.com/62319376/88689624-e937d680-d124-11ea-955b-152dc697f2be.png)

20. berikutnya kita ubah ```hapus.component.html``` menjadi seperti ini
![26](https://user-images.githubusercontent.com/62319376/88689777-1a180b80-d125-11ea-9b1f-79f82478ae04.png)

21. ```hapus.component.css```
![27](https://user-images.githubusercontent.com/62319376/88689887-3fa51500-d125-11ea-9464-4f5cf7862750.png)

22. ```hapus.component.ts```
![28](https://user-images.githubusercontent.com/62319376/88690011-66fbe200-d125-11ea-9c68-0ceabae97436.png)

23.  tampilan dialog hapus alat berat
![29](https://user-images.githubusercontent.com/62319376/88690198-97dc1700-d125-11ea-985a-a54e9c7c44b1.png)

24. setelah itu kita mulai membuat rest-api dengan framework codeIgniter, pertama kita buat database project_uas dengan nama tabel komik dan sesuaikan kolomnya seperti dibawah ini
![30](https://user-images.githubusercontent.com/62319376/88690397-d4a80e00-d125-11ea-82d9-ae05578177b5.png)

25. selanjutnya config/database.php configurasikan menjadi seperti ini agar dapat membaca database project_uas
![31](https://user-images.githubusercontent.com/62319376/88690767-336d8780-d126-11ea-9658-76eda418802a.png)

26. kita buat controller baru bernama berat.php dan masukan codingan fungsi CRUD seperti berikut
![32](https://user-images.githubusercontent.com/62319376/88690918-6283f900-d126-11ea-8596-a0887c5a9f43.png)

27. jika sudah pada config/config.php ubah link base_url menjadi seperti ini
![33](https://user-images.githubusercontent.com/62319376/88691052-8f381080-d126-11ea-99d3-77b34fe8242d.png)

28. setelah itu kita integrasikan project angular yang sudah kita buat dengan rest-api yang sudah kita konfigurasi. pada project daftar komik kita buat services api dengan perintah
```ng g service api```
jika sudah tambah fungsi" berikut
![34](https://user-images.githubusercontent.com/62319376/88691322-ea6a0300-d126-11ea-9f2f-c175c4f0723e.png)

29 melakukan fungsi CRUD
-Create
![35](https://user-images.githubusercontent.com/62319376/88692106-e2f72980-d127-11ea-8d59-5765e280d333.png)

-Read
![37](https://user-images.githubusercontent.com/62319376/88692535-5e58db00-d128-11ea-90b4-2215dd6ab171.png)

-update
![36](https://user-images.githubusercontent.com/62319376/88692118-e7234700-d127-11ea-9638-501fc2f02360.png)

-Delete
![38](https://user-images.githubusercontent.com/62319376/88692823-b7c10a00-d128-11ea-9d52-dd5a48492261.png)
![39](https://user-images.githubusercontent.com/62319376/88692838-bb549100-d128-11ea-8254-cabb5b3b413e.png)

