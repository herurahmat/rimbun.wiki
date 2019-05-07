Anda juga bisa menggunakan library upload dari Rimbun. Libraries core\libraries\Common\SuperUpload
Hal yang harus diperhatikan adalah
```php
use Rimbun\Common; //Gunakan Use Rimbun\Common. Libraries core\libraries\Common
private $variable; //Buat sebuah variable
$this->variable=new \Rimbun\Common\SuperUpload(); //Definisikan $variable sebagai Upload Library
```

Contoh penggunaan : 
```php
$config=array(
   'field_name'=>'bukti', //nama field dari input file <input type="file" name="bukti"/>
   'allow_type'=>'jpg|png', //definisikan ekstensi file yang diupload
   'max_size'=>2048, //Dalam hitungan byte (x1024)
   'thumb_create'=>true, //Jangan gunakan ini jika upload file yang bukan gambar
   'file_name'=>'namafile'
);
if($this->variable->image_upload()==TRUE)
{
echo 'OKE'
}else{
echo 'Gagal'
}

Jika tidak mengupload gambar
if($this->variable->file_upload()==TRUE)
{
echo 'OKE';
}else{
echo 'Gagal';
}
```