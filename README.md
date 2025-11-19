<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Definisi Dasar Dari Keberanian?", "id": "Bertindak Walaupun Merasa Takut." },
  { "en": "Apakah Pemberani Berarti Tidak Punya Rasa Takut?", "id": "Tidak, Mereka Mampu Mengendalikannya." },
  { "en": "Apa Langkah Awal Untuk Menjadi Pemberani?", "id": "Akui Bahwa Anda Sedang Takut." },
  { "en": "Kenapa Kita Perlu Memiliki Sikap Berani?", "id": "Agar Hidup Lebih Berkembang." },
  { "en": "Apa Musuh Terbesar Dari Keberanian?", "id": "Ragu Dan Pikirkan Berlebihan." },
  { "en": "Bagaimana Cara Melatih Otot Keberanian?", "id": "Lakukan Hal Kecil Yang Menakutkan." },
  { "en": "Apa Itu Zona Nyaman (Comfort Zone)?", "id": "Kondisi Aman Tapi Tidak Berkembang." },
  { "en": "Kenapa Harus Keluar Dari Zona Nyaman?", "id": "Untuk Mencapai Potensi Maksimal." },
  { "en": "Apa Resiko Terbesar Jika Tidak Berani?", "id": "Menyesal Di Kemudian Hari." },
  { "en": "Bagaimana Cara Mengatasi Rasa Takut Gagal?", "id": "Anggap Kegagalan Sebagai Pelajaran." },
  { "en": "Apa Peran Pernapasan Dalam Membangun Keberanian?", "id": "Menenangkan Sistem Saraf Pusat." },
  { "en": "Apa Yang Dimaksud Dengan Keberanian Moral?", "id": "Berani Membela Kebenaran." },
  { "en": "Bagaimana Cara Menghadapi Kritik Orang Lain?", "id": "Fokus Pada Peningkatan Diri." },
  { "en": "Apa Hubungan Antara Kepercayaan Diri Dan Keberanian?", "id": "Saling Menguatkan Satu Sama Lain." },
  { "en": "Bagaimana Cara Menghentikan Pikiran Negatif?", "id": "Ganti Dengan Afirmasi Positif." },
  { "en": "Apa Itu Afirmasi Positif?", "id": "Kata Penguat Untuk Diri Sendiri." },
  { "en": "Kapan Waktu Terbaik Untuk Berlatih Berani?", "id": "Saat Ini Juga." },
  { "en": "Apa Dampak Menunda Pekerjaan Terhadap Keberanian?", "id": "Menambah Rasa Cemas." },
  { "en": "Bagaimana Cara Berani Berbicara Di Depan Umum?", "id": "Kuasai Materi Dan Berlatih." },
  { "en": "Apa Itu Rasa Takut Irrasional?", "id": "Takut Tanpa Alasan Logis." },
  { "en": "Bagaimana Cara Mengubah Ketakutan Menjadi Kekuatan?", "id": "Jadikan Rasa Takut Sebagai Motivasi." },
  { "en": "Apa Manfaat Memiliki Mentor?", "id": "Mendapat Panduan Dan Dukungan." },
  { "en": "Bagaimana Cara Menghadapi Penolakan?", "id": "Jangan Masukkan Ke Dalam Hati." },
  { "en": "Apa Itu Visualisasi Kesuksesan?", "id": "Membayangkan Diri Berhasil." },
  { "en": "Kenapa Visualisasi Penting Untuk Keberanian?", "id": "Melatih Otak Merasa Siap." },
  { "en": "Apa Yang Harus Dilakukan Saat Gagal?", "id": "Evaluasi Dan Coba Lagi." },
  { "en": "Bagaimana Postur Tubuh Mempengaruhi Keberanian?", "id": "Postur Tegak Meningkatkan Percaya Diri." },
  { "en": "Apa Itu Pose Kekuatan (Power Posing)?", "id": "Berdiri Tegak Agar Merasa Kuat." },
  { "en": "Berapa Lama Perlu Berlatih Pose Kekuatan?", "id": "Dua Menit Sebelum Beraksi." },
  { "en": "Apa Yang Dimaksud Dengan Pertumbuhan Pola Pikir?", "id": "Keyakinan Bahwa Kemampuan Bisa Diasah." },
  { "en": "Bagaimana Cara Melawan Rasa Malu?", "id": "Fokus Pada Tujuan Bukan Diri." },
  { "en": "Apa Itu Sindrom Penipu (Imposter Syndrome)?", "id": "Merasa Tidak Pantas Sukses." },
  { "en": "Bagaimana Mengatasi Sindrom Penipu?", "id": "Ingat Prestasi Di Masa Lalu." },
  { "en": "Apa Efek Olahraga Terhadap Keberanian?", "id": "Meningkatkan Hormon Kebahagiaan." },
  { "en": "Bagaimana Cara Mengambil Keputusan Sulit?", "id": "Timbang Untung Dan Rugi." },
  { "en": "Apa Itu Analisis Risiko?", "id": "Memperhitungkan Kemungkinan Terburuk." },
  { "en": "Kenapa Persiapan Matang Meningkatkan Keberanian?", "id": "Mengurangi Ketidakpastian." },
  { "en": "Apa Itu Keberanian Fisik?", "id": "Berani Menghadapi Bahaya Tubuh." },
  { "en": "Apa Itu Keberanian Sosial?", "id": "Berani Berinteraksi Dengan Orang." },
  { "en": "Bagaimana Cara Memulai Percakapan Dengan Orang Asing?", "id": "Mulai Dengan Senyuman Dan Sapaan." },
  { "en": "Apa Itu Rasa Cemas (Anxiety)?", "id": "Kekhawatiran Akan Masa Depan." },
  { "en": "Bagaimana Cara Hidup Di Masa Kini?", "id": "Fokus Pada Apa Yang Dikerjakan." },
  { "en": "Apa Peran Tidur Cukup Bagi Mental?", "id": "Menjaga Emosi Tetap Stabil." },
  { "en": "Kenapa Kejujuran Membutuhkan Keberanian?", "id": "Karena Kebenaran Bisa Menyakitkan." },
  { "en": "Bagaimana Cara Mengatakan Tidak?", "id": "Katakan Dengan Sopan Dan Tegas." },
  { "en": "Apa Manfaat Menetapkan Batasan Diri?", "id": "Melindungi Kesehatan Mental." },
  { "en": "Bagaimana Cara Menghadapi Orang Yang Mengintimidasi?", "id": "Tetap Tenang Dan Tatap Mata." },
  { "en": "Apa Itu Kontak Mata?", "id": "Menatap Mata Lawan Bicara." },
  { "en": "Kenapa Kontak Mata Itu Penting?", "id": "Menunjukkan Rasa Percaya Diri." },
  { "en": "Bagaimana Cara Melatih Kontak Mata?", "id": "Latih Dengan Teman Dekat." },
  { "en": "Apa Yang Dimaksud Dengan Integritas?", "id": "Konsisten Dalam Tindakan Dan Nilai." },
  { "en": "Bagaimana Cara Menjadi Pemimpin Yang Berani?", "id": "Ambil Tanggung Jawab Penuh." },
  { "en": "Apa Itu Tanggung Jawab?", "id": "Siap Menanggung Segala Resiko." },
  { "en": "Bagaimana Cara Mengatasi Rasa Gugup?", "id": "Tarik Napas Dalam Dan Panjang." },
  { "en": "Apa Itu Adrenalin?", "id": "Hormon Pemicu Semangat Atau Takut." },
  { "en": "Bagaimana Cara Memanfaatkan Adrenalin?", "id": "Gunakan Sebagai Energi Tambahan." },
  { "en": "Apa Pentingnya Lingkungan Yang Positif?", "id": "Mendukung Pertumbuhan Mental." },
  { "en": "Bagaimana Cara Mencari Teman Yang Mendukung?", "id": "Ikuti Komunitas Yang Positif." },
  { "en": "Apa Itu Kritik Membangun?", "id": "Saran Untuk Perbaikan Diri." },
  { "en": "Bagaimana Membedakan Kritik Dan Hinaan?", "id": "Lihat Niat Dan Cara Penyampaian." },
  { "en": "Apa Yang Harus Dilakukan Saat Dihina?", "id": "Abaikan Dan Tetap Fokus." },
  { "en": "Bagaimana Cara Memaafkan Diri Sendiri?", "id": "Terima Kesalahan Dan Perbaiki." },
  { "en": "Kenapa Dendam Menghambat Keberanian?", "id": "Menguras Energi Pikiran." },
  { "en": "Apa Itu Meditasi?", "id": "Latihan Memusatkan Pikiran." },
  { "en": "Bagaimana Meditasi Membantu Keberanian?", "id": "Membuat Pikiran Lebih Jernih." },
  { "en": "Apa Itu Jurnal Rasa Syukur?", "id": "Catatan Hal Baik Setiap Hari." },
  { "en": "Kenapa Bersyukur Membuat Kita Berani?", "id": "Fokus Pada Kelimpahan Hidup." },
  { "en": "Bagaimana Cara Menghadapi Perubahan?", "id": "Adaptasi Dengan Cepat." },
  { "en": "Apa Itu Fleksibilitas Mental?", "id": "Kemampuan Menyesuaikan Pikiran." },
  { "en": "Bagaimana Cara Menjadi Lebih Spontan?", "id": "Kurangi Perencanaan Yang Kaku." },
  { "en": "Apa Resiko Terlalu Banyak Berpikir?", "id": "Tidak Pernah Mulai Bertindak." },
  { "en": "Apa Itu Analisis Kelumpuhan (Analysis Paralysis)?", "id": "Macet Karena Terlalu Banyak Mikir." },
  { "en": "Bagaimana Cara Mengatasi Ragu Dalam Bertindak?", "id": "Gunakan Aturan Lima Detik." },
  { "en": "Apa Itu Aturan Lima Detik?", "id": "Hitung Mundur Lalu Bergerak." },
  { "en": "Siapa Penemu Aturan Lima Detik?", "id": "Mel Robbins." },
  { "en": "Bagaimana Cara Membangun Karisma?", "id": "Hadir Sepenuhnya Saat Berinteraksi." },
  { "en": "Apa Itu Empati?", "id": "Merasakan Perasaan Orang Lain." },
  { "en": "Kenapa Empati Membuat Kita Berani?", "id": "Menghilangkan Fokus Pada Diri Sendiri." },
  { "en": "Bagaimana Cara Membela Orang Lain?", "id": "Suarakan Ketidakadilan Dengan Tegas." },
  { "en": "Apa Itu Ketegasan (Assertiveness)?", "id": "Menyampaikan Hak Tanpa Menyerang." },
  { "en": "Apa Bedanya Tegas Dan Agresif?", "id": "Agresif Menyerang, Tegas Mempertahankan." },
  { "en": "Bagaimana Cara Menjadi Lebih Tegas?", "id": "Gunakan Kalimat Yang Jelas." },
  { "en": "Apa Itu Rasa Malu Toksik?", "id": "Rasa Malu Yang Melumpuhkan." },
  { "en": "Bagaimana Cara Melepaskan Masa Lalu?", "id": "Fokus Pada Masa Depan." },
  { "en": "Apa Itu Trauma?", "id": "Luka Batin Akibat Kejadian Buruk." },
  { "en": "Bagaimana Cara Pulih Dari Trauma?", "id": "Cari Bantuan Profesional." },
  { "en": "Apa Peran Psikolog?", "id": "Membantu Memahami Masalah Mental." },
  { "en": "Apakah Meminta Tolong Itu Lemah?", "id": "Tidak, Itu Tanda Keberanian." },
  { "en": "Bagaimana Cara Menghadapi Kesepian?", "id": "Nikmati Waktu Dengan Diri Sendiri." },
  { "en": "Apa Itu Kemandirian?", "id": "Mampu Berdiri Di Kaki Sendiri." },
  { "en": "Kenapa Orang Mandiri Lebih Berani?", "id": "Percaya Pada Kemampuan Sendiri." },
  { "en": "Bagaimana Cara Belajar Skill Baru?", "id": "Mulai Dari Dasar Dan Rutin." },
  { "en": "Apa Hubungan Kompetensi Dan Keberanian?", "id": "Makin Ahli Makin Berani." },
  { "en": "Bagaimana Cara Mengatasi Rasa Bosan?", "id": "Cari Tantangan Baru." },
  { "en": "Apa Itu Tantangan 30 Hari?", "id": "Melakukan Hal Baru Sebulan Penuh." },
  { "en": "Kenapa Konsistensi Itu Penting?", "id": "Membangun Kebiasaan Yang Kuat." },
  { "en": "Bagaimana Cara Menjaga Motivasi?", "id": "Ingat Kembali Tujuan Awal." },
  { "en": "Apa Itu Tujuan SMART (Specific Measurable Achievable Relevant Timebound)?", "id": "Metode Penetapan Tujuan Yang Efektif." },
  { "en": "Bagaimana Cara Merayakan Keberhasilan Kecil?", "id": "Beri Hadiah Pada Diri Sendiri." },
  { "en": "Kenapa Merayakan Itu Penting?", "id": "Meningkatkan Semangat Untuk Lanjut." },
  { "en": "Apa Itu Risiko Yang Terukur?", "id": "Bahaya Yang Sudah Dianalisis Matang." },
  { "en": "Bagaimana Cara Mengatasi Rasa Takut Ketinggian?", "id": "Lakukan Terapi Paparan Secara Bertahap." },
  { "en": "Apa Itu Perfeksionisme?", "id": "Keinginan Untuk Selalu Tampil Sempurna." },
  { "en": "Kenapa Perfeksionisme Menghambat Keberanian?", "id": "Takut Memulai Karena Takut Cacat." },
  { "en": "Bagaimana Cara Melawan Perfeksionisme?", "id": "Fokus Pada Progres Bukan Kesempurnaan." },
  { "en": "Apa Itu FOMO (Fear Of Missing Out)?", "id": "Rasa Takut Ketinggalan Tren Terkini." },
  { "en": "Bagaimana Cara Mengatasi FOMO (Fear Of Missing Out)?", "id": "Nikmati Momen Yang Sedang Dijalani." },
  { "en": "Apa Itu JOMO (Joy Of Missing Out)?", "id": "Bahagia Meski Tidak Mengikuti Tren." },
  { "en": "Bagaimana Cara Meminta Kenaikan Gaji?", "id": "Siapkan Data Prestasi Dan Negosiasi." },
  { "en": "Apa Yang Harus Dilakukan Saat Dipecat?", "id": "Tetap Tenang Dan Perbarui CV." },
  { "en": "Bagaimana Cara Memulai Bisnis Sendiri?", "id": "Mulai Dari Skala Kecil Dulu." },
  { "en": "Apa Itu Kegagalan Bisnis?", "id": "Bagian Alami Dari Proses Belajar." },
  { "en": "Bagaimana Cara Menghadapi Klien Yang Marah?", "id": "Dengarkan Keluhan Dan Berikan Solusi." },
  { "en": "Apa Itu Ketahanan Mental (Resilience)?", "id": "Kemampuan Bangkit Setelah Jatuh Terpuruk." },
  { "en": "Bagaimana Cara Melatih Ketahanan Mental?", "id": "Hadapi Masalah Jangan Menghindarinya." },
  { "en": "Apa Itu Stoikisme?", "id": "Filosofi Fokus Pada Kendali Diri." },
  { "en": "Bagaimana Stoikisme Membantu Keberanian?", "id": "Mengajarkan Menerima Hal Di Luar Kendali." },
  { "en": "Apa Itu Jurnal Bayangan (Shadow Work)?", "id": "Menulis Sisi Gelap Diri Sendiri." },
  { "en": "Kenapa Kita Harus Mengenal Sisi Gelap?", "id": "Agar Bisa Berdamai Dengan Diri." },
  { "en": "Bagaimana Cara Mengaku Salah?", "id": "Katakan Maaf Tanpa Mencari Alasan." },
  { "en": "Apakah Menangis Itu Tanda Lemah?", "id": "Tidak, Itu Pelepasan Emosi Wajar." },
  { "en": "Bagaimana Cara Menolak Ajakan Teman?", "id": "Tolak Dengan Halus Dan Jujur." },
  { "en": "Apa Resiko Menjadi People Pleaser?", "id": "Kehilangan Jati Diri Sendiri." },
  { "en": "Apa Itu People Pleaser?", "id": "Orang Yang Selalu Menyenangkan Lainnya." },
  { "en": "Bagaimana Berhenti Menjadi People Pleaser?", "id": "Prioritaskan Kebahagiaan Diri Sendiri Dulu." },
  { "en": "Apa Itu Manipulasi Gaslighting?", "id": "Membuat Orang Meragukan Ingatan Sendiri." },
  { "en": "Bagaimana Menghadapi Pelaku Gaslighting?", "id": "Percaya Pada Fakta Dan Intuisi." },
  { "en": "Apa Itu Intuisi?", "id": "Perasaan Hati Yang Memberi Petunjuk." },
  { "en": "Kapan Harus Mengikuti Intuisi?", "id": "Saat Data Logis Tidak Tersedia." },
  { "en": "Bagaimana Cara Bepergian Sendirian (Solo Traveling)?", "id": "Riset Lokasi Dan Tetap Waspada." },
  { "en": "Apa Manfaat Bepergian Sendirian?", "id": "Melatih Kemandirian Dan Keberanian Memutuskan." },
  { "en": "Bagaimana Cara Makan Sendiri Di Restoran?", "id": "Bawa Buku Atau Nikmati Makanan." },
  { "en": "Apa Itu Rasa Canggung?", "id": "Perasaan Tidak Nyaman Dalam Interaksi." },
  { "en": "Bagaimana Mengatasi Rasa Canggung?", "id": "Tertawakan Diri Sendiri Dan Rileks." },
  { "en": "Apa Itu Karakter Pengecut?", "id": "Suka Lari Dari Tanggung Jawab." },
  { "en": "Bagaimana Mengubah Sifat Pengecut?", "id": "Mulai Ambil Tanggung Jawab Kecil." },
  { "en": "Apa Hubungan Disiplin Dan Keberanian?", "id": "Disiplin Membangun Kebiasaan Melakukan Hal Sulit." },
  { "en": "Bagaimana Cara Mandi Air Dingin Membantu Mental?", "id": "Melatih Tubuh Menerima Ketidaknyamanan." },
  { "en": "Apa Itu Terapi Paparan (Exposure Therapy)?", "id": "Menghadapi Sumber Takut Secara Bertahap." },
  { "en": "Bagaimana Cara Mengatasi Demam Panggung?", "id": "Fokus Pada Pesan Bukan Penonton." },
  { "en": "Apa Itu Teknik Grounding?", "id": "Teknik Menapakkan Kaki Ke Bumi." },
  { "en": "Kapan Teknik Grounding Digunakan?", "id": "Saat Merasa Panik Atau Cemas." },
  { "en": "Bagaimana Cara Melakukan Teknik 5-4-3-2-1?", "id": "Sebutkan Lima Benda Yang Terlihat." },
  { "en": "Apa Itu Serangan Panik (Panic Attack)?", "id": "Rasa Takut Intens Secara Tiba-Tiba." },
  { "en": "Bagaimana Menolong Orang Yang Panik?", "id": "Temani Dan Pandu Atur Napas." },
  { "en": "Apa Itu Keberanian Finansial?", "id": "Berani Mengambil Keputusan Uang Cerdas." },
  { "en": "Bagaimana Cara Mulai Berinvestasi?", "id": "Pelajari Instrumen Dasar Dan Mulai." },
  { "en": "Apa Resiko Tidak Berinvestasi?", "id": "Uang Tergerus Oleh Laju Inflasi." },
  { "en": "Bagaimana Cara Menagih Hutang Teman?", "id": "Ingatkan Dengan Sopan Tapi Tegas." },
  { "en": "Apa Itu Kerentanan (Vulnerability)?", "id": "Berani Terbuka Tentang Perasaan Diri." },
  { "en": "Kenapa Kerentanan Menciptakan Koneksi?", "id": "Orang Lebih Suka Sifat Asli." },
  { "en": "Siapa Penulis Buku Daring Greatly?", "id": "Brene Brown." },
  { "en": "Apa Pesan Utama Brene Brown?", "id": "Berani Menjadi Tidak Sempurna." },
  { "en": "Bagaimana Cara Minta Maaf Duluan?", "id": "Turunkan Ego Dan Ucapkan Maaf." },
  { "en": "Apa Itu Ego?", "id": "Rasa Aku Yang Ingin Diakui." },
  { "en": "Kapan Ego Menjadi Musuh?", "id": "Saat Menghalangi Kita Belajar." },
  { "en": "Bagaimana Cara Mendengarkan Aktif?", "id": "Simak Tanpa Memotong Pembicaraan Lawan." },
  { "en": "Kenapa Mendengarkan Butuh Keberanian?", "id": "Karena Kita Mungkin Mendengar Kebenaran Pahit." },
  { "en": "Apa Itu Debat Sehat?", "id": "Adu Argumen Tanpa Serangan Pribadi." },
  { "en": "Bagaimana Cara Menyampaikan Kritik?", "id": "Gunakan Metode Roti Lapis (Sandwich)." },
  { "en": "Apa Itu Metode Sandwich?", "id": "Pujian, Kritik, Lalu Pujian Lagi." },
  { "en": "Bagaimana Cara Menghadapi Perundungan (Bullying)?", "id": "Laporkan Dan Jangan Lawan Sendirian." },
  { "en": "Apa Itu Cyberbullying?", "id": "Perundungan Lewat Media Sosial." },
  { "en": "Bagaimana Cara Detoks Media Sosial?", "id": "Hapus Aplikasi Selama Beberapa Hari." },
  { "en": "Apa Manfaat Detoks Digital?", "id": "Pikiran Lebih Tenang Dan Fokus." },
  { "en": "Apa Itu Membandingkan Diri?", "id": "Melihat Kelebihan Orang Lain." },
  { "en": "Kenapa Membandingkan Diri Itu Buruk?", "id": "Mencuri Kebahagiaan Diri Sendiri." },
  { "en": "Dengan Siapa Kita Harus Bersaing?", "id": "Dengan Diri Kita Kemarin." },
  { "en": "Apa Itu Sifat Optimis?", "id": "Melihat Sisi Baik Segala Hal." },
  { "en": "Apa Bedanya Optimis Dan Realistis?", "id": "Realistis Melihat Fakta Sesuai Ada." },
  { "en": "Bagaimana Menjadi Optimis Realistis?", "id": "Harapkan Terbaik Tapi Siap Terburuk." },
  { "en": "Apa Itu Keputusasaan?", "id": "Hilangnya Harapan Akan Masa Depan." },
  { "en": "Bagaimana Bangkit Dari Putus Asa?", "id": "Cari Satu Alasan Untuk Bertahan." },
  { "en": "Apa Itu Penundaan (Procrastination)?", "id": "Menunda Pekerjaan Yang Seharusnya Dilakukan." },
  { "en": "Apa Akar Dari Penundaan?", "id": "Rasa Takut Gagal Atau Bosan." },
  { "en": "Bagaimana Cara Menggunakan Teknik Pomodoro?", "id": "Kerja Dua Puluh Lima Menit." },
  { "en": "Apa Manfaat Teknik Pomodoro?", "id": "Mencegah Kelelahan Dan Menjaga Fokus." },
  { "en": "Bagaimana Cara Bangun Pagi?", "id": "Jauhkan Alarm Dari Tempat Tidur." },
  { "en": "Apa Hubungan Tidur Dan Keberanian?", "id": "Kurang Tidur Memicu Rasa Cemas." },
  { "en": "Bagaimana Cara Mengelola Stres?", "id": "Lakukan Hobi Yang Menyenangkan." },
  { "en": "Apa Itu Hobi Produktif?", "id": "Kegiatan Santai Yang Menghasilkan Karya." },
  { "en": "Bagaimana Cara Belajar Bahasa Asing?", "id": "Berani Bicara Meski Tata Bahasa Salah." },
  { "en": "Kenapa Takut Salah Bahasa Itu Wajar?", "id": "Karena Kita Sedang Proses Belajar." },
  { "en": "Apa Itu Keberanian Eksistensial?", "id": "Berani Mempertanyakan Makna Hidup." },
  { "en": "Bagaimana Menemukan Tujuan Hidup?", "id": "Coba Banyak Hal Dan Rasakan." },
  { "en": "Apa Itu Ikigai?", "id": "Konsep Bahagia Ala Orang Jepang." },
  { "en": "Apa Empat Elemen Ikigai?", "id": "Suka, Jago, Bayaran, Dibutuhkan." },
  { "en": "Bagaimana Cara Menghadapi Kematian?", "id": "Hiduplah Sepenuhnya Setiap Hari." },
  { "en": "Apa Itu Memento Mori?", "id": "Ingatlah Bahwa Engkau Akan Mati." },
  { "en": "Kenapa Mengingat Mati Itu Penting?", "id": "Agar Menghargai Waktu Yang Ada." },
  { "en": "Bagaimana Cara Membuat Keputusan Cepat?", "id": "Percaya Insting Pertama Yang Muncul." },
  { "en": "Apa Resiko Ragu-Ragu?", "id": "Kehilangan Peluang Emas Di Depan." },
  { "en": "Apa Itu Keberanian Kreatif?", "id": "Berani Membuat Karya Yang Beda." },
  { "en": "Bagaimana Mengatasi Buntu Ide (Writer's Block)?", "id": "Tulis Apa Saja Jangan Edit." },
  { "en": "Apa Itu Brainstorming?", "id": "Curah Pendapat Mencari Ide Liar." },
  { "en": "Bagaimana Cara Menerima Pujian?", "id": "Ucapkan Terima Kasih Dengan Tulus." },
  { "en": "Kenapa Sulit Menerima Pujian?", "id": "Karena Merasa Tidak Pantas Menerimanya." },
  { "en": "Apa Itu Sindrom Orang Baik?", "id": "Takut Mengecewakan Orang Lain." },
  { "en": "Bagaimana Berhenti Jadi Korban?", "id": "Ambil Kendali Atas Hidup Sendiri." },
  { "en": "Apa Itu Sabotase Diri Sendiri?", "id": "Merusak Usaha Diri Sendiri Tanpa Sadar." },
  { "en": "Mengapa Kita Melakukan Sabotase Diri?", "id": "Karena Takut Akan Perubahan Besar." },
  { "en": "Bagaimana Menghentikan Sabotase Diri?", "id": "Kenali Pola Dan Lawan Dengan Sadar." },
  { "en": "Apa Itu Pola Pikir Kelangkaan?", "id": "Merasa Rezeki Sangat Terbatas." },
  { "en": "Apa Itu Pola Pikir Berkelimpahan?", "id": "Yakin Peluang Ada Untuk Semua." },
  { "en": "Bagaimana Cara Berpikir Berkelimpahan?", "id": "Fokus Pada Peluang Bukan Hambatan." },
  { "en": "Apa Hubungan Kafein Dan Keberanian?", "id": "Kafein Berlebih Memicu Rasa Cemas." },
  { "en": "Apa Itu Neuroplastisitas Otak?", "id": "Kemampuan Otak Berubah Lewat Kebiasaan." },
  { "en": "Bagaimana Otak Belajar Menjadi Berani?", "id": "Lewat Pengulangan Tindakan Yang Konsisten." },
  { "en": "Apa Itu Efek Domino?", "id": "Satu Tindakan Kecil Memicu Lainnya." },
  { "en": "Bagaimana Memulai Kebiasaan Baik?", "id": "Mulai Dari Hal Yang Sangat Mudah." },
  { "en": "Apa Itu Prinsip Kaizen?", "id": "Perbaikan Kecil Secara Terus Menerus." },
  { "en": "Bagaimana Cara Mengatasi Rasa Malas?", "id": "Lakukan Hanya Lima Menit Saja." },
  { "en": "Apa Itu Rasa Malu Yang Sehat?", "id": "Penanda Norma Sosial Yang Wajar." },
  { "en": "Kapan Rasa Malu Menjadi Penghambat?", "id": "Saat Mencegah Kita Berbuat Baik." },
  { "en": "Bagaimana Cara Bersalaman Dengan Tegas?", "id": "Genggam Tangan Kuat Dan Tatap Mata." },
  { "en": "Apa Arti Senyuman Dalam Komunikasi?", "id": "Menunjukkan Keterbukaan Dan Rasa Aman." },
  { "en": "Bagaimana Cara Mengingat Nama Orang?", "id": "Ulangi Namanya Saat Berbicara." },
  { "en": "Kenapa Mengingat Nama Itu Penting?", "id": "Membuat Orang Merasa Dihargai." },
  { "en": "Bagaimana Cara Masuk Ke Lingkungan Baru?", "id": "Jadilah Pendengar Yang Baik Dulu." },
  { "en": "Apa Itu Zona Belajar?", "id": "Fase Setelah Keluar Zona Nyaman." },
  { "en": "Apa Itu Zona Pertumbuhan?", "id": "Fase Menemukan Tujuan Dan Impian." },
  { "en": "Bagaimana Cara Mengatasi Kritik Diri?", "id": "Bicara Seperti Kepada Sahabat Baik." },
  { "en": "Apa Itu Dialog Internal Negatif?", "id": "Suara Hati Yang Selalu Menjatuhkan." },
  { "en": "Bagaimana Mengubah Dialog Internal?", "id": "Debat Pikiran Negatif Dengan Fakta." },
  { "en": "Apa Manfaat Menulis Jurnal Harian?", "id": "Memetakan Pikiran Yang Kusut." },
  { "en": "Apa Itu Jurnal Rasa Takut?", "id": "Menuliskan Apa Yang Paling Ditakuti." },
  { "en": "Kenapa Menulis Ketakutan Itu Membantu?", "id": "Membuat Takut Terasa Lebih Kecil." },
  { "en": "Bagaimana Cara Menjadi Lebih Otentik?", "id": "Jangan Berpura-pura Menjadi Orang Lain." },
  { "en": "Apa Resiko Memakai Topeng Sosial?", "id": "Lelah Mental Dan Kehilangan Jati Diri." },
  { "en": "Bagaimana Cara Menerima Pujian Palsu?", "id": "Senyum Dan Abaikan Saja." },
  { "en": "Bagaimana Menghadapi Orang Yang Iri?", "id": "Tetap Rendah Hati Dan Fokus." },
  { "en": "Apa Itu Batasan Emosional?", "id": "Memisahkan Perasaan Diri Dan Orang Lain." },
  { "en": "Bagaimana Menjaga Energi Positif?", "id": "Hindari Gosip Dan Keluhan." },
  { "en": "Apa Itu Vampir Energi?", "id": "Orang Yang Menguras Semangat Kita." },
  { "en": "Bagaimana Menghadapi Vampir Energi?", "id": "Batasi Waktu Interaksi Dengan Mereka." },
  { "en": "Apa Pentingnya Hening Sejenak?", "id": "Mengistirahatkan Otak Dari Stimulasi." },
  { "en": "Bagaimana Cara Menikmati Kesendirian?", "id": "Lakukan Hobi Tanpa Gangguan Gadget." },
  { "en": "Apa Itu Detoks Dopamin?", "id": "Puasa Dari Kesenangan Instan Sesaat." },
  { "en": "Kenapa Kita Butuh Detoks Dopamin?", "id": "Agar Kembali Peka Terhadap Hal Sederhana." },
  { "en": "Bagaimana Cara Fokus Satu Hal?", "id": "Matikan Semua Notifikasi Ponsel." },
  { "en": "Apa Itu Multitasking?", "id": "Mengerjakan Banyak Hal Sekaligus." },
  { "en": "Apakah Multitasking Itu Efektif?", "id": "Tidak, Itu Menurunkan Kualitas Kerja." },
  { "en": "Apa Itu Deep Work?", "id": "Kerja Fokus Tanpa Distraksi." },
  { "en": "Berapa Lama Idealnya Deep Work?", "id": "Sekitar Sembilan Puluh Menit Sesi." },
  { "en": "Bagaimana Cara Membaca Buku Rutin?", "id": "Baca Satu Halaman Setiap Hari." },
  { "en": "Apa Manfaat Membaca Biografi Tokoh?", "id": "Belajar Dari Kegagalan Orang Hebat." },
  { "en": "Siapa Tokoh Sejarah Yang Pemberani?", "id": "Salah Satunya Adalah Nelson Mandela." },
  { "en": "Apa Yang Diajarkan Nelson Mandela?", "id": "Keberanian Bukanlah Absennya Rasa Takut." },
  { "en": "Bagaimana Cara Melatih Suara Lantang?", "id": "Latihan Vokal Dan Pernapasan Diafragma." },
  { "en": "Apa Itu Pernapasan Diafragma?", "id": "Bernapas Menggunakan Otot Perut." },
  { "en": "Kenapa Suara Lantang Itu Penting?", "id": "Agar Didengar Dan Terkesan Yakin." },
  { "en": "Bagaimana Bahasa Tubuh Orang Gugup?", "id": "Sering Menyentuh Wajah Atau Leher." },
  { "en": "Bagaimana Cara Menghilangkan Gugup Fisik?", "id": "Gerakkan Tubuh Atau Jalan Kaki." },
  { "en": "Apa Itu Kecerdasan Emosional?", "id": "Pintar Mengelola Emosi Diri Sendiri." },
  { "en": "Bagaimana Cara Meningkatkan EQ?", "id": "Latih Empati Dan Kesadaran Diri." },
  { "en": "Apa Hubungan IQ Dan Keberanian?", "id": "IQ Tinggi Tidak Menjamin Keberanian." },
  { "en": "Apa Itu Ketabahan (Grit)?", "id": "Gabungan Semangat Dan Ketekunan." },
  { "en": "Siapa Penulis Buku Grit?", "id": "Angela Duckworth." },
  { "en": "Apa Pesan Utama Buku Grit?", "id": "Usaha Lebih Penting Daripada Bakat." },
  { "en": "Bagaimana Cara Menemukan Mentor?", "id": "Tawarkan Bantuan Sebelum Meminta Ilmu." },
  { "en": "Apa Itu Networking?", "id": "Membangun Jaringan Hubungan Profesional." },
  { "en": "Kenapa Introvert Takut Networking?", "id": "Merasa Lelah Bertemu Banyak Orang." },
  { "en": "Bagaimana Tips Networking Untuk Introvert?", "id": "Fokus Pada Satu Orang Saja." },
  { "en": "Apa Itu Elevator Pitch?", "id": "Perkenalan Diri Dalam Waktu Singkat." },
  { "en": "Kapan Menggunakan Elevator Pitch?", "id": "Saat Bertemu Orang Baru Penting." },
  { "en": "Bagaimana Cara Bertanya Di Forum?", "id": "Angkat Tangan Dan Bicara Jelas." },
  { "en": "Kenapa Takut Bertanya Itu Rugi?", "id": "Kita Tetap Bodoh Karena Malu." },
  { "en": "Apa Itu Sifat Perfeksionis Lumpuh?", "id": "Tidak Gerak Karena Ingin Sempurna." },
  { "en": "Apa Itu Iterasi?", "id": "Perbaikan Bertahap Dari Versi Awal." },
  { "en": "Kenapa Harus Merilis Karya Jelek?", "id": "Untuk Mendapat Umpan Balik Awal." },
  { "en": "Bagaimana Menghadapi 'Haters'?", "id": "Anggap Sebagai Tanda Anda Diperhatikan." },
  { "en": "Apa Itu Validasi Eksternal?", "id": "Mencari Pengakuan Dari Orang Lain." },
  { "en": "Apa Bahaya Validasi Eksternal?", "id": "Kebahagiaan Bergantung Pada Orang Lain." },
  { "en": "Apa Itu Validasi Internal?", "id": "Menghargai Diri Sendiri Tanpa Syarat." },
  { "en": "Bagaimana Cara Membangun Validasi Internal?", "id": "Penuhi Janji Pada Diri Sendiri." },
  { "en": "Apa Itu Intuisi Sosial?", "id": "Peka Membaca Situasi Pergaulan." },
  { "en": "Bagaimana Cara Membaca Suasana?", "id": "Perhatikan Ekspresi Wajah Orang Lain." },
  { "en": "Apa Tanda Orang Tidak Nyaman?", "id": "Tubuh Menjauh Dan Kaki Mengarah Keluar." },
  { "en": "Apa Yang Harus Dilakukan Jika Salah?", "id": "Akui Segera Dan Perbaiki." },
  { "en": "Bagaimana Cara Menghadapi Kebohongan?", "id": "Tanyakan Detail Untuk Menguji Konsistensi." },
  { "en": "Apa Itu Keberanian Sipil?", "id": "Berani Bertindak Demi Kebaikan Umum." },
  { "en": "Contoh Tindakan Keberanian Sipil?", "id": "Melerai Perkelahian Atau Melapor Kejahatan." },
  { "en": "Bagaimana Mengatasi Efek Penonton?", "id": "Tunjuk Satu Orang Untuk Membantu." },
  { "en": "Apa Itu Efek Penonton (Bystander Effect)?", "id": "Orang Diam Karena Menunggu Orang Lain." },
  { "en": "Bagaimana Cara Menjadi Sukarelawan?", "id": "Daftar Ke Organisasi Sosial Lokal." },
  { "en": "Apa Manfaat Menjadi Sukarelawan?", "id": "Meningkatkan Rasa Berguna Dan Berani." },
  { "en": "Bagaimana Cara Mengubah Penampilan?", "id": "Pakai Baju Yang Membuat Percaya Diri." },
  { "en": "Apa Hubungan Pakaian Dan Mental?", "id": "Pakaian Bagus Meningkatkan Citra Diri." },
  { "en": "Apa Itu 'Dress For Success'?", "id": "Berpakaian Sesuai Posisi Yang Diinginkan." },
  { "en": "Bagaimana Cara Merawat Diri?", "id": "Mandi Teratur Dan Jaga Kebersihan." },
  { "en": "Kenapa Kebersihan Itu Penting?", "id": "Menunjukkan Rasa Hormat Pada Diri." },
  { "en": "Apa Itu Citra Diri?", "id": "Cara Kita Memandang Diri Sendiri." },
  { "en": "Bagaimana Memperbaiki Citra Diri?", "id": "Stop Melabeli Diri Dengan Kata Negatif." },
  { "en": "Apa Itu Afirmasi Cermin?", "id": "Bicara Positif Di Depan Cermin." },
  { "en": "Apakah Afirmasi Cermin Efektif?", "id": "Ya, Jika Dilakukan Dengan Emosi." },
  { "en": "Bagaimana Cara Memulai Hari?", "id": "Minum Air Putih Dan Renggangkan Badan." },
  { "en": "Apa Resiko Bangun Siang?", "id": "Terburu-buru Dan Mood Menjadi Kacau." },
  { "en": "Apa Perbedaan Antara Berani Dan Nekat?", "id": "Berani Pakai Perhitungan, Nekat Asal Jalan." },
  { "en": "Apa Itu Zona Panik?", "id": "Kondisi Stres Tinggi Hingga Sulit Berpikir." },
  { "en": "Bagaimana Cara Keluar Dari Zona Panik?", "id": "Kembali Ke Zona Belajar Secara Perlahan." },
  { "en": "Apa Itu Sesat Pikir Biaya Hangus?", "id": "Bertahan Karena Sudah Terlanjur Keluar Modal." },
  { "en": "Bagaimana Cara Mengakhiri Hubungan Buruk?", "id": "Putuskan Kontak Dan Fokus Pemulihan Diri." },
  { "en": "Kenapa Sulit Keluar Dari Hubungan Toksik?", "id": "Karena Manipulasi Emosi Dan Rasa Takut." },
  { "en": "Apa Itu Manipulasi Emosional?", "id": "Mempermainkan Perasaan Untuk Mengontrol Orang." },
  { "en": "Bagaimana Cara Menghadapi Atasan Yang Galak?", "id": "Fokus Pada Kinerja Bukan Emosi Beliau." },
  { "en": "Apa Itu Budaya Kerja Toksik?", "id": "Lingkungan Kerja Yang Merusak Mental Karyawan." },
  { "en": "Kapan Waktu Yang Tepat Resign Kerja?", "id": "Saat Kesehatan Mental Mulai Terganggu." },
  { "en": "Apa Itu Jenjang Karir?", "id": "Tahapan Kenaikan Posisi Dalam Pekerjaan." },
  { "en": "Bagaimana Berani Minta Promosi Jabatan?", "id": "Tunjukkan Bukti Kontribusi Nyata Anda." },
  { "en": "Apa Itu Sindrom Burnout?", "id": "Kelelahan Fisik Mental Akibat Stres Kronis." },
  { "en": "Bagaimana Cara Mencegah Burnout?", "id": "Istirahat Dan Tetapkan Batasan Kerja." },
  { "en": "Apa Bedanya Burnout Dan Malas?", "id": "Burnout Ingin Kerja Tapi Tidak Mampu." },
  { "en": "Bagaimana Cara Menolak Lembur?", "id": "Katakan Anda Punya Prioritas Lain." },
  { "en": "Apa Itu Keseimbangan Kerja Dan Hidup?", "id": "Membagi Waktu Antara Kantor Dan Rumah." },
  { "en": "Bagaimana Cara Menjadi Pendengar Empatik?", "id": "Dengarkan Untuk Memahami Bukan Menjawab." },
  { "en": "Apa Itu Validasi Perasaan?", "id": "Mengakui Bahwa Emosi Orang Itu Nyata." },
  { "en": "Kenapa Kita Dilarang Menghakimi Teman?", "id": "Agar Teman Merasa Aman Bercerita." },
  { "en": "Bagaimana Cara Memberi Saran Yang Baik?", "id": "Tanya Dulu Apakah Dia Butuh Saran." },
  { "en": "Apa Itu Sahabat Sejati?", "id": "Orang Yang Ada Saat Susah Senang." },
  { "en": "Bagaimana Cara Mencari Lingkaran Baru?", "id": "Ikuti Kursus Atau Komunitas Hobi." },
  { "en": "Apa Manfaat Kursus Pidato?", "id": "Melatih Struktur Berpikir Dan Bicara." },
  { "en": "Apa Itu Toastmasters?", "id": "Klub Belajar Pidato Dan Kepemimpinan." },
  { "en": "Bagaimana Cara Mengatur Napas Saat Pidato?", "id": "Ambil Jeda Napas Di Setiap Kalimat." },
  { "en": "Apa Fungsi Jeda Dalam Bicara?", "id": "Memberi Waktu Pendengar Mencerna Pesan." },
  { "en": "Bagaimana Cara Menghilangkan Kata 'Eee'?", "id": "Lebih Baik Diam Daripada Menggumam." },
  { "en": "Apa Itu Filler Words?", "id": "Kata Pengisi Yang Tidak Bermakna." },
  { "en": "Kenapa Filler Words Mengurangi Wibawa?", "id": "Membuat Pembicara Terdengar Ragu Ragu." },
  { "en": "Bagaimana Cara Menatap Audiens?", "id": "Tatap Satu Orang Selama Satu Kalimat." },
  { "en": "Apa Itu Rasa Takut Dihakimi?", "id": "Cemas Memikirkan Penilaian Orang Lain." },
  { "en": "Bagaimana Mengurangi Rasa Takut Dihakimi?", "id": "Sadar Bahwa Orang Sibuk Memikirkan Dirinya." },
  { "en": "Apa Itu Efek Sorotan (Spotlight Effect)?", "id": "Merasa Semua Orang Memperhatikan Kita." },
  { "en": "Apakah Efek Sorotan Itu Nyata?", "id": "Tidak, Itu Hanya Ilusi Pikiran." },
  { "en": "Bagaimana Cara Menjadi Lebih Asertif?", "id": "Latihan Menyampaikan Keinginan Tanpa Marah." },
  { "en": "Apa Bedanya Pasif Dan Asertif?", "id": "Pasif Mengalah, Asertif Mencari Solusi." },
  { "en": "Apa Resiko Menjadi Agresif?", "id": "Orang Lain Menjadi Takut Dan Menjauh." },
  { "en": "Bagaimana Menghadapi Orang Pasif Agresif?", "id": "Tanyakan Maksudnya Secara Langsung." },
  { "en": "Apa Tanda Perilaku Pasif Agresif?", "id": "Menyindir Atau Mendiamkan Orang Lain." },
  { "en": "Apa Itu Perlakuan Diam (Silent Treatment)?", "id": "Menghukum Orang Dengan Tidak Mengajak Bicara." },
  { "en": "Bagaimana Merespon Perlakuan Diam?", "id": "Jangan Terpancing Emosi Dan Beri Ruang." },
  { "en": "Apa Itu Kedewasaan Emosional?", "id": "Mampu Mengontrol Respon Terhadap Emosi." },
  { "en": "Bagaimana Cara Melatih Kesabaran?", "id": "Tunggu Sepuluh Detik Sebelum Merespon." },
  { "en": "Apa Itu Pemicu Emosi (Trigger)?", "id": "Hal Yang Memancing Reaksi Emosional." },
  { "en": "Bagaimana Mengenali Pemicu Diri Sendiri?", "id": "Perhatikan Kapan Jantung Berdetak Cepat." },
  { "en": "Apa Yang Harus Dilakukan Saat Marah?", "id": "Menyingkir Sebentar Untuk Menenangkan Diri." },
  { "en": "Kenapa Mengambil Keputusan Saat Marah Bahaya?", "id": "Karena Logika Sedang Tertutup Emosi." },
  { "en": "Bagaimana Cara Minta Maaf Profesional?", "id": "Akui Kesalahan Dan Tawarkan Solusi." },
  { "en": "Apa Itu Integritas Kerja?", "id": "Jujur Meski Tidak Ada Yang Melihat." },
  { "en": "Bagaimana Membangun Reputasi Baik?", "id": "Selalu Tepati Janji Yang Dibuat." },
  { "en": "Apa Itu Personal Branding?", "id": "Cara Kita Memasarkan Diri Sendiri." },
  { "en": "Kenapa Personal Branding Butuh Keberanian?", "id": "Kita Harus Tampil Dan Memamerkan Keahlian." },
  { "en": "Bagaimana Cara Menggunakan LinkedIn?", "id": "Tulis Profil Lengkap Dan Bagikan Ilmu." },
  { "en": "Apa Manfaat Menulis Artikel?", "id": "Menunjukkan Keahlian Dan Pola Pikir." },
  { "en": "Bagaimana Cara Menerima Penolakan Lamaran Kerja?", "id": "Kirim Email Terima Kasih Dan Move On." },
  { "en": "Apa Itu Wawancara Kerja?", "id": "Diskusi Kecocokan Antara Pelamar Dan Perusahaan." },
  { "en": "Bagaimana Cara Menjawab Kelemahan Diri?", "id": "Sebutkan Kelemahan Dan Cara Mengatasinya." },
  { "en": "Apa Itu Negosiasi Menang Menang?", "id": "Mencari Solusi Yang Menguntungkan Kedua Pihak." },
  { "en": "Bagaimana Jika Negosiasi Buntu?", "id": "Cari Alternatif Atau Tunda Diskusi." },
  { "en": "Apa Itu BATNA (Best Alternative To Negotiated Agreement)?", "id": "Opsi Cadangan Terbaik Jika Negosiasi Gagal." },
  { "en": "Kenapa Harus Punya Opsi Cadangan?", "id": "Agar Tidak Terjebak Dalam Kesepakatan Buruk." },
  { "en": "Bagaimana Cara Membeli Rumah Pertama?", "id": "Hitung Kemampuan Bayar Dan Riset Lokasi." },
  { "en": "Apa Itu Dana Darurat?", "id": "Tabungan Khusus Untuk Kondisi Mendesak." },
  { "en": "Kenapa Dana Darurat Bikin Berani?", "id": "Kita Tidak Takut Kehilangan Penghasilan Tiba-Tiba." },
  { "en": "Berapa Jumlah Dana Darurat Ideal?", "id": "Minimal Enam Kali Pengeluaran Bulanan." },
  { "en": "Bagaimana Cara Hidup Hemat?", "id": "Bedakan Antara Butuh Dan Ingin." },
  { "en": "Apa Itu Gaya Hidup Minimalis?", "id": "Hidup Dengan Barang Yang Benar Penting." },
  { "en": "Apa Manfaat Decluttering (Bersih-Bersih)?", "id": "Mengurangi Stres Visual Di Rumah." },
  { "en": "Bagaimana Cara Membuang Barang Kenangan?", "id": "Foto Barangnya Lalu Sumbangkan." },
  { "en": "Apa Itu Keterikatan Emosional Pada Barang?", "id": "Merasa Sayang Membuang Benda Lama." },
  { "en": "Bagaimana Cara Melatih Sifat Dermawan?", "id": "Rutin Sedekah Meski Jumlah Sedikit." },
  { "en": "Kenapa Memberi Membuat Kita Kuat?", "id": "Menyadarkan Bahwa Kita Mampu Membantu." },
  { "en": "Apa Itu Altruisme?", "id": "Tindakan Mementingkan Orang Lain Tanpa Pamrih." },
  { "en": "Bagaimana Cara Mengajar Anak Berani?", "id": "Biarkan Mereka Mengambil Resiko Terukur." },
  { "en": "Apa Resiko Orang Tua Helikopter?", "id": "Anak Menjadi Takut Mengambil Keputusan." },
  { "en": "Bagaimana Jika Anak Jatuh?", "id": "Jangan Panik Dan Beri Semangat Bangkit." },
  { "en": "Apa Itu Pola Asuh Otoriter?", "id": "Orang Tua Mengatur Segala Hal Secara Keras." },
  { "en": "Apa Dampak Pola Asuh Otoriter?", "id": "Anak Menjadi Pasif Atau Pemberontak." },
  { "en": "Bagaimana Membangun Kepercayaan Diri Anak?", "id": "Puji Usahanya Bukan Hanya Hasilnya." },
  { "en": "Apa Itu Pola Pikir Tetap (Fixed Mindset)?", "id": "Percaya Bakat Dibawa Sejak Lahir." },
  { "en": "Bagaimana Mengubah Pola Pikir Tetap?", "id": "Pelajari Hal Baru Yang Menantang." },
  { "en": "Apa Itu Saraf Vagus?", "id": "Saraf Pengatur Ketenangan Tubuh." },
  { "en": "Bagaimana Menstimulasi Saraf Vagus?", "id": "Bernapas Dalam, Menyanyi, Atau Berkumur." },
  { "en": "Apa Hubungan Usus Dan Otak?", "id": "Kesehatan Perut Mempengaruhi Suasana Hati." },
  { "en": "Makanan Apa Yang Baik Untuk Mental?", "id": "Sayuran Hijau, Ikan, Dan Kacang-Kacangan." },
  { "en": "Apa Efek Gula Berlebih Pada Mental?", "id": "Bisa Menyebabkan Perubahan Mood Cepat." },
  { "en": "Bagaimana Cara Minum Kopi Yang Aman?", "id": "Hindari Minum Kopi Di Sore Hari." },
  { "en": "Apa Itu Ritme Sirkadian?", "id": "Jam Biologis Alami Tubuh Manusia." },
  { "en": "Bagaimana Menjaga Ritme Sirkadian?", "id": "Dapatkan Sinar Matahari Pagi Setiap Hari." },
  { "en": "Kenapa Matahari Pagi Penting?", "id": "Mengatur Hormon Tidur Nanti Malam." },
  { "en": "Apa Itu Hormon Melatonin?", "id": "Hormon Yang Membuat Kita Mengantuk." },
  { "en": "Apa Itu Hormon Kortisol?", "id": "Hormon Stres Yang Membuat Waspada." },
  { "en": "Kapan Kortisol Paling Tinggi?", "id": "Biasanya Di Pagi Hari Saat Bangun." },
  { "en": "Bagaimana Cara Menurunkan Kortisol?", "id": "Jalan Santai Di Alam Terbuka." },
  { "en": "Apa Itu Forest Bathing (Shinrin-Yoku)?", "id": "Terapi Berjalan Di Dalam Hutan." },
  { "en": "Apa Manfaat Berada Di Alam?", "id": "Menurunkan Tekanan Darah Dan Stres." },
  { "en": "Apa Itu Kelelahan Keputusan (Decision Fatigue)?", "id": "Otak Lelah Karena Terlalu Banyak Memilih." },
  { "en": "Bagaimana Cara Mengurangi Kelelahan Keputusan?", "id": "Buat Rutinitas Harian Yang Tetap." },
  { "en": "Kenapa Steve Jobs Memakai Baju Sama?", "id": "Untuk Menghemat Energi Pengambilan Keputusan." },
  { "en": "Apa Itu Bias Konfirmasi (Confirmation Bias)?", "id": "Hanya Mencari Info Yang Mendukung Keyakinan." },
  { "en": "Bagaimana Melawan Bias Konfirmasi?", "id": "Cari Bukti Yang Menentang Pendapat Kita." },
  { "en": "Apa Itu Teknik Rekaman Rusak?", "id": "Mengulang Penolakan Sampai Lawan Mengerti." },
  { "en": "Kapan Menggunakan Teknik Rekaman Rusak?", "id": "Saat Dipaksa Melakukan Hal Tak Diinginkan." },
  { "en": "Apa Itu Kesadaran Diri (Self Awareness)?", "id": "Memahami Perasaan Dan Perilaku Sendiri." },
  { "en": "Bagaimana Meningkatkan Kesadaran Diri?", "id": "Minta Umpan Balik Jujur Dari Teman." },
  { "en": "Apa Itu Jendela Johari (Johari Window)?", "id": "Alat Untuk Memahami Hubungan Diri Sendiri." },
  { "en": "Apa Itu Area Buta (Blind Spot)?", "id": "Hal Yang Orang Tahu Tapi Kita Tidak." },
  { "en": "Bagaimana Mengurangi Area Buta?", "id": "Terbuka Terhadap Kritik Dan Saran." },
  { "en": "Apa Itu Rasa Iri Hati?", "id": "Menginginkan Apa Yang Dimiliki Orang Lain." },
  { "en": "Bagaimana Mengubah Iri Menjadi Inspirasi?", "id": "Jadikan Kesuksesan Orang Sebagai Bukti Mungkin." },
  { "en": "Apa Itu Mentalitas Korban (Victim Mentality)?", "id": "Merasa Dunia Selalu Melawan Kita." },
  { "en": "Bagaimana Keluar Dari Mentalitas Korban?", "id": "Ambil Kendali Atas Respon Kita Sendiri." },
  { "en": "Apa Itu Hukum Tarik Menarik (Law Of Attraction)?", "id": "Pikiran Positif Menarik Hasil Positif." },
  { "en": "Apakah Visualisasi Saja Cukup?", "id": "Tidak, Harus Disertai Tindakan Nyata." },
  { "en": "Apa Itu Papan Visi (Vision Board)?", "id": "Kumpulan Gambar Impian Masa Depan." },
  { "en": "Kenapa Papan Visi Membantu Fokus?", "id": "Mengingatkan Bawah Sadar Akan Tujuan." },
  { "en": "Bagaimana Cara Berani Putus Cinta?", "id": "Sadari Bahwa Sendiri Lebih Baik Daripada Sakit." },
  { "en": "Apa Itu Hantu Masa Lalu?", "id": "Kenangan Buruk Yang Menghantui Pikiran." },
  { "en": "Bagaimana Berdamai Dengan Masa Lalu?", "id": "Terima Bahwa Itu Sudah Terjadi." },
  { "en": "Apa Itu Jurnal Rasa Syukur Lanjutan?", "id": "Menulis Detail Spesifik Hal Baik Hari Ini." },
  { "en": "Bagaimana Cara Menulis Surat Lamaran?", "id": "Tulis Dengan Bahasa Baku Dan Percaya Diri." },
  { "en": "Apa Pentingnya LinkedIn Untuk Karir?", "id": "Membangun Jejaring Profesional Secara Luas." },
  { "en": "Bagaimana Cara Meminta Rekomendasi LinkedIn?", "id": "Hubungi Mantan Rekan Kerja Dengan Sopan." },
  { "en": "Apa Itu Etos Kerja?", "id": "Semangat Dan Disiplin Dalam Bekerja." },
  { "en": "Bagaimana Membangun Etos Kerja Kuat?", "id": "Selalu Berikan Hasil Terbaik Tepat Waktu." },
  { "en": "Apa Itu Prokrastinasi Produktif?", "id": "Sibuk Hal Remeh Untuk Hindari Tugas Utama." },
  { "en": "Contoh Prokrastinasi Produktif?", "id": "Merapikan Meja Saat Harus Menulis Laporan." },
  { "en": "Bagaimana Cara Fokus Kembali?", "id": "Ingat Dampak Jika Tugas Tidak Selesai." },
  { "en": "Apa Itu Teknik Pomodoro Lanjutan?", "id": "Sesuaikan Durasi Kerja Dengan Stamina." },
  { "en": "Apa Itu Istirahat Yang Efektif?", "id": "Jauhkan Mata Dari Layar Gadget." },
  { "en": "Apa Manfaat Tidur Siang Singkat (Power Nap)?", "id": "Mengembalikan Kesegaran Otak Dengan Cepat." },
  { "en": "Berapa Lama Tidur Siang Ideal?", "id": "Sekitar Dua Puluh Menit Saja." },
  { "en": "Apa Itu Keberanian Eksperimental?", "id": "Berani Mencoba Metode Baru Yang Belum Teruji." },
  { "en": "Bagaimana Cara Menjadi Inovator?", "id": "Jangan Takut Ide Dianggap Gila." },
  { "en": "Siapa Contoh Inovator Pemberani?", "id": "Elon Musk Atau Thomas Alva Edison." },
  { "en": "Apa Yang Bisa Dipelajari Dari Edison?", "id": "Kegagalan Adalah Cara Menemukan Yang Salah." },
  { "en": "Bagaimana Menghadapi Orang Sombong?", "id": "Tetap Rendah Hati Dan Jangan Terintimidasi." },
  { "en": "Apa Itu Rendah Hati (Humility)?", "id": "Sadar Diri Tanpa Merasa Lebih Baik." },
  { "en": "Apa Bedanya Rendah Hati Dan Rendah Diri?", "id": "Rendah Diri Merasa Tidak Berharga." },
  { "en": "Bagaimana Mengatasi Rasa Rendah Diri?", "id": "Ingat Setiap Orang Punya Kelebihan Unik." },
  { "en": "Apa Itu Standar Ganda?", "id": "Menilai Orang Lain Beda Dengan Diri Sendiri." },
  { "en": "Bagaimana Menghindari Standar Ganda?", "id": "Terapkan Aturan Sama Untuk Semua." },
  { "en": "Apa Itu Prasangka Bawah Sadar?", "id": "Penilaian Otomatis Tanpa Kita Sadari." },
  { "en": "Bagaimana Melawan Prasangka?", "id": "Kenali Orang Secara Individu Bukan Kelompok." },
  { "en": "Apa Itu Stereotip?", "id": "Anggapan Umum Tentang Suatu Kelompok." },
  { "en": "Kenapa Stereotip Itu Berbahaya?", "id": "Menutup Mata Terhadap Fakta Sebenarnya." },
  { "en": "Bagaimana Cara Menjadi Pendengar Aktif?", "id": "Tatap Mata Dan Anggukkan Kepala." },
  { "en": "Apa Itu Bahasa Tubuh Terbuka?", "id": "Tangan Tidak Bersedekap Dan Dada Tegak." },
  { "en": "Kenapa Tangan Bersedekap Itu Buruk?", "id": "Menunjukkan Sikap Defensif Atau Tertutup." },
  { "en": "Bagaimana Cara Duduk Saat Wawancara?", "id": "Duduk Tegak Tapi Tetap Rileks." },
  { "en": "Apa Itu Jabat Tangan Ikan Mati?", "id": "Salaman Yang Lemah Dan Tidak Berenergi." },
  { "en": "Bagaimana Salaman Yang Benar?", "id": "Cukup Kuat Dan Guncang Dua Kali." },
  { "en": "Apa Itu Zona Intim?", "id": "Jarak Sangat Dekat Untuk Orang Tersayang." },
  { "en": "Apa Itu Zona Sosial?", "id": "Jarak Aman Untuk Interaksi Orang Asing." },
  { "en": "Bagaimana Menghargai Ruang Pribadi?", "id": "Jangan Berdiri Terlalu Dekat Saat Bicara." },
  { "en": "Apa Itu Kecerdasan Spasial?", "id": "Kemampuan Memahami Ruang Dan Posisi." },
  { "en": "Bagaimana Cara Menjadi Tuan Rumah Baik?", "id": "Sambut Tamu Dengan Senyum Dan Minuman." },
  { "en": "Kenapa Ramah Tamah Itu Penting?", "id": "Membangun Hubungan Baik Jangka Panjang." },
  { "en": "Bagaimana Cara Menolak Tamu?", "id": "Sampaikan Maaf Karena Sedang Sibuk." },
  { "en": "Apa Itu Batasan Waktu?", "id": "Menentukan Kapan Interaksi Harus Berakhir." },
  { "en": "Bagaimana Mengakhiri Percakapan Bosan?", "id": "Cari Alasan Sopan Untuk Pamit." },
  { "en": "Apa Itu Topik Basa Basi?", "id": "Pembicaraan Ringan Pencair Suasana." },
  { "en": "Contoh Topik Basa Basi Aman?", "id": "Cuaca, Makanan, Atau Situasi Sekitar." },
  { "en": "Topik Apa Yang Harus Dihindari?", "id": "Politik, Agama, Dan Masalah Pribadi." },
  { "en": "Bagaimana Jika Ditanya Gaji?", "id": "Jawab Diplomatis Atau Alihkan Topik." },
  { "en": "Bagaimana Jika Ditanya Kapan Nikah?", "id": "Minta Doa Saja Sambil Tersenyum." },
  { "en": "Apa Itu Privasi?", "id": "Hak Untuk Menyimpan Rahasia Pribadi." },
  { "en": "Kenapa Harus Berani Jaga Privasi?", "id": "Agar Hidup Tidak Diatur Orang Lain." },
  { "en": "Apa Itu Oversharing?", "id": "Terlalu Banyak Mengumbar Masalah Pribadi." },
  { "en": "Resiko Oversharing Di Medsos?", "id": "Data Pribadi Bisa Disalahgunakan Orang Jahat." },
  { "en": "Bagaimana Cara Bijak Bermedsos?", "id": "Pikir Ulang Sebelum Memposting Sesuatu." },
  { "en": "Apa Itu Jejak Digital?", "id": "Rekaman Aktivitas Kita Di Internet." },
  { "en": "Apakah Jejak Digital Bisa Dihapus?", "id": "Sangat Sulit, Hampir Tidak Bisa." },
  { "en": "Bagaimana Membangun Citra Online?", "id": "Bagikan Konten Positif Dan Bermanfaat." },
  { "en": "Apa Itu Cyber Security Dasar?", "id": "Ganti Kata Sandi Secara Berkala." },
  { "en": "Kenapa Kata Sandi Kuat Itu Penting?", "id": "Mencegah Akun Diambil Alih Peretas." },
  { "en": "Apa Itu Otentikasi Dua Faktor?", "id": "Lapisan Keamanan Ganda Saat Login." },
  { "en": "Bagaimana Cara Mengamankan Uang?", "id": "Jangan Beri Kode OTP Ke Siapapun." },
  { "en": "Apa Itu OTP (One Time Password)?", "id": "Kata Sandi Sekali Pakai Untuk Verifikasi." },
  { "en": "Apa Keberanian Dalam Keuangan?", "id": "Berani Berkata Tidak Pada Gaya Hidup." },
  { "en": "Apa Itu Gaya Hidup Hedon?", "id": "Hidup Hanya Mengejar Kesenangan Sesaat." },
  { "en": "Bagaimana Keluar Dari Jeratan Hutang?", "id": "Stop Berhutang Dan Mulai Mencicil." },
  { "en": "Apa Itu Metode Bola Salju Hutang?", "id": "Lunasi Hutang Terkecil Terlebih Dahulu." },
  { "en": "Apa Itu Metode Avalanche Hutang?", "id": "Lunasi Hutang Bunga Tertinggi Dulu." },
  { "en": "Mana Lebih Baik, Salju Atau Avalanche?", "id": "Tergantung Motivasi Dan Kondisi Psikologis." },
  { "en": "Apa Itu Aset Produktif?", "id": "Barang Yang Menghasilkan Uang Kembali." },
  { "en": "Contoh Aset Produktif?", "id": "Saham, Properti Sewa, Atau Bisnis." },
  { "en": "Apa Itu Liabilitas (Kewajiban)?", "id": "Barang Yang Menguras Isi Kantong." },
  { "en": "Contoh Liabilitas Umum?", "id": "Mobil Mewah Atau Cicilan Kartu Kredit." },
  { "en": "Bagaimana Cara Kaya Perlahan?", "id": "Investasi Konsisten Dalam Jangka Panjang." },
  { "en": "Apa Itu Keajaiban Bunga Majemuk?", "id": "Bunga Yang Menghasilkan Bunga Lagi." },
  { "en": "Kapan Waktu Terbaik Tanam Modal?", "id": "Sepuluh Tahun Lalu Atau Sekarang." },
  { "en": "Apa Resiko Investasi Bodong?", "id": "Uang Hilang Dan Tidak Kembali." },
  { "en": "Bagaimana Ciri Investasi Bodong?", "id": "Menjanjikan Untung Besar Tanpa Resiko." },
  { "en": "Apa Itu OJK (Otoritas Jasa Keuangan)?", "id": "Lembaga Pengawas Keuangan Di Indonesia." },
  { "en": "Kenapa Harus Cek Legalitas OJK?", "id": "Agar Uang Kita Terlindungi Hukum." },
  { "en": "Apa Itu Fobia Spesifik?", "id": "Ketakutan Ekstrem Terhadap Objek Tertentu." },
  { "en": "Bagaimana Cara Mengatasi Takut Gelap?", "id": "Gunakan Lampu Tidur Yang Redup." },
  { "en": "Apa Itu Claustrophobia?", "id": "Rasa Takut Pada Ruang Sempit." },
  { "en": "Bagaimana Menenangkan Diri Di Ruang Sempit?", "id": "Tutup Mata Dan Bayangkan Alam." },
  { "en": "Apa Itu Agoraphobia?", "id": "Takut Berada Di Tempat Ramai." },
  { "en": "Bagaimana Langkah Awal Melawan Agoraphobia?", "id": "Keluar Rumah Jarak Dekat Dulu." },
  { "en": "Apa Itu Arachnophobia?", "id": "Ketakutan Berlebihan Terhadap Laba-Laba." },
  { "en": "Apa Itu Acrophobia?", "id": "Ketakutan Ekstrem Terhadap Ketinggian." },
  { "en": "Bagaimana Cara Berani Naik Pesawat?", "id": "Pahami Cara Kerja Keamanan Pesawat." },
  { "en": "Apa Itu Turbulensi?", "id": "Guncangan Udara Yang Normal Terjadi." },
  { "en": "Apakah Turbulensi Itu Berbahaya?", "id": "Jarang Berbahaya, Hanya Tidak Nyaman." },
  { "en": "Bagaimana Cara Berani Berenang?", "id": "Mulai Dari Kolam Yang Dangkal." },
  { "en": "Apa Kunci Utama Belajar Berenang?", "id": "Jangan Panik Dan Atur Napas." },
  { "en": "Apa Itu Insting Bertahan Hidup?", "id": "Dorongan Alami Untuk Tetap Hidup." },
  { "en": "Bagaimana Cara Menolong Orang Pingsan?", "id": "Baringkan Dan Longgarkan Pakaiannya." },
  { "en": "Kenapa Menolong Butuh Keberanian?", "id": "Karena Ada Resiko Salah Penanganan." },
  { "en": "Apa Itu Nomor Darurat?", "id": "Nomor Telepon Untuk Bantuan Cepat." },
  { "en": "Berapa Nomor Darurat Di Indonesia?", "id": "Satu Satu Dua." },
  { "en": "Apa Yang Harus Dikatakan Ke Polisi?", "id": "Sebutkan Lokasi Dan Kejadian Jelas." },
  { "en": "Bagaimana Cara Menghadapi Anjing Galak?", "id": "Jangan Lari Dan Jangan Tatap Mata." },
  { "en": "Kenapa Tidak Boleh Lari Dari Anjing?", "id": "Memicu Insting Mereka Untuk Mengejar." },
  { "en": "Apa Itu Keberanian Moral Di Sekolah?", "id": "Berani Melaporkan Teman Yang Mencontek." },
  { "en": "Bagaimana Menghadapi Tekanan Teman Sebaya?", "id": "Tolak Jika Bertentangan Dengan Hati." },
  { "en": "Apa Itu Konformitas?", "id": "Ikut-Ikutan Agar Diterima Kelompok." },
  { "en": "Kenapa Konformitas Membunuh Karakter?", "id": "Kita Kehilangan Jatidiri Yang Unik." },
  { "en": "Bagaimana Cara Berani Tampil Beda?", "id": "Bangga Dengan Keunikan Diri Sendiri." },
  { "en": "Apa Itu Gaya Pribadi?", "id": "Cara Mengekspresikan Diri Lewat Penampilan." },
  { "en": "Bagaimana Menemukan Gaya Pribadi?", "id": "Eksperimen Dengan Berbagai Jenis Pakaian." },
  { "en": "Apa Itu Keberanian Akademik?", "id": "Berani Bertanya Materi Yang Sulit." },
  { "en": "Bagaimana Jika Dosen Kilah?", "id": "Cari Jawaban Dari Buku Lain." },
  { "en": "Apa Itu Plagiarisme?", "id": "Mencuri Karya Tulis Orang Lain." },
  { "en": "Kenapa Jujur Akademik Itu Penting?", "id": "Membangun Integritas Ilmu Pengetahuan." },
  { "en": "Bagaimana Cara Presentasi Tanpa Teks?", "id": "Hafalkan Poin Penting Bukan Kalimat." },
  { "en": "Apa Itu Kartu Cue (Cue Card)?", "id": "Catatan Kecil Penuntun Saat Pidato." },
  { "en": "Bagaimana Menggunakan Cue Card?", "id": "Intip Sekilas Hanya Saat Lupa." },
  { "en": "Apa Itu Kontak Mata Segitiga?", "id": "Tatap Mata Kiri Kanan Dan Mulut." },
  { "en": "Bagaimana Cara Mengatasi Mulut Kering?", "id": "Minum Air Dan Gigit Lidah Sedikit." },
  { "en": "Apa Itu Bahasa Tubuh Dominan?", "id": "Menguasai Ruang Dan Gerakan Tenang." },
  { "en": "Bagaimana Cara Duduk Penuh Kuasa?", "id": "Sandarkan Punggung Dan Buka Bahu." },
  { "en": "Apa Itu Mirroring (Meniru)?", "id": "Meniru Gerakan Lawan Bicara Secara Halus." },
  { "en": "Apa Manfaat Teknik Mirroring?", "id": "Membangun Rasa Nyaman Dan Koneksi." },
  { "en": "Bagaimana Cara Memuji Yang Tulus?", "id": "Puji Detail Spesifik Kinerja Mereka." },
  { "en": "Apa Bedanya Memuji Dan Menjilat?", "id": "Menjilat Ada Maunya, Memuji Tulus." },
  { "en": "Bagaimana Cara Menerima Kritik Pedas?", "id": "Ambil Intisarinya, Buang Nada Marahnya." },
  { "en": "Apa Itu Baper (Bawa Perasaan)?", "id": "Terlalu Sensitif Menanggapi Ucapan Orang." },
  { "en": "Bagaimana Agar Tidak Mudah Baper?", "id": "Pertebal Telinga Dan Logika." },
  { "en": "Apa Itu Logika Stoik?", "id": "Fokus Pada Apa Yang Bisa Diubah." },
  { "en": "Apa Itu Amor Fati?", "id": "Mencintai Takdir Apapun Yang Terjadi." },
  { "en": "Bagaimana Cara Mencintai Masalah?", "id": "Anggap Masalah Sebagai Ujian Naik Kelas." },
  { "en": "Apa Itu Mentalitas Kura-Kura?", "id": "Lambat Asal Selamat Dan Konsisten." },
  { "en": "Apa Itu Mentalitas Kancil?", "id": "Cerdik Tapi Kadang Kurang Sabar." },
  { "en": "Mana Lebih Baik, Kura-Kura Atau Kancil?", "id": "Gabungan Keduanya Adalah Yang Terbaik." },
  { "en": "Bagaimana Cara Berani Bermimpi Besar?", "id": "Jangan Batasi Pikiran Dengan Realita Saat Ini." },
  { "en": "Apa Itu Peta Jalan (Roadmap)?", "id": "Rencana Langkah Demi Langkah Mencapai Tujuan." },
  { "en": "Bagaimana Membuat Roadmap Hidup?", "id": "Tulis Target Tahunan Hingga Harian." },
  { "en": "Apa Itu Evaluasi Mingguan?", "id": "Cek Progres Seminggu Sekali." },
  { "en": "Kenapa Evaluasi Itu Menakutkan?", "id": "Kita Takut Melihat Kurangnya Progres." },
  { "en": "Bagaimana Cara Jujur Pada Diri?", "id": "Akui Kelemahan Tanpa Menghukum Diri." },
  { "en": "Apa Itu Jurnal Refleksi?", "id": "Catatan Pelajaran Hidup Hari Ini." },
  { "en": "Bagaimana Cara Berhenti Merokok?", "id": "Kurangi Bertahap Dan Cari Pengganti." },
  { "en": "Kenapa Berhenti Kebiasaan Buruk Susah?", "id": "Karena Otak Sudah Terbiasa Nyaman." },
  { "en": "Apa Itu Pemicu Kebiasaan (Cue)?", "id": "Sinyal Yang Memulai Kebiasaan Otomatis." },
  { "en": "Bagaimana Menghapus Kebiasaan Buruk?", "id": "Hilangkan Pemicu Dari Lingkungan Anda." },
  { "en": "Apa Itu Pengganti Rutinitas?", "id": "Kegiatan Positif Pengganti Kebiasaan Buruk." },
  { "en": "Contoh Pengganti Merokok?", "id": "Mengunyah Permen Karet Atau Minum Air." },
  { "en": "Bagaimana Cara Mulai Diet Sehat?", "id": "Kurangi Gula Dan Perbanyak Sayur." },
  { "en": "Apa Hubungan Makanan Dan Emosi?", "id": "Stres Sering Memicu Makan Berlebih." },
  { "en": "Apa Itu Emotional Eating?", "id": "Makan Untuk Menenangkan Perasaan Sedih." },
  { "en": "Bagaimana Menghentikan Emotional Eating?", "id": "Cari Cara Lain Menangani Stres." },
  { "en": "Apa Itu Puasa Media Sosial?", "id": "Absen Buka Medsos Seharian Penuh." },
  { "en": "Bagaimana Rasanya Tanpa Gadget?", "id": "Awalnya Gelisah, Lama-Lama Tenang." },
  { "en": "Apa Itu Hobi Analog?", "id": "Hobi Tanpa Menggunakan Layar Elektronik." },
  { "en": "Contoh Hobi Analog?", "id": "Berkebun, Melukis, Atau Merajut." },
  { "en": "Kenapa Berkebun Melatih Kesabaran?", "id": "Tanaman Tumbuh Perlahan Tidak Instan." },
  { "en": "Apa Pelajaran Dari Alam?", "id": "Segala Sesuatu Ada Musimnya." },
  { "en": "Bagaimana Cara Berani Minta Tolong?", "id": "Katakan Anda Butuh Bantuan Spesifik." },
  { "en": "Apakah Orang Suka Dimintai Tolong?", "id": "Ya, Itu Membuat Mereka Merasa Berguna." },
  { "en": "Apa Itu Efek Benjamin Franklin?", "id": "Orang Lebih Suka Kita Setelah Membantu." },
  { "en": "Bagaimana Cara Menolak Meminjamkan Uang?", "id": "Maaf, Saya Ada Kebutuhan Lain." },
  { "en": "Apakah Boleh Bohong Demi Kebaikan?", "id": "Hindari, Lebih Baik Jujur Tapi Santun." },
  { "en": "Apa Itu White Lie?", "id": "Kebohongan Kecil Untuk Menjaga Perasaan." },
  { "en": "Bagaimana Menghadapi Teman Bermuka Dua?", "id": "Jaga Jarak Dan Jangan Curhat." },
  { "en": "Apa Itu Loyalitas?", "id": "Setia Pada Teman Atau Prinsip." },
  { "en": "Kapan Loyalitas Menjadi Bodoh?", "id": "Saat Kita Membela Kesalahan Teman." },
  { "en": "Bagaimana Cara Menegur Atasan?", "id": "Bicara Empat Mata Dengan Hormat." },
  { "en": "Apa Resiko Menegur Bos?", "id": "Hubungan Kerja Bisa Jadi Canggung." },
  { "en": "Bagaimana Agar Kritik Diterima Bos?", "id": "Fokus Pada Kepentingan Perusahaan." },
  { "en": "Apa Itu Manajemen Konflik?", "id": "Seni Menyelesaikan Masalah Tanpa Kekerasan." },
  { "en": "Bagaimana Mendinginkan Suasana Panas?", "id": "Ajak Istirahat Atau Minum Dulu." },
  { "en": "Apa Itu Mediasi?", "id": "Penengah Netral Dalam Sebuah Pertikaian." },
  { "en": "Kapan Butuh Mediator?", "id": "Saat Kedua Pihak Tidak Mau Mengalah." },
  { "en": "Bagaimana Cara Menjadi Penengah?", "id": "Dengarkan Kedua Sisi Tanpa Memihak." },
  { "en": "Apa Itu Solusi Win-Win?", "id": "Kedua Pihak Merasa Diuntungkan." },
  { "en": "Bagaimana Jika Harus Kalah (Lose)?", "id": "Terima Kekalahan Dengan Kepala Tegak." },
  { "en": "Apa Itu Sportivitas?", "id": "Sikap Adil Dan Menghormati Lawan." },
  { "en": "Kenapa Olahraga Tim Bagus?", "id": "Melatih Kerja Sama Dan Kepercayaan." },
  { "en": "Apa Peran Kapten Tim?", "id": "Memotivasi Dan Mengatur Strategi Tim." },
  { "en": "Bagaimana Cara Memimpin Tanpa Memboskan?", "id": "Beri Contoh Nyata Bukan Perintah." },
  { "en": "Apa Itu Terapi Penolakan?", "id": "Sengaja Mencari Penolakan Setiap Hari." },
  { "en": "Apa Tujuan Dari Terapi Penolakan?", "id": "Membuat Kita Kebal Terhadap Kata Tidak." },
  { "en": "Bagaimana Cara Meminta Diskon Di Toko?", "id": "Tanya Apakah Ada Potongan Harga." },
  { "en": "Apa Yang Dilakukan Jika Diskon Ditolak?", "id": "Senyum Dan Terima Atau Batalkan." },
  { "en": "Bagaimana Cara Menawar Di Pasar Tradisional?", "id": "Tawar Setengah Harga Lalu Naikkan." },
  { "en": "Kenapa Kita Takut Menawar Harga?", "id": "Takut Dianggap Pelit Atau Miskin." },
  { "en": "Apa Itu Panggilan Dingin (Cold Calling)?", "id": "Menelpon Orang Asing Untuk Menawarkan Sesuatu." },
  { "en": "Bagaimana Cara Sukses Panggilan Dingin?", "id": "Siapkan Naskah Dan Bicara Ramah." },
  { "en": "Apa Itu Penjualan Pintu Ke Pintu?", "id": "Menawarkan Barang Langsung Ke Rumah Warga." },
  { "en": "Apa Manfaat Belajar Ilmu Sales?", "id": "Melatih Mental Baja Hadapi Penolakan." },
  { "en": "Bagaimana Cara Mengajak Kencan Duluan?", "id": "Tanya Langsung Tanpa Basa Basi." },
  { "en": "Apa Resiko Terbesar Mengajak Kencan?", "id": "Hanya Rasa Malu Sesaat Saja." },
  { "en": "Bagaimana Cara Menolak Cinta Teman?", "id": "Katakan Kita Hanya Cocok Berteman." },
  { "en": "Apa Itu Zona Teman (Friendzone)?", "id": "Terjebak Dalam Hubungan Tanpa Romansa." },
  { "en": "Bagaimana Cara Keluar Dari Zona Teman?", "id": "Nyatakan Perasaan Dan Siap Pergi." },
  { "en": "Apa Itu Hubungan Tanpa Status?", "id": "Hubungan Dekat Tapi Tidak Jelas." },
  { "en": "Kenapa Hubungan Tanpa Status Merugikan?", "id": "Tidak Ada Hak Untuk Menuntut." },
  { "en": "Bagaimana Cara Meminta Kejelasan Hubungan?", "id": "Tanyakan Mau Dibawa Kemana Hubungan Ini." },
  { "en": "Apa Itu Perilaku Ghosting?", "id": "Menghilang Tiba Tiba Tanpa Kabar." },
  { "en": "Bagaimana Respon Terbaik Terhadap Ghosting?", "id": "Jangan Kejar Dan Lanjutkan Hidup." },
  { "en": "Apa Itu Cinta Diri Sendiri?", "id": "Menghargai Kebutuhan Diri Diatas Segalanya." },
  { "en": "Bagaimana Cara Menikmati Waktu Sendiri?", "id": "Pergi Ke Bioskop Atau Kafe Sendirian." },
  { "en": "Apakah Aneh Nonton Bioskop Sendirian?", "id": "Tidak, Itu Bentuk Kemandirian Mental." },
  { "en": "Apa Itu Liburan Solo (Solo Trip)?", "id": "Berwisata Tanpa Teman Atau Keluarga." },
  { "en": "Bagaimana Jika Tersesat Saat Liburan?", "id": "Tetap Tenang Dan Tanya Penduduk." },
  { "en": "Apa Itu Kendala Bahasa?", "id": "Kesulitan Komunikasi Karena Beda Bahasa." },
  { "en": "Bagaimana Mengatasi Kendala Bahasa?", "id": "Gunakan Aplikasi Penerjemah Atau Isyarat." },
  { "en": "Apa Itu Ketakutan Jarum Suntik?", "id": "Fobia Terhadap Tindakan Medis Suntikan." },
  { "en": "Bagaimana Cara Berani Disuntik?", "id": "Alihkan Pandangan Dan Lemaskan Otot." },
  { "en": "Kenapa Otot Tegang Bikin Sakit?", "id": "Jarum Lebih Sulit Menembus Otot Keras." },
  { "en": "Apa Itu Ketakutan Dokter Gigi?", "id": "Cemas Mendengar Suara Bor Gigi." },
  { "en": "Bagaimana Agar Tenang Di Dokter Gigi?", "id": "Bawa Earphone Dan Dengar Musik." },
  { "en": "Apa Itu Hemophobia?", "id": "Rasa Takut Berlebihan Melihat Darah." },
  { "en": "Bagaimana Cara Mengatasi Hemophobia?", "id": "Latihan Melihat Gambar Darah Bertahap." },
  { "en": "Apa Itu Hipokondria?", "id": "Cemas Berlebihan Terkena Penyakit Serius." },
  { "en": "Bagaimana Menghentikan Hipokondria?", "id": "Berhenti Cari Gejala Di Internet." },
  { "en": "Apa Itu Efek Placebo?", "id": "Sembuh Karena Yakin Obatnya Manjur." },
  { "en": "Apa Itu Efek Nocebo?", "id": "Sakit Karena Yakin Akan Sakit." },
  { "en": "Kenapa Pikiran Mempengaruhi Kesehatan?", "id": "Otak Mengirim Sinyal Ke Seluruh Tubuh." },
  { "en": "Bagaimana Cara Berani Bicara Inggris?", "id": "Abaikan Grammar Dan Terus Bicara." },
  { "en": "Apa Itu Klub Percakapan?", "id": "Komunitas Untuk Berlatih Bicara Bahasa." },
  { "en": "Kenapa Kita Malu Salah Grammar?", "id": "Takut Dianggap Bodoh Oleh Orang Lain." },
  { "en": "Apa Itu Polisi Grammar?", "id": "Orang Yang Suka Mengoreksi Bahasa." },
  { "en": "Bagaimana Menghadapi Polisi Grammar?", "id": "Berterima Kasih Dan Lanjut Bicara." },
  { "en": "Apa Itu Bela Diri?", "id": "Seni Mempertahankan Diri Dari Serangan." },
  { "en": "Kenapa Bela Diri Bikin Berani?", "id": "Kita Tahu Cara Melindungi Diri." },
  { "en": "Apa Manfaat Judo Untuk Mental?", "id": "Belajar Jatuh Dan Bangkit Lagi." },
  { "en": "Apa Filosofi Sabuk Putih?", "id": "Mental Pemula Yang Siap Belajar." },
  { "en": "Bagaimana Cara Menghadapi Preman?", "id": "Hindari Kontak Mata Dan Menyingkir." },
  { "en": "Kapan Harus Melawan Fisik?", "id": "Hanya Saat Nyawa Sudah Terancam." },
  { "en": "Apa Itu Gas Air Mata?", "id": "Senjata Kimia Untuk Membubarkan Massa." },
  { "en": "Bagaimana Jika Terkena Gas Air Mata?", "id": "Jangan Kucek Mata Dan Cuci Air." },
  { "en": "Apa Itu Keberanian Politik?", "id": "Berani Menyuarakan Pendapat Politik Beda." },
  { "en": "Bagaimana Berdebat Politik Sehat?", "id": "Serang Argumennya Bukan Orangnya." },
  { "en": "Apa Itu Ruang Gema (Echo Chamber)?", "id": "Hanya Mendengar Pendapat Yang Sama." },
  { "en": "Kenapa Ruang Gema Berbahaya?", "id": "Membuat Kita Merasa Paling Benar." },
  { "en": "Bagaimana Cara Keluar Ruang Gema?", "id": "Follow Akun Yang Berseberangan Pendapat." },
  { "en": "Apa Itu Pikiran Terbuka?", "id": "Siap Menerima Bahwa Kita Salah." },
  { "en": "Apa Itu Dogma?", "id": "Keyakinan Yang Tidak Boleh Dipertanyakan." },
  { "en": "Kenapa Mempertanyakan Dogma Butuh Nyali?", "id": "Resiko Dikucilkan Dari Komunitas." },
  { "en": "Bagaimana Cara Berpikir Kritis?", "id": "Selalu Tanyakan Bukti Dan Sumbernya." },
  { "en": "Apa Itu Hoaks?", "id": "Berita Bohong Yang Sengaja Disebar." },
  { "en": "Bagaimana Cara Melawan Hoaks?", "id": "Saring Sebelum Sharing Ke Orang." },
  { "en": "Apa Itu Literasi Digital?", "id": "Kemampuan Memahami Informasi Di Internet." },
  { "en": "Bagaimana Cara Melapor Korupsi?", "id": "Gunakan Saluran Pengaduan Anonim." },
  { "en": "Apa Itu Whistleblower?", "id": "Pelapor Tindak Kejahatan Dalam Organisasi." },
  { "en": "Apa Resiko Menjadi Whistleblower?", "id": "Ancaman Keselamatan Dan Karir." },
  { "en": "Kenapa Orang Masih Mau Melapor?", "id": "Karena Hati Nurani Tidak Bisa Diam." },
  { "en": "Apa Itu Hati Nurani?", "id": "Kompas Moral Di Dalam Diri." },
  { "en": "Bagaimana Mempertajam Hati Nurani?", "id": "Sering Renungkan Akibat Perbuatan Kita." },
  { "en": "Apa Itu Empati Kognitif?", "id": "Memahami Pikiran Orang Secara Logis." },
  { "en": "Apa Itu Empati Emosional?", "id": "Ikut Merasakan Sedihnya Orang Lain." },
  { "en": "Mana Lebih Baik, Logis Atau Emosional?", "id": "Seimbang Antara Keduanya Adalah Ideal." },
  { "en": "Bagaimana Cara Menghibur Orang Berduka?", "id": "Hadir Saja Tanpa Banyak Bicara." },
  { "en": "Apa Yang Jangan Dikatakan Saat Melayat?", "id": "Jangan Bilang Kamu Tahu Rasanya." },
  { "en": "Kenapa Duka Itu Proses Personal?", "id": "Setiap Orang Punya Cara Sembuh." },
  { "en": "Apa Itu Lima Tahap Kesedihan?", "id": "Penyangkalan Marah Tawar Depresi Terima." },
  { "en": "Siapa Pencetus Teori Kesedihan?", "id": "Elisabeth Kubler Ross." },
  { "en": "Apa Itu Depresi Situasional?", "id": "Sedih Mendalam Karena Kejadian Tertentu." },
  { "en": "Kapan Harus Ke Psikiater?", "id": "Saat Aktivitas Harian Sudah Terganggu." },
  { "en": "Apa Bedanya Psikolog Dan Psikiater?", "id": "Psikiater Bisa Meresepkan Obat." },
  { "en": "Apakah Obat Penenang Itu Buruk?", "id": "Tidak, Jika Sesuai Resep Dokter." },
  { "en": "Apa Itu Terapi Perilaku Kognitif?", "id": "Terapi Mengubah Pola Pikir Negatif." },
  { "en": "Bagaimana Cara Relaksasi Otot Progresif?", "id": "Tegangkan Lalu Lemaskan Otot Bergantian." },
  { "en": "Apa Manfaat Relaksasi Otot?", "id": "Membuang Tegangan Fisik Akibat Stres." },
  { "en": "Apa Itu Yoga Untuk Mental?", "id": "Gerakan Tubuh Untuk Ketenangan Jiwa." },
  { "en": "Kenapa Yoga Membantu Keberanian?", "id": "Melatih Fokus Dan Keseimbangan Diri." },
  { "en": "Apa Itu Pose Prajurit (Warrior Pose)?", "id": "Pose Yoga Simbol Kekuatan." },
  { "en": "Bagaimana Cara Memulai Lari Pagi?", "id": "Siapkan Sepatu Di Malam Sebelumnya." },
  { "en": "Apa Itu 'Runner's High'?", "id": "Perasaan Euforia Setelah Lari Jauh." },
  { "en": "Kenapa Olahraga Bikin Bahagia?", "id": "Melepas Hormon Endorfin Ke Otak." },
  { "en": "Apa Itu Endorfin?", "id": "Pereda Nyeri Alami Tubuh." },
  { "en": "Bagaimana Cara Tidur Lebih Cepat?", "id": "Gelapkan Kamar Dan Dinginkan Suhu." },
  { "en": "Apa Itu Kebisingan Putih (White Noise)?", "id": "Suara Konsisten Penutup Suara Bising." },
  { "en": "Contoh Suara Kebisingan Putih?", "id": "Suara Kipas Angin Atau Hujan." },
  { "en": "Kenapa White Noise Membantu Tidur?", "id": "Menyamarkan Suara Kaget Dari Luar." },
  { "en": "Apa Itu Lucid Dream?", "id": "Sadar Bahwa Sedang Bermimpi." },
  { "en": "Apa Manfaat Lucid Dream?", "id": "Bisa Melatih Keberanian Di Mimpi." },
  { "en": "Bagaimana Cara Mengontrol Mimpi?", "id": "Lakukan Cek Realitas Saat Bangun." },
  { "en": "Apa Itu Efek Dunning Kruger?", "id": "Orang Bodoh Merasa Dirinya Pintar." },
  { "en": "Bagaimana Menghadapi Orang Sok Tahu?", "id": "Biarkan Saja Dan Jangan Berdebat." },
  { "en": "Apa Itu Efek Halo?", "id": "Menilai Orang Hanya Dari Penampilan." },
  { "en": "Bagaimana Agar Tidak Tertipu Penampilan?", "id": "Lihat Tindakan Nyata Bukan Wajah." },
  { "en": "Apa Itu Bias Negativitas?", "id": "Cenderung Fokus Pada Hal Buruk." },
  { "en": "Bagaimana Melawan Bias Negativitas?", "id": "Paksa Otak Mencari Tiga Hal Positif." },
  { "en": "Apa Itu Rasa Bersalah Palsu?", "id": "Merasa Salah Padahal Tidak Melakukan." },
  { "en": "Bagaimana Menghilangkan Rasa Bersalah?", "id": "Minta Maaf Dan Perbaiki Kerusakan." },
  { "en": "Apa Itu Teknik Meja Bundar Mental?", "id": "Diskusi Imajiner Dengan Tokoh Idola." },
  { "en": "Apa Manfaat Diskusi Imajiner?", "id": "Mendapat Sudut Pandang Baru Yang Bijak." },
  { "en": "Bagaimana Cara Menyampaikan Berita Buruk?", "id": "Katakan Langsung Tanpa Bertele Tele." },
  { "en": "Apa Itu Sandwich Komunikasi?", "id": "Selipkan Berita Buruk Diantara Pujian." },
  { "en": "Bagaimana Cara Memecat Karyawan?", "id": "Bicara Data Dan Tetap Manusiawi." },
  { "en": "Apa Resiko Menunda Pemecatan?", "id": "Merusak Moral Tim Yang Lain." },
  { "en": "Bagaimana Menghadapi Teman Pengkhianat?", "id": "Maafkan Tapi Jangan Percaya Lagi." },
  { "en": "Apa Itu Musuh Dalam Selimut?", "id": "Orang Dekat Yang Berniat Jahat." },
  { "en": "Bagaimana Mendeteksi Pengkhianatan?", "id": "Perhatikan Ketidakcocokan Ucapan Dan Tindakan." },
  { "en": "Apa Itu Intuisi Bahaya?", "id": "Perasaan Tidak Enak Saat Situasi Genting." },
  { "en": "Kapan Harus Lari Dari Situasi?", "id": "Saat Intuisi Berteriak Ada Bahaya." },
  { "en": "Bagaimana Cara Menyelamatkan Diri Dari Kebakaran?", "id": "Merangkak Rendah Dan Cari Jalan Keluar." },
  { "en": "Kenapa Harus Merangkak Saat Kebakaran?", "id": "Menghindari Asap Beracun Di Atas." },
  { "en": "Apa Itu Tas Siaga Bencana?", "id": "Tas Berisi Dokumen Dan Logistik Darurat." },
  { "en": "Kenapa Menyiapkan Tas Bencana Itu Berani?", "id": "Berani Menghadapi Kemungkinan Terburuk." },
  { "en": "Bagaimana Cara Bertahan Di Hutan?", "id": "Cari Air Dan Bangun Tempat Berlindung." },
  { "en": "Apa Aturan Tiga Dalam Survival?", "id": "Tiga Menit Tanpa Udara Mati." },
  { "en": "Bagaimana Cara Membuat Api Darurat?", "id": "Gunakan Pemantik Atau Gesekan Kayu." },
  { "en": "Apa Itu Hipotermia?", "id": "Suhu Tubuh Turun Sangat Drastis." },
  { "en": "Bagaimana Mencegah Hipotermia Di Gunung?", "id": "Gunakan Pakaian Berlapis Dan Kering." },
  { "en": "Apa Itu Solo Hiking?", "id": "Mendaki Gunung Seorang Diri." },
  { "en": "Apa Resiko Terbesar Solo Hiking?", "id": "Tidak Ada Yang Menolong Jika Cedera." },
  { "en": "Bagaimana Cara Mengatasi Kram Kaki?", "id": "Luruskan Kaki Dan Pijat Perlahan." },
  { "en": "Apa Itu Disiplin Militer?", "id": "Kepatuhan Mutlak Dan Ketepatan Waktu." },
  { "en": "Bagaimana Menerapkan Disiplin Ala Militer?", "id": "Buat Jadwal Ketat Dan Patuhi." },
  { "en": "Apa Manfaat Merapikan Tempat Tidur?", "id": "Tugas Pertama Selesai Di Pagi Hari." },
  { "en": "Siapa Jenderal Yang Menyarankan Itu?", "id": "Laksamana William McRaven." },
  { "en": "Apa Itu Puasa Dopamin Ekstrem?", "id": "Hindari Semua Hiburan Selama Seharian." },
  { "en": "Apa Rasa Bosan Itu Berguna?", "id": "Ya, Memicu Kreativitas Dan Ide." },
  { "en": "Bagaimana Cara Berani Tampil Komedi?", "id": "Siap Ditertawakan Dan Gagal Lucu." },
  { "en": "Apa Itu 'Bombing' Dalam Komedi?", "id": "Gagal Membuat Penonton Tertawa." },
  { "en": "Bagaimana Mengatasi Panggung Yang Hening?", "id": "Akui Bahwa Lelucon Tadi Garing." },
  { "en": "Apa Itu Improvisasi?", "id": "Seni Bertindak Spontan Tanpa Naskah." },
  { "en": "Apa Aturan Utama Improvisasi?", "id": "Selalu Terima Tawaran Lawan Main." },
  { "en": "Apa Itu 'Ya, Dan...'?", "id": "Menerima Ide Dan Menambahkannya." },
  { "en": "Bagaimana Cara Berani Bernyanyi?", "id": "Fokus Pada Rasa Bukan Nada." },
  { "en": "Apa Itu Karaoke Terapi?", "id": "Melepas Stres Lewat Bernyanyi Keras." },
  { "en": "Bagaimana Mengatasi Suara Fals?", "id": "Terus Bernyanyi Dengan Percaya Diri." },
  { "en": "Apa Itu Seni Peran?", "id": "Menjadi Orang Lain Di Panggung." },
  { "en": "Kenapa Akting Membutuhkan Keberanian?", "id": "Harus Jujur Menampilkan Emosi Palsu." },
  { "en": "Bagaimana Cara Menangis Saat Akting?", "id": "Ingat Memori Sedih Pribadi." },
  { "en": "Apa Itu Memori Emosional?", "id": "Simpanan Perasaan Dari Pengalaman Lalu." },
  { "en": "Bagaimana Menghadapi Orang Tua Otoriter?", "id": "Bicara Dewasa Dan Tetapkan Batasan." },
  { "en": "Apa Itu 'Sandwich Generation'?", "id": "Menanggung Beban Anak Dan Orang Tua." },
  { "en": "Bagaimana Cara Berani Bilang Lelah?", "id": "Akui Kapasitas Diri Sudah Penuh." },
  { "en": "Apa Itu Warisan Trauma?", "id": "Luka Batin Yang Diturunkan Keluarga." },
  { "en": "Bagaimana Memutus Rantai Trauma?", "id": "Sembuhkan Diri Sebelum Punya Anak." },
  { "en": "Apa Itu Keberanian Spiritual?", "id": "Berani Mempertanyakan Keyakinan Sendiri." },
  { "en": "Bagaimana Cara Meditasi Diam?", "id": "Duduk Tenang Dan Perhatikan Napas." },
  { "en": "Apa Tantangan Terbesar Meditasi?", "id": "Pikiran Yang Terus Mengembara Liar." },
  { "en": "Bagaimana Cara Fokus Kembali?", "id": "Tarik Napas Dan Jangan Marah." },
  { "en": "Apa Itu Vipassana?", "id": "Meditasi Melihat Segala Sesuatu Apa Adanya." },
  { "en": "Apa Itu Retreat Diam?", "id": "Mengasingkan Diri Tanpa Bicara Berhari-hari." },
  { "en": "Apa Manfaat Puasa Bicara?", "id": "Menghemat Energi Dan Menajamkan Pikiran." },
  { "en": "Bagaimana Cara Berani Tampil Jelek?", "id": "Upload Foto Tanpa Filter Sama Sekali." },
  { "en": "Apa Itu Standar Kecantikan?", "id": "Patokan Fisik Yang Dibuat Media." },
  { "en": "Bagaimana Melawan Standar Kecantikan?", "id": "Cintai Tubuh Apa Adanya." },
  { "en": "Apa Itu Body Positivity?", "id": "Gerakan Menerima Segala Bentuk Tubuh." },
  { "en": "Apa Itu Body Neutrality?", "id": "Fokus Fungsi Tubuh Bukan Bentuknya." },
  { "en": "Bagaimana Cara Menghadapi Body Shaming?", "id": "Tegur Pelaku Dengan Kalimat Singkat." },
  { "en": "Apa Kalimat Teguran Yang Bagus?", "id": "Komentar Kamu Tidak Membantu Saya." },
  { "en": "Apa Itu Cyber Stalking?", "id": "Menguntit Orang Lewat Media Sosial." },
  { "en": "Bagaimana Menghentikan Stalker?", "id": "Blokir Akun Dan Privat Profil." },
  { "en": "Apa Itu Paranoia Digital?", "id": "Takut Berlebihan Diawasi Lewat Gadget." },
  { "en": "Bagaimana Mengatasi Takut AI?", "id": "Pelajari Cara Menggunakan AI Tersebut." },
  { "en": "Apakah AI Akan Menggantikan Kita?", "id": "Hanya Jika Kita Tidak Beradaptasi." },
  { "en": "Bagaimana Cara Belajar Koding?", "id": "Mulai Dari Logika Dasar Pemrograman." },
  { "en": "Kenapa Koding Terasa Sulit?", "id": "Karena Menuntut Ketelitian Tinggi." },
  { "en": "Apa Itu Debugging?", "id": "Mencari Kesalahan Dalam Kode Program." },
  { "en": "Kenapa Debugging Melatih Mental?", "id": "Mengajarkan Kesabaran Mencari Satu Kesalahan." },
  { "en": "Apa Itu Hackathon?", "id": "Lomba Membuat Program Dalam Waktu Singkat." },
  { "en": "Bagaimana Cara Berani Ikut Lomba?", "id": "Daftar Saja Menang Kalah Urusan Nanti." },
  { "en": "Apa Itu Sindrom Juara Dua?", "id": "Kecewa Karena Hampir Menang." },
  { "en": "Bagaimana Mengatasi Kekalahan Tipis?", "id": "Evaluasi Detail Kecil Untuk Perbaikan." },
  { "en": "Apa Itu Mentalitas Atlet?", "id": "Latihan Keras Dan Main Sportif." },
  { "en": "Bagaimana Atlet Menghadapi Cedera?", "id": "Fokus Pemulihan Dan Tetap Optimis." },
  { "en": "Apa Itu Fisioterapi?", "id": "Terapi Fisik Untuk Mengembalikan Fungsi Gerak." },
  { "en": "Kenapa Fisioterapi Butuh Sabar?", "id": "Proses Penyembuhan Otot Memakan Waktu." },
  { "en": "Bagaimana Cara Mandi Air Es?", "id": "Masuk Perlahan Dan Atur Napas." },
  { "en": "Apa Manfaat Mandi Es?", "id": "Mengurangi Peradangan Dan Melatih Mental." },
  { "en": "Apa Itu Metode Wim Hof?", "id": "Teknik Pernapasan Dan Tahan Dingin." },
  { "en": "Bagaimana Cara Melakukan Pernapasan Wim Hof?", "id": "Tarik Napas Dalam Tiga Puluh Kali." },
  { "en": "Apa Efek Samping Hiperventilasi?", "id": "Kepala Pusing Dan Tangan Kesemutan." },
  { "en": "Kapan Tidak Boleh Latihan Pernapasan?", "id": "Saat Berada Di Dalam Air." },
  { "en": "Kenapa Bahaya Di Air?", "id": "Bisa Pingsan Dan Tenggelam (Blackout)." },
  { "en": "Apa Itu Freediving?", "id": "Menyelam Tanpa Alat Bantu Pernapasan." },
  { "en": "Apa Kunci Utama Freediving?", "id": "Rileks Total Di Dalam Air." },
  { "en": "Bagaimana Cara Menahan Napas Lama?", "id": "Latihan Tabel CO2 Dan O2." },
  { "en": "Apa Itu Refleks Mamalia Menyelam?", "id": "Tubuh Otomatis Hemat Oksigen Di Air." },
  { "en": "Bagaimana Cara Mengaktifkan Refleks Ini?", "id": "Basuh Wajah Dengan Air Dingin." },
  { "en": "Apa Itu Krisis Seperempat Abad?", "id": "Cemas Akan Masa Depan Usia 20an." },
  { "en": "Bagaimana Menghadapi Krisis Seperempat Abad?", "id": "Fokus Pada Langkah Kecil Hari Ini." },
  { "en": "Apa Itu Krisis Paruh Baya?", "id": "Evaluasi Ulang Hidup Di Usia 40an." },
  { "en": "Bagaimana Cara Menerima Penuaan?", "id": "Hargai Kebijaksanaan Bukan Fisik Semata." },
  { "en": "Apa Itu Rasa Takut Menyetir?", "id": "Cemas Mengendalikan Kendaraan Di Jalan." },
  { "en": "Bagaimana Cara Mulai Belajar Menyetir?", "id": "Latihan Di Lapangan Luas Dan Kosong." },
  { "en": "Bagaimana Mengatasi Panik Di Jalan Raya?", "id": "Menepi Ke Pinggir Dan Atur Napas." },
  { "en": "Apa Itu Defensif Driving?", "id": "Mengemudi Dengan Mengantisipasi Kesalahan Orang." },
  { "en": "Apa Itu Pindah Jalur Karir?", "id": "Berani Ganti Pekerjaan Di Bidang Baru." },
  { "en": "Kenapa Orang Takut Pindah Karir?", "id": "Takut Kehilangan Gaji Dan Status Lama." },
  { "en": "Apa Itu Keterampilan Yang Bisa Ditransfer?", "id": "Keahlian Yang Berguna Di Segala Bidang." },
  { "en": "Contoh Keterampilan Transferable?", "id": "Komunikasi, Kepemimpinan, Dan Pemecahan Masalah." },
  { "en": "Bagaimana Cara Kuliah Lagi?", "id": "Atur Waktu Antara Kerja Dan Belajar." },
  { "en": "Apa Itu Sindrom Mahasiswa Abadi?", "id": "Takut Lulus Dan Menghadapi Dunia Nyata." },
  { "en": "Bagaimana Cara Menyelesaikan Skripsi?", "id": "Kerjakan Satu Paragraf Setiap Hari." },
  { "en": "Apa Itu Ketakutan Berbicara Di Telepon?", "id": "Cemas Saat Harus Menelpon Orang." },
  { "en": "Bagaimana Mengatasi Telepon Phobia?", "id": "Tulis Skrip Sebelum Menekan Tombol Panggil." },
  { "en": "Apa Itu Generasi Sandwich?", "id": "Terjepit Mengurus Anak Dan Orang Tua." },
  { "en": "Bagaimana Mengatur Keuangan Generasi Sandwich?", "id": "Diskusikan Pembagian Beban Dengan Saudara." },
  { "en": "Apa Itu Batasan Keluarga?", "id": "Aturan Privasi Antara Anggota Keluarga." },
  { "en": "Bagaimana Menolak Pinjaman Saudara?", "id": "Tolak Dengan Halus Tanpa Memberi Harapan." },
  { "en": "Apa Itu Toksik Positivitas?", "id": "Memaksa Bahagia Saat Sedang Sedih." },
  { "en": "Kenapa Toksik Positivitas Berbahaya?", "id": "Membuat Kita Menekan Emosi Asli." },
  { "en": "Bagaimana Cara Validasi Emosi?", "id": "Katakan Bahwa Perasaan Itu Wajar." },
  { "en": "Apa Itu Inner Child?", "id": "Sisi Kanak Kanak Dalam Diri Dewasa." },
  { "en": "Bagaimana Menyembuhkan Inner Child?", "id": "Beri Kasih Sayang Yang Dulu Kurang." },
  { "en": "Apa Itu Reparenting?", "id": "Menjadi Orang Tua Bagi Diri Sendiri." },
  { "en": "Bagaimana Cara Berani Menikah?", "id": "Siapkan Mental Komitmen Seumur Hidup." },
  { "en": "Apa Itu Pre Marital Counseling?", "id": "Konseling Persiapan Sebelum Menikah." },
  { "en": "Kenapa Konseling Nikah Penting?", "id": "Menyamakan Visi Misi Dan Harapan." },
  { "en": "Apa Itu Perjanjian Pranikah?", "id": "Kesepakatan Harta Sebelum Menikah." },
  { "en": "Apakah Perjanjian Pranikah Itu Tabu?", "id": "Tidak, Itu Bentuk Pengaman Realistis." },
  { "en": "Bagaimana Cara Berani Bercerai?", "id": "Prioritaskan Kesehatan Mental Diri Dan Anak." },
  { "en": "Apa Itu Co Parenting?", "id": "Mengasuh Anak Bersama Meski Sudah Pisah." },
  { "en": "Bagaimana Cara Menjadi Ibu Tunggal?", "id": "Bangun Jaringan Pendukung Yang Kuat." },
  { "en": "Apa Itu Ayah Rumah Tangga?", "id": "Ayah Yang Fokus Mengurus Rumah." },
  { "en": "Bagaimana Menghadapi Stigma Ayah Rumah Tangga?", "id": "Abaikan Komentar Miring Tetangga." },
  { "en": "Apa Itu Disonansi Kognitif?", "id": "Ketidaknyamanan Akibat Keyakinan Yang Bentrok." },
  { "en": "Bagaimana Mengatasi Disonansi Kognitif?", "id": "Ubah Perilaku Atau Ubah Keyakinan." },
  { "en": "Apa Itu Bias Jangkar (Anchoring Bias)?", "id": "Terpaku Pada Informasi Pertama Yang Didapat." },
  { "en": "Bagaimana Menghindari Bias Jangkar?", "id": "Cari Pembanding Harga Atau Informasi Lain." },
  { "en": "Apa Itu Efek Plasebo Tidur?", "id": "Merasa Segar Karena Yakin Tidur Cukup." },
  { "en": "Apa Itu Napas Kotak (Box Breathing)?", "id": "Teknik Napas Empat Hitungan Merata." },
  { "en": "Kapan Menggunakan Napas Kotak?", "id": "Saat Butuh Fokus Tinggi Dan Tenang." },
  { "en": "Siapa Pengguna Teknik Napas Kotak?", "id": "Pasukan Khusus Navy Seals." },
  { "en": "Apa Itu Visualisasi Negatif?", "id": "Membayangkan Hal Terburuk Yang Bisa Terjadi." },
  { "en": "Apa Manfaat Visualisasi Negatif?", "id": "Membuat Kita Lebih Menghargai Saat Ini." },
  { "en": "Apa Itu Jurnal Mimpi?", "id": "Mencatat Mimpi Segera Setelah Bangun." },
  { "en": "Apa Manfaat Jurnal Mimpi?", "id": "Mengenali Pesan Bawah Sadar Diri." },
  { "en": "Bagaimana Cara Berani Tampil Beda?", "id": "Pakai Baju Warna Mencolok Di Keramaian." },
  { "en": "Apa Itu Konsep Diri?", "id": "Gambaran Mental Tentang Siapa Kita." },
  { "en": "Bagaimana Mengubah Konsep Diri?", "id": "Ubah Narasi Cerita Tentang Diri Sendiri." },
  { "en": "Apa Itu Self Fulfilling Prophecy?", "id": "Harapan Yang Menjadi Kenyataan Karena Diyakini." },
  { "en": "Contoh Ramalan Yang Mewujud Sendiri?", "id": "Yakin Gagal Maka Usaha Jadi Lemah." },
  { "en": "Bagaimana Cara Mematahkan Kutukan Diri?", "id": "Buktikan Dengan Tindakan Kecil Yang Berhasil." },
  { "en": "Apa Itu Sindrom Bebek (Duck Syndrome)?", "id": "Terlihat Tenang Padahal Kaki Sibuk Mengayuh." },
  { "en": "Kenapa Sindrom Bebek Melelahkan?", "id": "Karena Pura Pura Sempurna Itu Berat." },
  { "en": "Bagaimana Cara Menjadi Rentan?", "id": "Ceritakan Masalahmu Pada Orang Terpercaya." },
  { "en": "Apa Itu Lingkaran Setan Kecemasan?", "id": "Takut Pada Rasa Takut Itu Sendiri." },
  { "en": "Bagaimana Memutus Lingkaran Kecemasan?", "id": "Terima Rasa Cemas Jangan Dilawan." },
  { "en": "Apa Itu Teknik Aceptance Commitment Therapy?", "id": "Terima Perasaan Dan Tetap Bertindak." },
  { "en": "Apa Itu Nilai Diri (Core Values)?", "id": "Prinsip Hidup Yang Paling Dijunjung." },
  { "en": "Bagaimana Menemukan Nilai Diri?", "id": "Lihat Apa Yang Membuatmu Paling Marah." },
  { "en": "Kenapa Marah Menunjukkan Nilai Diri?", "id": "Kita Marah Saat Nilai Kita Dilanggar." },
  { "en": "Bagaimana Cara Menghadapi Preman Parkir?", "id": "Bayar Saja Demi Keselamatan Diri." },
  { "en": "Kapan Harus Melapor Pungli?", "id": "Jika Sudah Ada Bukti Dan Saksi." },
  { "en": "Apa Itu Saber Pungli?", "id": "Satuan Tugas Sapu Bersih Pungutan Liar." },
  { "en": "Bagaimana Cara Menjadi Saksi Mata?", "id": "Catat Ciri Ciri Pelaku Dan Waktu." },
  { "en": "Apakah Saksi Dilindungi Hukum?", "id": "Ya, Ada Lembaga Perlindungan Saksi." },
  { "en": "Apa Itu LPSK?", "id": "Lembaga Perlindungan Saksi Dan Korban." },
  { "en": "Bagaimana Cara Melawan Pelecehan Seksual?", "id": "Teriak Keras Dan Cari Keramaian." },
  { "en": "Apa Itu Alat Pertahanan Diri?", "id": "Semprotan Merica Atau Alarm Pribadi." },
  { "en": "Bagaimana Menggunakan Pepper Spray?", "id": "Semprotkan Ke Arah Mata Pelaku." },
  { "en": "Apa Resiko Membawa Senjata Tajam?", "id": "Bisa Dijerat Hukum Pidana." },
  { "en": "Bagaimana Cara Menghadapi Begal?", "id": "Serahkan Harta Jangan Lawan Fisik." },
  { "en": "Kenapa Nyawa Lebih Penting?", "id": "Harta Bisa Dicari Nyawa Cuma Satu." },
  { "en": "Apa Itu Asuransi Jiwa?", "id": "Proteksi Keuangan Jika Tulang Punggung Meninggal." },
  { "en": "Kenapa Asuransi Butuh Keberanian?", "id": "Berani Menghadapi Fakta Kita Bisa Mati." },
  { "en": "Apa Itu Warisan Digital?", "id": "Akun Medsos Dan Aset Kripto." },
  { "en": "Bagaimana Mengatur Warisan Digital?", "id": "Gunakan Fitur Pewaris Akun Di Aplikasi." },
  { "en": "Apa Itu Fear Of Failure (Atychiphobia)?", "id": "Ketakutan Berlebihan Terhadap Kegagalan." },
  { "en": "Bagaimana Mengubah Definisi Gagal?", "id": "Gagal Adalah Data Yang Salah." },
  { "en": "Apa Itu Pola Pikir Eksperimen?", "id": "Hidup Adalah Serangkaian Uji Coba." },
  { "en": "Bagaimana Cara Memasak Sendiri?", "id": "Ikuti Resep Video Langkah Demi Langkah." },
  { "en": "Apa Resiko Belajar Masak?", "id": "Masakan Gosong Atau Rasa Aneh." },
  { "en": "Bagaimana Mengatasi Takut Pisau Dapur?", "id": "Gunakan Teknik Memotong Cakar Kucing." },
  { "en": "Apa Itu Teknik Claw Hand?", "id": "Jari Ditekuk Ke Dalam Saat Memotong." },
  { "en": "Bagaimana Mengatasi Takut Api Kompor?", "id": "Gunakan Pemantik Panjang Dan Kecilkan Api." },
  { "en": "Apa Manfaat Membawa Bekal?", "id": "Hemat Uang Dan Lebih Sehat." },
  { "en": "Bagaimana Cara Makan Sehat Di Kantor?", "id": "Hindari Gorengan Saat Jam Istirahat." },
  { "en": "Apa Itu Puasa Intermiten?", "id": "Mengatur Jam Makan Dan Jam Puasa." },
  { "en": "Apa Manfaat Puasa Intermiten?", "id": "Meningkatkan Fokus Dan Membakar Lemak." },
  { "en": "Bagaimana Cara Mulai Lari Maraton?", "id": "Mulai Dengan Jalan Cepat Dan Joging." },
  { "en": "Apa Itu 'The Wall' Dalam Maraton?", "id": "Kelelahan Ekstrem Di Kilometer Tiga Puluh." },
  { "en": "Bagaimana Menembus Dinding Kelelahan?", "id": "Fokus Mental Dan Asupan Energi Gel." },
  { "en": "Apa Itu Kalistenik?", "id": "Olahraga Menggunakan Berat Tubuh Sendiri." },
  { "en": "Apa Kelebihan Kalistenik?", "id": "Bisa Dilakukan Di Mana Saja Gratis." },
  { "en": "Contoh Gerakan Kalistenik Dasar?", "id": "Push Up, Pull Up, Dan Squat." },
  { "en": "Bagaimana Cara Push Up Benar?", "id": "Badan Lurus Dan Dada Sentuh Lantai." },
  { "en": "Kenapa Olahraga Membangun Karakter?", "id": "Mengajarkan Kita Untuk Menghargai Proses." },
  { "en": "Apa Itu Astraphobia?", "id": "Ketakutan Berlebihan Terhadap Petir Dan Guntur." },
  { "en": "Bagaimana Menenangkan Diri Saat Badai?", "id": "Jauhi Jendela Dan Pakai Headphone." },
  { "en": "Apa Itu Trypophobia?", "id": "Rasa Jijik Melihat Kumpulan Lubang Kecil." },
  { "en": "Bagaimana Mengatasi Reaksi Trypophobia?", "id": "Alihkan Pandangan Dan Tarik Napas." },
  { "en": "Apa Itu Freelancer Atau Pekerja Lepas?", "id": "Pekerja Mandiri Tanpa Terikat Satu Kantor." },
  { "en": "Apa Tantangan Terbesar Freelancer?", "id": "Penghasilan Yang Tidak Menentu Setiap Bulan." },
  { "en": "Bagaimana Cara Menagih Klien Bandel?", "id": "Kirim Faktur Dan Ingatkan Berkala." },
  { "en": "Apa Itu Kontrak Kerja Freelance?", "id": "Perjanjian Tertulis Lingkup Kerja Dan Bayaran." },
  { "en": "Kenapa Kontrak Itu Penting?", "id": "Melindungi Hak Jika Klien Kabur." },
  { "en": "Apa Itu Nomad Digital?", "id": "Bekerja Dari Mana Saja Lewat Internet." },
  { "en": "Apa Resiko Menjadi Nomad Digital?", "id": "Sulit Membangun Komunitas Lokal Yang Tetap." },
  { "en": "Bagaimana Cara Mengatasi Jet Lag?", "id": "Sesuaikan Jam Tidur Dengan Waktu Lokal." },
  { "en": "Apa Itu Gegar Budaya (Culture Shock)?", "id": "Kaget Dengan Kebiasaan Di Tempat Baru." },
  { "en": "Bagaimana Mengatasi Gegar Budaya?", "id": "Pelajari Adat Istiadat Sebelum Berangkat." },
  { "en": "Apa Itu Homesick Atau Rindu Rumah?", "id": "Rasa Sedih Karena Jauh Dari Keluarga." },
  { "en": "Bagaimana Mengobati Rasa Homesick?", "id": "Masak Makanan Khas Daerah Asal." },
  { "en": "Bagaimana Cara Berani Drop Out Kuliah?", "id": "Pastikan Punya Rencana Karir Matang." },
  { "en": "Apa Resiko Putus Sekolah?", "id": "Pilihan Karir Formal Menjadi Terbatas." },
  { "en": "Apa Itu Tahun Jeda (Gap Year)?", "id": "Cuti Setahun Sebelum Masuk Kuliah." },
  { "en": "Apa Manfaat Mengambil Gap Year?", "id": "Mencari Jati Diri Dan Pengalaman Baru." },
  { "en": "Bagaimana Cara Berani Pindah Kota?", "id": "Riset Biaya Hidup Dan Lapangan Kerja." },
  { "en": "Apa Itu Minimalisme Ekstrem?", "id": "Hidup Dengan Barang Kurang Dari Seratus." },
  { "en": "Bagaimana Cara Tidur Di Lantai?", "id": "Gunakan Matras Tipis Atau Futon." },
  { "en": "Apa Manfaat Tidur Di Permukaan Keras?", "id": "Beberapa Orang Merasa Punggung Lebih Enak." },
  { "en": "Apa Itu Diet Informasi?", "id": "Membatasi Konsumsi Berita Setiap Hari." },
  { "en": "Kenapa Berita Buruk Bikin Cemas?", "id": "Memicu Respon Lawan Atau Lari Otak." },
  { "en": "Bagaimana Cara Berani Tampil Tanpa Makeup?", "id": "Fokus Pada Kesehatan Kulit Bukan Hiasan." },
  { "en": "Apa Itu Detoks Skincare?", "id": "Berhenti Pakai Produk Perawatan Sementara Waktu." },
  { "en": "Bagaimana Cara Menerima Uban?", "id": "Anggap Sebagai Tanda Kedewasaan Alami." },
  { "en": "Apa Itu Penuaan Yang Anggun?", "id": "Menjadi Tua Tanpa Melawan Perubahan Fisik." },
  { "en": "Bagaimana Cara Berani Bicara Di Rapat?", "id": "Siapkan Satu Poin Penting Untuk Disampaikan." },
  { "en": "Apa Itu Menjadi Moderator?", "id": "Memimpin Jalannya Diskusi Atau Rapat." },
  { "en": "Bagaimana Menengahi Debat Kusir?", "id": "Kembalikan Fokus Ke Topik Utama." },
  { "en": "Apa Itu Notulensi Rapat?", "id": "Catatan Hasil Keputusan Rapat." },
  { "en": "Kenapa Mencatat Itu Penting?", "id": "Agar Tidak Lupa Tugas Yang Diberikan." },
  { "en": "Bagaimana Cara Mengundurkan Diri?", "id": "Beri Surat Peringatan Satu Bulan Sebelumnya." },
  { "en": "Apa Itu Surat Referensi Kerja?", "id": "Rekomendasi Dari Atasan Tempat Kerja Lama." },
  { "en": "Bagaimana Cara Meminta Naik Pangkat?", "id": "Tanyakan Syarat Dan Target Promosi." },
  { "en": "Apa Itu Politik Kantor?", "id": "Persaingan Kekuasaan Di Tempat Kerja." },
  { "en": "Bagaimana Bertahan Dari Politik Kantor?", "id": "Tetap Netral Dan Fokus Kinerja." },
  { "en": "Apa Itu Kambing Hitam?", "id": "Orang Yang Disalahkan Atas Kesalahan Kelompok." },
  { "en": "Bagaimana Jika Jadi Kambing Hitam?", "id": "Kumpulkan Bukti Bahwa Anda Tidak Salah." },
  { "en": "Apa Itu Nepotisme?", "id": "Mengutamakan Keluarga Dalam Perekrutan Kerja." },
  { "en": "Bagaimana Bersaing Dengan Jalur Orang Dalam?", "id": "Tunjukkan Kualitas Yang Tak Bisa Diabaikan." },
  { "en": "Apa Itu Meritokrasi?", "id": "Sistem Berdasarkan Kemampuan Bukan Koneksi." },
  { "en": "Bagaimana Cara Menghadapi Teman Pasif?", "id": "Jangan Selalu Jadi Inisiator Rencana." },
  { "en": "Apa Itu Vampir Waktu?", "id": "Orang Yang Suka Mengobrol Tanpa Tujuan." },
  { "en": "Bagaimana Menghindari Vampir Waktu?", "id": "Bilang Sedang Ada Tenggat Waktu." },
  { "en": "Apa Itu Kencan Buta?", "id": "Bertemu Calon Pasangan Tanpa Kenal Sebelumnya." },
  { "en": "Bagaimana Tips Aman Kencan Buta?", "id": "Bertemu Di Tempat Ramai Dan Siang." },
  { "en": "Apa Itu Aplikasi Kencan Online?", "id": "Platform Mencari Jodoh Lewat Internet." },
  { "en": "Apa Resiko Kencan Online?", "id": "Profil Palsu Dan Penipuan Asmara." },
  { "en": "Bagaimana Cara Mendeteksi Penipu Cinta?", "id": "Mereka Cepat Minta Uang Atau Pulsa." },
  { "en": "Apa Itu Catfishing?", "id": "Menggunakan Foto Orang Lain Di Profil." },
  { "en": "Bagaimana Cara Verifikasi Foto Profil?", "id": "Ajak Panggilan Video Sebelum Bertemu." },
  { "en": "Apa Itu Cinta Beda Agama?", "id": "Hubungan Asmara Dua Keyakinan Berbeda." },
  { "en": "Apa Tantangan Cinta Beda Agama?", "id": "Restu Keluarga Dan Masalah Administrasi." },
  { "en": "Bagaimana Cara Diskusi Masa Depan?", "id": "Bicara Terbuka Tentang Rencana Jangka Panjang." },
  { "en": "Apa Itu Sifat Posesif?", "id": "Rasa Memiliki Yang Mengekang Pasangan." },
  { "en": "Apa Bedanya Cemburu Dan Posesif?", "id": "Posesif Melarang Pasangan Berkembang." },
  { "en": "Bagaimana Menghadapi Pacar Posesif?", "id": "Tegaskan Bahwa Anda Butuh Ruang." },
  { "en": "Apa Itu Kekerasan Dalam Pacaran?", "id": "Tindakan Fisik Atau Verbal Yang Menyakiti." },
  { "en": "Kapan Harus Putus?", "id": "Saat Pasangan Mulai Main Tangan." },
  { "en": "Apa Itu Love Bombing?", "id": "Memberi Perhatian Berlebih Untuk Manipulasi." },
  { "en": "Apa Ciri Love Bombing?", "id": "Terlalu Cepat Bilang Cinta Dan Memuji." },
  { "en": "Bagaimana Cara Berani Menikah Muda?", "id": "Siapkan Mental Dan Finansial Mandiri." },
  { "en": "Apa Tantangan Nikah Muda?", "id": "Emosi Yang Masih Belum Stabil." },
  { "en": "Apa Itu Childfree?", "id": "Keputusan Untuk Tidak Memiliki Anak." },
  { "en": "Bagaimana Menghadapi Pertanyaan Kapan Punya Anak?", "id": "Jawab Bahwa Itu Pilihan Pribadi." },
  { "en": "Apa Itu Adopsi Anak?", "id": "Mengangkat Anak Orang Lain Menjadi Keluarga." },
  { "en": "Apa Syarat Utama Adopsi?", "id": "Kesiapan Ekonomi Dan Kasih Sayang." },
  { "en": "Bagaimana Cara Berani Memulai Hobi Baru?", "id": "Beli Alat Termurah Dulu Untuk Coba." },
  { "en": "Apa Itu Hobi Mahal?", "id": "Hobi Yang Butuh Modal Besar." },
  { "en": "Contoh Hobi Mahal?", "id": "Golf, Fotografi, Atau Koleksi Mobil." },
  { "en": "Bagaimana Mengakali Hobi Mahal?", "id": "Beli Barang Bekas Atau Sewa Dulu." },
  { "en": "Apa Itu Fotografi Jalanan?", "id": "Memotret Kehidupan Di Ruang Publik." },
  { "en": "Apa Etika Memotret Orang Asing?", "id": "Minta Izin Jika Mengambil Foto Dekat." },
  { "en": "Bagaimana Jika Orang Marah Difoto?", "id": "Minta Maaf Dan Hapus Fotonya." },
  { "en": "Apa Itu Vlogging?", "id": "Merekam Video Blog Keseharian." },
  { "en": "Bagaimana Cara Pede Di Depan Kamera?", "id": "Anggap Lensa Kamera Adalah Teman." },
  { "en": "Apa Itu Konten Kreator?", "id": "Pembuat Materi Hiburan Di Media Sosial." },
  { "en": "Apa Kunci Sukses Konten Kreator?", "id": "Konsistensi Dan Keaslian Karakter." },
  { "en": "Bagaimana Menghadapi Komentar Jahat Netizen?", "id": "Gunakan Fitur Saring Kata Kasar." },
  { "en": "Apa Itu Cancel Culture?", "id": "Boikot Massal Terhadap Tokoh Publik." },
  { "en": "Bagaimana Bertahan Dari Cancel Culture?", "id": "Minta Maaf Tulus Dan Perbaiki Diri." },
  { "en": "Apa Itu Fear Of Better Options?", "id": "Sulit Memilih Karena Berharap Ada Lebih Baik." },
  { "en": "Bagaimana Mengatasi Ragu Memilih?", "id": "Pilih Yang 'Cukup Baik' Bukan Sempurna." },
  { "en": "Apa Itu Kepuasan Sederhana?", "id": "Bahagia Dengan Apa Yang Sudah Ada." },
  { "en": "Bagaimana Cara Menikmati Kopi?", "id": "Minum Perlahan Tanpa Main Ponsel." },
  { "en": "Apa Itu 'Slow Living'?", "id": "Gaya Hidup Lambat Dan Menghargai Proses." },
  { "en": "Kenapa Kita Selalu Terburu-buru?", "id": "Terjebak Budaya Sibuk Yang Salah." },
  { "en": "Bagaimana Cara Jalan Kaki Meditatif?", "id": "Rasakan Setiap Langkah Kaki Di Tanah." },
  { "en": "Apa Itu Shinrin Yoku?", "id": "Istilah Jepang Untuk Mandi Hutan." },
  { "en": "Apa Itu Terapi Hewan Peliharaan?", "id": "Mengurangi Stres Dengan Bermain Bersama Hewan." },
  { "en": "Kenapa Kucing Bisa Menenangkan?", "id": "Dengkuran Kucing Memiliki Frekuensi Menenangkan." },
  { "en": "Bagaimana Jika Takut Kucing (Ailurophobia)?", "id": "Lihat Gambar Kucing Lucu Dulu." },
  { "en": "Apa Itu Terapi Musik?", "id": "Menggunakan Lagu Untuk Mengubah Suasana Hati." },
  { "en": "Lagu Apa Yang Membangkitkan Semangat?", "id": "Lagu Dengan Tempo Cepat Dan Mayor." },
  { "en": "Apa Itu Playlist Keberanian?", "id": "Daftar Lagu Yang Membuat Merasa Kuat." },
  { "en": "Kapan Mendengarkan Playlist Ini?", "id": "Sebelum Wawancara Atau Presentasi Penting." },
  { "en": "Apa Itu Coulrophobia?", "id": "Ketakutan Berlebihan Terhadap Badut." },
  { "en": "Bagaimana Mengatasi Takut Badut?", "id": "Ingat Itu Hanya Orang Memakai Riasan." },
  { "en": "Apa Itu Pediophobia?", "id": "Rasa Takut Terhadap Boneka." },
  { "en": "Apa Itu Catoptrophobia?", "id": "Ketakutan Melihat Cermin Atau Refleksi Diri." },
  { "en": "Bagaimana Cara Berani Menari Di Pesta?", "id": "Bergerak Saja Ikuti Irama Musik." },
  { "en": "Apa Itu Demam Panggung Musisi?", "id": "Gemetar Saat Akan Memainkan Alat Musik." },
  { "en": "Bagaimana Mengatasi Tangan Gemetar?", "id": "Lakukan Pemanasan Jari Dan Atur Napas." },
  { "en": "Apa Itu Sindrom Penulis (Writer's Block)?", "id": "Kehabisan Ide Saat Sedang Menulis." },
  { "en": "Bagaimana Cara Berani Menerbitkan Buku?", "id": "Kirim Naskah Ke Penerbit Tanpa Ragu." },
  { "en": "Apa Itu Self Publishing?", "id": "Menerbitkan Karya Sendiri Tanpa Penerbit Mayor." },
  { "en": "Kenapa Penulis Harus Berani Dikritik?", "id": "Kritik Membangun Kualitas Tulisan Kedepan." },
  { "en": "Bagaimana Cara Berani Melukis?", "id": "Jangan Takut Menggoreskan Kuas Di Kanvas." },
  { "en": "Apa Itu Seni Abstrak?", "id": "Seni Tanpa Bentuk Yang Jelas." },
  { "en": "Kenapa Seni Abstrak Butuh Keberanian?", "id": "Berani Mengekspresikan Rasa Tanpa Logika Visual." },
  { "en": "Bagaimana Cara Menolak Undangan Nikah?", "id": "Kirim Hadiah Dan Ucapan Lewat Pesan." },
  { "en": "Apa Itu Rasa Bersalah Sosial?", "id": "Merasa Tidak Enak Karena Menolak Ajakan." },
  { "en": "Bagaimana Cara Keluar Dari Grup Whatsapp?", "id": "Pamit Sopan Lalu Tekan Keluar." },
  { "en": "Apa Resiko Keluar Grup Keluarga?", "id": "Bisa Menjadi Bahan Pembicaraan Saudara." },
  { "en": "Bagaimana Menghadapi Pertanyaan Kapan Lulus?", "id": "Jawab Saja Doakan Secepatnya Selesai." },
  { "en": "Apa Itu Krisis Eksistensial?", "id": "Mempertanyakan Arti Keberadaan Diri Sendiri." },
  { "en": "Apa Itu Nihilisme Optimis?", "id": "Hidup Tak Bermakna Jadi Ciptakan Sendiri." },
  { "en": "Bagaimana Menemukan Makna Hidup?", "id": "Cari Hal Yang Membuatmu Rela Berkorban." },
  { "en": "Apa Itu Logoterapi?", "id": "Terapi Fokus Pada Pencarian Makna Hidup." },
  { "en": "Siapa Penemu Logoterapi?", "id": "Viktor Frankl." },
  { "en": "Apa Pesan Utama Viktor Frankl?", "id": "Manusia Bisa Bertahan Jika Punya Tujuan." },
  { "en": "Bagaimana Cara Berani Donor Darah?", "id": "Jangan Lihat Jarum Saat Ditusuk." },
  { "en": "Apa Manfaat Donor Darah Bagi Mental?", "id": "Merasa Bahagia Bisa Menolong Nyawa Orang." },
  { "en": "Apa Itu Takut Dokter (Iatrophobia)?", "id": "Cemas Berlebihan Saat Mengunjungi Dokter." },
  { "en": "Bagaimana Cara Menghadapi Operasi Besar?", "id": "Percayakan Pada Tim Medis Dan Berdoa." },
  { "en": "Apa Itu Surat Wasiat?", "id": "Pesan Terakhir Sebelum Meninggal Dunia." },
  { "en": "Kapan Harus Membuat Surat Wasiat?", "id": "Secepatnya Saat Sudah Memiliki Aset." },
  { "en": "Apa Itu Keberanian Mengasuh Anak?", "id": "Berani Mendidik Anak Sesuai Zaman." },
  { "en": "Bagaimana Menghadapi Tantrum Anak Di Umum?", "id": "Tetap Tenang Dan Jangan Terbawa Emosi." },
  { "en": "Apa Itu Disiplin Positif?", "id": "Mendidik Tanpa Kekerasan Dan Hukuman Fisik." },
  { "en": "Bagaimana Cara Meminta Maaf Pada Anak?", "id": "Akui Kesalahan Orang Tua Secara Terbuka." },
  { "en": "Kenapa Orang Tua Harus Minta Maaf?", "id": "Mengajarkan Anak Tentang Tanggung Jawab." },
  { "en": "Apa Itu Generasi Alpha?", "id": "Anak Yang Lahir Di Era Digital." },
  { "en": "Tantangan Mengasuh Generasi Alpha?", "id": "Paparan Gadget Dan Informasi Sangat Cepat." },
  { "en": "Bagaimana Membatasi Screen Time Anak?", "id": "Ajak Main Di Luar Rumah." },
  { "en": "Apa Itu Keberanian Berubah Pikiran?", "id": "Mengakui Bahwa Pendapat Lama Kita Salah." },
  { "en": "Apa Tanda Orang Cerdas?", "id": "Berani Mengubah Opini Saat Ada Data." },
  { "en": "Apa Itu Dogmatisme?", "id": "Kaku Memegang Keyakinan Tanpa Bukti." },
  { "en": "Bagaimana Cara Berani Siaran Langsung?", "id": "Anggap Sedang Video Call Dengan Teman." },
  { "en": "Apa Kunci Live Streaming Menarik?", "id": "Interaksi Dengan Penonton Di Kolom Chat." },
  { "en": "Bagaimana Mengatasi Komentar Spam?", "id": "Abaikan Atau Blokir Pengguna Tersebut." },
  { "en": "Apa Itu Podcast?", "id": "Siaran Audio Digital Yang Bisa Diunduh." },
  { "en": "Bagaimana Cara Memulai Podcast?", "id": "Rekam Suara Pakai Ponsel Dan Unggah." },
  { "en": "Apa Itu Keberanian Suara?", "id": "Berani Menyampaikan Gagasan Lewat Audio." },
  { "en": "Bagaimana Cara Menolak Teman Meminjam Barang?", "id": "Maaf Barang Ini Sedang Saya Pakai." },
  { "en": "Kenapa Meminjamkan Barang Pribadi Beresiko?", "id": "Barang Bisa Rusak Atau Hilang." },
  { "en": "Apa Itu Asuransi Kendaraan?", "id": "Perlindungan Keuangan Untuk Kerusakan Mobil." },
  { "en": "Kenapa Klaim Asuransi Butuh Keberanian?", "id": "Harus Berani Mengurus Berkas Yang Ribet." },
  { "en": "Bagaimana Cara Mengurus KTP Hilang?", "id": "Lapor Polisi Dan Ke Dinas Kependudukan." },
  { "en": "Apa Itu Birokrasi?", "id": "Sistem Administrasi Pemerintahan Yang Kompleks." },
  { "en": "Bagaimana Menghadapi Petugas Galak?", "id": "Tetap Sopan Dan Tanya Sesuai Prosedur." },
  { "en": "Apa Itu Calo?", "id": "Perantara Ilegal Dalam Pengurusan Dokumen." },
  { "en": "Kenapa Harus Berani Menolak Calo?", "id": "Mendukung Sistem Pemerintahan Yang Bersih." },
  { "en": "Bagaimana Cara Mengurus Paspor Sendiri?", "id": "Daftar Online Dan Datang Sesuai Jadwal." },
  { "en": "Apa Itu Wawancara Paspor?", "id": "Tanya Jawab Tujuan Ke Luar Negeri." },
  { "en": "Bagaimana Jawab Pertanyaan Imigrasi?", "id": "Jawab Jujur Dan Tunjukkan Tiket Pulang." },
  { "en": "Apa Itu Deportasi?", "id": "Dipulangkan Paksa Dari Negara Lain." },
  { "en": "Bagaimana Menghindari Masalah Imigrasi?", "id": "Jangan Melebihi Batas Izin Tinggal." },
  { "en": "Apa Itu Overstay?", "id": "Tinggal Melebihi Batas Waktu Visa." },
  { "en": "Bagaimana Cara Berani Naik Roller Coaster?", "id": "Teriak Sekencangnya Untuk Melepas Rasa Takut." },
  { "en": "Kenapa Orang Suka Wahana Ekstrem?", "id": "Sensasi Adrenalin Yang Menyenangkan." },
  { "en": "Apa Itu Bungy Jumping?", "id": "Melompat Dari Ketinggian Dengan Tali Karet." },
  { "en": "Apa Persiapan Mental Bungy Jumping?", "id": "Jangan Lihat Bawah Langsung Lompat." },
  { "en": "Apa Itu Skydiving?", "id": "Terjun Payung Dari Pesawat Terbang." },
  { "en": "Bagaimana Rasanya Jatuh Bebas?", "id": "Seperti Melayang Di Atas Angin Kencang." },
  { "en": "Apa Itu Paragliding?", "id": "Terbang Menggunakan Layar Parasut Dari Bukit." },
  { "en": "Apa Resiko Olahraga Udara?", "id": "Sangat Bergantung Pada Kondisi Cuaca." },
  { "en": "Bagaimana Cara Berani Menyelam Laut Dalam?", "id": "Ambil Sertifikasi Selam Yang Resmi." },
  { "en": "Apa Itu Dekompresi?", "id": "Penyakit Akibat Naik Ke Permukaan Cepat." },
  { "en": "Bagaimana Mencegah Dekompresi?", "id": "Naik Perlahan Dan Lakukan Safety Stop." },
  { "en": "Apa Itu Hiu Di Laut?", "id": "Predator Laut Yang Jarang Menyerang Manusia." },
  { "en": "Bagaimana Jika Bertemu Hiu?", "id": "Tetap Tenang Dan Jangan Gerakan Tiba-tiba." },
  { "en": "Apa Itu Keberanian Kuliner?", "id": "Berani Mencoba Makanan Aneh Dan Asing." },
  { "en": "Bagaimana Cara Makan Sashimi?", "id": "Makan Ikan Mentah Dengan Kecap Asin." },
  { "en": "Apa Resiko Makan Makanan Mentah?", "id": "Bisa Sakit Perut Jika Tidak Higienis." },
  { "en": "Apa Itu Makanan Pedas Ekstrem?", "id": "Makanan Dengan Tingkat Cabai Sangat Tinggi." },
  { "en": "Bagaimana Mengatasi Kepedasan?", "id": "Minum Susu Atau Makan Roti." },
  { "en": "Kenapa Air Tidak Mempan Pedas?", "id": "Air Hanya Menyebarkan Minyak Cabai." },
  { "en": "Apa Itu Durian?", "id": "Raja Buah Dengan Bau Menyengat." },
  { "en": "Kenapa Orang Bule Takut Durian?", "id": "Baunya Dianggap Seperti Kaus Kaki Busuk." },
  { "en": "Bagaimana Cara Membuka Durian?", "id": "Belah Mengikuti Garis Alur Duri." },
  { "en": "Apa Itu Natto?", "id": "Kedelai Fermentasi Jepang Yang Berlendir." },
  { "en": "Bagaimana Cara Makan Natto?", "id": "Aduk Sampai Berbusa Lalu Makan." },
  { "en": "Apa Itu Keberanian Fashion?", "id": "Berani Pakai Baju Yang Tidak Umum." },
  { "en": "Bagaimana Cara Pakai Baju Neon?", "id": "Padukan Dengan Warna Netral Lainnya." },
  { "en": "Apa Itu Gaya Vintage?", "id": "Memakai Baju Model Jadul Era Dulu." },
  { "en": "Dimana Beli Baju Vintage?", "id": "Di Toko Barang Bekas Atau Thrift." },
  { "en": "Apa Itu Thrifting?", "id": "Berburu Barang Bekas Berkualitas." },
  { "en": "Kenapa Thrifting Butuh Kejelian?", "id": "Harus Cek Cacat Pada Pakaian." },
  { "en": "Bagaimana Cara Mencuci Baju Bekas?", "id": "Rendam Air Panas Dan Disinfektan." },
  { "en": "Apa Itu Upcycling?", "id": "Mengubah Barang Bekas Jadi Baru Lagi." },
  { "en": "Bagaimana Cara Berani Potong Rambut Pendek?", "id": "Yakin Bahwa Rambut Akan Tumbuh Lagi." },
  { "en": "Apa Itu Gaya Rambut Botak?", "id": "Mencukur Habis Rambut Di Kepala." },
  { "en": "Apakah Wanita Boleh Botak?", "id": "Boleh Saja Itu Pilihan Gaya Pribadi." },
  { "en": "Apa Itu Mewarnai Rambut?", "id": "Mengubah Warna Rambut Dengan Bahan Kimia." },
  { "en": "Apa Resiko Bleaching Rambut?", "id": "Rambut Bisa Menjadi Kering Dan Rusak." },
  { "en": "Apa Itu Gymtimidation?", "id": "Rasa Takut Pemula Di Tempat Gym." },
  { "en": "Bagaimana Mengatasi Takut Ke Gym?", "id": "Pakai Headphone Dan Fokus Latihan Sendiri." },
  { "en": "Apa Itu Pelatih Pribadi (Personal Trainer)?", "id": "Orang Yang Membantu Program Latihan Fisik." },
  { "en": "Kenapa Sewa Pelatih Pribadi Membantu Mental?", "id": "Kita Jadi Tahu Cara Pakai Alat." },
  { "en": "Bagaimana Cara Komplain Makanan Restoran?", "id": "Panggil Pelayan Dan Bicara Dengan Sopan." },
  { "en": "Apakah Boleh Mengembalikan Makanan Basi?", "id": "Sangat Boleh Itu Hak Konsumen." },
  { "en": "Apa Itu Hak Konsumen?", "id": "Hak Mendapat Layanan Sesuai Standar." },
  { "en": "Bagaimana Menghadapi Pelayan Kasar?", "id": "Tetap Tenang Dan Minta Bicara Manajer." },
  { "en": "Apa Itu Buku Keluhan?", "id": "Tempat Menulis Kritik Untuk Perusahaan." },
  { "en": "Bagaimana Cara Berani Naik Bus Umum?", "id": "Pelajari Rute Dan Siapkan Kartu Uang." },
  { "en": "Apa Itu Copet?", "id": "Pencuri Yang Mengambil Barang Diam Diam." },
  { "en": "Bagaimana Menghindari Copet Di Bus?", "id": "Peluk Tas Di Bagian Depan Dada." },
  { "en": "Apa Itu Pelecehan Di Transportasi Umum?", "id": "Sentuhan Fisik Tanpa Izin Di Kendaraan." },
  { "en": "Bagaimana Jika Mengalami Pelecehan?", "id": "Teriak Keras Dan Minta Tolong Supir." },
  { "en": "Apa Itu Kesatria Papan Ketik (Keyboard Warrior)?", "id": "Berani Menghujat Hanya Di Dunia Maya." },
  { "en": "Kenapa Hujatan Online Itu Pengecut?", "id": "Karena Bersembunyi Di Balik Akun Palsu." },
  { "en": "Apa Itu Anonimitas Internet?", "id": "Menyembunyikan Identitas Asli Di Online." },
  { "en": "Bagaimana Menghadapi Hujatan Viral?", "id": "Matikan Notifikasi Dan Jauhi Gadget." },
  { "en": "Apa Itu Doxing?", "id": "Menyebar Data Pribadi Orang Di Internet." },
  { "en": "Bagaimana Mencegah Doxing?", "id": "Jangan Pasang Alamat Di Media Sosial." },
  { "en": "Apa Itu Hubungan Jarak Jauh (LDR)?", "id": "Hubungan Asmara Terpisah Jarak Geografis." },
  { "en": "Apa Tantangan Utama LDR?", "id": "Rasa Curiga Dan Kesepian." },
  { "en": "Bagaimana Cara Berani LDR?", "id": "Bangun Kepercayaan Dan Komunikasi Rutin." },
  { "en": "Apa Itu Video Call?", "id": "Panggilan Tatap Muka Lewat Layar." },
  { "en": "Kenapa Video Call Penting Untuk LDR?", "id": "Melihat Wajah Mengurangi Rasa Rindu." },
  { "en": "Bagaimana Jika Pacar LDR Selingkuh?", "id": "Akhiri Hubungan Dan Fokus Diri Sendiri." },
  { "en": "Apa Itu Glossophobia?", "id": "Fobia Bicara Di Depan Banyak Orang." },
  { "en": "Bagaimana Mengatasi Tangan Dingin?", "id": "Gosokkan Kedua Tangan Agar Hangat." },
  { "en": "Apa Itu Mikrofon?", "id": "Alat Pengeras Suara." },
  { "en": "Bagaimana Cara Pegang Mikrofon?", "id": "Jangan Menutupi Kepala Mikrofon Dengan Tangan." },
  { "en": "Apa Itu Tes Suara (Check Sound)?", "id": "Memastikan Suara Terdengar Jelas Sebelum Mulai." },
  { "en": "Bagaimana Mengatasi Umpan Balik Audio (Feedback)?", "id": "Jauhkan Mikrofon Dari Speaker." },
  { "en": "Apa Itu Penumpang Gelap Kerja Kelompok?", "id": "Teman Yang Tidak Kerja Tapi Numpang Nama." },
  { "en": "Bagaimana Menghadapi Teman Malas?", "id": "Beri Tugas Spesifik Dan Tenggat Waktu." },
  { "en": "Bagaimana Jika Teman Tetap Malas?", "id": "Lapor Guru Atau Dosen Dengan Bukti." },
  { "en": "Apa Itu Entomophobia?", "id": "Rasa Takut Berlebihan Pada Serangga." },
  { "en": "Bagaimana Cara Berani Pegang Cacing?", "id": "Gunakan Sarung Tangan Karet Tebal." },
  { "en": "Apa Itu Terapi Alam?", "id": "Menyembuhkan Stres Dengan Masuk Hutan." },
  { "en": "Bagaimana Cara Berani Kemah Sendiri?", "id": "Pilih Lokasi Perkemahan Resmi Yang Ramai." },
  { "en": "Apa Itu Api Unggun?", "id": "Api Terbuka Untuk Menghangatkan Badan." },
  { "en": "Bagaimana Cara Mematikan Api Unggun?", "id": "Siram Air Dan Timbun Dengan Tanah." },
  { "en": "Apa Itu Sampah Organik?", "id": "Sampah Sisa Makanan Yang Bisa Busuk." },
  { "en": "Apa Itu Sampah Anorganik?", "id": "Plastik Dan Logam Yang Sulit Terurai." },
  { "en": "Kenapa Harus Bawa Turun Sampah?", "id": "Menjaga Alam Tetap Bersih Dan Lestari." },
  { "en": "Apa Itu Prinsip 'Leave No Trace'?", "id": "Jangan Tinggalkan Jejak Apapun Di Alam." },
  { "en": "Bagaimana Cara Berani Menagih Janji?", "id": "Ingatkan Dengan Bahasa Halus Tapi Tegas." },
  { "en": "Apa Itu Janji Manis Politisi?", "id": "Janji Kampanye Yang Sering Tidak ditepati." },
  { "en": "Bagaimana Menjadi Pemilih Cerdas?", "id": "Cek Rekam Jejak Calon Pemimpin." },
  { "en": "Apa Itu Golongan Putih (Golput)?", "id": "Memilih Untuk Tidak Memilih Dalam Pemilu." },
  { "en": "Kenapa Memilih Itu Penting?", "id": "Menentukan Nasib Bangsa Lima Tahun Depan." },
  { "en": "Apa Itu Debat Kandidat?", "id": "Adu Gagasan Antara Calon Pemimpin." },
  { "en": "Bagaimana Cara Menilai Debat?", "id": "Lihat Solusi Nyata Bukan Serangan Personal." },
  { "en": "Apa Itu Serangan Fajar?", "id": "Suap Uang Menjelang Hari Pemilihan." },
  { "en": "Bagaimana Menolak Politik Uang?", "id": "Ambil Uangnya Jangan Pilih Orangnya." },
  { "en": "Apa Itu Integritas Pemilih?", "id": "Memilih Sesuai Hati Nurani Tanpa Bayaran." },
  { "en": "Bagaimana Cara Berani Jadi Ketua Kelas?", "id": "Ajukan Diri Saat Pemilihan Berlangsung." },
  { "en": "Apa Tugas Ketua Kelas?", "id": "Menjadi Jembatan Antara Siswa Dan Guru." },
  { "en": "Bagaimana Mengatur Teman Yang Ribut?", "id": "Tegur Dengan Suara Lantang Tapi Sopan." },
  { "en": "Apa Itu Piket Kelas?", "id": "Jadwal Membersihkan Ruang Kelas Secara Giliran." },
  { "en": "Bagaimana Menghadapi Teman Bolos Piket?", "id": "Catat Namanya Dan Laporkan Ke Guru." },
  { "en": "Apa Itu Bullying Fisik?", "id": "Memukul Atau Mendorong Teman." },
  { "en": "Apa Itu Bullying Verbal?", "id": "Mengejek Atau Memberi Nama Julukan Buruk." },
  { "en": "Apa Itu Bullying Relasional?", "id": "Mengucilkan Teman Dari Pergaulan." },
  { "en": "Bagaimana Membantu Korban Bullying?", "id": "Ajak Bicara Dan Temani Dia." },
  { "en": "Apa Itu Guru Bimbingan Konseling (BK)?", "id": "Guru Tempat Curhat Masalah Siswa." },
  { "en": "Kenapa Siswa Takut Masuk Ruang BK?", "id": "Sering Dianggap Tempat Siswa Nakal." },
  { "en": "Bagaimana Mengubah Citra BK?", "id": "Jadikan Tempat Konsultasi Karir Yang Asik." },
  { "en": "Apa Itu Jurusan Kuliah?", "id": "Bidang Studi Spesifik Di Universitas." },
  { "en": "Bagaimana Berani Pilih Jurusan Beda?", "id": "Ikuti Minat Bakat Bukan Ikut Teman." },
  { "en": "Apa Resiko Salah Jurusan?", "id": "Kuliah Terasa Berat Dan Tidak Semangat." },
  { "en": "Bagaimana Jika Orang Tua Memaksa Jurusan?", "id": "Berikan Data Prospek Karir Pilihanmu." },
  { "en": "Apa Itu Beasiswa?", "id": "Bantuan Biaya Pendidikan Untuk Siswa Berprestasi." },
  { "en": "Bagaimana Cara Dapat Beasiswa?", "id": "Jaga Nilai Dan Aktif Berorganisasi." },
  { "en": "Apa Itu Surat Motivasi Beasiswa?", "id": "Esai Alasan Layak Menerima Beasiswa." },
  { "en": "Bagaimana Menulis Esai Yang Bagus?", "id": "Ceritakan Perjuangan Hidup Yang Menginspirasi." },
  { "en": "Apa Itu Wawancara Beasiswa?", "id": "Tanya Jawab Dengan Pemberi Dana." },
  { "en": "Tips Lolos Wawancara Beasiswa?", "id": "Tunjukkan Kontribusi Untuk Masyarakat Nantinya." },
  { "en": "Apa Itu Pertukaran Pelajar?", "id": "Belajar Di Sekolah Luar Negeri Sementara." },
  { "en": "Apa Manfaat Pertukaran Pelajar?", "id": "Meluaskan Wawasan Dan Jaringan Internasional." },
  { "en": "Bagaimana Cara Berani Tinggal Di Asrama?", "id": "Buka Diri Dan Kenalan Dengan Tetangga." },
  { "en": "Apa Itu Teman Sekamar (Roommate)?", "id": "Orang Yang Berbagi Kamar Dengan Kita." },
  { "en": "Bagaimana Mengatasi Konflik Teman Sekamar?", "id": "Buat Jadwal Kebersihan Bersama." },
  { "en": "Apa Itu Privasi Di Asrama?", "id": "Menghormati Barang Dan Waktu Teman." },
  { "en": "Apa Itu Makanan Kantin?", "id": "Makanan Murah Di Lingkungan Sekolah." },
  { "en": "Bagaimana Jika Uang Saku Habis?", "id": "Cari Kerja Paruh Waktu Atau Puasa." },
  { "en": "Apa Itu Kerja Part Time?", "id": "Kerja Dengan Jam Singkat Untuk Mahasiswa." },
  { "en": "Apa Manfaat Kerja Part Time?", "id": "Dapat Uang Tambahan Dan Pengalaman." },
  { "en": "Bagaimana Mengatur Waktu Kuliah Kerja?", "id": "Prioritaskan Tugas Kuliah Di Atas Kerja." },
  { "en": "Apa Itu Magang (Internship)?", "id": "Praktek Kerja Di Perusahaan Nyata." },
  { "en": "Kenapa Magang Itu Penting?", "id": "Gerbang Awal Menuju Dunia Profesional." },
  { "en": "Bagaimana Cara Berani Bertanya Saat Magang?", "id": "Catat Pertanyaan Dan Tanya Saat Senggang." },
  { "en": "Apa Itu Mentor Magang?", "id": "Karyawan Senior Pembimbing Anak Magang." },
  { "en": "Bagaimana Menjaga Hubungan Dengan Mentor?", "id": "Traktir Kopi Dan Ucapkan Terima Kasih." },
  { "en": "Apa Itu Laporan Magang?", "id": "Tulisan Hasil Kegiatan Selama Bekerja." },
  { "en": "Bagaimana Presentasi Laporan Magang?", "id": "Fokus Pada Apa Yang Sudah Dipelajari." },
  { "en": "Apa Itu Networking Acara Kampus?", "id": "Mencari Kenalan Di Seminar Universitas." },
  { "en": "Bagaimana Cara Tukar Kartu Nama?", "id": "Berikan Dengan Dua Tangan Sambil Senyum." },
  { "en": "Apa Itu LinkedIn Untuk Mahasiswa?", "id": "Profil Profesional Untuk Memamerkan Prestasi." },
  { "en": "Apa Itu Phobia Sosial (Social Anxiety)?", "id": "Ketakutan Ekstrem Dalam Situasi Sosial." },
  { "en": "Bagaimana Cara Berani Datang Ke Pesta Sendirian?", "id": "Datang Awal Dan Sapa Tuan Rumah." },
  { "en": "Apa Itu 'Small Talk' (Basa Basi)?", "id": "Percakapan Ringan Pembuka Hubungan." },
  { "en": "Bagaimana Mengakhiri Percakapan Yang Membosankan?", "id": "Izin Ke Toilet Atau Ambil Minum." },
  { "en": "Apa Itu Ketakutan Menjadi Tua (Gerascophobia)?", "id": "Cemas Berlebihan Terhadap Proses Penuaan." },
  { "en": "Bagaimana Cara Menerima Kerutan Wajah?", "id": "Anggap Sebagai Tanda Pengalaman Hidup." },
  { "en": "Apa Itu Krisis Identitas?", "id": "Kebingungan Tentang Siapa Diri Sebenarnya." },
  { "en": "Bagaimana Cara Berani Memakai Baju Cerah?", "id": "Mulai Dari Aksesoris Kecil Dulu." },
  { "en": "Apa Itu Rasa Bersalah Ibu Bekerja (Mom Guilt)?", "id": "Merasa Salah Karena Meninggalkan Anak." },
  { "en": "Bagaimana Mengatasi Rasa Bersalah Ibu Bekerja?", "id": "Fokus Kualitas Waktu Bukan Kuantitas." },
  { "en": "Apa Itu Ayah Yang Hadir (Present Father)?", "id": "Ayah Yang Terlibat Emosi Anak." },
  { "en": "Bagaimana Cara Berani Minta Cuti Panjang?", "id": "Ajukan Jauh Hari Dengan Alasan Jelas." },
  { "en": "Apa Itu Cuti Sabatikal (Sabbatical Leave)?", "id": "Cuti Panjang Untuk Pengembangan Diri." },
  { "en": "Bagaimana Cara Berani Resign Tanpa Pekerjaan Baru?", "id": "Pastikan Tabungan Cukup Enam Bulan." },
  { "en": "Apa Itu Pesangon?", "id": "Uang Kompensasi Saat Berhenti Kerja." },
  { "en": "Bagaimana Cara Negosiasi Pesangon?", "id": "Cek Aturan Hukum Dan Bicara Hrd." },
  { "en": "Apa Itu Bekerja Sesuai Renjana (Passion)?", "id": "Kerja Berdasarkan Hal Yang Disukai." },
  { "en": "Apakah Harus Mengikuti Passion?", "id": "Tidak, Yang Penting Bisa Menghidupi." },
  { "en": "Apa Itu Pekerjaan Sampingan (Side Hustle)?", "id": "Bisnis Tambahan Di Luar Jam Kantor." },
  { "en": "Bagaimana Cara Berani Jualan Online?", "id": "Posting Foto Produk Di Status Wa." },
  { "en": "Apa Resiko Barang Hilang Di Ekspedisi?", "id": "Ganti Rugi Ke Pembeli Atau Klaim." },
  { "en": "Bagaimana Menghadapi Pelanggan Yang Minta Retur?", "id": "Cek Syarat Ketentuan Dan Proses." },
  { "en": "Apa Itu Ulasan Bintang Satu?", "id": "Penilaian Buruk Dari Pelanggan Kecewa." },
  { "en": "Bagaimana Merespon Ulasan Buruk?", "id": "Minta Maaf Dan Tawarkan Solusi." },
  { "en": "Apa Itu Influencer Mikro?", "id": "Pemengaruh Dengan Pengikut Sedikit Tapi Setia." },
  { "en": "Bagaimana Cara Dapat Endorse?", "id": "Tawarkan Kerjasama Ke Brand Kecil." },
  { "en": "Apa Itu Proposal Kerjasama?", "id": "Dokumen Penawaran Bisnis Antar Pihak." },
  { "en": "Bagaimana Cara Kirim Email Dingin (Cold Email)?", "id": "Subjek Menarik Dan Isi Singkat." },
  { "en": "Apa Itu Spam Folder?", "id": "Tempat Email Sampah Masuk Otomatis." },
  { "en": "Bagaimana Agar Email Tidak Masuk Spam?", "id": "Hindari Kata Kata Promosi Berlebihan." },
  { "en": "Apa Itu Nomophobia?", "id": "Takut Tidak Memegang Ponsel." },
  { "en": "Bagaimana Mengatasi Kecanduan Ponsel?", "id": "Taruh Hp Di Ruangan Lain." },
  { "en": "Apa Itu Layar Biru (Blue Light)?", "id": "Cahaya Gadget Yang Mengganggu Tidur." },
  { "en": "Bagaimana Cara Tidur Tanpa Hp?", "id": "Baca Buku Fisik Sebelum Tidur." },
  { "en": "Apa Itu Alarm Bangun Pagi?", "id": "Alat Pembangun Tidur Sesuai Waktu." },
  { "en": "Kenapa Kita Suka Menekan Tombol Snooze?", "id": "Karena Belum Siap Menghadapi Hari." },
  { "en": "Bagaimana Cara Langsung Bangun?", "id": "Hitung Mundur Lima Empat Tiga Dua Satu." },
  { "en": "Apa Itu Sarapan Sehat?", "id": "Makanan Bergizi Untuk Memulai Hari." },
  { "en": "Kenapa Melewatkan Sarapan Bikin Lemas?", "id": "Gula Darah Turun Drastis Pagi Hari." },
  { "en": "Apa Itu Bekal Kantor?", "id": "Makanan Siang Yang Dibawa Dari Rumah." },
  { "en": "Apa Itu Pijat Refleksi?", "id": "Pijatan Titik Saraf Di Kaki." },
  { "en": "Kenapa Pijat Sakit Tapi Enak?", "id": "Melancarkan Peredaran Darah Yang Sumbat." },
  { "en": "Apa Itu Akupunktur?", "id": "Tusuk Jarum Halus Untuk Kesehatan." },
  { "en": "Apakah Akupunktur Sakit?", "id": "Sedikit Seperti Digigit Semut Saja." },
  { "en": "Apa Itu Bekam?", "id": "Mengeluarkan Darah Kotor Dengan Kop." },
  { "en": "Bagaimana Cara Berani Bekam?", "id": "Yakinkan Diri Bahwa Itu Menyehatkan." },
  { "en": "Apa Itu Donor Organ?", "id": "Menyumbangkan Organ Tubuh Setelah Meninggal." },
  { "en": "Kenapa Donor Organ Butuh Keberanian Besar?", "id": "Karena Menyangkut Tubuh Sendiri Pasca Mati." },
  { "en": "Bagaimana Cara Daftar Donor Mata?", "id": "Hubungi Bank Mata Di Kota Anda." },
  { "en": "Apa Itu Bank Darah?", "id": "Tempat Penyimpanan Stok Darah Donor." },
  { "en": "Apa Itu Golongan Darah Langka?", "id": "Tipe Darah Yang Sulit Ditemukan." },
  { "en": "Apa Itu Rhesus Negatif?", "id": "Jenis Protein Darah Yang Jarang Ada." },
  { "en": "Bagaimana Jika Butuh Darah Langka?", "id": "Hubungi Komunitas Donor Rhesus Negatif." },
  { "en": "Apa Itu Keberanian Mengendarai Motor Besar (Moge)?", "id": "Berani Mengendalikan Mesin Berat Dan Cepat." },
  { "en": "Apa Resiko Naik Motor Besar?", "id": "Sulit Manuver Di Jalan Macet." },
  { "en": "Apa Itu Touring Motor?", "id": "Perjalanan Jauh Berkelompok Naik Motor." },
  { "en": "Bagaimana Cara Berani Touring Malam?", "id": "Pastikan Lampu Terang Dan Fisik Segar." },
  { "en": "Apa Itu Begal Motor?", "id": "Perampok Jalanan Yang Mengincar Motor." },
  { "en": "Bagaimana Menghindari Rute Rawan Begal?", "id": "Lewat Jalan Ramai Dan Terang." },
  { "en": "Apa Itu Helm Standar Nasional Indonesia (SNI)?", "id": "Pelindung Kepala Yang Teruji Aman." },
  { "en": "Kenapa Wajib Pakai Helm Klik?", "id": "Agar Helm Tidak Lepas Saat Jatuh." },
  { "en": "Apa Itu Jaket Pemotor (Biker Jacket)?", "id": "Pelindung Tubuh Dari Angin Dan Gesekan." },
  { "en": "Apa Itu Jas Hujan Ponco?", "id": "Jas Hujan Model Kelelawar Yang Berbahaya." },
  { "en": "Kenapa Ponco Berbahaya Di Motor?", "id": "Bisa Tersangkut Rantai Dan Roda." },
  { "en": "Apa Solusi Pengganti Ponco?", "id": "Gunakan Jas Hujan Setelan Baju Celana." },
  { "en": "Apa Itu Aquaplaning?", "id": "Ban Melayang Di Atas Genangan Air." },
  { "en": "Bagaimana Mengatasi Aquaplaning?", "id": "Jangan Rem Mendadak Dan Tahan Setir." },
  { "en": "Apa Itu Rem Abs (Anti Lock Braking System)?", "id": "Sistem Pengereman Agar Ban Tidak Terkunci." },
  { "en": "Bagaimana Cara Berani Offroad?", "id": "Siap Kotor Dan Jatuh Di Lumpur." },
  { "en": "Apa Itu Mobil Jip 4x4?", "id": "Mobil Penggerak Empat Roda Segala Medan." },
  { "en": "Bagaimana Cara Menggunakan Winch?", "id": "Tarik Kabel Baja Ke Pohon Kuat." },
  { "en": "Apa Itu Peta Digital?", "id": "Aplikasi Penunjuk Jalan Di Ponsel." },
  { "en": "Bagaimana Jika Sinyal Gps Hilang?", "id": "Gunakan Kompas Dan Peta Kertas." },
  { "en": "Apa Itu Titik Buta (Blind Spot)?", "id": "Area Yang Tidak Terlihat Di Kaca Spion." },
  { "en": "Bagaimana Cara Cek Blind Spot?", "id": "Tengok Kepala Sebentar Sebelum Belok." },
  { "en": "Apa Itu Klakson?", "id": "Alat Isyarat Suara Kendaraan." },
  { "en": "Kapan Boleh Membunyikan Klakson?", "id": "Saat Memberi Peringatan Bahaya." },
  { "en": "Apa Itu Lampu Sein?", "id": "Lampu Tanda Belok Kiri Kanan." },
  { "en": "Kenapa Ibu Ibu Sering Salah Sein?", "id": "Stereotip Lupa Mematikan Lampu Sein." },
  { "en": "Bagaimana Menghadapi Pengendara Salah Sein?", "id": "Jaga Jarak Dan Jangan Marah." },
  { "en": "Apa Itu Road Rage (Emosi Jalanan)?", "id": "Marah Berlebihan Saat Mengemudi." },
  { "en": "Bagaimana Meredam Road Rage?", "id": "Tarik Napas Dan Biarkan Orang Lewat." },
  { "en": "Apa Itu Dashcam?", "id": "Kamera Perekam Perjalanan Di Mobil." },
  { "en": "Apa Manfaat Dashcam?", "id": "Bukti Video Jika Terjadi Kecelakaan." },
  { "en": "Bagaimana Cara Klaim Asuransi Mobil?", "id": "Foto Bukti Kerusakan Dan Lapor Segera." },
  { "en": "Apa Itu Bengkel Rekanan?", "id": "Bengkel Yang Kerjasama Dengan Asuransi." },
  { "en": "Apa Itu Resiko Sendiri (Own Risk)?", "id": "Biaya Administrasi Per Kejadian Klaim." },
  { "en": "Bagaimana Cara Berani Naik Transportasi Online?", "id": "Bagikan Lokasi Perjalanan Ke Keluarga." },
  { "en": "Apa Itu Fitur Keselamatan Aplikasi?", "id": "Tombol Darurat Di Aplikasi Ojek Online." },
  { "en": "Apa Itu Gephyrophobia?", "id": "Ketakutan Berlebihan Saat Melewati Jembatan." },
  { "en": "Bagaimana Cara Berani Lewat Jembatan?", "id": "Fokus Pada Ujung Jalan Bukan Bawah." },
  { "en": "Apa Itu Bathmophobia?", "id": "Rasa Takut Terhadap Tangga Atau Turunan." },
  { "en": "Bagaimana Cara Aman Turun Tangga?", "id": "Pegang Susuran Tangga Dengan Erat." },
  { "en": "Apa Itu Keberanian Mengganti Tabung Gas?", "id": "Berani Memasang Regulator Gas Elpiji." },
  { "en": "Apa Tanda Tabung Gas Bocor?", "id": "Bau Menyengat Dan Suara Mendesis." },
  { "en": "Bagaimana Jika Gas Bocor?", "id": "Bawa Tabung Ke Ruang Terbuka Segera." },
  { "en": "Apa Itu Korsleting Listrik?", "id": "Hubungan Arus Pendek Yang Memicu Api." },
  { "en": "Bagaimana Cara Mengganti Lampu Bohlam?", "id": "Matikan Saklar Dulu Lalu Putar Lampu." },
  { "en": "Apa Itu Sekering Listrik?", "id": "Alat Pengaman Arus Listrik Di Rumah." },
  { "en": "Bagaimana Jika Listrik Padam Tiba Tiba?", "id": "Cek Meteran Dan Nyalakan Lilin." },
  { "en": "Apa Itu Keberanian Membunuh Kecoa?", "id": "Berani Menghadapi Serangga Hama Di Rumah." },
  { "en": "Bagaimana Cara Mengusir Tikus?", "id": "Gunakan Perangkap Atau Lem Tikus." },
  { "en": "Apa Itu Katsaridaphobia?", "id": "Ketakutan Ekstrem Terhadap Kecoa." },
  { "en": "Bagaimana Cara Mengurus Surat Izin Mengemudi (SIM)?", "id": "Ikuti Ujian Teori Dan Praktek Resmi." },
  { "en": "Apa Itu Ujian Praktek SIM C?", "id": "Tes Keterampilan Mengendarai Motor Di Rintangan." },
  { "en": "Kenapa Ujian SIM Sering Gagal?", "id": "Kurang Latihan Keseimbangan Dan Fokus." },
  { "en": "Apa Itu Calo SIM?", "id": "Jasa Pembuatan SIM Ilegal Tanpa Tes." },
  { "en": "Kenapa Harus Hindari Calo SIM?", "id": "Biaya Mahal Dan Tidak Terdata Sah." },
  { "en": "Bagaimana Cara Bayar Pajak Kendaraan?", "id": "Datang Ke Samsat Atau Bayar Online." },
  { "en": "Apa Itu Samsat (Sistem Administrasi Manunggal Satu Atap)?", "id": "Kantor Pengurusan Dokumen Kendaraan Bermotor." },
  { "en": "Apa Sangsi Telat Bayar Pajak?", "id": "Kena Denda Dan Bisa Ditilang Polisi." },
  { "en": "Bagaimana Menghadapi Razia Polisi?", "id": "Berhenti Dan Tunjukkan Surat Lengkap." },
  { "en": "Apa Itu Surat Tilang Biru?", "id": "Mengakui Kesalahan Dan Bayar Di Bank." },
  { "en": "Apa Itu Surat Tilang Merah?", "id": "Menolak Kesalahan Dan Ikut Sidang." },
  { "en": "Bagaimana Cara Berani Ikut Sidang Tilang?", "id": "Datang Ke Pengadilan Dan Tunggu Panggilan." },
  { "en": "Apa Itu Phasmophobia?", "id": "Ketakutan Berlebihan Terhadap Hantu." },
  { "en": "Bagaimana Mengatasi Takut Hantu?", "id": "Nyalakan Lampu Dan Berdoa Sesuai Agama." },
  { "en": "Apa Itu Ketindihan (Sleep Paralysis)?", "id": "Bangun Tapi Tubuh Tidak Bisa Gerak." },
  { "en": "Apakah Ketindihan Itu Gangguan Mistis?", "id": "Bukan, Itu Gangguan Pola Tidur." },
  { "en": "Bagaimana Cara Bangun Dari Ketindihan?", "id": "Coba Gerakkan Jari Kaki Kecil Dulu." },
  { "en": "Apa Itu Keberanian Membeli Kondom?", "id": "Berani Beli Alat Kontrasepsi Di Apotek." },
  { "en": "Kenapa Malu Beli Alat Kontrasepsi?", "id": "Takut Dihakimi Orang Di Kasir." },
  { "en": "Bagaimana Agar Tidak Malu Di Apotek?", "id": "Ingat Bahwa Itu Barang Kesehatan Legal." },
  { "en": "Apa Itu Pendidikan Seks (Sex Education)?", "id": "Pengetahuan Tentang Kesehatan Reproduksi." },
  { "en": "Kenapa Pendidikan Seks Itu Penting?", "id": "Mencegah Penyakit Dan Kehamilan Tidak Diinginkan." },
  { "en": "Bagaimana Cara Menolak Seks Bebas?", "id": "Katakan Tidak Sesuai Prinsip Hidup Saya." },
  { "en": "Apa Itu Penyakit Menular Seksual (PMS)?", "id": "Infeksi Akibat Hubungan Intim Tidak Aman." },
  { "en": "Bagaimana Cara Berani Tes HIV?", "id": "Datang Ke Klinik VCT Terdekat." },
  { "en": "Apa Itu VCT (Voluntary Counseling and Testing)?", "id": "Konseling Dan Tes HIV Sukarela." },
  { "en": "Apakah Hasil Tes HIV Rahasia?", "id": "Ya, Sangat Rahasia Dijamin Undang Undang." },
  { "en": "Apa Itu Keberanian Memakai Bikini?", "id": "Percaya Diri Dengan Tubuh Di Pantai." },
  { "en": "Apa Itu Selulit?", "id": "Guratan Lemak Di Bawah Kulit Paha." },
  { "en": "Apakah Selulit Itu Normal?", "id": "Sangat Normal Dimiliki Hampir Semua Wanita." },
  { "en": "Bagaimana Menghadapi Tatapan Orang?", "id": "Abaikan Dan Nikmati Liburan Anda." },
  { "en": "Apa Itu Pantai Nudis?", "id": "Pantai Khusus Tanpa Busana Di Luar Negeri." },
  { "en": "Apa Etika Di Pantai Nudis?", "id": "Dilarang Memotret Dan Menatap Berlebihan." },
  { "en": "Apa Itu Keberanian Menggunakan Sumpit?", "id": "Makan Pakai Alat Makan Asia Timur." },
  { "en": "Bagaimana Cara Belajar Sumpit?", "id": "Latihan Menjepit Kacang Atau Busa." },
  { "en": "Apa Itu Table Manner (Etika Makan)?", "id": "Aturan Sopan Santun Di Meja Makan." },
  { "en": "Bagaimana Cara Makan Steak Benar?", "id": "Potong Kecil Lalu Makan Satu Persatu." },
  { "en": "Apa Fungsi Serbet Di Paha?", "id": "Melindungi Celana Dari Tetesan Makanan." },
  { "en": "Bagaimana Jika Sendawa Tidak Sengaja?", "id": "Tutup Mulut Dan Ucapkan Maaf." },
  { "en": "Apa Itu Keberanian Memberi Tip?", "id": "Memberi Uang Tambahan Ke Pelayan." },
  { "en": "Apakah Wajib Memberi Tip?", "id": "Tidak Wajib Tapi Sangat Dihargai." },
  { "en": "Apa Itu Uang Servis (Service Charge)?", "id": "Biaya Layanan Yang Masuk Tagihan." },
  { "en": "Bagaimana Cara Berani Masuk Toko Mewah?", "id": "Jalan Tegak Dan Jangan Merasa Rendah." },
  { "en": "Apakah Boleh Lihat Tanpa Beli?", "id": "Boleh, Itu Hak Calon Pembeli." },
  { "en": "Bagaimana Menghadapi Pelayan Toko Judes?", "id": "Tetap Ramah Atau Pindah Toko Lain." },
  { "en": "Apa Itu Window Shopping?", "id": "Melihat Lihat Barang Tanpa Membeli." },
  { "en": "Apa Itu Impulsive Buying (Belanja Impulsif)?", "id": "Membeli Barang Tiba Tiba Tanpa Rencana." },
  { "en": "Bagaimana Mencegah Belanja Impulsif?", "id": "Tunggu Dua Puluh Empat Jam Dulu." },
  { "en": "Apa Itu Paylater (Bayar Nanti)?", "id": "Fitur Hutang Belanja Online." },
  { "en": "Apa Bahaya Menggunakan Paylater?", "id": "Menumpuk Hutang Konsumtif Berbunga Tinggi." },
  { "en": "Bagaimana Cara Menutup Akun Paylater?", "id": "Lunasi Tagihan Dan Hubungi Layanan Pelanggan." },
  { "en": "Apa Itu Skor Kredit (BI Checking)?", "id": "Riwayat Kelancaran Pembayaran Hutang Bank." },
  { "en": "Kenapa Skor Kredit Penting?", "id": "Menentukan Persetujuan Kredit Di Masa Depan." },
  { "en": "Bagaimana Cara Membersihkan Nama Di Bank?", "id": "Lunasi Semua Tunggakan Hutang Lama." },
  { "en": "Apa Itu Surat Lunas (Surat Keterangan Lunas)?", "id": "Bukti Hutang Sudah Dibayar Lunas." },
  { "en": "Bagaimana Cara Berani Minta Kenaikan Uang Saku?", "id": "Tunjukkan Prestasi Dan Kebutuhan Meningkat." },
  { "en": "Bagaimana Cara Berhemat Anak Kos?", "id": "Masak Nasi Sendiri Dan Beli Lauk." },
  { "en": "Apa Itu Magic Com?", "id": "Alat Penanak Nasi Listrik Serbaguna." },
  { "en": "Apa Resiko Makan Mie Instan Terus?", "id": "Kurang Gizi Dan Gangguan Pencernaan." },
  { "en": "Bagaimana Cara Cuci Baju Sendiri?", "id": "Pisahkan Baju Putih Dan Berwarna." },
  { "en": "Apa Itu Laundry Kiloan?", "id": "Jasa Cuci Baju Hitungan Berat." },
  { "en": "Bagaimana Jika Baju Hilang Di Laundry?", "id": "Klaim Ganti Rugi Sesuai Nota." },
  { "en": "Apa Itu Keberanian Potong Antrian?", "id": "Tindakan Tidak Terpuji Menyerobot Barisan." },
  { "en": "Bagaimana Menegur Penyerobot Antrian?", "id": "Maaf Antriannya Ada Di Belakang." },
  { "en": "Apa Itu Budaya Antri?", "id": "Kebiasaan Menunggu Giliran Dengan Tertib." },
  { "en": "Kenapa Orang Indonesia Susah Antri?", "id": "Kurang Kesadaran Dan Takut Kehabisan." },
  { "en": "Bagaimana Cara Berani Duduk Di Prioritas?", "id": "Duduk Saja Jika Kosong Tapi Waspada." },
  { "en": "Kapan Harus Berdiri Dari Kursi Prioritas?", "id": "Saat Ada Lansia Ibu Hamil Difabel." },
  { "en": "Apa Itu Difabel (Different Ability)?", "id": "Penyandang Disabilitas Atau Kebutuhan Khusus." },
  { "en": "Bagaimana Cara Membantu Orang Buta?", "id": "Tawarkan Lengan Anda Untuk Dipegang." },
  { "en": "Apa Itu Bahasa Isyarat?", "id": "Komunikasi Tangan Untuk Teman Tuli." },
  { "en": "Bagaimana Cara Belajar Bahasa Isyarat?", "id": "Ikuti Komunitas Tuli Atau Youtube." },
  { "en": "Apa Itu Keberanian Menjadi Relawan Bencana?", "id": "Berani Terjun Ke Lokasi Berbahaya." },
  { "en": "Apa Persiapan Jadi Relawan?", "id": "Fisik Kuat Dan Mental Baja." },
  { "en": "Apa Itu Dapur Umum?", "id": "Tempat Masak Massal Untuk Pengungsi." },
  { "en": "Bagaimana Cara Memasak Nasi Porsi Besar?", "id": "Gunakan Panci Raksasa Dan Aduk Terus." },
  { "en": "Apa Itu Trauma Healing?", "id": "Pemulihan Mental Korban Pasca Bencana." },
  { "en": "Bagaimana Cara Menghibur Anak Pengungsi?", "id": "Ajak Bernyanyi Dan Mendongeng." },
  { "en": "Apa Itu Keberanian Menjadi Saksi Nikah?", "id": "Siap Menjadi Penjamin Sahnya Pernikahan." },
  { "en": "Apa Syarat Jadi Saksi Nikah?", "id": "Pria Dewasa Berakal Dan Mengerti Agama." },
  { "en": "Bagaimana Jika Saksi Gugup?", "id": "Tenang Saja Cukup Jawab Sah." },
  { "en": "Apa Itu Ijab Kabul?", "id": "Ucapan Serah Terima Dalam Pernikahan Islam." },
  { "en": "Bagaimana Cara Jabat Tangan Penghulu?", "id": "Genggam Erat Dan Ikuti Irama." },
  { "en": "Apa Itu Gamophobia?", "id": "Ketakutan Berlebihan Terhadap Komitmen Hubungan." },
  { "en": "Bagaimana Mengatasi Takut Menikah?", "id": "Komunikasi Terbuka Dengan Pasangan." },
  { "en": "Apa Itu Philophobia?", "id": "Rasa Takut Untuk Jatuh Cinta." },
  { "en": "Bagaimana Cara Membuka Hati Kembali?", "id": "Sembuhkan Luka Masa Lalu Dulu." },
  { "en": "Apa Itu Tokophobia?", "id": "Ketakutan Ekstrem Terhadap Kehamilan." },
  { "en": "Bagaimana Menghadapi Koper Hilang Di Bandara?", "id": "Lapor Segera Ke Bagian Lost And Found." },
  { "en": "Apa Yang Harus Dilakukan Jika Ketinggalan Pesawat?", "id": "Tetap Tenang Dan Hubungi Maskapai." },
  { "en": "Bagaimana Cara Mengganti Ban Mobil Bocor?", "id": "Pasang Dongkrak Dan Lepas Baut." },
  { "en": "Apa Itu Kunci Roda?", "id": "Alat Untuk Membuka Baut Ban Mobil." },
  { "en": "Apa Itu Jumper Aki Mobil?", "id": "Menghidupkan Aki Mati Dengan Bantuan Kabel." },
  { "en": "Bagaimana Jika Kunci Tertinggal Di Dalam Mobil?", "id": "Panggil Ahli Kunci Atau Layanan Darurat." },
  { "en": "Apa Itu Mabuk Laut?", "id": "Mual Akibat Guncangan Ombak Di Kapal." },
  { "en": "Bagaimana Mencegah Mabuk Perjalanan?", "id": "Minum Obat Anti Mabuk Sebelum Berangkat." },
  { "en": "Apa Itu Kursi Tengah Di Pesawat?", "id": "Posisi Duduk Paling Tidak Nyaman." },
  { "en": "Bagaimana Berani Rebut Sandaran Tangan?", "id": "Letakkan Siku Dengan Halus Tapi Tegas." },
  { "en": "Apa Itu Turbulensi Udara Bersih (Clear Air Turbulence)?", "id": "Guncangan Pesawat Tanpa Adanya Awan." },
  { "en": "Bagaimana Jika Terjebak Di Lift Macet?", "id": "Tekan Tombol Darurat Dan Tunggu Bantuan." },
  { "en": "Kenapa Dilarang Paksa Buka Pintu Lift?", "id": "Sangat Berbahaya Bisa Terjatuh Ke Lorong." },
  { "en": "Apa Itu Klaustrofobia Di Lift?", "id": "Panik Karena Ruang Tertutup Sempit." },
  { "en": "Bagaimana Jika Salah Masuk Toilet Lawan Jenis?", "id": "Keluar Segera Dan Minta Maaf Singkat." },
  { "en": "Apa Yang Dilakukan Jika Resleting Terbuka?", "id": "Tutup Segera Dan Jangan Heboh." },
  { "en": "Bagaimana Memberitahu Teman Resletingnya Terbuka?", "id": "Bisikkan Pelan Agar Tidak Malu." },
  { "en": "Apa Itu Makanan Nyangkut Di Gigi (Selip)?", "id": "Sisa Makanan Yang Mengganggu Penampilan." },
  { "en": "Bagaimana Cara Cek Gigi Setelah Makan?", "id": "Izin Ke Toilet Atau Pakai Kamera Hp." },
  { "en": "Apa Itu Bau Mulut (Halitosis)?", "id": "Napas Tidak Sedap Yang Mengganggu Orang." },
  { "en": "Bagaimana Cara Cek Bau Mulut Sendiri?", "id": "Jilat Pergelangan Tangan Dan Cium." },
  { "en": "Apa Itu Bau Badan?", "id": "Aroma Tubuh Akibat Keringat Bakteri." },
  { "en": "Bagaimana Menegur Teman Bau Badan?", "id": "Tawarkan Permen Mint Atau Deodoran Halus." },
  { "en": "Apa Itu Keringat Dingin?", "id": "Respon Fisik Tubuh Terhadap Rasa Cemas." },
  { "en": "Bagaimana Mengatasi Telapak Tangan Berkeringat?", "id": "Bawa Sapu Tangan Untuk Mengelap." },
  { "en": "Apa Itu Blank Saat Presentasi?", "id": "Tiba Tiba Lupa Semua Materi Bicara." },
  { "en": "Bagaimana Mengatasi Blank Di Panggung?", "id": "Minum Air Dan Lihat Catatan Kecil." },
  { "en": "Apa Itu Penanya Kritis (Heckler)?", "id": "Penonton Yang Suka Mengganggu Pembicara." },
  { "en": "Bagaimana Menghadapi Heckler?", "id": "Tetap Tenang Dan Jawab Singkat Tegas." },
  { "en": "Apa Yang Dilakukan Jika Mikrofon Mati?", "id": "Keraskan Suara Asli Dan Tetap Bicara." },
  { "en": "Apa Itu Kesalahan Teknis Slide?", "id": "Materi Presentasi Tidak Muncul Di Layar." },
  { "en": "Bagaimana Jika Slide Error?", "id": "Jelaskan Secara Lisan Tanpa Bantuan Visual." },
  { "en": "Apa Itu Datang Terlambat Wawancara?", "id": "Kesalahan Fatal Dalam Melamar Kerja." },
  { "en": "Apa Yang Harus Dilakukan Jika Terlambat?", "id": "Kabari Perekrut Dan Minta Jadwal Ulang." },
  { "en": "Apa Itu Noda Di Baju Putih?", "id": "Tumpahan Makanan Yang Sangat Terlihat." },
  { "en": "Bagaimana Menutupi Noda Baju Di Kantor?", "id": "Pakai Syal Atau Jaket Penutup." },
  { "en": "Apa Itu Salah Kirim Email?", "id": "Mengirim Pesan Ke Penerima Yang Salah." },
  { "en": "Bagaimana Cara Tarik Email (Undo Send)?", "id": "Tekan Tombol Undo Dalam Detik Pertama." },
  { "en": "Apa Itu Balas Semua (Reply All) Tidak Sengaja?", "id": "Mengirim Jawaban Ke Seluruh Peserta Email." },
  { "en": "Apa Itu Phishing Link?", "id": "Tautan Palsu Untuk Curi Data." },
  { "en": "Apa Yang Dilakukan Jika Terklik Phishing?", "id": "Putuskan Internet Dan Ganti Password Segera." },
  { "en": "Apa Itu Ransomware?", "id": "Virus Yang Mengunci Data Minta Tebusan." },
  { "en": "Apakah Boleh Bayar Tebusan Ransomware?", "id": "Jangan, Data Belum Tentu Kembali." },
  { "en": "Apa Itu Ponsel Basah?", "id": "Hp Masuk Air Atau Kehujanan." },
  { "en": "Apa Pertolongan Pertama Hp Basah?", "id": "Matikan Total Dan Kubur Dalam Beras." },
  { "en": "Apa Itu Layar Hp Pecah?", "id": "Retakan Kaca Akibat Jatuh." },
  { "en": "Apa Itu Kecemasan Baterai Lemah?", "id": "Panik Saat Baterai Tinggal Sedikit." },
  { "en": "Bagaimana Mengatasi Low Battery Anxiety?", "id": "Selalu Bawa Powerbank Kemana Mana." },
  { "en": "Apa Itu Bertemu Calon Mertua?", "id": "Momen Menegangkan Perkenalan Keluarga Pasangan." },
  { "en": "Tips Berani Ketemu Mertua?", "id": "Bawa Buah Tangan Dan Berpakaian Sopan." },
  { "en": "Apa Itu Meminta Restu Nikah?", "id": "Izin Orang Tua Untuk Meminang Anak." },
  { "en": "Bagaimana Jika Restu Ditolak?", "id": "Tanyakan Alasannya Dan Buktikan Keseriusan." },
  { "en": "Apa Itu Melamar (Propose)?", "id": "Mengajak Pasangan Menikah Secara Resmi." },
  { "en": "Bagaimana Jika Lamaran Ditolak?", "id": "Terima Dengan Lapang Dada Dan Mundur." },
  { "en": "Apa Itu Demam Panggung Pernikahan?", "id": "Gugup Menjelang Hari H Resepsi." },
  { "en": "Apa Itu Pidato Pernikahan?", "id": "Ucapan Terima Kasih Di Depan Tamu." },
  { "en": "Apa Itu Masak Untuk Orang Lain?", "id": "Menyajikan Makanan Buatan Sendiri Ke Tamu." },
  { "en": "Bagaimana Jika Masakan Tidak Enak?", "id": "Tertawakan Saja Dan Pesan Makanan Luar." },
  { "en": "Apa Itu Tuan Rumah Pesta?", "id": "Orang Yang Mengadakan Acara Di Rumah." },
  { "en": "Apa Resiko Jadi Tuan Rumah?", "id": "Rumah Berantakan Dan Piring Pecah." },
  { "en": "Bagaimana Jika Memecahkan Barang Toko?", "id": "Lapor Petugas Dan Siap Ganti Rugi." },
  { "en": "Apa Itu Toilet Mampet Di Rumah Orang?", "id": "Momen Sangat Memalukan Saat Bertamu." },
  { "en": "Bagaimana Mengatasi Toilet Mampet?", "id": "Siram Air Banyak Dari Ember." },
  { "en": "Apa Itu Noda Haid Bocor?", "id": "Darah Tembus Ke Pakaian Luar." },
  { "en": "Bagaimana Membantu Teman Bocor?", "id": "Pinjamkan Jaket Untuk Tutup Pinggang." },
  { "en": "Apa Itu Keberanian Beli Pakaian Dalam?", "id": "Tidak Malu Memilih Ukuran Di Toko." },
  { "en": "Apa Itu Meminta Bonus Tahunan?", "id": "Negosiasi Tambahan Uang Di Luar Gaji." },
  { "en": "Apa Itu Cinta Lokasi (Cinlok)?", "id": "Jatuh Cinta Dengan Rekan Sekantor." },
  { "en": "Apa Resiko Pacaran Sekantor?", "id": "Tidak Profesional Dan Canggung Jika Putus." },
  { "en": "Apa Itu Bertukar Kado (Secret Santa)?", "id": "Tradisi Tukar Hadiah Tanpa Nama." },
  { "en": "Bagaimana Jika Kado Kita Jelek?", "id": "Jangan Baper Itu Hanya Permainan." },
  { "en": "Apa Itu Salah Sapa Orang?", "id": "Melambaikan Tangan Ke Orang Asing." },
  { "en": "Bagaimana Mengatasi Salah Sapa?", "id": "Pura Pura Benarkan Rambut Atau Senyum." },
  { "en": "Apa Itu Tersandung Di Tempat Umum?", "id": "Jatuh Karena Jalan Tidak Rata." },
  { "en": "Apa Yang Dilakukan Setelah Jatuh?", "id": "Bangun Segera Dan Pastikan Tidak Luka." },
  { "en": "Apa Itu Menabrak Pintu Kaca?", "id": "Tidak Melihat Kaca Bening Di Depan." },
  { "en": "Bagaimana Cara Berani Potong Antrian?", "id": "Minta Izin Jika Benar Benar Darurat." },
  { "en": "Apa Itu Darurat Medis Di Pesawat?", "id": "Sakit Tiba Tiba Saat Terbang." },
  { "en": "Bagaimana Jika Ada Dokter Di Pesawat?", "id": "Mereka Akan Sukarela Membantu Penumpang." },
  { "en": "Apa Itu Kantong Muntah?", "id": "Kantong Kertas Di Kursi Pesawat." },
  { "en": "Apa Itu Keberanian Mengaku Tidak Tahu?", "id": "Jujur Bahwa Kita Belum Paham." },
  { "en": "Kenapa Mengaku Tidak Tahu Itu Cerdas?", "id": "Membuka Peluang Untuk Belajar Hal Baru." },
  { "en": "Apa Itu Peta Buta?", "id": "Peta Tanpa Keterangan Tulisan Jelas." },
  { "en": "Bagaimana Cara Baca Kompas?", "id": "Pastikan Jarum Utara Menunjuk Huruf N." },
  { "en": "Apa Itu Tersesat Di Hutan?", "id": "Kehilangan Arah Di Alam Liar." },
  { "en": "Apa Prinsip STOP Saat Tersesat?", "id": "Sit Think Observe Plan." },
  { "en": "Apa Itu Sinyal Asap?", "id": "Tanda Minta Tolong Tradisional." },
  { "en": "Bagaimana Membuat Sinyal Asap?", "id": "Bakar Daun Basah Agar Asap Tebal." },
  { "en": "Apa Itu Cermin Sinyal (Heliograph)?", "id": "Memantulkan Cahaya Matahari Untuk Kode." },
  { "en": "Apa Itu Peluit Darurat?", "id": "Alat Tiup Untuk Minta Bantuan Suara." },
  { "en": "Berapa Kali Tiup Peluit Tanda Bahaya?", "id": "Tiga Kali Tiupan Pendek Berulang." },
  { "en": "Apa Itu Hipnosis Diri?", "id": "Mensugesti Diri Sendiri Agar Tenang." },
  { "en": "Bagaimana Cara Self Hypnosis?", "id": "Ucapkan Mantra Positif Berulang Ulang." },
  { "en": "Apa Itu Mantra Pribadi?", "id": "Kata Sakti Penguat Semangat Diri." },
  { "en": "Contoh Mantra Pendek?", "id": "Saya Kuat Saya Bisa Saya Berani." },
  { "en": "Apa Itu Mysophobia?", "id": "Ketakutan Berlebihan Terhadap Kuman Dan Kotoran." },
  { "en": "Bagaimana Cara Berani Menggunakan Toilet Umum?", "id": "Gunakan Tisu Pelapis Dudukan Kloset." },
  { "en": "Apa Itu Ophidiophobia?", "id": "Ketakutan Ekstrem Terhadap Ular." },
  { "en": "Bagaimana Jika Bertemu Ular Di Alam?", "id": "Mundur Perlahan Dan Jangan Mengganggu." },
  { "en": "Apa Itu Cynophobia?", "id": "Rasa Takut Berlebihan Terhadap Anjing." },
  { "en": "Bagaimana Cara Mengatasi Takut Anjing?", "id": "Jangan Lari Dan Jangan Menatap Mata." },
  { "en": "Apa Itu Second Opinion Medis?", "id": "Mencari Pendapat Dokter Lain Sebagai Pembanding." },
  { "en": "Kenapa Harus Berani Cari Second Opinion?", "id": "Mencegah Kesalahan Diagnosis Yang Fatal." },
  { "en": "Bagaimana Cara Pindah Dokter?", "id": "Minta Rekam Medis Dan Cari Baru." },
  { "en": "Apa Itu Malpraktik Medis?", "id": "Kelalaian Dokter Yang Merugikan Pasien." },
  { "en": "Bagaimana Cara Melaporkan Malpraktik?", "id": "Lapor Ke Majelis Kehormatan Disiplin Kedokteran." },
  { "en": "Apa Itu Informed Consent?", "id": "Persetujuan Tindakan Medis Setelah Penjelasan Lengkap." },
  { "en": "Kenapa Harus Baca Persetujuan Medis?", "id": "Agar Paham Resiko Operasi Atau Obat." },
  { "en": "Apa Itu Heimlich Maneuver?", "id": "Teknik Menolong Orang Yang Tersedak." },
  { "en": "Kapan Harus Melakukan Heimlich Maneuver?", "id": "Saat Korban Tidak Bisa Bernapas Total." },
  { "en": "Apa Itu Resusitasi Jantung Paru (RJP)?", "id": "Pompa Dada Untuk Hidupkan Jantung Berhenti." },
  { "en": "Bagaimana Cara Melakukan Kompresi Dada?", "id": "Tekan Dada Cepat Dan Kuat Di Tengah." },
  { "en": "Apa Itu APAR (Alat Pemadam Api Ringan)?", "id": "Tabung Merah Untuk Memadamkan Api Kecil." },
  { "en": "Bagaimana Cara Menggunakan APAR?", "id": "Tarik Pin Arahkan Ke Sumber Api." },
  { "en": "Apa Itu Jalur Evakuasi?", "id": "Rute Penyelamatan Diri Saat Darurat." },
  { "en": "Kenapa Harus Tahu Jalur Evakuasi?", "id": "Agar Tidak Panik Saat Gedung Terbakar." },
  { "en": "Apa Itu Titik Kumpul (Assembly Point)?", "id": "Tempat Aman Berkumpul Saat Bencana." },
  { "en": "Bagaimana Cara Berani Menolak Alkohol?", "id": "Katakan Saya Tidak Minum Dengan Tegas." },
  { "en": "Apa Itu Peer Pressure Di Bar?", "id": "Desakan Teman Untuk Ikut Mabuk." },
  { "en": "Bagaimana Menjadi Supir Tembak (Designated Driver)?", "id": "Tugas Mengantar Teman Mabuk Pulang." },
  { "en": "Apa Itu Gaya Hidup Vegan?", "id": "Tidak Makan Produk Hewani Sama Sekali." },
  { "en": "Bagaimana Cara Menjadi Vegan Di Pesta?", "id": "Bawa Makanan Sendiri Atau Makan Sebelumnya." },
  { "en": "Apa Resiko Sosial Menjadi Vegan?", "id": "Sering Ditanya Dan Didebat Saat Makan." },
  { "en": "Bagaimana Menghadapi Pertanyaan Sinis?", "id": "Jawab Santai Bahwa Ini Pilihan Kesehatan." },
  { "en": "Apa Itu Keberanian Berhenti Merokok?", "id": "Berani Melawan Kecanduan Nikotin Akut." },
  { "en": "Apa Itu Sakau Nikotin (Withdrawal)?", "id": "Gejala Tubuh Menagih Asupan Rokok." },
  { "en": "Bagaimana Mengatasi Mulut Pahit?", "id": "Makan Permen Karet Atau Sikat Gigi." },
  { "en": "Apa Itu Nicotine Patch?", "id": "Koyo Penempel Kulit Pengganti Rokok." },
  { "en": "Apa Itu Keberanian Menagih Sewa?", "id": "Minta Uang Kontrakan Ke Penyewa Telat." },
  { "en": "Bagaimana Menghadapi Penyewa Galak?", "id": "Bawa Surat Perjanjian Dan Saksi." },
  { "en": "Kapan Harus Mengusir Penyewa?", "id": "Jika Sudah Melanggar Batas Toleransi Waktu." },
  { "en": "Apa Itu Negosiasi Harga Sewa?", "id": "Tawar Menawar Biaya Kontrak Rumah." },
  { "en": "Bagaimana Cara Menawar Kontrakan?", "id": "Minta Diskon Jika Bayar Setahun Langsung." },
  { "en": "Apa Itu Uang Jaminan (Deposit)?", "id": "Uang Titipan Untuk Jaga Kerusakan Barang." },
  { "en": "Bagaimana Cara Minta Deposit Kembali?", "id": "Pastikan Kamar Bersih Saat Pindah." },
  { "en": "Apa Itu Keberanian Menghapus Tato?", "id": "Siap Menahan Sakit Laser Demi Bersih." },
  { "en": "Apakah Menghapus Tato Itu Sakit?", "id": "Lebih Sakit Daripada Saat Membuatnya." },
  { "en": "Apa Resiko Hapus Tato Murah?", "id": "Kulit Bisa Terbakar Dan Berkeloid." },
  { "en": "Apa Itu Tindik (Piercing)?", "id": "Melubangi Bagian Tubuh Untuk Perhiasan." },
  { "en": "Bagaimana Merawat Tindik Baru?", "id": "Bersihkan Dengan Air Garam Setiap Hari." },
  { "en": "Apa Itu Infeksi Tindik?", "id": "Luka Bernanah Dan Bengkak Di Lubang." },
  { "en": "Apa Itu Keberanian Gundul?", "id": "Mencukur Habis Rambut Sebagai Simbol." },
  { "en": "Kenapa Orang Bernazar Gundul?", "id": "Sebagai Wujud Syukur Atau Buang Sial." },
  { "en": "Bagaimana Rasanya Kepala Botak?", "id": "Terasa Dingin Dan Ringan Sekali." },
  { "en": "Apa Itu Keberanian Donor ASI?", "id": "Menyumbangkan Air Susu Untuk Bayi Lain." },
  { "en": "Apa Syarat Donor ASI?", "id": "Ibu Sehat Dan Lolos Tes Medis." },
  { "en": "Apa Itu Ibu Persusuan?", "id": "Hubungan Saudara Akibat Minum ASI Sama." },
  { "en": "Bagaimana Cara Berani Hamil Lagi?", "id": "Atasi Trauma Persalinan Sebelumnya Dulu." },
  { "en": "Apa Itu Baby Blues?", "id": "Sedih Dan Cemas Pasca Melahirkan." },
  { "en": "Bagaimana Mengatasi Baby Blues?", "id": "Minta Bantuan Suami Dan Tidur Cukup." },
  { "en": "Apa Itu Depresi Pasca Melahirkan (PPD)?", "id": "Gangguan Mental Serius Setelah Punya Bayi." },
  { "en": "Kapan Harus Ke Psikolog?", "id": "Jika Ingin Menyakiti Diri Atau Bayi." },
  { "en": "Apa Itu Vasektomi?", "id": "Kontrasepsi Mantap Untuk Pria." },
  { "en": "Kenapa Pria Takut Vasektomi?", "id": "Mitos Takut Kehilangan Kejantanan." },
  { "en": "Apakah Vasektomi Mempengaruhi Libido?", "id": "Tidak Sama Sekali, Hanya Mencegah Hamil." },
  { "en": "Apa Itu Tubektomi?", "id": "Kontrasepsi Mantap Untuk Wanita." },
  { "en": "Apa Itu Keberanian Mengadopsi Hewan Liar?", "id": "Merawat Kucing Atau Anjing Jalanan." },
  { "en": "Apa Yang Harus Dilakukan Pertama Kali?", "id": "Bawa Ke Dokter Hewan Untuk Vaksin." },
  { "en": "Apa Itu Sterilisasi Hewan?", "id": "Operasi Agar Hewan Tidak Beranak Lagi." },
  { "en": "Kenapa Steril Itu Penting?", "id": "Mencegah Populasi Liar Dan Penyakit." },
  { "en": "Bagaimana Cara Menangkap Kucing Liar?", "id": "Gunakan Makanan Dan Kandang Jebakan." },
  { "en": "Apa Itu Euthanasia Hewan?", "id": "Suntik Mati Karena Penyakit Tak Terobati." },
  { "en": "Bagaimana Cara Berani Melepas Hewan?", "id": "Ikhlaskan Demi Mengakhiri Penderitaan Mereka." },
  { "en": "Apa Itu Kremasi Hewan?", "id": "Membakar Jasad Hewan Menjadi Abu." },
  { "en": "Apa Itu Keberanian Menjadi Saksi Mata?", "id": "Memberikan Keterangan Melihat Kejadian Kejahatan." },
  { "en": "Apakah Saksi Mata Aman?", "id": "Identitas Bisa Dirahasiakan Oleh Polisi." },
  { "en": "Apa Itu Sumpah Di Pengadilan?", "id": "Janji Berkata Jujur Di Bawah Kitab." },
  { "en": "Bagaimana Jika Berbohong Di Sidang?", "id": "Bisa Dipenjara Karena Sumpah Palsu." },
  { "en": "Apa Itu Somasi?", "id": "Surat Teguran Hukum Sebelum Tuntut." },
  { "en": "Bagaimana Menjawab Somasi?", "id": "Balas Tertulis Dengan Bantuan Pengacara." },
  { "en": "Apa Itu Bantuan Hukum Gratis (Pro Bono)?", "id": "Layanan Pengacara Cuma Cuma Untuk Miskin." },
  { "en": "Dimana Cari Pengacara Gratis?", "id": "Di Lembaga Bantuan Hukum (LBH)." },
  { "en": "Apa Itu Keberanian Menjadi Ketua RT?", "id": "Siap Melayani Warga Lingkungan Sekitar." },
  { "en": "Apa Tugas Terberat Pak RT?", "id": "Menengahi Pertengkaran Antar Tetangga." },
  { "en": "Bagaimana Mengurus KTP Warga?", "id": "Berikan Surat Pengantar Ke Kelurahan." },
  { "en": "Apa Itu Kerja Bakti?", "id": "Gotong Royong Membersihkan Lingkungan Bersama." },
  { "en": "Bagaimana Mengajak Warga Kerja Bakti?", "id": "Umumkan Lewat Pengeras Suara Masjid." },
  { "en": "Apa Itu Ronda Malam?", "id": "Jaga Keamanan Kampung Secara Bergilir." },
  { "en": "Kenapa Ronda Itu Penting?", "id": "Mencegah Maling Dan Mempererat Warga." },
  { "en": "Apa Itu Kentongan?", "id": "Alat Komunikasi Tradisional Saat Bahaya." },
  { "en": "Apa Itu Keberanian Bicara Di Grup Wa?", "id": "Menyampaikan Pendapat Beda Di Grup Keluarga." },
  { "en": "Bagaimana Menegur Hoaks Di Grup?", "id": "Kirim Link Berita Asli Dengan Sopan." },
  { "en": "Apa Resiko Debat Di Grup Wa?", "id": "Hubungan Saudara Bisa Jadi Renggang." },
  { "en": "Bagaimana Cara Keluar Grup Tanpa Ketahuan?", "id": "Tidak Bisa, Notifikasi Pasti Muncul." },
  { "en": "Apa Itu Arsipkan Chat?", "id": "Menyembunyikan Obrolan Tanpa Menghapusnya." },
  { "en": "Apa Itu Blokir Kontak?", "id": "Memutus Akses Komunikasi Orang Mengganggu." },
  { "en": "Kapan Harus Blokir Mantan?", "id": "Saat Dia Mulai Meneror Atau Mengganggu." },
  { "en": "Apa Itu Stalking Mantan?", "id": "Mengintip Profil Medsos Pasangan Lama." },
  { "en": "Kenapa Stalking Bikin Sakit Hati?", "id": "Kita Melihat Dia Bahagia Tanpa Kita." },
  { "en": "Bagaimana Cara Berhenti Stalking?", "id": "Unfollow Dan Sibukkan Diri Sendiri." },
  { "en": "Apa Itu Puasa Gadget?", "id": "Menjauhkan Hp Untuk Kesehatan Mental." },
  { "en": "Apa Manfaat Mode Pesawat?", "id": "Memutuskan Sinyal Agar Tidak Terganggu." },
  { "en": "Apa Itu Notifikasi Hantu?", "id": "Merasa Hp Getar Padahal Tidak." },
  { "en": "Apa Itu Keberanian Menghapus Foto Lama?", "id": "Membuang Kenangan Digital Yang Menyakitkan." },
  { "en": "Kenapa Sulit Hapus Foto Mantan?", "id": "Karena Masih Ada Rasa Keterikatan Emosi." },
  { "en": "Apa Itu Keberanian Belajar Sepeda Saat Dewasa?", "id": "Tidak Malu Jatuh Meski Sudah Besar." },
  { "en": "Bagaimana Cara Menjaga Keseimbangan Sepeda?", "id": "Kayuh Terus Agar Tetap Stabil." },
  { "en": "Apa Itu Roda Bantu Sepeda?", "id": "Roda Kecil Tambahan Untuk Pemula." },
  { "en": "Apakah Orang Dewasa Boleh Pakai Roda Bantu?", "id": "Boleh Saja Asal Mau Belajar." },
  { "en": "Apa Itu Keberanian Bermain Sepatu Roda?", "id": "Berani Tergelincir Dan Bangun Lagi." },
  { "en": "Bagaimana Cara Berhenti Main Sepatu Roda?", "id": "Gunakan Rem Tumit Atau Teknik T." },
  { "en": "Apa Itu Ice Skating?", "id": "Meluncur Di Atas Es Dengan Pisau." },
  { "en": "Kenapa Ice Skating Licin Sekali?", "id": "Karena Gesekan Logam Dan Es Minim." },
  { "en": "Bagaimana Cara Jatuh Yang Aman?", "id": "Jatuhkan Bokong Jangan Tahan Pakai Tangan." },
  { "en": "Apa Itu Papan Skateboard?", "id": "Papan Beroda Empat Untuk Meluncur." },
  { "en": "Apa Itu Trik Ollie?", "id": "Melompat Bersama Papan Skateboard." },
  { "en": "Kenapa Skateboard Butuh Nyali Besar?", "id": "Sering Jatuh Di Aspal Keras." },
  { "en": "Apa Itu Parkour?", "id": "Seni Berpindah Tempat Dengan Cepat Efisien." },
  { "en": "Apa Dasar Gerakan Parkour?", "id": "Lompat, Panjat, Dan Gulingan Pendaratan." },
  { "en": "Apa Itu Salto Belakang (Backflip)?", "id": "Melompat Putar Ke Belakang Di Udara." },
  { "en": "Bagaimana Cara Berani Salto?", "id": "Latihan Di Kolam Busa Atau Matras." },
  { "en": "Apa Itu Keberanian Memanjat Tebing?", "id": "Mencari Pijakan Di Dinding Vertikal." },
  { "en": "Apa Itu Bouldering?", "id": "Panjat Tebing Pendek Tanpa Tali." },
  { "en": "Apa Itu Belayer?", "id": "Orang Yang Mengamankan Tali Pemanjat." },
  { "en": "Apa Itu Keberanian Menari Di Hujan?", "id": "Menikmati Momen Tanpa Takut Sakit." },
  { "en": "Apa Resiko Main Hujan?", "id": "Bisa Masuk Angin Atau Flu." },
  { "en": "Bagaimana Cara Berani Bernyanyi Di Paduan Suara?", "id": "Fokus Pada Harmoni Bukan Suara Sendiri." },
  { "en": "Apa Itu Suara Sopran?", "id": "Jenis Suara Tinggi Untuk Wanita." },
  { "en": "Apa Itu Suara Bass?", "id": "Jenis Suara Rendah Untuk Pria." },
  { "en": "Apa Itu Buta Nada?", "id": "Tidak Bisa Membedakan Tinggi Rendah Nada." },
  { "en": "Apakah Buta Nada Bisa Sembuh?", "id": "Bisa Dengan Latihan Solmisasi Rutin." },
  { "en": "Apa Itu Keberanian Ikut Lomba Makan?", "id": "Makan Cepat Dalam Waktu Singkat." },
  { "en": "Apa Resiko Lomba Makan?", "id": "Tersedak Dan Gangguan Pencernaan Akut." },
  { "en": "Apa Itu Keberanian Makan Sendirian Di Kondangan?", "id": "Datang Pesta Pernikahan Tanpa Pasangan." },
  { "en": "Bagaimana Agar Tidak Canggung Di Pesta?", "id": "Sapa Kenalan Atau Nikmati Hidangan." },
  { "en": "Apa Itu Keberanian Menegur Tetangga Berisik?", "id": "Minta Kecilkan Suara Musik Dengan Sopan." },
  { "en": "Bagaimana Jika Tetangga Marah Ditegur?", "id": "Lapor Ke Ketua RT Setempat." },
  { "en": "Apa Itu Masalah Parkir Sembarangan?", "id": "Mobil Tetangga Menghalangi Jalan Masuk." },
  { "en": "Bagaimana Cara Menegur Parkir Liar?", "id": "Pasang Tanda Dilarang Parkir Jelas." },
  { "en": "Apa Itu Bakar Sampah Sembarangan?", "id": "Asap Mengganggu Pernapasan Lingkungan." },
  { "en": "Bagaimana Cara Melapor Pembakaran Sampah?", "id": "Hubungi Dinas Lingkungan Hidup Atau Kelurahan." },
  { "en": "Apa Itu Keberanian Memelihara Reptil?", "id": "Merawat Ular Atau Iguana Di Rumah." },
  { "en": "Apa Makanan Ular Peliharaan?", "id": "Tikus Putih Atau Daging Ayam." },
  { "en": "Apakah Iguana Menggigit?", "id": "Bisa Menggigit Jika Merasa Terancam." },
  { "en": "Apa Itu Keberanian Memegang Katak?", "id": "Menyentuh Hewan Amfibi Yang Berlendir." },
  { "en": "Apa Itu Ranidaphobia?", "id": "Ketakutan Berlebihan Terhadap Katak." },
  { "en": "Apa Itu Keberanian Masuk Rumah Hantu?", "id": "Masuk Wahana Seram Untuk Hiburan." },
  { "en": "Kenapa Orang Suka Ditakuti?", "id": "Melepas Stres Lewat Teriakan." },
  { "en": "Apa Itu Film Horor?", "id": "Film Yang Menimbulkan Rasa Takut." },
  { "en": "Bagaimana Cara Berani Nonton Horor?", "id": "Tutup Mata Saat Musik Menegang." },
  { "en": "Apa Itu Spoiler Film?", "id": "Bocoran Jalan Cerita Yang Mengganggu." },
  { "en": "Bagaimana Marah Pada Pemberi Spoiler?", "id": "Tegur Bahwa Itu Tidak Sopan." },
  { "en": "Apa Itu Keberanian Menolak Sales?", "id": "Menolak Tawaran Produk Di Mall." },
  { "en": "Bagaimana Cara Menolak SPG?", "id": "Senyum Dan Angkat Tangan Menolak." },
  { "en": "Apa Itu Telemarketing?", "id": "Penawaran Produk Lewat Telepon." },
  { "en": "Bagaimana Menutup Telepon Sales?", "id": "Maaf Saya Tidak Berminat, Terima Kasih." },
  { "en": "Apa Itu Keberanian Mengembalikan Makanan Salah?", "id": "Komplain Jika Pesanan Tidak Sesuai." },
  { "en": "Bagaimana Jika Ada Rambut Di Makanan?", "id": "Panggil Pelayan Dan Minta Ganti." },
  { "en": "Apa Itu Keberanian Minta Sisa Bungkus?", "id": "Membawa Pulang Makanan Yang Tidak Habis." },
  { "en": "Apakah Malu Membungkus Makanan?", "id": "Tidak, Itu Menghargai Makanan." },
  { "en": "Apa Itu 'Doggy Bag'?", "id": "Istilah Untuk Bungkusan Sisa Makanan." },
  { "en": "Apa Itu Keberanian Menagih Kembalian Kurang?", "id": "Minta Uang Sisa Yang Tidak Pas." },
  { "en": "Bagaimana Jika Kasir Cemberut?", "id": "Abaikan, Itu Hak Anda Sebagai Pembeli." },
  { "en": "Apa Itu Keberanian Memakai Baju Terbalik?", "id": "Tidak Sengaja Pakai Kaos Luar Dalam." },
  { "en": "Bagaimana Mengatasi Malu Baju Terbalik?", "id": "Ke Toilet Dan Benarkan Segera." },
  { "en": "Apa Itu Salah Masuk Ruangan?", "id": "Masuk Ke Kelas Atau Rapat Salah." },
  { "en": "Bagaimana Cara Keluar Ruangan Salah?", "id": "Minta Maaf Dan Mundur Perlahan." },
  { "en": "Apa Itu Tumpah Minum Di Laptop?", "id": "Kecelakaan Kerja Yang Bikin Panik." },
  { "en": "Apa Yang Harus Dilakukan Saat Tumpah?", "id": "Balikkan Laptop Dan Cabut Baterai." },
  { "en": "Apa Itu Keberanian Mengulang Kelas?", "id": "Tidak Naik Kelas Dan Mengulang Pelajaran." },
  { "en": "Bagaimana Menghadapi Ejekan Teman?", "id": "Fokus Belajar Dan Buktikan Nilai Bagus." },
  { "en": "Apa Itu Semester Pendek?", "id": "Kuliah Tambahan Untuk Perbaiki Nilai." },
  { "en": "Apa Itu Keberanian Ganti Judul Skripsi?", "id": "Ubah Topik Penelitian Di Tengah Jalan." },
  { "en": "Kenapa Ganti Judul Itu Berat?", "id": "Harus Mulai Riset Dari Awal Lagi." },
  { "en": "Apa Itu Dosen Pembimbing Killer?", "id": "Dosen Yang Sangat Kritis Dan Galak." },
  { "en": "Bagaimana Menghadapi Dosen Killer?", "id": "Selalu Siap Materi Dan Jangan Membantah." },
  { "en": "Apa Itu Sidang Skripsi?", "id": "Ujian Akhir Mempertahankan Karya Tulis." },
  { "en": "Bagaimana Jika Tidak Bisa Jawab Sidang?", "id": "Jujur Dan Minta Izin Cari Jawaban." },
  { "en": "Apa Itu Keberanian Wisuda Terlambat?", "id": "Lulus Kuliah Lebih Lama Dari Teman." },
  { "en": "Apakah Lulus Lama Itu Gagal?", "id": "Tidak, Setiap Orang Punya Waktunya." },
  { "en": "Apa Itu Keberanian Menjadi Altlet E-Sport?", "id": "Berkarir Sebagai Pemain Game Profesional." },
  { "en": "Apa Tantangan Atlet E-Sport?", "id": "Latihan Fisik Dan Mental Berjam Jam." },
  { "en": "Apa Itu Cedera Jempol?", "id": "Sakit Pada Jari Karena Main Game." },
  { "en": "Apa Itu Sindrom Terowongan Karpal?", "id": "Saraf Terjepit Di Pergelangan Tangan." },
  { "en": "Bagaimana Mencegah Cedera Tangan?", "id": "Peregangan Jari Setiap Satu Jam." },
  { "en": "Apa Itu Keberanian Hapus Tato Alis?", "id": "Menghilangkan Sulam Alis Yang Gagal." },
  { "en": "Apa Itu Filler Wajah?", "id": "Suntikan Untuk Mengisi Volume Wajah." },
  { "en": "Apa Resiko Suntik Filler?", "id": "Bisa Bengkak Atau Infeksi Jika Salah." },
  { "en": "Apa Itu Operasi Plastik?", "id": "Bedah Untuk Mengubah Bentuk Tubuh." },
  { "en": "Kenapa Operasi Plastik Butuh Mental?", "id": "Siap Menghadapi Perubahan Wajah Permanen." },
  { "en": "Apa Itu Body Dysmorphia?", "id": "Merasa Tubuh Selalu Cacat Padahal Normal." },
  { "en": "Bagaimana Mengatasi Body Dysmorphia?", "id": "Terapi Psikologis Dan Kurangi Cermin." },
  { "en": "Apa Itu Keberanian Potong Kuku Kaki?", "id": "Menggunting Kuku Yang Keras Dan Tajam." },
  { "en": "Apa Itu Cantengan?", "id": "Kuku Tumbuh Menusuk Daging Jari." },
  { "en": "Bagaimana Mengobati Cantengan?", "id": "Rendam Air Hangat Atau Operasi Kecil." },
  { "en": "Apa Itu Keberanian Cabut Gigi Bungsu?", "id": "Operasi Gigi Geraham Belakang Yang Sakit." },
  { "en": "Apa Itu Gigi Impaksi?", "id": "Gigi Tumbuh Miring Menabrak Gigi Lain." },
  { "en": "Apakah Cabut Gigi Bungsu Sakit?", "id": "Dibius Jadi Tidak Sakit Saat Operasi." },
  { "en": "Apa Efek Setelah Cabut Gigi?", "id": "Pipi Bengkak Dan Sulit Makan." },
  { "en": "Apa Itu Keberanian Pakai Kawat Gigi?", "id": "Pasang Behel Untuk Merapikan Gigi." },
  { "en": "Apa Rasa Pakai Behel Pertama Kali?", "id": "Gigi Terasa Ditarik Dan Ngilu." },
  { "en": "Apa Itu Karet Behel?", "id": "Karet Warna Warni Pengikat Kawat." },
  { "en": "Apa Itu Keberanian Scaling Gigi?", "id": "Membersihkan Karang Gigi Di Dokter." },
  { "en": "Kenapa Takut Scaling?", "id": "Suara Alat Yang Melengking Bikin Ngilu." },
  { "en": "Apa Manfaat Scaling?", "id": "Gigi Bersih Dan Napas Segar." },
  { "en": "Apa Itu Keberanian Mengakui Salah Nama?", "id": "Bilang Kalau Kita Lupa Nama Teman." },
  { "en": "Bagaimana Cara Tanya Nama Lagi?", "id": "Maaf, Boleh Ulangi Nama Kamu?" },
  { "en": "Apa Itu Salah Sebut Nama Orang?", "id": "Memanggil Orang Dengan Nama Mantan." },
  { "en": "Bagaimana Mengatasi Salah Panggil?", "id": "Minta Maaf Segera Dan Jangan Panik." },
  { "en": "Apa Itu Keberanian Menolak Jabat Tangan?", "id": "Menolak Salaman Karena Alasan Kesehatan." },
  { "en": "Bagaimana Cara Menolak Salaman Sopan?", "id": "Tangkupkan Tangan Di Dada Sambil Senyum." },
  { "en": "Apa Itu Globophobia?", "id": "Ketakutan Berlebihan Pada Balon Meletus." },
  { "en": "Bagaimana Mengatasi Takut Balon?", "id": "Pegang Balon Kempes Terlebih Dahulu." },
  { "en": "Apa Itu Koumpounophobia?", "id": "Rasa Jijik Atau Takut Pada Kancing." },
  { "en": "Apa Itu Keberanian Menjadi Ketua Panitia?", "id": "Ambil Tanggung Jawab Dan Delegasikan Tugas." },
  { "en": "Apa Itu Keberanian Menjadi MC (Master Of Ceremony)?", "id": "Memandu Acara Dengan Suara Lantang." },
  { "en": "Bagaimana Mengatasi Grogi Saat Jadi MC?", "id": "Siapkan Cue Card Dan Minum Air." },
  { "en": "Apa Itu Keberanian Menegur Perokok?", "id": "Minta Matikan Rokok Di Area Dilarang." },
  { "en": "Bagaimana Jika Perokok Marah Ditegur?", "id": "Tunjuk Tanda Larangan Merokok Dengan Tegas." },
  { "en": "Apa Itu Keberanian Membawa Bekal Lucu?", "id": "Tidak Malu Makan Bekal Bentuk Kartun." },
  { "en": "Apa Itu Bento?", "id": "Seni Menata Bekal Makanan Ala Jepang." },
  { "en": "Apa Itu Keberanian Pulang Tenggo?", "id": "Pulang Tepat Waktu Saat Jam Habis." },
  { "en": "Kenapa Karyawan Takut Pulang Cepat?", "id": "Takut Dianggap Tidak Loyal Oleh Bos." },
  { "en": "Apa Itu Keberanian Menolak Lembur Gratis?", "id": "Tolak Kerja Tambahan Tanpa Bayaran." },
  { "en": "Apa Itu Keberanian Mengambil Cuti?", "id": "Gunakan Hak Libur Tanpa Rasa Bersalah." },
  { "en": "Apa Itu Keberanian Menghapus Teman Palsu?", "id": "Unfriend Orang Yang Membawa Dampak Buruk." },
  { "en": "Apa Itu Keberanian Melawan Rasa Kantuk?", "id": "Cuci Muka Atau Tidur Singkat." },
  { "en": "Apa Itu Power Nap?", "id": "Tidur Siang Singkat Pengisi Energi." },
  { "en": "Bagaimana Cara Berani Menyetir Di Tanjakan?", "id": "Gunakan Rem Tangan Dan Gas Seimbang." },
  { "en": "Apa Itu Stop And Go?", "id": "Kemacetan Di Jalan Menanjak Yang Menegangkan." },
  { "en": "Apa Itu Keberanian Parkir Paralel?", "id": "Parkir Mobil Sejajar Di Pinggir Jalan." },
  { "en": "Kenapa Parkir Paralel Itu Sulit?", "id": "Butuh Perkiraan Jarak Yang Sangat Tepat." },
  { "en": "Apa Itu Keberanian Menggunakan Toilet Jongkok?", "id": "Biasakan Diri Dengan Posisi Kloset Tradisional." },
  { "en": "Apa Itu Keberanian Mandi Air Dingin Pagi?", "id": "Lawan Rasa Menggigil Demi Kesegaran Tubuh." },
  { "en": "Apa Manfaat Mandi Pagi?", "id": "Meningkatkan Sirkulasi Darah Dan Kewaspadaan." },
  { "en": "Apa Itu Keberanian Tidur Gelap Total?", "id": "Matikan Semua Cahaya Agar Melatonin Keluar." },
  { "en": "Kenapa Tidur Gelap Itu Sehat?", "id": "Meningkatkan Kualitas Istirahat Sel Tubuh." },
  { "en": "Apa Itu Keberanian Nonton Horor Sendiri?", "id": "Uji Nyali Dengan Visual Dan Suara." },
  { "en": "Apa Itu Keberanian Masuk Rumah Kosong?", "id": "Memeriksa Aset Properti Yang Lama Tinggal." },
  { "en": "Apa Itu Keberanian Menjadi Saksi Kecelakaan?", "id": "Bantu Korban Dan Beri Keterangan Polisi." },
  { "en": "Apa Itu Keberanian Donor Plasma?", "id": "Menyumbangkan Bagian Darah Cair Untuk Pasien." },
  { "en": "Apa Itu Keberanian Cek Kolesterol?", "id": "Berani Menghadapi Hasil Lab Kesehatan Darah." },
  { "en": "Apa Itu Keberanian Timbang Badan?", "id": "Menerima Angka Berat Badan Apa Adanya." },
  { "en": "Kenapa Takut Naik Timbangan?", "id": "Takut Melihat Kenaikan Berat Badan Drastis." },
  { "en": "Apa Itu Keberanian Diet Gula?", "id": "Stop Makan Manis Demi Kesehatan Jangka Panjang." },
  { "en": "Apa Itu Keberanian Minum Obat Pahit?", "id": "Telan Obat Demi Kesembuhan Tanpa Mengeluh." },
  { "en": "Apa Itu Keberanian Disuntik Vaksin?", "id": "Terima Rasa Sakit Sedikit Demi Kekebalan." },
  { "en": "Apa Itu Keberanian Menjadi Imam Sholat?", "id": "Memimpin Ibadah Berjamaah Dengan Bacaan Fasih." },
  { "en": "Bagaimana Jika Salah Bacaan Sholat?", "id": "Ulangi Ayat Atau Lakukan Sujud Sahwi." },
  { "en": "Apa Itu Keberanian Kultum (Kuliah Tujuh Menit)?", "id": "Ceramah Singkat Di Depan Jamaah." },
  { "en": "Apa Itu Keberanian Memimpin Doa?", "id": "Membaca Doa Penutup Dalam Forum Resmi." },
  { "en": "Apa Itu Keberanian Menjadi Dirigen?", "id": "Memimpin Kelompok Paduan Suara Menyanyi." },
  { "en": "Apa Itu Keberanian Memakai Baju Adat?", "id": "Bangga Mengenakan Pakaian Tradisional Di Umum." },
  { "en": "Apa Itu Keberanian Menawar Gaji?", "id": "Negosiasi Upah Sesuai Beban Kerja." },
  { "en": "Apa Itu Keberanian Menolak Mutasi?", "id": "Menolak Pindah Kota Karena Alasan Keluarga." },
  { "en": "Apa Itu Keberanian Lapor Pajak Jujur?", "id": "Isi SPT Sesuai Harta Yang Dimiliki." },
  { "en": "Apa Itu Keberanian Investasi Saham?", "id": "Beli Kepemilikan Perusahaan Dengan Resiko Pasar." },
  { "en": "Apa Itu Cut Loss Saham?", "id": "Berani Jual Rugi Agar Tidak Parah." },
  { "en": "Kenapa Cut Loss Butuh Nyali?", "id": "Mengakui Bahwa Analisa Kita Salah." },
  { "en": "Apa Itu Keberanian Hold Saham?", "id": "Tahan Saham Meski Harga Sedang Anjlok." },
  { "en": "Apa Itu Keberanian Menjadi Petani?", "id": "Berani Kotor Dan Menggantungkan Hasil Alam." },
  { "en": "Apa Itu Keberanian Menanam Pohon?", "id": "Investasi Oksigen Untuk Masa Depan Cucu." },
  { "en": "Apa Itu Keberanian Memungut Sampah Orang?", "id": "Ambil Sampah Liar Dan Buang Benar." },
  { "en": "Apa Itu Plogging?", "id": "Joging Sambil Memungut Sampah Di Jalan." },
  { "en": "Apa Itu Keberanian Daur Ulang?", "id": "Memilah Sampah Plastik Kertas Dan Organik." },
  { "en": "Apa Itu Keberanian Membuat Kompos?", "id": "Mengolah Sisa Makanan Menjadi Pupuk." },
  { "en": "Apa Itu Keberanian Mengurangi Plastik?", "id": "Bawa Tas Belanja Sendiri Ke Pasar." },
  { "en": "Apa Itu Keberanian Menolak Sedotan?", "id": "Minum Langsung Dari Gelas Demi Lingkungan." },
  { "en": "Apa Itu Keberanian Membawa Tumbler?", "id": "Kurangi Beli Air Kemasan Sekali Pakai." },
  { "en": "Apa Itu Keberanian Naik Tangga?", "id": "Pilih Tangga Daripada Lift Untuk Sehat." },
  { "en": "Apa Itu Keberanian Berjalan Kaki Jauh?", "id": "Jalan Kaki Untuk Hemat Dan Sehat." },
  { "en": "Apa Itu Keberanian Bersepeda Ke Kantor?", "id": "Gowes Ke Tempat Kerja (Bike To Work)." },
  { "en": "Apa Tantangan Bike To Work?", "id": "Keringat Dan Asap Kendaraan Di Jalan." },
  { "en": "Bagaimana Mengatasi Keringat Di Kantor?", "id": "Bawa Baju Ganti Dan Mandi Sebentar." },
  { "en": "Apa Itu Keberanian Membuka Usaha?", "id": "Mulai Bisnis Dengan Modal Sendiri." },
  { "en": "Apa Itu Keberanian Bangkrut?", "id": "Siap Kehilangan Modal Dan Mulai Lagi." },
  { "en": "Apa Itu Keberanian Pivot Bisnis?", "id": "Ubah Arah Bisnis Saat Strategi Gagal." },
  { "en": "Apa Itu Keberanian Pecat Karyawan?", "id": "Memberhentikan Staf Yang Tidak Kompeten." },
  { "en": "Bagaimana Cara Memecat Dengan Manusiawi?", "id": "Jelaskan Alasannya Dan Beri Pesangon." },
  { "en": "Apa Itu Keberanian Menolak Investor?", "id": "Tolak Dana Jika Visi Tidak Sejalan." },
  { "en": "Apa Itu Keberanian Bootstrapping?", "id": "Bisnis Tanpa Modal Investor Luar." },
  { "en": "Apa Itu Keberanian Pitching Ide?", "id": "Presentasi Ide Bisnis Di Depan Investor." },
  { "en": "Bagaimana Agar Pitching Sukses?", "id": "Jelaskan Masalah Solusi Dan Model Bisnis." },
  { "en": "Apa Itu Keberanian Memakai Kacamata?", "id": "Tampil Percaya Diri Dengan Alat Bantu Lihat." },
  { "en": "Bagaimana Jika Diejek Kacamata?", "id": "Abaikan, Kacamata Membuat Terlihat Pintar." },
  { "en": "Apa Itu Keberanian Operasi Lasik?", "id": "Koreksi Mata Dengan Laser Agar Normal." },
  { "en": "Apa Itu Keberanian Pakai Softlens?", "id": "Pasang Lensa Kontak Langsung Ke Mata." },
  { "en": "Bagaimana Cara Pasang Softlens?", "id": "Cuci Tangan Dan Tempelkan Perlahan." },
  { "en": "Apa Resiko Pakai Softlens?", "id": "Mata Merah Jika Lupa Dilepas." },
  { "en": "Apa Itu Keberanian Potong Poni?", "id": "Ubah Gaya Rambut Depan Sendiri." },
  { "en": "Apa Resiko Potong Poni Sendiri?", "id": "Bisa Kependekan Atau Miring Sebelah." },
  { "en": "Apa Itu Keberanian Tampil Tanpa Filter?", "id": "Upload Foto Wajah Asli Di Medsos." },
  { "en": "Apa Itu Keberanian Hapus Aplikasi?", "id": "Uninstall Aplikasi Yang Membuang Waktu." },
  { "en": "Apa Itu Keberanian Keluar Grup Alumni?", "id": "Tinggalkan Grup Yang Tidak Aktif." },
  { "en": "Apa Itu Keberanian Ganti Nomor Hp?", "id": "Mulai Hidup Baru Dengan Kontak Baru." },
  { "en": "Apa Itu Keberanian Lupa Password?", "id": "Tidak Panik Saat Gagal Login." },
  { "en": "Bagaimana Cara Reset Password?", "id": "Gunakan Fitur Lupa Kata Sandi." },
  { "en": "Apa Itu Keberanian Verifikasi Wajah?", "id": "Selfie Untuk Keamanan Akun Bank." },
  { "en": "Apa Itu Keberanian Menolak Telepon Penipu?", "id": "Tutup Telepon Saat Minta Kode OTP." },
  { "en": "Apa Itu Keberanian Blokir Nomor Asing?", "id": "Tolak Panggilan Dari Nomor Tidak Dikenal." },
  { "en": "Apa Itu Keberanian Tidak Punya Medsos?", "id": "Hidup Tenang Tanpa Akun Sosial Media." },
  { "en": "Apa Itu Keberanian Menulis Buku Harian?", "id": "Jujur Pada Diri Sendiri Di Kertas." },
  { "en": "Apa Itu Keberanian Membaca Puisi?", "id": "Bacakan Karya Sastra Dengan Penghayatan." },
  { "en": "Apa Itu Keberanian Menari Tradisional?", "id": "Lestarikan Budaya Lewat Gerak Tari." },
  { "en": "Apa Itu Keberanian Belajar Bahasa Daerah?", "id": "Gunakan Bahasa Lokal Saat Merantau." },
  { "en": "Apa Manfaat Bisa Bahasa Daerah?", "id": "Diterima Lebih Baik Oleh Warga Lokal." },
  { "en": "Apa Itu Keberanian Menolak Ajakan Bukber?", "id": "Tolak Buka Bersama Demi Hemat." },
  { "en": "Apa Itu Keberanian Ziarah Kubur Sendiri?", "id": "Mengunjungi Makam Tanpa Rasa Takut." },
  { "en": "Apa Itu Keberanian Mandi Jenazah?", "id": "Membersihkan Tubuh Orang Meninggal." },
  { "en": "Kenapa Memandikan Jenazah Butuh Nyali?", "id": "Harus Siap Melihat Kondisi Mayat." },
  { "en": "Apa Itu Keberanian Melihat Liang Lahat?", "id": "Menyaksikan Proses Penguburan Jasad." },
  { "en": "Apa Itu Keberanian Tidur Di Kamar Jenazah?", "id": "Menjaga Jasad Di Rumah Sakit." },
  { "en": "Apa Itu Keberanian Menjadi Dokter Forensik?", "id": "Membedah Mayat Untuk Keperluan Hukum." },
  { "en": "Apa Itu Keberanian Menjadi Penggali Kubur?", "id": "Bekerja Di Pemakaman Siang Malam." },
  { "en": "Apa Itu Keberanian Menulis Surat Wasiat?", "id": "Membagi Harta Sebelum Meninggal Dunia." },
  { "en": "Apa Itu Keberanian Membahas Kematian?", "id": "Diskusi Santai Tentang Akhir Hayat." },
  { "en": "Apa Itu Keberanian Pensiun Dini?", "id": "Berhenti Kerja Sebelum Usia Tua." },
  { "en": "Apa Resiko Pensiun Dini?", "id": "Kehilangan Penghasilan Rutin Bulanan." },
  { "en": "Apa Itu Keberanian Memulai Hidup Di Desa?", "id": "Pindah Dari Kota Ke Kampung." },
  { "en": "Apa Itu Bertani Organik?", "id": "Menanam Tanpa Bahan Kimia Berbahaya." },
  { "en": "Apa Itu Keberanian Beternak Lele?", "id": "Budidaya Ikan Di Kolam Terpal." },
  { "en": "Apa Itu Keberanian Menjadi Nelayan?", "id": "Melawan Ombak Laut Demi Ikan." },
  { "en": "Apa Itu Mabuk Laut Kronis?", "id": "Muntah Terus Menerus Di Kapal." },
  { "en": "Apa Itu Keberanian Memegang Belut?", "id": "Menangkap Hewan Licin Dan Berlendir." },
  { "en": "Apa Itu Keberanian Menolak Amplop Suap?", "id": "Tolak Uang Pelicin Dengan Tegas." },
  { "en": "Apa Itu Keberanian Melawan Atasan Koruptif?", "id": "Laporkan Bos Yang Maling Uang." },
  { "en": "Apa Itu Keberanian Demo Mahasiswa?", "id": "Turun Ke Jalan Suarakan Rakyat." },
  { "en": "Apa Resiko Ikut Demonstrasi?", "id": "Bisa Terluka Atau Ditangkap Aparat." },
  { "en": "Apa Itu Gas Air Mata?", "id": "Asap Kimia Perih Di Mata." },
  { "en": "Bagaimana Mengatasi Perih Gas Air Mata?", "id": "Oleskan Pasta Gigi Di Bawah Mata." },
  { "en": "Apa Itu Keberanian Menjadi Tim SAR?", "id": "Mencari Korban Hilang Di Bencana." },
  { "en": "Apa Itu Keberanian Masuk Hutan Larangan?", "id": "Menjelajah Area Keramat Atau Angker." },
  { "en": "Apa Itu Keberanian Mendaki Malam Hari?", "id": "Hiking Saat Gelap Gulita." },
  { "en": "Apa Itu Headlamp (Senter Kepala)?", "id": "Lampu Penerang Jalan Di Kepala." },
  { "en": "Apa Itu Keberanian Tidur Di Tenda?", "id": "Istirahat Di Alam Terbuka." },
  { "en": "Apa Itu Keberanian Buang Air Di Hutan?", "id": "Gali Lubang Dan Tutup Kembali." },
  { "en": "Apa Itu Keberanian Minum Air Sungai?", "id": "Rebus Air Alam Sebelum Diminum." },
  { "en": "Apa Itu Keberanian Makan Ulat Sagu?", "id": "Konsumsi Larva Sebagai Sumber Protein." },
  { "en": "Apa Itu Keberanian Makan Jangkrik Goreng?", "id": "Mencoba Camilan Serangga Ekstrem." },
  { "en": "Apa Itu Keberanian Menolak Warisan?", "id": "Tidak Mau Terima Harta Orang Tua." },
  { "en": "Kenapa Menolak Warisan?", "id": "Menghindari Konflik Dengan Saudara Kandung." },
  { "en": "Apa Itu Keberanian Memutus Hubungan Toksik?", "id": "Tinggalkan Teman Yang Merugikan Mental." },
  { "en": "Apa Itu Keberanian Memblokir Keluarga?", "id": "Putus Kontak Demi Kesehatan Jiwa." },
  { "en": "Apa Itu Keberanian Mengadopsi Anak?", "id": "Merawat Anak Orang Lain Sepenuh Hati." },
  { "en": "Apa Itu Keberanian Menjadi Orang Tua Asuh?", "id": "Biayai Sekolah Anak Kurang Mampu." },
  { "en": "Apa Itu Keberanian Menjadi Donatur Tetap?", "id": "Rutin Sumbang Uang Tiap Bulan." },
  { "en": "Apa Itu Keberanian Wakaf Tanah?", "id": "Serahkan Tanah Untuk Kepentingan Umat." },
  { "en": "Apa Itu Keberanian Meminta Maaf Duluan?", "id": "Turunkan Gengsi Demi Damai." },
  { "en": "Apa Itu Keberanian Mengaku Kalah?", "id": "Terima Kekalahan Dengan Sportif." },
  { "en": "Apa Itu Keberanian Memberi Selamat Lawan?", "id": "Puji Pemenang Meski Hati Sakit." },
  { "en": "Apa Itu Keberanian Menangis Di Bioskop?", "id": "Luapkan Emosi Saat Nonton Film." },
  { "en": "Apa Itu Keberanian Tertawa Keras?", "id": "Ekspresikan Bahagia Tanpa Jaim." },
  { "en": "Apa Itu Keberanian Menari Di Tiktok?", "id": "Buat Konten Joget Di Publik." },
  { "en": "Apa Itu Keberanian Hapus Video Alay?", "id": "Bersihkan Jejak Digital Masa Lalu." },
  { "en": "Apa Itu Keberanian Ganti Gaya Rambut?", "id": "Coba Model Potongan Yang Ekstrem." },
  { "en": "Apa Itu Keberanian Cat Rambut Merah?", "id": "Warnai Rambut Dengan Warna Mencolok." },
  { "en": "Apa Itu Keberanian Pakai Baju Terbuka?", "id": "Nyaman Dengan Kulit Sendiri." },
  { "en": "Apa Itu Keberanian Pakai Hijab Syari?", "id": "Menutup Aurat Sesuai Ajaran Agama." },
  { "en": "Apa Itu Keberanian Hapus Tato?", "id": "Hilangkan Seni Tubuh Permanen." },
  { "en": "Apa Itu Keberanian Tindik Hidung?", "id": "Lubangi Cuping Hidung Untuk Anting." },
  { "en": "Apa Itu Keberanian Operasi Mata?", "id": "Bedah Lasik Agar Bebas Kacamata." },
  { "en": "Apa Itu Keberanian Cabut Gigi Sendiri?", "id": "Tarik Gigi Susu Yang Goyang." },
  { "en": "Apa Itu Keberanian Suntik Vitamin?", "id": "Injeksi Suplemen Ke Pembuluh Darah." },
  { "en": "Apa Itu Keberanian Minum Jamu Pahit?", "id": "Telan Ramuan Herbal Demi Sehat." },
  { "en": "Apa Itu Keberanian Bekam Basah?", "id": "Keluarkan Darah Kotor Lewat Kulit." },
  { "en": "Apa Itu Keberanian Terapi Lintah?", "id": "Biarkan Lintah Hisap Darah Penyakit." },
  { "en": "Apa Itu Keberanian Pijat Kerok?", "id": "Gosok Punggung Pakai Koin Logam." },
  { "en": "Apa Itu Keberanian Akupunktur Wajah?", "id": "Tusuk Jarum Halus Di Muka." },
  { "en": "Apa Itu Keberanian Menolak Vaksin Palsu?", "id": "Cek Keaslian Obat Sebelum Suntik." },
  { "en": "Apa Itu Keberanian Lapor Polisi?", "id": "Adukan Tindak Kejahatan Ke Aparat." },
  { "en": "Apa Itu Keberanian Jadi Saksi Sidang?", "id": "Beri Keterangan Di Depan Hakim." },
  { "en": "Apa Itu Keberanian Gugat Cerai?", "id": "Ajukan Pisah Resmi Di Pengadilan." },
  { "en": "Apa Itu Keberanian Rebut Hak Asuh?", "id": "Perjuangkan Anak Agar Ikut Kita." },
  { "en": "Apa Itu Keberanian Menuntut Gono Gini?", "id": "Minta Pembagian Harta Bersama Adil." },
  { "en": "Apa Itu Keberanian Menolak Rujuk?", "id": "Tidak Mau Kembali Ke Mantan." },
  { "en": "Apa Itu Keberanian Menikah Lagi?", "id": "Bangun Rumah Tangga Baru Setelah Gagal." },
  { "en": "Apa Itu Keberanian Menjadi Ibu Tiri?", "id": "Mengasuh Anak Dari Suami Baru." },
  { "en": "Apa Itu Keberanian Tinggal Dengan Mertua?", "id": "Hidup Satu Atap Dengan Orang Tua." },
  { "en": "Apa Itu Keberanian Pindah Rumah?", "id": "Kemas Barang Dan Huni Tempat Baru." },
  { "en": "Apa Itu Keberanian Renovasi Rumah?", "id": "Bongkar Bangunan Dan Bangun Ulang." },
  { "en": "Apa Itu Keberanian Jual Rumah Warisan?", "id": "Lepas Aset Keluarga Demi Uang." },
  { "en": "Apa Itu Keberanian Kredit Rumah (KPR)?", "id": "Hutang Jangka Panjang Beli Hunian." },
  { "en": "Apa Resiko KPR Ditolak?", "id": "Uang Tanda Jadi Bisa Hangus." },
  { "en": "Apa Itu Keberanian Lelang Rumah?", "id": "Beli Properti Sitaan Bank Murah." },
  { "en": "Apa Itu Keberanian Investasi Emas?", "id": "Beli Logam Mulia Untuk Simpanan." },
  { "en": "Apa Itu Keberanian Main Kripto?", "id": "Beli Mata Uang Digital Resiko Tinggi." },
  { "en": "Apa Itu Keberanian Rugi Saham?", "id": "Terima Kenyataan Uang Hilang Di Pasar." },
  { "en": "Apa Itu Keberanian Pinjam Bank?", "id": "Ajukan Hutang Modal Usaha Besar." },
  { "en": "Apa Itu Keberanian Gadai Barang?", "id": "Jaminkan Harta Demi Uang Tunai." },
  { "en": "Apa Itu Keberanian Menolak Teman Hutang?", "id": "Tegas Bilang Tidak Ada Uang." },
  { "en": "Apa Itu Keberanian Menagih Hutang Saudara?", "id": "Minta Uang Kembali Ke Kakak Adik." },
  { "en": "Apa Itu Keberanian Hidup Tanpa Hutang?", "id": "Beli Sesuatu Hanya Jika Ada Uang." },
  { "en": "Apa Itu Keberanian Pakai Hp Jadul?", "id": "Tidak Malu Pakai Ponsel Lama." },
  { "en": "Apa Itu Keberanian Naik Angkot?", "id": "Gunakan Transportasi Umum Rakyat." },
  { "en": "Apa Itu Keberanian Jalan Kaki?", "id": "Sehatkan Badan Tanpa Kendaraan Bermotor." },
  { "en": "Apa Itu Keberanian Sepeda Ke Kantor?", "id": "Gowes Pagi Tembus Kemacetan Kota." },
  { "en": "Apa Itu Keberanian Makan Di Warteg?", "id": "Nikmati Nasi Sayur Pinggir Jalan." },
  { "en": "Apa Itu Keberanian Bawa Bekal?", "id": "Tidak Gengsi Makan Masakan Rumah." },
  { "en": "Apa Itu Keberanian Masak Sendiri?", "id": "Belajar Mengolah Makanan Di Dapur." },
  { "en": "Apa Itu Keberanian Cuci Piring?", "id": "Bersihkan Sisa Makan Tanpa Pembantu." },
  { "en": "Apa Itu Keberanian Setrika Baju?", "id": "Rapikan Pakaian Sendiri Dengan Panas." },
  { "en": "Apa Itu Keberanian Bersihkan Toilet?", "id": "Sikat Kloset Hingga Kinclong Sendiri." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
