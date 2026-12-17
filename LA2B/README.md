# Info JTMK — pelan laman web

- Nama:HUSNA MARISSA BT MOHD SABILA
- No. pendaftaran:10DIT26F1261
- Tema: Info JTMK (Jabatan Teknologi Maklumat & Komunikasi, Politeknik Balik Pulau)

## Halaman

| Fail | Halaman | Tujuan |
|---|---|---|
| index.html | Utama | Pengenalan jabatan dan aktiviti |
| akademik.html | Akademik | Program, trek pengajian, kerjaya graduan dan kira purata markah |
| galeri.html | Galeri | Gambar makmal dan aktiviti jabatan, muat turun gambar |
| daftar.html | Daftar Minat | Borang minat dengan semakan |
| tentang.html | Tentang Kami | Siapa kami, unit, lokasi dan hubungi |

Specificity test (index.html, header h1)
1. h1 vs .hero h1 → winner: .hero because it has higher specificity than h1.
2. + #ujian → winner: #ujian because an ID selector has higher specificity than a class or element selector.
3. + style="color: pink;" → winner: inline style because inline style have higher priority than normal CSS selector.
4. h1 rule moved to the end → winner: Inline style (pink) because inline style still has higher priority, even when the h1 rule is moved to the bottom. 

/* Type of CSS | Where in my website | Why there
External    | css/style.css (all 5 pages) |Same style for all pages.
Internal    | akademik.html <style> |Style for one page only.
Inline      | tentang.html map style="" |Style for one item only.   */