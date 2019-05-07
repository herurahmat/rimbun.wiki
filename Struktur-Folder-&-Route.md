Karena Rimbun Codeigniter Starter menggunakan library HMVC, maka semua aplikasi yang anda buat ada pada folder **app**

Struktur Folder
---

app<br/>
- config<br/>
-- views<br/>
---- dashboard<br/>
------ dashboard user (dashboard untuk user)<br/>
---- navigation<br/>
------ navigasi user<br/>
- core (small framework Rimbun. Rekomendasi jangan diedit)<br/>
- plugins (plugins folder. Rekomendasi jangan diedit)<br/>
application (application codeigniter)<br/>
assets<br/>
- cdn<br/>
- themes<br/>
- uploads<br/>
system (system codeigniter)<br/>
.htaccess<br/>
index.php<br/>


Route
---------

Jika anda membuat Controller Homepage pada folder home, maka buat folder berikut
app<br/>
- home<br/>
-- controllers<br/>
---- Homepage.php<br/>
url base_url/home/homepage

Atau anda juga bisa membuat subfoldernya
app
- home<br/>
-- controllers<br/>
--- utama<br/>
----- Homepage.php<br/>
url base_url/home/utama/homepage

Untuk menjadikan homepage halaman pertama sekali diakses, ubah route pada folder application/config/routes.php<br/>
$route['default_controller'] = 'home/homepage'; atau<br/>
$route['default_controller'] = 'home/utama/homepage';