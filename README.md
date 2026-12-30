# Kalkulator Buku Log UPB — V4

Kemas kini daripada ZIP asal, tanpa redesign UI.

- Tambah, sunting dan padam bacaan odometer mengikut urutan buku log.
- Tetapkan bacaan terakhir sebagai Odometer Akhir; batalkan untuk menyunting.
- Jumlah sementara, beza setiap bacaan dan amaran bacaan menurun.
- Bacaan disimpan melalui autosave dan dipaparkan dalam sejarah.
- Draf setiap helaian dipulihkan ketika navigasi balik.
- Rekod lama menggunakan odometer akhir tersimpan sebagai bacaan terakhir.
- Formula bahan api terkumpul asal dikekalkan dengan ketepatan penuh.
- Baki/penggunaan: 3 perpuluhan; kadar: nombor bulat terdekat.
- Cache service worker: upb-buku-log-runtime-v4.

Odometer awal bulan dimasukkan dalam Maklumat Bulan. Helaian berikutnya
menggunakan odometer akhir helaian sebelumnya. Jika suntingan menyebabkan
bacaan atau rekod bahan api helaian berikutnya tidak sah, simpanan disekat
dengan nombor helaian untuk disemak; rekod yang telah dikira tidak ditimpa.

Struktur root dan aset dikekalkan. Gunakan pelayan HTTP localhost atau HTTPS
untuk service worker/PWA; membuka index.html melalui file:// bukan ujian PWA.
Lihat LAPORAN-V4.txt untuk keputusan ujian dan senarai fail penggantian.

# Penambahbaikan formula setiap helaian
Formula baki, penggunaan dan kadar sahaja, dengan nilai sebenar dan pembundaran dipaparkan pada keputusan serta ringkasan setiap helaian. Baki dan penggunaan menggunakan ketepatan penuh dalam pengiraan dan dipaparkan dengan 3 tempat perpuluhan.

# Kalkulator Buku Log UPB V3.1

Penambahbaikan V3.1:
- Logo Arus Logic menggunakan PNG transparent sebenar untuk paparan atas latar gelap/cerah.
- Kotak putih pada logo di splash dibuang.
- Footer halaman pengiraan dipusatkan.
- Logo Arus Logic di footer dibesarkan dan dipusatkan.

# Kalkulator Buku Log UPB — V3

PWA statik untuk kegunaan **PERSENJATAAN | UPB** bagi membantu pengiraan Buku Log Kenderaan hujung bulan.

## Ciri utama V3
- UI mobile-first dan branding PERSENJATAAN | UPB.
- Ikon rasmi projek menggunakan imej yang dibekalkan pengguna.
- Aliran: Maklumat Bulan → Helaian → Keputusan → Tambah Helaian / Selesai Pengiraan.
- Soalan Ya/Tidak sebelum paparan rekod isi minyak.
- Sokongan lebih daripada satu rekod isi minyak bagi satu helaian.
- Odometer awal helaian berikutnya disambung automatik.
- Jarak helaian dipaparkan secara live.
- Autosave input helaian ke localStorage.
- Ringkasan akhir dan semakan semua helaian.
- Pengguna boleh sambung pengiraan selepas melihat ringkasan.
- Service worker menggunakan network-first ketika online, jadi tidak perlu menukar CACHE_NAME setiap kali kemas kini.

## Formula
Hanya kadar penggunaan menggunakan nombor bulat terdekat (`Math.round`).

Jika pernah isi minyak pada bulan tersebut:
`baki akhir = kapasiti tangki - ((odometer akhir - odometer isi minyak terakhir) / kadar standard)`

Jika belum pernah isi minyak:
`baki akhir = baki awal - (jarak terkumpul / kadar standard)`

`penggunaan = baki awal + jumlah liter dibeli - baki akhir`

`kadar = jarak terkumpul / penggunaan`

## GitHub Pages
Upload semua fail dengan struktur folder dikekalkan, kemudian aktifkan GitHub Pages daripada branch `main` dan folder root `/`.


## Hak cipta
© 2026 Arus Logic by Zaikeri_Rosli. All rights reserved.
