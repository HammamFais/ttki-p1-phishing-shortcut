# Ketergantungan Model Deteksi URL Phishing pada Artefak Dataset: Evaluasi Fitur Berbasis Host dan Validasi Berbasis Domain Induk pada PhiUSIIL

# Dataset Artifacts in Phishing URL Detection: Evaluating Host-Based Features and Registered-Domain Validation on PhiUSIIL

**Hammam Hidayatullah¹, Dimas Reza Ardhana²**

¹ ² Program Studi Sarjana Terapan Teknik Informatika, Politeknik Elektronika Negeri Surabaya

Email: ¹hammamfais7@gmail.com, ²

Kelompok 9, Tata Tulis Karya Ilmiah, Topik P1

---

## Abstrak

Pada dataset PhiUSIIL, repositori acuan melaporkan F1-score sebesar 1,0000, sedangkan Ahamed dkk. (2026) melaporkan akurasi 0,9962–0,9984 dengan pemisahan data berdasarkan host. Pemeriksaan terhadap 235.795 baris data menunjukkan bahwa seluruh 134.850 URL sah memiliki karakteristik yang sama, yaitu menggunakan https, memiliki host berawalan `www.`, dan tidak memiliki path. Pada kelas phishing, karakteristik tersebut hanya ditemukan pada 1,03% URL. Pola ini sebelumnya diidentifikasi dalam sebuah repositori publik dengan satu model dan satu skenario pembagian data, lalu diuji kembali dalam penelitian ini melalui eksperimen terkendali. Aturan templat tanpa pembelajaran mesin (R0) dibandingkan dengan empat set fitur, yaitu 50 fitur bawaan (FL), 22 fitur URL bawaan (FU), 10 fitur host tanpa informasi templat (FH), dan FH dengan tiga penanda templat (FHT). Setiap set fitur diuji dengan Logistic Regression dan Random Forest pada *stratified random split* dan pemisahan berstrata berdasarkan domain induk (eTLD+1), masing-masing dengan lima *seed*. R0 menghasilkan F1-score 99,49%. Penghilangan informasi templat menurunkan F1-score sebesar 24,68–28,19 poin persentase (pp) dibandingkan FU (*paired t-test*, p < 0,0001), sedangkan penambahan kembali tiga penanda templat meningkatkan F1-score menjadi 99,58–99,60%, atau 0,36–0,40 pp di bawah FU. Pemisahan berdasarkan domain induk tidak mengubah F1-score secara signifikan pada FL, FU, dan FHT. Penurunan signifikan hanya ditemukan pada FH dengan Random Forest, yaitu 2,02 pp (p = 0,022). Hasil ini menunjukkan bahwa F1-score di atas 99% pada PhiUSIIL dapat dicapai hanya dengan memanfaatkan karakteristik URL sah, sehingga belum mencerminkan kemampuan model mendeteksi phishing di luar dataset tersebut.

**Kata kunci:** artefak dataset, deteksi URL phishing, kebocoran data, PhiUSIIL, *shortcut learning*, validasi berbasis domain

## Abstract

On PhiUSIIL, the reference repository reports an F1-score of 1.0000, while Ahamed et al. (2026) report accuracies of 0.9962–0.9984 with host-based data splitting. An examination of 235,795 records shows that all 134,850 legitimate URLs share the same structure: they use https, have hosts beginning with `www.`, and contain no path. Only 1.03% of phishing URLs have this structure. The pattern was first reported in a public repository with one model and one data split, and this study re-examines it in a controlled experiment. A template rule requiring no machine learning (R0) is compared with four feature sets: 50 built-in features (FL), 22 built-in URL features (FU), 10 host features without template information (FH), and FH with three template flags (FHT). Each feature set is evaluated with Logistic Regression and Random Forest under a stratified random split and a stratified split by registered domain (eTLD+1), over five random seeds. R0 achieves an F1-score of 99.49%. Removing template information reduces the F1-score by 24.68–28.19 percentage points (pp) compared with FU (paired t-test, p < 0.0001), while adding back three template flags raises it to 99.58–99.60%, or 0.36–0.40 pp below FU. Splitting by registered domain does not significantly change the F1-score for FL, FU, and FHT. A significant decrease appears only for FH with Random Forest, at 2.02 pp (p = 0.022). An F1-score above 99% on PhiUSIIL can therefore be reached from the structure of legitimate URLs alone and does not show that a model can detect phishing beyond this dataset.

**Keywords:** data leakage, dataset artifacts, domain-aware validation, phishing URL detection, PhiUSIIL, shortcut learning

---

## 1. Pendahuluan

Daftar hitam (*blacklist*) baru dapat memblokir sebuah alamat setelah alamat itu dilaporkan. Celah ini mendorong pemakaian pembelajaran mesin untuk menilai URL secara langsung. Ma dkk. (2009) mengenali URL berbahaya dari ciri leksikal dan ciri host tanpa membuka halamannya, dan Sahingoz dkk. (2019) membangun pendeteksi phishing yang hanya membaca URL. Pendekatan seperti ini memberi keputusan sebelum tautan dibuka oleh pengguna.

PhiUSIIL (Prasad & Chandra, 2024a; Prasad, 2023) berisi 235.795 URL, terdiri atas 134.850 URL sah dan 100.945 URL phishing. Fiturnya diambil dari teks URL dan dari kode sumber halaman (Prasad & Chandra, 2024b). Repositori acuan pada buku petunjuk mata kuliah mencatat F1 1,0000 untuk Random Forest pada *stratified random split* (pradhyumnaag30, 2025). Ahamed dkk. (2026) membagi data per host dengan rasio 70/15/15 dan tetap mendapat akurasi uji 0,9962–0,9984 pada empat model.

Angka-angka tersebut perlu diuji karena Arp dkk. (2022) mencatat dua kesalahan yang sering muncul dalam pembelajaran mesin untuk keamanan. Kesalahan pertama adalah *sampling bias*, yaitu data yang tidak mewakili kondisi masalah yang sesungguhnya. Kesalahan kedua adalah *spurious correlation*, yaitu ciri yang tidak berhubungan dengan masalah keamanan tetapi dapat memisahkan kelas. Geirhos dkk. (2020) memakai istilah *shortcut* untuk aturan keputusan yang berhasil pada *benchmark* namun gagal pada data uji yang lebih menantang. Persoalan yang bersinggungan adalah kebocoran data, yakni saat model menerima informasi tentang target yang tidak semestinya tersedia (Kaufman dkk., 2011). Kapoor dan Narayanan (2023) memasukkan dua bentuknya ke dalam taksonomi mereka, yaitu fitur yang berperan sebagai proksi label (L2) dan sampel latih yang tidak terpisah dari sampel uji (L3.2). Pada PhiUSIIL, Ahamed dkk. (2026) menyatakan bahwa pembagian per host belum memisahkan domain induk, karena 1.387 domain induk terdapat di data latih sekaligus di data uji mereka. Haider (2026), melalui repositori berstatus *work in progress*, mencatat bahwa semua URL sah di PhiUSIIL berbentuk `https://www.domain.tld` tanpa path. Repositori tersebut melaporkan akurasi 0,9958 untuk aturan regex dan 0,8647 untuk model netral-templat, keduanya dari satu split per host, tanpa pengulangan, dan tanpa uji statistik. Mia dkk. (2024) dan Yi dkk. (2026) menguji perpindahan antardataset, tetapi keduanya tidak memakai PhiUSIIL.

Kami melakukan replikasi kritis atas temuan templat tersebut dengan dua pertanyaan penelitian. RQ1: berapa besar kinerja deteksi pada PhiUSIIL bergantung pada fitur yang mengikuti templat URL sah? RQ2: berapa besar estimasi kinerja bergeser bila data latih dan data uji dipisahkan per domain induk (eTLD+1), bukan dengan *stratified random split*? Hipotesis kami adalah H1: F1 turun bila model hanya diberi fitur host tanpa templat, dan H2: split per domain induk menurunkan F1, dengan penurunan terbesar pada fitur host. Dibandingkan studi sebelumnya, penelitian ini menambahkan empat hal:

1. dua model yang masing-masing diulang dengan lima *seed* dan diuji secara statistik berpasangan, menggantikan satu model pada satu split;
2. ablasi FHT, yaitu fitur host ditambah tiga penanda templat, untuk memisahkan pengaruh templat dari pengaruh jumlah fitur;
3. split berstrata per domain induk (eTLD+1), yang memisahkan data lebih ketat daripada split per host;
4. analisis komposisi data uji pada split berbasis grup, untuk mengukur pengaruh domain *hosting* besar terhadap estimasi kinerja.

## 2. Metode

Alur eksperimen diringkas pada Gambar 1. Setiap angka di bagian Hasil diambil dari berkas dalam folder `results/` di repositori penelitian.

![Gambar 1. Alur eksperimen.](../figures/fig1_alur_eksperimen.png)

**Gambar 1.** Tahapan eksperimen, diawali audit data dan diakhiri uji statistik.

### 2.1 Dataset dan prapemrosesan

Data diambil dari Kaggle versi 1 (KagglePro, 2024) yang berlisensi CC BY-SA 4.0. Versi asli dataset ini terbit di Mendeley Data dengan lisensi CC BY 4.0 (Prasad, 2023). Ukuran berkas kami 56.854.345 byte, sesuai dengan berkas di Kaggle, dan nilai hash SHA-256-nya identik dengan `Dataset.csv` milik repositori acuan. Audit mencatat 235.795 baris dan 56 kolom, tanpa nilai kosong dan tanpa baris yang terduplikasi utuh. Hasil audit dirangkum di Lampiran A.

Sebanyak 425 URL tercatat dua kali. Seluruhnya berlabel phishing dan tidak ada yang labelnya bertentangan. Salinan kedua kami buang sebelum data dibagi, sehingga jumlah URL menjadi 235.370. Nilai label kami tukar agar phishing dihitung sebagai kelas positif. Kolom `FILENAME`, `URL`, `Domain`, `TLD`, dan `Title` tidak masuk ke dalam fitur. Kolom `FILENAME` bahkan menyingkap label: 36.286 nama berkas berawalan `mw`, dan semuanya phishing. Kolom `URL` dan `Domain` hanya dipakai untuk menghitung FH, penanda templat, dan grup split. Standardisasi untuk Logistic Regression ditempatkan di dalam `Pipeline` agar parameternya hanya dipelajari dari data latih. Hiperparameter tidak disetel, sehingga set validasi tidak dibuat.

### 2.2 Set fitur

**Tabel 1.** Daftar set fitur yang dibandingkan

| Kode | Isi | Jumlah fitur |
|---|---|---|
| R0 | Aturan tanpa pelatihan: URL dianggap sah bila cocok dengan `^https://www\.[^/?#]+/?$`, selain itu dianggap phishing | 0 |
| FL | Seluruh fitur numerik bawaan, baik dari URL maupun dari isi halaman | 50 |
| FU | Fitur URL bawaan dataset (panjang, jumlah dan rasio karakter, obfuskasi, IP, https, serta `TLDLegitimateProb`, `URLCharProb`, `URLSimilarityIndex`); daftar lengkap ada di README repositori | 22 |
| FH | Fitur host yang dihitung ulang dari hostname setelah `www.` dan port dibuang: panjang, jumlah label, angka, rasio angka, tanda hubung, huruf, label terpanjang, panjang suffix publik, penanda IP, entropi Shannon | 10 |
| FHT | FH ditambah tiga penanda templat dari URL: `is_https`, `starts_www`, `no_path_query` | 13 |

`URLSimilarityIndex`, `TLDLegitimateProb`, dan `URLCharProb` sengaja dipertahankan di FU karena ketiganya dapat dihitung tanpa isi halaman. Yang ingin kami ukur adalah seberapa jauh fitur bawaan semacam ini menyimpan informasi templat, dan untuk itu FH serta FHT berperan sebagai kontrol. FH tidak menerima informasi skema, `www.`, path, maupun query. FHT menerima kembali informasi tersebut dan tidak ada yang lain. Bila FHT setara dengan FU sedangkan FH berada di bawah keduanya, maka penurunan pada FH tidak berasal dari jumlah fitur yang lebih sedikit.

### 2.3 Strategi split

Ketiga strategi membagi data 70/30 dan memakai lima *seed*, yaitu 7, 21, 42, 123, dan 2026. **S1** adalah *stratified random split* yang mengikuti protokol repositori acuan. **S2** memakai `StratifiedGroupKFold` dengan 10 fold dan domain induk sebagai grup, lalu tiga fold diambil secara acak pada setiap *seed* sebagai data uji. Pengambilan acak ini diperlukan karena algoritma tersebut selalu meletakkan grup terbesar di fold paling awal. **S2g** adalah rancangan S2 versi pertama yang memakai `GroupShuffleSplit` dengan grup yang sama tetapi tanpa menjaga proporsi kelas. S2g kami gunakan sebagai analisis sensitivitas.

Domain induk dihitung dengan `tldextract` 5.4.0 tanpa koneksi internet, memakai salinan *Public Suffix List* yang disertakan pustaka tersebut dan hanya bagian ICANN. Dengan cara ini, `a.web.app` dan `b.web.app` tergolong grup `web.app`. Jika bagian *private* ikut dipakai, setiap subdomain `web.app` membentuk grup sendiri, dan split menjadi setara dengan pemisahan per hostname. Padahal jumlah hostname unik adalah 220.086 untuk 235.795 URL (93,34%). Pada S1, 3.491–3.548 domain induk terbagi ke kedua sisi; pada S2 dan S2g tidak ada satu pun.

### 2.4 Model, metrik, dan uji statistik

Logistic Regression dijalankan dengan `max_iter=1000` setelah data distandardisasi menggunakan `StandardScaler`. Untuk Random Forest (Breiman, 2001), jumlah pohon keputusan ditetapkan 100. Hiperparameter selebihnya mengikuti nilai bawaan scikit-learn, dan `random_state` disamakan dengan *seed*. Total ada 120 run (4 set fitur × 3 split × 2 model × 5 *seed*), sedangkan R0 diterapkan pada data uji yang sama.

Metrik yang dicatat adalah precision, recall, F1, ROC-AUC, PR-AUC, jumlah phishing yang tidak terdeteksi (*false negative*, FN), URL sah yang salah dituduh (*false positive*, FP), dan waktu komputasi. Untuk setiap *seed*, kami menghitung selisih F1 antara dua kondisi dalam poin persentase (pp). Signifikansi rata-rata selisih itu dihitung memakai *paired t-test* dua sisi, disertai interval kepercayaan (IK) 95%. Sebagai pembanding, kami juga memakai uji Wilcoxon *signed-rank*, meskipun dengan lima pasangan data nilai p-nya tidak dapat lebih kecil dari 0,0625. Selisih ROC-AUC turut diuji karena metrik ini tidak dipengaruhi proporsi kelas.

### 2.5 Lingkungan dan reproduksi baseline

Eksperimen dijalankan di Windows 11 dengan Python 3.14.0, pandas 3.1.1, NumPy 2.5.5, scikit-learn 1.9.1 (Pedregosa dkk., 2011), SciPy 1.18.1, tldextract 5.4.0, dan matplotlib 3.11.2. Protokol baseline diambil dari repositori pradhyumnaag30 (2025) pada commit `4b4d6ae`. Repositori tersebut tidak mencantumkan lisensi, sehingga notebook-nya hanya kami jalankan apa adanya di luar repositori kami. Protokolnya kemudian kami tulis ulang dengan ketentuan yang sama: label sah sebagai kelas positif, duplikat tidak dihapus, dan Random Forest 200 pohon.

## 3. Hasil

### 3.1 Templat URL sah

Berdasarkan Tabel 2, setiap URL sah memakai https, berawalan `www.`, tidak memiliki path maupun query, dan bernilai `URLSimilarityIndex` = 100. Di kelas phishing, URL yang cocok persis dengan aturan R0 berjumlah 1.038 (1,03%). Jika setiap fitur dipakai sendiri-sendiri, ROC-AUC tertinggi diperoleh `URLSimilarityIndex` (0,9961), diikuti `LineOfCode` (0,9903) dan `NoOfExternalRef` (0,9880).

**Tabel 2.** Jumlah URL yang memiliki ciri templat, per label (CSV asli)

| Ciri | Sah (n = 134.850) | Phishing (n = 100.945) |
|---|---|---|
| Skema https | 134.850 (100,00%) | 49.196 (48,74%) |
| Host diawali `www.` | 134.850 (100,00%) | 41.746 (41,36%) |
| Tanpa path, query, fragmen | 134.850 (100,00%) | 72.272 (71,60%) |
| `URLSimilarityIndex` = 100 | 134.850 (100,00%) | 786 (0,78%) |
| Cocok persis dengan aturan R0 | 134.850 (100,00%) | 1.038 (1,03%) |

### 3.2 Reproduksi baseline

Pada protokol repositori acuan dengan *seed* 42, kode kami menghasilkan F1 0,999913 untuk LR dan 1,000000 untuk RF, sesuai dengan angka di README repositori tersebut. Notebook aslinya, ketika dijalankan kembali, menghasilkan 0,999913 dan 0,999988. Random Forest di notebook itu tidak diberi `random_state`, sehingga hasilnya berubah setiap kali dijalankan. Kami tidak menguji penyebab selisih ini secara terpisah.

### 3.3 Kinerja per skenario

Kinerja pada S1 dan S2 disajikan pada Tabel 3 dan Gambar 2; setiap run memakai 70.611 URL uji. R0 menghasilkan F1 99,49% pada S1 dan 99,51% pada S2, tanpa satu pun FP. F1 untuk FL dan FU terletak antara 99,95% dan 100,00%. Pada S1, F1 untuk FH turun ke 71,78% (LR) dan 75,31% (RF). Penyebab utamanya adalah recall yang tinggal 59,25% dan 64,93%. Rata-rata FN untuk FH mencapai 10.576–12.288 per run, sedangkan FL dan FU hanya 1–19. FHT menaikkan F1 kembali ke 99,58–99,60%.

**Tabel 3.** Hasil tiap skenario, rata-rata ± simpangan baku dari lima *seed* (F1, recall, dan ROC-AUC dalam %)

| Split | Fitur | Model | F1 | Recall | ROC-AUC | FN | FP |
|---|---|---|---|---|---|---|---|
| S1 | R0 | aturan | 99,49 ± 0,01 | 98,98 ± 0,02 | 99,49 ± 0,01 | 307,6 ± 6,0 | 0,0 ± 0,0 |
| S1 | FL | LR | 99,99 ± 0,00 | 99,97 ± 0,01 | 100,00 ± 0,00 | 7,8 ± 2,7 | 0,0 ± 0,0 |
| S1 | FL | RF | 100,00 ± 0,00 | 100,00 ± 0,00 | 100,00 ± 0,00 | 1,0 ± 1,2 | 0,0 ± 0,0 |
| S1 | FU | LR | 99,97 ± 0,01 | 99,94 ± 0,02 | 99,99 ± 0,00 | 19,4 ± 5,3 | 0,0 ± 0,0 |
| S1 | FU | RF | 99,99 ± 0,00 | 99,98 ± 0,01 | 99,99 ± 0,00 | 6,2 ± 2,2 | 0,4 ± 0,5 |
| S1 | FH | LR | 71,78 ± 0,09 | 59,25 ± 0,07 | 82,34 ± 0,12 | 12.287,8 ± 21,4 | 1.762,4 ± 38,6 |
| S1 | FH | RF | 75,31 ± 0,18 | 64,93 ± 0,22 | 84,92 ± 0,13 | 10.576,0 ± 66,3 | 2.260,8 ± 25,1 |
| S1 | FHT | LR | 99,58 ± 0,02 | 99,20 ± 0,04 | 99,76 ± 0,02 | 241,6 ± 12,8 | 10,8 ± 4,1 |
| S1 | FHT | RF | 99,60 ± 0,01 | 99,29 ± 0,04 | 99,71 ± 0,02 | 215,4 ± 11,3 | 26,8 ± 3,6 |
| S2 | R0 | aturan | 99,51 ± 0,06 | 99,03 ± 0,12 | 99,51 ± 0,06 | 292,6 ± 36,1 | 0,0 ± 0,0 |
| S2 | FL | LR | 99,98 ± 0,00 | 99,97 ± 0,01 | 100,00 ± 0,00 | 9,2 ± 2,8 | 0,0 ± 0,0 |
| S2 | FL | RF | 100,00 ± 0,00 | 100,00 ± 0,00 | 100,00 ± 0,00 | 0,4 ± 0,9 | 0,0 ± 0,0 |
| S2 | FU | LR | 99,95 ± 0,03 | 99,89 ± 0,06 | 99,99 ± 0,01 | 33,0 ± 18,4 | 0,0 ± 0,0 |
| S2 | FU | RF | 99,99 ± 0,00 | 99,98 ± 0,00 | 99,99 ± 0,00 | 5,6 ± 0,5 | 0,8 ± 0,8 |
| S2 | FH | LR | 72,36 ± 1,66 | 59,95 ± 2,17 | 82,54 ± 0,97 | 12.077,0 ± 653,7 | 1.722,8 ± 28,3 |
| S2 | FH | RF | 73,30 ± 1,30 | 62,17 ± 1,82 | 83,96 ± 0,57 | 11.406,6 ± 548,2 | 2.246,6 ± 80,6 |
| S2 | FHT | LR | 99,59 ± 0,05 | 99,22 ± 0,11 | 99,76 ± 0,04 | 235,8 ± 33,0 | 12,0 ± 3,2 |
| S2 | FHT | RF | 99,59 ± 0,05 | 99,28 ± 0,10 | 99,71 ± 0,04 | 216,0 ± 29,6 | 28,8 ± 3,3 |

![Gambar 2. F1 dan jumlah FN per skenario.](../figures/fig2_f1_fn_per_skenario.png)

**Gambar 2.** F1 (atas) dan jumlah FN berskala log (bawah) untuk setiap set fitur pada S1 (kiri) dan S2 (kanan). Titik menunjukkan rata-rata lima *seed*, garis menunjukkan ±1 simpangan baku, dan FN bernilai 0 diletakkan pada 0,5.

Pada S1, pelatihan LR memerlukan 0,15–0,27 detik dan pelatihan RF 0,79–1,05 detik. Waktu inferensi per 1.000 URL adalah 0,10–1,00 milidetik untuk model dan 0,37 milidetik untuk R0.

### 3.4 Efek set fitur dan split

Selisih F1 per *seed* tercantum pada Tabel 4. F1 untuk FH berada 24,68–28,19 pp di bawah FU, dan F1 untuk FHT berada 24,28–27,80 pp di atas FH (seluruhnya p < 0,0001). Jarak FHT terhadap FU adalah 0,36–0,40 pp, sedangkan jarak FU terhadap FL adalah −0,01 sampai −0,04 pp. Dalam setiap perbandingan antar set fitur, kelima *seed* menunjukkan arah selisih yang sama (Wilcoxon p = 0,0625).

Untuk FL, FU, dan FHT, selisih S2 − S1 terletak antara −0,02 dan 0,01 pp (p = 0,14–0,83). Untuk FH, selisihnya 0,58 pp pada LR (IK 95% [−1,47; 2,63]; p = 0,48) dan −2,02 pp pada RF (IK 95% [−3,55; −0,48]; p = 0,022), dan kelima *seed* RF bernilai negatif. Selisih ROC-AUC memiliki arah yang sama, yaitu 0,20 pp pada LR (p = 0,65) dan −0,96 pp pada RF (p = 0,023).

**Tabel 4.** Rata-rata selisih F1 per *seed* dalam pp, beserta IK 95%

| Efek | Model | S1 | p (S1) | S2 | p (S2) |
|---|---|---|---|---|---|
| FH − FU | LR | −28,19 [−28,30; −28,08] | < 0,0001 | −27,59 [−29,61; −25,56] | < 0,0001 |
| FH − FU | RF | −24,68 [−24,90; −24,46] | < 0,0001 | −26,69 [−28,31; −25,07] | < 0,0001 |
| FHT − FH | LR | 27,80 [27,67; 27,93] | < 0,0001 | 27,23 [25,22; 29,23] | < 0,0001 |
| FHT − FH | RF | 24,28 [24,06; 24,50] | < 0,0001 | 26,30 [24,72; 27,87] | < 0,0001 |
| FHT − FU | LR | −0,39 [−0,42; −0,36] | < 0,0001 | −0,36 [−0,41; −0,31] | < 0,0001 |
| FHT − FU | RF | −0,39 [−0,41; −0,37] | < 0,0001 | −0,40 [−0,46; −0,34] | < 0,0001 |
| FU − FL | LR | −0,02 [−0,03; −0,01] | 0,0058 | −0,040 [−0,076; −0,003] | 0,0392 |
| FU − FL | RF | −0,01 [−0,01; −0,01] | 0,0030 | −0,01 [−0,01; −0,01] | 0,0007 |

### 3.5 Analisis sensitivitas: S2g dan komposisi data uji

Pada S2g, porsi data uji bervariasi dari 26,8% sampai 33,5%, dan proporsi phishing di data uji dari 35,77% sampai 49,02%. Pada S1 dan S2, kedua nilai itu tetap 30,0% dan 42,71%. Simpangan baku F1 untuk FH di S2g adalah 8,03 pp (LR) dan 7,08 pp (RF), sedangkan di S2 hanya 1,66 dan 1,30 pp. Selisih S2g − S1 untuk FH adalah −1,16 pp pada LR (p = 0,76) dan −3,71 pp pada RF (p = 0,30). Di S2g, F1 untuk FH berkorelasi r = 0,98 dengan proporsi phishing di data uji (Gambar 3). Pada *seed* 42 dan 2026, data uji hanya memuat satu dari sepuluh domain induk terbesar, dan F1 untuk FH berada di 60,74–65,37%. Pada *seed* 123, lima domain tersebut masuk data uji (17.318 baris), dan F1 naik ke 78,18–78,50%. Di S2, saat proporsi kelas sudah disamakan, F1 untuk FH masih berkorelasi dengan jumlah baris dari sepuluh domain terbesar di data uji (r = 0,97 pada LR; r = 0,9995 pada RF; n = 5).

![Gambar 3. F1 pada FH terhadap proporsi phishing di data uji.](../figures/fig3_komposisi_uji_s2g.png)

**Gambar 3.** Hubungan F1 untuk FH dengan proporsi phishing di data uji, pada S2g (penanda penuh) dan S2 (penanda kosong). Satu titik mewakili satu *seed*.

## 4. Pembahasan

### 4.1 Templat sebagai jalan pintas

H1 terbukti. Aturan satu baris sudah mencapai F1 99,49%, yang berarti bentuk URL saja, tanpa model, sudah memberikan F1 setinggi itu. Begitu skema, `www.`, dan path disembunyikan (FH), F1 berkurang 24,68–28,19 pp. F1 kembali ke 99,58–99,60% setelah tiga penanda tersebut ditambahkan lagi (FHT). Karena FHT hanya berbeda tiga fitur dari FH, penurunan pada FH tidak disebabkan oleh berkurangnya jumlah fitur. Pola ini cocok dengan kategori *spurious correlation* dari Arp dkk. (2022). Dalam taksonomi Kapoor dan Narayanan (2023), fitur seperti `URLSimilarityIndex`, yang bernilai 100 pada seluruh URL sah, berfungsi sebagai proksi label (L2).

Cara templat ini terbentuk tidak dapat kami pastikan. Dokumentasi dataset di UCI Machine Learning Repository (Prasad & Chandra, 2024b) tidak menerangkan bagaimana URL sah dikumpulkan. Dugaan kami adalah URL sah diambil dari daftar domain populer lalu diubah menjadi alamat halaman depan, sedangkan URL phishing diambil langsung dari laporan phishing. Dugaan ini sejalan dengan konsep *sampling bias* (Arp dkk., 2022) dan tidak diuji dalam penelitian ini.

### 4.2 Perbandingan dengan studi sebelumnya

Haider (2026) sudah lebih dulu melaporkan templat ini, aturan regex, dan model netral-templat, dengan akurasi 0,9958 dan 0,8647 dari satu split per host. Hasil kami memiliki arah yang sama. Kami menambahkan pengulangan dengan dua model dan lima *seed* beserta IK 95%, ablasi FHT, dan split per domain induk. Split per host pada Ahamed dkk. (2026) tidak mengubah bentuk URL, sehingga templat tetap terdapat di data uji mereka. Pengaruh templat terhadap akurasi 0,9962–0,9984 mereka belum kami ukur, karena model mereka tidak kami jalankan ulang. Pengukuran itu memerlukan pengulangan protokol mereka dengan URL yang informasi templatnya dihapus. Mia dkk. (2024) mencatat akurasi turun ke 51% saat model diuji pada dataset lain. Hasil kami menunjukkan satu mekanisme yang dapat menghasilkan penurunan seperti itu, yaitu model mempelajari cara satu dataset disusun. Mekanisme ini belum kami uji lintas dataset.

### 4.3 Validasi per domain induk

H2 hanya terbukti pada FH dengan Random Forest. Pada FL, FU, dan FHT, split per domain induk tidak mengubah F1, karena templat tetap ada di data uji bagaimanapun data dibagi. Penurunan 2,02 pp terjadi saat Random Forest hanya dapat memakai ciri host. Penjelasan yang kami ajukan adalah hilangnya domain induk yang sama dari kedua sisi split. Logistic Regression tidak turun. Penjelasan yang belum kami uji adalah bahwa model linear dengan 10 fitur host tidak dapat menghafal ciri grup domain seperti yang dilakukan Random Forest.

S2g menunjukkan bahwa split berbasis grup tanpa stratifikasi menghasilkan simpangan baku F1 sebesar 7,08–8,03 pp pada FH, atau 4,8–5,4 kali lipat simpangan baku pada S2. Sepuluh domain induk terbesar, antara lain `web.app`, `firebaseapp.com`, dan `repl.co`, seluruhnya berisi phishing. Ukurannya 900–5.754 URL per domain, dengan total 25.198 baris atau 24,96% dari 100.945 URL phishing pada CSV asli. Letak grup-grup tersebut menentukan komposisi data uji, dan F1 pada FH berkorelasi r = 0,98 dengan proporsi phishing yang dihasilkannya. Pada S2, korelasi dengan jumlah baris dari sepuluh domain terbesar tetap r = 0,97–0,9995. Artinya, jenis grup yang masuk data uji ikut menentukan F1, terlepas dari proporsi kelasnya. Nilai r ini dihitung dari lima titik data saja, sehingga belum dapat dijadikan estimasi yang tetap. Penelitian berikutnya yang membagi PhiUSIIL per domain perlu memakai stratifikasi dan mencantumkan komposisi data uji pada setiap *seed*.

### 4.4 Implikasi dan keterbatasan

F1 di atas 99% pada PhiUSIIL belum menggambarkan kemampuan model pada URL baru. Di luar dataset ini, URL sah juga memiliki path, query, dan subdomain selain `www`. Model yang bergantung pada templat akan menganggap URL semacam itu sebagai phishing. Tanpa templat, fitur host saja menghasilkan recall 59,25–64,93%, artinya 35,07–40,75% URL phishing tidak terdeteksi.

Temuan ini dibatasi oleh hal-hal berikut. Ringkasan ancaman validitas dapat dilihat di Lampiran B.

1. Semua percobaan hanya memakai PhiUSIIL dan data tidak dibagi menurut waktu, sehingga belum diketahui apakah hasilnya berlaku pada dataset lain.
2. Hiperparameter tidak disetel, padahal model yang disetel dapat menunjukkan selisih yang berbeda.
3. Hasil FH ditentukan oleh daftar fitur host yang kami susun sendiri.
4. Lima *seed* membatasi daya uji Wilcoxon dan ketepatan nilai korelasi. Selain itu, *seed* yang sama tidak menghasilkan pembagian data yang sama pada S1 dan S2, sehingga pasangan dalam uji berpasangan tidak sepenuhnya setara.
5. Waktu inferensi yang dilaporkan tidak termasuk waktu ekstraksi fitur.
6. Domain induk dihitung dengan salinan *Public Suffix List* yang disertakan `tldextract` 5.4.0, bukan versi terbaru.

## 5. Kesimpulan

Jawaban RQ1: kinerja deteksi pada PhiUSIIL ditentukan oleh templat URL sah. Aturan templat tanpa pembelajaran mesin memperoleh F1 99,49%. Bila templat disembunyikan, F1 turun 24,68–28,19 pp. Bila tiga penanda templat dikembalikan, F1 menjadi 99,58–99,60%, yaitu 0,36–0,40 pp di bawah fitur URL bawaan. Jawaban RQ2: split per domain induk tidak mengubah F1 selama templat masih tersedia. Penurunan sebesar 2,02 pp hanya terjadi pada fitur host dengan Random Forest. Pada split berbasis grup tanpa stratifikasi, simpangan baku F1 mencapai 7,08–8,03 pp dan nilainya mengikuti letak domain *hosting* besar.

Ada tiga langkah lanjutan yang kami sarankan. Pertama, setiap penelitian yang memakai PhiUSIIL melaporkan kinerja R0 sebagai baseline. Kedua, protokol Ahamed dkk. (2026) diuji ulang dengan URL yang dinormalisasi tanpa skema, `www.`, dan path. Ketiga, model yang dilatih pada PhiUSIIL diuji pada URL sah yang memiliki path dan subdomain, serta pada dataset lain dengan split per domain induk berstrata dan validasi temporal.

## Pernyataan Ketersediaan Data dan Kode

Kode, notebook, hasil setiap run, laporan split, uji statistik, matriks literatur, dan gambar dapat diakses di https://github.com/HammamFais/ttki-p1-phishing-shortcut (tag `v1.0-final`) dengan lisensi MIT. Set fitur FL, FU, FH, dan FHT pada paper ini bernama F1, F2, F3, dan F4 di kode dan berkas CSV. Dataset tidak ikut diunggah, tetapi tersedia di Kaggle (KagglePro, 2024). Ukuran berkas, hash SHA-256, dan lisensinya dicatat di `data/README.md`.

## Daftar Pustaka

Ahamed, T., Kakon, S. C., Al Farid, F., Uddin, J., & Abdul Karim, H. B. (2026). An integrated evaluation protocol for adversarial robustness, generalization, and explanation stability in URL-based phishing detection. *Frontiers in Computer Science, 8*, Artikel 1834407. https://doi.org/10.3389/fcomp.2026.1834407

Arp, D., Quiring, E., Pendlebury, F., Warnecke, A., Pierazzi, F., Wressnegger, C., Cavallaro, L., & Rieck, K. (2022). Dos and don'ts of machine learning in computer security. Dalam *Proceedings of the 31st USENIX Security Symposium* (hlm. 3971–3988). USENIX Association. https://www.usenix.org/conference/usenixsecurity22/presentation/arp

Breiman, L. (2001). Random forests. *Machine Learning, 45*(1), 5–32. https://doi.org/10.1023/A:1010933404324

Geirhos, R., Jacobsen, J.-H., Michaelis, C., Zemel, R., Brendel, W., Bethge, M., & Wichmann, F. A. (2020). Shortcut learning in deep neural networks. *Nature Machine Intelligence, 2*(11), 665–673. https://doi.org/10.1038/s42256-020-00257-z

Haider, M. (2026). *Robustness-or-Artifact* [Repositori GitHub]. GitHub. https://github.com/mutwassim/Robustness-or-Artifact

KagglePro. (2024). *Phishing URL - Websites Dataset (PhiUSIIL)* (Versi 1) [Set data]. Kaggle. https://www.kaggle.com/datasets/kaggleprollc/phishing-url-websites-dataset-phiusiil

Kapoor, S., & Narayanan, A. (2023). Leakage and the reproducibility crisis in machine-learning-based science. *Patterns, 4*(9), Artikel 100804. https://doi.org/10.1016/j.patter.2023.100804

Kaufman, S., Rosset, S., & Perlich, C. (2011). Leakage in data mining: Formulation, detection, and avoidance. Dalam *Proceedings of the 17th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining* (hlm. 556–563). ACM. https://doi.org/10.1145/2020408.2020496

Ma, J., Saul, L. K., Savage, S., & Voelker, G. M. (2009). Beyond blacklists: Learning to detect malicious web sites from suspicious URLs. Dalam *Proceedings of the 15th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining* (hlm. 1245–1254). ACM. https://doi.org/10.1145/1557019.1557153

Mia, M., Derakhshan, D., & Pritom, M. M. A. (2024). Can features for phishing URL detection be trusted across diverse datasets? A case study with explainable AI. Dalam *Proceedings of the 11th International Conference on Networking, Systems, and Security* (hlm. 137–145). ACM. https://doi.org/10.1145/3704522.3704532

Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., & Duchesnay, É. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830. https://jmlr.org/papers/v12/pedregosa11a.html

pradhyumnaag30. (2025). *PhiUSIIL-Phishing-URL-Detection* [Repositori GitHub]. GitHub. https://github.com/pradhyumnaag30/PhiUSIIL-Phishing-URL-Detection

Prasad, A. (2023). *PhiUSIIL phishing URL dataset* (Versi 2) [Set data]. Mendeley Data. https://doi.org/10.17632/shwpxscxy2.2

Prasad, A., & Chandra, S. (2024a). PhiUSIIL: A diverse security profile empowered phishing URL detection framework based on similarity index and incremental learning. *Computers & Security, 136*, Artikel 103545. https://doi.org/10.1016/j.cose.2023.103545

Prasad, A., & Chandra, S. (2024b). *PhiUSIIL Phishing URL (Website)* [Dataset]. UCI Machine Learning Repository. https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset

Sahingoz, O. K., Buber, E., Demir, O., & Diri, B. (2019). Machine learning based phishing detection from URLs. *Expert Systems with Applications, 117*, 345–357. https://doi.org/10.1016/j.eswa.2018.09.029

Yi, L., Omotosho, A., & Balogun, H. (2026). Phishing URL detection and interpretability with machine learning: A cross-dataset approach. *Security and Privacy, 9*(1), Artikel e70175. https://doi.org/10.1002/spy2.70175

---

## Lampiran A. Karakteristik dataset

| Butir | Nilai |
|---|---|
| Baris pada CSV asli | 235.795 |
| Kolom | 56 |
| Nilai kosong / tak hingga / baris duplikat penuh | 0 / 0 / 0 |
| Label asli: sah (1) / phishing (0) | 134.850 / 100.945 |
| URL duplikat yang dihapus (semuanya phishing, tanpa konflik label) | 425 |
| Baris setelah penghapusan duplikat: sah / phishing | 134.850 / 100.520 |
| Fitur numerik bawaan | 50 |
| Baris dengan `FILENAME` berawalan `mw` (semuanya phishing) | 36.286 |
| Hostname unik | 220.086 |
| Domain induk (eTLD+1) unik | 175.513 |
| Domain induk yang muncul lebih dari sekali / jumlah barisnya | 6.012 / 66.294 |
| Domain induk dengan label campuran | 120 |

## Lampiran B. Ancaman validitas

| Jenis | Ancaman | Penanganan dan sisa risiko |
|---|---|---|
| Internal | URL duplikat masuk ke data latih dan data uji | Ke-425 duplikat dibuang sebelum data dibagi |
| Internal | Standardisasi memakai informasi dari data uji | Scaler diletakkan di dalam `Pipeline` sehingga hanya dilatih pada data latih |
| Internal | Pasangan per *seed* antara S1 dan S2 tidak identik | *Seed* yang sama menghasilkan pembagian berbeda pada S1 dan S2; uji berpasangan diperlakukan sebagai pendekatan |
| Konstruk | FH masih menyimpan jejak templat, atau justru kehilangan informasi host yang sah | Daftar fitur FH ditulis lengkap; FHT dipakai sebagai kontrol |
| Konstruk | Waktu inferensi tidak mencakup ekstraksi fitur | Dilaporkan terpisah; perbandingan waktu antar set fitur tidak lengkap |
| Kesimpulan | n = 5 *seed* membatasi daya uji Wilcoxon dan ketepatan korelasi | IK 95% dan uji t dilaporkan; nilai p Wilcoxon minimum disebutkan |
| Eksternal | Satu dataset dengan satu periode pengumpulan | Keberlakuan pada dataset lain dan validasi temporal belum diuji |
| Eksternal | Asal templat tidak tercantum dalam dokumentasi publik | Ditulis sebagai dugaan |
