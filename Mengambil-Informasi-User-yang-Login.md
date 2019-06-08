Untuk mengambil data user yang login, anda dapat menggunakan helper berikut : (referensi app/core/helpers/rb_user.php) <br/>

<b>Check Login, Jika tidak login langsung hapus session dan kembali ke halaman login</b><br/>
```php
rb_user_check_login();
```

<b>Check Login tanpa hapus sesssion</b><br/>
```php
user_has_login_exists(); //return true/false
```

<b>Informasi User (token,role_id,username,pass hash,email,full name,nick name, avatar, status)</b><br/>
```php
rb_user_check_login('full_name');
```

<b>Informasi Akses User</b><br/>
```php
rb_user_role();
```

<b>Log Out</b><br/>
```php
rb_user_logout(); //atau
rb_user_logout(base_url().'frontend'); //direct ke halaman frontend
```

<b>Check Access (biasanya untuk cek akses controller)</b><br/>
```php
rb_user_check_access(array('admin','bos'));
//Jika tidak ada yg sama, langsung logout
```

<b>Avatar User</b><br/>
```php
$ava=rb_user_avatar(200); //(600,200,64)
echo '<img src="'.$ava.'"/>';
```