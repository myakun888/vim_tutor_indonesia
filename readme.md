===============================================================================
= S e l a m a t D a t a n g d i V I M T u t o r - Versi 1.7 =
===============================================================================

     Vim adalah editor yang sangat kuat dengan banyak perintah, terlalu banyak
     untuk dijelaskan semuanya dalam sebuah tutor seperti ini. Tutor ini dirancang
     untuk menjelaskan cukup banyak perintah agar kamu bisa dengan mudah
     menggunakan Vim sebagai editor serba guna.

     Waktu yang dibutuhkan untuk menyelesaikan tutor ini kira-kira 30 menit,
     tergantung pada seberapa banyak waktu yang kamu gunakan untuk bereksperimen.

     PERHATIAN:
     Perintah-perintah dalam pelajaran ini akan mengubah teks. Buatlah salinan
     dari file ini untuk latihan (jika kamu memulai dengan "vimtutor", maka ini
     sudah merupakan salinan).

     Penting untuk diingat bahwa tutor ini dirancang untuk belajar dengan praktik.
     Artinya kamu perlu menjalankan perintah-perintahnya agar bisa benar-benar
     menguasainya. Jika kamu hanya membaca teksnya, kamu akan mudah lupa!

     Sekarang, pastikan tombol Caps-Lock TIDAK aktif, lalu tekan tombol
     j beberapa kali hingga kursor bergerak dan pelajaran 1.1
     terlihat sepenuhnya di layar.

```
			Pelajaran 1.1:  MEMINDAHKAN KURSOR


   ** Untuk memindahkan kursor, tekan tombol h, j, k, l seperti yang ditunjukkan. **
	     ^
	     k		    Petunjuk: Tombol h ada di sebelah kiri dan memindahkan kursor ke kiri.
   < h	 l >		   Tombol l ada di sebelah kanan dan memindahkan kursor ke kanan.
	     j			   Tombol j bentuknya seperti panah ke bawah.
	     v
  1. Gerakkan kursor di layar hingga kamu merasa nyaman.

  2. Tahan tombol ke bawah (j) hingga kursor bergerak terus menerus.
     Sekarang kamu tahu cara pindah ke pelajaran berikutnya.

  3. Gunakan tombol ke bawah (j) untuk berpindah ke pelajaran 1.2.

CATATAN: Jika kamu ragu dengan sesuatu yang telah kamu ketik, tekan <ESC>
         untuk kembali ke Mode Normal. Lalu ketik ulang perintah yang kamu maksud.

CATATAN: Tombol panah (↑ ↓ ← →) juga seharusnya bisa digunakan. Namun, jika kamu
         terbiasa menggunakan hjkl, kamu akan bisa bergerak jauh lebih cepat. Serius!

```

    		    Pelajaran 1.2: KELUAR DARI VIM

> > !! CATATAN: Sebelum menjalankan langkah-langkah di bawah ini, bacalah seluruh pelajaran ini dahulu!!

1. Tekan tombol <ESC> (untuk memastikan kamu berada dalam Mode Normal).

2. Ketik: :q! <ENTER>
   Perintah ini akan keluar dari editor dan MENGABAIKAN semua perubahan yang telah kamu buat.

3. Kembali ke sini dengan menjalankan perintah yang kamu gunakan untuk masuk ke tutor ini.
   Mungkin perintahnya: vimtutor <ENTER>

4. Jika kamu sudah menghafal langkah-langkah ini dan merasa percaya diri,
   jalankan langkah 1 sampai 3 untuk keluar dan masuk kembali ke editor.

CATATAN: :q! <ENTER> akan mengabaikan semua perubahan yang kamu buat.
Dalam beberapa pelajaran ke depan, kamu akan belajar cara menyimpan perubahan ke dalam sebuah file.

5. Pindahkan kursor ke pelajaran 1.3.

```
		    Pelajaran 1.3: MENGEDIT TEKS - MENGHAPUS


	   ** Tekan tombol x untuk menghapus karakter di bawah kursor. **

  1. Pindahkan kursor ke baris di bawah ini yang ditandai dengan --->.

  2. Untuk memperbaiki kesalahan, gerakkan kursor hingga berada tepat di atas
     karakter yang ingin dihapus.

  3. Tekan tombol	x  untuk menghapus karakter yang tidak diinginkan.

  4. Ulangi langkah 2 sampai 4 hingga kalimatnya benar.

---> The ccow jumpedd ovverr thhe mooon.

  5. Setelah baris tersebut sudah benar, lanjutkan ke pelajaran 1.4.

CATATAN: Selama mengikuti tutor ini, jangan mencoba menghafal — pelajarilah dengan langsung menggunakannya.


```

**Pelajaran 1.4: PENGEDITAN TEKS - PENYISIPAN**

**Tekan i untuk menyisipkan teks.**

1. Pindahkan kursor ke baris pertama di bawah yang ditandai --->.

2. Untuk membuat baris pertama sama dengan baris kedua, pindahkan kursor di atas
   karakter SEBELUM teks yang ingin disisipkan.

3. Tekan i dan ketikkan tambahan yang diperlukan.

4. Setiap kali kesalahan diperbaiki, tekan <ESC> untuk kembali ke mode Normal.
   Ulangi langkah 2 hingga 4 untuk memperbaiki kalimat.

---> Ada teks yang hilang di sini.
---> Ada beberapa teks yang hilang dari baris ini.

5. Ketika Anda merasa nyaman dengan penyisipan teks, lanjutkan ke pelajaran 1.5.

**Pelajaran 1.5: PENGEDITAN TEKS - PENAMBAHAN**

**Tekan A untuk menambahkan teks.**

1. Pindahkan kursor ke baris pertama di bawah yang ditandai --->.
   Tidak masalah di karakter mana kursor berada dalam baris tersebut.

2. Tekan A dan ketikkan tambahan yang diperlukan.

3. Setelah teks ditambahkan, tekan <ESC> untuk kembali ke mode Normal.

4. Pindahkan kursor ke baris kedua yang ditandai ---> dan ulangi
   langkah 2 dan 3 untuk memperbaiki kalimat ini.

---> Ada beberapa teks yang hilang dari th
Ada beberapa teks yang hilang dari baris ini.
---> Ada juga beberapa teks yang hilang
Ada juga beberapa teks yang hilang di sini.

5. Ketika Anda merasa nyaman dengan penambahan teks, lanjutkan ke pelajaran 1.6.

**Pelajaran 1.6: MENGEDIT FILE**

**Gunakan :wq untuk menyimpan file dan keluar.**

!! CATATAN: Sebelum melaksanakan langkah-langkah di bawah ini, baca seluruh pelajaran ini !!

1.  Jika Anda memiliki akses ke terminal lain, lakukan hal berikut di sana.  
    Jika tidak, keluar dari tutor ini seperti yang Anda lakukan pada pelajaran 1.2: :q!

2.  Pada prompt shell, ketikkan perintah ini: vim file.txt <ENTER>  
    'vim' adalah perintah untuk memulai editor Vim, 'file.txt' adalah nama  
    file yang ingin Anda edit. Gunakan nama file yang dapat Anda ubah.

3.  Sisipkan dan hapus teks seperti yang telah Anda pelajari di pelajaran sebelumnya.

4.  Simpan file dengan perubahan dan keluar dari Vim dengan: :wq <ENTER>

5.  Jika Anda telah keluar dari vimtutor pada langkah 1, restart vimtutor dan lanjutkan ke  
    rangkuman berikutnya.

6.  Setelah membaca langkah-langkah di atas dan memahaminya: lakukanlah.

        	       **Ringkasan Pelajaran 1**

7.  Kursor digerakkan menggunakan tombol panah atau tombol **h, j, k, l**:  
      **h** (kiri)  **j** (bawah)  **k** (atas)  **l** (kanan)

8.  Untuk memulai Vim dari prompt shell, ketik: **vim NAMA_FILE** lalu tekan **<ENTER>**

9.  Untuk keluar dari Vim, ketik:  
      **<ESC> :q! <ENTER>** untuk keluar tanpa menyimpan perubahan  
      ATAU ketik: **<ESC> :wq <ENTER>** untuk menyimpan perubahan dan keluar

10. Untuk menghapus karakter di posisi kursor, ketik: **x**

11. Untuk menyisipkan atau menambahkan teks, ketik:  
      **i**  ketik teks yang ingin disisipkan  **<ESC>**  → menyisipkan sebelum kursor  
      **A**  ketik teks yang ingin ditambahkan **<ESC>**  → menambahkan setelah akhir baris

**CATATAN:** Menekan **<ESC>** akan membawa Anda ke _Normal mode_ atau membatalkan  
  perintah yang tidak diinginkan atau belum selesai.

Sekarang lanjutkan ke **Pelajaran 2**.

---

```
			Pelajaran 2.1: PERINTAH PENGHAPUSAN


		       ** Ketik  dw  untuk menghapus sebuah kata. **

  1. Tekan  <ESC>  untuk memastikan kamu berada dalam mode Normal.

  2. Pindahkan kursor ke baris di bawah yang ditandai --->.

  3. Pindahkan kursor ke awal kata yang ingin dihapus.

  4. Ketik   dw	 untuk membuat kata tersebut menghilang.

  CATATAN: Huruf  d  akan muncul di baris terakhir layar saat kamu mengetiknya.
	Vim sedang menunggu kamu mengetik  w . Jika kamu melihat karakter lain
	selain  d , berarti kamu mengetik sesuatu yang salah; tekan  <ESC>  dan mulai lagi.

---> There are a some words fun that don't belong paper in this sentence.

  5. Ulangi langkah 3 dan 4 hingga kalimatnya benar, lalu lanjutkan ke pelajaran 2.2.


```

    	      Pelajaran 2.2: PERINTAH PENGHAPUSAN LANJUTAN


       ** Ketik  d$  untuk menghapus hingga akhir baris. **

1. Tekan <ESC> untuk memastikan kamu berada dalam mode Normal.

2. Pindahkan kursor ke baris di bawah yang ditandai --->.

3. Pindahkan kursor ke akhir baris yang benar (SETELAH tanda titik pertama).

4. Ketik d$ untuk menghapus hingga akhir baris.

---> Somebody typed the end of this line twice. end of this line twice.

5. Lanjutkan ke pelajaran 2.3 untuk memahami apa yang sedang terjadi.

```
		     Pelajaran 2.3: TENTANG OPERATOR DAN GERAKAN


  Banyak perintah yang mengubah teks terdiri dari operator dan gerakan.
  Format untuk perintah hapus dengan operator hapus  d  adalah sebagai berikut:

  	d   gerakan

  Di mana:
    d        - adalah operator hapus.
    gerakan  - adalah bagian yang akan dioperasikan oleh operator (daftar di bawah).

  Daftar singkat gerakan:
    w - hingga awal kata berikutnya, TIDAK TERMASUK karakter pertama kata tersebut.
    e - hingga akhir kata saat ini, TERMASUK karakter terakhir.
    $ - hingga akhir baris, TERMASUK karakter terakhir.

  Jadi dengan mengetik  de  akan menghapus dari kursor hingga akhir kata.

CATATAN: Menekan hanya gerakan saat dalam mode Normal tanpa operator akan
         memindahkan kursor sesuai dengan arah gerakan tersebut.

```

    	     Pelajaran 2.4: MENGGUNAKAN ANGKA UNTUK GERAKAN

** Mengetik angka sebelum gerakan akan mengulanginya sebanyak angka itu. **

1. Pindahkan kursor ke awal baris di bawah yang ditandai --->.

2. Ketik 2w untuk memindahkan kursor dua kata ke depan.

3. Ketik 3e untuk memindahkan kursor ke akhir kata ketiga ke depan.

4. Ketik 0 (nol) untuk pindah ke awal baris.

5. Ulangi langkah 2 dan 3 dengan angka yang berbeda.

---> This is just a line with words you can move around in.

6. Lanjutkan ke pelajaran 2.5.

```
		     Pelajaran 2.5: MENGGUNAKAN ANGKA UNTUK MENGHAPUS LEBIH


   ** Mengetik angka bersama operator akan mengulanginya sebanyak angka itu. **

  Dalam kombinasi antara operator hapus dan gerakan yang disebutkan di atas,
  kamu bisa menambahkan angka sebelum gerakan untuk menghapus lebih banyak:
	 d   angka   gerakan

  1. Pindahkan kursor ke kata HURUF BESAR pertama di baris yang ditandai --->.

  2. Ketik  d2w  untuk menghapus dua kata HURUF BESAR.

  3. Ulangi langkah 1 dan 2 dengan angka yang berbeda untuk menghapus beberapa
     kata HURUF BESAR berturut-turut dalam satu perintah.

--->  this ABC DE line FGHI JK LMN OP of words is Q RS TUV cleaned up.


```

    		 Pelajaran 2.6: MENGOPERASIKAN SELURUH BARIS


    	   ** Ketik  dd   untuk menghapus satu baris penuh. **

Karena penghapusan seluruh baris sering dilakukan, para perancang Vi
memutuskan akan lebih mudah jika cukup mengetik dua huruf d untuk menghapus baris.

1. Pindahkan kursor ke baris kedua dalam frasa di bawah.
2. Ketik dd untuk menghapus baris itu.
3. Sekarang pindah ke baris keempat.
4. Ketik 2dd untuk menghapus dua baris.

---> 1) Roses are red,
---> 2) Mud is fun,
---> 3) Violets are blue,
---> 4) I have a car,
---> 5) Clocks tell time,
---> 6) Sugar is sweet
---> 7) And so are you.

Menggandakan operator untuk mengoperasikan seluruh baris juga berlaku
untuk operator lain yang akan disebutkan nanti.

```
			 Pelajaran 2.7: PERINTAH UNDO


   ** Tekan  u  untuk membatalkan perintah terakhir,   U  untuk memperbaiki satu baris penuh. **

  1. Pindahkan kursor ke baris yang ditandai ---> dan tempatkan di
     kesalahan pertama.
  2. Ketik  x  untuk menghapus karakter yang tidak diinginkan pertama.
  3. Sekarang ketik  u  untuk membatalkan perintah terakhir yang dijalankan.
  4. Kali ini perbaiki semua kesalahan di baris menggunakan perintah  x .
  5. Sekarang ketik huruf kapital  U  untuk mengembalikan baris ke kondisi awalnya.
  6. Sekarang ketik  u  beberapa kali untuk membatalkan perintah  U  dan perintah sebelumnya.
  7. Sekarang ketik CTRL-R (tahan tombol CTRL sambil menekan R) beberapa kali
     untuk mengulangi perintah (membatalkan pembatalan).

---> Fiix the errors oon thhis line and reeplace them witth undo.

  8. Ini adalah perintah yang sangat berguna. Sekarang lanjutkan ke Ringkasan pelajaran 2.


```

```
                         Ringkasan Pelajaran 2: PERINTAH PENGHAPUSAN

------------------------------------------------------------------------------

>> 2.1: Menghapus Satu Kata
    - Ketik    dw    untuk menghapus satu kata.
    - Pastikan kamu dalam mode Normal dengan menekan <ESC>.
    - Arahkan kursor ke awal kata yang ingin dihapus, lalu ketik: dw

>> 2.2: Menghapus Sampai Akhir Baris
    - Ketik    d$    untuk menghapus dari posisi kursor hingga akhir baris.

>> 2.3: Operator dan Gerakan
    - Format perintah hapus:    d   gerakan
    - Contoh gerakan (motion):
        w  - ke awal kata berikutnya
        e  - ke akhir kata (termasuk huruf terakhir)
        $  - ke akhir baris
    - Contoh:    de    akan menghapus dari posisi kursor ke akhir kata.

>> 2.4: Menambahkan Angka pada Gerakan
    - Tambahkan angka sebelum gerakan untuk mengulanginya beberapa kali.
        Contoh:
            2w  - pindah dua kata ke depan
            3e  - pindah ke akhir kata ketiga
            0   - pindah ke awal baris

>> 2.5: Menghapus Beberapa Kata Sekaligus
    - Format:    d   [angka]   gerakan
    - Contoh:
        d2w  - menghapus dua kata
        d3e  - menghapus sampai akhir kata ketiga

>> 2.6: Menghapus Baris
    - dd    - menghapus seluruh baris tempat kursor berada
    - 2dd   - menghapus dua baris mulai dari posisi kursor

>> 2.7: Perintah Undo (Batalkan)
    - u      - membatalkan perubahan terakhir
    - U      - membatalkan semua perubahan di baris saat ini
    - CTRL-R - redo (mengulang kembali perubahan yang dibatalkan)

------------------------------------------------------------------------------

>> CATATAN TAMBAHAN:
    - Tekan <ESC> berkali-kali jika kamu tidak yakin dalam mode apa.
    - Eksperimen sebanyak mungkin, kamu bisa selalu menggunakan 'u' untuk undo!
    - Format umum perintah ubah:
            operator  [angka]  gerakan

    Contoh:
        d2w     -> hapus dua kata
        c$      -> ubah dari posisi saat ini sampai akhir baris

```

```
			 Pelajaran 3.1: PERINTAH PUT (TEMPEL)


       ** Ketik	p  untuk menempelkan teks yang sebelumnya dihapus
                     setelah posisi kursor. **

  1. Pindahkan kursor ke baris pertama di bawah yang ditandai dengan --->.

  2. Ketik  dd  untuk menghapus baris tersebut dan menyimpannya
     ke dalam register Vim.

  3. Pindahkan kursor ke baris c), YAITU DI ATAS tempat baris yang dihapus
     akan ditempelkan.

  4. Ketik   p   untuk menempelkan baris di bawah posisi kursor.

  5. Ulangi langkah 2 sampai 4 untuk menyusun semua baris agar berada
     dalam urutan yang benar.

---> d) Can you learn too?
---> b) Violets are blue,
---> c) Intelligence is learned,
---> a) Roses are red,



```

```
			 Pelajaran 3.1: PERINTAH PUT / PASTE


       ** Ketik  p  untuk menempatkan teks yang dihapus setelah kursor. **

  1. Pindahkan kursor ke baris pertama di bawah yang ditandai --->.

  2. Ketik  dd  untuk menghapus baris dan menyimpannya di register Vim.

  3. Pindahkan kursor ke baris c), DI ATAS tempat baris yang dihapus akan diletakkan.

  4. Ketik   p   untuk menempatkan baris di bawah kursor.

  5. Ulangi langkah 2 hingga 4 untuk menyusun semua baris dalam urutan yang benar.

---> d) Can you learn too?
---> b) Violets are blue,
---> c) Intelligence is learned,
---> a) Roses are red,


```

    	       Pelajaran 3.2: PERINTAH GANTI (REPLACE)


       ** Ketik  rx  untuk mengganti karakter di bawah kursor dengan  x . **

1. Pindahkan kursor ke baris pertama di bawah yang ditandai --->.

2. Pindahkan kursor ke atas kesalahan pertama.

3. Ketik r lalu karakter yang seharusnya ada di situ.

4. Ulangi langkah 2 dan 3 hingga baris pertama sama dengan baris kedua.

---> When this lime was tuped in, someone pressed some wrong keys!
---> When this line was typed in, someone pressed some wrong keys!

5. Sekarang lanjutkan ke pelajaran 3.3.

CATATAN: Ingat bahwa kamu sebaiknya belajar dengan praktek, bukan hafalan.

```
			Pelajaran 3.3: OPERATOR PERUBAHAN (CHANGE)


	   ** Untuk mengubah hingga akhir kata, ketik  ce . **

  1. Pindahkan kursor ke baris pertama di bawah yang ditandai --->.

  2. Tempatkan kursor pada huruf  u  dalam kata  lubw.

  3. Ketik  ce  lalu ketik kata yang benar (dalam hal ini, ketik  ine ).

  4. Tekan <ESC> dan pindah ke karakter berikutnya yang perlu diubah.

  5. Ulangi langkah 3 dan 4 hingga kalimat pertama sama dengan yang kedua.

---> This line has a few words that need changing using the change operator.
---> This line has a few words that need changing using the change operator.

Perhatikan bahwa  ce  menghapus kata dan menempatkanmu dalam mode Insert.
                 cc  melakukan hal yang sama untuk seluruh baris.


```

    	       Pelajaran 3.4: PERUBAHAN LANJUTAN MENGGUNAKAN c


     ** Operator perubahan (change) menggunakan gerakan yang sama seperti delete. **

1. Operator perubahan bekerja dengan cara yang sama seperti delete. Formatnya adalah:

   c [angka] gerakan

2. Gerakan yang digunakan sama, seperti w (kata) dan $ (akhir baris).

3. Pindahkan kursor ke baris pertama di bawah yang ditandai --->.

4. Pindahkan kursor ke kesalahan pertama.

5. Ketik c$ dan ketik ulang bagian akhir baris seperti baris kedua lalu tekan <ESC>.

---> The end of this line needs some help to make it like the second.
---> The end of this line needs to be corrected using the c$ command.

CATATAN: Kamu bisa menggunakan tombol Backspace untuk memperbaiki kesalahan saat mengetik.

```
			       RINGKASAN Pelajaran 3


  1. Untuk mengembalikan teks yang baru saja dihapus, ketik   p . Ini akan
     menempatkan teks yang dihapus SETELAH kursor (jika baris dihapus, ia akan
     muncul di baris di bawah kursor).

  2. Untuk mengganti karakter di bawah kursor, ketik   r   lalu karakter
     yang kamu inginkan.

  3. Operator perubahan memungkinkanmu mengubah dari posisi kursor hingga ke
     posisi yang ditentukan oleh gerakan. Misalnya, ketik  ce  untuk mengubah dari
     kursor ke akhir kata, atau  c$  untuk mengubah ke akhir baris.

  4. Format perintah perubahan adalah:

	 c   [angka]   gerakan

Sekarang lanjutkan ke pelajaran berikutnya.


```

```
		   Pelajaran 4.1: LOKASI KURSOR DAN STATUS FILE

  ** Tekan CTRL-G untuk menampilkan lokasi Anda dalam file dan status file.
     Tekan  G  untuk pindah ke baris dalam file. **

  CATATAN: Baca seluruh pelajaran ini sebelum menjalankan langkah-langkahnya!!

  1. Tahan tombol Ctrl dan tekan g. Ini disebut CTRL-G.
     Sebuah pesan akan muncul di bagian bawah layar dengan nama file dan
     posisi dalam file. Ingat nomor baris untuk Langkah 3.

CATATAN: Anda mungkin melihat posisi kursor di pojok kanan bawah layar.
         Ini terjadi ketika opsi 'ruler' diaktifkan (lihat :help 'ruler')

  2. Tekan  G  untuk pindah ke bagian bawah file.
     Ketik  gg  untuk pindah ke awal file.

  3. Ketik nomor baris tempat Anda berada tadi lalu tekan  G .
     Ini akan mengembalikan Anda ke baris semula saat pertama kali menekan CTRL-G.

  4. Jika Anda merasa yakin, jalankan langkah 1 hingga 3.

```

    		  Pelajaran 4.2: PERINTAH PENCARIAN

     ** Ketik  /  diikuti dengan sebuah frasa untuk mencari frasa tersebut. **

1. Dalam mode Normal, ketik karakter /.
   Perhatikan bahwa karakter ini dan kursor muncul di bawah layar, seperti
   saat menggunakan perintah :

2. Sekarang ketik 'errroor' <ENTER>. Ini adalah kata yang ingin Anda cari.

3. Untuk mencari frasa yang sama lagi, cukup ketik n .
   Untuk mencari ke arah sebaliknya, ketik N .

4. Untuk mencari frasa ke arah belakang, gunakan ? alih-alih / .

5. Untuk kembali ke lokasi sebelumnya tekan CTRL-O
   (Tahan Ctrl saat menekan huruf o). Ulangi untuk kembali lebih jauh.
   CTRL-I bergerak maju lagi.

---> "errroor" bukan cara yang benar mengeja "error"; errroor adalah kesalahan.
CATATAN: Saat pencarian mencapai akhir file, ia akan melanjutkan dari awal
kecuali opsi 'wrapscan' telah dinonaktifkan.

```
		  Pelajaran 4.3: PENCARIAN TANDA KURUNG PASANGAN

	      ** Ketik  %  untuk menemukan pasangan ),], atau } . **

  1. Tempatkan kursor pada salah satu dari (, [, atau { di baris bertanda --->.

  2. Sekarang ketik karakter  % .

  3. Kursor akan berpindah ke tanda kurung atau bracket pasangan yang sesuai.

  4. Ketik  %  lagi untuk berpindah ke pasangan yang lain.

  5. Pindahkan kursor ke (,),[,],{ atau } lainnya dan lihat apa yang dilakukan %.

---> Baris ini ( adalah baris uji dengan ('s, ['s ] dan {'s } di dalamnya. ))

CATATAN: Ini sangat berguna saat men-debug program dengan tanda kurung yang tidak cocok!

```

    	      Pelajaran 4.4: PERINTAH SUBSTITUSI

    ** Ketik  :s/lama/baru/g  untuk mengganti 'lama' dengan 'baru'. **

1. Pindahkan kursor ke baris di bawah ini yang ditandai --->.

2. Ketik :s/thee/the <ENTER> . Perintah ini hanya mengganti
   kemunculan pertama dari "thee" dalam baris.

3. Sekarang ketik :s/thee/the/g . Menambahkan flag g berarti
   mengganti secara global dalam baris, semua "thee" akan diganti.

---> sang best time to see newe flowers is in newe spring.
---> sang best time to see newe flowers is in newe spring.

4. Untuk mengganti semua kemunculan string karakter di antara dua baris,
   ketik :#,#s/lama/baru/g di mana #,# adalah nomor baris rentang
   tempat penggantian dilakukan.
   Ketik :%s/lama/baru/g untuk mengganti di seluruh file.
   Ketik :%s/lama/baru/gc untuk menampilkan konfirmasi sebelum mengganti.

```
			       RANGKUMAN Pelajaran 4

  1. CTRL-G  menampilkan lokasi Anda dalam file dan status file.
             G  berpindah ke akhir file.
     nomor   G  berpindah ke baris dengan nomor tersebut.
            gg  berpindah ke baris pertama.

  2. Mengetik  /  diikuti frasa akan mencari frasa tersebut ke DEPAN.
     Mengetik  ?  diikuti frasa akan mencari ke BELAKANG.
     Setelah pencarian, ketik  n  untuk menemukan kemunculan berikutnya
     atau  N  untuk mencari ke arah sebaliknya.
     CTRL-O membawa Anda kembali ke posisi sebelumnya, CTRL-I ke posisi selanjutnya.

  3. Mengetik  %  saat kursor berada pada (,),[,],{, atau } akan menuju ke pasangannya.

  4. Untuk mengganti satu 'lama' menjadi 'baru' dalam satu baris ketik  :s/lama/baru
     Untuk mengganti semua 'lama' dalam satu baris ketik          :s/lama/baru/g
     Untuk mengganti dalam rentang baris ketik                    :#,#s/lama/baru/g
     Untuk mengganti di seluruh file ketik                        :%s/lama/baru/g
     Untuk konfirmasi tiap kali penggantian tambahkan 'c'        :%s/lama/baru/gc

notice: tambahan, saat kita menambahkan parameter c artinya confirmasi, akan ada piliha
y: artinya yes, n: next, a:all ganti semua, l: ganti ini, lalu keluar, q:keluar
```

```
              Pelajaran 5.1: CARA MENJALANKAN PERINTAH EKSTERNAL


   ** Ketik  :!  diikuti oleh perintah eksternal untuk menjalankan perintah tersebut. **

  1. Ketik tanda titik dua (:) yang sudah familiar untuk memindahkan kursor ke
     bagian bawah layar. Ini memungkinkan Anda untuk memasukkan perintah baris perintah.

  2. Sekarang ketik karakter  !  (tanda seru). Ini memungkinkan Anda menjalankan
     perintah shell eksternal apa pun.

  3. Sebagai contoh, ketik   ls   setelah tanda ! lalu tekan <ENTER>. Ini akan
     menampilkan daftar direktori Anda, seperti halnya jika Anda berada di prompt shell.
     Atau gunakan  :!dir  jika ls tidak berfungsi.

CATATAN:  Anda bisa menjalankan perintah eksternal apa pun dengan cara ini, termasuk
          dengan argumen.

CATATAN:  Semua perintah yang dimulai dengan  :  harus diakhiri dengan menekan <ENTER>.
          Mulai dari sini, kita tidak akan selalu menyebutkannya.

```

                      Pelajaran 5.2: LEBIH LANJUT TENTANG MENYIMPAN FILE


     ** Untuk menyimpan perubahan pada teks, ketik  :w NAMAFILE  **

1. Ketik :!dir atau :!ls untuk melihat daftar isi direktori Anda.
   Anda sudah tahu bahwa Anda harus menekan <ENTER> setelah ini.

2. Pilih nama file yang belum ada, misalnya TEST.

3. Sekarang ketik: :w TEST (di mana TEST adalah nama file yang Anda pilih.)

4. Ini akan menyimpan seluruh file (Vim Tutor) dengan nama TEST.
   Untuk memverifikasi, ketik :!dir atau :!ls lagi untuk melihat direktori Anda.

CATATAN: Jika Anda keluar dari Vim dan memulai lagi dengan vim TEST ,
file tersebut akan menjadi salinan persis dari tutor saat Anda menyimpannya.

5. Sekarang hapus file tersebut dengan mengetik (Windows): :!del TEST
   atau (Unix): :!rm TEST

```
                  Pelajaran 5.3: MEMILIH TEKS UNTUK DISIMPAN


        ** Untuk menyimpan sebagian isi file, ketik  v  gerakan  :w NAMAFILE **

  1. Pindahkan kursor ke baris ini.

  2. Tekan  v  dan gerakkan kursor ke item kelima di bawahnya. Perhatikan bahwa
     teks disorot (highlighted).

  3. Tekan karakter  :  . Di bagian bawah layar akan muncul  :'<,'> .

  4. Ketik  w TEST  , di mana TEST adalah nama file yang belum ada. Verifikasi
     bahwa Anda melihat  :'<,'>w TEST  sebelum menekan <ENTER>.

  5. Vim akan menyimpan baris yang dipilih ke dalam file TEST. Gunakan  :!dir  atau  :!ls
     untuk melihatnya. Jangan hapus dulu! Kita akan menggunakannya di pelajaran berikutnya.

CATATAN: Menekan  v  memulai mode Visual. Anda bisa memindahkan kursor untuk
         memperbesar atau memperkecil pilihan. Kemudian Anda bisa menggunakan operator
         untuk melakukan sesuatu terhadap teks. Misalnya,  d  menghapus teks.

```

              Pelajaran 5.4: MENGAMBIL DAN MENGGABUNGKAN FILE


       ** Untuk menyisipkan isi file, ketik  :r NAMAFILE  **

1. Tempatkan kursor tepat di atas baris ini.

CATATAN: Setelah menjalankan Langkah 2 Anda akan melihat teks dari pelajaran 5.3.
Kemudian pindah ke BAWAH untuk melihat pelajaran ini lagi.

2. Sekarang ambil kembali file TEST Anda menggunakan perintah :r TEST di mana TEST
   adalah nama file yang Anda gunakan.
   File yang diambil akan ditempatkan di bawah baris kursor.

3. Untuk memverifikasi bahwa file telah diambil, pindahkan kursor ke atas dan perhatikan
   bahwa sekarang ada dua salinan pelajaran 5.3, versi asli dan versi file.

CATATAN: Anda juga bisa membaca output dari perintah eksternal. Contohnya,
:r !ls akan membaca output dari perintah ls dan menempatkannya di bawah
posisi kursor.

```
                         RINGKASAN PELAJARAN 5


  1.  :!perintah  menjalankan perintah eksternal.

      Contoh yang berguna:
         (Windows)       (Unix)
          :!dir           :!ls           -  menampilkan isi direktori.
          :!del NAMAFILE  :!rm NAMAFILE  -  menghapus file NAMAFILE.

  2.  :w NAMAFILE  menyimpan file Vim saat ini ke disk dengan nama NAMAFILE.

  3.  v  gerakan  :w NAMAFILE  menyimpan baris yang dipilih secara Visual ke dalam
      file NAMAFILE.

  4.  :r NAMAFILE  mengambil file dari disk dan menempatkannya di bawah
      posisi kursor.

  5.  :r !dir  membaca output dari perintah dir dan menempatkannya di bawah
      posisi kursor.



```

```
			 Pelajaran 6.1: PERINTAH OPEN (BUKA)

 ** Ketik  o  untuk membuka baris di bawah kursor dan masuk ke mode Insert. **

  1. Pindahkan kursor ke baris pertama di bawah yang ditandai --->.

  2. Ketik huruf kecil  o  untuk membuka baris DI BAWAH kursor dan masuk ke
     mode Insert.

  3. Sekarang ketik beberapa teks dan tekan <ESC> untuk keluar dari mode Insert.

---> Setelah mengetik  o  kursor akan ditempatkan di baris yang terbuka dalam mode Insert.
D
  4. Untuk membuka baris DI ATAS kursor, cukup ketik huruf kapital	O ,
     bukan huruf kecil o. Coba lakukan ini pada baris di bawah.

---> Buka baris di atas ini dengan mengetik O saat kursor berada di baris ini.

```

    		 Pelajaran 6.2: PERINTAH APPEND (TAMBAH)

         ** Ketik  a  untuk menambahkan teks SETELAH kursor. **

1. Pindahkan kursor ke awal baris pertama yang ditandai --->.

2. Tekan e sampai kursor berada di akhir kata li .

3. Ketik huruf kecil a untuk menambahkan teks SETELAH kursor.

4. Lengkapi kata tersebut seperti baris di bawahnya. Tekan <ESC> untuk keluar
   dari mode Insert.

5. Gunakan e untuk berpindah ke kata yang belum lengkap berikutnya dan ulangi
   langkah 3 dan 4.

---> Baris ini akan memungkinka anda mempraktikkan menambah teks ke baris.
---> Baris ini akan memungkinkan anda mempraktikkan menambahkan teks ke baris.

CATATAN: a, i, dan A semuanya masuk ke mode Insert, perbedaannya hanya pada
posisi penyisipan karakter.

```
		     Pelajaran 6.3: CARA LAIN UNTUK MENGGANTI

      ** Ketik huruf kapital  R  untuk mengganti lebih dari satu karakter. **

  1. Pindahkan kursor ke baris pertama yang ditandai --->. Pindahkan kursor ke
     awal dari xxx pertama.

  2. Sekarang tekan  R  dan ketik angka di baris kedua, sehingga menggantikan
     xxx tersebut.

  3. Tekan <ESC> untuk keluar dari mode Replace. Perhatikan bahwa sisa baris
     tetap tidak berubah.

  4. Ulangi langkah-langkah untuk mengganti xxx berikutnya.

---> Menambahkan 123 ke xxx menghasilkan xxx.
---> Menambahkan 123 ke 456 menghasilkan 579.

CATATAN: Mode Replace mirip dengan mode Insert, namun setiap karakter yang
         diketik akan menghapus karakter yang ada.

```

    		Pelajaran 6.4: SALIN DAN TEMPEL TEKS

      ** Gunakan operator  y  untuk menyalin teks dan  p  untuk menempelkannya **

1. Pindah ke baris di bawah yang ditandai ---> dan letakkan kursor setelah "a)".

2. Masuk ke mode Visual dengan mengetik v dan gerakkan kursor sampai tepat
   sebelum kata "pertama".

3. Ketik y untuk "yank" (salin) teks yang disorot.

4. Pindahkan kursor ke akhir baris berikutnya: j$

5. Ketik p untuk "put" (tempel) teks tersebut. Lalu ketik: a second <ESC> .

6. Gunakan mode Visual untuk memilih " item.", salin dengan y , pindah ke akhir
   baris berikutnya dengan j$ dan tempel teks dengan p .

---> a) ini adalah item pertama.
b)

CATATAN: Anda juga bisa menggunakan y sebagai operator: yw untuk menyalin satu kata,
yy menyalin satu baris penuh, lalu p untuk menempelkannya.

```
			    Pelajaran 6.5: MENGATUR OPSI

	  ** Atur opsi agar pencarian atau pengganti mengabaikan huruf besar/kecil **

  1. Cari kata 'ignore' dengan mengetik:  /ignore <ENTER>
     Ulangi beberapa kali dengan menekan  n .

  2. Aktifkan opsi 'ic' (Ignore case) dengan mengetik:   :set ic

  3. Sekarang cari lagi kata 'ignore' dengan menekan  n
     Perhatikan bahwa Ignore dan IGNORE sekarang juga ditemukan.

  4. Aktifkan opsi 'hlsearch' dan 'incsearch':  :set hls is

  5. Sekarang ketik perintah pencarian lagi dan lihat hasilnya:  /ignore <ENTER>

  6. Untuk menonaktifkan pengabaian huruf besar/kecil:  :set noic

CATATAN: Untuk menghapus highlight dari hasil pencarian, ketik:  :nohlsearch
CATATAN: Jika ingin mengabaikan huruf besar/kecil hanya untuk satu pencarian,
         gunakan  \c  dalam frasa:  /ignore\c <ENTER>
```

    		       RANGKUMAN PELAJARAN 6

1. Ketik o untuk membuka baris DI BAWAH kursor dan mulai mode Insert.
   Ketik O untuk membuka baris DI ATAS kursor.

2. Ketik a untuk menambahkan teks SETELAH kursor.
   Ketik A untuk menambahkan teks setelah akhir baris.

3. Perintah e berpindah ke akhir kata.

4. Operator y menyalin teks, p menempelkannya.

5. Mengetik huruf kapital R masuk ke mode Replace hingga <ESC> ditekan.

6. Mengetik ":set xxx" akan mengatur opsi "xxx". Beberapa opsi yang tersedia:
   'ic' 'ignorecase' abaikan huruf besar/kecil saat pencarian
   'is' 'incsearch' tampilkan hasil pencarian sebagian saat mengetik
   'hls' 'hlsearch' sorot semua kata yang cocok
   Anda bisa menggunakan nama opsi pendek maupun panjang.

7. Tambahkan "no" di depan untuk menonaktifkan suatu opsi: :set noic

```
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
		       Pelajaran 7.1: MENGGUNAKAN BANTUAN

		      ** Gunakan sistem bantuan daring **

  Vim memiliki sistem bantuan daring yang lengkap. Untuk memulainya, coba
  salah satu dari tiga cara berikut:
	- tekan tombol <HELP> (jika ada)
	- tekan tombol <F1> (jika ada)
	- ketik   :help <ENTER>

  Baca teks di jendela bantuan untuk mengetahui cara kerja bantuan.
  Ketik  CTRL-W CTRL-W  untuk berpindah antar jendela.
  Ketik   :q <ENTER>   untuk menutup jendela bantuan.

  Anda dapat menemukan bantuan tentang hampir semua topik, dengan memberikan
  argumen pada perintah ":help". Coba beberapa contoh ini:

	:help w
	:help c_CTRL-D
	:help insert-index
	:help user-manual

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
		      Pelajaran 7.2: MEMBUAT FILE KONFIGURASI

			  ** Aktifkan fitur-fitur Vim **

  Vim memiliki banyak fitur tambahan dibandingkan Vi, tetapi sebagian besar
  dinonaktifkan secara bawaan. Untuk mulai menggunakan lebih banyak fitur,
  Anda perlu membuat file "vimrc".

  1. Mulai mengedit file "vimrc". Ini tergantung pada sistem Anda:
	:e ~/.vimrc		untuk Unix/Linux
	:e ~/_vimrc		untuk Windows

  2. Sekarang baca isi file contoh "vimrc":
	:r $VIMRUNTIME/vimrc_example.vim

  3. Simpan file dengan:
	:w

  Kali berikutnya Anda membuka Vim, penyorotan sintaks akan aktif.
  Anda bisa menambahkan semua pengaturan favorit Anda ke dalam file "vimrc".
  Untuk informasi lebih lanjut, ketik  :help vimrc-intro

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
			     Pelajaran 7.3: PELENGKAPAN OTOMATIS

	      ** Pelengkapan perintah dengan CTRL-D dan <TAB> **

  1. Pastikan Vim tidak dalam mode kompatibel:  :set nocp

  2. Lihat file-file apa saja yang ada di direktori:  :!ls   atau  :!dir

  3. Ketik awal dari suatu perintah:  :e

  4. Tekan  CTRL-D  dan Vim akan menampilkan daftar perintah yang dimulai
     dengan "e".

  5. Ketik  d<TAB>  dan Vim akan melengkapi nama perintah menjadi ":edit".

  6. Sekarang tambahkan spasi dan awal dari nama file yang ada:  :edit NAM

  7. Tekan <TAB>. Vim akan melengkapi namanya (jika unik).

CATATAN: Pelengkapan otomatis bekerja untuk banyak perintah.
         Cobalah tekan CTRL-D dan <TAB>. Ini sangat berguna untuk perintah :help.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
			       RANGKUMAN PELAJARAN 7

  1. Ketik  :help  atau tekan <F1> atau <HELP>  untuk membuka jendela bantuan.

  2. Ketik  :help perintah  untuk mencari bantuan tentang perintah tersebut.

  3. Ketik  CTRL-W CTRL-W  untuk berpindah ke jendela lain.

  4. Ketik  :q  untuk menutup jendela bantuan.

  5. Buat file startup vimrc untuk menyimpan pengaturan favorit Anda.

  6. Saat mengetik perintah diawali dengan  :  , tekan CTRL-D untuk melihat
     kemungkinan pelengkapan. Tekan <TAB> untuk memilih salah satu pelengkapan.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

  Ini adalah akhir dari Vim Tutor. Tutorial ini dimaksudkan untuk memberikan
  gambaran singkat tentang editor Vim, cukup agar Anda bisa mulai menggunakannya
  dengan mudah. Ini belum mencakup semuanya karena Vim memiliki sangat banyak
  perintah. Lanjutkan dengan membaca manual pengguna: ":help user-manual".

  Untuk pembelajaran lanjutan, buku berikut direkomendasikan:
	Vim - Vi Improved - oleh Steve Oualline
	Penerbit: New Riders
  Buku pertama yang sepenuhnya didedikasikan untuk Vim. Sangat berguna bagi pemula.
  Terdapat banyak contoh dan gambar.
  Lihat https://iccf-holland.org/click5.html

  Buku ini lebih tua dan lebih fokus pada Vi dibanding Vim, namun juga direkomendasikan:
	Learning the Vi Editor - oleh Linda Lamb
	Penerbit: O'Reilly & Associates Inc.
  Buku ini bagus untuk mempelajari hampir semua hal yang ingin Anda lakukan dengan Vi.
  Edisi keenam juga mencakup informasi tentang Vim.

  Tutorial ini ditulis oleh Michael C. Pierce dan Robert K. Ware,
  dari Colorado School of Mines menggunakan ide dari Charles Smith,
  Colorado State University. E-mail: bware@mines.colorado.edu.

  Dimodifikasi untuk Vim oleh Bram Moolenaar.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

```
