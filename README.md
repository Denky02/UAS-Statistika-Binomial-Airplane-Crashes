<img width="1132" height="2268" alt="image" src="https://github.com/user-attachments/assets/cbd2d87e-435d-48c5-b610-961d62435e11" /><img width="1132" height="2268" alt="image" src="https://github.com/user-attachments/assets/65593809-d5c4-485d-a5cd-cab5e31870dc" /># UAS-Statistika-Binomial-Airplane-Crashes
Dataset dan hasil tools UAS Statistika Kelompok 4 - Distribusi Binomial pada kasus kecelakaan pesawat 

Anggota Kelompok
Muhammad Devin Yuwono (2510817210007)
Muhammad Rizky Ramadhani (2510817210004)
Madzharul Ilmi (2510817210024)

Deskripsi Proyek:
Proyek ini merupakan tugas UAS mata kuliah Statistika yang menganalisis peluang adanya penyintas pada kecelakaan pesawat menggunakan distribusi binomial.
Analisis dilakukan menggunakan dataset Airplane Crashes and Fatalities Since 1908. Dari data yang tersedia dipilih 200 data lengkap sebagai sampel utama dan 20 data sebagai sampel untuk verifikasi perhitungan manual dan tools. 

Sumber dataset:
Kaggle: https://www.kaggle.com/datasets/saurograndi/airplane-crashes-since-1908
Hugging Face: https://huggingface.co/datasets/nateraw/airplane-crashes-and-fatalities
Dataset sumber berisi 5.202 baris data kecelakaan pesawat tahun 1908–2009. Sampel utama yang digunakan dalam analisis terdiri atas 200 data lengkap yang tersebar pada periode 1930–2009. 

Metode yang digunakan adalah Distribusi Binomial dengan parameter:
Sampel uji manual vs tools: n = 20, p = 0,55
Sampel utama: n = 200, p = 0,42

Rumus utama:
P(X = k) = C(n,k) × p^k × q^(n-k) 

Hasil:
Pada 20 data sampel diperoleh 11 kecelakaan berpenyintas (p = 0,55). 
Pada 200 data sampel diperoleh 84 kecelakaan berpenyintas (p = 0,42). 
Hasil perhitungan manual dan Excel memiliki selisih sangat kecil (kurang dari 0,000001 untuk nilai peluang). 

Repository
Repository ini dibuat untuk memenuhi syarat pengumpulan UAS Statistika Program Studi Teknologi Informasi Universitas Lambung Mangkurat.
