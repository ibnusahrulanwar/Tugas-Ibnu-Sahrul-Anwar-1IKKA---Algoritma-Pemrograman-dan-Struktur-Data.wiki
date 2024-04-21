**MEMBUAT PROGRAM UNTUK MENGHITUNG NILAI RATA-RATA NILAI SEORANG SISWA**

A. Notasi Algoritma Naratif Deskriptif dan Flowchart

[Tugas 3 - Program Menghitung Nilai Rata-rata Seorang Siswa.docx](https://github.com/ibnusahrulanwar/Tugas-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/files/15050560/Tugas.3.-.Program.Menghitung.Nilai.Rata-rata.Seorang.Siswa.docx)

B. Notasi Algoritma Pseudo Code

#include <iostream>
#include <conio.h>
#include <cstdlib>

using namespace std;

int main() {

	float Np1 , Np2, Np3, Nr;
	string Nama, Juara;

	cout << " PROGRAM HITUNG NILAI RATA-RATA " << endl;

	cout << " Nama Siswa : ";
	cin >> Nama;
	cout << "Nilai Pertandingan I   : ";
	cin >> Np1 ;
	cout << "Nilai Pertandingan II  : ";
	cin >> Np2 ;
	cout << "Nilai Pertandingan III : ";
	cin >> Np3 ;

	Nr = ( Np1 + Np2 + Np3 ) / 3;
	if (Nr > 80) {
		Juara = "I";
	}
	else if (Nr > 75) { Juara = "II"; }
	else if (Nr > 65) { Juara = "III"; }
	else if (Nr < 65) { Juara = "tidak mendapat juara"; }

	cout << endl;

	system("cls");
	cout << " Siswa yang bernama " << Nama << endl;
	cout << " Memperoleh nilai rata-rata " << Nr << " dan menjadi juara ke-" << Juara << " dari hasil perlombaan yang diikutinya. " << endl;

	return 0;
}

C. Layar Masukan

![Screenshots Layar Masukan](https://github.com/ibnusahrulanwar/Tugas-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/assets/164368599/83b57389-8ddf-463f-95e6-b0d2b90d1920)

D. Layar Keluaran

![Screenshots Layar Keluaran](https://github.com/ibnusahrulanwar/Tugas-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/assets/164368599/a22a8240-ef73-4f1e-981b-fb24aedb9d64)

Terima kasih.