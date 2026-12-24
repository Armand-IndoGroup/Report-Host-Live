# Laporan Harian Host Live

Form laporan pengganti Tally. Website statis (GitHub Pages) yang menulis langsung ke Google Sheet
**Form Laporan Harian Host Live (Indogroup)** → tab `RAW_DATA`, kolom A–P (sama persis seperti Tally),
sehingga DASHBOARD LIVE, CEK LAPORAN, KREDIT, dll. tetap berjalan tanpa diubah.

```
index.html   style.css   app.js   config.js      ← website (GitHub Pages)
apps-script/Code.gs                               ← penghubung ke Google Sheet (dipasang di Apps Script)
```

## Fitur
- Nama host diambil dari **ROSTER** (hanya yang berstatus Aktif di tanggal live).
- **Brand otomatis** dari ROSTER; centang "Live untuk brand lain" bila memang membantu brand lain.
- **Cegah laporan dobel**: sesi yang sama (host + tanggal + platform + jam) ditolak; jam yang bertabrakan diberi peringatan.
- **Cek jam & tanggal**: tanggal tidak boleh di masa depan, durasi ditampilkan, lewat tengah malam dikenali.
- **Pengingat per tanggal & sesi**: setelah memilih nama, host melihat laporan yang belum masuk
  sepanjang bulan dari Tanggal Live yang dipilih (tanggal 1–7 ikut bulan sebelumnya), termasuk sesi/platform yang belum lengkap (mis. "Sesi 2 Shopee" atau "Baru 1 dari 2 sesi").
  Sumbernya sheet tersembunyi `SESI` di Google Sheet. Sesi yang dibebaskan admin (PENGATURAN tabel D)
  dan izin setengah hari di ROSTER tidak dihitung.
- Setelah kirim: tombol **"Kirim platform lain (sesi sama)"** — tanggal, nama, jam tetap terisi.
- **Nama tidak diingat** — aman untuk komputer yang dipakai bergantian; host wajib memilih nama setiap kali.
- **Tampilan komputer 2 kolom** (Host & Platform di kiri, Performa & tombol Kirim di kanan); di HP tetap 1 kolom.
- **Keyboard**: `Enter` pindah ke kotak berikutnya, `Ctrl`+`Enter` kirim.
- **Angka**: angka bulat boleh pakai titik ribuan (`12.500`); Jumlah Share & Klik Produk Shopee boleh desimal (`13,2`).

- **Checklist per tanggal**: peringatan menampilkan tabel Sesi × Platform (✓ masuk, ✗ belum, *bebas* dibebaskan admin, – tidak wajib). Platform wajib mengikuti kebiasaan host di bulan itu (TikTok **dan** Shopee bila > 50% hari kerjanya live di keduanya).
- **Tampilan Batik Frost** (glassmorphism): kartu kaca di atas latar krem bermotif bunga logo; blur otomatis dimatikan di perangkat lemah.
- **Tombol Hari ini / Kemarin** di bawah kolom tanggal, plus tanggal tertulis lengkap (mis. "Rabu, 25 November 2026").
- **Jam 24 jam dipilih dari daftar** (jam 00–23, menit 00–59) — tidak ada lagi AM/PM.
- **Error per kolom** muncul langsung di bawah kotaknya saat pindah kotak.
- **HP**: header ringkas, peringatan dilipat jadi satu baris (ketuk "Lihat"), tombol Kirim selalu terlihat di bawah layar beserta ringkasan isian.
- **Halaman sukses** menampilkan angka yang dikirim + laporan tanggal itu yang sudah masuk & yang masih kurang.
- **Animasi memuat** (skeleton) saat daftar nama & peringatan dimuat.
- **Peringatan angka/jam janggal** sebelum kirim (durasi > 6 jam atau < 15 menit, jam selesai lebih awal, Views > Impressions, Viewers > Views, semua angka 0, Terjual/Views jauh di atas rata-rata host 30 hari terakhir). Host bisa tetap kirim dengan tombol "Data sudah benar, kirim".
- **Font Plus Jakarta Sans** untuk semua teks, angka berlebar seragam; teks kotak isian 16 px (HP tidak auto-zoom), teks minimal 13 px, kontras abu-abu lebih gelap, kartu kaca lebih solid, motif lebih samar.
- **Tema terang / gelap**: otomatis mengikuti pengaturan HP/komputer, atau pilih sendiri lewat tombol di pojok kanan atas (Otomatis → Terang → Gelap); pilihan diingat di perangkat itu.
- **Ikon tab browser** memakai simbol logo Batik Indonesia Group (`img/`).

## Pasang (sekali saja)

### 1. Apps Script (akun Google pemilik / editor sheet)
1. Buka Google Sheet laporan → **Extensions → Apps Script**.
2. Hapus isi `Code.gs`, tempel isi file `apps-script/Code.gs`, simpan.
3. Pilih fungsi `tesKoneksi` → **Run** → beri izin (Allow).
4. **Deploy → New deployment** → jenis **Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
5. Salin **Web app URL** (berakhiran `/exec`).

### 2. Website
1. Buka `config.js`, isi `window.API_URL = "URL_/exec_tadi";`, commit.
2. Repo → **Settings → Pages** → Source: *Deploy from a branch* → `main` / `(root)` → Save.
3. Link website: `https://<username>.github.io/<nama-repo>/`.

> Kalau `API_URL` kosong atau salah, website menampilkan pesan merah **"belum tersambung"** dan tombol kirim dikunci.

### v11 (24 Des 2026) — live non-stop bergilir (Batik Indonesia)
- Kalau brand host = Indonesia, muncul kotak **Giliran Host Live**: pengirim memilih host tiap giliran dan jam serahnya; giliran terakhir otomatis nama pengirim. Ada pilihan "Bukan non-stop hari ini" (ada jeda → setiap host lapor sendiri).
- Giliran harus tersambung tanpa jeda; disimpan di RAW_DATA kolom Q ("16:00–20:00 Dimas; 20:00–00:00 Bakti"). KREDIT membagi jam & angka ke tiap host sesuai giliran.
- "Kirim platform lain" memakai giliran yang sama. Peringatan durasi > 6 jam tidak muncul untuk laporan bergiliran.
- Apps Script v11: memeriksa giliran (tanpa jeda, pengirim = giliran terakhir, host aktif) dan sheet SESI hanya menagih pengirim (TikTok & Shopee).
- Setelah menempel Code.gs v11: Deploy → Manage deployments → Edit → New version (tidak perlu menjalankan pasangOtomatis lagi).

### v10 (5 Des 2026)
- Status "laporan yang belum lengkap" tiap host disiapkan tiap 15 menit di cache → memilih nama instan.
- Daftar nama disimpan di browser → langsung muncul saat halaman dibuka.
- Laporan dengan jam yang belum terjadi ditolak (cegah salah tanggal).
- Website mengecek baris kosong terakhir sebelum menulis (tidak menimpa baris Tally/manual, tidak meninggalkan celah).
- Setelah menempel Code.gs v10: jalankan `pasangOtomatis` sekali (juga menghapus baris kosong di RAW_DATA), lalu Deploy → New version.

### Memperbarui Apps Script (wajib setelah versi ini — v9, 2 Des 2026)
1. Tempel ulang `apps-script/Code.gs`, simpan.
2. Di toolbar pilih fungsi **pasangOtomatis** → **Run** (sekali saja; izinkan akses jika diminta).
   Ini memasang pemicu 15 menit yang menghitung sheet SESI dan menyiapkan cache supaya kirim laporan cepat.
3. **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy**.

Catatan v9: sheet SESI tidak lagi berisi rumus — isinya diperbarui otomatis setiap 15 menit.
Nama host baru di ROSTER muncul di website paling lambat 15 menit (atau jalankan `hitungSesi` manual).
Jangan menambah baris manual di paling bawah RAW_DATA; kalau terpaksa, jalankan `hitungSesi` sesudahnya.

### Mengubah kode Apps Script nanti
Setelah mengedit `Code.gs`: **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy**
(URL tetap sama, tidak perlu ubah `config.js`).

## Catatan teknis
- `Submitted at` (kolom C) disimpan dalam **UTC**, sama seperti Tally, agar aturan terlambat (H+1 17:00 WIB) tetap benar.
- Submission ID diawali `W` dan Respondent ID = `web`, jadi laporan dari website mudah dibedakan dari Tally.
- Script memakai kunci (LockService) agar dua laporan yang dikirim bersamaan tidak saling menimpa.
- Tidak ada kunci rahasia di repo ini — aman sebagai repo publik.
