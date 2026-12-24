# Employee Job Satisfaction Analytics

Analisis faktor pendorong kepuasan kerja dari data survei 2.766 karyawan menggunakan **Power BI**.

<img width="722" height="622" alt="image" src="https://github.com/user-attachments/assets/61bf73e4-fae2-4ac9-8801-e01491087518" />


## Ringkasan

| Total karyawan | Rata-rata job satisfaction | Puas (skor 4-5) | Netral (skor 3) | Tidak puas (skor 1-2) |
|---:|---:|---:|---:|---:|
| 2.766 | 3,38 dari 5 | 58,03% (1.605) | 18,76% (519) | 23,21% (642) |

**Temuan utama:** workload, stress, work-life balance (WLB), work environment, dan lembur berkaitan erat dengan kepuasan kerja. Selisih antar departemen, level jabatan, tipe karyawan, dan gender relatif kecil.

## Project Background

Kepuasan kerja merupakan salah satu indikator penting dalam pengelolaan karyawan. Survei karyawan menghasilkan banyak variabel, mulai dari demografi, peran pekerjaan, hingga kondisi kerja. Project people analytics ini mengolah data tersebut menjadi dashboard interaktif untuk melihat faktor apa yang membedakan karyawan yang puas dan tidak puas, sehingga tim HR dapat menentukan prioritas perbaikan berdasarkan data.

## Problem Statement

Hampir 1 dari 4 karyawan (23,21%) tidak puas dengan pekerjaannya, dan 18,76% lainnya netral. Rata-rata kepuasan secara keseluruhan (3,38) belum menunjukkan kelompok mana yang paling terdampak dan kondisi apa yang berkaitan dengan ketidakpuasan tersebut.

**Pertanyaan utama:** faktor apa yang paling membedakan tingkat kepuasan kerja karyawan?

## Business Problem

Perusahaan perlu memutuskan di mana anggaran dan upaya perbaikan sebaiknya difokuskan. Tanpa analisis, program peningkatan kepuasan berisiko diterapkan secara merata, padahal masalahnya dapat terkonsentrasi pada kondisi kerja atau kelompok tertentu. Ketidakpuasan yang dibiarkan juga berpotensi memengaruhi produktivitas dan retensi (keduanya tidak diukur dalam dataset ini).

## Analysis Objectives

1. Mengukur tingkat dan distribusi kepuasan kerja karyawan.
2. Membandingkan kepuasan antar departemen, pendidikan, pengalaman, dan status lembur.
3. Melihat hubungan kepuasan dengan workload, work environment, stress, dan WLB.
4. Membandingkan profil kelompok Puas, Netral, dan Tidak puas.
5. Menyusun rekomendasi yang dapat ditindaklanjuti oleh HR dan manajemen.

## Data dan Metodologi

**Dataset:** 2.766 baris, 23 kolom, tanpa nilai kosong, dengan `emp_id` unik.

| Kelompok | Variabel |
|---|---|
| Identitas | `emp_id` |
| Demografi | `age`, `gender`, `marital_status`, `edu_level` |
| Pekerjaan | `dept`, `job_level`, `emp_type`, `experience`, `num_companies`, `team_size`, `num_reports`, `training_hours_per_year`, `have_ot` |
| Kondisi kerja | `wlb`, `work_env`, `workload`, `stress`, `sleep_hours`, `physical_activity_hours`, `commute_mode`, `commute_distance` |
| Target | `job_satisfaction` (skor 1-5) |

**Tahapan di Power BI:**

1. **Import dan profiling:** memeriksa kualitas kolom, nilai kosong, dan keunikan ID.
2. **Cek outlier:** nilai yang terdeteksi pada `sleep_hours` (13) dan `physical_activity_hours` (6) masih wajar sehingga dipertahankan.
3. **Validasi:** skor berada pada skala 1-5, dan umur dikurangi pengalaman selalu minimal 18 tahun.
4. **Kolom baru:** `Status Kepuasan` (Tidak puas = 1-2, Netral = 3, Puas = 4-5).
5. **Analisis:** statistik deskriptif serta perbandingan rata-rata dan persentase.
6. **Dashboard:** kartu KPI, grafik, tabel profil, dan 6 slicer (Department, Job Level, Gender, Employee Type, Education Level, Overtime).

## Analysis

### 1. Distribusi kepuasan

Skor 4 adalah yang terbanyak (1.127 karyawan). Sebarannya: skor 1 = 388, skor 2 = 254, skor 3 = 519, skor 4 = 1.127, skor 5 = 478.

### 2. Kondisi kerja

Rata-rata job satisfaction pada skor faktor terendah dan tertinggi:

| Faktor | Skor faktor 1 | Skor faktor 5 | Perubahan |
|---|---:|---:|---:|
| Stress | 3,56 | 2,56 | -1,00 |
| Workload | 3,77 | 2,86 | -0,91 |
| Work-life balance | 2,91 | 3,79 | +0,88 |
| Work environment | 2,91 | 3,78 | +0,87 |

Semakin tinggi stress dan workload, semakin rendah kepuasan. Sebaliknya, WLB dan work environment yang lebih baik diikuti kepuasan yang lebih tinggi.

### 3. Profil berdasarkan status kepuasan

| Status | Job satisfaction | Workload | Work environment | WLB | Stress |
|---|---:|---:|---:|---:|---:|
| Tidak puas | 1,40 | 3,44 | 2,66 | 2,56 | 2,06 |
| Netral | 3,00 | 3,34 | 2,59 | 2,83 | 1,90 |
| Puas | 4,30 | 2,68 | 3,32 | 3,32 | 1,55 |

Karyawan tidak puas memiliki workload dan stress lebih tinggi, serta WLB dan work environment lebih rendah dibanding karyawan yang puas.

### 4. Lembur

- Karyawan yang lembur memiliki rata-rata kepuasan **3,09**, dibanding **3,51** pada yang tidak lembur.
- **77% karyawan IT lembur**, jauh di atas departemen lain (13-21%). IT juga memiliki rata-rata kepuasan terendah (3,29).
- Karyawan IT yang tidak lembur justru paling puas (3,74).
- Pengecualian ada di Customer Service (lembur 3,60 vs tidak lembur 3,29), tetapi kelompok lemburnya hanya 20 orang.

### 5. Departemen, pendidikan, dan pengalaman

- **Departemen:** selisih kecil, dari 3,29 (IT) sampai 3,48 (Sales).
- **Pendidikan:** selisih lebih besar. Master 3,73, High School 3,43, Bachelor 3,34, PhD 2,93 (hanya 86 orang).
- **Pengalaman:** hampir sama di semua kelompok (3,33-3,43).
- **Level jabatan, tipe karyawan, gender:** selisih masing-masing hanya 0,11, 0,06, dan 0,02 poin.

## Recommendations and Actionable Insights

| Prioritas | Insight | Tindakan | Indikator yang dipantau (baseline) |
|---|---|---|---|
| 1 | Lembur diikuti kepuasan lebih rendah, terkonsentrasi di IT | Tetapkan batas lembur, redistribusi beban kerja, dan tambah kapasitas tim IT | % karyawan IT yang lembur (77%); kepuasan IT (3,29) |
| 2 | Workload tinggi diikuti kepuasan rendah | Tinjau pembagian tugas dan kebutuhan tenaga kerja per tim | Skor workload kelompok Tidak puas (3,44) |
| 3 | WLB dan work environment membedakan kelompok Puas dan Tidak puas | Atur jam kerja yang dapat diprediksi, pertimbangkan kerja fleksibel, dan perbaiki lingkungan kerja | Rata-rata WLB (3,05) dan work environment (3,03) |
| 4 | Stress lebih tinggi pada karyawan tidak puas | Sediakan layanan konseling dan pelatihan manajemen stres | Rata-rata stress (1,74) |
| 5 | Kepuasan PhD paling rendah | Dalami penyebabnya lewat wawancara atau FGD sebelum membuat program | Kepuasan PhD (2,93) |

**Pemantauan rutin:** lakukan survei singkat (pulse survey) tiap bulan, evaluasi dashboard tiap kuartal, tinjau relevansi pelatihan, lalu bandingkan skor tiap departemen sebelum dan sesudah intervensi.

## Keterbatasan

- **Korelasional:** data berasal dari survei satu waktu, sehingga hubungan yang ditemukan belum membuktikan sebab-akibat.
- **Variabel belum lengkap:** tidak ada data gaji dan fleksibilitas kerja.
- **Analisis deskriptif:** selisih rata-rata belum diuji signifikansinya.
- **Kelompok kecil:** PhD (86 orang) dan karyawan lembur di Customer Service (20 orang) perlu ditafsirkan hati-hati.

## Tools

Power BI Desktop

## Isi Repository

| File | Keterangan |
|---|---|
| `README.md` | Overview project |
| `dashboard.png` | Tampilan dashboard Power BI |
| `Presentasi_Job_Satisfaction.pptx` | Slide presentasi hasil analisis |
