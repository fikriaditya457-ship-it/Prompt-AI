# Prompt-AI
```html
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Undangan Pernikahan Premium - Aditya & Sekar</title>
    
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Font Google Premium -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;0,700;1,400&family=Montserrat:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- Custom Tailwind Configuration -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        gold: {
                            50: '#FBF9F4',
                            100: '#F6F0E6',
                            200: '#EADCC6',
                            300: '#DEC9A6',
                            400: '#CEB182',
                            500: '#C5A880', // Warna utama Champagne Gold
                            600: '#A98A5F',
                            700: '#8E7047',
                            800: '#725531',
                            900: '#4F381D',
                        },
                        charcoal: '#1E2229',
                        ivory: '#FAF7F2'
                    },
                    fontFamily: {
                        serif: ['Cormorant Garamond', 'serif'],
                        sans: ['Montserrat', 'sans-serif'],
                    }
                }
            }
        }
    </script>

    <!-- Custom Styling & Animasi -->
    <style>
        /* Sembunyikan scrollbar bawaan saat halaman amplop masih terkunci */
        body.locked {
            overflow: hidden;
        }

        /* Animasi Transisi Elemen */
        .reveal-element {
            opacity: 0;
            transform: translateY(40px);
            transition: all 1.2s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .reveal-element.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* Rotasi Piringan Musik */
        @keyframes rotate-disc {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        .music-disc-active {
            animation: rotate-disc 5s linear infinite;
        }

        /* Background Parallax Ringan */
        .parallax-bg {
            background-attachment: fixed;
            background-position: center;
            background-repeat: no-repeat;
            background-size: cover;
        }

        @media (max-width: 768px) {
            .parallax-bg {
                background-attachment: scroll; /* Matikan parallax berat di perangkat mobile */
            }
        }
    </style>
</head>
<body class="locked bg-ivory text-charcoal font-sans antialiased overflow-x-hidden">

    <!-- AUDIO PLAYER (Royalty-free Romantic Piano Theme) -->
    <audio id="bgMusic" loop preload="auto">
        <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
    </audio>

    <!-- FLOATING MUSIC CONTROLLER -->
    <div id="musicController" class="fixed bottom-24 right-6 z-50 hidden transition-all duration-500">
        <button onclick="toggleMusic()" class="w-12 h-12 bg-white border-2 border-gold-500 rounded-full flex items-center justify-center shadow-lg hover:scale-105 transition active:scale-95">
            <span id="musicDisc" class="w-8 h-8 rounded-full bg-gold-200 border border-gold-600 flex items-center justify-center text-gold-800 text-xs">
                <i id="musicIcon" class="fa-solid fa-music"></i>
            </span>
        </button>
    </div>

    <!-- FLOATING NAVIGATION BAR (Modern Bottom Sticky Nav) -->
    <nav id="floatingNav" class="fixed bottom-6 left-1/2 -translate-x-1/2 bg-white/80 backdrop-blur-md border border-gold-200/50 px-6 py-3 rounded-full shadow-xl flex gap-6 items-center z-50 hidden transition-all duration-700">
        <a href="#hero" class="nav-link text-gold-600 hover:text-gold-900 transition flex flex-col items-center"><i class="fa-solid fa-home text-lg"></i><span class="text-[9px] uppercase tracking-widest mt-1">Mulai</span></a>
        <a href="#couple" class="nav-link text-gray-400 hover:text-gold-600 transition flex flex-col items-center"><i class="fa-solid fa-heart text-lg"></i><span class="text-[9px] uppercase tracking-widest mt-1">Mempelai</span></a>
        <a href="#event" class="nav-link text-gray-400 hover:text-gold-600 transition flex flex-col items-center"><i class="fa-solid fa-calendar-alt text-lg"></i><span class="text-[9px] uppercase tracking-widest mt-1">Acara</span></a>
        <a href="#gallery" class="nav-link text-gray-400 hover:text-gold-600 transition flex flex-col items-center"><i class="fa-solid fa-images text-lg"></i><span class="text-[9px] uppercase tracking-widest mt-1">Galeri</span></a>
        <a href="#story" class="nav-link text-gray-400 hover:text-gold-600 transition flex flex-col items-center"><i class="fa-solid fa-book-open text-lg"></i><span class="text-[9px] uppercase tracking-widest mt-1">Cerita</span></a>
        <a href="#rsvp" class="nav-link text-gray-400 hover:text-gold-600 transition flex flex-col items-center"><i class="fa-solid fa-paper-plane text-lg"></i><span class="text-[9px] uppercase tracking-widest mt-1">RSVP</span></a>
    </nav>

    <!-- PRELOADER / LOADING SCREEN -->
    <div id="loader" class="fixed inset-0 bg-ivory z-999 flex flex-col items-center justify-center transition-opacity duration-1000" style="z-index: 9999;">
        <div class="relative flex flex-col items-center">
            <!-- Custom Elegant Spinner -->
            <div class="w-16 h-16 border-2 border-gold-200 border-t-gold-600 rounded-full animate-spin"></div>
            <h2 class="font-serif text-3xl font-light tracking-widest mt-6 text-gold-800 animate-pulse">A & S</h2>
            <p class="text-[10px] uppercase tracking-[0.3em] mt-2 text-gray-500">Memuat Undangan Eksklusif...</p>
        </div>
    </div>

    <!-- COVER SECTION (The Envelope) -->
    <section id="envelope" class="fixed inset-0 bg-cover bg-center z-50 flex items-center justify-center transition-transform duration-[1200ms] ease-in-out" style="background-image: linear-gradient(rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.55)), url('https://images.unsplash.com/photo-1519741497674-611481863552?q=80&w=1920&auto=format&fit=crop');">
        <!-- Bingkai Ornamentik Emas -->
        <div class="absolute inset-4 md:inset-8 border border-gold-300/30 pointer-events-none flex items-center justify-center">
            <div class="absolute inset-2 md:inset-4 border-2 border-gold-300/10"></div>
        </div>

        <div class="text-center text-white px-4 z-10 max-w-xl">
            <span class="text-xs uppercase tracking-[0.4em] text-gold-300 block mb-3 font-semibold">The Wedding Celebration of</span>
            <h1 class="font-serif text-5xl md:text-7xl font-light tracking-wide mb-6">Aditya <span class="font-serif italic text-gold-300 text-4xl md:text-5xl font-normal block md:inline my-2 md:my-0">&</span> Sekar</h1>
            
            <div class="w-16 h-[1px] bg-gold-400 mx-auto my-6"></div>
            
            <p class="text-sm md:text-base font-light tracking-widest mb-10 text-gray-200">
                Kepada Bapak/Ibu/Saudara/i:<br>
                <span id="guestName" class="text-xl md:text-2xl font-serif font-semibold text-gold-200 block mt-3 px-4 py-2 border-y border-gold-300/20 max-w-xs mx-auto">Tamu Undangan Yang Terhormat</span>
            </p>
            
            <button onclick="openInvitation()" class="brutal-btn-primary px-8 py-3.5 bg-gold-500 hover:bg-gold-600 text-charcoal font-bold tracking-widest uppercase text-xs rounded shadow-2xl transition-all duration-300 hover:scale-105 active:scale-95 border-2 border-black flex items-center gap-3 mx-auto">
                <i class="fa-solid fa-envelope-open-text text-sm"></i>
                Buka Undangan
            </button>
        </div>
    </section>

    <!-- HERO SECTION -->
    <section id="hero" class="relative min-h-screen flex items-center justify-center bg-cover bg-center transition-all duration-[1500ms]" style="background-image: linear-gradient(rgba(250, 247, 242, 0.65), rgba(250, 247, 242, 0.85)), url('https://images.unsplash.com/photo-1511285560929-80b456fea0bc?q=80&w=1920&auto=format&fit=crop');">
        <!-- Background Overlay Ornamen -->
        <div class="absolute inset-0 opacity-5 pointer-events-none" style="background-image: radial-gradient(#C5A880 1px, transparent 1px); background-size: 24px 24px;"></div>
        
        <div class="text-center px-4 py-16 z-10 max-w-3xl reveal-element">
            <div class="mb-4">
                <span class="text-gold-500 text-4xl font-serif">A</span>
                <span class="mx-2 text-gold-300 text-xl font-light">&</span>
                <span class="text-gold-500 text-4xl font-serif">S</span>
            </div>
            <p class="text-xs uppercase tracking-[0.5em] text-gray-500 mb-6">Kami Mengundang Anda</p>
            
            <h1 class="font-serif text-6xl md:text-8xl font-light text-charcoal leading-tight mb-8">
                Aditya & Sekar
            </h1>

            <p class="text-xs md:text-sm tracking-[0.4em] uppercase text-gold-700 font-semibold mb-12">
                SABTU, 12 DESEMBER 2026
            </p>

            <!-- COUNTDOWN TIMER -->
            <div class="grid grid-cols-4 gap-2 md:gap-4 max-w-lg mx-auto mb-16">
                <div class="bg-white/80 backdrop-blur border border-gold-200 p-3 md:p-4 rounded-lg shadow-sm">
                    <span id="days" class="font-serif text-2xl md:text-4xl font-light text-gold-700 block">00</span>
                    <span class="text-[8px] md:text-[10px] uppercase tracking-wider text-gray-500">Hari</span>
                </div>
                <div class="bg-white/80 backdrop-blur border border-gold-200 p-3 md:p-4 rounded-lg shadow-sm">
                    <span id="hours" class="font-serif text-2xl md:text-4xl font-light text-gold-700 block">00</span>
                    <span class="text-[8px] md:text-[10px] uppercase tracking-wider text-gray-500">Jam</span>
                </div>
                <div class="bg-white/80 backdrop-blur border border-gold-200 p-3 md:p-4 rounded-lg shadow-sm">
                    <span id="minutes" class="font-serif text-2xl md:text-4xl font-light text-gold-700 block">00</span>
                    <span class="text-[8px] md:text-[10px] uppercase tracking-wider text-gray-500">Menit</span>
                </div>
                <div class="bg-white/80 backdrop-blur border border-gold-200 p-3 md:p-4 rounded-lg shadow-sm">
                    <span id="seconds" class="font-serif text-2xl md:text-4xl font-light text-gold-700 block">00</span>
                    <span class="text-[8px] md:text-[10px] uppercase tracking-wider text-gray-500">Detik</span>
                </div>
            </div>

            <div class="animate-bounce">
                <a href="#couple" class="text-gold-500 hover:text-gold-800 transition text-sm">
                    <i class="fa-solid fa-chevron-down text-xl"></i>
                </a>
            </div>
        </div>
    </section>

    <!-- QUOTE & INTRO SECTION -->
    <section class="py-24 px-4 bg-white relative">
        <div class="max-w-3xl mx-auto text-center reveal-element">
            <i class="fa-solid fa-quote-left text-3xl text-gold-300 mb-6"></i>
            <p class="font-serif italic text-lg md:text-2xl text-gray-600 leading-relaxed mb-6">
                "Dan di antara tanda-tanda kekuasaan-Nya ialah Dia menciptakan untukmu isteri-isteri dari jenismu sendiri, supaya kamu cenderung dan merasa tenteram kepadanya, dan dijadikan-Nya diantaramu rasa kasih dan sayang."
            </p>
            <p class="text-xs uppercase tracking-widest text-gold-600 font-semibold mb-12">
                — QS. AR-RUM: 21
            </p>
            <div class="w-12 h-[1px] bg-gold-400 mx-auto"></div>
        </div>
    </section>

    <!-- COUPLE SECTION -->
    <section id="couple" class="py-24 px-4 bg-ivory relative overflow-hidden">
        <!-- Hiasan Sudut Emas -->
        <div class="absolute top-0 left-0 w-32 h-32 border-t-2 border-l-2 border-gold-200/50 pointer-events-none"></div>
        <div class="absolute bottom-0 right-0 w-32 h-32 border-b-2 border-r-2 border-gold-200/50 pointer-events-none"></div>

        <div class="max-w-5xl mx-auto text-center">
            <span class="text-xs uppercase tracking-[0.4em] text-gray-500 block mb-3 reveal-element">Menyambut Dengan Kasih</span>
            <h2 class="font-serif text-4xl md:text-6xl font-light text-charcoal mb-16 reveal-element">Kedua Mempelai</h2>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-16 md:gap-12 items-center">
                <!-- MEMPELAI PRIA -->
                <div class="flex flex-col items-center reveal-element">
                    <!-- Bingkai Foto Premium -->
                    <div class="relative w-64 h-80 md:w-72 md:h-96 border-4 border-gold-300 p-2 bg-white shadow-xl rotate-[-2deg] hover:rotate-0 transition-transform duration-500">
                        <img src="https://images.unsplash.com/photo-1507679799987-c73779587ccf?q=80&w=600&auto=format&fit=crop" alt="Pengantin Pria" class="w-full h-full object-cover">
                    </div>
                    
                    <h3 class="font-serif text-3xl md:text-4xl font-light text-gold-800 mt-8 mb-2">Aditya Pratama, S.T.</h3>
                    <p class="text-xs text-gray-500 mb-4 font-semibold tracking-widest">PENGANTIN PRIA</p>
                    
                    <p class="text-sm text-gray-600 leading-relaxed max-w-sm">
                        Putra sulung dari:<br>
                        <strong class="text-charcoal font-semibold">Bpk. Ir. Bambang Pratama</strong> <br class="md:hidden">& Ibu Sri Wahyuni
                    </p>

                    <div class="flex gap-4 mt-6">
                        <a href="#" class="w-8 h-8 rounded-full border border-gold-300 hover:bg-gold-500 hover:text-white flex items-center justify-center text-gold-600 transition"><i class="fa-brands fa-instagram"></i></a>
                        <a href="#" class="w-8 h-8 rounded-full border border-gold-300 hover:bg-gold-500 hover:text-white flex items-center justify-center text-gold-600 transition"><i class="fa-brands fa-twitter"></i></a>
                    </div>
                </div>

                <!-- MEMPELAI WANITA -->
                <div class="flex flex-col items-center reveal-element">
                    <!-- Bingkai Foto Premium -->
                    <div class="relative w-64 h-80 md:w-72 md:h-96 border-4 border-gold-300 p-2 bg-white shadow-xl rotate-[2deg] hover:rotate-0 transition-transform duration-500">
                        <img src="https://images.unsplash.com/photo-1544005313-94ddf0286df2?q=80&w=600&auto=format&fit=crop" alt="Pengantin Wanita" class="w-full h-full object-cover">
                    </div>
                    
                    <h3 class="font-serif text-3xl md:text-4xl font-light text-gold-800 mt-8 mb-2">Sekar Lestari, S.Ds.</h3>
                    <p class="text-xs text-gray-500 mb-4 font-semibold tracking-widest">PENGANTIN WANITA</p>
                    
                    <p class="text-sm text-gray-600 leading-relaxed max-w-sm">
                        Putri kedua dari:<br>
                        <strong class="text-charcoal font-semibold">Bpk. Drs. H. Hermawan Lestari</strong> <br class="md:hidden">& Ibu Hj. Ratna Sari
                    </p>

                    <div class="flex gap-4 mt-6">
                        <a href="#" class="w-8 h-8 rounded-full border border-gold-300 hover:bg-gold-500 hover:text-white flex items-center justify-center text-gold-600 transition"><i class="fa-brands fa-instagram"></i></a>
                        <a href="#" class="w-8 h-8 rounded-full border border-gold-300 hover:bg-gold-500 hover:text-white flex items-center justify-center text-gold-600 transition"><i class="fa-brands fa-twitter"></i></a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- EVENT DETAILS SECTION -->
    <section id="event" class="py-24 px-4 bg-white relative">
        <div class="max-w-5xl mx-auto text-center">
            <span class="text-xs uppercase tracking-[0.4em] text-gray-500 block mb-3 reveal-element">Save The Date</span>
            <h2 class="font-serif text-4xl md:text-6xl font-light text-charcoal mb-16 reveal-element">Rangkaian Acara</h2>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 md:gap-12">
                
                <!-- CARD 1: AKAD NIKAH -->
                <div class="bg-ivory border-2 border-gold-200 p-8 md:p-12 rounded-lg shadow-lg relative overflow-hidden flex flex-col justify-between hover:border-gold-500 transition-colors duration-500 reveal-element">
                    <!-- Ornamen Top -->
                    <div class="absolute top-0 inset-x-0 h-2 bg-gradient-to-r from-gold-300 via-gold-500 to-gold-300"></div>
                    
                    <div>
                        <div class="w-16 h-16 bg-gold-100 rounded-full flex items-center justify-center mx-auto mb-6 text-gold-600">
                            <i class="fa-solid fa-ring text-2xl"></i>
                        </div>
                        
                        <h3 class="font-serif text-3xl font-light text-gold-800 mb-2">Akad Nikah</h3>
                        <div class="w-12 h-[1px] bg-gold-400 mx-auto my-4"></div>
                        
                        <p class="font-bold text-sm tracking-widest text-charcoal mb-6 uppercase">SABTU, 12 DESEMBER 2026</p>
                        
                        <div class="space-y-3 text-sm text-gray-600 mb-8">
                            <p class="flex items-center justify-center gap-2"><i class="fa-regular fa-clock text-gold-600"></i> Pukul 09.00 - 11.00 WITA</p>
                            <p class="flex items-center justify-center gap-2"><i class="fa-solid fa-map-marker-alt text-gold-600"></i> Masjid Raya Sabilal Muhtadin</p>
                            <p class="text-xs italic text-gray-400">Jl. Jenderal Sudirman, Banjarmasin, Kalimantan Selatan</p>
                        </div>
                    </div>

                    <div class="flex flex-col sm:flex-row gap-4 justify-center">
                        <a href="https://maps.google.com" target="_blank" class="px-6 py-2.5 bg-white border border-gold-500 text-gold-700 hover:bg-gold-500 hover:text-white font-semibold uppercase text-xs rounded transition flex items-center justify-center gap-2">
                            <i class="fa-solid fa-map-location-dot"></i> Buka Google Maps
                        </a>
                        <a href="#" class="px-6 py-2.5 bg-gold-500 hover:bg-gold-600 text-charcoal font-bold uppercase text-xs rounded transition flex items-center justify-center gap-2">
                            <i class="fa-regular fa-calendar-plus"></i> Simpan Agenda
                        </a>
                    </div>
                </div>

                <!-- CARD 2: RESEPSI PERNIKAHAN -->
                <div class="bg-ivory border-2 border-gold-200 p-8 md:p-12 rounded-lg shadow-lg relative overflow-hidden flex flex-col justify-between hover:border-gold-500 transition-colors duration-500 reveal-element">
                    <!-- Ornamen Top -->
                    <div class="absolute top-0 inset-x-0 h-2 bg-gradient-to-r from-gold-300 via-go
