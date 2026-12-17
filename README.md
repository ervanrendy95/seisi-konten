# seisi-konten — gambar publik untuk autoposting Seisi Design

Repo ini **hanya** berisi gambar yang memang akan diposting ke media
sosial Seisi Design. Repo ini sengaja **publik**.

## Kenapa publik

Instagram Content Publishing API tidak menerima unggahan berkas. Meta
mengambil gambarnya sendiri lewat cURL dari sebuah URL publik, tanpa
login. Kalau repo ini privat, Meta tidak bisa mengambil apa pun dan
setiap publish pasti gagal.

Alamat yang dipakai mesin:

```
https://raw.githubusercontent.com/ervanrendy95/seisi-konten/main/<jalur>
```

## Susunan

```
instagram/<tahun>/<bulan>/<tanggal>_<job_id>_NN.jpg
```

Contoh: `instagram/2026/12/2026-12-18_studi_01_raka_01.jpg`

Nomor `NN` adalah **urutan slide carousel**, bukan urutan berkas di folder.

## Yang TIDAK BOLEH masuk ke sini

Apa pun yang didorong ke repo publik bersifat **publik selamanya**, walau
dihapus kemudian — masih tersimpan di cache GitHub dan di fork orang lain.
Jadi jangan pernah memasukkan:

- Denah, gambar kerja, atau dokumen asli klien
- Nama asli, alamat, atau nomor rumah asli klien (standar §14.2)
- Gambar acuan internal yang tidak diposting
- Berkas `.blend`, `.psd`, atau berkas kerja lain
- Gambar yang belum lolos Quality Gate atau belum disetujui Ervan
- **Token, API key, atau kredensial apa pun**

Kalau ragu, jangan dorong. Tanya dulu.

## Cara mengisi

Jangan menyalin berkas ke sini dengan tangan. Pakai pengunggah di repo
`seisi-agent-fleet`, yang sekalian memeriksa mutu gambar dan menuliskan
`media_url` ke berkas antrean:

```bash
python3 -I scripts/unggah_media.py \
  --job antrean-posting/<tanggal>_<slot>.json \
  --gambar projects/<proyek>/final/*.jpg \
  --repo-gambar ../seisi-konten --dorong
```

Pengunggah menolak gambar yang lebarnya di bawah 1080px, lebih dari 8 MB,
atau jumlah slide di luar 2–10, dan berhenti kalau repo ini masih privat.

## Gambar lama

Gambar yang sudah tayang **jangan dihapus**. Instagram menyimpan salinan
gambarnya sendiri setelah publish, tetapi riwayat di sini berguna untuk
melacak konten mana yang memakai gambar mana.
