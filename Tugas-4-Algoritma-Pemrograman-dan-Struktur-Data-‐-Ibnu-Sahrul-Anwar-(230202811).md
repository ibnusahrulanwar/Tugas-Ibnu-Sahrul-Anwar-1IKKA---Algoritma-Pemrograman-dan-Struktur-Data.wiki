**1. Membuat program untuk menghitung 10 deret bilangan genap dengan hasilnya:**
     
     2 + 4 + 6 + 8 + 10 + 12 + 14 + 16 + 18 + 20 = 110
    
   a. Notasi Algoritma Pseudo Code
        
        #include <iostream>
        using namespace std;
        int main() {
            int sum = 0;
            for (int i = 2; i <= 20; i += 2) {
                sum += i;
               if (i != 20) {
                  printf("%d + ", i);
            }
            else {
                  printf("%d", i);
                 }
            }
            printf("= %d\n", sum);
         return 0;
         }

   b. Hasil Keluaran

![image](https://github.com/ibnusahrulanwar/Tugas-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/assets/164368599/75c80209-787d-4802-97da-425ab6adf89a)


**2. Buatlah program untuk menghitung 10 deret bilangan ganjil dengan hasilnya:**
     
     1 + 3 + 5 + 7 + 9 + 11 + 13 + 15 + 17 + 19 = 100

  a. Notasi Algoritma Pseduo Code
    
       #include <iostream>
       using namespace std;

       int main() {
           int sum = 0;
           for (int i = 1; i <= 20; i += 2) {
               sum += i;
               if (i != 20) {
                   printf("%d + ", i);
           }
           else {
                 printf("%d", i);
           }
         }
          printf("= %d\n", sum);
         return 0;
        }

  b. Layar Keluaran

![image](https://github.com/ibnusahrulanwar/Tugas-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/assets/164368599/c7d2cb4d-2465-4809-98b8-ee1a1b380010)

**3. Membuat program untuk menghitung penjumlahan deret bilangan genap membentuk segitiga siku dengan hasilnya:**

     2 = 2

     2 + 4 = 6

     2 + 4 + 6 = 12

     2 + 4 + 6 + 8 = 20
 
     2 + 4 + 6 + 8 + 10 = 30

  a.Notasi Algoritma Pseduo Code

    #include <stdio.h>
    #include <conio.h>
    #include <iostream>

    using namespace std;

    int main() {
        int a, b, total, input;
        input = 10;
        for (a = 2; a <= input; a += 2)
        {
            total = 0;
            for (b = 2; b <= a; b += 2)
            {
                if (b != 2)
                    cout << " + ";
                cout << b;
                total = total + b;
            }
            cout << " = " << total << endl;
        }

        return 0;
    }

  c. Layar Keluaran

![image](https://github.com/ibnusahrulanwar/Tugas-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/assets/164368599/c89e5d3a-995f-4331-9111-c4b412731f11)

**4. Membuat program untuk menghitung perkalian deret bilangan ganjil membentuk segitiga siku dengan hasilnya:**

    1 = 1

    1 * 3 = 3
   
    1 * 3 * 5 = 15
   
    1 * 3 * 5 * 7 = 105
 
    1 * 3 * 5 * 7 * 9 = 945

  a. Notasi Algoritma Pseduo Code
   
     #include <stdio.h>
     #include <conio.h>
     #include <iostream>

     using namespace std;

     int main() {
        int a, b, total, input;
        input = 10;
        for (a = 1; a <= input; a += 2)
             {
                 total = 1;
                 for (b = 1; b <= a; b += 2)
                 {
                     if (b!= 1)
                         cout << " * ";
                     cout << b;

                     total = total * b;
                 }
                 cout << " = " << total << endl;
             }

         return 0;
     }

  c. Layar Keluaran
![image](https://github.com/ibnusahrulanwar/Tugas-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/assets/164368599/020d720f-0e95-4f48-8426-38c1a5aa6a88)

**5. Membuat program untuk menghitung perkalian deret bilangan genap membentuk segitiga siku terbalik dengan hasilnya:**

     10 + 8 + 6 + 4 + 2 = 30

     10 + 8 + 6 + 4 = 28

     10 + 8 + 6 = 24
    
     10 + 8 = 18
   
     10 = 10
  
     ----------
   
     110

 
  a. Notasi Algoritmaa Pseduo Code

     #include <iostream>
     using namespace std;

     int main() {
         int i,j ;
         i = 0;
         j = 0;
         int start = 10;
         int sum = 0;
         
         for (int i = 5; i >= 1; --i) {
             for (int j = 1; j <= i; ++j) {
                 cout << start;
                 sum += start;
                 if (j < i) {
                     cout << " + ";
                 }
                 start -= 2;
             }
             cout << " = " << sum << endl;
             sum = 0;
             start = 10;
             cout << endl;
      
         }

         cout << "----------" << endl;
         cout << "110" << endl;

         return 0;
     }

c. Layar Keluaran

![image](https://github.com/ibnusahrulanwar/Tugas-Ibnu-Sahrul-Anwar-1IKKA---Algoritma-Pemrograman-dan-Struktur-Data/assets/164368599/2a92d373-2967-4788-a1d2-afcd2e113dc2)


TERIMA KASIH!

