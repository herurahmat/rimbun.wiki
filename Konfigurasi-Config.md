Secara defaultnya anda hanya mengubah base_url saja. Saya sengaja tidak membuat base_url secara dinamis karena perbedaan antar konfigurasi server. Berikut contohnya websiteku:
```php
$file_vendor=FCPATH.DS.'vendor/autoload.php';
$config['base_url'] = 'http://websiteku.com';

/* SYSTEM CONFIG */
$config['modules_locations'] = array(APPPATH.'../'.RIMBUN_FOLDER.'/' => '../../'.RIMBUN_FOLDER.'/',);
$config['enable_hooks'] = FALSE;
$config['encryption_key'] = '';
$config['sess_cookie_name'] = 'rimbun';
if(file_exists($file_vendor) && is_file($file_vendor))
{
	$config['composer_autoload'] = $file_vendor;
}else{
	$config['composer_autoload'] = FALSE;
}
```

Anda juga dapat mengubah encryption_key dan sess_cookie_name sesuai kebutuhan anda