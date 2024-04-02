CASE 1

Notasi Algoritma Naratif Deskriptif dan Flowchart
[Tugas 2 Case 1 - Program Menghitung Nilai Rata-rata Seorang Siswa.docx](https://github.com/ibnusahrulanwar/Tugas-1-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/files/14841259/Tugas.2.Case.1.-.Program.Menghitung.Nilai.Rata-rata.Seorang.Siswa.docx)

Notasi Algoritma Pseudo Code

#include <iostream>
#include <conio.h>
#include <cstdlib>

using namespace std;

int main() {
	
	float NilaiTugasI, NilaiTugasII, NilaiTugasIII, Ratarata ;
	string Nim, Nama;

	cout << " PROGRAM HITUNG NILAI RATA-RATA " << endl;

	cout << " Nim Siswa          : ";
	cin >> Nim;
	cout << " Nama Siswa         : ";
	cin >> Nama;
	cout << "Nilai Tugas I       : ";
	cin >> NilaiTugasI;
	cout << "Nilai Tugas II      : ";
	cin >> NilaiTugasII;
	cout << "Nilai Tugas III     : ";
	cin >> NilaiTugasIII;
	
	Ratarata = (NilaiTugasI + NilaiTugasII + NilaiTugasIII) / 3;

	cout << endl;

	system("cls"); 
	cout << " Nim " << Nim << " yang bernama " << Nama << endl;
	cout << " Memperoleh nilai rata-rata " << Ratarata << " dari hasil tugas yang diikutinya. " << endl;

	return 0;


Hasil Layar Masukan

<img width="960" alt="Layar Masukan Case 1" src="https://github.com/ibnusahrulanwar/Tugas-1-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/assets/164368599/462df57c-2b8d-453c-8228-55a9613349d4">

HAsil Layar Keluaran

<img width="960" alt="Layar Keluaran Case 1" src="https://github.com/ibnusahrulanwar/Tugas-1-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/assets/164368599/a2f61713-df01-4a83-990f-52ac7cb101bc">

