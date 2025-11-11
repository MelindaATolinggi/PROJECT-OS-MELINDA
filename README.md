# PROJECT-OS-MELINDA
Project Based Learning 1
# LANGKAH 1 BUAT STRUKTUR DIREKTORI
# Membuat Direkotori tugas_proyek dan Berpindah Direktori ke tugas_proyek
[Deskripsi gambar] (https://drive.google.com/file/d/1b1K3nE4t1fNLMYlGzkHbiwL4H1mnoOI-/view?usp=drive_link) 
~~~
mkdir tugas_proyek
~~~

~~~
cd tugas_proyek
~~~

# Membuat folder document images archives logs, dan Membuat 20 file sample :
[Deskripsi gambar] (https://drive.google.com/file/d/1xEs0YU9NoK3H1QfA41KG5lFaFpk8GPlQ/view?usp=drive_link) 
~~~
mkdir documents images archives logs
~~~

~~~
touch file{1..10}.txt file{11..15}.jpg file{16..18}.zip file{19..22}.log
~~~

# Memasukkan sebuah teks ke masing masing file yang berbeda :
[Deskripsi gambar] (https://drive.google.com/file/d/1donA5txR1xPl_dhAlfBtfvd6Uh2u6vHb/view?usp=drive_link) 
~~~
echo "ini isi dari file 1" > file1.txt
~~~

~~~
echo "contoh log" > file23.log
~~~

Penjelasan :
- mkdir = membuat folder baru
- touch = membuat file kosong dengan cepat
- echo = menulis teks ke dalam file


# LANGKAH 2 SCRIPT ORGANISASI FILE
# Membuat Script Organisasi File di dalam direktori projek:
~~~
nano organize_files.sh
~~~

# ISI SCRIPT
[Deskripsi gambar]
(https://drive.google.com/file/d/1935LeLdLhFGSd3l04WTXJQoqZPq2Gpwj/view?usp=drive_link)

~~~
#!/bin/bash

cd ~/tugas_proyek

find . -maxdepth 1 type fname "*.txt" -exec mv {} documents/ \;
find . -maxdepth 1 type fname "*.jpg" exec mv { images/ \;
find . -maxdepth 1 type f name "*.zip" -exec mv {) archives/ \;
find . -maxdepth 1 type fname "*.log" -exec mv { logs/ \;

echo "File berhasil dipindahkan ke folder sesuai ekstensi"
ls documents images archives logs
~~~

# Beri izin supaya script-nya bisa dijalankan:
~~~
chmod +x organize_files.sh
~~~

# Jalankan script-nya :
~~~
./organize_files.sh
~~~

[Deskripsi gambar] (https://drive.google.com/file/d/1cO_DlJ_D0XQVgZ-kcXso4EJJUhCKfVP_/view?usp=drive_link) 

Penjelasan :
- find . -maxdepth 1 -type f -name "*.ext" → mencari file berdasarkan ekstensi di direktori saat ini.
- -exec mv {} folder/ ; → memindahkan file hasil pencarian ke folder sesuai.
- chmod +x → memberi izin eksekusi ke script.

# LANGKAH 3 FUNGSI PENCARIAN

# Buat file Search_file.sh
~~~
nano search_file.sh
~~~

# ISI SCRIPT
[Deskripsi gambar] (https://drive.google.com/file/d/1ciaRbWfOlIPzLfQ56Sahg7lcvzsQ3LPL/view?usp=drive_link)

~~~
#!/bin/bash

echo "=== MENU PENCARIAN FILE ==="
echo "1. Berdasarkan nama"
echo "2. Berdasarkan ukuran"
echo "3. Berdasarkan isi"
read -p "Pilih opsi (1/2/3): " choice

case $choice in
  1)
    read -p "Masukkan nama/pola file: " name
    find . -type f -iname "*$name*"
    ;;
  2)
    read -p "Masukkan ukuran (contoh: +100k atau -5M): " size
    find . -type f -size "$size"
    ;;
  3)
    read -p "Masukkan kata yang ingin dicari dalam isi file: " word
    grep -R --color=always -n "$word" .
    ;;
  *)
    echo "Pilihan tidak valid!"
    ;;
esac
~~~

# Beri izin supaya script-nya bisa dijalankan:
~~~
chmod +x search_files.sh
~~~

# Jalankan script-nya :
~~~
./search_files.sh
~~~

[Deskripsi gambar]
(https://drive.google.com/file/d/1hOg1LEde51ype5F-GimPHkwYK2ALa-cF/view?usp=drive_link)
(https://drive.google.com/file/d/12nM-lqii20msBEcmIzPWCmPg48uKZQ_a/view?usp=drive_link)

Penjelasan :
- find . -type f -iname "*$name*" = Mencari file berdasarkan nama
- find . -type f -size "$size" = Mencari file berdasarkan ukuran
- grep -R --color=always -n "$word" . = Mencari kata dalam isi file

# LANGKAH 4 – GENERATE LAPORAN FILE SISITEM
Script ini akan membuat laporan statistik tentang file di direktori proyek, lalu menyimpannya ke report.txt.

# Membuat file generate_report.sh
~~~
nano generate_report.sh
~~~

[Deskripsi gambar] (https://drive.google.com/file/d/1Tqf6jM9FDnlmQBDracLNhPqZIr4k7Kmj/view?usp=drive_link)

~~~
#!/bin/bash

cd ~/tugas_proyek

echo "=== LAPORAN FILE SISTEM ===" > report.txt
echo "Tanggal: $(date)" >> report.txt
echo "" >> report.txt

echo "--- Jumlah File dan Folder ---" >> report.txt
ls -lR | wc -l >> report.txt
echo "" >> report.txt

echo "--- Ukuran Total Folder ---" >> report.txt
du -sh . >> report.txt
echo "" >> report.txt

echo "--- Daftar 10 File Terbesar ---" >> report.txt
find . -type f -exec du -h {} + | sort -rh | head -10 >> report.txt
echo "" >> report.txt

echo "--- Statistik Berdasarkan Ekstensi ---" >> report.txt
echo "TXT: $(find . -type f -name '*.txt' | wc -l)" >> report.txt
echo "JPG: $(find . -type f -name '*.jpg' | wc -l)" >> report.txt
echo "PDF: $(find . -type f -name '*.pdf' | wc -l)" >> report.txt
echo "LOG: $(find . -type f -name '*.log' | wc -l)" >> report.txt

echo "" >> report.txt
echo "=== Selesai! Laporan disimpan di report.txt ==="
~~~

# Beri izin supaya script-nya bisa dijalankan:
~~~
chmod +x generate_report.sh
~~~

# Jalankan script-nya :
~~~
./generate_report.sh
~~~

Ketika Di jalankan Perintah (./generate_report.sh) maka laopran akan otomatis tersimpan di file generate_report.sh

# Melihat isi Laporan
~~~
cat report.txt
~~~

[Deskripsi gambar] (https://drive.google.com/file/d/1J47CSTd0G_MqnTskHTTCet_PQLB4ADiB/view?usp=drive_link) 

Penjelasan :
- find . -type f -iname "*$name*" = Mencari file berdasarkan nama
- find . -type f -size "$size" = Mencari file berdasarkan ukuran
- grep -R -n "$word" . = Mencari kata dalam isi file
