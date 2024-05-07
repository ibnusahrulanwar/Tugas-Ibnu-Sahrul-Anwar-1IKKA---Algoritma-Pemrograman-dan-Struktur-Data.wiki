**Membuat Program Algoritma Sorting Data dengan Bubble Sort**

**A. Notasi Algortima Pseudo Code**

     #include <iostream>
     using namespace std;
     
     void tukardata(int* a, int* b) {
	     int temp = *a;
	     *a = *b;
	     *b = temp;
     }
     
     void bubblesort(int data[], int n) {
	     for (int i = 0; i < n; i++){
		     for (int j = i + 1; j < n; j++) {
			     if (data[i] > data[j]) {
				     tukardata(&data[i], &data[j]);
			     }
		     }
	     }
     }
     
     int main() {
	     int data[10], n, j;
     
	     cout << "\t Mengurutkan Data Dengan Algoritma Bubble Sort\n\n";
	     cout << "Masukkan panjang array : ";
	     cin >> n;
	     
	     cout << "Masukan elemen-elemen array :";
	     for (int i = 0; i < n; i++) {
		     cout << " ";
		     cin >> data[i];
	     }
     
	     cout << "\n Data sebelum diurutkan : ";
	     for (int i = 0; i < n; i++) {
		     cout << data[i] << " ";
	     }
     
	     bubblesort(data, n);
	     cout << " \n Data setelah diurutkan : ";
	     for (int i = 0; i < n; i++) {
		     cout << data[i] << " ";
	     }
     
	     return 0;
     }

**B. Hasil Keluaran**

![image](https://github.com/ibnusahrulanwar/Tugas-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/assets/164368599/d0ccab4d-06e2-4a6c-9f17-842b86fff175)
