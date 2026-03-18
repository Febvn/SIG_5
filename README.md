# Laporan Praktikum Sistem Informasi Geografis
## Pertemuan 5: Operasi Geometri

**Disusun Oleh:**
- **Nama:** Febrian Valentino Nugroho
- **NIM:** 123140034
- **Program Studi:** Teknik Informatika
- **Mata Kuliah:** Sistem Informasi Geografis (SIG)

---

## I. Tujuan Praktikum
1. Mahasiswa mampu memahami konsep operasi geometri untuk analisis spasial.
2. Mahasiswa mampu menggunakan `ST_Buffer` untuk membuat zona jangkauan (buffer) di sekitar fasilitas.
3. Mahasiswa mampu menerapkan operasi set spasial seperti `ST_Union` (gabungan) dan `ST_Intersection` (irisan).
4. Mahasiswa mampu mengekstrak titik pusat dari sebuah poligon menggunakan `ST_Centroid` untuk keperluan pelabelan (*labeling*).
5. Mahasiswa mampu memvisualisasikan hasil operasi geometri tersebut ke dalam QGIS dengan layer yang berbeda-beda.

## II. Alat dan Bahan
1. PostgreSQL dengan ekstensi PostGIS.
2. pgAdmin 4.
3. QGIS Desktop.
4. Tabel `fasilitas_publik` dan `wilayah` dari basis data praktikum sebelumnya.

---

## III. Langkah Kerja & SQL Query

*(Catatan: Semua query di bawah ini dibungkus menggunakan `CREATE OR REPLACE VIEW` agar hasilnya menjadi tabel virtual yang dapat langsung divisualisasikan secara instan dan tanpa error ke dalam QGIS).*

### 3.1. Membuat Buffer 100 Meter (`ST_Buffer`)
**Tujuan:** Membuat zona jangkauan sejauh 100 meter di sekitar setiap titik fasilitas publik. Geometri diubah dulu ke UTM 48S (EPSG:32748) agar satuannya menjadi meter, bukan derajat.

```sql
CREATE OR REPLACE VIEW view_buffer_100m AS 
SELECT 
    id, 
    nama AS nama_fasilitas, 
    ST_Buffer(ST_Transform(geom, 32748), 100) AS geom  
FROM fasilitas_publik;
```

### 3.2. Menggabungkan Buffer yang Berdekatan (`ST_Union`)
**Tujuan:** Menyatukan seluruh zona buffer dari fasilitas publik menjadi satu kesatuan poligon. Jika ada buffer yang saling bertumpuk/berpotongan, batas di antara keduanya akan dihilangkan dan dilebur menjadi satu area utuh.

```sql
CREATE OR REPLACE VIEW view_union_buffer AS 
SELECT 
    1 AS id, 
    'Gabungan Buffer' AS deskripsi, 
    ST_Union(ST_Buffer(ST_Transform(geom, 32748), 100)) AS geom  
FROM fasilitas_publik;
```

### 3.3. Mencari Area Tumpang Tindih (`ST_Intersection`)
**Tujuan:** Mencari area irisan (perpotongan) antara zona buffer fasilitas publik dengan batas poligon kelurahan/wilayah. Outputnya hanya menampilkan bagian dari zona buffer yang benar-benar masuk atau tumpang tindih dengan wilayah yang ada.

```sql
CREATE OR REPLACE VIEW view_intersection AS 
SELECT 
    ROW_NUMBER() OVER() AS id, 
    f.nama AS fasilitas, 
    w.nama AS wilayah, 
    ST_Intersection(
        ST_Buffer(ST_Transform(f.geom, 32748), 100), 
        ST_Transform(w.geom, 32748)
    ) AS geom  
FROM fasilitas_publik f  
JOIN wilayah w ON ST_Intersects(ST_Buffer(ST_Transform(f.geom, 32748), 100), ST_Transform(w.geom, 32748));
```

### 3.4. Menghitung Titik Pusat Wilayah (`ST_Centroid`)
**Tujuan:** Mendapatkan titik persis di tengah-tengah poligon wilayah (Kelurahan). Titik ini sangat berguna untuk meletakkan teks nama jalan atau nama kelurahan pada peta (*labeling*) agar tepat di tengah area.

```sql
CREATE OR REPLACE VIEW view_centroid_wilayah AS 
SELECT 
    id, 
    nama AS nama_wilayah, 
    ST_Centroid(geom) AS geom  
FROM wilayah;
```

---

## IV. Hasil dan Pembahasan Visualisasi Geometri di QGIS

### QGIS Overview
![QGIS Overview](photo/QGIS.JPG)

### 1. Layer Buffer (Lingkaran)
**Pembahasan:** Terlihat bahwa di sekeliling fasilitas publik sekarang terbentuk area poligon melingkar yang mewakili jangkauan jarak fisik sejauh 100 meter.
![Buffer 100 Meter](photo/1_Buffer%20100%20Meter%20(ST_Buffer).JPG)

### 2. Layer Union
**Pembahasan:** Pada fasilitas yang letaknya saling berdekatan (kurang dari 200 meter), lingkarannya tampak menyatu tanpa adanya garis batas di tengahnya, membentuk satu area layanan yang lebih luas.
![ST Union](photo/2_ST%20UNION.JPG)

### 3. Layer Intersection
**Pembahasan:** Terbentuk poligon baru yang hanya merepresentasikan area potongan tempat buffer beririsan langsung dengan batas wilayah administrasi.
![ST Intersection](photo/3_ST_Intersection.JPG)

### 4. Layer Centroid
**Pembahasan:** Terlihat ada titik pusat yang secara matematis dihitung dan diletakkan di tengah keseimbangan bentuk poligon kelurahan, yang siap difungsikan sebagai titik peletakan label nama wilayah.
![ST Centroid](photo/4_ST_Centroid.JPG)

---

## V. Kesimpulan
Pada praktikum ini, terbukti bahwa PostGIS tidak hanya dapat digunakan untuk menyimpan data spasial dan melakukan query nilai, tetapi juga dapat menciptakan/mengonstruksi bentuk geometri yang sama sekali baru secara instan. 

- Fungsi `ST_Buffer` sukses mendefinisikan zona radius pelayanan.
- `ST_Union` dan `ST_Intersection` efektif untuk mengelola batas tumpang tindih analisis.
- `ST_Centroid` memudahkan ekstraksi titik tengah geometri.

Integrasi operasi geometri secara langsung di tingkat basis data (dengan `CREATE VIEW`) sangat mempermudah proses manipulasi rendering di perangkat lunak QGIS.

---

**Lampiran:**  
[Repository GitHub Praktikum 5 (Febvn/SIG_5)](https://github.com/Febvn/SIG_5)
