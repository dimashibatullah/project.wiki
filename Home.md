# Python Project Pacmann - Super Cashier

## A. Background Project
Semakin besar suatu perusahaan, maka dibutuhkan fasilitas yang lebih efektif dan efisien sehingga dapat menunjang kinerja dari perusahaan tersebut. Pada kasus ini, terdapat supermarket besar di salah satu kota di Indonesia yang memiliki suatu problem pada sistem pelayanannya. karena pada saat ini sistem pelayanan kasirnya dilakukan secara offline, sehingga jika di suatu hari terdapat banyak pembeli, maka  banyak custumer akan mengantri untuk melakukan pembayaran yang membuat sistem pelayanan kasirnya menjadi tidak efisien. oleh karena itu, pemilik dari perusahaan tersebut ingin melakukan improvement pada sistem pelayanan kasir sehingga customer yang tidak berada di kota supermarket tersebut tetap bisa membeli barang-barang disana. maka dari itu kami selaku programmer yang dipilih oleh pemilik supermarket tersebut untuk membuat program yang memudahkan custumer untuk melakukan pembelian.

## B. Requirements
* membuat fitur bagi customer untuk membuat id transaksi
* membuat fitur bagi customer untuk memasukan nama item, jumlah item dan harga per item pembelian
* membuat fitur bagi customer untuk update nama item jika terjadi kesalahan input nama item
* membuat fitur bagi customer untuk update jumlah item jika terjadi kesalahan input jumlah item
* membuat fitur bagi customer untuk update harga per item jika terjadi kesalahan input harga per item
* membuat fitur bagi customer untuk menghapus salah satu item
* membuat fitur bagi customer untuk menghapus seluruh item jika ingin melakukan pembatalan pembelian
* membuat fitur bagi customer untuk melihat seluruh pembelian
* membuat fitur bagi customer untuk menampilkan total harga pembelian setelah di potong jika mendapatkan diskon.Dengan ketentuan diskon sebagai berikut:
total belanja diatas Rp. 200000 ⇒ diskon 5%, total belanja diatas Rp. 300000 ⇒ diskon 8%, total belanja diatas Rp. 500000 ⇒ diskon 10%

## C. Flowchart
<img width="444" alt="flow chart" src="https://user-images.githubusercontent.com/128948493/230626067-b51dddc5-3905-4a82-91af-b452596aeeb2.png">

## D. Explanation Function
add_item() = method yang digunakan untuk menambahkan item pembelian
dengan format: `add_item(nama item,  jumlah item, harga item)`

update_item_name() = method yang digunakan untuk mengganti nama item yang ada di list pembelian
dengan format: `update_item_name(nama item, update nama item)`

update_item_qty() = method yang digunakan untuk mengganti jumlah item yang ada di list pembelian
dengan format: `update_item_qty(nama item, update jumlah item`

update_item_price() = method yang digunakan untuk mengganti harga item yang ada di list pembelian dengan format: `update_item_price(nama item, update harga item)`

delete_item() = method yang digunakan untuk menghapus salah satu item beserta jumlah item dan harga per item nya
dengan format: `delete_item(nama item)`

reset_transaction() = method yang digunakan untuk menghapus seluruh item pembelian
dengan format: `reset_transaction()`

check_order() = method yang digunakan untuk menampilkan seluruh item pembelian
dengan format: `check_order()`

total_price() - method yang digunakan untuk menghitung harga seluruh item pembelian serta dikurang dengan diskon jika total harga sesuai ketentuan
dengan format: `total_price()`

E. Test Case Documentation
