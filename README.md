Chatbot Gemini AI Sederhana

Ini adalah proyek chatbot minimalis yang menggunakan Google Gemini AI (model gemini-2.5-flash-preview-09-2025) untuk memproses dan merespons input pengguna.

Seluruh aplikasi (HTML, CSS, dan JavaScript) terdapat dalam satu file (gemini_chatbot.html) agar mudah dijalankan dan dipahami.

✨ Fitur

Antarmuka obrolan yang bersih dan responsif.

Dibangun dengan Tailwind CSS untuk styling modern.

Terhubung langsung ke Gemini API untuk respons cerdas.

Indikator "mengetik" sederhana saat bot sedang memproses balasan.

Penanganan error dasar dan exponential backoff untuk panggilan API.

🛠️ Teknologi yang Digunakan

HTML5

Tailwind CSS (dimuat melalui CDN)

JavaScript (Vanilla JS, ES6+ async/await)

Google Gemini API

⚠️ Prasyarat

Sebelum Anda dapat menjalankan chatbot ini di komputer lokal Anda, pastikan Anda memiliki:

Web Browser (Contoh: Google Chrome, Firefox, Microsoft Edge).

Teks Editor (Contoh: VS Code, Notepad, Sublime Text).

Koneksi Internet (Untuk memuat Tailwind dan menghubungi API).

Google Gemini API Key (Kunci API).

🚀 Cara Menjalankan

Ikuti langkah-langkah ini untuk menjalankan chatbot di komputer Anda:

Langkah 1: Dapatkan API Key Gemini

Buka situs Google AI Studio.

Masuk dengan akun Google Anda.

Buat proyek baru jika Anda belum memilikinya.

Klik "Get API key" (Dapatkan Kunci API) untuk membuat kunci baru.

Salin (copy) API key yang baru saja Anda buat. Jaga kerahasiaannya.

Langkah 2: Siapkan File Chatbot

Salin seluruh kode dari file gemini_chatbot.html.

Buka Teks Editor Anda (misalnya Notepad atau VS Code).

Tempel (paste) kode tersebut ke dalam editor.

Simpan file tersebut di komputer Anda dengan nama yang berakhiran .html, misalnya: index.html atau chatbot.html.

Langkah 3: Masukkan API Key Anda

Di dalam file .html yang baru saja Anda simpan, cari baris kode JavaScript berikut (biasanya di bagian bawah):

// ...
// API Key dibiarkan kosong, akan diinjeksi oleh lingkungan
const API_KEY = ''; 
// PERBAIKAN: Mengoreksi salah eja "generativelangugage" menjadi "generativelanguage"
const API_URL = `https://generativelanguage.googleapis.com/v1beta/models/${MODEL_NAME}:generateContent?key=${API_KEY}`;
// ...


Ubah baris const API_KEY = ''; dan masukkan API key yang Anda dapatkan dari Langkah 1.

Contoh:

const API_KEY = 'AlzaSyB..._MASUKKAN_KUNCI_ANDA_DI_SINI_...lke64'; 


Langkah 4: Buka di Browser

Temukan file .html yang sudah Anda simpan di komputer Anda.

Klik dua kali file tersebut.

File itu akan otomatis terbuka di web browser default Anda.

Chatbot Anda sekarang seharusnya sudah berjalan dan siap digunakan!
