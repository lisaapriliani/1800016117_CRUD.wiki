Setelah sebelumnya kita membuat form login dengan CI 4, lalu akan kita modifikasi menjadi halaman yang dapat memuat CRUD(Create, Read, Update, Delete). Kita akan membuat satu database baru. Untuk tampilan dari halaman user akan memuat tombol untuk tambah data, edit, delete, dan logout, kemudian apabila tombol delete di klik akan menampilkan dialog konfirmasi sebelum data dihapus.

kita buat database sebagai berikut :

![tabel_data](https://user-images.githubusercontent.com/62320758/87789775-c591a800-c869-11ea-9e34-6ebca11ace2a.PNG)



1. Membuat file M_update.php dalam Models

   ![M_update](https://user-images.githubusercontent.com/62320758/87626696-31372080-c757-11ea-854f-b34699636e91.PNG)

2. Lalu buat fungsi saveUser untuk menyimpan data yang telah diedit, deleteUser untuk menghapus data, updateUser untuk menambahkan data

   ![mupdate1](https://user-images.githubusercontent.com/62320758/87626959-d2be7200-c757-11ea-8e89-04d1b06de524.PNG)
   ![mupdate2](https://user-images.githubusercontent.com/62320758/87626916-bb7f8480-c757-11ea-939c-38aa56346c2b.PNG)

3. Selanjutnya Membuat controller user di User.php, kemudian tambahkan kode berikut ini
   ![user php tambah](https://user-images.githubusercontent.com/62320758/87790025-202b0400-c86a-11ea-83fa-a00163b5ecd7.PNG)
   ![user php edit](https://user-images.githubusercontent.com/62320758/87790160-51a3cf80-c86a-11ea-9106-89080bbb807e.PNG)
   ![use php](https://user-images.githubusercontent.com/62320758/87790193-5ff1eb80-c86a-11ea-8234-082ae5f21c5d.PNG)

4. Modifikasi file user_dashboard, dan tambahkan alert untuk peringatan sebelum data dihapus

   ![dashboar](https://user-images.githubusercontent.com/62320758/87790590-fcb48900-c86a-11ea-94d6-f0c61370dddf.PNG)

   ![dash2](https://user-images.githubusercontent.com/62320758/87790831-6c2a7880-c86b-11ea-97d4-58afa9eaee0b.PNG)

   ![dash3](https://user-images.githubusercontent.com/62320758/87790846-70569600-c86b-11ea-8769-ce180278f3ec.PNG)

   ![dash4](https://user-images.githubusercontent.com/62320758/87790820-67fe5b00-c86b-11ea-99ad-177b7714299d.PNG)


5. Lalu buat halaman tambah.php dalam folder Views untuk menampilkan halaman tambah data 

   ![tambah1](https://user-images.githubusercontent.com/62320758/87791282-3639c400-c86c-11ea-8811-93e491ef08a2.PNG)

   ![tambah2](https://user-images.githubusercontent.com/62320758/87791334-4782d080-c86c-11ea-9e11-1a608809bf0e.PNG)

6. Selanjutnya buat halaman editdata.php dalam folder Views untuk menampilkan halaman edit data, untuk template nya dapat menggunakan boostrap agar lebih 
   mudah

   ![editdata1](https://user-images.githubusercontent.com/62320758/87791603-c0822800-c86c-11ea-9245-be0dbb13bb06.PNG)

   ![editdata2](https://user-images.githubusercontent.com/62320758/87791598-be1fce00-c86c-11ea-8c4f-427433ca914a.PNG)

7. Setelah itu serve seperti biasa lalu panggil di http://localhost:8080/login

   ![hosting](https://user-images.githubusercontent.com/62320758/87791971-60d84c80-c86d-11ea-9a8b-3165f0d77cc2.PNG)

   ![views](https://user-images.githubusercontent.com/62320758/87792141-aac13280-c86d-11ea-8aa4-4fffd000f85c.PNG)

8. Halaman Tambah Data

   ![tambahdata](https://user-images.githubusercontent.com/62320758/87792677-6f733380-c86e-11ea-87f0-7f25464758ce.PNG)

   ![tambahdata2](https://user-images.githubusercontent.com/62320758/87792672-6e420680-c86e-11ea-80a8-32188f00e637.PNG)

   ![tambahdata3](https://user-images.githubusercontent.com/62320758/87792576-45ba0c80-c86e-11ea-9ad1-e08d4cc00fb4.PNG)

9. Halaman Edit data

   ![editz](https://user-images.githubusercontent.com/62320758/87792629-5b2f3680-c86e-11ea-9ab4-ab6c6aa0bf4f.PNG)

   **Halaman Setelah Diedit **

    ![edit after](https://user-images.githubusercontent.com/62320758/87792993-d8f34200-c86e-11ea-83f2-dac384499aeb.PNG)


10. Alert hapus data

    ![alert](https://user-images.githubusercontent.com/62320758/87793026-e3add700-c86e-11ea-91b1-2d596e464f74.PNG)

    Halaman setelah dihapus 

    ![hapusssssss](https://user-images.githubusercontent.com/62320758/87793797-f07efa80-c86f-11ea-8a49-24348d2e556e.PNG)

Sekian. semoga bermanfaat


