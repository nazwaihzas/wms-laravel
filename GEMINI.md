Tugas: Migrasi Proyek WMS ke Framework Laravel

Tugas Anda adalah memigrasikan proyek Warehouse Management System (WMS) ke dalam Framework Laravel dengan menerapkan arsitektur MVC (Model–View–Controller).
Setiap aksi yang dilakukan pada dashboard harus terhubung langsung dengan perubahan data di database.

Spesifikasi Teknis
1. Blueprint (Migration & Model)

Rancang skema database untuk tabel products

Tabel products wajib memiliki kolom berikut:

sku (String, Unique)
Contoh: WID-001

name (String)
Contoh: Wireless Mouse

stock (Integer)
Contoh: 150

description (Text, Opsional)

Buat Eloquent Model bernama Product.php untuk berinteraksi dengan tabel tersebut.

2. Traffic Control (Routing)

Hindari pembuatan route satu per satu untuk setiap aksi.

Gunakan Resource Routing Laravel dengan:

Route::resource('products', ProductController::class);


Route ini harus mencakup seluruh endpoint standar:

index

create

store

edit

update

destroy

3. Brain (Controller Logic)

Buat ProductController yang bertanggung jawab atas logika bisnis berikut:

Index
Mengambil seluruh data produk dari database dan mengirimkannya ke view.

Store

Melakukan validasi data input

Pastikan SKU bersifat unik

Menyimpan data produk baru ke database

Update
Memperbarui data produk yang sudah ada
(contoh: mengubah jumlah stok setelah pengiriman barang).

Destroy
Menghapus data produk secara permanen dari sistem.

Quiz Time
4. Interface (Blade Templating)

Konversi HTML statis berbasis Bootstrap menjadi Blade Templates

Gunakan Master Layout (app.blade.php) untuk Navbar dan Footer agar tidak terjadi pengulangan kode

Gunakan directive @foreach untuk menampilkan data produk dari database ke dalam tabel inventory

Pastikan tombol Edit dan Delete:

Terhubung ke route yang benar

Berfungsi sesuai dengan aksi yang dilakukan