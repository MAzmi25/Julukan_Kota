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


  { "en": "Julukan 'Negeri Piramida' Merujuk Pada Tempat Apa?", "id": "Negara Mesir." },
  { "en": "Julukan 'Negeri Matahari Terbit' Itu Milik Siapa?", "id": "Negara Jepang." },
  { "en": "Julukan 'Kota Pahlawan' Diberikan Pada Wilayah Mana?", "id": "Kota Surabaya." },
  { "en": "Julukan 'Negeri Ginseng' Merujuk Pada Tempat Mana?", "id": "Negara Korea Selatan." },
  { "en": "Julukan 'Negeri Kincir Angin' Adalah Milik Siapa?", "id": "Negara Belanda." },
  { "en": "Julukan 'Kota Hujan' Diberikan Pada Tempat Apa?", "id": "Kota Bogor." },
  { "en": "Julukan 'Negeri Tirai Bambu' Merujuk Pada Siapa?", "id": "Negara Cina." },
  { "en": "Julukan Populer 'Negeri Gajah Putih' Milik Siapa?", "id": "Negara Thailand." },
  { "en": "Gelar 'Kota Pelajar' Diberikan Pada Wilayah Mana?", "id": "Kota Yogyakarta." },
  { "en": "Julukan 'Negeri Kanguru' Merujuk Pada Tempat Mana?", "id": "Negara Australia." },
  { "en": "Sebutan 'Kota Serambi Mekkah' Itu Milik Siapa?", "id": "Kota Banda Aceh." },
  { "en": "Julukan 'Negeri Pizza' Merujuk Pada Wilayah Apa?", "id": "Negara Italia." },
  { "en": "Julukan 'Kota Apel' Diberikan Kepada Tempat Mana?", "id": "Kota Malang." },
  { "en": "Julukan Ikonik 'Anak Benua' Adalah Milik Siapa?", "id": "Negara India." },
  { "en": "Sebutan 'Kota Intan' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Garut." },
  { "en": "Julukan 'Negara Beruang Merah' Itu Milik Siapa?", "id": "Negara Rusia." },
  { "en": "Julukan 'Kota Metropolitan' Merujuk Pada Tempat Apa?", "id": "Kota Jakarta." },
  { "en": "Julukan 'Negeri Paman Sam' Itu Milik Siapa?", "id": "Negara Amerika Serikat." },
  { "en": "Julukan 'Kota Kembang' Diberikan Pada Wilayah Mana?", "id": "Kota Bandung." },
  { "en": "Julukan 'Negeri Samba' Merujuk Pada Tempat Apa?", "id": "Negara Brasil." },
  { "en": "Gelar 'Kota Ukir' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Jepara." },
  { "en": "Julukan 'Negeri Singa' Adalah Milik Tempat Mana?", "id": "Negara Singapura." },
  { "en": "Julukan 'Kota Gudeg' Merujuk Pada Tempat Apa?", "id": "Kota Yogyakarta." },
  { "en": "Julukan 'Negeri Jiran' Itu Diberikan Untuk Siapa?", "id": "Negara Malaysia." },
  { "en": "Sebutan 'Kota Melayu Deli' Merujuk Pada Siapa?", "id": "Kota Medan." },
  { "en": "Julukan 'Negeri Viking' Merujuk Pada Tempat Mana?", "id": "Negara Norwegia." },
  { "en": "Julukan Khas 'Kota Batik' Itu Milik Siapa?", "id": "Kota Pekalongan." },
  { "en": "Sebutan 'Negara Seribu Kuil' Adalah Milik Siapa?", "id": "Negara Thailand." },
  { "en": "Gelar 'Kota Udang' Merujuk Pada Wilayah Mana?", "id": "Kota Cirebon." },
  { "en": "Julukan Indah 'Negeri Kiwi' Itu Milik Siapa?", "id": "Negara Selandia Baru." },
  { "en": "Julukan 'Kota Reog' Merujuk Pada Tempat Apa?", "id": "Kabupaten Ponorogo." },
  { "en": "Julukan 'Negeri Seribu Danau' Itu Milik Siapa?", "id": "Negara Finlandia." },
  { "en": "Sebutan 'Kota Anging Mamiri' Merujuk Pada Siapa?", "id": "Kota Makassar." },
  { "en": "Julukan 'Negeri Matador' Merujuk Pada Tempat Mana?", "id": "Negara Spanyol." },
  { "en": "Gelar 'Kota Tasbih' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Tasikmalaya." },
  { "en": "Julukan 'Zamrud Khatulistiwa' Merujuk Pada Tempat Apa?", "id": "Negara Indonesia." },
  { "en": "Sebutan 'Kota Pempek' Merujuk Pada Wilayah Mana?", "id": "Kota Palembang." },
  { "en": "Julukan 'Negeri Pecahan Es' Itu Milik Siapa?", "id": "Negara Kanada." },
  { "en": "Sebutan 'Venesia Dari Timur' Merujuk Pada Siapa?", "id": "Kota Banjarmasin." },
  { "en": "Gelar 'Mutiara Dari Khatulistiwa' Diberikan Pada Siapa?", "id": "Negara Indonesia." },
  { "en": "Sebutan 'Kota Jenderal' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Purworejo." },
  { "en": "Julukan 'Negeri Es Dan Api' Itu Milik Siapa?", "id": "Negara Islandia." },
  { "en": "Julukan 'Kota Minyak' Diberikan Pada Wilayah Apa?", "id": "Kota Balikpapan." },
  { "en": "Gelar 'Lumbung Padi Asia Tenggara' Milik Siapa?", "id": "Negara Thailand." },
  { "en": "Julukan 'Kota Gaplek' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Wonogiri." },
  { "en": "Sebutan 'The Land Of Poets' Itu Milik Siapa?", "id": "Negara Chili." },
  { "en": "Julukan 'Kota Madani' Merujuk Pada Tempat Apa?", "id": "Kota Pekanbaru." },
  { "en": "Gelar 'Negeri Alpen' Diberikan Kepada Wilayah Mana?", "id": "Negara Swiss." },
  { "en": "Julukan 'Kota Angin' Merujuk Pada Tempat Apa?", "id": "Kabupaten Nganjuk." },
  { "en": "Sebutan 'Macan Asia' Itu Merujuk Pada Siapa?", "id": "Negara Singapura." },
  { "en": "Julukan 'Kota Khatulistiwa' Merujuk Pada Wilayah Mana?", "id": "Kota Pontianak." },
  { "en": "Julukan 'Negeri Lumbung Padi' Adalah Milik Siapa?", "id": "Negara Filipina." },
  { "en": "Sebutan 'Kota Beras' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Delanggu, Klaten." },
  { "en": "Julukan 'Negeri Sepatu Bot' Itu Milik Siapa?", "id": "Negara Italia." },
  { "en": "Julukan Istimewa 'Kota Manise' Merujuk Pada Siapa?", "id": "Kota Ambon." },
  { "en": "Gelar 'Negara Petro Dolar' Adalah Milik Siapa?", "id": "Negara Brunei Darussalam." },
  { "en": "Sebutan 'The Jewel Of Java' Merujuk Pada?", "id": "Kabupaten Bantul." },
  { "en": "Julukan Unik 'Negeri Naga Guntur' Milik Siapa?", "id": "Negara Bhutan." },
  { "en": "Julukan 'Kota Bahari' Merujuk Pada Wilayah Apa?", "id": "Kota Tegal." },
  { "en": "Gelar 'Negeri Maple' Adalah Milik Tempat Mana?", "id": "Negara Kanada." },
  { "en": "Sebutan 'Kota Pensiun' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Purwakarta." },
  { "en": "Julukan 'Negeri Minyak' Merujuk Pada Tempat Apa?", "id": "Negara Arab Saudi." },
  { "en": "Julukan 'Kota Emas' Diberikan Pada Wilayah Mana?", "id": "Kota Timika." },
  { "en": "Julukan Populer 'Negeri Zamrud' Itu Milik Siapa?", "id": "Negara Irlandia." },
  { "en": "Gelar 'Kota Seribu Sungai' Diberikan Kepada Siapa?", "id": "Kota Banjarmasin." },
  { "en": "Julukan 'Negeri Tango' Merujuk Pada Tempat Mana?", "id": "Negara Argentina." },
  { "en": "Julukan Khas 'Kota Kretek' Itu Milik Siapa?", "id": "Kota Kudus." },
  { "en": "Sebutan 'Jantung Kegelapan Afrika' Merujuk Pada Siapa?", "id": "Negara Kongo." },
  { "en": "Gelar 'Kota Seribu Industri' Adalah Milik Siapa?", "id": "Kota Tangerang." },
  { "en": "Julukan 'Negeri Bulan Sabit' Merujuk Pada Siapa?", "id": "Negara Turki." },
  { "en": "Julukan 'Kota Mangga' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Indramayu." },
  { "en": "Sebutan 'The Land Of Rising Sun' Milik Siapa?", "id": "Negara Jepang." },
  { "en": "Julukan Indah 'Kota Tinutuan' Itu Milik Siapa?", "id": "Kota Manado." },
  { "en": "Julukan 'Negeri Atas Awan' Merujuk Pada Apa?", "id": "Negara Nepal." },
  { "en": "Sebutan 'Kota Santri' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Jombang." },
  { "en": "Julukan 'Negeri Kaum Inca' Adalah Milik Siapa?", "id": "Negara Peru." },
  { "en": "Julukan 'Kota Patriot' Diberikan Pada Wilayah Apa?", "id": "Kota Bekasi." },
  { "en": "Gelar 'Negeri Cokelat' Adalah Milik Tempat Mana?", "id": "Negara Swiss." },
  { "en": "Julukan Populer 'Kota Seribu Pinang' Milik Siapa?", "id": "Kota Jayapura." },
  { "en": "Julukan 'Negara Seribu Pagoda' Merujuk Pada Siapa?", "id": "Negara Myanmar." },
  { "en": "Gelar 'Kota Baja' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Cilegon." },
  { "en": "Julukan Terkenal 'Negeri Tartan' Adalah Milik Siapa?", "id": "Negara Skotlandia." },
  { "en": "Sebutan 'The Big Durian' Merujuk Pada Tempat Mana?", "id": "Kota Jakarta." },
  { "en": "Julukan 'Negeri Roti Lapis' Itu Milik Siapa?", "id": "Negara Denmark." },
  { "en": "Sebutan 'Kota Sate' Merujuk Pada Wilayah Apa?", "id": "Kabupaten Blora." },
  { "en": "Gelar 'Negeri Karpet' Adalah Milik Tempat Mana?", "id": "Negara Turkmenistan." },
  { "en": "Julukan 'Kota Seribu Benteng' Merujuk Pada Siapa?", "id": "Kota Ternate." },
  { "en": "Sebutan 'Mutiara Laut Karibia' Diberikan Pada Siapa?", "id": "Negara Kuba." },
  { "en": "Gelar 'Kota Gethuk' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Magelang." },
  { "en": "Julukan 'Negeri Firaun' Adalah Milik Tempat Mana?", "id": "Negara Mesir." },
  { "en": "Julukan Lain 'Kota Lumpia' Itu Milik Siapa?", "id": "Kota Semarang." },
  { "en": "Julukan 'Negeri Kopi' Merujuk Pada Tempat Mana?", "id": "Negara Kolombia." },
  { "en": "Gelar 'Kota Seribu Goa' Adalah Milik Siapa?", "id": "Kabupaten Pacitan." },
  { "en": "Julukan 'Negeri Para Pelaut' Itu Milik Siapa?", "id": "Negara Portugal." },
  { "en": "Julukan 'Kota Rempah' Merujuk Pada Wilayah Apa?", "id": "Kota Ternate." },
  { "en": "Gelar 'Negara Kepulauan' Diberikan Pada Wilayah Mana?", "id": "Negara Indonesia." },
  { "en": "Sebutan Khas 'Kota Tauco' Itu Milik Siapa?", "id": "Kabupaten Cianjur." },
  { "en": "Julukan 'The Land Of Morning Calm' Milik Siapa?", "id": "Negara Korea Selatan." },
  { "en": "Julukan 'Kota Seribu Candi' Merujuk Pada Tempat Apa?", "id": "Negara Kamboja." },
  { "en": "Sebutan 'Kota Salak' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Sleman." },
  { "en": "Gelar 'Negeri Seribu Bukit' Adalah Milik Siapa?", "id": "Negara Rwanda." },
  { "en": "Julukan 'Kota Seribu Kelenteng' Itu Milik Siapa?", "id": "Kota Singkawang." },
  { "en": "Sebutan 'Negeri Tulip' Merujuk Pada Wilayah Mana?", "id": "Negara Belanda." },
  { "en": "Julukan 'Kota Susu' Diberikan Pada Tempat Apa?", "id": "Kabupaten Boyolali." },
  { "en": "Gelar 'Negeri Awan Putih Panjang' Milik Siapa?", "id": "Negara Selandia Baru." },
  { "en": "Sebutan 'Kota Mendoan' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Banyumas." },
  { "en": "Julukan 'The Pearl Of Africa' Itu Milik Siapa?", "id": "Negara Uganda." },
  { "en": "Gelar 'Kota Seribu Umbul' Diberikan Pada Siapa?", "id": "Kabupaten Klaten." },
  { "en": "Sebutan 'Negeri Ratu Sheba' Merujuk Pada Apa?", "id": "Negara Yaman." },
  { "en": "Julukan 'Kota Swike' Adalah Milik Tempat Mana?", "id": "Kabupaten Grobogan." },
  { "en": "Gelar 'Negeri Para Penyair' Adalah Milik Siapa?", "id": "Negara Chili." },
  { "en": "Julukan 'Kota Seribu Air Terjun' Milik Siapa?", "id": "Kabupaten Lumajang." },
  { "en": "Sebutan 'Negeri Tanpa Malam' Merujuk Pada Apa?", "id": "Negara Norwegia." },
  { "en": "Gelar 'Kota Onde-Onde' Diberikan Pada Wilayah Mana?", "id": "Kota Mojokerto." },
  { "en": "Julukan 'Negeri Elang' Adalah Milik Tempat Mana?", "id": "Negara Albania." },
  { "en": "Sebutan 'Kota Angklung' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Bandung." },
  { "en": "Gelar 'The Gift Of The Nile' Milik Siapa?", "id": "Negara Mesir." },
  { "en": "Julukan 'Kota Tahu' Diberikan Pada Wilayah Apa?", "id": "Kabupaten Sumedang." },
  { "en": "Sebutan 'Negeri Kastil' Merujuk Pada Tempat Mana?", "id": "Negara Wales." },
  { "en": "Gelar 'Kota Keripik' Diberikan Pada Wilayah Mana?", "id": "Kota Bandar Lampung." },
  { "en": "Julukan 'Negeri Es' Adalah Milik Tempat Mana?", "id": "Negara Islandia." },
  { "en": "Sebutan 'Kota Jenang' Merujuk Pada Wilayah Apa?", "id": "Kabupaten Kudus." },
  { "en": "Gelar 'Negeri Seribu Mata Air' Milik Siapa?", "id": "Negara Hongaria." },
  { "en": "Julukan 'Kota Seribu Taman' Diberikan Pada Siapa?", "id": "Kota Balikpapan." },
  { "en": "Sebutan 'Negeri Pohon Aras' Itu Milik Siapa?", "id": "Negara Lebanon." },
  { "en": "Gelar 'Kota Sapi' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Boyolali." },
  { "en": "Julukan 'Negeri Mata Air Abadi' Milik Siapa?", "id": "Negara Meksiko." },
  { "en": "Sebutan 'Kota Marmer' Merujuk Pada Wilayah Apa?", "id": "Kabupaten Tulungagung." },
  { "en": "Gelar 'Cockpit Of Europe' Diberikan Pada Siapa?", "id": "Negara Belgia." },
  { "en": "Julukan 'Kota Manis' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Ciamis." },
  { "en": "Sebutan 'Negeri Anggur' Itu Adalah Milik Siapa?", "id": "Negara Prancis." },
  { "en": "Gelar 'Kota Beriman' Merujuk Pada Wilayah Mana?", "id": "Kota Balikpapan." },
  { "en": "Julukan 'Negeri Perdamaian' Itu Adalah Milik Siapa?", "id": "Negara Kosta Rika." },
  { "en": "Sebutan 'Kota Dodol' Merujuk Pada Wilayah Apa?", "id": "Kabupaten Garut." },
  { "en": "Gelar 'Negeri Dewi Pagi' Adalah Milik Siapa?", "id": "Negara Korea Selatan." },
  { "en": "Julukan 'Kota Dawet' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Banjarnegara." },
  { "en": "Sebutan 'Negeri Kayu Manis' Itu Milik Siapa?", "id": "Negara Sri Lanka." },
  { "en": "Gelar 'Kota Santri' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Tasikmalaya." },
  { "en": "Julukan 'Negeri Hoki' Adalah Milik Tempat Mana?", "id": "Negara Kanada." },
  { "en": "Sebutan 'Kota Terasi' Merujuk Pada Wilayah Apa?", "id": "Kota Cirebon." },
  { "en": "Gelar 'The Land Of Milk And Honey' Milik Siapa?", "id": "Negara Lebanon." },
  { "en": "Julukan 'Kota Nanas' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Subang." },
  { "en": "Sebutan 'Negeri Sinterklas' Itu Adalah Milik Siapa?", "id": "Negara Finlandia." },
  { "en": "Gelar 'Kota Asin' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Pati." },
  { "en": "Julukan 'Negeri Seribu Rempah' Itu Milik Siapa?", "id": "Negara India." },
  { "en": "Sebutan 'Kota Benteng' Merujuk Pada Wilayah Apa?", "id": "Kota Tangerang." },
  { "en": "Gelar 'Pulau Dewata' Adalah Milik Tempat Mana?", "id": "Provinsi Bali." },
  { "en": "Julukan 'Negeri Ular' Adalah Milik Tempat Mana?", "id": "Negara Mozambik." },
  { "en": "Sebutan 'Kota Belimbing' Merujuk Pada Wilayah Apa?", "id": "Kota Depok." },
  { "en": "Gelar 'Negeri Kuda' Adalah Milik Tempat Mana?", "id": "Negara Mongolia." },
  { "en": "Julukan 'Kota Tembakau' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Temanggung." },
  { "en": "Sebutan 'Negeri Sutra' Itu Adalah Milik Siapa?", "id": "Negara Cina." },
  { "en": "Gelar 'Kota Dingin' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Wonosobo." },
  { "en": "Julukan 'Negeri Seribu Pulau' Itu Milik Siapa?", "id": "Negara Kroasia." },
  { "en": "Sebutan 'Kota Cendol' Merujuk Pada Wilayah Apa?", "id": "Kabupaten Jombang." },
  { "en": "Gelar 'Negeri Para Filsuf' Adalah Milik Siapa?", "id": "Negara Yunani." },
  { "en": "Julukan 'Kota Beras' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Cianjur." },
  { "en": "Sebutan 'Negeri Matahari Tengah Malam' Milik Siapa?", "id": "Negara Norwegia." },
  { "en": "Gelar 'Kota Seribu Bunga' Merujuk Pada Siapa?", "id": "Kota Magelang." },
  { "en": "Julukan 'Negeri Emas' Adalah Milik Tempat Mana?", "id": "Negara Ghana." },
  { "en": "Sebutan 'Jepangnya Indonesia' Merujuk Pada Wilayah Apa?", "id": "Kota Tegal." },
  { "en": "Gelar 'Negeri Senyum' Adalah Milik Tempat Mana?", "id": "Negara Thailand." },
  { "en": "Julukan 'Kota Soto' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Lamongan." },
  { "en": "Sebutan 'Negeri Angin' Itu Adalah Milik Siapa?", "id": "Negara Denmark." },
  { "en": "Gelar 'Kota Serambi Roma' Merujuk Pada Siapa?", "id": "Kota Ende." },
  { "en": "Julukan 'Negeri Api' Adalah Milik Tempat Mana?", "id": "Negara Azerbaijan." },
  { "en": "Sebutan 'Kota Telur Asin' Merujuk Pada Apa?", "id": "Kabupaten Brebes." },
  { "en": "Gelar 'Tanah Para Raja' Adalah Milik Siapa?", "id": "Negara Swedia." },
  { "en": "Julukan 'Paris Van Java' Merujuk Pada Wilayah Mana?", "id": "Kota Bandung." },
  { "en": "Sebutan 'Negeri Roti Jahe' Itu Milik Siapa?", "id": "Negara Jerman." },
  { "en": "Gelar 'Kota Sejuta Bunga' Merujuk Pada Siapa?", "id": "Kota Tomohon." },
  { "en": "Julukan 'Negeri Perak' Adalah Milik Tempat Mana?", "id": "Negara Argentina." },
  { "en": "Sebutan 'Kota Gurindam' Merujuk Pada Wilayah Apa?", "id": "Kota Tanjungpinang." },
  { "en": "Gelar 'Negara Hati Hangat Afrika' Milik Siapa?", "id": "Negara Malawi." },
  { "en": "Julukan 'The Big Apple' Merujuk Pada Wilayah Mana?", "id": "Kota New York." },
  { "en": "Sebutan 'Negeri Kopi' Itu Adalah Milik Siapa?", "id": "Negara Brasil." },
  { "en": "Gelar 'Kota Pendidikan' Merujuk Pada Wilayah Mana?", "id": "Kota Malang." },
  { "en": "Julukan 'Negeri Bunga' Adalah Milik Tempat Mana?", "id": "Negara Belanda." },
  { "en": "Sebutan 'Kota 1001 Malam' Merujuk Pada Siapa?", "id": "Kota Baghdad." },
  { "en": "Gelar 'Tanah Air Puisi Dan Cinta' Milik Siapa?", "id": "Negara Iran." },
  { "en": "Julukan 'Kota Megapolitan' Merujuk Pada Wilayah Mana?", "id": "Kota Jakarta." },
  { "en": "Sebutan 'Negeri Kebebasan' Itu Milik Siapa?", "id": "Negara Liberia." },
  { "en": "Gelar 'Kota Gamelan' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Wonogiri." },
  { "en": "Julukan 'Negeri Keju' Adalah Milik Tempat Mana?", "id": "Negara Swiss." },
  { "en": "Sebutan 'Kota Pelabuhan' Merujuk Pada Wilayah Apa?", "id": "Kota Rotterdam." },
  { "en": "Gelar 'Negeri Kebahagiaan' Adalah Milik Siapa?", "id": "Negara Bhutan." },
  { "en": "Julukan 'Kota Laskar Pelangi' Merujuk Pada Siapa?", "id": "Kabupaten Belitung Timur." },
  { "en": "Sebutan 'Negeri Gunung' Itu Adalah Milik Siapa?", "id": "Negara Swiss." },
  { "en": "Gelar 'Kota Kenangan' Merujuk Pada Wilayah Mana?", "id": "Kota Pematangsiantar." },
  { "en": "Julukan 'Negeri Tetangga Baik' Itu Milik Siapa?", "id": "Negara Austria." },
  { "en": "Sebutan 'Kota Mode' Merujuk Pada Wilayah Apa?", "id": "Kota Milan." },
  { "en": "Gelar 'Negeri Harmoni' Adalah Milik Siapa?", "id": "Negara Indonesia." },
  { "en": "Julukan 'Kota Cokelat' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Pidie Jaya." },
  { "en": "Sebutan 'Negeri Di Bawah Angin' Milik Siapa?", "id": "Negara Malaysia." },
  { "en": "Gelar 'Kota Bertuah' Merujuk Pada Wilayah Mana?", "id": "Kota Pekanbaru." },
  { "en": "Julukan 'Kota Seribu Gereja' Merujuk Pada Tempat Apa?", "id": "Kota Praha." },
  { "en": "Sebutan 'Kota Durian' Diberikan Pada Wilayah Mana?", "id": "Kota Medan." },
  { "en": "Gelar 'Negeri Pulau Rempah' Adalah Milik Siapa?", "id": "Negara Grenada." },
  { "en": "Julukan 'Kota Intan' Itu Merujuk Pada Wilayah Mana?", "id": "Kabupaten Martapura." },
  { "en": "Sebutan 'Negeri Tembaga' Merujuk Pada Wilayah Mana?", "id": "Negara Zambia." },
  { "en": "Julukan 'Kota Minyak' Diberikan Pada Tempat Apa?", "id": "Kabupaten Cepu." },
  { "en": "Gelar 'Tanah Air Orang Franka' Adalah Milik Siapa?", "id": "Negara Prancis." },
  { "en": "Sebutan 'Kota Seribu Sungai' Merujuk Pada Siapa?", "id": "Kota Banjarmasin." },
  { "en": "Julukan 'Negeri Bawang Putih' Itu Milik Siapa?", "id": "Negara Korea Selatan." },
  { "en": "Gelar 'Kota Satria' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Purwokerto." },
  { "en": "Sebutan 'Negara Kepulauan Rempah' Merujuk Pada Apa?", "id": "Negara Komoro." },
  { "en": "Julukan 'Kota Gajah' Adalah Milik Tempat Mana?", "id": "Kota Metro." },
  { "en": "Gelar 'Negeri Wol' Adalah Milik Tempat Mana?", "id": "Negara Australia." },
  { "en": "Julukan 'Kota Seribu Bukit' Diberikan Pada Siapa?", "id": "Kota Roma." },
  { "en": "Sebutan 'Negeri Pulau Merah' Merujuk Pada Apa?", "id": "Negara Madagaskar." },
  { "en": "Gelar 'Kota Bahari' Diberikan Pada Wilayah Mana?", "id": "Kota Cirebon." },
  { "en": "Julukan 'Negeri Musik Klasik' Adalah Milik Siapa?", "id": "Negara Austria." },
  { "en": "Sebutan 'Kota Peuyeum' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Bandung." },
  { "en": "Gelar 'Negeri Serigala Abu-abu' Milik Siapa?", "id": "Negara Turki." },
  { "en": "Julukan 'Kota Bersejarah' Diberikan Pada Wilayah Apa?", "id": "Kota Yogyakarta." },
  { "en": "Sebutan 'Negeri Raja' Merujuk Pada Tempat Mana?", "id": "Negara Ethiopia." },
  { "en": "Gelar 'Kota Daun' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Bireuen." },
  { "en": "Julukan 'Negeri Ajaib Musim Dingin' Milik Siapa?", "id": "Negara Rusia." },
  { "en": "Sebutan 'Kota Perjuangan' Merujuk Pada Wilayah Apa?", "id": "Kota Surabaya." },
  { "en": "Gelar 'Negeri Kopi Dan Bunga' Milik Siapa?", "id": "Negara Kolombia." },
  { "en": "Julukan 'Kota Wisata' Diberikan Pada Siapa?", "id": "Kota Batu." },
  { "en": "Sebutan 'Negeri Bunga Sakura' Itu Milik Siapa?", "id": "Negara Jepang." },
  { "en": "Gelar 'Kota Bengawan' Merujuk Pada Wilayah Mana?", "id": "Kota Surakarta." },
  { "en": "Julukan 'Negeri Seribu Danau Biru' Milik Siapa?", "id": "Negara Finlandia." },
  { "en": "Sebutan 'Kota Lawet' Merujuk Pada Wilayah Apa?", "id": "Kabupaten Kebumen." },
  { "en": "Gelar 'Negeri Tahta Suci' Diberikan Pada Siapa?", "id": "Negara Vatikan." },
  { "en": "Julukan 'Kota Meteorit' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Pungging." },
  { "en": "Sebutan 'Negeri Matahari Terbenam' Itu Milik Siapa?", "id": "Negara Maroko." },
  { "en": "Gelar 'Kota Nyiur Melambai' Merujuk Pada Mana?", "id": "Kabupaten Minahasa Utara." },
  { "en": "Julukan 'Negeri Gunung Berapi' Adalah Milik Siapa?", "id": "Negara Islandia." },
  { "en": "Sebutan 'Kota Wayang' Merujuk Pada Wilayah Apa?", "id": "Kabupaten Wonogiri." },
  { "en": "Gelar 'Negeri Bunga Tulip' Adalah Milik Siapa?", "id": "Negara Belanda." },
  { "en": "Julukan 'Kota Ombak' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Nias." },
  { "en": "Sebutan 'Negeri Cinta' Itu Adalah Milik Siapa?", "id": "Negara Prancis." },
  { "en": "Gelar 'Kota Seribu Masjid' Merujuk Pada Mana?", "id": "Kota Lombok." },
  { "en": "Julukan 'Negeri Mutiara Hitam' Adalah Milik Mana?", "id": "Negara Haiti." },
  { "en": "Sebutan 'Kota Perwira' Merujuk Pada Wilayah Apa?", "id": "Kabupaten Purbalingga." },
  { "en": "Gelar 'The Land Of White Elephant' Milik Siapa?", "id": "Negara Thailand." },
  { "en": "Julukan 'Kota Keraton' Diberikan Pada Wilayah Mana?", "id": "Kota Surakarta." },
  { "en": "Sebutan 'Negeri Angin Puyuh' Itu Milik Siapa?", "id": "Negara Amerika Serikat." },
  { "en": "Gelar 'Kota Adipura' Merujuk Pada Wilayah Mana?", "id": "Kota Surabaya." },
  { "en": "Julukan 'Negeri Seribu Bahasa' Itu Milik Siapa?", "id": "Negara India." },
  { "en": "Sebutan 'Kota Agropolitan' Merujuk Pada Wilayah Apa?", "id": "Kota Pagar Alam." },
  { "en": "Gelar 'Pulau Surga' Adalah Milik Tempat Mana?", "id": "Provinsi Bali." },
  { "en": "Julukan 'Negeri Salju' Adalah Milik Tempat Mana?", "id": "Negara Kanada." },
  { "en": "Sebutan 'Kota Tenun' Merujuk Pada Wilayah Apa?", "id": "Kabupaten Sikka." },
  { "en": "Gelar 'Negeri Kupu-kupu' Adalah Milik Tempat Mana?", "id": "Negara Taiwan." },
  { "en": "Julukan 'Kota Angin Mamiri' Diberikan Pada Siapa?", "id": "Kota Makassar." },
  { "en": "Sebutan 'Negeri Kincir Air' Itu Milik Siapa?", "id": "Negara Belanda." },
  { "en": "Gelar 'Kota Sagu' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Sorong Selatan." },
  { "en": "Julukan 'Negeri Seribu Warna' Itu Milik Siapa?", "id": "Negara Afrika Selatan." },
  { "en": "Sebutan 'Kota Berhias' Merujuk Pada Wilayah Apa?", "id": "Kota Jember." },
  { "en": "Gelar 'Negeri Para Dewa' Adalah Milik Siapa?", "id": "Negara Yunani." },
  { "en": "Julukan 'Kota Kenari' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Alor." },
  { "en": "Sebutan 'Negeri Matahari Tak Pernah Tenggelam' Milik Siapa?", "id": "Negara Inggris." },
  { "en": "Gelar 'Kota Tepian' Merujuk Pada Wilayah Mana?", "id": "Kota Samarinda." },
  { "en": "Julukan 'Negeri Es Abadi' Adalah Milik Mana?", "id": "Negara Greenland." },
  { "en": "Sebutan 'Kota Tapai' Merujuk Pada Wilayah Apa?", "id": "Kabupaten Bondowoso." },
  { "en": "Gelar 'Negeri Senja' Adalah Milik Tempat Mana?", "id": "Negara Argentina." },
  { "en": "Julukan 'Kota Budaya' Diberikan Pada Wilayah Mana?", "id": "Kota Yogyakarta." },
  { "en": "Sebutan 'Negeri Piza Dan Pasta' Itu Milik Siapa?", "id": "Negara Italia." },
  { "en": "Gelar 'Kota Barokah' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Kediri." },
  { "en": "Julukan 'Negeri Tarian Samba' Itu Milik Siapa?", "id": "Negara Brasil." },
  { "en": "Sebutan 'Kota Industri' Merujuk Pada Wilayah Apa?", "id": "Kota Cilegon." },
  { "en": "Gelar 'Negeri Dua Benua' Adalah Milik Siapa?", "id": "Negara Turki." },
  { "en": "Julukan 'Kota Ingkar Janji' Merujuk Pada Siapa?", "id": "Kabupaten Blitar." },
  { "en": "Sebutan 'Negeri Gletser' Itu Adalah Milik Siapa?", "id": "Negara Islandia." },
  { "en": "Gelar 'Kota Seni' Merujuk Pada Wilayah Mana?", "id": "Kota Ubud." },
  { "en": "Julukan 'Negeri Terbitnya Matahari' Milik Siapa?", "id": "Negara Jepang." },
  { "en": "Sebutan 'Kota Lempung' Merujuk Pada Wilayah Apa?", "id": "Kabupaten Purwakarta." },
  { "en": "Gelar 'The Land Of Opportunity' Milik Siapa?", "id": "Negara Amerika Serikat." },
  { "en": "Julukan 'Kota Seribu Sisi' Merujuk Pada Mana?", "id": "Kota Praha." },
  { "en": "Sebutan 'Negeri Pulau Cinta' Itu Milik Siapa?", "id": "Negara Siprus." },
  { "en": "Gelar 'Kota Toleransi' Merujuk Pada Wilayah Mana?", "id": "Kota Salatiga." },
  { "en": "Julukan 'Negeri Naga Asia' Adalah Milik Mana?", "id": "Negara Taiwan." },
  { "en": "Sebutan 'Africa Van Java' Merujuk Pada Wilayah Apa?", "id": "Kabupaten Situbondo." },
  { "en": "Gelar 'Negeri Tembok Besar' Adalah Milik Siapa?", "id": "Negara Cina." },
  { "en": "Julukan 'Kota Kopi' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Sidikalang." },
  { "en": "Sebutan 'Negeri Hutan Beton' Itu Milik Siapa?", "id": "Kota New York." },
  { "en": "Gelar 'Kota Hantu' Merujuk Pada Wilayah Mana?", "id": "Kota Chernobyl." },
  { "en": "Julukan 'Negeri Seribu Pulau Tropis' Milik Siapa?", "id": "Negara Maladewa." },
  { "en": "Sebutan 'Kota Apel Washington' Merujuk Pada Apa?", "id": "Kota Wenatchee." },
  { "en": "Gelar 'The Windy City' Diberikan Pada Siapa?", "id": "Kota Chicago." },
  { "en": "Julukan 'Negeri Danau-danau Besar' Merujuk Pada Mana?", "id": "Negara Kanada." },
  { "en": "Sebutan 'Kota Malaikat' Itu Adalah Milik Siapa?", "id": "Kota Los Angeles." },
  { "en": "Gelar 'Negeri Fjord' Adalah Milik Tempat Mana?", "id": "Negara Norwegia." },
  { "en": "Julukan 'Kota Baja' Diberikan Pada Wilayah Mana?", "id": "Kota Pittsburgh." },
  { "en": "Sebutan 'Negeri Bawah Laut' Itu Milik Siapa?", "id": "Negara Belanda." },
  { "en": "Gelar 'Kota Saudara' Merujuk Pada Wilayah Mana?", "id": "Kota Philadelphia." },
  { "en": "Julukan 'Negeri Kuda Pacu' Adalah Milik Mana?", "id": "Negara Hungaria." },
  { "en": "Sebutan 'Kota Abadi' Merujuk Pada Wilayah Apa?", "id": "Kota Roma." },
  { "en": "Gelar 'Negeri Anggur Dan Keju' Milik Siapa?", "id": "Negara Prancis." },
  { "en": "Julukan 'Kota Seribu Benteng' Merujuk Pada Apa?", "id": "Negara Luksemburg." },
  { "en": "Sebutan 'Kota Kerupuk' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Sidoarjo." },
  { "en": "Gelar 'Negeri Seribu Keajaiban' Adalah Milik Siapa?", "id": "Negara Yordania." },
  { "en": "Julukan 'Kota Gula' Itu Merujuk Pada Wilayah Mana?", "id": "Kota Situbondo." },
  { "en": "Sebutan 'Negeri Pulau Merica' Merujuk Pada Wilayah Mana?", "id": "Negara Grenada." },
  { "en": "Julukan 'Kota Seribu Bukit' Diberikan Pada Siapa?", "id": "Kabupaten Wonogiri." },
  { "en": "Gelar 'Tanah Air Shakespeare' Adalah Milik Siapa?", "id": "Negara Inggris." },
  { "en": "Sebutan 'Kota Gerbang Mas' Merujuk Pada Siapa?", "id": "Kota San Francisco." },
  { "en": "Julukan 'Negeri Emas Dan Perak' Itu Milik Siapa?", "id": "Negara Bolivia." },
  { "en": "Gelar 'Kota Bunga' Diberikan Pada Wilayah Mana?", "id": "Kota Tomohon." },
  { "en": "Sebutan 'Negara Kunci Mediterania' Merujuk Pada Apa?", "id": "Negara Malta." },
  { "en": "Julukan 'Kota Berlian' Adalah Milik Tempat Mana?", "id": "Kota Amsterdam." },
  { "en": "Gelar 'Negeri Seribu Legenda' Adalah Milik Siapa?", "id": "Negara Rumania." },
  { "en": "Julukan 'Kota Kain Tenun' Diberikan Pada Siapa?", "id": "Kabupaten Wajo." },
  { "en": "Sebutan 'Negeri Pulau Emas' Merujuk Pada Apa?", "id": "Negara Siprus." },
  { "en": "Gelar 'Kota Pelaut' Diberikan Pada Wilayah Mana?", "id": "Kota Lisbon." },
  { "en": "Julukan 'Negeri Bambu Kuning' Adalah Milik Siapa?", "id": "Negara Vietnam." },
  { "en": "Sebutan 'Kota Jam Gadang' Merujuk Pada Mana?", "id": "Kota Bukittinggi." },
  { "en": "Gelar 'Negeri Kincir Angin Dan Tulip' Milik Siapa?", "id": "Negara Belanda." },
  { "en": "Julukan 'Kota Angin Ribut' Diberikan Pada Apa?", "id": "Kota Chicago." },
  { "en": "Sebutan 'Negeri Dua Samudra' Merujuk Pada Mana?", "id": "Negara Panama." },
  { "en": "Gelar 'Kota Seribu Jendela' Diberikan Pada Mana?", "id": "Kota Berat." },
  { "en": "Julukan 'Negeri Matahari Terbit' Milik Siapa?", "id": "Negara Jepang." },
  { "en": "Sebutan 'Kota Seribu Gereja Tua' Merujuk Pada Apa?", "id": "Kota Axum." },
  { "en": "Gelar 'Negeri Bunga Anyelir' Adalah Milik Siapa?", "id": "Negara Portugal." },
  { "en": "Julukan 'Kota Proklamator' Diberikan Pada Siapa?", "id": "Kabupaten Blitar." },
  { "en": "Sebutan 'Negeri Pulau Hijau' Itu Milik Siapa?", "id": "Negara Irlandia." },
  { "en": "Gelar 'Kota Seni Dan Budaya' Merujuk Pada Mana?", "id": "Kota Florence." },
  { "en": "Julukan 'Negeri Seribu Danau Dan Hutan' Milik Siapa?", "id": "Negara Finlandia." },
  { "en": "Sebutan 'Kota Seribu Patung' Merujuk Pada Apa?", "id": "Kota Praha." },
  { "en": "Gelar 'Negeri Mawar' Diberikan Pada Siapa?", "id": "Negara Bulgaria." },
  { "en": "Julukan 'Kota Seribu Jembatan' Diberikan Pada Mana?", "id": "Kota Hamburg." },
  { "en": "Sebutan 'Negeri Pohon Zaitun' Itu Milik Siapa?", "id": "Negara Yunani." },
  { "en": "Gelar 'Kota Paling Romantis' Merujuk Pada Mana?", "id": "Kota Paris." },
  { "en": "Julukan 'Negeri Matahari Bersinar' Adalah Milik Siapa?", "id": "Negara Namibia." },
  { "en": "Sebutan 'Kota Cahaya' Merujuk Pada Wilayah Apa?", "id": "Kota Paris." },
  { "en": "Gelar 'Negeri Seribu Danau' Adalah Milik Siapa?", "id": "Negara Swedia." },
  { "en": "Julukan 'Kota Tiga Budaya' Diberikan Pada Mana?", "id": "Kota Toledo." },
  { "en": "Sebutan 'Negeri Langit Biru' Itu Milik Siapa?", "id": "Negara Mongolia." },
  { "en": "Gelar 'Kota Musik' Merujuk Pada Wilayah Mana?", "id": "Kota Wina." },
  { "en": "Julukan 'Negeri Seribu Mutiara' Adalah Milik Mana?", "id": "Negara Bahrain." },
  { "en": "Sebutan 'Kota Maritim' Merujuk Pada Wilayah Apa?", "id": "Kota Liverpool." },
  { "en": "Gelar 'The Land Of Fire And Ice' Milik Siapa?", "id": "Negara Islandia." },
  { "en": "Julukan 'Kota Universitas' Diberikan Pada Wilayah Mana?", "id": "Kota Oxford." },
  { "en": "Sebutan 'Negeri Naga Merah' Itu Milik Siapa?", "id": "Negara Wales." },
  { "en": "Gelar 'Kota Abadi Musim Semi' Merujuk Pada Mana?", "id": "Kota Medellin." },
  { "en": "Julukan 'Negeri Seribu Pagoda Emas' Itu Milik Siapa?", "id": "Negara Myanmar." },
  { "en": "Sebutan 'Kota Mosaik' Merujuk Pada Wilayah Apa?", "id": "Kota Ravenna." },
  { "en": "Gelar 'Pulau Para Dewa' Adalah Milik Mana?", "id": "Provinsi Bali." },
  { "en": "Julukan 'Negeri Cokelat Dan Keju' Milik Siapa?", "id": "Negara Swiss." },
  { "en": "Sebutan 'Kota Kaca' Merujuk Pada Wilayah Apa?", "id": "Kota Venesia." },
  { "en": "Gelar 'Negeri Kastil Drakula' Milik Tempat Mana?", "id": "Negara Rumania." },
  { "en": "Julukan 'Kota Kopi' Diberikan Pada Wilayah Mana?", "id": "Kota Santos." },
  { "en": "Sebutan 'Negeri Seribu Suku' Itu Milik Siapa?", "id": "Negara Papua Nugini." },
  { "en": "Gelar 'Kota Baja Dan Bunga' Merujuk Pada Mana?", "id": "Kota Sheffield." },
  { "en": "Julukan 'Negeri Seribu Pulau Karang' Milik Siapa?", "id": "Negara Maladewa." },
  { "en": "Sebutan 'Kota Taman' Merujuk Pada Wilayah Apa?", "id": "Kota Singapura." },
  { "en": "Gelar 'Negeri Dua Sungai' Adalah Milik Siapa?", "id": "Negara Irak." },
  { "en": "Julukan 'Kota Anggur' Diberikan Pada Wilayah Mana?", "id": "Kota Bordeaux." },
  { "en": "Sebutan 'Negeri Seribu Matahari' Itu Milik Siapa?", "id": "Negara Kiribati." },
  { "en": "Gelar 'Kota Sutra' Merujuk Pada Wilayah Mana?", "id": "Kota Hangzhou." },
  { "en": "Julukan 'Negeri Emas Hijau' Adalah Milik Mana?", "id": "Negara Guyana." },
  { "en": "Sebutan 'Kota Seribu Menara' Merujuk Pada Apa?", "id": "Kota Kairo." },
  { "en": "Gelar 'Negeri Hutan Hujan' Adalah Milik Siapa?", "id": "Negara Gabon." },
  { "en": "Julukan 'Kota Porselen' Diberikan Pada Wilayah Mana?", "id": "Kota Jingdezhen." },
  { "en": "Sebutan 'Negeri Seribu Kuil Dan Pagoda' Milik Siapa?", "id": "Negara Thailand." },
  { "en": "Gelar 'Kota Karavan' Merujuk Pada Wilayah Mana?", "id": "Kota Petra." },
  { "en": "Julukan 'Negeri Hati Emas' Itu Milik Siapa?", "id": "Negara Zimbabwe." },
  { "en": "Sebutan 'Kota Seribu Warna Warni' Merujuk Pada Apa?", "id": "Kota Wroclaw." },
  { "en": "Gelar 'Negeri Raja Arthur' Adalah Milik Siapa?", "id": "Negara Inggris." },
  { "en": "Julukan 'Kota Batik Dunia' Merujuk Pada Siapa?", "id": "Kota Pekalongan." },
  { "en": "Sebutan 'Negeri Pulau Dewa' Itu Milik Siapa?", "id": "Negara Siprus." },
  { "en": "Gelar 'Kota Seribu Air Mancur' Merujuk Pada Mana?", "id": "Kota Roma." },
  { "en": "Julukan 'Negeri Anggrek Bulan' Adalah Milik Mana?", "id": "Negara Singapura." },
  { "en": "Sebutan 'Kota Rempah-rempah' Merujuk Pada Wilayah Apa?", "id": "Kota Zanzibar." },
  { "en": "Gelar 'Negeri Seribu Bumbu' Adalah Milik Siapa?", "id": "Negara India." },
  { "en": "Julukan 'Kota Kelahiran Renaisans' Diberikan Pada Mana?", "id": "Kota Florence." },
  { "en": "Sebutan 'Negeri Danau Dan Gunung' Itu Milik Siapa?", "id": "Negara Austria." },
  { "en": "Gelar 'Kota Seribu Minaret' Merujuk Pada Siapa?", "id": "Kota Kairo." },
  { "en": "Julukan 'Negeri Pulau Merah Putih' Milik Siapa?", "id": "Negara Malta." },
  { "en": "Sebutan 'Kota Seribu Kuil Hindu' Merujuk Pada Apa?", "id": "Kota Kathmandu." },
  { "en": "Gelar 'Negeri Seribu Cerita Rakyat' Milik Siapa?", "id": "Negara Irlandia." },
  { "en": "Julukan 'Kota Wangi' Diberikan Pada Wilayah Mana?", "id": "Kota Hong Kong." },
  { "en": "Sebutan 'Negeri Aurora Borealis' Itu Milik Siapa?", "id": "Negara Norwegia." },
  { "en": "Gelar 'Kota Salju Abadi' Merujuk Pada Mana?", "id": "Kota Zermatt." },
  { "en": "Julukan 'Negeri Mutiara Teluk' Adalah Milik Mana?", "id": "Negara Bahrain." },
  { "en": "Sebutan 'Kota Musik Blues' Merujuk Pada Apa?", "id": "Kota Memphis." },
  { "en": "Gelar 'Negeri Matahari Terbit Di Afrika' Milik Siapa?", "id": "Negara Kenya." },
  { "en": "Julukan 'Kota Seribu Kolom' Diberikan Pada Mana?", "id": "Kota Jerash." },
  { "en": "Sebutan 'Negeri Tarian Naga' Itu Milik Siapa?", "id": "Negara Cina." },
  { "en": "Gelar 'Kota Katedral' Merujuk Pada Wilayah Mana?", "id": "Kota Cologne." },
  { "en": "Julukan 'Negeri Pulau Harimau' Adalah Milik Mana?", "id": "Negara Sri Lanka." },
  { "en": "Sebutan 'Kota Terlarang' Merujuk Pada Wilayah Apa?", "id": "Kota Beijing." },
  { "en": "Gelar 'Negeri Hutan Dan Air Terjun' Milik Siapa?", "id": "Negara Zambia." },
  { "en": "Julukan 'Kota Impian' Diberikan Pada Wilayah Mana?", "id": "Kota Mumbai." },
  { "en": "Sebutan 'Negeri Kebun Rempah' Itu Milik Siapa?", "id": "Negara Grenada." },
  { "en": "Gelar 'Kota Bawah Tanah' Merujuk Pada Mana?", "id": "Kota Derinkuyu." },
  { "en": "Julukan 'Negeri Seribu Gunung Berapi Aktif' Milik Siapa?", "id": "Negara Indonesia." },
  { "en": "Julukan 'Kota Seribu Goa' Merujuk Pada Apa?", "id": "Kabupaten Pacitan." },
  { "en": "Sebutan 'Kota Pensiunan' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Purwakarta." },
  { "en": "Gelar 'Negeri Seribu Sungai' Adalah Milik Siapa?", "id": "Negara Bangladesh." },
  { "en": "Julukan 'Kota Tembakau Deli' Itu Milik Siapa?", "id": "Kota Medan." },
  { "en": "Sebutan 'Negeri Pulau Rempah-Rempah' Merujuk Pada Mana?", "id": "Negara Maluku." },
  { "en": "Julukan 'Kota Mete' Diberikan Pada Tempat Apa?", "id": "Kabupaten Wonogiri." },
  { "en": "Gelar 'Tanah Air Viking' Adalah Milik Siapa?", "id": "Negara Denmark." },
  { "en": "Sebutan 'Kota Kuda' Merujuk Pada Wilayah Siapa?", "id": "Kabupaten Kuningan." },
  { "en": "Julukan 'Negeri Emas Dan Tembaga' Itu Milik Siapa?", "id": "Negara Chili." },
  { "en": "Gelar 'Kota Seribu Industri' Diberikan Pada Mana?", "id": "Kota Tangerang." },
  { "en": "Sebutan 'Negara Kunci Teluk Persia' Merujuk Pada Apa?", "id": "Negara Oman." },
  { "en": "Julukan 'Kota Sagu' Adalah Milik Tempat Mana?", "id": "Kota Ambon." },
  { "en": "Gelar 'Negeri Seribu Festival' Adalah Milik Siapa?", "id": "Negara Nigeria." },
  { "en": "Julukan 'Kota Kopi' Diberikan Pada Wilayah Siapa?", "id": "Kabupaten Lampung Barat." },
  { "en": "Sebutan 'Negeri Pulau Teh' Merujuk Pada Apa?", "id": "Negara Sri Lanka." },
  { "en": "Gelar 'Kota Seribu Jendela Dunia' Diberikan Pada Mana?", "id": "Kota Yogyakarta." },
  { "en": "Julukan 'Negeri Samurai' Adalah Milik Siapa?", "id": "Negara Jepang." },
  { "en": "Sebutan 'Kota Wecome' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Blora." },
  { "en": "Gelar 'Negeri Kincir Angin Raksasa' Milik Siapa?", "id": "Negara Spanyol." },
  { "en": "Julukan 'Kota Angin Mamiri' Diberikan Pada Apa?", "id": "Kota Makassar." },
  { "en": "Sebutan 'Negeri Dua Lautan' Merujuk Pada Mana?", "id": "Negara Kolombia." },
  { "en": "Gelar 'Kota Seribu Tradisi' Diberikan Pada Mana?", "id": "Kota Solo." },
  { "en": "Julukan 'Negeri Matahari Terbit' Milik Siapa?", "id": "Negara Kiribati." },
  { "en": "Sebutan 'Kota Seribu Danau' Merujuk Pada Apa?", "id": "Kota Jyväskylä." },
  { "en": "Gelar 'Negeri Bunga Teratai' Adalah Milik Siapa?", "id": "Negara Mesir." },
  { "en": "Julukan 'Kota Pahlawan Tak Dikenal' Diberikan Pada Siapa?", "id": "Kabupaten Blitar." },
  { "en": "Sebutan 'Negeri Pulau Es' Itu Milik Siapa?", "id": "Negara Greenland." },
  { "en": "Gelar 'Kota Seni Kontemporer' Merujuk Pada Mana?", "id": "Kota Berlin." },
  { "en": "Julukan 'Negeri Seribu Danau Es' Milik Siapa?", "id": "Negara Kanada." },
  { "en": "Sebutan 'Kota Seribu Kuil Shinto' Merujuk Pada Apa?", "id": "Kota Kyoto." },
  { "en": "Gelar 'Negeri Mawar Dan Minyak Wangi' Diberikan Pada Siapa?", "id": "Negara Bulgaria." },
  { "en": "Julukan 'Kota Seribu Jembatan Batu' Diberikan Pada Mana?", "id": "Kota Isfahan." },
  { "en": "Sebutan 'Negeri Pohon Baobab' Itu Milik Siapa?", "id": "Negara Madagaskar." },
  { "en": "Gelar 'Kota Paling Berangin' Merujuk Pada Mana?", "id": "Kota Wellington." },
  { "en": "Julukan 'Negeri Matahari Tak Terbenam' Adalah Milik Siapa?", "id": "Negara Inggris." },
  { "en": "Sebutan 'Kota Cahaya Abadi' Merujuk Pada Apa?", "id": "Kota Yerusalem." },
  { "en": "Gelar 'Negeri Seribu Danau Vulkanik' Milik Siapa?", "id": "Negara Nikaragua." },
  { "en": "Julukan 'Kota Tiga Sungai' Diberikan Pada Mana?", "id": "Kota Passau." },
  { "en": "Sebutan 'Negeri Langit Terbuka' Itu Milik Siapa?", "id": "Negara Botswana." },
  { "en": "Gelar 'Kota Musik Klasik Dunia' Merujuk Pada Mana?", "id": "Kota Wina." },
  { "en": "Julukan 'Negeri Seribu Pulau Karibia' Adalah Milik Mana?", "id": "Negara Bahama." },
  { "en": "Sebutan 'Kota Maritim Bersejarah' Merujuk Pada Apa?", "id": "Kota Genoa." },
  { "en": "Gelar 'The Land Of Lincoln' Milik Siapa?", "id": "Negara Amerika Serikat." },
  { "en": "Julukan 'Kota Universitas Tertua' Diberikan Pada Mana?", "id": "Kota Bologna." },
  { "en": "Sebutan 'Negeri Naga Biru' Itu Milik Siapa?", "id": "Negara Vietnam." },
  { "en": "Gelar 'Kota Abadi Musim Gugur' Merujuk Pada Mana?", "id": "Kota Hanoi." },
  { "en": "Julukan 'Negeri Seribu Pagoda Merah' Itu Milik Siapa?", "id": "Negara Nepal." },
  { "en": "Sebutan 'Kota Mosaik Bizantium' Merujuk Pada Apa?", "id": "Kota Ravenna." },
  { "en": "Gelar 'Pulau Rempah' Adalah Milik Tempat Mana?", "id": "Negara Zanzibar." },
  { "en": "Julukan 'Negeri Cokelat Dan Jam' Milik Siapa?", "id": "Negara Swiss." },
  { "en": "Sebutan 'Kota Kaca Patri' Merujuk Pada Apa?", "id": "Kota Chartres." },
  { "en": "Gelar 'Negeri Kastil Dongeng' Milik Tempat Mana?", "id": "Negara Jerman." },
  { "en": "Julukan 'Kota Kopi Dunia' Diberikan Pada Mana?", "id": "Kota Trieste." },
  { "en": "Sebutan 'Negeri Seribu Suku Bangsa' Milik Siapa?", "id": "Negara Etiopia." },
  { "en": "Gelar 'Kota Baja Dan Seni' Merujuk Pada Mana?", "id": "Kota Bilbao." },
  { "en": "Julukan 'Negeri Seribu Pulau Tropis' Milik Siapa?", "id": "Negara Filipina." },
  { "en": "Sebutan 'Kota Taman Gantung' Merujuk Pada Apa?", "id": "Kota Haifa." },
  { "en": "Gelar 'Negeri Dua Laut Dan Gurun' Milik Siapa?", "id": "Negara Arab Saudi." },
  { "en": "Julukan 'Kota Anggur Dan Sejarah' Diberikan Pada Mana?", "id": "Kota Tbilisi." },
  { "en": "Sebutan 'Negeri Seribu Matahari Terbit' Milik Siapa?", "id": "Negara Jepang." },
  { "en": "Gelar 'Kota Sutra Dan Keramik' Merujuk Pada Mana?", "id": "Kota Suzhou." },
  { "en": "Julukan 'Negeri Emas Dan Intan' Adalah Milik Mana?", "id": "Negara Afrika Selatan." },
  { "en": "Sebutan 'Kota Seribu Menara Lonceng' Merujuk Pada Apa?", "id": "Kota Bruges." },
  { "en": "Gelar 'Negeri Hutan Dan Danau' Adalah Milik Siapa?", "id": "Negara Swedia." },
  { "en": "Julukan 'Kota Porselen Biru' Diberikan Pada Mana?", "id": "Kota Delft." },
  { "en": "Sebutan 'Negeri Seribu Kuil Dan Pantai' Milik Siapa?", "id": "Negara Thailand." },
  { "en": "Gelar 'Kota Karavan Sutra' Merujuk Pada Mana?", "id": "Kota Samarkand." },
  { "en": "Julukan 'Negeri Hati Benua Amerika' Itu Milik Siapa?", "id": "Negara Paraguay." },
  { "en": "Sebutan 'Kota Seribu Warna Dan Rasa' Merujuk Pada Apa?", "id": "Kota Oaxaca." },
  { "en": "Gelar 'Negeri Raja Singa' Adalah Milik Siapa?", "id": "Negara Sri Lanka." },
  { "en": "Julukan 'Kota Batik Pesisir' Merujuk Pada Siapa?", "id": "Kota Cirebon." },
  { "en": "Sebutan 'Negeri Pulau Dewata' Itu Milik Siapa?", "id": "Provinsi Bali." },
  { "en": "Gelar 'Kota Seribu Air Terjun Niagara' Merujuk Pada Mana?", "id": "Negara Venezuela." },
  { "en": "Julukan 'Negeri Anggrek Hitam' Adalah Milik Mana?", "id": "Provinsi Papua." },
  { "en": "Sebutan 'Kota Rempah Dan Pala' Merujuk Pada Apa?", "id": "Kota Banda Neira." },
  { "en": "Gelar 'Negeri Seribu Bumbu Dapur' Milik Siapa?", "id": "Negara India." },
  { "en": "Julukan 'Kota Kelahiran Musik Rock' Diberikan Pada Mana?", "id": "Kota Cleveland." },
  { "en": "Sebutan 'Negeri Danau Dan Kastil' Itu Milik Siapa?", "id": "Negara Skotlandia." },
  { "en": "Gelar 'Kota Seribu Minangkabau' Merujuk Pada Siapa?", "id": "Kota Padang." },
  { "en": "Julukan 'Negeri Pulau Merlion' Milik Siapa?", "id": "Negara Singapura." },
  { "en": "Sebutan 'Kota Seribu Kuil Emas' Merujuk Pada Apa?", "id": "Kota Bangkok." },
  { "en": "Gelar 'Negeri Seribu Cerita Seram' Milik Siapa?", "id": "Negara Rumania." },
  { "en": "Julukan 'Kota Wangi Cendana' Diberikan Pada Mana?", "id": "Provinsi Nusa Tenggara Timur." },
  { "en": "Sebutan 'Negeri Aurora Australis' Itu Milik Siapa?", "id": "Negara Selandia Baru." },
  { "en": "Gelar 'Kota Salju Tropis' Merujuk Pada Mana?", "id": "Kota Puncak Jaya." },
  { "en": "Julukan 'Negeri Mutiara Lautan Hindia' Milik Mana?", "id": "Negara Sri Lanka." },
  { "en": "Sebutan 'Kota Musik Country' Merujuk Pada Apa?", "id": "Kota Nashville." },
  { "en": "Gelar 'Negeri Matahari Terbit Di Eropa' Milik Siapa?", "id": "Negara Yunani." },
  { "en": "Julukan 'Kota Seribu Kolam Ikan' Diberikan Pada Mana?", "id": "Kabupaten Tulungagung." },
  { "en": "Sebutan 'Negeri Tarian Api' Itu Milik Siapa?", "id": "Negara Azerbaijan." },
  { "en": "Gelar 'Kota Katedral Gotik' Merujuk Pada Mana?", "id": "Kota Reims." },
  { "en": "Julukan 'Negeri Pulau Harum' Adalah Milik Mana?", "id": "Negara Hong Kong." },
  { "en": "Sebutan 'Kota Terlarang Ungu' Merujuk Pada Apa?", "id": "Kota Beijing." },
  { "en": "Gelar 'Negeri Hutan Amazon' Milik Siapa?", "id": "Negara Brasil." },
  { "en": "Julukan 'Kota Impian Amerika' Diberikan Pada Mana?", "id": "Kota New York." },
  { "en": "Sebutan 'Negeri Kebun Tulip' Itu Milik Siapa?", "id": "Negara Belanda." },
  { "en": "Gelar 'Kota Bawah Air' Merujuk Pada Mana?", "id": "Kota Baiae." },
  { "en": "Julukan 'Negeri Seribu Gunung Dan Lembah' Milik Siapa?", "id": "Negara Swiss." },
  { "en": "Julukan 'Kota Seribu Pagoda' Merujuk Pada Apa?", "id": "Kota Bagan." },
  { "en": "Sebutan 'Bumi Tipalayo' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Polewali Mandar." },
  { "en": "Gelar 'Negeri Kayu Merah' Adalah Milik Siapa?", "id": "Negara Brasil." },
  { "en": "Julukan 'Kota Bandar Madani' Itu Milik Siapa?", "id": "Kota Parepare." },
  { "en": "Sebutan 'Negeri Pulau Merak' Merujuk Pada Mana?", "id": "Negara Taiwan." },
  { "en": "Julukan 'Kota Gagak' Diberikan Pada Tempat Apa?", "id": "Kabupaten Demak." },
  { "en": "Gelar 'Tanah Air Cervantes' Adalah Milik Siapa?", "id": "Negara Spanyol." },
  { "en": "Sebutan 'The Pearl Of The Adriatic' Merujuk Pada Siapa?", "id": "Kota Dubrovnik." },
  { "en": "Julukan 'The Purple Land' Itu Adalah Milik Siapa?", "id": "Negara Uruguay." },
  { "en": "Gelar 'Kota Seribu Patung Buddha' Diberikan Pada Mana?", "id": "Kota Ayutthaya." },
  { "en": "Sebutan 'The Kingdom In The Sky' Merujuk Pada Apa?", "id": "Negara Lesotho." },
  { "en": "Julukan 'Kota Emas Putih' Adalah Milik Mana?", "id": "Kota Wonosobo." },
  { "en": "Gelar 'Negeri Seribu Bukit Hijau' Milik Siapa?", "id": "Negara Irlandia." },
  { "en": "Julukan 'Tiongkok Kecil' Diberikan Pada Wilayah Siapa?", "id": "Kota Lasem." },
  { "en": "Sebutan 'Negeri Pulau Gula' Merujuk Pada Apa?", "id": "Negara Kuba." },
  { "en": "Gelar 'The City Of Jasmine' Diberikan Pada Mana?", "id": "Kota Damaskus." },
  { "en": "Julukan 'Negeri El Dorado' Adalah Milik Siapa?", "id": "Negara Kolombia." },
  { "en": "Sebutan 'Kota Seribu Pantai' Merujuk Pada Mana?", "id": "Kabupaten Gunungkidul." },
  { "en": "Gelar 'Negeri Kincir Don Quixote' Milik Siapa?", "id": "Negara Spanyol." },
  { "en": "Julukan 'The City Of Lilies' Diberikan Pada Apa?", "id": "Kota Florence." },
  { "en": "Sebutan 'Negeri Dua Puluh Dua Kanton' Merujuk Pada Mana?", "id": "Negara Swiss." },
  { "en": "Gelar 'Kota Seribu Kuil Dan Istana' Diberikan Mana?", "id": "Kota Seoul." },
  { "en": "Julukan 'Negeri Matahari Terbit Pertama' Milik Siapa?", "id": "Negara Samoa." },
  { "en": "Sebutan 'Kota Hujan Emas' Merujuk Pada Apa?", "id": "Kota Cherrapunji." },
  { "en": "Gelar 'Negeri Bunga Lavender' Adalah Milik Siapa?", "id": "Negara Prancis." },
  { "en": "Julukan 'The New Zealand Of Java' Diberikan Siapa?", "id": "Kabupaten Boyolali." },
  { "en": "Sebutan 'Negeri Pulau Es Dan Salju' Milik Siapa?", "id": "Negara Greenland." },
  { "en": "Gelar 'Kota Seni Jalanan' Merujuk Pada Mana?", "id": "Kota George Town." },
  { "en": "Julukan 'Negeri Seribu Danau Kristal' Milik Siapa?", "id": "Negara Austria." },
  { "en": "Sebutan 'Kota Seribu Kuil Maya' Merujuk Pada Apa?", "id": "Kota Tikal." },
  { "en": "Gelar 'Negeri Mawar Gurun' Diberikan Pada Siapa?", "id": "Negara Qatar." },
  { "en": "Julukan 'Kota Seribu Jembatan Kanal' Diberikan Mana?", "id": "Kota Amsterdam." },
  { "en": "Sebutan 'Negeri Pohon Maple Merah' Itu Milik Siapa?", "id": "Negara Kanada." },
  { "en": "Gelar 'Kota Paling Berwarna' Merujuk Pada Mana?", "id": "Kota Jodhpur." },
  { "en": "Julukan 'Negeri Matahari Terbit Di Karibia' Milik Siapa?", "id": "Negara Barbados." },
  { "en": "Sebutan 'Kota Cahaya Utara' Merujuk Pada Apa?", "id": "Kota Tromsø." },
  { "en": "Gelar 'Negeri Seribu Danau Dan Sauna' Milik Siapa?", "id": "Negara Finlandia." },
  { "en": "Julukan 'Kota Tiga Puluh Tiga Jembatan' Diberikan Mana?", "id": "Kota Isfahan." },
  { "en": "Sebutan 'Negeri Langit Luas' Itu Milik Siapa?", "id": "Negara Amerika Serikat." },
  { "en": "Gelar 'Kota Musik Jazz Dunia' Merujuk Pada Mana?", "id": "Kota New Orleans." },
  { "en": "Julukan 'Negeri Seribu Pulau Hijau' Adalah Milik Mana?", "id": "Negara Filipina." },
  { "en": "Sebutan 'Kota Maritim Modern' Merujuk Pada Apa?", "id": "Kota Singapura." },
  { "en": "Gelar 'The Land Of Poets And Thinkers' Milik Siapa?", "id": "Negara Jerman." },
  { "en": "Julukan 'Kota Universitas Kuno' Diberikan Pada Mana?", "id": "Kota Salamanca." },
  { "en": "Sebutan 'Negeri Naga Api' Itu Milik Siapa?", "id": "Negara Bhutan." },
  { "en": "Gelar 'Kota Abadi Musim Panas' Merujuk Pada Mana?", "id": "Kota Miami." },
  { "en": "Julukan 'Negeri Seribu Pagoda Perak' Itu Milik Siapa?", "id": "Negara Kamboja." },
  { "en": "Sebutan 'Kota Mosaik Romawi' Merujuk Pada Apa?", "id": "Kota Paphos." },
  { "en": "Gelar 'Pulau Para Bajak Laut' Adalah Milik Mana?", "id": "Negara Madagaskar." },
  { "en": "Julukan 'Negeri Cokelat Dan Wafel' Milik Siapa?", "id": "Negara Belgia." },
  { "en": "Sebutan 'Kota Kaca Berwarna' Merujuk Pada Apa?", "id": "Kota Murano." },
  { "en": "Gelar 'Negeri Kastil Berhantu' Milik Tempat Mana?", "id": "Negara Skotlandia." },
  { "en": "Julukan 'Kota Kopi Kolombia' Diberikan Pada Mana?", "id": "Kota Salento." },
  { "en": "Sebutan 'Negeri Seribu Suku Dan Bahasa' Milik Siapa?", "id": "Negara Indonesia." },
  { "en": "Gelar 'Kota Baja Dan Budaya' Merujuk Pada Mana?", "id": "Kota Essen." },
  { "en": "Julukan 'Negeri Seribu Pulau Karang Atol' Milik Siapa?", "id": "Negara Tuvalu." },
  { "en": "Sebutan 'Kota Taman Gurun' Merujuk Pada Apa?", "id": "Kota Dubai." },
  { "en": "Gelar 'Negeri Dua Samudra Dan Benua' Milik Siapa?", "id": "Negara Mesir." },
  { "en": "Julukan 'Kota Anggur Dan Seni' Diberikan Pada Mana?", "id": "Kota Mendoza." },
  { "en": "Sebutan 'Negeri Seribu Matahari Terbenam' Milik Siapa?", "id": "Negara Maladewa." },
  { "en": "Gelar 'Kota Sutra Dan Giok' Merujuk Pada Mana?", "id": "Kota Hotan." },
  { "en": "Julukan 'Negeri Emas Dan Hutan' Adalah Milik Mana?", "id": "Negara Suriname." },
  { "en": "Sebutan 'Kota Seribu Menara Masjid' Merujuk Pada Apa?", "id": "Kota Istanbul." },
  { "en": "Gelar 'Negeri Hutan Hujan Tropis' Adalah Milik Siapa?", "id": "Negara Kosta Rika." },
  { "en": "Julukan 'Kota Porselen Kerajaan' Diberikan Pada Mana?", "id": "Kota Meissen." },
  { "en": "Sebutan 'Negeri Seribu Kuil Dan Gunung' Milik Siapa?", "id": "Negara Nepal." },
  { "en": "Gelar 'Kota Karavan Gurun' Merujuk Pada Mana?", "id": "Kota Timbuktu." },
  { "en": "Julukan 'Negeri Hati Hangat Karibia' Itu Milik Siapa?", "id": "Negara Jamaika." },
  { "en": "Sebutan 'Kota Seribu Warna Dan Musik' Merujuk Pada Apa?", "id": "Kota Havana." },
  { "en": "Gelar 'Negeri Raja Daud' Adalah Milik Siapa?", "id": "Negara Israel." },
  { "en": "Julukan 'Kota Batik Lasem' Merujuk Pada Siapa?", "id": "Kabupaten Rembang." },
  { "en": "Sebutan 'Negeri Pulau Dewa-Dewi' Itu Milik Siapa?", "id": "Negara Yunani." },
  { "en": "Gelar 'Kota Seribu Air Terjun Tersembunyi' Merujuk Pada Mana?", "id": "Negara Laos." },
  { "en": "Julukan 'Negeri Anggrek Liar' Adalah Milik Mana?", "id": "Negara Kolombia." },
  { "en": "Sebutan 'Kota Rempah Dan Sutra' Merujuk Pada Apa?", "id": "Kota Aleppo." },
  { "en": "Gelar 'Negeri Seribu Bumbu Dan Rempah' Milik Siapa?", "id": "Negara Indonesia." },
  { "en": "Julukan 'Kota Kelahiran Demokrasi' Diberikan Pada Mana?", "id": "Kota Athena." },
  { "en": "Sebutan 'Negeri Danau Dan Gunung Berapi' Milik Siapa?", "id": "Negara Guatemala." },
  { "en": "Gelar 'Kota Seribu Minaret Emas' Merujuk Pada Siapa?", "id": "Kota Samarkand." },
  { "en": "Julukan 'Negeri Pulau Merah Delima' Milik Siapa?", "id": "Negara Sri Lanka." },
  { "en": "Sebutan 'Kota Seribu Kuil Buddha' Merujuk Pada Apa?", "id": "Kota Luang Prabang." },
  { "en": "Gelar 'Negeri Seribu Cerita Rakyat Kuno' Milik Siapa?", "id": "Negara Islandia." },
  { "en": "Julukan 'Kota Wangi Kopi' Diberikan Pada Wilayah Mana?", "id": "Kota Addis Ababa." },
  { "en": "Sebutan 'Negeri Aurora Australis Dan Kiwi' Milik Siapa?", "id": "Negara Selandia Baru." },
  { "en": "Gelar 'Kota Salju Abadi Di Khatulistiwa' Merujuk Pada Mana?", "id": "Kota Quito." },
  { "en": "Julukan 'Negeri Mutiara Afrika' Adalah Milik Mana?", "id": "Negara Uganda." },
  { "en": "Sebutan 'Kota Musik Opera' Merujuk Pada Apa?", "id": "Kota Wina." },
  { "en": "Gelar 'Negeri Matahari Terbit Di Samudra Pasifik' Milik Siapa?", "id": "Negara Jepang." },
  { "en": "Julukan 'Kota Seribu Kolam Teratai' Diberikan Pada Mana?", "id": "Kota Udaipur." },
  { "en": "Sebutan 'Negeri Tarian Singa' Itu Milik Siapa?", "id": "Negara Singapura." },
  { "en": "Gelar 'Kota Katedral Megah' Merujuk Pada Wilayah Mana?", "id": "Kota Milan." },
  { "en": "Julukan 'Negeri Pulau Harapan Baik' Adalah Milik Mana?", "id": "Negara Afrika Selatan." },
  { "en": "Sebutan 'Kota Terlarang Merah' Merujuk Pada Wilayah Apa?", "id": "Kota Marrakesh." },
  { "en": "Gelar 'Negeri Hutan Dan Sungai' Milik Siapa?", "id": "Negara Guyana." },
  { "en": "Julukan 'Kota Impian Emas' Diberikan Pada Wilayah Mana?", "id": "Kota Johannesburg." },
  { "en": "Sebutan 'Negeri Kebun Anggur' Itu Milik Siapa?", "id": "Negara Moldova." },
  { "en": "Gelar 'Kota Bawah Tanah Kuno' Merujuk Pada Mana?", "id": "Kota Matera." },
  { "en": "Julukan 'Negeri Seribu Gunung Hijau Dan Lembah' Milik Siapa?", "id": "Negara Rwanda." },
  { "en": "Julukan 'Kota Seribu Kuil Emas' Merujuk Pada Apa?", "id": "Kota Amritsar." },
  { "en": "Sebutan 'Bumi Nene Mallomo' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Sidenreng Rappang." },
  { "en": "Gelar 'Negeri Api Dan Es' Adalah Milik Siapa?", "id": "Negara Islandia." },
  { "en": "Julukan 'Kota Keripik Tempe' Itu Milik Siapa?", "id": "Kabupaten Trenggalek." },
  { "en": "Sebutan 'The White Rus' Merujuk Pada Wilayah Mana?", "id": "Negara Belarus." },
  { "en": "Julukan 'Kota Seribu Satu Malam' Diberikan Pada Apa?", "id": "Kota Baghdad." },
  { "en": "Gelar 'Tanah Air Mozart' Adalah Milik Siapa?", "id": "Negara Austria." },
  { "en": "Sebutan 'The City Of Artists' Merujuk Pada Siapa?", "id": "Distrik Montmartre." },
  { "en": "Julukan 'Negeri Pohon Cedar' Itu Adalah Milik Siapa?", "id": "Negara Lebanon." },
  { "en": "Gelar 'Kota Seribu Jendela Gothic' Diberikan Pada Mana?", "id": "Kota Praha." },
  { "en": "Sebutan 'The Land Of The Brave' Merujuk Pada Apa?", "id": "Negara Namibia." },
  { "en": "Julukan 'Kota Emas Kerajaan' Adalah Milik Mana?", "id": "Kota Krakow." },
  { "en": "Gelar 'Negeri Seribu Bukit Kapur' Milik Siapa?", "id": "Negara Filipina." },
  { "en": "Julukan 'Kota Sembilan Gerbang' Diberikan Pada Siapa?", "id": "Kota Yogyakarta." },
  { "en": "Sebutan 'Negeri Pulau Merica Manis' Merujuk Pada Apa?", "id": "Negara Grenada." },
  { "en": "Gelar 'The City Of Gaudi' Diberikan Pada Mana?", "id": "Kota Barcelona." },
  { "en": "Julukan 'Negeri Elang Berkepala Dua' Adalah Milik Siapa?", "id": "Negara Albania." },
  { "en": "Sebutan 'Kota Seribu Taman Bunga' Merujuk Pada Mana?", "id": "Kota Toowoomba." },
  { "en": "Gelar 'Negeri Kincir Angin Modern' Milik Siapa?", "id": "Negara Denmark." },
  { "en": "Julukan 'The City Of Seven Hills' Diberikan Apa?", "id": "Kota Roma." },
  { "en": "Sebutan 'Negeri Dua Puluh Enam Provinsi' Merujuk Pada Mana?", "id": "Negara Swiss." },
  { "en": "Gelar 'Kota Seribu Kuil Dan Biara' Diberikan Mana?", "id": "Kota Kathmandu." },
  { "en": "Julukan 'Negeri Matahari Terbit Jauh' Milik Siapa?", "id": "Negara Jepang." },
  { "en": "Sebutan 'Kota Hujan Bunga' Merujuk Pada Apa?", "id": "Kota Curitiba." },
  { "en": "Gelar 'Negeri Bunga Poppy' Adalah Milik Siapa?", "id": "Negara Afghanistan." },
  { "en": "Julukan 'The Venice Of The North' Diberikan Siapa?", "id": "Kota Bruges." },
  { "en": "Sebutan 'Negeri Pulau Es Vulkanik' Milik Siapa?", "id": "Negara Islandia." },
  { "en": "Gelar 'Kota Seni Barok' Merujuk Pada Mana?", "id": "Kota Dresden." },
  { "en": "Julukan 'Negeri Seribu Danau Dan Pulau' Milik Siapa?", "id": "Negara Finlandia." },
  { "en": "Sebutan 'Kota Seribu Kuil Angkor' Merujuk Pada Apa?", "id": "Kota Siem Reap." },
  { "en": "Gelar 'Negeri Mawar Dan Anggur' Diberikan Pada Siapa?", "id": "Negara Moldova." },
  { "en": "Julukan 'Kota Seribu Jembatan Gantung' Diberikan Mana?", "id": "Kota Vancouver." },
  { "en": "Sebutan 'Negeri Pohon Argan' Itu Milik Siapa?", "id": "Negara Maroko." },
  { "en": "Gelar 'Kota Paling Selatan Dunia' Merujuk Pada Mana?", "id": "Kota Ushuaia." },
  { "en": "Julukan 'Negeri Matahari Terbit Di Pasifik' Milik Siapa?", "id": "Negara Fiji." },
  { "en": "Sebutan 'Kota Cahaya Selatan' Merujuk Pada Apa?", "id": "Kota Melbourne." },
  { "en": "Gelar 'Negeri Seribu Danau Dan Hutan Lebat' Milik Siapa?", "id": "Negara Swedia." },
  { "en": "Julukan 'Kota Empat Puluh Masjid' Diberikan Mana?", "id": "Kota Kairouan." },
  { "en": "Sebutan 'Negeri Langit Tanpa Batas' Itu Milik Siapa?", "id": "Negara Mongolia." },
  { "en": "Gelar 'Kota Musik Elektronik Dunia' Merujuk Pada Mana?", "id": "Kota Berlin." },
  { "en": "Julukan 'Negeri Seribu Pulau Karang Berwarna' Adalah Milik Mana?", "id": "Negara Palau." },
  { "en": "Sebutan 'Kota Maritim Kerajaan' Merujuk Pada Apa?", "id": "Kota Greenwich." },
  { "en": "Gelar 'The Land Of The Free' Milik Siapa?", "id": "Negara Amerika Serikat." },
  { "en": "Julukan 'Kota Universitas Tertua Eropa' Diberikan Pada Mana?", "id": "Kota Bologna." },
  { "en": "Sebutan 'Negeri Naga Guntur Perkasa' Itu Milik Siapa?", "id": "Negara Bhutan." },
  { "en": "Gelar 'Kota Abadi Musim Semi Di Afrika' Merujuk Pada Mana?", "id": "Kota Addis Ababa." },
  { "en": "Julukan 'Negeri Seribu Pagoda Marmer' Itu Milik Siapa?", "id": "Negara Myanmar." },
  { "en": "Sebutan 'Kota Mosaik Kristen Awal' Merujuk Pada Apa?", "id": "Kota Ravenna." },
  { "en": "Gelar 'Pulau Para Lemur' Adalah Milik Tempat Mana?", "id": "Negara Madagaskar." },
  { "en": "Julukan 'Negeri Cokelat Dan Bir' Milik Siapa?", "id": "Negara Belgia." },
  { "en": "Sebutan 'Kota Kaca Kristal' Merujuk Pada Apa?", "id": "Kota Waterford." },
  { "en": "Gelar 'Negeri Kastil Legendaris' Milik Tempat Mana?", "id": "Negara Jerman." },
  { "en": "Julukan 'Kota Kopi Terbaik Dunia' Diberikan Pada Mana?", "id": "Kota Wina." },
  { "en": "Sebutan 'Negeri Seribu Suku Asli' Milik Siapa?", "id": "Negara Bolivia." },
  { "en": "Gelar 'Kota Baja Dan Revolusi Industri' Merujuk Pada Mana?", "id": "Kota Manchester." },
  { "en": "Julukan 'Negeri Seribu Pulau Vulkanik' Milik Siapa?", "id": "Negara Vanuatu." },
  { "en": "Sebutan 'Kota Taman Bunga Tulip' Merujuk Pada Apa?", "id": "Kota Ottawa." },
  { "en": "Gelar 'Negeri Dua Samudra Dan Pegunungan Andes' Milik Siapa?", "id": "Negara Kolombia." },
  { "en": "Julukan 'Kota Anggur Porto' Diberikan Pada Mana?", "id": "Kota Porto." },
  { "en": "Sebutan 'Negeri Seribu Matahari Terbit Dan Terbenam' Milik Siapa?", "id": "Negara Indonesia." },
  { "en": "Gelar 'Kota Sutra Dan Kanal' Merujuk Pada Mana?", "id": "Kota Suzhou." },
  { "en": "Julukan 'Negeri Emas Dan Berlian' Adalah Milik Mana?", "id": "Negara Sierra Leone." },
  { "en": "Sebutan 'Kota Seribu Menara Batu' Merujuk Pada Apa?", "id": "Kota San Gimignano." },
  { "en": "Gelar 'Negeri Hutan Hujan Amazon' Adalah Milik Siapa?", "id": "Negara Peru." },
  { "en": "Julukan 'Kota Porselen Halus' Diberikan Pada Mana?", "id": "Kota Limoges." },
  { "en": "Sebutan 'Negeri Seribu Kuil Di Atas Awan' Milik Siapa?", "id": "Negara Nepal." },
  { "en": "Gelar 'Kota Karavan Emas' Merujuk Pada Mana?", "id": "Kota Chinguetti." },
  { "en": "Julukan 'Negeri Hati Hangat Amerika Selatan' Milik Siapa?", "id": "Negara Ekuador." },
  { "en": "Sebutan 'Kota Seribu Warna Dan Bau' Merujuk Pada Apa?", "id": "Kota Fez." },
  { "en": "Gelar 'Negeri Raja Salomo' Adalah Milik Siapa?", "id": "Negara Etiopia." },
  { "en": "Julukan 'Bumi Uncak Kapuas' Merujuk Pada Siapa?", "id": "Kabupaten Kapuas Hulu." },
  { "en": "Sebutan 'Negeri Pulau Dewi Cinta' Itu Milik Siapa?", "id": "Negara Siprus." },
  { "en": "Gelar 'Kota Seribu Air Terjun Zamrud' Merujuk Pada Mana?", "id": "Negara Guyana." },
  { "en": "Julukan 'Negeri Anggrek Bulan Raksasa' Adalah Milik Mana?", "id": "Negara Indonesia." },
  { "en": "Sebutan 'Kota Rempah Dan Wangi-wangian' Merujuk Pada Apa?", "id": "Kota Salalah." },
  { "en": "Gelar 'Negeri Seribu Bumbu Dan Kari' Milik Siapa?", "id": "Negara India." },
  { "en": "Julukan 'Kota Kelahiran Bahasa Inggris' Diberikan Pada Mana?", "id": "Kota Canterbury." },
  { "en": "Sebutan 'Negeri Danau Dan Sungai Es' Milik Siapa?", "id": "Negara Kanada." },
  { "en": "Gelar 'Kota Seribu Menara Lonceng Emas' Merujuk Pada Siapa?", "id": "Kota Kyiv." },
  { "en": "Julukan 'Negeri Pulau Merah Hati' Milik Siapa?", "id": "Negara Madagaskar." },
  { "en": "Sebutan 'Kota Seribu Kuil Buddha Emas' Merujuk Pada Apa?", "id": "Kota Yangon." },
  { "en": "Gelar 'Negeri Seribu Cerita Viking' Milik Siapa?", "id": "Negara Denmark." },
  { "en": "Julukan 'Kota Wangi Melati' Diberikan Pada Wilayah Mana?", "id": "Kota Damaskus." },
  { "en": "Sebutan 'Negeri Aurora Borealis Dan Sauna' Milik Siapa?", "id": "Negara Finlandia." },
  { "en": "Gelar 'Kota Salju Abadi Di Pegunungan Alpen' Merujuk Mana?", "id": "Kota Chamonix." },
  { "en": "Julukan 'Mutiara Samudra Hindia' Adalah Milik Mana?", "id": "Negara Maladewa." },
  { "en": "Sebutan 'Kota Musik Alternatif' Merujuk Pada Apa?", "id": "Kota Seattle." },
  { "en": "Gelar 'Negeri Matahari Terbit Di Afrika Barat' Milik Siapa?", "id": "Negara Senegal." },
  { "en": "Julukan 'Kota Seribu Kolom Romawi' Diberikan Pada Mana?", "id": "Kota Palmyra." },
  { "en": "Sebutan 'Negeri Tarian Naga Dan Barongsai' Milik Siapa?", "id": "Negara Cina." },
  { "en": "Gelar 'Kota Katedral Notre Dame' Merujuk Pada Mana?", "id": "Kota Paris." },
  { "en": "Julukan 'Negeri Pulau Harimau Bengal' Adalah Milik Mana?", "id": "Negara Bangladesh." },
  { "en": "Sebutan 'Kota Terlarang Emas' Merujuk Pada Wilayah Apa?", "id": "Kota Lhasa." },
  { "en": "Gelar 'Negeri Hutan Dan Sabana' Milik Siapa?", "id": "Negara Tanzania." },
  { "en": "Julukan 'Kota Impian Hollywood' Diberikan Pada Wilayah Mana?", "id": "Kota Los Angeles." },
  { "en": "Sebutan 'Negeri Kebun Anggur Bordeaux' Itu Milik Siapa?", "id": "Negara Prancis." },
  { "en": "Gelar 'Kota Bawah Tanah Cappadocia' Merujuk Pada Mana?", "id": "Kota Derinkuyu." },
  { "en": "Julukan 'Negeri Seribu Gunung Dan Pantai Tropis' Milik Siapa?", "id": "Negara Filipina." },
  { "en": "Julukan 'The Jerusalem Of Europe' Merujuk Pada Apa?", "id": "Kota Sarajevo." },
  { "en": "Sebutan 'Sekepal Tanah Surga' Diberikan Pada Wilayah Mana?", "id": "Kota Sungai Penuh." },
  { "en": "Gelar 'The Most Serene Republic' Adalah Milik Siapa?", "id": "Negara San Marino." },
  { "en": "Julukan 'Desa Wisata Gerabah' Itu Milik Siapa?", "id": "Desa Kasongan." },
  { "en": "Sebutan 'Negeri Atap Dunia' Merujuk Pada Wilayah Mana?", "id": "Negara Tajikistan." },
  { "en": "Julukan 'Kota Seribu Satu Gereja' Diberikan Pada Apa?", "id": "Kota Ohrid." },
  { "en": "Gelar 'Tanah Air Chopin' Adalah Milik Siapa?", "id": "Negara Polandia." },
  { "en": "Sebutan 'Kota Apung' Merujuk Pada Siapa?", "id": "Kota Venesia." },
  { "en": "Julukan 'Negeri Jantung Eropa' Itu Adalah Milik Siapa?", "id": "Negara Republik Ceko." },
  { "en": "Gelar 'Kota Seribu Jendela Berwarna' Diberikan Pada Mana?", "id": "Kota Colmar." },
  { "en": "Sebutan 'The Land Of Frankincense' Merujuk Pada Apa?", "id": "Negara Oman." },
  { "en": "Julukan 'Kota Emas Inca' Adalah Milik Mana?", "id": "Kota Cusco." },
  { "en": "Gelar 'Negeri Seribu Bukit Teh' Milik Siapa?", "id": "Negara Sri Lanka." },
  { "en": "Julukan 'Kota Seribu Cermin' Diberikan Pada Siapa?", "id": "Kota Versailles." },
  { "en": "Sebutan 'Negeri Pulau Rempah Cengkeh' Merujuk Pada Apa?", "id": "Negara Komoro." },
  { "en": "Gelar 'The City Of A Hundred Spires' Diberikan Mana?", "id": "Kota Praha." },
  { "en": "Julukan 'Negeri Elang Hitam' Adalah Milik Siapa?", "id": "Negara Jerman." },
  { "en": "Sebutan 'Kota Seribu Taman Gantung' Merujuk Pada Mana?", "id": "Kota Babilonia." },
  { "en": "Gelar 'Negeri Kincir Angin Dan Keju' Milik Siapa?", "id": "Negara Belanda." },
  { "en": "Julukan 'The City Of Violets' Diberikan Pada Apa?", "id": "Kota Parma." },
  { "en": "Sebutan 'Negeri Tiga Puluh Tiga Dewa' Merujuk Pada Mana?", "id": "Negara Kamboja." },
  { "en": "Gelar 'Kota Seribu Kuil Dan Geisha' Diberikan Mana?", "id": "Kota Kyoto." },
  { "en": "Julukan 'Negeri Matahari Terbit Di Andes' Milik Siapa?", "id": "Negara Peru." },
  { "en": "Sebutan 'Kota Hujan Bunga Sakura' Merujuk Pada Apa?", "id": "Kota Yoshino." },
  { "en": "Gelar 'Negeri Bunga Edelweiss' Adalah Milik Siapa?", "id": "Negara Austria." },
  { "en": "Julukan 'The Athens Of The North' Diberikan Siapa?", "id": "Kota Edinburgh." },
  { "en": "Sebutan 'Negeri Pulau Es Dan Api' Milik Siapa?", "id": "Negara Islandia." },
  { "en": "Gelar 'Kota Seni Renaisans' Merujuk Pada Mana?", "id": "Kota Florence." },
  { "en": "Julukan 'Negeri Seribu Danau Dan Hutan Birch' Milik Siapa?", "id": "Negara Belarus." },
  { "en": "Sebutan 'Kota Seribu Kuil Aztec' Merujuk Pada Apa?", "id": "Kota Tenochtitlan." },
  { "en": "Gelar 'Negeri Mawar Dan Saffron' Diberikan Pada Siapa?", "id": "Negara Iran." },
  { "en": "Julukan 'Kota Seribu Jembatan Romantis' Diberikan Mana?", "id": "Kota Paris." },
  { "en": "Sebutan 'Negeri Pohon Zaitun Kuno' Itu Milik Siapa?", "id": "Negara Yunani." },
  { "en": "Gelar 'Kota Paling Fotogenik Dunia' Merujuk Pada Mana?", "id": "Kota Santorini." },
  { "en": "Julukan 'Negeri Matahari Terbit Di Mediterania' Milik Siapa?", "id": "Negara Siprus." },
  { "en": "Sebutan 'Kota Cahaya Abadi Utara' Merujuk Pada Apa?", "id": "Kota Reykjavik." },
  { "en": "Gelar 'Negeri Seribu Danau Dan Pulau Karang' Milik Siapa?", "id": "Negara Maladewa." },
  { "en": "Julukan 'Kota Lima Puluh Lima Jendela' Diberikan Mana?", "id": "Kota Bhaktapur." },
  { "en": "Sebutan 'Negeri Langit Dan Air' Itu Milik Siapa?", "id": "Negara Finlandia." },
  { "en": "Gelar 'Kota Musik Rock And Roll' Merujuk Pada Mana?", "id": "Kota Cleveland." },
  { "en": "Julukan 'Negeri Seribu Pulau Tropis Hijau' Adalah Milik Mana?", "id": "Negara Seychelles." },
  { "en": "Sebutan 'Kota Maritim Klasik' Merujuk Pada Apa?", "id": "Kota Athena." },
  { "en": "Gelar 'The Land Of Enchantment' Milik Siapa?", "id": "Negara Amerika Serikat." },
  { "en": "Julukan 'Kota Universitas Tertua Dunia' Diberikan Pada Mana?", "id": "Kota Fes." },
  { "en": "Sebutan 'Negeri Naga Langit' Itu Milik Siapa?", "id": "Negara Vietnam." },
  { "en": "Gelar 'Kota Abadi Musim Semi Di Asia' Merujuk Pada Mana?", "id": "Kota Kunming." },
  { "en": "Julukan 'Negeri Seribu Pagoda Kristal' Itu Milik Siapa?", "id": "Negara Thailand." },
  { "en": "Sebutan 'Kota Mosaik Islam' Merujuk Pada Apa?", "id": "Kota Cordoba." },
  { "en": "Gelar 'Pulau Para Dewa Dan Iblis' Adalah Milik Mana?", "id": "Provinsi Bali." },
  { "en": "Julukan 'Negeri Cokelat Dan Bunga' Milik Siapa?", "id": "Negara Ekuador." },
  { "en": "Sebutan 'Kota Kaca Venesia' Merujuk Pada Apa?", "id": "Pulau Murano." },
  { "en": "Gelar 'Negeri Kastil Dan Danau' Milik Tempat Mana?", "id": "Negara Skotlandia." },
  { "en": "Julukan 'Kota Kopi Terbaik Amerika Selatan' Diberikan Mana?", "id": "Kota Bogota." },
  { "en": "Sebutan 'Negeri Seribu Suku Dan Tradisi' Milik Siapa?", "id": "Negara Papua Nugini." },
  { "en": "Gelar 'Kota Baja Dan Seni Modern' Merujuk Pada Mana?", "id": "Kota Bilbao." },
  { "en": "Julukan 'Negeri Seribu Pulau Karang Tropis' Milik Siapa?", "id": "Negara Belize." },
  { "en": "Sebutan 'Kota Taman Anggrek' Merujuk Pada Apa?", "id": "Kota Singapura." },
  { "en": "Gelar 'Negeri Dua Samudra Dan Terusan' Milik Siapa?", "id": "Negara Panama." },
  { "en": "Julukan 'Kota Anggur Dan Gastronomi' Diberikan Pada Mana?", "id": "Kota Lyon." },
  { "en": "Sebutan 'Negeri Seribu Matahari Dan Bulan' Milik Siapa?", "id": "Negara Mesir." },
  { "en": "Gelar 'Kota Sutra Dan Rempah' Merujuk Pada Mana?", "id": "Kota Bukhara." },
  { "en": "Julukan 'Negeri Emas Dan Permata' Adalah Milik Mana?", "id": "Negara Kolombia." },
  { "en": "Sebutan 'Kota Seribu Menara Gotik' Merujuk Pada Apa?", "id": "Kota Wina." },
  { "en": "Gelar 'Negeri Hutan Hujan Dan Satwa Liar' Milik Siapa?", "id": "Negara Brasil." },
  { "en": "Julukan 'Kota Porselen Mewah' Diberikan Pada Mana?", "id": "Kota Sèvres." },
  { "en": "Sebutan 'Negeri Seribu Kuil Di Lembah' Milik Siapa?", "id": "Negara Nepal." },
  { "en": "Gelar 'Kota Karavan Garam' Merujuk Pada Mana?", "id": "Kota Agadez." },
  { "en": "Julukan 'Negeri Hati Hangat Oseania' Itu Milik Siapa?", "id": "Negara Fiji." },
  { "en": "Sebutan 'Kota Seribu Warna Dan Pasar' Merujuk Pada Apa?", "id": "Kota Marrakesh." },
  { "en": "Gelar 'Negeri Ratu Saba' Adalah Milik Siapa?", "id": "Negara Yaman." },
  { "en": "Julukan 'Bumi Lancang Kuning' Merujuk Pada Siapa?", "id": "Provinsi Riau." },
  { "en": "Sebutan 'Negeri Pulau Aphrodite' Itu Milik Siapa?", "id": "Negara Siprus." },
  { "en": "Gelar 'Kota Seribu Air Terjun Megah' Merujuk Pada Mana?", "id": "Negara Islandia." },
  { "en": "Julukan 'Negeri Anggrek Vanda' Adalah Milik Mana?", "id": "Negara Singapura." },
  { "en": "Sebutan 'Kota Rempah Dan Dupa' Merujuk Pada Apa?", "id": "Kota Muscat." },
  { "en": "Gelar 'Negeri Seribu Bumbu Rahasia' Milik Siapa?", "id": "Negara Maroko." },
  { "en": "Julukan 'Kota Kelahiran Renaisans Utara' Diberikan Pada Mana?", "id": "Kota Bruges." },
  { "en": "Sebutan 'Negeri Danau Dan Pegunungan' Milik Siapa?", "id": "Negara Swiss." },
  { "en": "Gelar 'Kota Seribu Menara Lonceng Merah' Merujuk Pada Siapa?", "id": "Kota Moskow." },
  { "en": "Julukan 'Negeri Pulau Merah Darah Naga' Milik Siapa?", "id": "Negara Yaman." },
  { "en": "Sebutan 'Kota Seribu Kuil Buddha Putih' Merujuk Pada Apa?", "id": "Kota Chiang Rai." },
  { "en": "Gelar 'Negeri Seribu Cerita Kelam' Milik Siapa?", "id": "Negara Rumania." },
  { "en": "Julukan 'Kota Wangi Gaharu' Diberikan Pada Wilayah Mana?", "id": "Kota Tarakan." },
  { "en": "Sebutan 'Negeri Aurora Borealis Dan Midnight Sun' Milik Siapa?", "id": "Negara Norwegia." },
  { "en": "Gelar 'Kota Salju Abadi Di Ekuador' Merujuk Pada Mana?", "id": "Gunung Chimborazo." },
  { "en": "Julukan 'Mutiara Laut Adriatik' Adalah Milik Mana?", "id": "Kota Dubrovnik." },
  { "en": "Sebutan 'Kota Musik Techno' Merujuk Pada Apa?", "id": "Kota Detroit." },
  { "en": "Gelar 'Negeri Matahari Terbit Di Karibia' Milik Siapa?", "id": "Negara Grenada." },
  { "en": "Julukan 'Kota Seribu Kolom Korintus' Diberikan Pada Mana?", "id": "Kota Jerash." },
  { "en": "Sebutan 'Negeri Tarian Kipas' Itu Milik Siapa?", "id": "Negara Korea Selatan." },
  { "en": "Gelar 'Kota Katedral Salisbury' Merujuk Pada Mana?", "id": "Kota Salisbury." },
  { "en": "Julukan 'Negeri Pulau Singa Laut' Adalah Milik Mana?", "id": "Negara Uruguay." },
  { "en": "Sebutan 'Kota Terlarang Biru' Merujuk Pada Wilayah Apa?", "id": "Kota Chefchaouen." },
  { "en": "Gelar 'Negeri Hutan Dan Gorila' Milik Siapa?", "id": "Negara Rwanda." },
  { "en": "Julukan 'Kota Impian Teknologi' Diberikan Pada Wilayah Mana?", "id": "Lembah Silikon." },
  { "en": "Sebutan 'Negeri Kebun Anggur Chianti' Itu Milik Siapa?", "id": "Negara Italia." },
  { "en": "Gelar 'Kota Bawah Tanah Derinkuyu' Merujuk Pada Mana?", "id": "Provinsi Nevşehir." },
  { "en": "Julukan 'Negeri Seribu Gunung Dan Danau' Milik Siapa?", "id": "Negara Kirgizstan." },
  { "en": "Julukan 'The Fair City' Merujuk Pada Wilayah Mana?", "id": "Kota Dublin." },
  { "en": "Sebutan 'Bumi Joko Tingkir' Diberikan Pada Wilayah Mana?", "id": "Kabupaten Lamongan." },
  { "en": "Gelar 'The Free State' Adalah Milik Tempat Apa?", "id": "Negara Bagian Bavaria." },
  { "en": "Julukan 'Bumi Begawi Jejama' Itu Milik Siapa?", "id": "Kabupaten Tanggamus." },
  { "en": "Sebutan 'Negeri Pulau Seribu Kasbah' Merujuk Pada Mana?", "id": "Negara Maroko." },
  { "en": "Julukan 'Kota Seribu Kuil Hindu Bali' Diberikan Pada Apa?", "id": "Pulau Bali." },
  { "en": "Gelar 'Tanah Air Hans Christian Andersen' Milik Siapa?", "id": "Negara Denmark." },
  { "en": "Sebutan 'The Eternal City' Merujuk Pada Siapa?", "id": "Kota Roma." },
  { "en": "Julukan 'Negeri Jantung Oseania' Itu Adalah Milik Siapa?", "id": "Negara Fiji." },
  { "en": "Gelar 'Kota Seribu Jendela Renaisans' Diberikan Pada Mana?", "id": "Kota Salamanca." },
  { "en": "Sebutan 'The Land Of The Long White Cloud' Merujuk Apa?", "id": "Negara Selandia Baru." },
  { "en": "Julukan 'Kota Emas Kerajaan Spanyol' Adalah Milik Mana?", "id": "Kota Sevilla." },
  { "en": "Gelar 'Negeri Seribu Bukit Cokelat' Milik Siapa?", "id": "Pulau Bohol." },
  { "en": "Julukan 'Kota Seribu Menara Lonceng' Diberikan Pada Siapa?", "id": "Kota Rouen." },
  { "en": "Sebutan 'Negeri Pulau Rempah Vanili' Merujuk Pada Apa?", "id": "Negara Madagaskar." },
  { "en": "Gelar 'The City Of Dreaming Spires' Diberikan Mana?", "id": "Kota Oxford." },
  { "en": "Julukan 'Negeri Elang Putih' Adalah Milik Siapa?", "id": "Negara Polandia." },
  { "en": "Sebutan 'Kota Seribu Taman Bambu' Merujuk Pada Mana?", "id": "Kota Anji." },
  { "en": "Gelar 'Negeri Kincir Angin Dan Kanal' Milik Siapa?", "id": "Negara Belanda." },
  { "en": "Julukan 'The City Of Palaces' Diberikan Pada Apa?", "id": "Kota Kolkata." },
  { "en": "Sebutan 'Negeri Empat Puluh Suku' Merujuk Pada Mana?", "id": "Negara Kirgizstan." },
  { "en": "Gelar 'Kota Seribu Kuil Dan Pagoda Emas' Diberikan Mana?", "id": "Kota Mandalay." },
  { "en": "Julukan 'Negeri Matahari Terbit Di Himalaya' Milik Siapa?", "id": "Negara Bhutan." },
  { "en": "Sebutan 'Kota Hujan Bunga Jacaranda' Merujuk Pada Apa?", "id": "Kota Pretoria." },
  { "en": "Gelar 'Negeri Bunga Api' Adalah Milik Siapa?", "id": "Negara Azerbaijan." },
  { "en": "Julukan 'The Pearl Of The Danube' Diberikan Siapa?", "id": "Kota Budapest." },
  { "en": "Sebutan 'Negeri Pulau Es Dan Aurora' Milik Siapa?", "id": "Negara Islandia." },
  { "en": "Gelar 'Kota Seni Abad Pertengahan' Merujuk Pada Mana?", "id": "Kota Siena." },
  { "en": "Julukan 'Negeri Seribu Danau Dan Pulau Berhutan' Milik Siapa?", "id": "Negara Finlandia." },
  { "en": "Sebutan 'Kota Seribu Kuil Hindu Kuno' Merujuk Pada Apa?", "id": "Kota Kanchipuram." },
  { "en": "Gelar 'Negeri Mawar Dan Minyak Mawar' Diberikan Pada Siapa?", "id": "Negara Bulgaria." },
  { "en": "Julukan 'Kota Seribu Jembatan Bersejarah' Diberikan Mana?", "id": "Kota York." },
  { "en": "Sebutan 'Negeri Pohon Zaitun Suci' Itu Milik Siapa?", "id": "Negara Israel." },
  { "en": "Gelar 'Kota Paling Bahagia Dunia' Merujuk Pada Mana?", "id": "Kota Helsinki." },
  { "en": "Julukan 'Negeri Matahari Terbit Di Laut Aegea' Milik Siapa?", "id": "Negara Yunani." },
  { "en": "Sebutan 'Kota Cahaya Di Gurun' Merujuk Pada Apa?", "id": "Kota Las Vegas." },
  { "en": "Gelar 'Negeri Seribu Danau Dan Kastil Kuno' Milik Siapa?", "id": "Negara Lithuania." },
  { "en": "Julukan 'Kota Enam Puluh Sembilan Kubah' Diberikan Mana?", "id": "Kota Bagerhat." },
  { "en": "Sebutan 'Negeri Langit Dan Padang Rumput' Itu Milik Siapa?", "id": "Negara Kazakhstan." },
  { "en": "Gelar 'Kota Musik Motown' Merujuk Pada Mana?", "id": "Kota Detroit." },
  { "en": "Julukan 'Negeri Seribu Pulau Karang Dan Laguna' Milik Mana?", "id": "Negara Polinesia Prancis." },
  { "en": "Sebutan 'Kota Maritim Fenisia' Merujuk Pada Apa?", "id": "Kota Tyre." },
  { "en": "Gelar 'The Land Of Ten Thousand Lakes' Milik Siapa?", "id": "Negara Bagian Minnesota." },
  { "en": "Julukan 'Kota Universitas Tertua Di Dunia Anglo-saxon' Diberikan Mana?", "id": "Kota Oxford." },
  { "en": "Sebutan 'Negeri Naga Merah Perkasa' Itu Milik Siapa?", "id": "Negara Wales." },
  { "en": "Gelar 'Kota Abadi Musim Semi Di Pegunungan' Merujuk Mana?", "id": "Kota Dalat." },
  { "en": "Julukan 'Negeri Seribu Pagoda Dan Stupa' Itu Milik Siapa?", "id": "Negara Myanmar." },
  { "en": "Sebutan 'Kota Mosaik Romawi Dan Bizantium' Merujuk Pada Apa?", "id": "Kota Antiokhia." },
  { "en": "Gelar 'Pulau Para Dewa Dan Pahlawan' Adalah Milik Mana?", "id": "Pulau Kreta." },
  { "en": "Julukan 'Negeri Cokelat Dan Kopi' Milik Siapa?", "id": "Negara Kolombia." },
  { "en": "Sebutan 'Kota Kaca Dan Baja' Merujuk Pada Apa?", "id": "Kota Pittsburgh." },
  { "en": "Gelar 'Negeri Kastil Dan Cerita Rakyat' Milik Mana?", "id": "Negara Irlandia." },
  { "en": "Julukan 'Kota Kopi Terbaik Di Dunia' Diberikan Mana?", "id": "Kota Melbourne." },
  { "en": "Sebutan 'Negeri Seribu Suku Dan Budaya' Milik Siapa?", "id": "Negara Tanzania." },
  { "en": "Gelar 'Kota Baja Dan Musik Heavy Metal' Merujuk Mana?", "id": "Kota Birmingham." },
  { "en": "Julukan 'Negeri Seribu Pulau Karang Berpenghuni' Milik Siapa?", "id": "Negara Maladewa." },
  { "en": "Sebutan 'Kota Taman Anggur' Merujuk Pada Apa?", "id": "Kota Bordeaux." },
  { "en": "Gelar 'Negeri Dua Samudra Dan Gurun Pasir' Milik Siapa?", "id": "Negara Mesir." },
  { "en": "Julukan 'Kota Anggur Dan Makanan Enak' Diberikan Mana?", "id": "Kota Lyon." },
  { "en": "Sebutan 'Negeri Seribu Matahari Terbit Di Atas Gunung' Milik Siapa?", "id": "Negara Swiss." },
  { "en": "Gelar 'Kota Sutra Dan Karpet' Merujuk Pada Mana?", "id": "Kota Kashan." },
  { "en": "Julukan 'Negeri Emas Dan Hutan Amazon' Adalah Milik Mana?", "id": "Negara Peru." },
  { "en": "Sebutan 'Kota Seribu Menara Abad Pertengahan' Merujuk Apa?", "id": "Kota Tallinn." },
  { "en": "Gelar 'Negeri Hutan Hujan Dan Keanekaragaman Hayati' Milik Siapa?", "id": "Negara Ekuador." },
  { "en": "Julukan 'Kota Porselen Royal Copenhagen' Diberikan Pada Mana?", "id": "Kota Kopenhagen." },
  { "en": "Sebutan 'Negeri Seribu Kuil Di Atas Gunung Berapi' Milik Siapa?", "id": "Provinsi Bali." },
  { "en": "Gelar 'Kota Karavan Rempah' Merujuk Pada Mana?", "id": "Kota Petra." },
  { "en": "Julukan 'Negeri Hati Hangat Afrika Tengah' Milik Siapa?", "id": "Negara Kamerun." },
  { "en": "Sebutan 'Kota Seribu Warna Dan Festival' Merujuk Pada Apa?", "id": "Kota Rio De Janeiro." },
  { "en": "Gelar 'Negeri Raja Leonidas' Adalah Milik Siapa?", "id": "Kota Sparta." },
  { "en": "Julukan 'Bumi Sekala Bekhak' Merujuk Pada Siapa?", "id": "Kabupaten Lampung Barat." },
  { "en": "Sebutan 'Negeri Pulau Sappho' Itu Milik Siapa?", "id": "Pulau Lesbos." },
  { "en": "Gelar 'Kota Seribu Air Terjun Dan Ngarai' Merujuk Mana?", "id": "Taman Nasional Zion." },
  { "en": "Julukan 'Negeri Anggrek Cattleya' Adalah Milik Mana?", "id": "Negara Kolombia." },
  { "en": "Sebutan 'Kota Rempah Dan Emas' Merujuk Pada Apa?", "id": "Kota Ternate." },
  { "en": "Gelar 'Negeri Seribu Bumbu Pedas' Milik Siapa?", "id": "Negara Meksiko." },
  { "en": "Julukan 'Kota Kelahiran Revolusi Industri' Diberikan Pada Mana?", "id": "Kota Manchester." },
  { "en": "Sebutan 'Negeri Danau Dan Fjord' Milik Siapa?", "id": "Negara Norwegia." },
  { "en": "Gelar 'Kota Seribu Menara Lonceng Dan Kubah' Merujuk Siapa?", "id": "Kota Moskow." },
  { "en": "Julukan 'Negeri Pulau Pohon Darah Naga' Milik Siapa?", "id": "Pulau Socotra." },
  { "en": "Sebutan 'Kota Seribu Kuil Buddha Dan Biksu' Merujuk Apa?", "id": "Kota Luang Prabang." },
  { "en": "Gelar 'Negeri Seribu Cerita Grimm' Milik Siapa?", "id": "Negara Jerman." },
  { "en": "Julukan 'Kota Wangi Lavender' Diberikan Pada Wilayah Mana?", "id": "Daerah Provence." },
  { "en": "Sebutan 'Negeri Aurora Borealis Dan Anjing Husky' Milik Siapa?", "id": "Daerah Lapland." },
  { "en": "Gelar 'Kota Salju Abadi Di Puncak Dunia' Merujuk Mana?", "id": "Gunung Everest." },
  { "en": "Julukan 'Mutiara Laut Hitam' Adalah Milik Mana?", "id": "Kota Odesa." },
  { "en": "Sebutan 'Kota Musik Grunge' Merujuk Pada Apa?", "id": "Kota Seattle." },
  { "en": "Gelar 'Negeri Matahari Terbit Di Benua Hitam' Milik Siapa?", "id": "Negara Uganda." },
  { "en": "Julukan 'Kota Seribu Kolom Dan Kuil' Diberikan Pada Mana?", "id": "Kota Luxor." },
  { "en": "Sebutan 'Negeri Tarian Samba Dan Sepak Bola' Milik Siapa?", "id": "Negara Brasil." },
  { "en": "Gelar 'Kota Katedral York Minster' Merujuk Pada Mana?", "id": "Kota York." },
  { "en": "Julukan 'Negeri Pulau Kura-kura Raksasa' Milik Mana?", "id": "Kepulauan Galapagos." },
  { "en": "Sebutan 'Kota Terlarang Ungu Dan Emas' Merujuk Apa?", "id": "Kota Beijing." },
  { "en": "Gelar 'Negeri Hutan Dan Sungai Kongo' Milik Siapa?", "id": "Negara Kongo." },
  { "en": "Julukan 'Kota Impian Finansial' Diberikan Pada Wilayah Mana?", "id": "Kota New York." },
  { "en": "Sebutan 'Negeri Kebun Anggur Napa Valley' Itu Milik Siapa?", "id": "Negara Bagian California." },
  { "en": "Gelar 'Kota Bawah Tanah Wieliczka' Merujuk Pada Mana?", "id": "Kota Wieliczka." },
  { "en": "Julukan 'Negeri Seribu Gunung Dan Lembah Hijau' Milik Siapa?", "id": "Negara Swiss." },
  { "en": "Julukan 'Bumi Sintuwu Maroso' Merujuk Pada Wilayah Mana?", "id": "Kabupaten Poso." },
  { "en": "Sebutan 'The Shining City' Diberikan Pada Kota Kuno Mana?", "id": "Kota Kartago." },
  { "en": "Gelar 'Kota Asri' Adalah Milik Tempat Apa?", "id": "Kabupaten Kuningan." },
  { "en": "Julukan 'The Princely Tax Haven' Itu Milik Siapa?", "id": "Kota Vaduz." },
  { "en": "Sebutan 'Negeri Pulau Seribu Pagoda Buddha' Merujuk Pada Mana?", "id": "Negara Sri Lanka." },
  { "en": "Julukan 'Kota Seribu Kuil Dan Biara Buddha' Diberikan Apa?", "id": "Kota Lhasa." },
  { "en": "Gelar 'Tanah Air Franz Kafka' Adalah Milik Siapa?", "id": "Negara Republik Ceko." },
  { "en": "Sebutan 'The City Of Fountains' Merujuk Pada Siapa?", "id": "Kota Kansas City." },
  { "en": "Julukan 'Negeri Jantung Polinesia' Itu Adalah Milik Siapa?", "id": "Negara Samoa." },
  { "en": "Gelar 'Kota Seribu Jendela Barok' Diberikan Pada Mana?", "id": "Kota Noto." },
  { "en": "Sebutan 'The Land Of The Silver Fern' Merujuk Pada Apa?", "id": "Negara Selandia Baru." },
  { "en": "Julukan 'Kota Emas Kerajaan Portugis' Adalah Milik Mana?", "id": "Kota Ouro Preto." },
  { "en": "Gelar 'Negeri Seribu Bukit Karst' Milik Siapa?", "id": "Provinsi Vang Vieng." },
  { "en": "Julukan 'Kota Seribu Menara Lonceng Batu' Diberikan Siapa?", "id": "Kota Ghent." },
  { "en": "Sebutan 'Negeri Pulau Rempah Kayu Manis' Merujuk Pada Apa?", "id": "Negara Seychelles." },
  { "en": "Gelar 'The City Of Brotherly Love' Diberikan Mana?", "id": "Kota Philadelphia." },
  { "en": "Julukan 'Negeri Elang Emas' Adalah Milik Siapa?", "id": "Negara Kazakhstan." },
  { "en": "Sebutan 'Kota Seribu Taman Mawar' Merujuk Pada Mana?", "id": "Kota Portland." },
  { "en": "Gelar 'Negeri Kincir Angin Dan Clog' Milik Siapa?", "id": "Negara Belanda." },
  { "en": "Julukan 'The City Of Joy' Diberikan Pada Apa?", "id": "Kota Kolkata." },
  { "en": "Sebutan 'Negeri Lima Puluh Negara Bagian' Merujuk Mana?", "id": "Negara Amerika Serikat." },
  { "en": "Gelar 'Kota Seribu Kuil Dan Istana Kerajaan' Diberikan Mana?", "id": "Kota Bangkok." },
  { "en": "Julukan 'Negeri Matahari Terbit Di Pasifik Selatan' Milik Siapa?", "id": "Negara Tonga." },
  { "en": "Sebutan 'Kota Hujan Bunga Bougainvillea' Merujuk Pada Apa?", "id": "Kota Arica." },
  { "en": "Gelar 'Negeri Bunga Tulip Oranye' Adalah Milik Siapa?", "id": "Negara Belanda." },
  { "en": "Julukan 'The Rose City' Diberikan Siapa?", "id": "Kota Portland." },
  { "en": "Sebutan 'Negeri Pulau Es Dan Geyser' Milik Siapa?", "id": "Negara Islandia." },
  { "en": "Gelar 'Kota Seni Gotik' Merujuk Pada Mana?", "id": "Kota Cologne." },
  { "en": "Julukan 'Negeri Seribu Danau Dan Hutan Pinus' Milik Siapa?", "id": "Negara Swedia." },
  { "en": "Sebutan 'Kota Seribu Kuil Jain' Merujuk Pada Apa?", "id": "Kota Palitana." },
  { "en": "Gelar 'Negeri Mawar Dan Keju Feta' Diberikan Pada Siapa?", "id": "Negara Bulgaria." },
  { "en": "Julukan 'Kota Seribu Jembatan Kanal Romantis' Diberikan Mana?", "id": "Kota Venesia." },
  { "en": "Sebutan 'Negeri Pohon Zaitun Abadi' Itu Milik Siapa?", "id": "Negara Palestina." },
  { "en": "Gelar 'Kota Paling Terisolasi Di Dunia' Merujuk Pada Mana?", "id": "Kota Perth." },
  { "en": "Julukan 'Negeri Matahari Terbit Di Laut Karibia' Milik Siapa?", "id": "Negara Saint Lucia." },
  { "en": "Sebutan 'Kota Cahaya Dan Cinta' Merujuk Pada Apa?", "id": "Kota Paris." },
  { "en": "Gelar 'Negeri Seribu Danau Dan Pulau Granit' Milik Siapa?", "id": "Negara Seychelles." },
  { "en": "Julukan 'Kota Tujuh Puluh Dua Kuil' Diberikan Mana?", "id": "Kota Bhubaneswar." },
  { "en": "Sebutan 'Negeri Langit Dan Elang' Itu Milik Siapa?", "id": "Negara Kazakhstan." },
  { "en": "Gelar 'Kota Musik Blues Dan Rockabilly' Merujuk Pada Mana?", "id": "Kota Memphis." },
  { "en": "Julukan 'Negeri Seribu Pulau Karang Dan Hutan Bakau' Milik Mana?", "id": "Negara Kuba." },
  { "en": "Sebutan 'Kota Maritim Viking' Merujuk Pada Apa?", "id": "Kota Oslo." },
  { "en": "Gelar 'The Lone Star State' Milik Siapa?", "id": "Negara Bagian Texas." },
  { "en": "Julukan 'Kota Universitas Tertua Di Skotlandia' Diberikan Mana?", "id": "Kota St Andrews." },
  { "en": "Sebutan 'Negeri Naga Guntur Damai' Itu Milik Siapa?", "id": "Negara Bhutan." },
  { "en": "Gelar 'Kota Abadi Musim Semi Di Lembah' Merujuk Pada Mana?", "id": "Kota Medellin." },
  { "en": "Julukan 'Negeri Seribu Pagoda Dan Sungai Irrawaddy' Milik Siapa?", "id": "Negara Myanmar." },
  { "en": "Sebutan 'Kota Mosaik Romawi Kuno' Merujuk Pada Apa?", "id": "Kota Volubilis." },
  { "en": "Gelar 'Pulau Para Dewa Dan Ritual' Adalah Milik Mana?", "id": "Provinsi Bali." },
  { "en": "Julukan 'Negeri Cokelat Dan Pegunungan' Milik Siapa?", "id": "Negara Swiss." },
  { "en": "Sebutan 'Kota Kaca Dan Cermin' Merujuk Pada Apa?", "id": "Kota Venesia." },
  { "en": "Gelar 'Negeri Kastil Dan Mitologi' Milik Tempat Mana?", "id": "Negara Wales." },
  { "en": "Julukan 'Kota Kopi Paling Nikmat Di Dunia' Diberikan Mana?", "id": "Kota Roma." },
  { "en": "Sebutan 'Negeri Seribu Suku Dan Bahasa Daerah' Milik Siapa?", "id": "Negara Indonesia." },
  { "en": "Gelar 'Kota Baja Dan Jembatan Gantung' Merujuk Pada Mana?", "id": "Kota Bristol." },
  { "en": "Julukan 'Negeri Seribu Pulau Karang Berwarna-warni' Milik Siapa?", "id": "Negara Fiji." },
  { "en": "Sebutan 'Kota Taman Futuristik' Merujuk Pada Apa?", "id": "Kota Singapura." },
  { "en": "Gelar 'Negeri Dua Samudra Dan Terusan Suez' Milik Siapa?", "id": "Negara Mesir." },
  { "en": "Julukan 'Kota Anggur Dan Mustard' Diberikan Pada Mana?", "id": "Kota Dijon." },
  { "en": "Sebutan 'Negeri Seribu Matahari Terbit Di Gurun' Milik Siapa?", "id": "Negara Namibia." },
  { "en": "Gelar 'Kota Sutra Dan Puisi' Merujuk Pada Mana?", "id": "Kota Hangzhou." },
  { "en": "Julukan 'Negeri Emas Dan Sungai Amazon' Adalah Milik Mana?", "id": "Negara Brasil." },
  { "en": "Sebutan 'Kota Seribu Menara Gereja' Merujuk Pada Apa?", "id": "Kota Lviv." },
  { "en": "Gelar 'Negeri Hutan Hujan Dan Kanal' Milik Siapa?", "id": "Negara Panama." },
  { "en": "Julukan 'Kota Porselen Limoges' Diberikan Pada Mana?", "id": "Kota Limoges." },
  { "en": "Sebutan 'Negeri Seribu Kuil Di Atas Tebing' Milik Siapa?", "id": "Negara Bhutan." },
  { "en": "Gelar 'Kota Karavan Emas Dan Garam' Merujuk Pada Mana?", "id": "Kota Timbuktu." },
  { "en": "Julukan 'Negeri Hati Hangat Oseania Selatan' Itu Milik Siapa?", "id": "Negara Selandia Baru." },
  { "en": "Sebutan 'Kota Seribu Warna Dan Aroma' Merujuk Pada Apa?", "id": "Kota Istanbul." },
  { "en": "Gelar 'Negeri Ratu Cleopatra' Adalah Milik Siapa?", "id": "Negara Mesir." },
  { "en": "Julukan 'Bumi Sarumpun Seiya Sekato' Merujuk Pada Siapa?", "id": "Kabupaten Sarolangun." },
  { "en": "Sebutan 'Negeri Pulau Homer' Itu Milik Siapa?", "id": "Pulau Chios." },
  { "en": "Gelar 'Kota Seribu Air Terjun Dan Pelangi' Merujuk Mana?", "id": "Taman Nasional Iguazu." },
  { "en": "Julukan 'Negeri Anggrek Phalaenopsis' Adalah Milik Mana?", "id": "Negara Indonesia." },
  { "en": "Sebutan 'Kota Rempah Dan Kapal Dhow' Merujuk Pada Apa?", "id": "Kota Zanzibar." },
  { "en": "Gelar 'Negeri Seribu Bumbu Khas' Milik Siapa?", "id": "Negara Thailand." },
  { "en": "Julukan 'Kota Kelahiran Parlemen' Diberikan Pada Mana?", "id": "Negara Islandia." },
  { "en": "Sebutan 'Negeri Danau Dan Hutan Belantara' Milik Siapa?", "id": "Negara Kanada." },
  { "en": "Gelar 'Kota Seribu Menara Lonceng Ortodoks' Merujuk Siapa?", "id": "Kota Kyiv." },
  { "en": "Julukan 'Negeri Pulau Pohon Darah Naga Merah' Milik Siapa?", "id": "Pulau Socotra." },
  { "en": "Sebutan 'Kota Seribu Kuil Buddha Dan Stupa Putih' Merujuk Apa?", "id": "Kota Vientiane." },
  { "en": "Gelar 'Negeri Seribu Cerita Andersen' Milik Siapa?", "id": "Negara Denmark." },
  { "en": "Julukan 'Kota Wangi Bunga Oranye' Diberikan Wilayah Mana?", "id": "Kota Valencia." },
  { "en": "Sebutan 'Negeri Aurora Borealis Dan Rusa Kutub' Milik Siapa?", "id": "Negara Finlandia." },
  { "en": "Gelar 'Kota Salju Abadi Di Atap Eropa' Merujuk Mana?", "id": "Gunung Mont Blanc." },
  { "en": "Julukan 'Mutiara Laut Kaspia' Adalah Milik Mana?", "id": "Kota Baku." },
  { "en": "Sebutan 'Kota Musik Hip Hop' Merujuk Pada Apa?", "id": "Kota New York." },
  { "en": "Gelar 'Negeri Matahari Terbit Di Benua Amerika' Milik Siapa?", "id": "Negara Uruguay." },
  { "en": "Julukan 'Kota Seribu Kolom Dan Mosaik' Diberikan Pada Mana?", "id": "Kota Madaba." },
  { "en": "Sebutan 'Negeri Tarian Naga Dan Bambu' Itu Milik Siapa?", "id": "Negara Vietnam." },
  { "en": "Gelar 'Kota Katedral Canterbury' Merujuk Pada Mana?", "id": "Kota Canterbury." },
  { "en": "Julukan 'Negeri Pulau Iguana' Adalah Milik Mana?", "id": "Kepulauan Cayman." },
  { "en": "Sebutan 'Kota Terlarang Emas Dan Merah' Merujuk Apa?", "id": "Kota Beijing." },
  { "en": "Gelar 'Negeri Hutan Dan Sungai Nil' Milik Siapa?", "id": "Negara Sudan." },
  { "en": "Julukan 'Kota Impian Wirausaha' Diberikan Pada Wilayah Mana?", "id": "Lembah Silikon." },
  { "en": "Sebutan 'Negeri Kebun Anggur Tuscany' Itu Milik Siapa?", "id": "Negara Italia." },
  { "en": "Gelar 'Kota Bawah Tanah Ajaib' Merujuk Pada Mana?", "id": "Kota Cappadocia." },
  { "en": "Julukan 'Negeri Seribu Gunung Dan Sungai Jernih' Milik Siapa?", "id": "Negara Slovenia." },
  { "en": "Julukan 'Lembah Stroberi' Merujuk Pada Wilayah Mana?", "id": "Kecamatan Ciwidey." },
  { "en": "Sebutan 'The Rebel Outpost' Diberikan Pada Siapa?", "id": "Negara Sealand." },
  { "en": "Gelar 'Kota Karnaval Fesyen' Adalah Milik Tempat Apa?", "id": "Kabupaten Jember." },
  { "en": "Julukan 'The Scramble' Itu Merujuk Pada Distrik Mana?", "id": "Distrik Shibuya." },
  { "en": "Sebutan 'Negeri Pulau Seribu Legenda Bajak Laut' Merujuk Pada Mana?", "id": "Kepulauan Karibia." },
  { "en": "Julukan 'Kota Seribu Kuil Dan Istana Megah' Diberikan Apa?", "id": "Kota Seoul." },
  { "en": "Gelar 'Tanah Air Nikola Tesla' Adalah Milik Siapa?", "id": "Negara Serbia." },
  { "en": "Sebutan 'The City Of Steel' Merujuk Pada Siapa?", "id": "Kota Sheffield." },
  { "en": "Julukan 'Negeri Jantung Samudra Pasifik' Itu Milik Siapa?", "id": "Negara Kiribati." },
  { "en": "Gelar 'Kota Seribu Jendela Dan Balkon' Diberikan Pada Mana?", "id": "Kota Valletta." },
  { "en": "Sebutan 'The Land Of The Midnight Sun' Merujuk Pada Apa?", "id": "Negara Norwegia." },
  { "en": "Julukan 'Kota Emas Kerajaan Siam' Adalah Milik Mana?", "id": "Kota Ayutthaya." },
  { "en": "Gelar 'Negeri Seribu Bukit Dan Lembah Subur' Milik Siapa?", "id": "Negara Rwanda." },
  { "en": "Julukan 'Kota Seribu Menara Lonceng Dan Kubah Emas' Diberikan Siapa?", "id": "Kota Moskow." },
  { "en": "Sebutan 'Negeri Pulau Rempah Cengkeh Dan Pala' Merujuk Pada Apa?", "id": "Kepulauan Maluku." },
  { "en": "Gelar 'The City Of Literature' Diberikan Pada Mana?", "id": "Kota Edinburgh." },
  { "en": "Julukan 'Negeri Elang Putih Dan Merah' Adalah Milik Siapa?", "id": "Negara Polandia." },
  { "en": "Sebutan 'Kota Seribu Taman Zen' Merujuk Pada Mana?", "id": "Kota Kyoto." },
  { "en": "Gelar 'Negeri Kincir Angin Dan Keju Edam' Milik Siapa?", "id": "Negara Belanda." },
  { "en": "Julukan 'The Motor City' Diberikan Pada Apa?", "id": "Kota Detroit." },
  { "en": "Sebutan 'Negeri Seratus Bahasa' Merujuk Pada Mana?", "id": "Negara Kamerun." },
  { "en": "Gelar 'Kota Seribu Kuil Dan Istana Es' Diberikan Mana?", "id": "Kota Harbin." },
  { "en": "Julukan 'Negeri Matahari Terbit Di Atas Andes' Milik Siapa?", "id": "Negara Ekuador." },
  { "en": "Sebutan 'Kota Hujan Bunga Terompet Emas' Merujuk Pada Apa?", "id": "Kota Guayaquil." },
  { "en": "Gelar 'Negeri Bunga Matahari' Adalah Milik Siapa?", "id": "Negara Ukraina." },
  { "en": "Julukan 'The Granite City' Diberikan Siapa?", "id": "Kota Aberdeen." },
  { "en": "Sebutan 'Negeri Pulau Es Dan Cahaya Utara' Milik Siapa?", "id": "Negara Islandia." },
  { "en": "Gelar 'Kota Seni Modernis' Merujuk Pada Mana?", "id": "Kota Barcelona." },
  { "en": "Julukan 'Negeri Seribu Danau Dan Hutan Cemara' Milik Siapa?", "id": "Negara Kanada." },
  { "en": "Sebutan 'Kota Seribu Kuil Sikh' Merujuk Pada Apa?", "id": "Kota Amritsar." },
  { "en": "Gelar 'Negeri Mawar Dan Lembah Para Raja' Diberikan Siapa?", "id": "Negara Bulgaria." },
  { "en": "Julukan 'Kota Seribu Jembatan Cinta' Diberikan Mana?", "id": "Kota Paris." },
  { "en": "Sebutan 'Negeri Pohon Zaitun Dan Anggur' Itu Milik Siapa?", "id": "Negara Italia." },
  { "en": "Gelar 'Kota Paling Livable Di Dunia' Merujuk Pada Mana?", "id": "Kota Wina." },
  { "en": "Julukan 'Negeri Matahari Terbit Di Laut Adriatik' Milik Siapa?", "id": "Negara Kroasia." },
  { "en": "Sebutan 'Kota Cahaya Di Pegunungan Rocky' Merujuk Pada Apa?", "id": "Kota Denver." },
  { "en": "Gelar 'Negeri Seribu Danau Dan Rawa' Milik Siapa?", "id": "Negara Estonia." },
  { "en": "Julukan 'Kota Delapan Puluh Delapan Kuil' Diberikan Mana?", "id": "Pulau Shikoku." },
  { "en": "Sebutan 'Negeri Langit Dan Stepa' Itu Milik Siapa?", "id": "Negara Mongolia." },
  { "en": "Gelar 'Kota Musik Grunge Dan Kopi' Merujuk Pada Mana?", "id": "Kota Seattle." },
  { "en": "Julukan 'Negeri Seribu Pulau Karang Dan Gunung Api' Milik Mana?", "id": "Negara Tonga." },
  { "en": "Sebutan 'Kota Maritim Phoenicia' Merujuk Pada Apa?", "id": "Kota Sidon." },
  { "en": "Gelar 'The Sunshine State' Milik Siapa?", "id": "Negara Bagian Florida." },
  { "en": "Julukan 'Kota Universitas Tertua Di Dunia berbahasa Jerman' Diberikan Mana?", "id": "Kota Heidelberg." },
  { "en": "Sebutan 'Negeri Naga Es' Itu Milik Siapa?", "id": "Negara Wales." },
  { "en": "Gelar 'Kota Abadi Musim Semi Di Benua Amerika' Merujuk Mana?", "id": "Kota Guatemala City." },
  { "en": "Julukan 'Negeri Seribu Pagoda Dan Balon Udara' Itu Milik Siapa?", "id": "Negara Myanmar." },
  { "en": "Sebutan 'Kota Mosaik Bizantium Dan Romawi' Merujuk Pada Apa?", "id": "Kota Istanbul." },
  { "en": "Gelar 'Pulau Para Dewa Dan Penari' Adalah Milik Mana?", "id": "Provinsi Bali." },
  { "en": "Julukan 'Negeri Cokelat Dan Bunga Edelweiss' Milik Siapa?", "id": "Negara Swiss." },
  { "en": "Sebutan 'Kota Kaca Dan Renda' Merujuk Pada Apa?", "id": "Pulau Burano." },
  { "en": "Gelar 'Negeri Kastil Dan Monster Loch Ness' Milik Mana?", "id": "Negara Skotlandia." },
  { "en": "Julukan 'Kota Kopi Paling Aromatik Di Dunia' Diberikan Mana?", "id": "Kota Addis Ababa." },
  { "en": "Sebutan 'Negeri Seribu Suku Dan Pakaian Adat' Milik Siapa?", "id": "Negara Indonesia." },
  { "en": "Gelar 'Kota Baja Dan Pelabuhan Tua' Merujuk Pada Mana?", "id": "Kota Hamburg." },
  { "en": "Julukan 'Negeri Seribu Pulau Karang Berpasir Putih' Milik Siapa?", "id": "Negara Maladewa." },
  { "en": "Sebutan 'Kota Taman Tropis' Merujuk Pada Apa?", "id": "Kota Singapura." },
  { "en": "Gelar 'Negeri Piramida Dan Sungai Nil' Milik Siapa?", "id": "Negara Mesir." },
  { "en": "Julukan 'Kota Anggur Dan Kanal' Diberikan Pada Mana?", "id": "Kota Colmar." },
  { "en": "Sebutan 'Negeri Seribu Matahari Terbit Di Samudra Hindia' Milik Siapa?", "id": "Negara Mauritius." },
  { "en": "Gelar 'Kota Sutra Dan Terakota' Merujuk Pada Mana?", "id": "Kota Xi'an." },
  { "en": "Julukan 'Negeri Emas Dan Sungai Orinoco' Adalah Milik Mana?", "id": "Negara Venezuela." },
  { "en": "Sebutan 'Kota Seribu Menara Gereja Ortodoks' Merujuk Pada Apa?", "id": "Kota Yaroslavl." },
  { "en": "Gelar 'Negeri Hutan Hujan Dan Cagar Alam' Milik Siapa?", "id": "Negara Kosta Rika." },
  { "en": "Julukan 'Kota Porselen Dresden' Diberikan Pada Mana?", "id": "Kota Dresden." },
  { "en": "Sebutan 'Negeri Seribu Kuil Di Atas Himalaya' Milik Siapa?", "id": "Negara Nepal." },
  { "en": "Gelar 'Kota Karavan Sutra Dan Rempah' Merujuk Pada Mana?", "id": "Kota Aleppo." },
  { "en": "Julukan 'Negeri Hati Hangat Amerika Tengah' Itu Milik Siapa?", "id": "Negara Belize." },
  { "en": "Sebutan 'Kota Seribu Warna Dan Souk' Merujuk Pada Apa?", "id": "Kota Marrakesh." },
  { "en": "Gelar 'Negeri Raja Herodes' Adalah Milik Siapa?", "id": "Negara Israel." },
  { "en": "Julukan 'Bumi Tuah Bepadan Lahar' Merujuk Pada Siapa?", "id": "Kabupaten Musi Banyuasin." },
  { "en": "Sebutan 'Negeri Pulau Odysseus' Itu Milik Siapa?", "id": "Pulau Ithaca." },
  { "en": "Gelar 'Kota Seribu Air Terjun Dan Hutan Awan' Merujuk Mana?", "id": "Daerah Mindo." },
  { "en": "Julukan 'Negeri Anggrek Nasional Vanda Miss Joaquim' Milik Mana?", "id": "Negara Singapura." },
  { "en": "Sebutan 'Kota Rempah Dan Minyak Atsiri' Merujuk Pada Apa?", "id": "Kota Ambon." },
  { "en": "Gelar 'Negeri Seribu Bumbu Dan Festival Warna' Milik Siapa?", "id": "Negara India." },
  { "en": "Julukan 'Kota Kelahiran Magna Carta' Diberikan Pada Mana?", "id": "Kota Runnymede." },
  { "en": "Sebutan 'Negeri Danau Dan Aurora' Milik Siapa?", "id": "Negara Finlandia." },
  { "en": "Gelar 'Kota Seribu Menara Lonceng Kremlin' Merujuk Siapa?", "id": "Kota Moskow." },
  { "en": "Julukan 'Negeri Pulau Pohon Darah Naga Sokotra' Milik Siapa?", "id": "Pulau Socotra." },
  { "en": "Sebutan 'Kota Seribu Kuil Buddha Dan Gajah Putih' Merujuk Apa?", "id": "Negara Thailand." },
  { "en": "Gelar 'Negeri Seribu Cerita H.C. Andersen' Milik Siapa?", "id": "Negara Denmark." },
  { "en": "Julukan 'Kota Wangi Bunga Mawar' Diberikan Wilayah Mana?", "id": "Kota Kazanlak." },
  { "en": "Sebutan 'Negeri Aurora Borealis Dan Anjing Malamute' Milik Siapa?", "id": "Negara Bagian Alaska." },
  { "en": "Gelar 'Kota Salju Abadi Di Puncak Kilimanjaro' Merujuk Mana?", "id": "Gunung Kilimanjaro." },
  { "en": "Julukan 'Mutiara Laut Baltik' Adalah Milik Mana?", "id": "Kota Stockholm." },
  { "en": "Sebutan 'Kota Musik Elektronika' Merujuk Pada Apa?", "id": "Kota Berlin." },
  { "en": "Gelar 'Negeri Matahari Terbit Di Ujung Dunia' Milik Siapa?", "id": "Negara Chili." },
  { "en": "Julukan 'Kota Seribu Kolom Dan Teater' Diberikan Pada Mana?", "id": "Kota Merida." },
  { "en": "Sebutan 'Negeri Tarian Naga Dan Lampion Merah' Milik Siapa?", "id": "Negara Cina." },
  { "en": "Gelar 'Kota Katedral Chartres' Merujuk Pada Mana?", "id": "Kota Chartres." },
  { "en": "Julukan 'Negeri Pulau Komodo' Adalah Milik Mana?", "id": "Provinsi Nusa Tenggara Timur." },
  { "en": "Sebutan 'Kota Terlarang Putih Dan Merah' Merujuk Apa?", "id": "Kota Lhasa." },
  { "en": "Gelar 'Negeri Hutan Dan Dataran Tinggi' Milik Siapa?", "id": "Negara Etiopia." },
  { "en": "Julukan 'Kota Impian Digital' Diberikan Pada Wilayah Mana?", "id": "Kota Tallinn." },
  { "en": "Sebutan 'Negeri Kebun Anggur Champagne' Itu Milik Siapa?", "id": "Negara Prancis." },
  { "en": "Gelar 'Kota Bawah Tanah Dan Gereja Batu' Merujuk Mana?", "id": "Daerah Cappadocia." },
  { "en": "Julukan 'Negeri Seribu Gunung Dan Lembah Sungai' Milik Siapa?", "id": "Negara Laos." }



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
