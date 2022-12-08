Satu pertanyaan yang ada di benak saya saat menggunakan laravel livewire adalah bagaimana caranya memunculkan modal pada komponen livewire?

Livewire sendiri merupakan framework fullstack yang dapat membangun web yang bersifat robust tanpa membangun desain arsitektur perangkat lunak yang rumit.
Dengan livewire, seorang developer dapat membangun web yang responsive dimana jika user melakukan perubahan, perubahan itu dapat langsung terlihat tanpa perlu melakukan refresh page (alias robust). Dan hal itu dapat dilakukan tanpa membuat javascript yang berbelit dan membuat class yang banyak.

Tetapi terkadang dalam membangun menggunakan livewire ada kendala yang ditemui, seperti bagaimana cara membuat ui dasar seperti modal bootstrap bekerja pada livewire sesuai yang kita inginkan. Kendala muncul karena pada dasarnya livewire tidak bekerja seperti javascript konvensional seperti jquery atau popper.js sehingga livewire tidak bisa men-trigger modal bootstrap dengan perintah yang telah disediakan. Diperlukan script tambahan untuk mentrigger modal bootstrap dan passing data ke komponen livewire (jika passing data diperlukan)


Dalam aplikasi ini, sudah saya siapkan komponen helper yang mempermudah men-trigger modal pada bootstrap, dapat dilihat di :
**_resources/views/helper/script-modal.blade.php_**

Berisi script berikut : 
`<script>
    function modal(modalId,data = null, eventName = modalId)
    {
        Livewire.emit(eventName,data)
        $('#'+modalId).modal('show')
    }
</script>`

Dasar pembuatan modal bootstrap dengan livewire memerlukan 3 aspek berikut:
1. script pada komponen helper (untuk trigger modal dan meneruskan data ke modal)
2. komponen livewire yang akan menjadi modal, biasanya terdiri dari: file komponen (php) dan file view (blade.php)
3. button/link yang memanggil modal


cara penerapan (anggap komponen livewire yang akan menjadi modal telah dibuat):

1. sisipkan file script pada layout atau halaman yang akan memakai modal <br>
![image](https://user-images.githubusercontent.com/61036029/206351649-d650f6e2-1e2b-490d-8fd2-b78c66f24b4d.png)

2. pada file view komponen livewire, buat modal seperti biasa, lalu tambahkan `wire:ignore.self` pada `<div>` dengan class modal <br>
![image](https://user-images.githubusercontent.com/61036029/206352041-ed97dc4d-fbb3-46b3-bdb3-268f166655ea.png)

3. pada file php komponen livewire, buat event listener dan function yang merespon <br>
![image](https://user-images.githubusercontent.com/61036029/206352368-8b869fd6-ce86-400b-81c0-e1a426559efa.png)

4. terakhir, pada tombol atau link yang memanggil modal, panggil function modal pada bagian onclick dimana parameter pertama id modal, parameter kedua opsional yaitu data yang akan digunakan, dan parameter ketiga opsional yaitu nama dari event listener di file php <br>
![image](https://user-images.githubusercontent.com/61036029/206352727-8497b06f-830b-4d0e-a61a-08c2f51ff14b.png)


<br><br><br>
sekedar info, jika ingin memanggil modal bootstrap livewire berdasarkan id modal, pastikan ditulis langsung tanpa spasi dan huruf besar contoh `id = "contohmodalid"`, sebab jika ditulis dengan camel case (`id = "contohModalId"`) atau kebab case (`id = "contoh-modal-id"`) akan menyebabkan komponen tidak responsif. usahakan menggunakan `id = "contohmodalid"` jika ingin memanggil modal berdasarkan id nya.




