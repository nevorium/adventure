# adventure

**Jaga Warung Madura Barokah** — game RPG singkat tentang seorang penjaga warung Madura yang harus menjaga warung 24 jam.

## Cara main

Buka `index.html` di browser (tanpa instalasi). Atau jalankan server lokal:

```bash
python3 -m http.server 8080
```

Lalu buka http://localhost:8080.

## Kontrol

| Tombol | Fungsi |
| --- | --- |
| WASD / panah | Jalan |
| SPACE | Layani pembeli di depan kasir |
| E | Tangkap maling gas |
| Z | Tidur di bale (partner Jono jaga sebentar) |
| B | Belanja stok dari agen |
| U | Upgrade warung |
| 1–9 | Pilih opsi di dialog |

## Isi game

- **Shift**: Pagi (06–14), Sore (14–22), Malam (22–06). Laporan shift muncul tiap pergantian shift; jam 06:00 Haji Sulaiman menagih setoran harian.
- **Pembeli reseh**: ibu nawar, bapak mabuk minta utang, remaja iseng, pembeli marah harga naik.
- **Maling gas LPG**: muncul di pintu belakang, harus dikejar sebelum kabur.
- **Hantu malam hari**: kuntilanak, pocong, genderuwo. Lawan dengan doa, kemenyan, atau nyanyi dangdut (dan jangan sampai pingsan karena takut).
- **Kejadian lain**: preman minta uang keamanan, listrik padam, hujan, kehabisan stok.
- **Progres**: uang, reputasi, level/XP, dan upgrade (senter, pentungan, gembok tabung, kulkas, kemenyan).
