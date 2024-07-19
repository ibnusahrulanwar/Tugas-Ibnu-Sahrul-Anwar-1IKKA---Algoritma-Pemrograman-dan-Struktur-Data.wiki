A.Notasi Algoritma Naratif Deskriptif dan Flowchart

  [Program Pengelolaan Daftar Kontak.docx](https://github.com/user-attachments/files/16310501/Program.Pengelolaan.Daftar.Kontak.docx)

B.Flowchart
  
![Flowchart Program Pengelola Kontak](https://github.com/user-attachments/assets/f80009fe-c674-4de4-ab53-a384b24810e8)

C.Notasi Algoritma Pseudo Code

     #include <iostream>
     #include <string>
     #include <vector>
     #include <fstream> 
     
     using namespace std;
     
     // Struktur data untuk mempresentasikan satu kontak
     struct Kontak {
         int id;
         string nama;
         string nomorTelepon;
         string email;
     };
     
     // Variabel global untuk menyimpan daftar kontak
     vector<Kontak> daftarKontak; 
     
     // Fungsi untuk memuat kontak dari file kontak.txt
     void loadKontak() { 
         ifstream file("kontak.txt");
         if (file.is_open()) {
             string line;
             while (getline(file, line)) { 
                 Kontak kontak; 
                 // Memisahkan data berdasarkan koma
                 size_t pos = line.find(",");
                 kontak.id = stoi(line.substr(0, pos)); // Mengambil id
                 line.erase(0, pos + 1); // Menghapus bagian id dan koma
                 pos = line.find(",");
                 kontak.nama = line.substr(0, pos); // Mengambil nama
                 line.erase(0, pos + 1); // Menghapus bagian nama dan koma
                 pos = line.find(",");
                 kontak.nomorTelepon = line.substr(0, pos); // Mengambil nomor telepon
                 line.erase(0, pos + 1); // Menghapus bagian nomor telepon dan koma
                 kontak.email = line; // Sisa adalah email
                 daftarKontak.push_back(kontak); // Memasukkan kontak ke dalam daftar
             }
             file.close();
         }
     }
     
     // Fungsi untuk menyimpan kontak ke dalam file kontak.txt
     void saveKontak() { 
         ofstream file("kontak.txt"); 
         if (file.is_open()) { 
             for (int i = 0; i < daftarKontak.size(); i++) { 
                 file << daftarKontak[i].id << "," << daftarKontak[i].nama << ","
                     << daftarKontak[i].nomorTelepon << "," << daftarKontak[i].email << endl; 
             }
             file.close();
         }
     }
     
     // Fungsi untuk menambahkan kontak baru ke dalam daftar kontak
     void tambahKontak() { 
         Kontak kontakBaru; 
         kontakBaru.id = daftarKontak.size() + 1; // Membuat id baru secara otomatis
        
         cout << "Masukkan nama: ";
         getline(cin, kontakBaru.nama); // Memasukkan nama dari input pengguna
         cout << "Masukkan nomor telepon: ";
         getline(cin, kontakBaru.nomorTelepon); // Memasukkan nomor telepon dari input pengguna
         cout << "Masukkan email: ";
         getline(cin, kontakBaru.email); // Memasukkan email dari input pengguna
         daftarKontak.push_back(kontakBaru); // Menambahkan kontak baru ke dalam daftar kontak 
         cout << "Kontak berhasil ditambahkan!" << endl;
     }
     
     // Fungsi untuk mengedit kontak yang ada berdasarkan id
     void editKontak() { 
         int idKontak;
         cout << "Masukkan id kontak yang ingin diedit: "; 
         cin >> idKontak; // Memasukkan id kontak yang ingin diedit
         cin.ignore(); // Mengabaikan newline dari input sebelumnya
         for (int i = 0; i < daftarKontak.size(); i++) {
             if (daftarKontak[i].id == idKontak) {
                 cout << "Masukkan nama baru: ";
                 getline(cin, daftarKontak[i].nama); // Memasukkan nama baru dari input pengguna
                 cout << "Masukkan nomor telepon baru: ";
                 getline(cin, daftarKontak[i].nomorTelepon); // Memasukkan nomor telepon baru dari input pengguna
                 cout << "Masukkan email baru: ";
                 getline(cin, daftarKontak[i].email); // Memasukkan email baru dari input pengguna
                 cout << "Kontak berhasil diedit!" << endl;
                 return;
             }
         }
         cout << "Kontak tidak ditemukan!" << endl;
     } 
     
     // Fungsi untuk menghapus kontak berdasarkan id
     void hapusKontak() { 
         int idKontak; 
         cout << "Masukkan id kontak yang ingin dihapus: "; 
         cin >> idKontak; // Memasukkan id kontak yang ingin dihapus
         cin.ignore(); // Mengabaikan newline dari input sebelumnya
         for (int i = 0; i < daftarKontak.size(); i++) {
             if (daftarKontak[i].id == idKontak) {
                 daftarKontak.erase(daftarKontak.begin() + i); // Menghapus kontak dari daftar
                 cout << "Kontak berhasil dihapus!" << endl;
                 return;
             }
         }
         cout << "Kontak tidak ditemukan!" << endl;
     }

     // Fungsi untuk mencari kontak berdasarkan id dan menampilkan detailnya
     void cariKontak() { 
         int idKontak; 
         cout << "Masukkan id kontak yang ingin dicari: "; 
         cin >> idKontak; // Memasukkan id kontak yang ingin dicari
         cin.ignore(); // Mengabaikan newline dari input sebelumnya
         for (int i = 0; i < daftarKontak.size(); i++) {
             if (daftarKontak[i].id == idKontak) {
                 cout << "Nama: " << daftarKontak[i].nama << endl;
                 cout << "Nomor Telepon: " << daftarKontak[i].nomorTelepon << endl;
                 cout << "Email: " << daftarKontak[i].email << endl;
                 return;
             }
         }
         cout << "Kontak tidak ditemukan!" << endl;
     }
     // Fungsi untuk menampilkan semua kontak dalam daftar kontak
     void tampilkanKontak() { 
         cout << "Daftar Kontak:" << endl;
         for (int i = 0; i < daftarKontak.size(); i++) {
             cout << "ID: " << daftarKontak[i].id << endl;
             cout << "Nama: " << daftarKontak[i].nama << endl;
             cout << "Nomor Telepon: " << daftarKontak[i].nomorTelepon << endl;
             cout << "Email: " << daftarKontak[i].email << endl;
             cout << "------------------------" << endl;
         }
     }

     // Fungsi utama
     int main() { 
         loadKontak();
         int pilihan;
         while (true) {
             // Menampilkan menu pilihan
             cout << "Menu:" << endl;
             cout << "1. Tambah Kontak" << endl;
             cout << "2. Edit Kontak" << endl;
             cout << "3. Hapus Kontak" << endl;
             cout << "4. Cari Kontak" << endl;
             cout << "5. Tampilkan Kontak" << endl;
             cout << "6. Keluar" << endl;
             cout << "Pilihan: ";
             cin >> pilihan; // Memilih pilihan menu
             cin.ignore(); // Mengabaikan newline dari input sebelumnya
             switch (pilihan) { 
             case 1:
                 tambahKontak(); // Memanggil fungsi untuk menambahkan kontak
                 break;
             case 2:
                 editKontak(); // Memanggil fungsi untuk mengedit kontak
                 break;
             case 3:
                 hapusKontak(); // Memanggil fungsi untuk menghapus kontak
                 break;
             case 4:
                 cariKontak(); // Memanggil fungsi untuk mencari kontak
                 break;
             case 5:
                 tampilkanKontak(); // Memanggil fungsi untuk menampilkan semua kontak
                 break;
             case 6:
                 saveKontak(); // Menyimpan kontak ke dalam file sebelum keluar
                 return 0; // Keluar dari program
             default:
                 cout << "Pilihan tidak valid!" << endl; // Pesan jika pilihan tidak valid
             }
         }
         return 0;
     }
     
D.Keluaran

![image](https://github.com/user-attachments/assets/00d95f01-6ba9-4394-bb66-62c6391ebae2)

![image](https://github.com/user-attachments/assets/63fdaed6-9d34-4057-b90f-24712faea3af)

![image](https://github.com/user-attachments/assets/f5b39eac-cfed-40d9-a151-68e069788b41)

![image](https://github.com/user-attachments/assets/1b822efd-b649-48b2-9e42-2e9201f02785)

![image](https://github.com/user-attachments/assets/e8359d9e-7bcc-4ba6-a91b-1dfb496d2118)

![image](https://github.com/user-attachments/assets/fa57f56e-5c55-4f08-b4db-fbdc8e6933e7)

![image](https://github.com/user-attachments/assets/a5ad6b46-fd7d-416e-896f-2feb5ae459ab)

