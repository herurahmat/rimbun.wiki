```php
<?php
defined('BASEPATH') OR exit('No direct script access allowed');

/*
Folder ASSETS yang berisikan system assets.
Default base_url/assets
*/
$config['rimbun']['assets']=NULL;

/*
Folder CDN yang file vendor js,css,font,dll.
Default base_url/assets/cdn
*/
$config['rimbun']['cdn_url']=NULL;

/*
Konfigurasi jenis kode upload
Default NULL
use
- NULL (system)
- external
- script
*/
$config['rimbun']['upload_script']=NULL;

/*
Lokasi Path Upload
1. NULL (System)
Example : asset_path/uploads/
2. External
Example : ../assets/uploads/
3. Script (Script Path)
Example : APPPATH.'libraries/upload_script'
*/
$config['rimbun']['upload_path']='';

/*
Lokasi URL Upload
1. NULL (System)
base_url/asset_url/uploads
2. External
Example : http://another_url/assets/uploads/
3. Script
Example : http://another_server/
*/
$config['rimbun']['upload_url']='';

/*
Thumbnail Size
Default array(600,400,200,64)
*/
$config['rimbun']['thumb_size']='';


/*
Documentation
*/
$config['rimbun']['documentation']='';

/*
DEFAULT AVATAR & LOGO
*/
$config['default_avatar']="(tidak saya tampilkan karena kepanjangan)";
```

