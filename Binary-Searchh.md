Pencarian Biner didefinisikan sebagai algoritma pencarian yang digunakan dalam 
array yang diurutkan dengan berulang kali membagi interval pencarian menjadi dua. 
Ide pencarian biner adalah menggunakan informasi bahwa array diurutkan dan mengurangi kompleksitas waktu ke O (log N).

![image](https://github.com/Nayaaa22/Simple-Search-Binar-SearchURL/assets/162443254/7e551877-b2de-47ea-b1b6-f89ef8f1698f)

# Ketentuan kapan menerapkan Pencarian Biner dalam Struktur Data:
## Untuk menerapkan algoritma Pencarian Biner:
* Struktur data harus diurutkan.
* Akses ke elemen apa pun dari struktur data membutuhkan waktu yang konstan.

Langkah dari pencarian biner adalah sebagai berikut:

1.	mula-mula diambil posisi awal=1 dan posisi akhir=n
2.	kemudian kita cari posisi data tengah dengan rumus posisi tengah = (posisi awal + posisi akhir) div 2
3.	kemudian data yang dicari dibandingkan dengan data tengah
a.	jika sama, data ditemukan, proses selesai. 
b.	jika lebih kecil, proses dilakukan kembali tetapi posisi akhir dianggap sama dengan posisi tengah - 1.
c.	jika lebih besar, proses dilakukan kembali tetapi posisi awal dianggap sama dengan posisi tengah + 1.
4.	ulangi langkah 2 sampai data ditemukan, atau tidak ditemukan.
5.	Pencarian biner ini akan berakhir jika data ditemukan atau posisi awal lebih besar dari pada posisi akhir. Jika posisi awal sudah lebih besar daripada posisi akhir berarti data tidak ditemukan.

## Misalkan kita ingin mencari  angka 14 pada sekumpulan data berikut 
![WhatsApp Image 2024-03-06 at 20 56 09_72774d5b](https://github.com/Nayaaa22/Simple-Search-Binar-SearchURL/assets/162443254/f000d593-59f7-4d18-a3cc-c7b946e7ad52)
1.  mula-mula dicari data tengah, dengan rumus 
	   	tengah = (awal+akhir) div 2 = (1+9) div 2 = 5, 
		berarti data tengah adalah data ke-5, dengan nilai=13
2.  data yang kita cari adalah 14, bandingkan nilai 14    dengan data tengah.

3.karena 14 > 13,  berarti proses dilanjutkan dengan 
posisi awal dianggap sama dengan posisi tengah +1 atau posisi 6 :
![WhatsApp Image 2024-03-06 at 20 59 45_eed85eb6](https://github.com/Nayaaa22/Simple-Search-Binar-SearchURL/assets/162443254/56c1bbb0-dfaf-4595-a756-a6fa1bcf8f96)

4.	Dicari data tengah yang baru, didapat dari rumus 
	tengah = (awal+akhir) div 2 = (6+9) div 2 = 7, berarti data tengah yang baru adalah data ke-7, yaitu 20.
5.	data yang kita cari adalah 14, bandingkan 14 dengan data tengah.

6.	karena 14 < 20, berarti proses dilanjutkan, dengan posisi akhir dianggap sama dengan posisi tengah -1 atau posisi 6.
![WhatsApp Image 2024-03-06 at 21 00 35_3a35b904](https://github.com/Nayaaa22/Simple-Search-Binar-SearchURL/assets/162443254/60af086d-4a7c-4295-b489-ea6bd999ab71)
7.	Dicari kembali data tengah yang baru, didapat dari rumus tengah = (awal+akhir) div 2 = (6+6) div 2 = 6, berarti data tengah yg baru adalah data ke-6, yaitu 14
8.	data yang kita cari adalah 14, bandingkan dengan data tengah, ternyata sama, jadi data yang ditemukan pada indeks ke-6



