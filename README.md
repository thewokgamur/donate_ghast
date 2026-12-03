# Starlight Support — GitHub Pages

Template halaman dukungan statis dengan ilustrasi `assets/character.webp` dan tombol Sociabuzz.

## File
- `index.html` — struktur halaman dan script Sociabuzz
- `style.css` — seluruh tampilan/responsive
- `assets/character.webp` — gambar karakter yang kamu kirim

## Preview lokal
Buka `index.html` langsung di browser, atau jalankan server lokal:
```bash
python -m http.server 8000
```
Lalu buka http://localhost:8000.

## Hosting gratis dengan GitHub Pages
1. Login ke https://github.com dan buat repository baru, misalnya `donate-page`.
2. Pilih **Public** (atau Private jika paket/akunmu mendukung Pages untuk repo private).
3. Upload `index.html`, `style.css`, dan folder `assets` ke root repository. Jangan upload file ZIP saja.
4. Buka **Settings → Pages**.
5. Pada **Build and deployment**, pilih **Deploy from a branch**.
6. Pilih branch `main`, folder `/(root)`, lalu klik **Save**.
7. Tunggu proses deploy selesai. URL situs akan muncul di halaman Pages, biasanya:
   `https://USERNAME.github.io/donate-page/`

Jika ingin URL `https://USERNAME.github.io/`, nama repository harus persis `USERNAME.github.io`.

## Catatan integrasi
- Tombol Sociabuzz menggunakan script dan identitas yang kamu berikan.
- Form nominal/nama/pesan dan pilihan metode pembayaran saat ini hanya tampilan (front-end). Form belum mengirim nominal atau pesan ke Sociabuzz karena belum ada endpoint/API integrasi.
- Metode pembayaran yang benar-benar tersedia ditentukan oleh akun/halaman Sociabuzz saat pengunjung membuka widget.
- Ganti nama `Dedi Damdam`, handle, teks, warna, dan gambar melalui `index.html` / `style.css` sesuai kebutuhan.
