<img src="img/ikon.png" width="88" alt="Ikon DompetKu">

# DompetKu

Aplikasi Android untuk mencatat uang masuk, keluar, dan pindah antar kantong: rekening bank, dompet tunai, dan e-wallet. Tetap bisa dipakai tanpa internet, lalu tersinkron saat kembali online.

**Flutter · Dart · Firebase Auth · Cloud Firestore · Crashlytics**

> Repo ini berisi penjelasan proyek dan potongan kode pilihan. Kode lengkapnya ada di repo private dan bisa saya tunjukkan atas permintaan.

| Beranda | Catat | Riwayat | Ringkasan |
|---|---|---|---|
| <img src="img/beranda.jpg" width="200" alt="Beranda: total saldo, grafik tujuh hari, dan daftar kantong"> | <img src="img/catat.jpg" width="200" alt="Form catat: nominal, kategori, kantong, dan tombol angka"> | <img src="img/riwayat.jpg" width="200" alt="Riwayat: pencarian, filter, dan catatan per hari"> | <img src="img/ringkasan.jpg" width="200" alt="Ringkasan bulanan: diagram pengeluaran per kategori"> |

## Fitur

- Banyak kantong dengan saldo masing-masing, termasuk pindah uang antar kantong.
- Riwayat dengan pencarian dan filter tanggal, kantong, kategori, dan jenis.
- Ringkasan bulanan per kategori dan ekspor CSV.
- Masuk sebagai tamu, dengan Google, atau dengan email. Data tamu bisa digabung ke akun.
- Kunci PIN dan sidik jari, serta pengingat harian.
- Tema terang dan gelap, enam warna, dan foto latar sendiri yang warnanya diikuti aplikasi.
- Pemberitahuan saat ada versi baru.

## Tantangan teknis

### Sinkronisasi yang hemat kuota

Membaca ulang seluruh riwayat setiap kali aplikasi dibuka akan menghabiskan kuota Firestore. Aplikasi menyimpan waktu perubahan terakhir, lalu hanya meminta catatan yang berubah setelahnya. Tampilan selalu membaca dari cache HP.

```dart
// Mundur semenit: dua HP yang menulis bersamaan bisa tiba tidak berurutan.
const overlap = 60 * 1000 * 1000;
final query = cursor == null
    ? _txs
    : _txs.where(
        'updatedAt',
        isGreaterThanOrEqualTo: Timestamp.fromMicrosecondsSinceEpoch(
          cursor - overlap,
        ),
      );
```

Catatan yang dihapus hanya diberi penanda, supaya HP lain ikut mengetahuinya lewat jalur yang sama.

### Menggabungkan data tamu tanpa data dobel

Tamu yang masuk ke akun lama bisa membawa catatannya. Koneksi dapat terputus di tengah proses, jadi setiap dokumen memakai ID tetap dan penggabungan aman diulang. Kantong bernama sama hanya disatukan kalau user menyetujuinya.

### Data tiap user terpisah

Aturan ini dijalankan di server, bukan di aplikasi:

```
match /users/{uid}/{doc=**} {
  allow read, write: if request.auth != null && request.auth.uid == uid;
}
```

API key juga dibatasi untuk aplikasi ini, dan nama kode di APK rilis disamarkan.

### Tulisan tetap terbaca di atas foto

Warna aplikasi diambil dari foto latar. Di antara foto dan tulisan ada lapisan warna tema yang ketebalannya bisa diatur user, tetapi tidak bisa lebih tipis dari 70%.

## Kualitas

- Tes otomatis untuk perhitungan uang, sinkronisasi, penggabungan data, pengaturan, dan alur layar.
- Firebase terpisah untuk uji coba dan pengguna asli.
- Laporan crash otomatis dari versi rilis.

## Status

Versi 1.0.2, dibagikan sebagai APK ke kalangan terbatas.

Dikembangkan oleh [Pyuuu-dev](https://github.com/Pyuuu-dev). © 2027 Pyuuu-dev. Semua hak dilindungi.
