# <img src="../../icon_modul/ga_request.png" width="36" style="vertical-align: middle; margin-right: 12px; filter: brightness(0.9);"> Alur Pembuatan Target  Visit Customer

Halaman ini menjelaskan langkah-langkah standar pendataan untuk mengelola dan mengatur aset-aset statis *Asset GA*.
**Asset GA** > **Asset** > **Confirm**

## 1. Membuat Data Target Visit C60

1. Masuk ke modul **Sales Target** > **Target Visit Customer**.
2. Klik tombol **Create** di pojok kiri atas halaman.
3. Pilih nama sales pada kolom **Sales Person**, sistem akan otomatis terisi **Region**.
4. Masukkan tanggal periode mulai **Start Date** dan tanggal berakhir **End Date**.

![Contoh Pengisian Form Asset GA](../dept_hr/images/ga_asset_header.png)
<center><em>Gambar 1 : Tampilan pengisian form pada Asset GA.</em></center>

---

## 2. Pengisian Target Customer

Pada tab **Visit Details**  masukkan semua target customer harus terisi 60 customer :

1. Klik **Add a line**.
2. Pilih nama customer dari daftar *dropdown* pada kolom **Customer Universal**.
3. Pilih kelas target pada kolom **Target Class**.
4. Pada kolom **CRM Lead** dan **CRM Value** sistem akan otomatis menarik data CRM pada bulan berjalan yang telah dipilih dan sudah di *Get Data* oleh *RSM*.
5. Jika sudah selesai klik **Save**, dan data masih bisa dirubah selama belum di *Approve* oleh *RSM*.
6. Jika sudah sesuai dan benar maka klik buttom **Submit Draft**.

![Contoh Pengisian Asset Kendaraan](../dept_sales/images/ga_asset_vehicle.png)
<center><em>Gambar 2 : Tampilan pengisian asset kendaraan.</em></center>

---

## 3. Menunggu Konfirmasi

Pada state **To Be Approve** yang akan menyetujui pengajuan yaitu *RSM* yang mempunyai akses dengan mengecek kebenaran data nya dan jika sudah sesuai maka klik tombol **Submit To Approve**.

![Contoh Pengisian Asset Kendaraan](../dept_sales/images/ga_asset_vehicle.png)
<center><em>Gambar 2 : Tampilan pengisian asset kendaraan.</em></center>

---

## 4. Melakukan Get Data

Pada state **Running** merupakan periode bulan yang sedang berjalan, apabila ada nya perubahan pada customer maka yang dapat merubah hanyalah *RSM*. Untuk melihat data **CRM Lead** dan **CRM Value** maka *RSM* harus mengklik tombol **Get Data**.

![Contoh Pengisian Asset Kendaraan](../dept_sales/images/ga_asset_vehicle.png)
<center><em>Gambar 2 : Tampilan pengisian asset kendaraan.</em></center>

---

## 5. Menunggu Konfirmasi

Pada state **Confirm** yang akan menyetujui pengajuan yaitu *Admin* yang mempunyai akses dengan mengecek kebenaran data nya dan jika sudah sesuai maka klik tombol **Confirm**.

![Contoh Pengisian Asset Kendaraan](../dept_sales/images/ga_asset_vehicle.png)
<center><em>Gambar 2 : Tampilan pengisian asset kendaraan.</em></center>


## 📝 Referensi Tambahan

### SOP Harian (Checklist)
* <input type="checkbox"> **Memastikan Asset yang masukkan** sudah sesuai dan benar.
* <input type="checkbox"> **Memastikan tipe dan harga yang dimasukkan** sudah sesuai dan benar.
* <input type="checkbox"> **Memastikan lokasi dan nama pengguna asset** sudah sesuai dan benar.


### Fitur Berdasarkan Hak Akses
=== "User"
    - Dapat melihat data seluruh asset pada modul.
    - Tidak dapat membuat asset baru. 

=== "Admin"
    - Dapat membuat *Asset GA* baru dan dapat melihat keseluruhan data Asset pada modul.
    - Dapat melakukan action *Confirm* untuk mengkonfirmasi bahwa data tersebut sudah sesuai.