Untuk menghindari kerumitan antar kolaborator dan menghindari kebingungan saat pemanggilan, pastikan untuk menamai file sesuai dengan aturan berikut.

Perlu diingat, livewire menggunakan camel case untuk nama file komponennya dan menggunakan kebab case untuk nama file tampilannya (file view).<br>
File komponen livewire akan muncul di _**app\Http\Livewire**_ ketika di generate dengan perintah `php artisan make:livewire` dan file view livewire akan muncul di **_resources\view\livewire_**. Pastikan untuk memindahkan file-file tersebut ke folder yang sudah diatur untuk menghindari kebingungan antar kontributor. Ketika kita memindahkan file komponen, selalu ingat untuk merubah namespace dari file tersebut sesuai dengan path tempat file tersebut berada.

Ketika hendak membuat komponen livewire melalui perintah `php artisan make:livewire`, harap gunakan aturan nama untuk file komponen.<br>
Contohnya : `php artisan make:livewire ContohKomponenLivewire`

sebagai pengingat :<br>
* contoh camel case : `contohNamaFile`
* contoh kebab case : `contoh-nama-file`



## Tabel
aturan : `Tabel[nama tabel]`<br>
contoh : 
* untuk file komponen : `TabelContoh`
* untuk file view : `tabel-contoh`

## Kolom
Terkadang kita perlu membuat file view untuk tampilan yang akan disisipkan ke dalam datatable livewire sebagai kolom. Biasanya hanya dibutuhkan file view nya saja dan file komponen tidak digunakan sehingga tidak perlu dibuat menggunakan perintah `php artisan make:livewire`. Tetapi tidak menutup kemungkinan bahwa file komponen suatu saat akan digunakan sebagai kolom.<br>
aturan : 
* jika kolom ini dapat digunakan oleh banyak tabel : `Kolom[nama kolom]`
* jika kolom ini hanya digunakan oleh satu tabel : `Kolom[nama kolom]Tabel[nama tabel tempat kolom ini ditempati]`
<br><br>contoh untuk file view nya :
*  `kolom-contoh-example`
*  `kolom-contoh-tabel-contoh-example`

## Modal
Modal dapat juga dipanggil oleh form atau kolom sebagai fungsi tambahan. Akan tetapi kebanyakan modal bersifat standalone artinya tidak membantu komponen lain. Aturan dibawah berlaku jika modal dibuat sebagai file terpisah dari suatu halaman, artinya untuk modal yang dibuat sebagai file view. Pastikan aturan ini juga berlaku untuk id modal tersebut dan pastikan juga id modal tersebut diisi karena akan membantu pemanggilan modal tersebut.<br>
aturan : 
* standalone : `Modal[nama modal]`
* membantu tabel : `ModalTabel[tabel yang dibantu]`
* membantu kolom : `ModalKolom[kolom yang dibantu]Tabel[asal kolom]`
<br><br>contoh :
* file komponen : 
* * standalone : `ModalContohExample`
* * membantu tabel : `ModalTabelContohExample`
* * membantu kolom : `ModalKolomContohTabelContohExample`
* file view :
* * standalone : `modal-contoh-example`
* * membantu tabel : `modal-tabel-contoh-example`
* * membantu kolom : `modal-kolom-contoh-tabel-contoh-example`

### afterwords

Ya, penamaan memang rumit dan panjang. Itu semua guna mengakomodir penamaan otomatis dari livewire.<br>
Sebelumnya saya telah mencoba menggunakan _ (underscore) untuk memisahkan suku kata, tetapi livewire tetap menambahkan - (hypen) walau sebelumnya ada _.<br>
Sebagai contoh :<br>
Saya memiliki modal yang membantu kolom example pada tabel contoh, mulanya saya ingin menjadikan : <br>
file komponen : `Modal_KolomExample_TabelContoh`<br>
file view : `modal_kolom-example_tabel-contoh`<br><br>

penamaan otomatis livewire membuat nama file view menjadi berikut saat pemanggilan :
`modal_-kolom-example_-tabel-contoh`<br>
hal tersebut dapat memperumit dan sedikit membuat bingung, terlebih lagi tidak _elegan_ menurut saya. Sehingga aturan nama yang sekarang yang saya terapkan.