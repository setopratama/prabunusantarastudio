# Prabu Nusantara Studio - Web Hosting

Repositori ini berisi file statis untuk landing page utama dan halaman kebijakan privasi (Privacy Policy) aplikasi Android di bawah naungan **Prabu Nusantara Studio**.

## 🌐 Domain Utama
[https://prabunusantarastudio.my.id](https://prabunusantarastudio.my.id)

## 📁 Struktur Direktori
Proyek ini dikelola menggunakan Firebase Hosting dengan struktur folder sebagai berikut:

* `/public/index.html` : Landing page utama studio.
* `/public/tebakangka/` : Direktori khusus untuk aplikasi "Tebak Angka".
    * `privacy-policy.html` : Dokumen kebijakan privasi untuk syarat Google Play Console.

## 🚀 Teknologi yang Digunakan
* **Firebase Hosting**: Infrastruktur hosting gratis (Spark Plan).
* **Custom Domain**: Integrasi domain `.my.id`.
* **SSL/TLS**: Keamanan HTTPS otomatis dari Google.

## 🛠 Cara Update/Deploy
Jika Anda melakukan perubahan pada file HTML, ikuti langkah berikut untuk memperbarui website:

1.  Buka Terminal/CMD di folder proyek ini.
2.  Pastikan Anda sudah login ke Firebase:
    ```bash
    firebase login
    ```
3.  Jalankan perintah deploy:
    ```bash
    firebase deploy
    ```

## 📝 Catatan Penting untuk Play Console
Saat mendaftarkan aplikasi di Google Play Console, gunakan URL berikut untuk bagian Privacy Policy:
`https://prabunusantarastudio.my.id/tebakangka/privacy-policy.html`

---
**Maintained by:** Prabu Nusantara Studio  
**Last Updated:** 2026