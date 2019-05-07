Karena Rimbun Codeigniter Starter menggunakan library HMVC, maka semua aplikasi yang anda buat ada pada folder **app**

app
- config
-- views
---- dashboard
------ dashboard user (dashboard untuk user)
---- navigation
------ navigasi user
- core (small framework Rimbun. Rekomendasi jangan diedit)
- plugins (plugins folder. Rekomendasi jangan diedit)
application (application codeigniter)
assets
- cdn
- themes
- uploads
system (system codeigniter)
.htaccess
index.php


Route
---------

Jika anda membuat Controller Homepage pada folder home, maka buat folder berikut
app
- home
-- controllers
---- Homepage.php
url base_url/home/homepage

Atau anda juga bisa membuat subfoldernya
app
- home
-- controllers
--- utama
----- Homepage.php
url base_url/home/utama/homepage

Untuk menjadikan homepage halaman pertama sekali diakses, ubah route pada folder application/config/routes.php
$route['default_controller'] = 'home/homepage'; atau
$route['default_controller'] = 'home/utama/homepage';