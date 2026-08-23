# panduan-modifikasi-firefox

# 🦊 Cara Kustomisasi Tema Minimalis Firefox (Manga Style)

Panduan ringkas untuk memodifikasi tampilan halaman utama dan sidebar Firefox menggunakan file CSS kustom.

---

## 🛠️ Langkah 1: Aktifkan Fitur Lembar Gaya (Stylesheet)
Firefox memerlukan izin manual agar bisa membaca file CSS kustom buatan pengguna:
1. Buka Firefox, ketik `about:config` di kolom URL, lalu tekan **Enter**.
2. Klik tombol **"Accept the Risk and Continue"**.
3. Cari preferensi: `toolkit.legacyUserProfileCustomizations.stylesheets`.
4. Klik dua kali pada preferensi tersebut untuk mengubah nilainya menjadi **`true`**.

---

## 📂 Langkah 2: Buat Folder dan File Konfigurasi
Seluruh script kustomisasi harus diletakkan di dalam folder profil internal Firefox:
1. Ketik `about:support` di kolom URL Firefox, lalu tekan **Enter**.
2. Cari bagian **Profile Folder**, lalu klik tombol **Open Folder**.
3. Di dalam folder profil tersebut, buat folder baru bernama **`chrome`** (gunakan huruf kecil semua).
4. Masuk ke folder `chrome`, lalu buat dua file teks kosong berikut:
   * **`userContent.css`** (Digunakan untuk memodifikasi isi halaman seperti kotak pencarian, menghilangkan logo Google, dan menyembunyikan menu pintasan).
   * **`userChrome.css`** (Digunakan untuk memodifikasi tampilan luar browser seperti membuat sidebar menjadi transparan dan auto-hide).

---

## 📝 Langkah 3: Isi dan Terapkan Script CSS
1. Buka masing-masing file teks tersebut menggunakan Notepad atau VS Code.
2. Tempelkan script kode CSS kustom Anda ke dalam file yang sesuai, lalu **Simpan (Save)**.
3. Pasang gambar latar belakang bertema manga secara manual melalui menu pengaturan halaman baru bawaan Firefox.

---

## 🚀 Langkah 4: Muat Ulang Browser (Restart)
Setiap kali Anda mengubah isi file CSS, Firefox harus dimuat ulang sepenuhnya:
1. Ketik `about:restartrequired` di kolom URL atas, lalu tekan **Enter**.
2. Klik tombol **"Restart Firefox"**.
3. Buka Tab Baru (`Ctrl + T`) atau buka Sidebar (`Ctrl + B`) untuk melihat hasil kustomisasi Anda.
