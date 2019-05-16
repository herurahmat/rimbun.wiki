![](https://github.com/herurahmat/rimbun/blob/master/screenshot/datepicker_helper.png)


Pertama tambahkan CDN Jquery UI
```php
<?php
echo cdn_jqueryui();
?>
```

Lalu gunakan kode di bawah ini untuk membuat sebuah datepicker
```php
<?=rb_component_datepicker();?>
//atau
<?php
echo rb_component_datepicker();
?>
```

Parameter : 
* $name = Nama Element (default tanggal)* 
* $placeholder = Deskripsi Element (default Tanggal)* 
* $isRequired = Dapat diisi atau tidak (default TRUE)* 
* $DefaultValue = Isi element (default tanggal sekarang)* 
* $CustomClass = Dapat menambahkan Class Custom. (Default NULL)* 
```php
///contoh 
array('data-title'=>'bla-bla')
//output class="form-control tanggal bla-bla"
```
* $CustomID = ID yang beda. (Default tanggal)* 