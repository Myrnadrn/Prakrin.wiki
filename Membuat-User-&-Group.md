1.	Membuat user baru dengan menggunakan perintah **useradd.**

        Contoh: useradd myrnaaa

       ![](https://1.bp.blogspot.com/-MRLQmfY50Ao/X6OU4ubzA_I/AAAAAAAAqWk/tBxrgA0zP6oHkFZisFMLxbuiJrzLpAt9ACLcBGAsYHQ/s352/Screenshot_22.png)

2.	Lalu membuat group baru dengan perintah **groupadd.**

        Contoh: groupadd direktur_kerjasama

3.	Untuk membuat folder / directory, masukkan perintah **mkdir.**

        Contoh: mkdir manajer_kerjasama_umum
 
4.	Setelah itu, daftarkan folder tersebut sebagai home direktori dari user yang telah dibuat dengan perintah **usermod -a nama user -d nama folder -G nama group.**

        Contoh: usermod -a myrnaaa -d mkdir manajer_kerjasama_umum -G direktur_kerjasama
 
5.	Terakhir, untuk melihat daftar group dan user nya gunakan perintah **cat /etc/group**

        Contoh: cat /etc/group

 

