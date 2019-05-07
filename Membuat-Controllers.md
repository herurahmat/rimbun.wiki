Format untuk Controller sebagai berikut : 
```php
<?php
defined('BASEPATH') OR exit('No direct script access allowed');
class Tes extends H_Controller //H_Controller controller dari Rimbun
{
    private $mod_url='';
    private $prefix_folder='aplikasiku/halo/'; //defenisikan folder app/aplikasiku/controller/Halo.php
    function __construct()
    {
        parent::__construct();
	$this->mod_url=base_url().$this->prefix_folder; //definisikan urlnya
    }
    
    function index()
    {
    	$d['url']=$this->mod_url; //buat variable array url untuk digunakan pada form
    	page_render('Judul Halaman',$this->prefix_folder.'k_view',$d);
        //Parameter page_render adalah Judul Halaman , folder view, data jika ada
    }
}
```

Contoh untuk controller Halo.php (ingat huruf pertama hurup kapital) adalah : 

```php
<?php
defined('BASEPATH') OR exit('No direct script access allowed');
class Halo extends H_Controller //H_Controller controller dari Rimbun
{
    private $mod_url='';
    private $prefix_folder='aplikasiku/halo/'; //defenisikan folder app/aplikasiku/controller/Halo.php
    function __construct()
    {
        parent::__construct();
        rb_user_check_access(array('admin')); //Role User. Dijelaskan pada dashboard super administrator
        $this->load->library('form_validation'); //wajib jika ada form
	$this->form_validation->CI =& $this; //wajib jika ada form
	$this->mod_url=base_url().$this->prefix_folder; //definisikan urlnya
	$this->load->model('mymodel'); //load jika ada model
    }
    
    function index()
    {
    	$d['url']=$this->mod_url; //buat variable array url untuk digunakan pada form
    	$d['data']=$this->my_model->ambil_data(); //buat variable array untuk menampilkan data
    	page_render('Halaman Halo',$this->prefix_folder.'k_view',$d);
        //Parameter page_render adalah Judul Halaman , folder view, data jika ada
    }

    function add()
    {
        //Untuk validation form sama seperti biasa
	$this->form_validation->set_rules('nama','Nama','required');
	if($this->form_validation->run()==TRUE)
	{
	     $nama=$this->input->post('nama',TRUE);
	     if($this->mymodel->tambahkan($nama)==TRUE)
	     {
		rb_message_header_set(TRUE,'Kategori Perangkat','Berhasil menambahkan kategori perangkat');
                //Menampilkan pesan disaat proses berhasil
                //parameter rb_message_header_set adalah TRUE/FALSE , Judul, Pesan
	     }else{
		rb_message_header_set(FALSE,'Kategori Perangkat','Gagal menambahkan kategori perangkat');
	     }
	     redirect($this->mod_url);
             //Cukup panggil $this->mod_url atau base_url.'halaman'
	}else{
	     redirect($this->mod_url);
	}
    }

```