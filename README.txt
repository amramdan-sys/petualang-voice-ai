PETUALANG VOICE AI v2.0 — PAKET WEBSITE

Isi paket:
- index.html, styles.css, app.js, ui.js, dsp.js, g2p.js, en_dict.js, wav.js
- models/arbo_paradee_8m.onnx dan models/vocab.json
- samples/: contoh audio Nina dan Omar dari proyek sumber

FITUR STUDIO
- Sintesis teks Bahasa Indonesia dan Inggris.
- Lima persona suara pria di studio: Arbo, Bimo, Dimas, Danu, dan Bayu.
- Pengaturan kecepatan.
- Unduh hasil audio WAV.
- Model diproses di browser menggunakan ONNX Runtime Web dan disimpan ke cache browser setelah diunduh.
- Tidak memerlukan API Key atau server TTS berbayar.

CATATAN PENTING
1. Model yang disertakan adalah Paradee-8M (sekitar 9 MB), bukan model VITS Nina/Omar.
2. Nina dan Omar pada bagian sampel adalah berkas audio contoh. Bukan pilihan suara aktif pada Studio WASM.
3. Studio saat ini mendukung Bahasa Indonesia dan Inggris. Belum ada dukungan yang terverifikasi untuk Arab, Sunda, atau Jawa.
4. Lima nama persona suara pria merupakan variasi karakter hasil pemrosesan DSP dari model yang sama, bukan lima model suara independen.
5. Pemrosesan lokal membutuhkan browser modern dan koneksi internet pertama kali untuk memuat pustaka ONNX Runtime dari CDN dan mengunduh model. Setelah model tersimpan di cache, sebagian fungsi dapat digunakan kembali tanpa mengunduh model.
6. Performa bergantung pada kemampuan komputer/HP dan browser. Model sekitar 9 MB, tetapi runtime browser dan memori tambahan juga diperlukan.

CARA MEMPERBARUI WEBSITE GITHUB PAGES
1. Ekstrak ZIP ini di komputer.
2. Buka repository GitHub: petualang-voice-ai.
3. Klik Add file > Upload files.
4. Unggah SEMUA ISI folder petualang_voice_ai_v2 ke root repository (jangan unggah folder induk sebagai satu folder tambahan).
   Pastikan index.html berada langsung di root repository.
   Pastikan folder models dan samples ikut terunggah dengan struktur yang sama.
5. Jika GitHub bertanya tentang file yang sudah ada, pilih untuk mengganti/commit perubahan.
6. Klik Commit changes.
7. Tunggu GitHub Pages selesai menerbitkan perubahan, lalu muat ulang website.

JANGAN HAPUS file lama sebelum paket baru siap diunggah. Sebaiknya simpan salinan ZIP versi lama sebagai cadangan.

KREDIT
Mesin dan kode sumber ArboTTS Demo oleh ARBO-TEAM:
https://github.com/ARBO-TEAM/arbotts-demo
Proyek utama:
https://github.com/ARBO-TEAM/arboTTS
