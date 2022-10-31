Note untuk menjalankan pertama kali

Untuk copy/clone :
Jalankan perintah di gitbash
_**git clone http://github.com/evergared/eapd-damkar**_

Pastikan:
- php 8+
- node.js 16+
- composer terinstal

buka terminal di vs code dan jalankan:
_**npm install**_ lalu jalankan 
_**npm run dev**_

jika error 
_**../vendor/autoload.php not found**_,
lakukan update composer dengan perintah
_**composer update --no-scripts**_
dan jalankan di terminal vs code


database migration lengkap dengan seeder nya telah disiapkan untuk tes aplikasi ini dengan data dummy,
cara menggunakannya, jalankan di terminal : 

_**php artisan migrate --seed**_

artisan akan membuat database sesuai dengan nama yang telah diatur di file _**.env**_ dan mengisinya dengan data dummy.

