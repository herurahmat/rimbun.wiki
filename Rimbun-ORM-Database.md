Referensi Database ORM
Hal pertama yang harus dilakukan untuk menggunakan ORM Database adalah : 
```php
use Rimbun\Common; //Gunakan Use Rimbun\Common. Libraries core\libraries\Common
private $variable; //Buat sebuah variable
$this->variable=new \Rimbun\Common\Database(); //Definisikan $variable sebagai Database Library
```

### get_data
mengambil data dari table
function 
```php
get_data($table,$where=array(),$order=NULL,$group=NULL,$limit=NULL,$start=NULL)
//return array stdclass
```
Contoh penggunaan
```php
?php
defined('BASEPATH') OR exit('No direct script access allowed');
use Rimbun\Common; //Gunakan Use Rimbun\Common. Libraries core\libraries\Common
class Perangkat_model extends CI_Model
{
	private $pr;
	function __construct()
	{
		$this->pr=new \Rimbun\Common\Database();
                //Definisikan variable class pr sebagai Database. Libraries core\libraries\Common\Database
	}
	
	function kategori_data($where=array(),$order="nama ASC")
	{
		$d=$this->pr->get_data('kategori',$where,$order); //Ambil Data. get_data
		return $d;
	}
}
```


### Menampilkan data jika array variable sudah didefenisikan pada controller,model atau view
```php
//jika dari view mengambil function dari model
//$data=$this->mymodel->ambil_data();
if(isset($data)) //Gunakan isset untuk cek data kosong
{
  foreach($data as $row)
  {
    echo $row->nama;
  }
}
```
### Tambah Data
function
```php
add_row($table,$data)
//return true/false
```
Contoh penggunaan
```php
$data=array(
  'nama'=>$nama,
  'alamat'=>$alamat
  'telepon'=>$telepon
);
$this->mydb->add_row('namatable',$data);
```

### Edit Data
function
```php
edit_row($table,$data,$where)
//return true/false
```
Contoh penggunaan
```php
$search=array(
  'ID'=>1
);
$data=array(
  'nama'=>$nama,
  'alamat'=>$alamat
  'telepon'=>$telepon
);
$this->mydb->edit_row('namatable',$data,$search);
```

### Hapus Data
function
```php
delete_row($table,$where)
//return true/false
```
Contoh penggunaan
```php
$search=array(
  'ID'=>1
);
$this->mydb->delete_row('namatable',$search);
```

### Cek Data Ada
function
```php
is_bof($table,$where)
//return true/false
```
Contoh penggunaan
```php
$search=array(
  'username'=>'admin'
);
$this->mydb->is_bof('namatable',$search);
```

Untuk referensi lainnya. Silahkan dilihat pada core/libraries/Common/Database.php