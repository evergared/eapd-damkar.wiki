catatan : <br>
Ya, penamaan memang rumit dan panjang. Itu semua guna mengakomodir penamaan otomatis dari livewire.<br>
Sebelumnya saya telah mencoba menggunakan _ (underscore) untuk memisahkan suku kata, tetapi livewire tetap menambahkan - (hypen) walau sebelumnya ada _.<br>
Sebagai contoh :<br>
Saya memiliki modal yang membantu kolom example pada tabel contoh, mulanya saya ingin menjadikan : <br>
file komponen : `Modal_KolomExample_TabelContoh`<br>
file view : `modal_kolom-example_tabel-contoh`<br><br>

penamaan otomatis livewire membuat nama file view menjadi berikut saat pemanggilan :
`modal_-kolom-example_-tabel-contoh`<br>
hal tersebut dapat memperumit dan sedikit membuat bingung, terlebih lagi tidak _elegan_ menurut saya. Sehingga aturan nama yang sekarang yang saya terapkan.