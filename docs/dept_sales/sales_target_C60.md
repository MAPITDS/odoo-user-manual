    # <img src="../../icon_modul/sales_target.png" width="36" style="vertical-align: middle; margin-right: 12px; filter: brightness(0.9);"> Alur Pembuatan Target  Visit Customer

Halaman ini menjelaskan langkah-langkah standar pendataan untuk mengelola dan mengatur target customer universal dalam periode yang telah ditentukan *Target Visit Customer* yang dapat mempengaruhi pemilihan Customer Universal pada modul *Activity*, *Advance*, dan *CRM*.


## 1. Membuat Data Target Visit C60

1. Masuk ke modul **Sales Target** > **Target Visit Customer**.
2. Klik tombol **Create** di pojok kiri atas halaman.
3. Pilih nama sales pada kolom **Sales Person**, sistem akan otomatis terisi **Region**.
4. Masukkan tanggal periode mulai **Start Date** dan tanggal berakhir **End Date**.

![Contoh Pengisian Form Target Customer](../dept_hr/images/target_c60_header.png)
<center><em>Gambar 1 : Tampilan pengisian form pada Target Customer.</em></center>

---

## 2. Pengisian Target Customer

Pada tab **Visit Details**  masukkan semua target customer harus terisi 60 customer :

1. Klik **Add a line**.
2. Pilih nama customer dari daftar *dropdown* pada kolom **Customer Universal**.
3. Pilih kelas target pada kolom **Target Class**.
4. Pada kolom **CRM Lead** dan **CRM Value** sistem akan otomatis menarik data CRM pada bulan berjalan yang telah dipilih dan sudah di *Get Data* oleh *RSM*.
5. Jika sudah selesai klik **Save**, dan data masih bisa dirubah selama belum di *Approve* oleh *RSM*.
6. Jika sudah sesuai dan benar maka klik buttom **Submit Draft**.

![Contoh Pengisian Visit Details](../dept_sales/images/target_c60_visit.png)
<center><em>Gambar 2 : Tampilan pengisian pemilihan customer dan target pada tab visit details.</em></center>

---

## 3. Menunggu Konfirmasi

Pada state **To Be Approve** yang akan menyetujui pengajuan yaitu *RSM* yang mempunyai akses dengan mengecek kebenaran data nya dan jika sudah sesuai maka klik tombol **Submit To Approve**.

![Contoh Melakukan Konfirmasi](../dept_sales/images/target_c60_approve.png)
<center><em>Gambar 2 : Tampilan tombol konfirmasi.</em></center>

---

## 4. Melakukan Get Data

Pada state **Running** merupakan periode bulan yang sedang berjalan, apabila ada nya perubahan pada customer maka yang dapat merubah hanyalah *RSM*. Untuk melihat data **CRM Lead** dan **CRM Value** maka *RSM* harus mengklik tombol **Get Data**.

![Contoh Melakukan Pengambilan Data](../dept_sales/images/target_c60_get.png)
<center><em>Gambar 2 : Tampilan tombol get data.</em></center>

---

## 5. Menyelesaikan Form Periode Selesai

Ketika state **Running** jika periode yang dipilih telah selesai maka klik tombol **Close Running**.

![Contoh Melakukan Penutupan Data](../dept_sales/images/target_c60_get.png)
<center><em>Gambar 2 : Tampilan tombol close data.</em></center>


## 📝 Referensi Tambahan

### SOP Harian (Checklist)
* <input type="checkbox"> **Memastikan customer yang dimasukkan** sudah sesuai dan benar.
* <input type="checkbox"> **Memastikan kelas target customer** sudah sesuai dan benar.
* <input type="checkbox"> **Memastikan periode yang dipilih** sudah sesuai dan benar.


### Fitur Berdasarkan Hak Akses
=== "User"
    - Hanya dapat melihat data pengguna yang telah dibuat.
    - Membuat target customer baru. 

=== "RSM"
    - Memiliki tombol *APPROVE* untuk mengkonfirmasi bahwa data tersebut sudah sesuai.
    - Dapat melakukan action *Edit* untuk merubah data customer ketika status *Running*.
    - Memiliki tombol *Get Data* untuk melihat data CRM Lead dan CRM Value berdasarkan customer dan periode yang dipilih.
    - Dapat melihat data user dan area masing-masing.

=== "SAS"
    - Hanya dapat melihat keseluruhan data target customer pada modul.
   

??? info "What Next?"
    Setelah *NS* sudah dilakukan *Convert to SO* selanjutnya dokumen akan masuk ke Modul *Activity*.
    [Lanjut ke Modul Activity:octicons-arrow-right-16:](../dept_all/activity.md)