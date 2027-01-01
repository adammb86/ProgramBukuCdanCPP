# Program Buku C dan C++

Kumpulan program dari buku "Pemrograman C & C++" karangan Adam Mukharil Bachtiar, Edisi Revisi 1.

## Isi repo

Folder `Bahasa C/` dan `Bahasa C++/` berisi program yang sama dalam dua bahasa. Nomor program mengikuti nomor di buku, misalnya `Bahasa C/Bab 8/Program 8.1/contoharray.c`.

| Bab | Isi |
| --- | --- |
| 2 | Program pertama |
| 3 | Tipe data, variabel, dan operator |
| 4 | Input dan output |
| 5 | Percabangan |
| 6 | Perulangan |
| 7 | Fungsi dan rekursi |
| 8 | Array dan matriks |
| 9 | Struct |
| 10 | String |
| 11 | Pointer |
| 12 | File |

## Cara menjalankan di Windows

1. Unduh repo ini dari tombol **Code > Download ZIP**, lalu ekstrak.
2. Buka file `.c` atau `.cpp` di [Dev-C++](https://www.bloodshed.net/) atau editor C/C++ lain.
3. Di Dev-C++, pilih **Execute > Compile & Run**.

## Cara menjalankan di macOS atau Linux

Sebagian besar program bisa dikompilasi dengan GCC:

```bash
git clone https://github.com/adammb86/ProgramBukuCdanCPP.git
cd ProgramBukuCdanCPP
gcc "Bahasa C/Bab 8/Program 8.1/contoharray.c" -o program
./program
```

Untuk C++, pakai `g++`.

Program yang memakai `conio2.h`, serta fungsi seperti `strupr` dan `strrev`, hanya bisa dikompilasi di Windows. `conio2.h` perlu dipasang terpisah di Dev-C++.

## Repo terkait

Kumpulan lain dari buku yang sama, lengkap dengan file proyek Dev-C++, ada di [ProgramBukuC](https://github.com/adammb86/ProgramBukuC).
