Masuk login ke super admin
Lalu Tambahkan Roles, contoh role1 dan role2

Contoh 2 role untuk 1 halaman tapi beda fungsi
```php
<?php
defined('BASEPATH') OR exit('No direct script access allowed');
class MyController extends H_Controller
{
	private $mod_url='';
	private $prefix_folder='folder/folderku/';
	private $up;
    function __construct()
    {
        parent::__construct();
        rb_user_check_access(array('role1','role2')); //Tambahkan di sini role nya
        $this->load->library('form_validation');
	$this->form_validation->CI =& $this;
	$this->mod_url=base_url().$this->prefix_folder;
   }

   function add()
   {
      if(rb_user_role()!='role1') //Jika akses bukan role1 maka kembali ke index
      {
         redirect($this->mod_url);
      }
   }
```