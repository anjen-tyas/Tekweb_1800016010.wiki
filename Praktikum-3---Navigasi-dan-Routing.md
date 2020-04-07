Routing adalah salah satu fitur angular dimana routing ini biasanya digunakan untuk menavigasi sebuah web. Langkah-langkah untuk menavigasi sebuah web adalah sebagai berikut :
1. Langkah pertama membuat halaman yang akan di navigasi, disini saya mengubah tampilan halaman_utama.html yang telah saya buat minggu kemarin, Saya menambahkan home, kelas-teori, dan praktikum kedalam halaman_utama:
![8](https://user-images.githubusercontent.com/62319995/77926775-b4c82100-72d0-11ea-9c49-e8ed8de0dea8.JPG)


2. Membuat folder Pages yang berisi folder home, kelas-teori, dan praktikum dengan menggunakan git bash dengan command **ng generate component pages/[nama folder]** seperti di bawah ini :
![2](https://user-images.githubusercontent.com/62319995/77926921-e93bdd00-72d0-11ea-9fa7-57ca669ed124.JPG)

3. Setelah membuat folder-folder tersebut, maka folder tersebut akan muncul ke dalam folder app dengan file-file component yang otomatis ada di dalam masing-masing folder
![3](https://user-images.githubusercontent.com/62319995/77926954-f35ddb80-72d0-11ea-986b-d811360ed450.JPG)
![4](https://user-images.githubusercontent.com/62319995/77926950-f22cae80-72d0-11ea-97ea-d2893dfc5562.JPG)

4. Merouting folder-folder tersebut di dalam file app-routing.module.ts seperti di bawah ini
![routing](https://user-images.githubusercontent.com/62319995/77927122-24d6a700-72d1-11ea-85c3-43180eb85195.JPG)

5. Mengeneralkan routingan yang telah dibuat di dalam file app.module.ts
![7](https://user-images.githubusercontent.com/62319995/77927167-3324c300-72d1-11ea-968a-8878ada0ee4f.JPG)

6. Setelah itu, jangan lupa menambahkan link (herf atau routerLink) pada file halaman_utama.html

7. Hasilnya akan localhost:4200 akan menjadi seperti ini :
![9](https://user-images.githubusercontent.com/62319995/77927295-49cb1a00-72d1-11ea-9c9f-0f63c8d79f97.JPG)
![10](https://user-images.githubusercontent.com/62319995/77927273-46d02980-72d1-11ea-84a2-b4566fa58f17.JPG)

8. Bila telah berhasil maka push ke dalam github dengan cara yang sama seperti minggu kemarin
![12](https://user-images.githubusercontent.com/62319995/77927366-59e2f980-72d1-11ea-9709-de25020d0f40.JPG)
![13](https://user-images.githubusercontent.com/62319995/77927357-56e80900-72d1-11ea-81af-b8b8ec5b1924.JPG)
![14](https://user-images.githubusercontent.com/62319995/77927363-594a6300-72d1-11ea-85c7-70935cdcea18.JPG)

9. Jika telah berhasil di push, maka folder-folder baru akan berada di dalam repository.
![11](https://user-images.githubusercontent.com/62319995/77927287-49328380-72d1-11ea-856c-ae610f45412c.JPG)