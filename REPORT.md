# Laporan Programming Assignment 1: Basic C++
Hitung selisih tahun secara langsung
    int age = currentTgl->tm_year - inputTgl->tm_year;

Kurangi 1 tahun jika belum berulang tahun pada tahun ini(Bulan saat ini lebih kecil dari bulan lahir, atau bulan sama tetapi tanggal saat ini lebih kecil dari tanggal lahir)
    if (currentTgl->tm_mon < inputTgl->tm_mon || 
       (currentTgl->tm_mon == inputTgl->tm_mon && currentTgl->tm_mday < inputTgl->tm_mday)) {
        age--;
    }

Hitung total bulan dari selisih tahun dan selisih bulan
    int totalMonths = (currentTgl->tm_year - inputTgl->tm_year) * 12 + (currentTgl->tm_mon - inputTgl->tm_mon);
    
Kurangi 1 bulan jika siklus tanggal belum genap 1 bulan penuh
    if (currentTgl->tm_mday < inputTgl->tm_mday) {
        totalMonths--;
    }
    
    return totalMonths;

mktime() menormalisasi struct tm dan otomatis mengisi data yang kosong/belum lengkap seperti tm_wday (day of the week)

    mktime(inputTgl);
    
    // Array berisi nama hari. Di struct tm, tm_wday dimulai dari 0 (Minggu)
    string days[] = {"Minggu", "Senin", "Selasa", "Rabu", "Kamis", "Jumat", "Sabtu"};
    
    return days[inputTgl->tm_wday];