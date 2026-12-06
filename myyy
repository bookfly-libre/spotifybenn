<html lang="es" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SpotyLocal Premium - Tu Música MP3</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts: Inter & Plus Jakarta Sans -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@700;800&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    colors: {
                        spotify: {
                            green: '#1DB954',
                            greenHover: '#1ed760',
                            black: '#000000',
                            base: '#121212',
                            elevated: '#181818',
                            highlight: '#282828',
                            press: '#000000',
                            subtext: '#b3b3b3'
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-spotify-black text-white font-sans antialiased h-screen flex flex-col overflow-hidden select-none">

    <!-- Main Container (Sidebar + Main View) -->
    <div class="flex-1 flex overflow-hidden p-2 gap-2">
        
        <!-- Left Sidebar (Hidden on mobile, visible on md+) -->
        <aside class="hidden md:flex flex-col w-64 lg:w-72 gap-2 shrink-0">
            <!-- Top Navigation Card -->
            <div class="bg-spotify-base rounded-xl p-4 flex flex-col gap-4">
                <div class="flex items-center gap-2 px-2 text-white font-display font-bold text-xl tracking-tight">
                    <i class="fa-brands fa-spotify text-spotify-green text-3xl"></i>
                    <span>SpotyLocal</span>
                    <span class="text-[10px] uppercase bg-gradient-to-r from-amber-400 to-yellow-600 text-black font-extrabold px-1.5 py-0.5 rounded ml-1">Premium</span>
                </div>
                <nav class="flex flex-col gap-2">
                    <button onclick="filterSongs('all')" id="nav-home" class="flex items-center gap-4 px-3 py-2 text-white font-semibold rounded-lg hover:bg-spotify-highlight transition cursor-pointer">
                        <i class="fa-solid fa-house text-xl w-6 text-center"></i>
                        <span>Inicio</span>
                    </button>
                    <button onclick="focusSearch()" class="flex items-center gap-4 px-3 py-2 text-spotify-subtext hover:text-white font-semibold rounded-lg hover:bg-spotify-highlight transition cursor-pointer">
                        <i class="fa-solid fa-magnifying-glass text-xl w-6 text-center"></i>
                        <span>Buscar</span>
                    </button>
                </nav>
            </div>

            <!-- Library Card -->
            <div class="bg-spotify-base rounded-xl flex-1 flex flex-col overflow-hidden">
                <div class="p-4 flex items-center justify-between shadow-sm">
                    <button onclick="filterSongs('all')" class="flex items-center gap-3 text-spotify-subtext hover:text-white font-semibold transition cursor-pointer">
                        <i class="fa-solid fa-lines-leaning text-xl"></i>
                        <span>Tu Biblioteca</span>
                    </button>
                    <button onclick="triggerFileInput()" title="Agregar archivos MP3" class="w-8 h-8 rounded-full hover:bg-spotify-highlight flex items-center justify-center text-spotify-subtext hover:text-white transition cursor-pointer">
                        <i class="fa-solid fa-plus"></i>
                    </button>
                </div>

                <!-- Filter Pills -->
                <div class="px-4 pb-3 flex gap-2 overflow-x-auto no-scrollbar">
                    <button onclick="filterSongs('all')" id="pill-all" class="px-3 py-1 rounded-full text-xs font-medium bg-white text-black transition cursor-pointer shrink-0">Todas</button>
                    <button onclick="filterSongs('favorites')" id="pill-fav" class="px-3 py-1 rounded-full text-xs font-medium bg-spotify-highlight text-white hover:bg-neutral-700 transition cursor-pointer shrink-0">Favoritas</button>
                </div>

                <!-- Quick Playlist Info -->
                <div class="flex-1 overflow-y-auto px-2 pb-4 space-y-1">
                    <div onclick="filterSongs('all')" class="flex items-center gap-3 p-2 rounded-lg hover:bg-spotify-highlight cursor-pointer transition bg-spotify-highlight/40">
                        <div class="w-12 h-12 rounded-md bg-gradient-to-br from-indigo-600 via-purple-600 to-emerald-500 flex items-center justify-center shrink-0 shadow-md">
                            <i class="fa-solid fa-music text-white text-lg"></i>
                        </div>
                        <div class="overflow-hidden">
                            <p class="text-sm font-semibold text-white truncate">Mis MP3 Locales</p>
                            <p class="text-xs text-spotify-subtext truncate">Playlist • <span id="sidebar-count">0 canciones</span></p>
                        </div>
                    </div>
                    
                    <div onclick="filterSongs('favorites')" class="flex items-center gap-3 p-2 rounded-lg hover:bg-spotify-highlight cursor-pointer transition">
                        <div class="w-12 h-12 rounded-md bg-gradient-to-br from-purple-700 to-blue-300 flex items-center justify-center shrink-0 shadow-md">
                            <i class="fa-solid fa-heart text-white text-lg"></i>
                        </div>
                        <div class="overflow-hidden">
                            <p class="text-sm font-semibold text-white truncate">Tus Me Gusta</p>
                            <p class="text-xs text-spotify-subtext truncate">Playlist • <span id="fav-count">0 canciones</span></p>
                        </div>
                    </div>
                </div>
            </div>
        </aside>

        <!-- Main Content Area -->
        <main id="main-scroll" class="flex-1 bg-spotify-base rounded-xl overflow-y-auto relative flex flex-col">
            
            <!-- Top Gradient Header -->
            <div class="bg-gradient-to-b from-emerald-900/70 via-spotify-base/90 to-spotify-base p-4 sm:p-6 pb-4">
                
                <!-- Top Bar (Search & Upload CTA) -->
                <header class="flex flex-wrap items-center justify-between gap-3 mb-6">
                    <div class="flex items-center gap-2 md:hidden">
                        <i class="fa-brands fa-spotify text-spotify-green text-2xl"></i>
                        <span class="font-display font-bold text-lg">SpotyLocal</span>
                    </div>

                    <!-- Search Input -->
                    <div class="relative flex-1 max-w-md">
                        <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-spotify-subtext text-sm"></i>
                        <input type="text" id="search-input" oninput="handleSearch(this.value)" placeholder="¿Qué quieres escuchar de tus MP3?" 
                               class="w-full bg-spotify-highlight/90 hover:bg-spotify-highlight focus:bg-spotify-highlight text-sm text-white placeholder-spotify-subtext rounded-full py-2.5 pl-10 pr-4 outline-none border border-transparent focus:border-white/30 transition">
                    </div>

                    <!-- Upload Button -->
                    <div class="flex items-center gap-3">
                        <button onclick="triggerFileInput()" class="bg-white hover:scale-105 active:scale-95 text-black font-bold text-xs sm:text-sm px-4 py-2.5 rounded-full flex items-center gap-2 transition shadow-lg cursor-pointer">
                            <i class="fa-solid fa-cloud-arrow-up"></i>
                            <span>Agregar MP3</span>
                        </button>
                    </div>
                </header>

                <!-- Playlist Hero Banner -->
                <div class="flex flex-col sm:flex-row items-center sm:items-end gap-5 pt-2">
                    <div class="w-36 h-36 sm:w-48 sm:h-48 rounded-lg bg-gradient-to-br from-emerald-500 via-teal-700 to-neutral-900 shadow-2xl flex items-center justify-center shrink-0 relative group overflow-hidden">
                        <i class="fa-solid fa-compact-disc text-6xl sm:text-7xl text-white/90 group-hover:rotate-45 transition-transform duration-500"></i>
                        <div class="absolute inset-0 bg-black/20"></div>
                    </div>
                    <div class="text-center sm:text-left flex-1">
                        <span class="text-xs font-bold uppercase tracking-wider text-white/90 hidden sm:inline-block">Playlist Local • Audio Sin Pérdida</span>
                        <h1 id="playlist-title" class="font-display font-extrabold text-3xl sm:text-5xl lg:text-6xl tracking-tight mt-1 mb-3">Mis MP3 Locales</h1>
                        <p class="text-spotify-subtext text-xs sm:text-sm flex flex-wrap items-center justify-center sm:justify-start gap-1.5">
                            <span class="text-white font-semibold">Usuario Premium</span>
                            <span>•</span>
                            <span id="hero-song-count">0 canciones</span>
                            <span>•</span>
                            <span id="hero-total-duration">0 min</span>
                        </p>
                    </div>
                </div>
            </div>

            <!-- Action Controls Bar -->
            <div class="px-4 sm:px-6 py-4 flex items-center justify-between gap-4 bg-spotify-base/95 sticky top-0 z-10 backdrop-blur-md">
                <div class="flex items-center gap-4 sm:gap-6">
                    <!-- Big Green Play Button -->
                    <button onclick="togglePlayPause()" id="hero-play-btn" class="w-12 h-12 sm:w-14 sm:h-14 rounded-full bg-spotify-green hover:bg-spotify-greenHover hover:scale-105 active:scale-95 text-black flex items-center justify-center text-xl shadow-lg transition cursor-pointer">
                        <i class="fa-solid fa-play ml-0.5"></i>
                    </button>

                    <!-- Big Shuffle Button -->
                    <button onclick="playRandomImmediate()" title="Reproducción Aleatoria Instantánea" class="flex items-center gap-2 px-4 py-2 rounded-full border border-spotify-subtext/40 hover:border-white text-white text-xs sm:text-sm font-semibold hover:scale-105 transition cursor-pointer">
                        <i class="fa-solid fa-shuffle text-spotify-green"></i>
                        <span>Aleatorio</span>
                    </button>

                    <!-- Clear Playlist -->
                    <button onclick="clearAllSongs()" id="clear-btn" title="Limpiar lista" class="hidden text-spotify-subtext hover:text-red-400 text-lg transition cursor-pointer p-2">
                        <i class="fa-solid fa-trash-can"></i>
                    </button>
                </div>

                <div class="text-xs text-spotify-subtext hidden sm:flex items-center gap-2">
                    <span>Orden: Personalizado</span>
                    <i class="fa-solid fa-list-ul"></i>
                </div>
            </div>

            <!-- Song List / Dropzone Container -->
            <div class="flex-1 px-4 sm:px-6 pb-8 flex flex-col">
                
                <!-- Table Header -->
                <div id="table-header" class="hidden grid grid-cols-12 gap-4 px-4 py-2 border-b border-white/10 text-xs font-medium text-spotify-subtext uppercase tracking-wider mb-2">
                    <div class="col-span-1 text-center">#</div>
                    <div class="col-span-7 sm:col-span-6">Título</div>
                    <div class="hidden sm:block sm:col-span-3">Formato</div>
                    <div class="col-span-4 sm:col-span-2 text-right"><i class="fa-regular fa-clock"></i></div>
                </div>

                <!-- Empty State / Drag & Drop Zone -->
                <div id="drop-zone" onclick="triggerFileInput()" class="flex-1 my-2 border-2 border-dashed border-white/15 hover:border-spotify-green/70 bg-spotify-elevated/40 hover:bg-spotify-elevated/80 rounded-2xl p-8 flex flex-col items-center justify-center text-center transition cursor-pointer group">
                    <div class="w-16 h-16 rounded-full bg-spotify-highlight group-hover:bg-spotify-green/20 flex items-center justify-center mb-4 transition">
                        <i class="fa-solid fa-music text-2xl text-spotify-green"></i>
                    </div>
                    <h3 class="font-display font-bold text-lg sm:text-xl text-white mb-2">Arrastra y suelta tus archivos MP3 aquí</h3>
                    <p class="text-spotify-subtext text-sm max-w-md mb-5">Selecciona múltiples canciones de tu dispositivo para armar tu playlist instantánea y escucharlas de forma aleatoria.</p>
                    <span class="bg-spotify-green text-black font-bold text-sm px-6 py-2.5 rounded-full group-hover:bg-spotify-greenHover transition">
                        Seleccionar archivos MP3
                    </span>
                </div>

                <!-- Songs List Container -->
                <div id="song-list" class="flex flex-col gap-1"></div>

            </div>
        </main>
    </div>

    <!-- Bottom Player Bar (Spotify Style) -->
    <footer class="h-24 bg-spotify-black px-3 sm:px-4 flex items-center justify-between gap-2 sm:gap-4 border-t border-white/5 shrink-0 z-20">
        
        <!-- Left: Current Track Info -->
        <div class="flex items-center gap-3 w-1/3 min-w-[120px] sm:min-w-[180px]">
            <div id="player-cover" class="w-12 h-12 sm:w-14 sm:h-14 rounded-md bg-spotify-highlight flex items-center justify-center shrink-0 overflow-hidden relative shadow-md">
                <i class="fa-solid fa-music text-spotify-subtext text-lg"></i>
            </div>
            <div class="overflow-hidden flex-1">
                <div id="player-title" class="text-xs sm:text-sm font-semibold text-white truncate">Ninguna canción seleccionada</div>
                <div id="player-artist" class="text-[11px] sm:text-xs text-spotify-subtext truncate">Agrega archivos MP3 para empezar</div>
            </div>
            <button onclick="toggleCurrentFavorite()" id="player-fav-btn" class="text-spotify-subtext hover:text-white transition p-2 hidden sm:block cursor-pointer" title="Guardar en Tus Me Gusta">
                <i class="fa-regular fa-heart"></i>
            </button>
        </div>

        <!-- Center: Playback Controls & Progress Bar -->
        <div class="flex flex-col items-center justify-center flex-1 max-w-xl gap-1.5">
            <!-- Buttons -->
            <div class="flex items-center gap-4 sm:gap-6">
                <!-- Shuffle -->
                <button onclick="toggleShuffle()" id="btn-shuffle" title="Activar/Desactivar Aleatorio" class="text-spotify-green hover:text-spotify-greenHover transition relative p-1 cursor-pointer">
                    <i class="fa-solid fa-shuffle text-sm sm:text-base"></i>
                    <span id="shuffle-dot" class="w-1 h-1 bg-spotify-green rounded-full absolute -bottom-1 left-1/2 -translate-x-1/2"></span>
                </button>

                <!-- Previous -->
                <button onclick="playPrevious()" title="Anterior" class="text-spotify-subtext hover:text-white transition p-1 cursor-pointer">
                    <i class="fa-solid fa-backward-step text-lg sm:text-xl"></i>
                </button>

                <!-- Play / Pause -->
                <button onclick="togglePlayPause()" id="btn-play-pause" title="Reproducir / Pausar" class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white hover:scale-105 active:scale-95 text-black flex items-center justify-center transition cursor-pointer">
                    <i class="fa-solid fa-play text-sm sm:text-base ml-0.5"></i>
                </button>

                <!-- Next -->
                <button onclick="playNext()" title="Siguiente" class="text-spotify-subtext hover:text-white transition p-1 cursor-pointer">
                    <i class="fa-solid fa-forward-step text-lg sm:text-xl"></i>
                </button>

                <!-- Repeat -->
                <button onclick="toggleRepeat()" id="btn-repeat" title="Repetir" class="text-spotify-subtext hover:text-white transition relative p-1 cursor-pointer">
                    <i class="fa-solid fa-repeat text-sm sm:text-base"></i>
                    <span id="repeat-dot" class="hidden w-1 h-1 bg-spotify-green rounded-full absolute -bottom-1 left-1/2 -translate-x-1/2"></span>
                </button>
            </div>

            <!-- Progress Bar -->
            <div class="w-full flex items-center gap-2 text-[11px] text-spotify-subtext font-mono">
                <span id="time-current" class="w-9 text-right">0:00</span>
                <div id="progress-container" onclick="seekAudio(event)" class="flex-1 h-1.5 bg-white/20 rounded-full cursor-pointer group relative flex items-center">
                    <div id="progress-bar" class="h-full bg-white group-hover:bg-spotify-green rounded-full w-0 relative transition-all duration-75">
                        <div class="w-3 h-3 bg-white rounded-full absolute right-0 top-1/2 -translate-y-1/2 opacity-0 group-hover:opacity-100 shadow"></div>
                    </div>
                </div>
                <span id="time-total" class="w-9">0:00</span>
            </div>
        </div>

        <!-- Right: Volume & Extra Controls -->
        <div class="hidden md:flex items-center justify-end gap-3 w-1/3 min-w-[150px]">
            <button onclick="triggerFileInput()" title="Agregar más música" class="text-spotify-subtext hover:text-white transition p-1.5 cursor-pointer">
                <i class="fa-solid fa-folder-plus text-sm"></i>
            </button>
            <button onclick="toggleMute()" id="btn-volume" class="text-spotify-subtext hover:text-white transition p-1.5 cursor-pointer">
                <i class="fa-solid fa-volume-high text-sm"></i>
            </button>
            <div id="volume-container" onclick="changeVolume(event)" class="w-24 h-1.5 bg-white/20 rounded-full cursor-pointer group relative flex items-center">
                <div id="volume-bar" class="h-full bg-white group-hover:bg-spotify-green rounded-full w-full relative">
                    <div class="w-3 h-3 bg-white rounded-full absolute right-0 top-1/2 -translate-y-1/2 opacity-0 group-hover:opacity-100 shadow"></div>
                </div>
            </div>
        </div>
    </footer>

    <!-- Hidden File Input & Audio Element -->
    <input type="file" id="mp3-input" accept="audio/mp3,audio/*" multiple class="hidden" onchange="handleFiles(this.files)">
    <audio id="audio-player"></audio>

    <!-- Toast Notification Container -->
    <div id="toast-container" class="fixed bottom-28 left-1/2 -translate-x-1/2 z-50 pointer-events-none flex flex-col gap-2"></div>

    <!-- Custom CSS for Scrollbars & Animations -->
    <style>
        /* Custom sleek scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(255, 255, 255, 0.2);
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(255, 255, 255, 0.4);
        }
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Equalizer Animation for Playing Track */
        @keyframes eq-bar {
            0%, 100% { height: 4px; }
            50% { height: 14px; }
        }
        .eq-1 { animation: eq-bar 0.6s ease-in-out infinite; }
        .eq-2 { animation: eq-bar 0.6s ease-in-out 0.2s infinite; }
        .eq-3 { animation: eq-bar 0.6s ease-in-out 0.4s infinite; }
    </style>

    <script>
        // --- State Management ---
        let songs = []; // Array of { id, title, artist, duration, durationSec, url, file, favorite, color }
        let currentIndex = -1;
        let isPlaying = false;
        let isShuffle = true; // Enabled by default as requested ("escucharlas aleatoriamente")
        let isRepeat = false; // false = none, true = repeat all/one
        let currentFilter = 'all'; // 'all' | 'favorites'
        let searchQuery = '';
        let playHistory = [];
        let lastVolume = 1;

        // Gradient covers palette for local tracks without album art
        const coverGradients = [
            'from-emerald-500 to-teal-800',
            'from-purple-600 to-indigo-900',
            'from-rose-500 to-pink-900',
            'from-amber-500 to-orange-800',
            'from-cyan-500 to-blue-800',
            'from-fuchsia-600 to-purple-900',
            'from-lime-500 to-green-800'
        ];

        // DOM Elements
        const audio = document.getElementById('audio-player');
        const songListEl = document.getElementById('song-list');
        const dropZoneEl = document.getElementById('drop-zone');
        const tableHeaderEl = document.getElementById('table-header');
        const mp3Input = document.getElementById('mp3-input');

        // --- Initialization & Drag-and-Drop ---
        window.addEventListener('DOMContentLoaded', () => {
            setupDragAndDrop();
            setupAudioEvents();
            setupKeyboardShortcuts();
            updateShuffleUI();
        });

        function setupDragAndDrop() {
            const mainArea = document.getElementById('main-scroll');
            
            ['dragenter', 'dragover', 'dragleave', 'drop'].forEach(eventName => {
                mainArea.addEventListener(eventName, preventDefaults, false);
                document.body.addEventListener(eventName, preventDefaults, false);
            });

            function preventDefaults(e) {
                e.preventDefault();
                e.stopPropagation();
            }

            mainArea.addEventListener('dragover', () => {
                dropZoneEl.classList.add('border-spotify-green', 'bg-spotify-elevated');
            });

            mainArea.addEventListener('dragleave', () => {
                dropZoneEl.classList.remove('border-spotify-green', 'bg-spotify-elevated');
            });

            mainArea.addEventListener('drop', (e) => {
                dropZoneEl.classList.remove('border-spotify-green', 'bg-spotify-elevated');
                const files = e.dataTransfer.files;
                if (files && files.length > 0) {
                    handleFiles(files);
                }
            });
        }

        function triggerFileInput() {
            mp3Input.click();
        }

        // --- File Processing ---
        async function handleFiles(fileList) {
            const validFiles = Array.from(fileList).filter(file => 
                file.type.startsWith('audio/') || file.name.toLowerCase().endsWith('.mp3')
            );

            if (validFiles.length === 0) {
                showToast('Por favor selecciona archivos de audio válidos (.mp3).', 'error');
                return;
            }

            showToast(`Cargando ${validFiles.length} canción(es)...`);

            const wasEmpty = songs.length === 0;

            for (const file of validFiles) {
                const url = URL.createObjectURL(file);
                const parsed = parseFileName(file.name);
                const randomGradient = coverGradients[Math.floor(Math.random() * coverGradients.length)];
                
                const songObj = {
                    id: crypto.randomUUID ? crypto.randomUUID() : Date.now() + Math.random(),
                    title: parsed.title,
                    artist: parsed.artist,
                    duration: '--:--',
                    durationSec: 0,
                    url: url,
                    favorite: false,
                    gradient: randomGradient,
                    size: (file.size / (1024 * 1024)).toFixed(1) + ' MB'
                };

                // Extract audio duration asynchronously
                extractDuration(songObj);
                songs.push(songObj);
            }

            mp3Input.value = ''; // Reset input
            renderSongs();
            updateStats();

            // Auto-play a random song if playlist was previously empty
            if (wasEmpty && songs.length > 0) {
                playRandomImmediate();
            } else {
                showToast(`¡${validFiles.length} canciones agregadas a tu playlist!`);
            }
        }

        function parseFileName(filename) {
            // Remove extension
            let clean = filename.replace(/\.[^/.]+$/, "");
            // Clean track numbers like "01 - " or "01. "
            clean = clean.replace(/^\d+[\s.-]+/, "");
            
            if (clean.includes(' - ')) {
                const parts = clean.split(' - ');
                return {
                    artist: parts[0].trim(),
                    title: parts.slice(1).join(' - ').trim()
                };
            }
            return {
                title: clean.trim(),
                artist: 'Archivo MP3 Local'
            };
        }

        function extractDuration(songObj) {
            const tempAudio = new Audio();
            tempAudio.src = songObj.url;
            tempAudio.addEventListener('loadedmetadata', () => {
                songObj.durationSec = tempAudio.duration;
                songObj.duration = formatTime(tempAudio.duration);
                const durEl = document.getElementById(`dur-${songObj.id}`);
                if (durEl) durEl.textContent = songObj.duration;
                updateStats();
            });
        }

        // --- Rendering ---
        function renderSongs() {
            const filtered = getFilteredSongs();

            if (songs.length === 0) {
                dropZoneEl.classList.remove('hidden');
                tableHeaderEl.classList.add('hidden');
                document.getElementById('clear-btn').classList.add('hidden');
                songListEl.innerHTML = '';
                return;
            }

            // Show compact dropzone at bottom if songs exist, and show table header
            dropZoneEl.classList.add('hidden');
            tableHeaderEl.classList.remove('hidden');
            document.getElementById('clear-btn').classList.remove('hidden');

            if (filtered.length === 0) {
                songListEl.innerHTML = `
                    <div class="text-center py-12 text-spotify-subtext">
                        <i class="fa-solid fa-magnifying-glass text-3xl mb-3 opacity-50"></i>
                        <p>No se encontraron canciones con ese filtro.</p>
                    </div>
                `;
                return;
            }

            songListEl.innerHTML = filtered.map((song, idx) => {
                const realIndex = songs.findIndex(s => s.id === song.id);
                const isCurrent = realIndex === currentIndex;
                const titleColor = isCurrent ? 'text-spotify-green' : 'text-white';
                
                return `
                <div onclick="playSong(${realIndex})" 
                     class="group grid grid-cols-12 gap-4 items-center px-4 py-2.5 rounded-lg hover:bg-white/10 transition cursor-pointer ${isCurrent ? 'bg-white/10' : ''}">
                    
                    <!-- Index / Equalizer / Play Icon -->
                    <div class="col-span-1 text-center text-sm text-spotify-subtext flex items-center justify-center">
                        ${isCurrent && isPlaying ? `
                            <div class="flex items-end gap-0.5 h-3.5">
                                <span class="w-1 bg-spotify-green eq-1 rounded-full"></span>
                                <span class="w-1 bg-spotify-green eq-2 rounded-full"></span>
                                <span class="w-1 bg-spotify-green eq-3 rounded-full"></span>
                            </div>
                        ` : `
                            <span class="group-hover:hidden ${isCurrent ? 'text-spotify-green font-bold' : ''}">${idx + 1}</span>
                            <i class="fa-solid fa-play text-white hidden group-hover:inline-block text-xs"></i>
                        `}
                    </div>

                    <!-- Cover & Title -->
                    <div class="col-span-7 sm:col-span-6 flex items-center gap-3 overflow-hidden">
                        <div class="w-10 h-10 rounded bg-gradient-to-br ${song.gradient} flex items-center justify-center shrink-0 shadow">
                            <i class="fa-solid fa-music text-white/90 text-xs"></i>
                        </div>
                        <div class="overflow-hidden">
                            <p class="text-sm font-medium ${titleColor} truncate">${escapeHtml(song.title)}</p>
                            <p class="text-xs text-spotify-subtext truncate">${escapeHtml(song.artist)}</p>
                        </div>
                    </div>

                    <!-- Format / Size -->
                    <div class="hidden sm:flex sm:col-span-3 items-center gap-2 text-xs text-spotify-subtext">
                        <span class="bg-white/10 px-2 py-0.5 rounded text-[10px] font-semibold">MP3</span>
                        <span>${song.size}</span>
                    </div>

                    <!-- Actions & Duration -->
                    <div class="col-span-4 sm:col-span-2 flex items-center justify-end gap-3 text-xs text-spotify-subtext">
                        <button onclick="event.stopPropagation(); toggleFavorite('${song.id}')" 
                                class="${song.favorite ? 'text-spotify-green opacity-100' : 'opacity-0 group-hover:opacity-100 hover:text-white'} transition p-1 cursor-pointer"
                                title="Me gusta">
                            <i class="${song.favorite ? 'fa-solid' : 'fa-regular'} fa-heart text-sm"></i>
                        </button>
                        <span id="dur-${song.id}" class="font-mono w-10 text-right">${song.duration}</span>
                        <button onclick="event.stopPropagation(); removeSong('${song.id}')" 
                                class="opacity-0 group-hover:opacity-100 hover:text-red-400 transition p-1 cursor-pointer"
                                title="Eliminar">
                            <i class="fa-solid fa-xmark text-sm"></i>
                        </button>
                    </div>
                </div>
                `;
            }).join('');
        }

        function getFilteredSongs() {
            return songs.filter(song => {
                const matchesFilter = currentFilter === 'all' || (currentFilter === 'favorites' && song.favorite);
                const matchesSearch = song.title.toLowerCase().includes(searchQuery.toLowerCase()) || 
                                      song.artist.toLowerCase().includes(searchQuery.toLowerCase());
                return matchesFilter && matchesSearch;
            });
        }

        // --- Playback Logic ---
        function playSong(index) {
            if (index < 0 || index >= songs.length) return;

            if (currentIndex !== -1 && currentIndex !== index) {
                playHistory.push(currentIndex);
            }

            currentIndex = index;
            const song = songs[currentIndex];

            audio.src = song.url;
            audio.play().then(() => {
                isPlaying = true;
                updatePlayerUI();
                renderSongs();
            }).catch(err => {
                console.error("Error al reproducir:", err);
                showToast("No se pudo reproducir este archivo.", "error");
            });
        }

        function togglePlayPause() {
            if (songs.length === 0) {
                triggerFileInput();
                return;
            }

            if (currentIndex === -1) {
                if (isShuffle) {
                    playRandomImmediate();
                } else {
                    playSong(0);
                }
                return;
            }

            if (audio.paused) {
                audio.play();
                isPlaying = true;
            } else {
                audio.pause();
                isPlaying = false;
            }
            updatePlayerUI();
            renderSongs();
        }

        function playRandomImmediate() {
            if (songs.length === 0) {
                triggerFileInput();
                return;
            }
            isShuffle = true;
            updateShuffleUI();

            if (songs.length === 1) {
                playSong(0);
                return;
            }

            let randomIndex;
            do {
                randomIndex = Math.floor(Math.random() * songs.length);
            } while (randomIndex === currentIndex);

            playSong(randomIndex);
            showToast(`Aleatorio: ${songs[randomIndex].title}`);
        }

        function playNext() {
            if (songs.length === 0) return;

            if (isShuffle) {
                if (songs.length === 1) {
                    playSong(0);
                    return;
                }
                let nextIndex;
                do {
                    nextIndex = Math.floor(Math.random() * songs.length);
                } while (nextIndex === currentIndex);
                playSong(nextIndex);
            } else {
                const nextIndex = (currentIndex + 1) % songs.length;
                playSong(nextIndex);
            }
        }

        function playPrevious() {
            if (songs.length === 0) return;

            // If more than 3 seconds into the song, restart it
            if (audio.currentTime > 3) {
                audio.currentTime = 0;
                return;
            }

            if (playHistory.length > 0) {
                const prevIndex = playHistory.pop();
                if (prevIndex < songs.length) {
                    currentIndex = prevIndex;
                    const song = songs[currentIndex];
                    audio.src = song.url;
                    audio.play();
                    isPlaying = true;
                    updatePlayerUI();
                    renderSongs();
                    return;
                }
            }

            const prevIndex = (currentIndex - 1 + songs.length) % songs.length;
            playSong(prevIndex);
        }

        function toggleShuffle() {
            isShuffle = !isShuffle;
            updateShuffleUI();
            showToast(isShuffle ? 'Modo aleatorio activado' : 'Modo aleatorio desactivado');
        }

        function updateShuffleUI() {
            const btn = document.getElementById('btn-shuffle');
            const dot = document.getElementById('shuffle-dot');
            if (isShuffle) {
                btn.classList.remove('text-spotify-subtext');
                btn.classList.add('text-spotify-green');
                dot.classList.remove('hidden');
            } else {
                btn.classList.add('text-spotify-subtext');
                btn.classList.remove('text-spotify-green');
                dot.classList.add('hidden');
            }
        }

        function toggleRepeat() {
            isRepeat = !isRepeat;
            const btn = document.getElementById('btn-repeat');
            const dot = document.getElementById('repeat-dot');
            if (isRepeat) {
                btn.classList.remove('text-spotify-subtext');
                btn.classList.add('text-spotify-green');
                dot.classList.remove('hidden');
                showToast('Repetición activada');
            } else {
                btn.classList.add('text-spotify-subtext');
                btn.classList.remove('text-spotify-green');
                dot.classList.add('hidden');
                showToast('Repetición desactivada');
            }
        }

        // --- Audio Events & Progress ---
        function setupAudioEvents() {
            audio.addEventListener('timeupdate', () => {
                if (!audio.duration) return;
                const percent = (audio.currentTime / audio.duration) * 100;
                document.getElementById('progress-bar').style.width = `${percent}%`;
                document.getElementById('time-current').textContent = formatTime(audio.currentTime);
            });

            audio.addEventListener('loadedmetadata', () => {
                document.getElementById('time-total').textContent = formatTime(audio.duration);
            });

            audio.addEventListener('ended', () => {
                if (isRepeat && songs.length === 1) {
                    audio.currentTime = 0;
                    audio.play();
                } else {
                    playNext();
                }
            });
        }

        function seekAudio(e) {
            if (!audio.duration) return;
            const container = document.getElementById('progress-container');
            const rect = container.getBoundingClientRect();
            const clickX = e.clientX - rect.left;
            const ratio = Math.max(0, Math.min(1, clickX / rect.width));
            audio.currentTime = ratio * audio.duration;
        }

        function changeVolume(e) {
            const container = document.getElementById('volume-container');
            const rect = container.getBoundingClientRect();
            const clickX = e.clientX - rect.left;
            const ratio = Math.max(0, Math.min(1, clickX / rect.width));
            audio.volume = ratio;
            lastVolume = ratio;
            updateVolumeUI();
        }

        function toggleMute() {
            if (audio.volume > 0) {
                lastVolume = audio.volume;
                audio.volume = 0;
            } else {
                audio.volume = lastVolume || 1;
            }
            updateVolumeUI();
        }

        function updateVolumeUI() {
            const vol = audio.volume;
            document.getElementById('volume-bar').style.width = `${vol * 100}%`;
            const icon = document.querySelector('#btn-volume i');
            if (vol === 0) {
                icon.className = 'fa-solid fa-volume-xmark text-sm text-red-400';
            } else if (vol < 0.5) {
                icon.className = 'fa-solid fa-volume-low text-sm';
            } else {
                icon.className = 'fa-solid fa-volume-high text-sm';
            }
        }

        // --- UI Updates & Helpers ---
        function updatePlayerUI() {
            const playIcon = isPlaying ? 'fa-pause' : 'fa-play';
            const marginFix = isPlaying ? '' : 'ml-0.5';

            document.getElementById('btn-play-pause').innerHTML = `<i class="fa-solid ${playIcon} text-sm sm:text-base ${marginFix}"></i>`;
            document.getElementById('hero-play-btn').innerHTML = `<i class="fa-solid ${playIcon} ${marginFix}"></i>`;

            if (currentIndex >= 0 && songs[currentIndex]) {
                const song = songs[currentIndex];
                document.getElementById('player-title').textContent = song.title;
                document.getElementById('player-artist').textContent = song.artist;
                
                const coverEl = document.getElementById('player-cover');
                coverEl.className = `w-12 h-12 sm:w-14 sm:h-14 rounded-md bg-gradient-to-br ${song.gradient} flex items-center justify-center shrink-0 shadow-md`;
                coverEl.innerHTML = `<i class="fa-solid fa-music text-white text-lg"></i>`;

                const favBtn = document.getElementById('player-fav-btn');
                favBtn.classList.remove('hidden');
                favBtn.innerHTML = `<i class="${song.favorite ? 'fa-solid text-spotify-green' : 'fa-regular'} fa-heart"></i>`;
            } else {
                document.getElementById('player-title').textContent = 'Ninguna canción seleccionada';
                document.getElementById('player-artist').textContent = 'Agrega archivos MP3 para empezar';
                document.getElementById('player-fav-btn').classList.add('hidden');
            }
        }

        function updateStats() {
            const count = songs.length;
            const favCount = songs.filter(s => s.favorite).length;
            const totalSec = songs.reduce((acc, s) => acc + (s.durationSec || 0), 0);
            const totalMin = Math.floor(totalSec / 60);

            document.getElementById('sidebar-count').textContent = `${count} ${count === 1 ? 'canción' : 'canciones'}`;
            document.getElementById('fav-count').textContent = `${favCount} ${favCount === 1 ? 'canción' : 'canciones'}`;
            document.getElementById('hero-song-count').textContent = `${count} ${count === 1 ? 'canción' : 'canciones'}`;
            document.getElementById('hero-total-duration').textContent = totalMin > 0 ? `${totalMin} min aprox.` : '0 min';
        }

        function toggleFavorite(id) {
            const song = songs.find(s => s.id === id);
            if (!song) return;
            song.favorite = !song.favorite;
            updateStats();
            updatePlayerUI();
            renderSongs();
            showToast(song.favorite ? 'Agregada a Tus Me Gusta' : 'Eliminada de Tus Me Gusta');
        }

        function toggleCurrentFavorite() {
            if (currentIndex >= 0 && songs[currentIndex]) {
                toggleFavorite(songs[currentIndex].id);
            }
        }

        function removeSong(id) {
            const idx = songs.findIndex(s => s.id === id);
            if (idx === -1) return;

            URL.revokeObjectURL(songs[idx].url);
            songs.splice(idx, 1);

            if (idx === currentIndex) {
                audio.pause();
                audio.src = '';
                isPlaying = false;
                currentIndex = -1;
                document.getElementById('progress-bar').style.width = '0%';
                document.getElementById('time-current').textContent = '0:00';
                document.getElementById('time-total').textContent = '0:00';
            } else if (idx < currentIndex) {
                currentIndex--;
            }

            updatePlayerUI();
            updateStats();
            renderSongs();
        }

        function clearAllSongs() {
            songs.forEach(s => URL.revokeObjectURL(s.url));
            songs = [];
            playHistory = [];
            currentIndex = -1;
            isPlaying = false;
            audio.pause();
            audio.src = '';
            document.getElementById('progress-bar').style.width = '0%';
            document.getElementById('time-current').textContent = '0:00';
            document.getElementById('time-total').textContent = '0:00';
            updatePlayerUI();
            updateStats();
            renderSongs();
            showToast('Lista de reproducción limpiada');
        }

        function filterSongs(type) {
            currentFilter = type;
            const pillAll = document.getElementById('pill-all');
            const pillFav = document.getElementById('pill-fav');
            const titleEl = document.getElementById('playlist-title');

            if (type === 'all') {
                pillAll.className = 'px-3 py-1 rounded-full text-xs font-medium bg-white text-black transition cursor-pointer shrink-0';
                pillFav.className = 'px-3 py-1 rounded-full text-xs font-medium bg-spotify-highlight text-white hover:bg-neutral-700 transition cursor-pointer shrink-0';
                titleEl.textContent = 'Mis MP3 Locales';
            } else {
                pillFav.className = 'px-3 py-1 rounded-full text-xs font-medium bg-white text-black transition cursor-pointer shrink-0';
                pillAll.className = 'px-3 py-1 rounded-full text-xs font-medium bg-spotify-highlight text-white hover:bg-neutral-700 transition cursor-pointer shrink-0';
                titleEl.textContent = 'Tus Me Gusta';
            }
            renderSongs();
        }

        function handleSearch(val) {
            searchQuery = val;
            renderSongs();
        }

        function focusSearch() {
            document.getElementById('search-input').focus();
        }

        function formatTime(seconds) {
            if (isNaN(seconds) || !isFinite(seconds)) return '0:00';
            const mins = Math.floor(seconds / 60);
            const secs = Math.floor(seconds % 60);
            return `${mins}:${secs < 10 ? '0' : ''}${secs}`;
        }

        function escapeHtml(text) {
            const div = document.createElement('div');
            div.textContent = text;
            return div.innerHTML;
        }

        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const bgColor = type === 'error' ? 'bg-red-600 text-white' : 'bg-spotify-green text-black';
            toast.className = `${bgColor} font-semibold text-xs sm:text-sm px-4 py-2.5 rounded-full shadow-xl transition-all duration-300 transform translate-y-2 opacity-0`;
            toast.textContent = message;
            
            container.appendChild(toast);
            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            });

            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => toast.remove(), 300);
            }, 2600);
        }

        function setupKeyboardShortcuts() {
            document.addEventListener('keydown', (e) => {
                if (e.target.tagName === 'INPUT') return;
                if (e.code === 'Space') {
                    e.preventDefault();
                    togglePlayPause();
                } else if (e.code === 'ArrowRight') {
                    playNext();
                } else if (e.code === 'ArrowLeft') {
                    playPrevious();
                }
            });
        }
    </script>
</body>
</html>
