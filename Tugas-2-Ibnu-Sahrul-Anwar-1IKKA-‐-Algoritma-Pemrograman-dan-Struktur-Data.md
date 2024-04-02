**CASE 1 PROGRAM MENGHITUNG NILAI RATA RATA SEORANG SISWA**

A. Notasi Algoritma Naratif Deskriptif dan Flowchart

[Tugas 2 Case 1 - Program Menghitung Nilai Rata-rata Seorang Siswa.docx](https://github.com/ibnusahrulanwar/Tugas-1-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/files/14841259/Tugas.2.Case.1.-.Program.Menghitung.Nilai.Rata-rata.Seorang.Siswa.docx)

B. Notasi Algoritma Pseudo Code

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

}

C. Hasil Layar Masukan

<img width="960" alt="Layar Masukan Case 1" src="https://github.com/ibnusahrulanwar/Tugas-1-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/assets/164368599/462df57c-2b8d-453c-8228-55a9613349d4">

D. Hasil Layar Keluaran

<img width="960" alt="Layar Keluaran Case 1" src="https://github.com/ibnusahrulanwar/Tugas-1-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/assets/164368599/a2f61713-df01-4a83-990f-52ac7cb101bc">




**CASE 2 MENGHITUNG NILAI AKHIR SEORANG SISWA**

A. Notasi Algoritma Naratif Deskriptif dan Flowchart 

[Tugas 2 Case 2 - Program Hitung Nilai Akhir.docx](https://github.com/ibnusahrulanwar/Tugas-1-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/files/14841349/Tugas.2.Case.2.-.Program.Hitung.Nilai.Akhir.docx)

B. Notasi Algoritma Pseudo Code

#include <iostream>
#include <conio.h>
#include <cstdlib>

using namespace std;

int main() {
	string nama;
	int NKeaktifan, NTugas, NUjian;
	float NAkhir, NMKeaktifan, NMTugas, NMUjian;

	cout << "PROGRAM HITUNG NILAI AKHIR" << endl;
	cout << "Nama Siswa :";
	cin >> nama;

	cout << "Nilai Keaktifan :";
	cin >> NKeaktifan;

	cout << "Nilai Tugas :";
	cin >> NTugas;

	cout << "Nilai Ujian :";
	cin >> NUjian;

	NMKeaktifan = 20 * NKeaktifan / (float)100;
	NMTugas = 50 * NTugas / (float)100;
	NMUjian = 30 * NUjian / (float)100;
	NAkhir = NMKeaktifan + NMTugas + NMUjian;

	system("cls");

	cout << " Siswa yang bernama " << nama << endl;
	cout << " Dengan Nilai Presentasi Yang dihasilkan. " << endl;
	cout << " Nilai Keaktifan * 20% :" << NMKeaktifan << endl;
	cout << " Nilai Tugas * 50%     :" << NMTugas << endl;
	cout << " Nilai Ujian * 30%     :" << NMUjian << endl << endl;

	cout << " Jadi Siswa yang bernama " << nama;
	cout << " memperoleh nilai akhir sebesar " << NAkhir;

	return 0;

}

C. Hasil Layar Masukan

<img width="960" alt="Layar Masukan Case 2" src="https://github.com/ibnusahrulanwar/Tugas-1-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/assets/164368599/149b4767-0ce8-47ba-97de-4f37a205ede3">

D. Hasil Layar Keluaran

<img width="960" alt="Layar Keluaran Case 2" src="https://github.com/ibnusahrulanwar/Tugas-1-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/assets/164368599/eb10f32d-7de5-4377-b48d-e2f8052ad423">

TERIMA KASIH!

