Hallo Gallang disini, dan ini adalah langkah-langkah Membuat Input Form Menggunakan PHP. Sebelum masuk lebih jauh mari kita bahas secara singkat tentang PHP.

### Menulis program dalam PHP

Menulis script PHP dapat menggunakan editor teks umum, seperti Notepad , Notepad++, dll atau editor khusus seperti phpEdit, Dreamweaver, dll. Pada praktikum ini menggunakan Visual Studio Code. Tuliskan kode berikut ini, dan simpan kedalam file berekstensi .php.

### Menjalankan program PHP

Program PHP dijalankan di Webserver. Praktikum di lab menggunakan webserver XAMPP.
Program PHP diletakkan di c:\xampp\htdocs yang merupakan lokasi default untuk meletakkan
halaman web dan aplikasi web di XAMPP. Buatlah folder baru dengan nama “test”. Setelah
program diletakkan di folder tersebut, kemudian jalankan web browser. Tuliskan alamat
http://localhost/test/hello.php

### Input Form

Input dalam pemrograman Web dapat dilakukan melalui form dalam halaman HTML. Tag untuk menandai form yaitu `<form>`. Tuliskan kode HTML berikut dan
bukalah dalam browser

Method Post : mengirimkan variabel ke server dalam bentuk environment
variabel yang dikirim ke server (tidak muncul di url).
Method Get : mengirimkan variabel ke server dengan menggabungkannya dengan url

### Latihan 1 Modul 4

Tuliskan kode HTML untuk menampilkan form dibawah ini, dengan action merujuk
ke file biodata.php dengan method POST :

<img width="485" alt="latihan 1" src="https://user-images.githubusercontent.com/62320260/84569809-541a9180-adb3-11ea-8c08-d03eed05dd09.PNG">

Tuliskan kode PHP untuk menangani input dari form di atas sehingga dapat menampilkan
output sebagai berikut (contoh) :

<img width="767" alt="lat 1" src="https://user-images.githubusercontent.com/62320260/84569849-9e037780-adb3-11ea-9c56-b631e16a3128.PNG">

Langkah pertama yang dilakukan adalah membuat kode html untuk form diatas, kodenya seperti berikut

```
<html>
<body>
<FORM ACTION ="biodata.php" method="POST">
NIM  : <INPUT TYPE=TEXT NAME="NIM"> <BR> <BR>
Nama : <INPUT TYPE=TEXT NAME="NAMA"> <BR> <BR>
Jenis Kelamin : <BR>
<INPUT TYPE=RADIO NAME="KELAMIN" VALUE="Laki-laki"> Laki-laki <BR>
<INPUT TYPE=RADIO NAME="KELAMIN" VALUE="Perempuan"> Perempuan <BR><BR>
Program Studi :
<SELECT NAME="PRODI" >
<OPTION VALUE="FISIKA">FISIKA
<OPTION VALUE="BIOLOGI">BIOLOGI
<OPTION VALUE="MATEMATIKA">MATEMATIKA
<OPTION VALUE="SISTEM INFORMASI">SISTEM INFORMASI
</SELECT>
<br>
<INPUT TYPE=SUBMIT VALUE="Kirim!"><BR>
</FORM>
</body>
</html>
```
<img width="718" alt="biodata html" src="https://user-images.githubusercontent.com/62320260/84570252-75c94800-adb6-11ea-81c0-9abd4564d195.PNG">

maka formnya akan seperti ini

<img width="495" alt="bio web" src="https://user-images.githubusercontent.com/62320260/84570005-9a242500-adb4-11ea-9777-690f7a4a639b.PNG">

Kemudian sekarang kita membuat kode PHP untuk menangani input di PHP, karena outputnya berupa tabel maka lebih baik kita membuat desain tabelnya terlebih dahulu, kodenya seperti dibawah ini
```
<html>
<style>
table {
  font-family: arial, sans-serif;
  border-collapse: collapse;
  width: 50%;
}

td, th {
  border: 1px solid #dddddd;
  text-align: left;
  padding: 8px;
}

tr:nth-child(even) {
  background-color: #dddddd;
}
</style>
<h3>BIODATA ANDA</h3>
<table>
  <tr>
    <th>Nama</th>
    <td>

    </td>
  </tr>
  <tr>
    <th>NIM</th>
    <td>
    
    </td>
  </tr>
  <tr>
    <th>Jenis Kelamin</th>
    <td>
   
    </td>
  </tr>
  <tr>
    <th>Prodi</th>
    <td>
    
    </td>
  </tr>
</table>
</html>
```
Jika sudah maka simpan file tersebut dalah bentuk ekstensi .PHP karena kita akan memasukkan script PHP di kode HTML tersebut, setelah diinputkan script PHP maka hasil kodenya akan seperti dibawah ini
```
<html>
<style>
table {
  font-family: arial, sans-serif;
  border-collapse: collapse;
  width: 50%;
}

td, th {
  border: 1px solid #dddddd;
  text-align: left;
  padding: 8px;
}

tr:nth-child(even) {
  background-color: #dddddd;
}
</style>
<h3>BIODATA ANDA</h3>
<table>
  <tr>
    <th>Nama</th>
    <td>
    <?php
    echo $_POST["NAMA"]."<br />";
    ?>
    </td>
  </tr>
  <tr>
    <th>NIM</th>
    <td>
    <?php
    echo $_POST["NIM"]."<br />";
    ?>
    </td>
  </tr>
  <tr>
    <th>Jenis Kelamin</th>
    <td>
    <?php
    echo $_POST["KELAMIN"]."<br />";
    ?>
    </td>
  </tr>
  <tr>
    <th>Prodi</th>
    <td>
    <?php
    echo $_POST["PRODI"]."<br />";
    ?>
    </td>
  </tr>
</table>
</html>

```
<img width="715" alt="biodata php" src="https://user-images.githubusercontent.com/62320260/84569949-529d9900-adb4-11ea-9cea-ab5c0fa36368.PNG">

Sekarang mari kita coba input Form diatas

#### Input Data

<img width="487" alt="input 1" src="https://user-images.githubusercontent.com/62320260/84570292-ca6cc300-adb6-11ea-88d3-61c2557146e5.PNG">

#### Output Data

<img width="599" alt="output 1" src="https://user-images.githubusercontent.com/62320260/84570284-b759f300-adb6-11ea-9a07-dd0c1c1f0174.PNG">

Mantab bukan? Mari kita lanjut ke Latihan 2

### Latihan 1 Modul 4

Pada sudah diberi kode HTML untuk form, namun akan kita ubah pada bagian input bahasa pemrograman supaya mudah dalam membuat script PHP untuk menangani input form tersebut, setelah diubah maka kodenya akan seperti ini
```
<html>
<body>
<FORM ACTION ="mhs.php" method="POST">
NIM : <INPUT TYPE=TEXT NAME="NIM"> <BR> <BR>
Nama : <INPUT TYPE=TEXT NAME="NAMA"> <BR> <BR>
Jenis Kelamin : <BR>
<INPUT TYPE=RADIO NAME="KELAMIN" VALUE="L"> Laki-laki <BR>
<INPUT TYPE=RADIO NAME="KELAMIN" VALUE="P"> Perempuan <BR>
Alamat : <BR>
<TEXTAREA NAME="ALAMAT" ROWS=2 COLS=50> </TEXTAREA> <BR>
Program Studi :
<SELECT NAME="PRODI" >
<OPTION VALUE="FIS">FISIKA
<OPTION VALUE="BIO">BIOLOGI
<OPTION VALUE="MAT">MATEMATIKA
<OPTION VALUE="SI">SISTEM INFORMASI
</SELECT>
<BR>
Bahasa Pemrograman yang dikuasai : <BR>
<INPUT TYPE=CHECKBOX NAME="BAHASA" VALUE="PASCAL/DELPHI"> PASCAL/DELPHI <BR>
<INPUT TYPE=CHECKBOX NAME="BAHASA" VALUE="C/C++"> C/C++ <BR>
<INPUT TYPE=CHECKBOX NAME="BAHASA" VALUE="VISUAL BASIC"> Visual Basic <BR>
<INPUT TYPE=SUBMIT VALUE="Kirim!"><BR>
</FORM>
</body>
</html>
```

<img width="720" alt="form 2 html" src="https://user-images.githubusercontent.com/62320260/84570454-c7260700-adb7-11ea-8488-307db84ceb2d.PNG">

Kemudian kita membuat script untuk PHP, hampir sama dengan latihan 1 tadi namun ada penambahan data tabel untuk data alamat dan bahasa pemrograman, kodenya akan seperti ini
```
<html>
<style>
table {
  font-family: arial, sans-serif;
  border-collapse: collapse;
  width: 50%;
}

td, th {
  border: 1px solid #dddddd;
  text-align: left;
  padding: 8px;
}

tr:nth-child(even) {
  background-color: #dddddd;
}
</style>
<h3>BIODATA ANDA</h3>
<table>
  <tr>
    <th>Nama</th>
    <td>
    <?php
    echo $_POST["NAMA"]."<br />";
    ?>
    </td>
  </tr>
  <tr>
    <th>NIM</th>
    <td>
    <?php
    echo $_POST["NIM"]."<br />";
    ?>
    </td>
  </tr>
  <tr>
    <th>Jenis Kelamin</th>
    <td>
    <?php
    echo $_POST["KELAMIN"]."<br />";
    ?>
    </td>
  </tr>
  <tr>
    <th>Alamat</th>
    <td>
    <?php
    echo $_POST["ALAMAT"]."<br />";
    ?>
    </td>
  </tr>
  <tr>
    <th>Prodi</th>
    <td>
    <?php
    echo $_POST["PRODI"]."<br />";
    ?>
    </td>
  </tr>
  <tr>
    <th>Bahasa yang dikuasai</th>
    <td>
    <?php
    echo $_POST["BAHASA"]."<br />";
    ?>
    </td>
  </tr>
</table>
</html>
```

<img width="707" alt="form 2 php" src="https://user-images.githubusercontent.com/62320260/84570455-c8573400-adb7-11ea-924e-336183a7a783.PNG">

sekarang mari kita coba

#### Input Data

<img width="508" alt="input 2" src="https://user-images.githubusercontent.com/62320260/84571077-5f71bb00-adbb-11ea-8225-2b14e5eef95c.PNG">

#### Output Data

<img width="533" alt="output 2" src="https://user-images.githubusercontent.com/62320260/84571132-99db5800-adbb-11ea-845a-db5da4be96f1.PNG">

### Tentang Penulis
> Wiki ini ditulis oleh Gallang Sadewa, beberapa langkah yang disertai dengan screenshot ada yang sedikit berbeda karena ada penyesuaian agar tidak terjadi error

> Made with love by [@gallangsdw](https://www.instagram.com/gallangsdw/)

