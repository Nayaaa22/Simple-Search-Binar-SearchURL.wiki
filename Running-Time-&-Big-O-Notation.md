# Big O Notation
Big o notasi menjelaskan suatu fungsi yang diindentifikasi berdasarkan pertumbuhan datanya. Fungsi atau algoritma yang berbeda tetapi tingkat pertumbuhannya sama dapat dilambangkan dengan big o notasi yang sama.

Berikut adalah cheat sheet dari bebarapa operasi umum pada struktur data dalam bahasa pemograman.
![image](https://github.com/Nayaaa22/Simple-Search-Binar-SearchURL/assets/162443254/1934c15e-7d04-4c43-b405-6244ab4f274c)

Dengan membaca tabel di atas dan membandingkan dengan grafik dari big o notasi kita dapat mengetahui algoritma yang kita buat baik atau buruk.

Sebagau cotoh, konsep arrray memiliki notasi O(1) untuk cara mengkases data dan O(n) untuk proses input data. Dari kedua grafik tersebut kita mendapatkan informasi bahwa konsep array ini memiliki performance terbaik untuk cara akses dan tidak terpengaruh terhadap banyaknya data. Adapun untuk proses insert data dia akan meningkat secara aritmetik dan prosesnya masih di bilang sangat bangus.

Berikut data cheat sheet untuk teknik melakukan sorting dan nilai big o notasinya.
![image](https://github.com/Nayaaa22/Simple-Search-Binar-SearchURL/assets/162443254/3556557e-8381-4115-8c79-55b57192e213)

## Cara Membaca dan Memahami Big O
Dari tabel di atas dan penjelasan tingkat kompleksitas konsep array kita mendapatkan informasi bahwa tingkat kompleksitas ini terbagi dalam dua kelompok besar. Kompleksitas dalam waktu dalam artian semakin komplek maka lamanya pemrosesan semakin bertambah. Selanjutnya adalah kompleksitas dalam ruang, semakin kompleks maka raung yang digunakan dalam hal ini resource penyimpanan khususnya memory akan semakin besar.

### Berikut beberapa contoh unutk membaca notasi big o dan penjelasannya.

1. O(log n) berarti tingkat kompleksitas akan berbanding lurus dengan log dari banyaknya jumlah data. Apabila ada algoritma dengan komplesitas ini maka algoritma yang digunakan sangat bagus.
1. O(1) berarti tingkat kompleksitas akan bersifat konstan berapun jumlah data yang di proses. Ini adalah nilai unutk algoritma yang paling bagus.
1. O(n) berarti tingkat kompleksitas akan berbanding lurus dengan banyaknya data. Sering disebut dengan tingkat kompleksitas linear atau aritmatika.
1. O(n+2) atau O(2n+5) sama dengan tingkat kompleksitas O(n). Jadi konstanta tidak dimasukan dalam penghitungan tingkat kompleksitas.
### Kegunaan Pemahaman Big O

Muncul sebuah pertanyaan apakah pengetahuan big o notasi ini berguna pada kehidupa sehari-hari programmer atau hanya berguna ketika akan mengikuti test penerimaan kerja? Jawabannya adalah ya untuk kedua kondisi tersebut.

Pada penggunaan sehari-hari pengetahaun big o notasi ini akan sangat berguna dalam meningkatkan kwalitas serta performance dari algoritma-algoritma yang kita buat. Kita sebagai programmer dapat mengetahui apakah code kita akan berjalan sangat lambat ketika jumlah data yang terlibat meningkat? Atau seberapa parah kodenya ketika data yang kita proses membengkak sampai jutaan data misalnya.

## Contoh Notasi Big-O
1. O(1) — Constant Time
Constant Time artinya banyaknya input yang diberikan kepada sebuah algoritma, tidak akan mempengaruhi waktu proses (runtime) dari algoritma tersebut.

2. O(log n) — Logarithmic Time
 Logarithmic Time artinya ketika kita memberikan input sebesar n terhadap sebuah fungsi, jumlah tahapan yang dilakukan oleh fungsi tersebut berkurang berdasarkan suatu faktor.

3. O(n) — Linear Time
Linear Time adalah ketika runtime dari fungsi kita berbanding lurus dengan jumlah input yang diberikan.

4. O(n2) — Quadratic Time
Quadratic Time adalah ketika runtime dari fungsi kita adalah sebesar n2, dimana n adalah jumlah input dari fungsi tersebut.

5. (2n) —Exponential Time
Exponential Time biasanya digunakan dalam situasi dimana kita tidak terlalu tahu terhadap permasalahan yang dihadapi, sehingga mengharuskan kita mencoba setiap kombinasi dan permutasi dari semua kemungkinan.