Membuat model sama dengan format codeigniter biasanya. Di sini saya akan mencontohkan sebuah model yang menggunakan ORM Database dari Rimbun

```php
<?php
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
	
	function kategori_info($ID,$output="ID")
	{
		$s=array(
		'ID'=>$ID
		);
		$item=$this->pr->get_row('kategori',$s,$output); //Ambil satu data field. get_row
		return $item;
	}

        function kategori_add($nama,$tarif)
	{
		$d=array(
			'nama'=>$nama,
			'tarif'=>$tarif
		);
		if($this->pr->add_row('kategori',$d)==TRUE) //Tambah Data. add_row
		{
			return true;
		}else{
			return false;
		}
	}
	
	function kategori_edit($kategoriID,$nama,$tarif)
	{
		$s=array('ID'=>$kategoriID);
		$d=array(
			'nama'=>$nama,
			'tarif'=>$tarif
		);
		if($this->pr->edit_row('kategori',$d,$s)==TRUE) //Edit data. edit_row
		{
			return true;
		}else{
			return false;
		}
	}
	
	function kategori_delete($kategoriID)
	{
		$s=array('ID'=>$kategoriID);
		if($this->pr->delete_row('kategori',$s)==TRUE) //Delete Data. delete_row
		{
			return true;
		}else{
			return false;
		}
	}
```

Untuk referensi ORM Database. Silahkan menuju ke