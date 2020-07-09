

1. pertama tama kita menuju link https://github.com/CodeIgniter4/framework/releases/latest untuk mendapatkan source code CodeIgniter4. kemudian ganti nama folder menjadi ci4login, lalu pindahkan folder tersebut ke folder xampp > htdocs seperti gambar dibawah ini
<img width="960" alt="0000" src="https://user-images.githubusercontent.com/62319376/86897667-ece1ca00-c131-11ea-9d88-8296bcc9b552.png">.

2. lalu jangan lupa hidupkan xampp untuk mengaktifkan mysql dan apachenya
<img width="960" alt="00" src="https://user-images.githubusercontent.com/62319376/86897969-5235bb00-c132-11ea-8e4c-ac233f4dc869.png">.

3. kemudian kita jalankan cmd untuk test instalasi pada CodeIgniter 4. tuliskan php spark serve. 
<img width="960" alt="15" src="https://user-images.githubusercontent.com/62319376/86897851-2adeee00-c132-11ea-844d-2e5508db3a67.png">.

4. selanjutnya kita akan mengakses data dalam database MySQL dengan CI. pertama kita buat database praktikum dan tabel user seperti gambar dibawah ini
<img width="960" alt="16" src="https://user-images.githubusercontent.com/62319376/86898696-3ed71f80-c133-11ea-9e92-b2826cd76bb2.png">.

5.kemudian konfigurasi database  dengan cara ubah konfigurasi databasenya di app/Config/Database.php. sesuaikan nama databasenya.nama database yang saya gunakan adalah praktikum. dan ketik root pada usernamenya
<img width="960" alt="17" src="https://user-images.githubusercontent.com/62319376/86898709-44346a00-c133-11ea-97d1-ee82d27891da.png">.

6. Langkah selanjutnya adalah membuat Model . buat file model baru dengan nama User_model.php di folder app/Models. dan code nya seperti dibawah ini
<img width="960" alt="18" src="https://user-images.githubusercontent.com/62319376/86898716-45659700-c133-11ea-86e4-dea845d4c28d.png">.

7. kemudian membuat Views. buat file View baru dengan nama Login_view.php di folder app/Views. dan codenya seperti dibawah ini
<img width="960" alt="19" src="https://user-images.githubusercontent.com/62319376/86898722-472f5a80-c133-11ea-89c7-d5d6802a82d5.png">
<img width="960" alt="20" src="https://user-images.githubusercontent.com/62319376/86898732-48f91e00-c133-11ea-9494-408c8e90d9e9.png">
<img width="960" alt="21" src="https://user-images.githubusercontent.com/62319376/86898755-4e566880-c133-11ea-895a-43062a36bbed.png">.

8. lalu membuat Controller. buat file baru dengan nama Login.php di folder app/Controllers. dan codenya seperti dibawah ini
<img width="960" alt="22" src="https://user-images.githubusercontent.com/62319376/86898767-51515900-c133-11ea-827d-babf178b6548.png">
<img width="960" alt="23" src="https://user-images.githubusercontent.com/62319376/86898771-531b1c80-c133-11ea-837d-6e33fc084bb1.png">.

9. kita check terlebih dahulu di chrome, sukses atau tidak. caranya adalah ketik dibrowser localhost:8080/login dan tampilan untuk halaman login seperti dibawah ini.
<img width="960" alt="24" src="https://user-images.githubusercontent.com/62319376/86898774-544c4980-c133-11ea-9b80-a76bac4aba78.png">.

10.selanjutnya kita membuat views lagi dengan cara buat file baru dengan nama User_view.php di folder app/Views dan codenya seperti dibawah ini
<img width="960" alt="25" src="https://user-images.githubusercontent.com/62319376/86898789-57dfd080-c133-11ea-84d5-8b8ae19a4d84.png">.

11.kemudian buat Controlers dengan cara file baru dengan nama User.php dan kode sementara seperti dibawah ini.
<img width="960" alt="26" src="https://user-images.githubusercontent.com/62319376/86898807-5b735780-c133-11ea-82cf-5e2177fdf43a.png">.

12.kemudian kita check dibrowser untuk melihat halaman usernya. dengan cara bukan browser ketik localhost:8080/user
<img width="960" alt="27" src="https://user-images.githubusercontent.com/62319376/86900343-6f1fbd80-c135-11ea-91ab-a8520588254b.png">.

13 kemudian tambahkan code pada User.php di folder controllers
<img width="960" alt="28" src="https://user-images.githubusercontent.com/62319376/86900357-721aae00-c135-11ea-9434-6586f3b51faf.png">.

14. selanjutnya kita membuat data login agar bisa login dari halaman yang kita buat tadi. caranya buka phpyAdmin lalu pilih database praktikum kemudian isikan user_id, user_nama, user_email, dan user_pass. seperti gambar dibawah ini . secara singkat untuk user_email yang saya buat OgiAfdhil@gmail.com dan user_pass nya 1234. agar bisa login
<img width="960" alt="29" src="https://user-images.githubusercontent.com/62319376/86900366-75159e80-c135-11ea-9828-a5d172b85366.png">.

15. tampilan untuk database yang sudah diisi
<img width="960" alt="30" src="https://user-images.githubusercontent.com/62319376/86900372-76df6200-c135-11ea-8180-646d2880ae3e.png">.

16.lalu buka browser ketik localhost:8080/login dan coba langsung klik login tanpa mengisi email dan password maka akan muncul "Anda belum login silahkan login terlebih dahulu"
<img width="960" alt="31" src="https://user-images.githubusercontent.com/62319376/86900377-78108f00-c135-11ea-8a36-8e233663c981.png">.

17.kemudian masukan email dan passward yang salah yang tidak sesuai dengan phpMyAdmin maka tidak akan bisa login
<img width="960" alt="32" src="https://user-images.githubusercontent.com/62319376/86900381-7941bc00-c135-11ea-9475-a20fab861a7f.png">
<img width="960" alt="33" src="https://user-images.githubusercontent.com/62319376/86900397-7d6dd980-c135-11ea-93ce-afea6f0612ae.png">.

18.selanjutnya masukan email dan password yang sesuai yang sudah kita buat di phpMyAdmin dengan email:OgiAfdhil@gmail.com dan passwordnya 1234
<img width="960" alt="34" src="https://user-images.githubusercontent.com/62319376/86900401-7e9f0680-c135-11ea-949b-0a6142f95206.png">.

19.ini lah tampilan user saat berhasil login
<img width="960" alt="35" src="https://user-images.githubusercontent.com/62319376/86900405-7f379d00-c135-11ea-8909-b49bf04aa8ee.png">

20. buatlah akun yang lain, sehingga seperti dibawah ini
<img width="960" alt="37" src="https://user-images.githubusercontent.com/62319376/86987369-10ebec80-c1c0-11ea-9552-2bca9b3c3a27.png">.

21. tampilan berhasil login untuk akun salam (email: salama@gmail.com pass:1111)
<img width="960" alt="38" src="https://user-images.githubusercontent.com/62319376/86987375-147f7380-c1c0-11ea-8cd6-7958beb22159.png">.

22. tampilan berhasil login untuk akun afdhil ( email: afdhil@gmail.com pass:8888)
<img width="960" alt="39" src="https://user-images.githubusercontent.com/62319376/86987377-15180a00-c1c0-11ea-8ec3-f7d2e94ecc06.png">



