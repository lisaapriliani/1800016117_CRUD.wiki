Setelah sebelumnya kita membuat form login dengan CI 4, lalu akan kita modifikasi menjadi halaman yang dapat memuat CRUD(Create, Read, Update, Delete). Kita akan membuat satu database baru. Untuk tampilan dari halaman user akan memuat tombol untuk tambah data, edit, delete, dan logout, kemudian apabila tombol delete di klik akan menampilkan dialog konfirmasi sebelum data dihapus.

kita buat database sebagai berikut :

![bikin database](https://user-images.githubusercontent.com/62320758/87626399-6f801000-c756-11ea-8f35-f4be046a14ff.PNG)


1. Membuat file M_update.php dalam Models

   ![M_update](https://user-images.githubusercontent.com/62320758/87626696-31372080-c757-11ea-854f-b34699636e91.PNG)

2. Lalu buat fungsi saveUser untuk menyimpan data yang telah diedit, deleteUser untuk menghapus data, updateUser untuk menambahkan data

   ![mupdate1](https://user-images.githubusercontent.com/62320758/87626959-d2be7200-c757-11ea-8e89-04d1b06de524.PNG)
   ![mupdate2](https://user-images.githubusercontent.com/62320758/87626916-bb7f8480-c757-11ea-939c-38aa56346c2b.PNG)

3. Selanjutnya Membuat controller user di User.php, kemudian tambahkan kode berikut ini

   