## Daftar Isi
- [Fungsi](#fungsi)
   + [Pendefinisian Fungsi](#pendefinisian-fungsi)
   + [Prototipe Fungsi](#prototipe-fungsi)
   + [Parameter Fungsi](#parameter-fungsi)
   + [Nilai *return* Fungsi](#nilai-return-fungsi)
- [Fungsi Rekursif](#fungsi-rekursif)
   + [*Recursive Case* dan *Base Case*](#recursive-case-dan-base-case)
- [Soal Latihan](#soal-latihan)

***

# Fungsi

## Pengenalan Fungsi
Fungsi adalah sebuah kumpulan **statement** untuk melakukan tugas spesifik, yang bisa membutuhkan *input* ataupun tidak, untuk menghasilkan *output* yang sesuai.

Secara umum, fungsi dibedakan menjadi dua, yakni fungsi *Standard Library* dan fungsi yang dibuat pengguna. **Fungsi *Standard Library*** adalah fungsi bawaan yang telah disertakan dalam *library* standar, misal fungsi printf(), scanf() yang ada di dalam *library* <stdio.h>. Sedangkan **fungsi yang dibuat oleh pengguna** (*user-defined*) adalah fungsi yang sengaja dibuat oleh pengguna untuk memenuhi keperluan pengguna dalam membuat program.

## Tujuan Fungsi
Tujuan dibuatnya fungsi secara umum adalah untuk membuat program menjadi lebih modular. Fungsi digunakan ketika ingin menjalankan serangkaian perintah secara berulang kali, terkadang dengan input yang berbeda, dengan tujuan **tidak mengulang penulisan kode berkali-kali**, serta apabila nantinya program mengalami bug akan mempermudah proses perbaikan.

## Pendefinisian Fungsi
Sebelum fungsi dapat digunakan dan bisa dipanggil, perlu dilakukan pendefinisan terlebih dahulu. **Pendefinisian** ditujukan untuk mendefinisikan apa yang fungsi tersebut lakukan ketika fungsi tersebut dipanggil.

Berikut adalah sintaks untuk melakukan pendefinisan fungsi:

```
<return_type> <nama_fungsi>(<parameter1>, <parameter2>, ...)
{
    statement;
    statement;
    ...
    ...
    ...
}
```

Berikut adalah contoh fungsi untuk mencetak string **"Aku Sebuah Fungsi."**:

```c
void cetak()
{
    printf("Aku Sebuah Fungsi\n");
}
 
int main()
{
    cetak();
    return 0;
}
```

## Prototipe Fungsi
Selain menggunakan pendefisian langsung seperti cara sebelumnya, fungsi juga dapat dibuat dengan prototipe. **Prototipe fungsi** (atau biasa disebut *interface* fungsi) adalah deklarasi dari sebuah fungsi tanpa definisinya. Deklarasi sebuah fungsi berisi return type, nama fungsi, dan parameter yang terlibat.

Untuk menuliskan prototipe fungsi, sintaksnya sebagai berikut:

```
// Deklarasi
<return_type> <nama_fungsi>(<parameter1>, <parameter2>, ...);
```

Contoh kode program menggunakan prototipe fungsi:

```c
// Prototipe Fungsi
void cetak();
 
int main()
{
    cetak();
    return 0;
}
 
// Definisi Fungsi cetak()
void cetak()
{
    printf("Aku Sebuah Fungsi\n");
}
```

## Parameter Fungsi
**Parameter** pada fungsi bersifat layaknya input yang diberikan kepada sebuah fungsi. Jumlah parameter pada sebuah fungsi bisa dibuat sebanyak-banyaknya sesuai kebutuhan.

Penulisan parameter fungsi sama dengan pendefinisian variabel dan tiap parameter dipisahkan oleh operator (,).

```
<tipe_data> <nama_parameter_1> , <tipe_data> <nama_parameter_2>, ...
```

Contoh:
```c
void cetak(char str[])
{
    printf("%s\n", str);
}
 
void jumlah(int a, int b)
{
    int hasil = a + b;
    printf("%d\n", hasil);
}
```

## Pemanggilan Fungsi
Untuk memanggil fungsi, dilakukan dengan menulis nama fungsinya diikuti dengan tanda `()`. Apabila fungsi tersebut memiliki parameter maka di dalam tanda `()` dituliskan nilai/variabel/objek untuk dijadikan yang kita sebut dengan argumen dan dipisahkan tiap argumen dengan operator `,`. Argumen-argumen yang dimasukkan harus sesuai dengan tipe data parameter fungsinya.

Contoh pemanggilan fungsi:

```c
int main()
{
    cetak();
    tambahkan(2,5);
    cetak("Halo, dunia");
}
```

## Nilai *return* Fungsi
Jika kita menginginkan fungsi yang kita jalankan menghasilkan sebuah nilai atau sederhananya menghasilkan sebuah output, kita bisa menambahkan *keyword* `return` dan mendefinisikan *return type* dari fungsi tersebut. Fungsi yang memiliki *return type* bukan `void` pasti memiliki *return value*. Nilai yang dikembalikan oleh fungsi tersebut memiliki tipe data yang bersesuaian dengan *return type*-nya.

Saat menemui *statement* `return` pada fungsi, maka fungsi tersebut akan berhenti dari titik dimana `return` tersebut terdapat, kemudian kembali ke bagian kode yang memanggil fungsi tersebut.

Misal kita ingin mendapatkan hasil dari penjumlahan dua bilangan menggunakan fungsi bernama `jumlah()`.

```c
#include <stdio.h>
 
int jumlah(int a, int b);
 
int main()
{
    int x = 2, y = 3, hasil;
    hasil = jumlah(x, y);
    printf("%d\n", hasil);
    return 0;
}
 
int jumlah(int a, int b)
{
    int hasil = a;
    hasil += b;
    return hasil;
}
```

# Fungsi Rekursif

## Pengenalan Rekursi
**Rekursi** merujuk kepada definisi suatu hal yang dilakukan secara berulang-ulang.

![image](https://miro.medium.com/max/719/1*y3-7Dh1DIsm5Ut9OZjmXTg.jpeg)

Gambar diatas juga merupakan salah satu representasi definisi dari rekursi. Di dalam dunia pemrograman istilah rekursi digunakan untuk menggambarkan fungsi yang bersifat rekursif.

**Fungsi yang bersifat rekursif** adalah fungsi yang memanggil dirinya sendiri didalam fungsi tersebut.
Perhatikan contoh program di bawah:

```c
#include <stdio.h>
 
void rekursi(int n)
{
    printf("%d\n", n);
    rekursi(n+1);       // memanggil dirinya sendiri
}
 
int main()
{
    rekursi(1);
    return 0;
}
```

Fungsi `rekursi()` merupakan fungsi yang bersifat rekusif karena didalamnya memanggil fungsi `rekursi()` itu sendiri.

## *Recursive Case* dan *Base Case*
Program sebelumnya akan terus mencetak tanpa henti karena fungsi tersebut tidak tahu kapan dirinya harus berhenti untuk memanggil dirinya sendiri. Karena dari itu kita perlu _**base case**_ pada sebuah fungsi rekursif.

_**Base Case**_ adalah sebuah kasus atau kondisi yang kita berikan kepada sebuah fungsi rekursif untuk berhenti memanggil dirinya lagi atau disebut juga terminating condition.

_**Recursive Case**_ adalah kasus dimana sebuah fungsi diharuskan untuk memanggil dirinya sendiri, dalam kata lain sebuah fungsi tersebut belum mencapai _base case_-nya.

Kita ambil contoh fungsi rekursif untuk memangkatkan suatu bilangan bulat. Didefinisikan perpangkatan sebuah bilangan **a** pangkat **m** sebagai **`power(a, m)`**, berarti dapat dituliskan:

<a href="https://www.codecogs.com/eqnedit.php?latex=power(a,&space;m)=a\times&space;a\times&space;a\times&space;\cdots&space;(m-kali)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?power(a,&space;m)=a\times&space;a\times&space;a\times&space;\cdots&space;(m-kali)" title="power(a, m)=a\times a\times a\times \cdots (m-kali)" /></a>

Atau dapat didefinisikan sebagai fungsi rekursif:

<a href="https://www.codecogs.com/eqnedit.php?latex=power(a,&space;m)=a\times&space;power(a,m-1)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?power(a,&space;m)=a\times&space;power(a,m-1)" title="power(a, m)=a\times power(a,m-1)" /></a>

Dengan *base case*-nya adalah:

<a href="https://www.codecogs.com/eqnedit.php?latex=power(a,&space;0)=&space;1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?power(a,&space;0)=&space;1" title="power(a, 0)= 1" /></a>

Dapat diperhatikan bahwa *base case* dari fungsi `power(a, m)` adalah ketika `power(a, 0)` yang menghasilkan 1. Ketika sudah mencapai *base case*, maka tidak perlu melakukan pemanggilan fungsi itu lagi.

```c
#include <stdio.h>
 
int power(int a, int m)
{
    if (m == 0) return 1;       // base case
    return (a * power(a, m-1)); // recursive case
}
 
int main()
{
    printf("%d\n", power(2,3));
    return 0;
}
```

# Soal Latihan

## Soal 1

Buatlah program yang mengimplementasikan fungsi rekursif untuk menentukan nilai dari N! (N faktorial).

**Contoh Input**
```
5
```

**Contoh Output**
```
120
```

## Soal 2

Diberikan sebuah baris bilangan 1, 5, 14, 30, ... dst. Buatlah sebuah program yang mengimplementasikan fungsi rekursif untuk menentukan bilangan ke-n dari pola tersebut.

**Contoh Input**
```
2
```

**Contoh Output**
```
5
```

## Soal 3

Buatlah program yang mengimplementasikan fungsi untuk menentukan bilangan terbesar dan terkecil dari array A dengan N bilangan.

**Contoh Input**
```
5
1 2 3 4 5
```

**Contoh Output**
```
max: 5
min: 1
```

<!---
Diberikan suatu angka, pastikan apakah suatu angka tersebut dapat menyentuh angka 42 atau tidak, dengan ketentuan:
1. Jika angka itu genap, maka angka tersebut dikurangi setengahnya.
2. Jika angka itu bisa dibagi 3 atau 4, maka angka tersebut dikurangi dari hasil perkalian 2 digit terakhir
3. Jika angka itu bisa dibagi 5, maka angka itu dikurangi 42.

**Gunakan fungsi rekursif.**

**Input Format**

Baris pertama adalah T yang menunjukkan jumlah test case. Baris selanjutnya adalah sebuah angka sebanyak T.

**Output Format**

Jika bisa menyentuh angka 42, print "Bisa".
Jika tidak, print "Tidak".

**Sample Input**
```
1
250
```

**Sample Output**
```
Bisa
```

**Penjelasan**

Angka = 250
+ 250 bisa dibagi 5, maka 250 dikurangi 42 menjadi 208.
+ 208 angka genap, maka 208 dikurangi 104 menjadi 104.
+ 104 angka genap, maka 104 dikurangi 52 menjadi 52.
+ 52 bisa dibagi 4 maka 52 dikurangi (5*2) menjadi 42.
Karena sudah menyentuh 42 maka mengeluarkan output "Bisa"

**Constraints**

+ 1 ≤ T ≤ 5000
+ 1 ≤ N ≤ 1000000000
---!>

## Daftar Isi
- [Pointer](#pointer)
   + [Alamat Memori](#alamat-memori)
   + [Pengenalan Pointer](#pengenalan-pointer)
   + [Double Pointer](#double-pointer)
   + [Pointer dan Array](#pointer-dan-array)
   + [Pointer dan Fungsi](#pointer-dan-fungsi)
- [Struct](#struct)
   + [Pengenalan Struct](#pengenalan-struct)
   + [Deklarasi Struct](#deklarasi-struct)
   + [Variabel Struct](#variabel-struct)
   + [Akses Member Struct](#akses-member-struct)
   + [Array of Struct](#array-of-struct)
- [Soal Latihan](#soal-latihan)

***

# Pointer

## Alamat Memori

### Operator Address-Of (&)

Setiap variabel, fungsi, struct, ataupun objek lain yang dibuat dalam program mempunyai lokasi masing-masing pada memori. Alokasi setiap variabel disimpan dalam alamat memori tertentu. 

Misalnya:\
Terdapat variabel bernama `var`. Untuk mengetahui alamat memori dari variabel, digunakan **operator address-of (&)** di depan nama variabelnya.

```C
int var = 5;
printf("%d\n", var);
printf("%p\n", &var);
```

**Output**:
```
5
0x7fffdeb3ed84
```

Output bisa berbeda-beda di tiap eksekusi.\
**0x7fffdeb3ed84** merupakan alamat memori dari variabel `var`.

***

## Pengenalan Pointer 

Pointer adalah variabel spesial yang menampung alamat memori, bukan nilai seperti variabel biasa.

### Deklarasi Variabel Pointer 

Deklarasi variabel pointer menggunakan operator `*` di antara tipe data dan nama variabelnya.

```C
int *ptr;
```
atau
```C
int* ptr;
```
Kedua cara deklarasi di atas merupakan sintaks yang valid.

### Inisialisasi Variabel Pointer

Variabel `ptr` di atas adalah variabel pointer yang bertipe int. Variabel pointer menampung alamat memori. Inisialisasi variabel pointer harus berupa alamat memori, bisa dari variabel lain atau alokasi secara dinamis.

```C
int var = 55;
int *ptr = &var; // Inisialisasi menggunakan alamat dari var
```

Inisialisasi yang tidak sesuai akan menghasilkan error atau _undefined behaviour_.

```C
// ERROR
int *ptr  = 5;
// UNDEFINED BEHAVIOUR
int *ptr2 = 0x7fffdeb3ed84;
```

### Assignment Variabel Pointer
Cara melakukan assignment pada variabel pointer tidak sama dengan inisialisasinya.

```C
int var, *ptr;
var = 55;
ptr = &var; // Assignment pada variabel pointer menggunakan alamat dari var
```

Assignment tidak perlu menggunakan simbol * di depan nama variabelnya. Berbeda pada saat deklarasi yang mana kita perlu memberitahu compiler bahwa variabel tersebut adalah variabel pointer.

### Operator Dereference (*)

Operator dereference menggunakan simbol yang sama dengan simbol operator perkalian, yakni * (simbol asterisk). Namun, fungsinya sangat berbeda. Operator dereference digunakan untuk mengakses nilai yang ditunjuk (*pointed*) dari sebuah variabel pointer.

Untuk mengakses nilai dari sebuah variabel pointer, digunakan operator dereference di depan nama variabel pointer.

```C
int var  = 55;
int *ptr = &var;

printf("%d\n", *ptr);
*ptr = 20;

printf("%d\n", *ptr);
printf("%d\n", var);
```

**Output**
```C
55
20
20
```

Apa output dari program di bawah ini?
```C
#include <stdio.h>

int main(void)
{
    int x, y, z;
    int *ptr1, *ptr2;
    x = 5;
    y = 6;

    ptr1 = &x;
    ptr2 = &y;

    z = *ptr1 + *ptr2;
    printf("%d\n", z);
    
    return 0;
}
```

## Double Pointer

Variabel pointer juga dapat menunjuk variabel pointer lainnya. Hal ini disebut dengan **_double pointer_** (*pointer to pointer*). Untuk mendeklarasikan variabel _double pointer_, digunakan dua simbol *. Kegunaan paling umum dari variabel _double pointer_ adalah untuk membuat array dua dimensi secara dinamis.

```c
int **dbPtr;
```
Variabel `dbPtr` di atas menyimpan alamat memori dari variabel pointer lainnya.

```c
#include <stdio.h>

int main(void)
{
    int var = 23;
    int *ptr = &var;
    int **dbPtr = &ptr;

    printf("%d\n", **dbPtr);
    
    return 0;
}
```

## Pointer dan Array

Kita sudah mengetahui bahwa array adalah kumpulan data yang disusun secara sekuensial. Karena disusun secara sekuensial, alamat-alamat memori tiap elemen array juga tersusun secara berurutan.

![memory](https://github.com/AlproITS/DasarPemrograman/blob/master/img/memory.PNG)

Bagaimana jika kita ingin mengetahui alamat memori dari array?

```c
#include <stdio.h>

int main()
{
    int arr[5] = {1, 2, 3, 4, 5};
    int i;
    for (i = 0; i < 5; ++i) {
        printf("&arr[%d] => %p\n", i, &arr[i]);
    }
    printf("Address of arr => %p\n", arr);
    return 0;
}
```

**Output**
```
&arr[0] => 0x7fffe85f0520
&arr[1] => 0x7fffe85f0524
&arr[2] => 0x7fffe85f0528
&arr[3] => 0x7fffe85f052c
&arr[4] => 0x7fffe85f0530
Address of arr => 0x7fffe85f0520
```

Dapat diperhatikan bahwa alamat dari `&arr[0]` sama dengan alamat dari `arr`. Dari hal ini dapat diketahui bahwa nama array menunjuk ke elemen pertama dari array tersebut. Karena `&arr[0]` = `arr`, maka dapat disimpulkan bahwa `arr[0]` = `*arr`, atau nilai dari elemen pertama dapat diakses dengan `*arr` atau `*(arr + 0)`.

arr[0] = *(arr + 0)\
arr[1] = *(arr + 1)\
arr[2] = *(arr + 2)\
.\
.\
dst

**Kesimpulan**: Nama array merujuk pada alamat memori dari elemen pertama pada array.
Berbekal dari hal tersebut, maka kita dapat melakukan hal demikian.

```c
#include <stdio.h>

int main()
{
    int arr[5] = {1, 2, 3, 4, 5}, i;
    int *ptr = arr;

    for (i = 0; i < 5; ++i) {
        printf("%d ", *(ptr+i));
    }
    return 0;
}
```

**Output**
```
1 2 3 4 5
```

## Pointer dan Fungsi

Sebelumnya kita sudah mengetahui bahwa fungsi dapat menerima parameter sebagai input. Penggunaan-penggunaan parameter fungsi selama ini sebenarnya menggunakan konsep **_pass by value_**. Selain menggunakan cara itu, terdapat cara lain untuk _passing_ argumen pada fungsi.

<img src="https://blog.penjee.com/wp-content/uploads/2015/02/pass-by-reference-vs-pass-by-value-animation.gif">

### Pass by Value

**_Pass by Value_** berarti saat kita memasukkan (_passing_) argumen pada fungsi, nilai dari argumen tersebut akan disalin ke variabel yang berada pada parameter fungsi. Karena hanya nilainya saja yang diterima oleh fungsi, perubahan yang terjadi pada variabel parameter fungsi tidak akan berpengaruh terhadap variabel asalnya.

Contoh:
```c
#include <stdio.h>

void change(int a, int b)
{
    a = a + 5;
    b = b + 5;
}

int main()
{
    int x = 10, y = 6;
    change(x, y);
    printf("%d %d\n", x, y);

    return 0;
}
```

**Nilai pada variabel `x` dan `y` tidak berubah karena metode _passing_ yang digunakan adalah _Pass by Value_**.

### Pass by Address/Reference

Berbeda dengan sebelumnya, sesuai namanya, metode **Pass by Address** berarti argumen yang dimasukkan (_passing_) ke parameter fungsi adalah alamat memori variabel. **Segala perubahan yang terjadi pada variabel tersebut, juga mempengaruhi langsung ke variabel asalnya**. Hal ini terjadi karena argumennya adalah langsung berupa alamat memorinya.

```c
#include <stdio.h>

void change(int *a, int *b)
{
    *a = *a + 5;
    *b = *b + 5;
}

int main()
{
    int x = 10, y = 6;
    change(&x, &y);
    printf("%d %d\n", x, y);

    return 0;
}
```

Karena parameternya menerima alamat memori, maka variabel parameternya harus berupa pointer.

Passing array sebagai parameter fungsi juga dapat dilakukan dengan pointer. Segala perubahan pada array akan berpengaruh pada array asalnya.

```c
#include <stdio.h>

void printArr(int *arr)
{
    // ...
    // ...
}

int main()
{
    int num[5] = {1, 2, 3, 4, 5}, i;
    printArr(num);
    // ...
    // ...
    return 0;
}
```

# Struct

## Pengenalan Struct

Dalam bahasa C, struct adalah salah satu tipe data turunan atau bisa disebut juga **user defined data type** yang dapat mengelompokkan beberapa variabel di bawah satu nama. Tidak seperti array yang hanya dapat menyimpan elemen dengan tipe data sama, **struct dapat mengelompokkan elemen dengan tipe data yang berbeda-beda**.

Contoh:

<img src="https://github.com/AlproITS/DasarPemrograman/blob/master/img/struct.PNG" width="200px">

Perhatikan gambar di atas. Mahasiswa merupakan suatu entitas yang di dalamnya terdapat atribut-atribut berupa:
   + Nama
   + NRP
   + Umur
   + IPK
   + Semester
   + Status

Atribut-atribut inilah yang nantinya berperan sebagai member dari struct `Mahasiswa`.

### Deklarasi Struct

Seperti variabel, struct harus dideklarasikan terlebih dahulu sebelum bisa digunakan. Pendeklarasian struct menggunakan sintaks sebagai berikut.

```c
struct <nama_struct> {
    <tipe_data_member> <nama_member>;
    <tipe_data_member> <nama_member>;
    <tipe_data_member> <nama_member>;
    .
    .
    .
};
```

Berikut adalah contoh deklarasi struct berdasarkan kasus Mahasiswa di atas.

```c
struct Mahasiswa {
    char nama[100];
    char nrp[20];
    int umur;
    double ipk;
    int semester;
    int status;
};
```

### Variabel Struct

Setelah dideklarasikan, sebuah struct akan menjadi tipe data baru. Maka dalam kasus ini, struct `Mahasiswa` di sini menjadi tipe data baru dengan member-member berupa `nama`, `nrp`, `umur`, `ipk`, `semester`, dan `status`. Untuk membuat variabel dengan tipe data struct, dilakukan dengan sintaks berikut.

```c
struct <nama_struct> <nama_variabel>;
```

Contoh:
```c
struct Mahasiswa mhs1;
struct Mahasiswa mhs2;
```

Contoh di atas menunjukkan terdapat dua variabel `mhs1` dan `mhs2` bertipe struct `Mahasiswa`.

### Akses Member Struct

Lalu bagaimana cara untuk mengakses member dari variabel struct yang telah dibuat? Untuk mengakses member-member dari struct, digunakan operator dot (.) setelah nama variabelnya.

```c
<nama_variabel>.<member_struct>
```

Contoh:
```c
mhs1.umur = 19;
mhs1.semester = 3;

mhs2.umur = 20;
mhs2.semester = 5;
```

Contoh program untuk mendemonstrasikan Struct:
```c
#include <stdio.h>
#include <string.h>

struct Mahasiswa {
    char nama[100];
    char nrp[20];
    int umur;
    double ipk;
    int semester;
    int status;
};

int main(void)
{
    struct Mahasiswa mhs1;

    strcpy(mhs1.nama, "Ahmad");
    strcpy(mhs1.nrp, "05111940000012");
    mhs1.umur = 18;
    mhs1.ipk = 3.94;
    mhs1.semester = 3;
    mhs1.status = 1;

    printf("Nama\t: %s\n", mhs1.nama);
    printf("NRP\t: %s\n", mhs1.nrp);
    printf("Umur\t: %d\n", mhs1.umur);
    printf("IPK\t: %.2lf\n", mhs1.ipk);
    printf("Sem\t: %d\n", mhs1.semester);
    printf("Status\t: %s\n", (mhs1.status == 1 ? "Aktif" : "Tidak Aktif"));
    
    return 0;
}
```

### Array of Struct

Kita juga dapat membuat array dengan tipe data struct. Caranya sama persis dengan deklarasi array pada umumnya.

```c
#include <stdio.h>
struct Point {
    int x, y;
};

int main()
{
    struct Point arr[3];
    arr[0].x = 2, arr[0].y = 3;
    arr[1].x = 5, arr[1].y = 3;
    arr[2].x = 2, arr[2].y = 8;

    printf("%d %d\n", arr[0].x, arr[0].y);
    printf("%d %d\n", arr[1].x, arr[1].y);
    printf("%d %d\n", arr[2].x, arr[2].y);
    
    return 0;
}
```

# Soal Latihan

## Soal 1

Implementasikan fungsi bernama tambah berisi 3 parameter, di mana parameter pertama merupakan bilangan 1, parameter kedua merupakan bilangan 2, dan parameter terakhir adalah variabel tempat hasil output.

Contoh pemanggilan:
```c
int a = 1;
int b = 2;
int c;
tambah(a, b, &c);
printf(“%d”, c);
```

Output-nya:
```
3
```

## Soal 2
Buatlah struct untuk menyimpan data nilai UN mahasiswa yang berisi nama, nilai Matematika, nilai IPA, nilai Bahasa Indonesia, dan nilai Bahasa Inggris. Setelah itu buat program yang dapat memasukkan list data nilai UN lalu menampilkan data sesuai nama.

Keterangan: urutan pemasukan nilai adalah Matematika, IPA, Bahasa Indonesia, Bahasa Inggris. Berikut merupakan contoh input dan output. 4 kelompok data di awal merupakan jumlah data nilai UN yang akan dimasukkan. Angka 3 di akhir merupakan jumlah nama yang akan dicari.

Sample Input
```
4
Hope
100
90
20
90
Ricky
80
70
80
90
Maden
100
100
100
100
Tenten
90
80
99
100
3
Maden
Dennis
Tenten
```

Sample Output
```
Nilai Maden 
Matematika : 100
IPA : 100
Bahasa Indonesia : 100
Bahasa Inggris : 100
Nilai Dennis tidak ditemukan
Nilai Tenten
Matematika : 90
IPA : 80
Bahasa Indonesia : 99
Bahasa Inggris : 100
```

## Soal 3
Buatlah fungsi bernama **reverse()** untuk me-reverse array of integer menggunakan pointer. Fungsinya dapat digunakan seperti berikut.

```c
int arr[5]
.
.
//input

reverse(arr, 5);
.
.
//print isi arr

```

Sample Input:
```
5
8 4 2 3 1
```

Sample Output:
```
1 3 2 4 8
```

## Daftar Isi
- [Algoritma Sorting](#algoritma-sorting)
  + [Bubble Sort](#bubble-sort)
  + [Insertion Sort](#insertion-sort)
  + [Merge Sort](#merge-sort)
  + [Quick Sort](#quick-sort)
- [Algoritma Searching](#algoritma-searching)
  + [Linear Search](#linear-search)
  + [Binary Search](#binary-search)
- [Latihan](#latihan)

***

# Algoritma Sorting

## Bubble Sort

Algoritma **Bubble Sort** merupakan proses pengurutan yang secara berangsur-angsur berpindah ke posisi yang tepat, karena itulah dinamakan Bubble yang artinya gelembung. Algoritma ini akan mengurutkan data dari yang terbesar ke yang terkecil (_ascending_) atau sebaliknya (_descending_).

Secara sederhana, **algoritma Bubble Sort adalah pengurutan dengan cara pertukaran data dengan data di sebelahnya secara terus menerus hingga tidak ada lagi perubahan**. Bubble Sort adalah metode _sorting_ yang sederhana, namun merupakan metode pengurutan yang tidak efisien karena ketika mengurutkan data yang sangat besar akan sangat lambat prosesnya.

Sifat algoritma Bubble Sort adalah sebagai berikut:
1. Jumlah iterasi sama dengan banyaknya bilangan dikurang 1.
2. Di setiap iterasi, jumlah pertukaran bilangannya sama dengan jumlah banyaknya bilangan.
3. Dalam algoritma Bubble Sort, meskipun deretan bilangan tersebut sudah terurut, proses _sorting_ akan tetap dilakukan.
4. Tidak ada perbedaan cara yang berarti untuk teknik algoritma Bubble Sort _ascending_ dan _descending_.

![bubble](https://github.com/AlproITS/DasarPemrograman/blob/master/img/bubblesort.PNG)

**Implementasi Bubble Sort**:
```c
void swap(int *xp, int *yp) {
   int temp = *xp;
   *xp = *yp;
   *yp = temp;
}

void bubbleSort(int arr[], int n) {
   int i, j, swapped;        // dioptimasi dengan bool `swapped`:
   for (i = 0; i < n-1; i++) {
      swapped = 0;
      for (j = 0; j < n-i-1; j++) {
         if (arr[j] > arr[j+1]) {
            swap(&arr[j], &arr[j+1]);
            swapped = 1;
         }
      }
      if (swapped == 0)
         break;
   }
}
```

## Insertion Sort

**Insertion Sort** merupakan salah satu jenis sort yang mirip seperti saat kalian melakukan pengurutan kartu remi di tangan. Algoritma ini dua elemen data pertama, mengurutkannya, kemudian mengecek elemen data berikutnya satu persatu dan membandingkannya dengan elemen data yang telah diurutkan. Ide dasar dari algoritma ini adalah mencari tempat yang “tepat” untuk setiap elemen array.

Secara umum, langkah-langkah algoritma insertion sort adalah sebagai berikut.
1. Ambil elemen dari array ke-i.
2. Taruh di urutan sebelumnya ( arr[ …i-1] ) yang telah diurutkan di tempat yang sesuai.

![insertion](https://github.com/AlproITS/DasarPemrograman/blob/master/img/insertionsort.PNG)

**Implementasi Insertion Sort**:
```c
void insertionSort(int arr[]. int n) {
   int i, key, j;
   for (i = 1; i < n; i++) {
      key = arr[i];
      j = i-1;
    
      while (j >= 0 && arr[j] > key) {
         arr[j+1] = arr[j];
         j = j-1;
      }
      arr[j+1] = key;
   }
}
```

## Merge Sort

**Merge Sort** adalah algoritma sorting yang dilakukan secara rekursif dengan membagi array menjadi 2 bagian, melakukan merge-sort pada 2 bagian tersebut, lalu melakukan merge pada kedua array tersebut.

Secara formal, proses merge sort dapat dituliskan sebagai berikut:
```
Sort(L,R):

If(R > L):

  1. M = (L + R) / 2
  2. Sort(L,M)
  3. Sort(M + 1,R)
  4. Merge(L,R)
```

**Penjelasan lebih detail dan contoh implementasi**: [https://www.interviewbit.com/tutorial/merge-sort-algorithm/](https://www.interviewbit.com/tutorial/merge-sort-algorithm/)

Contoh alur rekursi untuk Merge Sort pada array dengan 8 elemen:

![merge](https://github.com/AlproITS/DasarPemrograman/blob/master/img/mergesort.PNG)

Pada setiap tahap, akan dilakukan proses _merge_. Proses _merge_ dilakukan dengan mengurutkan secara naif dengan memanfaatkan fakta bahwa kedua array hasil partisi sudah terurut.

Karena setiap kali rekursi ukuran array menjadi setengahnya, maka kedalaman maksimal rekursi adalah **log2(N)**.

Karena di setiap tahap rekursi total proses _merge_ yang dilakukan ada sebanyak N, maka total kompleksitas pengurutan menggunakan Merge Sort adalah **N log2(N)**.

## Quick Sort

Mirip seperti Merge Sort, **Quick Sort** adalah algoritma sorting yang dilakukan secara rekursif dan menggunakan prinsip Divide and Conquer.

Secara formal, proses Quick Sort dapat dituliskan sebagai berikut:
```
Sort(L,R)

If (R > L):

  1. M = Partisi(L,R). //M adalah index yang posisinya sudah fix.
  2. Sort(L,M - 1)
  3. Sort(M + 1,R)
```

Sedangkan untuk bagian partisi dapat dituliskan sebagai berikut:
```
Partisi(L,R):

  1. Pivot = arr[L]
  2. storeIndex = L + 1
  3. Iterasi i dari L + 1 sampai R, jika arr[i] < pivot, lanjut ke step 4.
  4. swap(arr[i],arr[storeIndex])
  5. storeIndex = storeIndex + 1
  6. Jika i masih kurang dari atau sama dengan R, kembali ke step 3. Jika tidak, lanjut ke step 7
  7. swap(arr[L],arr[storeIndex - 1])
  8. Return storeIndex - 1
```

Terkait proses partisi, terdapat berbagai cara dalam pemilihan pivot. Bisa saja menggunakan data paling kiri (seperti di atas), data paling kanan, atau data _random_, tergantung implementasi masing-masing.

**Penjelasan lebih detail dan contoh implementasi**: [https://www.interviewbit.com/tutorial/quicksort-algorithm/](https://www.interviewbit.com/tutorial/quicksort-algorithm/)

---

Jika dirata-rata, total kompleksitas dari Quick Sort adalah **O(N log2(N))**. Meskipun begitu, kompleksitas terburuk dari Quick Sort adalah **O(N2)**. Proses partisi dengan cara memilih index random sebagai pivot terbukti cukup efisien untuk membuat **Quick Sort** dilakukan dalam kompleksitas **O(N log2(N))**.

Merge Sort dan Quick Sort adalah algoritma _sorting_ yang paling umum dipakai karena memiliki efisiensi yang sangat baik meskipun terdapat algoritma yang lebih efisien seperti Radix Sort. Sedangkan untuk Bubble Sort dan Insertion Sort hampir tidak pernah dipakai. Algoritma tersebut sebaiknya hanya dipelajari untuk pengetahuan saja.

Di antara Merge Sort dan Quick Sort, penggunaan Quick Sort sering kali lebih dipilih dikarenakan Quick Sort adalah algoritma pengurutan yang bersifat _in-place_ yang berarti tidak membutuhkan memori tambahan dalam implementasinya, tidak seperti Merge Sort yang membutuhkan memori tambahan dengan ukuran yang linear terhadap array yang akan di-_sort_.


# Algoritma Searching

## Linear Search

Algoritma searching yang paling mudah untuk dipahami dan diimplementasikan adalah **Linear Search** atau biasa juga disebut dengan **Sequential Search**. Linear Search bekerja dengan melakukan pengecekan kepada semua elemen yang ada.

Secara garis besar, cara kerja Linear Search adalah:
1. Memeriksa item satu per satu.
2. Apabila ditemukan, maka “ketemu”.
3. Jika sampai akhir belum ditemukan, maka item yang dicari tidak ada.

**Implementasi Linear Search**
```c
int linearSearch(int arr[], int n, int item) {
   int i;
   for(i = 0; i < n; ++i) {
      if(item == arr[i])
         return 1;
   }
   return -1;
}
```

## Binary Search

**Binary Search** adalah teknik pencarian di mana untuk setiap iterasinya kita membagi _space_ pencarian menjadi hanya setengah dari _space_ pencarian awal hingga kita menemukan yang kita cari.

Untuk menerapkan teknik ini, kita harus memastikan bahwa data yang kita punya memiliki properti monoton naik atau turun ([https://en.wikipedia.org/wiki/Monotonic_function](https://en.wikipedia.org/wiki/Monotonic_function)).

![functions](https://github.com/AlproITS/DasarPemrograman/blob/master/img/functions.PNG)

> Gambar kiri dan tengah memiliki properti monoton serta gambar kanan tidak.

### Contoh 1

Ada array ukuran N (N <= 10^5), elemennya bisa sampai 10^9, arraynya sorted secara _ascending_.\
Ada Q query (Q <= 10^5). Tiap query dikasih angka K, jawab kalau K ada di array atau tidak.

**Solusi**\
![meme](https://github.com/AlproITS/DasarPemrograman/blob/master/img/meme-linser1.PNG)
![meme](https://github.com/AlproITS/DasarPemrograman/blob/master/img/meme-linser2.PNG)
![meme](https://github.com/AlproITS/DasarPemrograman/blob/master/img/meme-linser3.PNG)

Kata kunci: **Sorted**\
Karena arraynya _sorted_, berarti array tersebut memiliki properti monoton.

**Contoh**\
[2,3,8,10,13,17,28,35]

Cukup jelas kalau array-nya monoton. Sekarang bagaimana melakukan Binary Search-nya?

Misalkan kita mau mengecek apakah angka 13 ada di array atau tidak. (i.e.: target = 13)

1. _Space_ pencarian kita adalah index [1,8].
2. Sekarang kita bagi array jadi 2 bagian, index [1,4] dan index [5,8]. Untuk tau target ktia ada di array pertama atau kedua, kita tinggal mengecek nilai tengah dari _space_ pencarian kita saat ini yaitu di index **(1 + 8) / 2 = 4**.
   > Ini dibulatkan ke bawah karena index 4,5 tidak ada 🧐
3. Array pada index 4 bernilai 10. Karena kita tau bahwa array-nya _sorted_ secara _ascending_, berarti **index dari elemen 13 pasti berada di kanannya**.
4. Sekarang _space_ dari pencarian kita adalah index[5,8].
5. Bagi array menjadi 2 bagian lagi, [5,6] dan [7,8]. Lalu cek tengahnya lagi yaitu di index **(5 + 8) / 2 = 6**.
6. Array pada index 6 bernilai 17. Karena kita tahu bahwa array-nya _sorted_ secara _ascending_, berarti **index dari elemen 13 pasti berada di kirinya**.
7. Sekarang _space_ dari pencarian kita adalah index[5,5].
8. Karena hanya tinggal tersisa 1 index, **kita hanya perlu mengecek apakah index 5 bernilai 13 atau tidak**.

**Visualisasi dan contoh implementasi**: [https://csacademy.com/lesson/binary_search](https://csacademy.com/lesson/binary_search)

Perhatikan bahwa pada proses pencarian, kita selalu membagi _space_ pencarian kita menjadi setengahnya. Maka dari itu, pada kasus terburuknya, iterasi akan dilakukan sebanyak **log2(N)** kali.

### Contoh 2

Ada N segi empat berukuran a x b. Segi empatnya tidak dapat diputar. Tentukan ukuran persegi terbesar yang bisa memuat semua segi empat tadi.

**Solusi**

Pengisian segi empat yang optimal adalah seperti berikut.

![solusi](https://github.com/AlproITS/DasarPemrograman/blob/master/img/binser.PNG)

Dengan begitu, kita dapat membuat sebuah fungsi sebagai berikut:

<a href="https://www.codecogs.com/eqnedit.php?latex=f(x)&space;=&space;1,&space;jika&space;\frac{x}{a}&space;\times&space;\frac{x}{b}&space;\geq&space;n" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f(x)&space;=&space;1,&space;jika&space;\frac{x}{a}&space;\times&space;\frac{x}{b}&space;\geq&space;n" title="f(x) = 1, jika \frac{x}{a} \times \frac{x}{b} \geq n" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=f(x)&space;=&space;0,&space;jika&space;\&space;sebaliknya" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f(x)&space;=&space;0,&space;jika&space;\&space;sebaliknya" title="f(x) = 0, jika \ sebaliknya" /></a>

Dapat dilihat bahwa jika untuk suatu K, nilai f(K)= 1, maka pasti nilai **f(K + 1) = 1**. Yang artinya fungsi tersebut memiliki properti **monoton**.

Sekarang, kita hanya perlu mencari nilai K terkecil sehingga nilai **f(K) = 1**.

**Contoh implementasi**
```c
bool f(int k, int a, int b, int n) {
   return ((k/a) * (b/a) >= n);
}

int binser(int a, int b, int n) {
   int l = 1;
   int r = 100000;
   while (r - l > 1) {
      int mid = (l + r) >> 1;
      bool can = f(mid);
      if(can)
         r = mid;
      else
         l = mid + 1;
   }
   if (can(l))
      return l;
   else
      return r;
}
```

# Latihan

### Soal 1: [Binary Search - Sorted](https://tlx.toki.id/problems/impl-search/B) (Straight Forward)

### Soal 2: [Binary Search](https://tlx.toki.id/problems/impl-search/C) (Straight Forward)

### Soal 3: [Lower Upper Bound](https://tlx.toki.id/problems/impl-search/D) (Straight Forward)

### Soal 4: [Hamburgers](https://codeforces.com/problemset/problem/371/C)
> Mirip dengan [Contoh 2](#contoh-2), tinggal cari fungsinya

### Soal 5: [Vasya and String](https://codeforces.com/problemset/problem/676/C)
> Hint: Subarray itu S[L..R], coba fix L/R, cari pasangan maksimalnya pake binser

### Soal 6: [Penentuan Permainan](https://www.hackerrank.com/contests/quadrathlon-competitive-programming/challenges/penentuan-permainan)
> Bisa pakai rumus, tapi kalo bisa ga pake hitung-hitungan, kenapa harus pake? ☺