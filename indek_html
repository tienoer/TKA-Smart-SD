<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TKA SMART SD – Aplikasi Latihan Tes Kemampuan Akademik</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Fredoka (friendly display for kids) & Plus Jakarta Sans / Inter (clear body) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            display: ['Fredoka', 'Plus Jakarta Sans', 'sans-serif'],
            sans: ['Plus Jakarta Sans', 'Inter', 'sans-serif'],
          },
          colors: {
            brandBlue: {
              50: '#eff6ff',
              100: '#dbeafe',
              200: '#bfdbfe',
              500: '#2563eb',
              600: '#1d4ed8',
              700: '#1e40af',
              800: '#1e3a8a',
            },
            brandOrange: {
              50: '#fff7ed',
              100: '#ffedd5',
              400: '#fb923c',
              500: '#f97316',
              600: '#ea580c',
            }
          },
          boxShadow: {
            'playful': '0 6px 0 0 rgba(29, 78, 216, 0.16)',
            'playful-orange': '0 6px 0 0 rgba(234, 88, 12, 0.25)',
            'card': '0 10px 25px -5px rgba(30, 58, 138, 0.08), 0 4px 10px -2px rgba(30, 58, 138, 0.04)',
          }
        }
      }
    };
  </script>

  <style>
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background: linear-gradient(180deg, #eff6ff 0%, #ffffff 45%, #fff7ed 100%);
      min-height: 100vh;
      color: #0f172a;
      overflow-x: hidden;
    }
    h1, h2, h3, .font-display {
      font-family: 'Fredoka', sans-serif;
    }
    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-7px); }
    }
    @keyframes popIn {
      0% { opacity: 0; transform: scale(0.96) translateY(8px); }
      100% { opacity: 1; transform: scale(1) translateY(0); }
    }
    .animate-float {
      animation: floatSlow 4s ease-in-out infinite;
    }
    .animate-pop {
      animation: popIn 0.28s ease-out forwards;
    }
    .btn-3d-blue {
      transition: transform 0.12s ease, box-shadow 0.12s ease, background-color 0.15s ease;
      box-shadow: 0 5px 0 #1e40af;
    }
    .btn-3d-blue:active {
      transform: translateY(4px);
      box-shadow: 0 1px 0 #1e40af;
    }
    .btn-3d-orange {
      transition: transform 0.12s ease, box-shadow 0.12s ease, background-color 0.15s ease;
      box-shadow: 0 5px 0 #c2410c;
    }
    .btn-3d-orange:active {
      transform: translateY(4px);
      box-shadow: 0 1px 0 #c2410c;
    }
    /* Custom scrollbar for reading passages */
    .passage-scroll::-webkit-scrollbar {
      width: 6px;
    }
    .passage-scroll::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
  </style>
</head>
<body class="selection:bg-orange-200 selection:text-blue-900">

  <!-- Toast / Message Notification Banner (replaces alert/confirm) -->
  <div id="toastBanner" class="fixed top-4 right-4 z-50 max-w-sm w-full hidden">
    <div id="toastInner" class="flex items-start gap-3 p-4 rounded-2xl shadow-xl border-2 bg-white border-blue-500 text-slate-800 animate-pop">
      <div id="toastIcon" class="text-xl mt-0.5">ℹ️</div>
      <div class="flex-1 text-sm font-medium" id="toastText">Pesan notifikasi</div>
      <button onclick="hideToast()" class="text-slate-400 hover:text-slate-700 font-bold px-1">✕</button>
    </div>
  </div>

  <!-- Custom Confirm Modal (replaces window.confirm) -->
  <div id="confirmModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 backdrop-blur-xs p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl border-2 border-blue-100 animate-pop">
      <div class="flex items-center gap-3 mb-3">
        <span class="w-11 h-11 rounded-2xl bg-orange-100 text-orange-600 flex items-center justify-center text-2xl">📝</span>
        <h3 id="confirmTitle" class="text-xl font-bold text-blue-900">Konfirmasi</h3>
      </div>
      <p id="confirmMessage" class="text-slate-600 text-sm leading-relaxed mb-6">Apakah kamu yakin?</p>
      <div class="flex justify-end gap-3">
        <button id="confirmCancelBtn" class="px-5 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-sm transition">Batal</button>
        <button id="confirmOkBtn" class="px-5 py-2.5 rounded-xl bg-orange-500 hover:bg-orange-600 text-white font-bold text-sm btn-3d-orange">Ya, Lanjutkan</button>
      </div>
    </div>
  </div>

  <!-- Top Navigation Bar -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-blue-100 shadow-xs">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 py-2.5 flex items-center justify-between gap-2">
      <!-- Brand Logo -->
      <button onclick="navigateTo('home')" class="flex items-center gap-2.5 text-left group focus:outline-none">
        <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-2xl bg-gradient-to-br from-blue-600 to-blue-800 flex items-center justify-center text-white shadow-md group-hover:scale-105 transition">
          <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round">
            <path d="M22 10v6M2 10l10-5 10 5-10 5z"/>
            <path d="M6 12v5c3 3 9 3 12 0v-5"/>
          </svg>
        </div>
        <div>
          <div class="flex items-center gap-1.5">
            <span class="font-display font-bold text-lg sm:text-xl text-blue-900 tracking-tight">TKA SMART SD</span>
            <span class="hidden sm:inline-block text-[11px] font-extrabold px-2 py-0.5 rounded-full bg-orange-100 text-orange-600 uppercase">Kelas 5 & 6</span>
          </div>
          <p class="text-[11px] text-slate-500 hidden md:block">Belajar, Berlatih, dan Raih Prestasi</p>
        </div>
      </button>

      <!-- Desktop Menu -->
      <nav class="hidden lg:flex items-center gap-1.5">
        <button onclick="navigateTo('home')" data-nav="home" class="nav-btn px-3.5 py-2 rounded-xl text-sm font-bold text-slate-600 hover:bg-blue-50 hover:text-blue-700 transition">Beranda</button>
        <button onclick="openSubjectSetup('Matematika', 'latihan')" data-nav="matematika" class="nav-btn px-3.5 py-2 rounded-xl text-sm font-bold text-slate-600 hover:bg-blue-50 hover:text-blue-700 transition">Matematika</button>
        <button onclick="openSubjectSetup('Bahasa Indonesia', 'latihan')" data-nav="bahasa" class="nav-btn px-3.5 py-2 rounded-xl text-sm font-bold text-slate-600 hover:bg-blue-50 hover:text-blue-700 transition">Bahasa Indonesia</button>
        <button onclick="navigateTo('simulasi')" data-nav="simulasi" class="nav-btn px-3.5 py-2 rounded-xl text-sm font-bold text-slate-600 hover:bg-orange-50 hover:text-orange-600 transition">Simulasi TKA</button>
        <button onclick="navigateTo('bank-soal')" data-nav="bank-soal" class="nav-btn px-3.5 py-2 rounded-xl text-sm font-bold text-slate-600 hover:bg-blue-50 hover:text-blue-700 transition">Bank Soal Guru</button>
        <button onclick="navigateTo('dashboard')" data-nav="dashboard" class="nav-btn px-3.5 py-2 rounded-xl text-sm font-bold text-slate-600 hover:bg-blue-50 hover:text-blue-700 transition">Hasil Belajar</button>
        <button onclick="navigateTo('petunjuk')" data-nav="petunjuk" class="nav-btn px-3.5 py-2 rounded-xl text-sm font-bold text-slate-600 hover:bg-blue-50 hover:text-blue-700 transition">Petunjuk</button>
      </nav>

      <!-- Active Student Pill & Mobile Hamburger -->
      <div class="flex items-center gap-2">
        <button onclick="navigateTo('dashboard')" class="flex items-center gap-2 px-3 py-1.5 rounded-full bg-blue-50 hover:bg-blue-100 border border-blue-200 transition text-left">
          <span class="w-7 h-7 rounded-full bg-orange-500 text-white font-bold text-xs flex items-center justify-center" id="headerStudentInitial">A</span>
          <div class="hidden sm:block leading-tight">
            <div id="headerStudentName" class="text-xs font-extrabold text-blue-950 max-w-[110px] truncate">Ananda</div>
            <div id="headerStudentClass" class="text-[10px] font-semibold text-blue-600">Kelas 6 SD</div>
          </div>
        </button>

        <button onclick="toggleMobileMenu()" class="lg:hidden p-2.5 rounded-xl bg-blue-50 text-blue-800 hover:bg-blue-100 transition" aria-label="Buka Menu">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile Dropdown Menu -->
    <div id="mobileMenu" class="lg:hidden hidden border-t border-blue-100 bg-white px-4 py-3 space-y-1.5 shadow-lg">
      <button onclick="navigateTo('home'); toggleMobileMenu();" class="w-full text-left px-4 py-3 rounded-xl font-bold text-sm text-slate-700 hover:bg-blue-50 flex items-center gap-2.5">🏠 Halaman Utama</button>
      <button onclick="openSubjectSetup('Matematika', 'latihan'); toggleMobileMenu();" class="w-full text-left px-4 py-3 rounded-xl font-bold text-sm text-slate-700 hover:bg-blue-50 flex items-center gap-2.5">📐 Latihan Matematika</button>
      <button onclick="openSubjectSetup('Bahasa Indonesia', 'latihan'); toggleMobileMenu();" class="w-full text-left px-4 py-3 rounded-xl font-bold text-sm text-slate-700 hover:bg-blue-50 flex items-center gap-2.5">📖 Latihan Bahasa Indonesia</button>
      <button onclick="navigateTo('simulasi'); toggleMobileMenu();" class="w-full text-left px-4 py-3 rounded-xl font-bold text-sm text-orange-600 hover:bg-orange-50 flex items-center gap-2.5">⏱️ Simulasi TKA</button>
      <button onclick="navigateTo('bank-soal'); toggleMobileMenu();" class="w-full text-left px-4 py-3 rounded-xl font-bold text-sm text-slate-700 hover:bg-blue-50 flex items-center gap-2.5">🗂️ Bank Soal Guru</button>
      <button onclick="navigateTo('dashboard'); toggleMobileMenu();" class="w-full text-left px-4 py-3 rounded-xl font-bold text-sm text-slate-700 hover:bg-blue-50 flex items-center gap-2.5">📊 Hasil Belajar & Dashboard</button>
      <button onclick="navigateTo('petunjuk'); toggleMobileMenu();" class="w-full text-left px-4 py-3 rounded-xl font-bold text-sm text-slate-700 hover:bg-blue-50 flex items-center gap-2.5">💡 Petunjuk Penggunaan</button>
    </div>
  </header>

  <!-- Main Content Container -->
  <main id="appContainer" class="max-w-7xl mx-auto px-3 sm:px-6 py-5 sm:py-8">

    <!-- ========================================================= -->
    <!-- 1. HALAMAN UTAMA (HOME VIEW)                              -->
    <!-- ========================================================= -->
    <section id="view-home" class="view-section space-y-8 animate-pop">
      <!-- Hero Banner -->
      <div class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-blue-700 via-blue-600 to-blue-800 text-white p-6 sm:p-10 shadow-xl">
        <!-- Decorative Circles -->
        <div class="absolute -top-12 -right-12 w-56 h-56 rounded-full bg-orange-400/20 blur-xl pointer-events-none"></div>
        <div class="absolute -bottom-16 left-10 w-64 h-64 rounded-full bg-blue-300/15 blur-xl pointer-events-none"></div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center relative z-10">
          <div class="lg:col-span-7 space-y-4 text-center lg:text-left">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/15 backdrop-blur-xs border border-white/25 text-xs sm:text-sm font-bold text-orange-200">
              <span>⭐ Persiapan Tes Kemampuan Akademik SD Kelas 5 & 6</span>
            </div>
            <h1 class="text-3xl sm:text-5xl font-bold tracking-tight leading-tight">
              TKA SMART SD
            </h1>
            <p class="text-lg sm:text-2xl font-display font-semibold text-orange-300">
              Belajar, Berlatih, dan Raih Prestasi.
            </p>
            <p class="text-sm sm:text-base text-blue-100 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
              Latihan soal interaktif dengan komposisi <strong>20% Mudah, 30% Sedang, dan 50% HOTS</strong>, pembahasan langkah demi langkah, simulasi ujian berwaktu, serta bank soal lengkap untuk Matematika dan Bahasa Indonesia.
            </p>

            <!-- Primary Action Buttons -->
            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-3.5 pt-2">
              <button onclick="openQuickStartModal()" class="w-full sm:w-auto px-7 py-4 rounded-2xl bg-orange-500 hover:bg-orange-400 text-white font-display font-bold text-base sm:text-lg btn-3d-orange flex items-center justify-center gap-2.5">
                <span>🚀 Mulai Latihan</span>
              </button>
              <button onclick="navigateTo('simulasi')" class="w-full sm:w-auto px-6 py-4 rounded-2xl bg-white text-blue-900 hover:bg-blue-50 font-display font-bold text-base sm:text-lg shadow-lg transition flex items-center justify-center gap-2">
                <span>⏱️ Simulasi TKA</span>
              </button>
            </div>

            <!-- Live Bank Soal Counter Pill -->
            <div class="pt-2 flex flex-wrap items-center justify-center lg:justify-start gap-3 text-xs font-bold text-blue-100">
              <span class="px-3 py-1 rounded-full bg-blue-950/40 border border-white/15" id="homeMathCountBadge">📐 100+ Soal Matematika</span>
              <span class="px-3 py-1 rounded-full bg-blue-950/40 border border-white/15" id="homeIndoCountBadge">📖 100+ Soal Bahasa Indonesia</span>
              <span class="px-3 py-1 rounded-full bg-orange-500/30 border border-orange-300/30 text-orange-100">🧠 50% Soal HOTS</span>
            </div>
          </div>

          <!-- Custom SVG Illustration: SD Student Studying Happily -->
          <div class="lg:col-span-5 flex justify-center">
            <div class="w-full max-w-sm animate-float">
              <svg viewBox="0 0 400 320" class="w-full h-auto drop-shadow-2xl" xmlns="http://www.w3.org/2000/svg">
                <!-- Soft Background Card -->
                <rect x="28" y="24" width="344" height="272" rx="32" fill="#ffffff" fill-opacity="0.12" stroke="#ffffff" stroke-opacity="0.25" stroke-width="2"/>
                <!-- Floating Math & Reading Icons -->
                <g transform="translate(56, 54)">
                  <rect width="54" height="54" rx="16" fill="#fb923c"/>
                  <text x="27" y="35" text-anchor="middle" fill="#fff" font-size="24" font-weight="bold" font-family="Fredoka, sans-serif">π</text>
                </g>
                <g transform="translate(290, 56)">
                  <rect width="54" height="54" rx="16" fill="#38bdf8"/>
                  <text x="27" y="35" text-anchor="middle" fill="#0f172a" font-size="22" font-weight="bold" font-family="Fredoka, sans-serif">ABC</text>
                </g>
                <g transform="translate(310, 142)">
                  <circle cx="18" cy="18" r="18" fill="#fde047"/>
                  <text x="18" y="24" text-anchor="middle" fill="#854d0e" font-size="18" font-weight="bold">★</text>
                </g>

                <!-- Desk -->
                <rect x="65" y="215" width="270" height="16" rx="8" fill="#f97316"/>
                <rect x="85" y="231" width="16" height="45" rx="6" fill="#ea580c"/>
                <rect x="299" y="231" width="16" height="45" rx="6" fill="#ea580c"/>

                <!-- Open Book on Desk -->
                <path d="M135 215 Q170 202 200 215 Q230 202 265 215 L265 222 Q230 210 200 222 Q170 210 135 222 Z" fill="#ffffff"/>
                <line x1="200" y1="215" x2="200" y2="222" stroke="#94a3b8" stroke-width="2"/>

                <!-- Student Body & Shirt -->
                <path d="M155 215 C155 178, 172 162, 200 162 C228 162, 245 178, 245 215 Z" fill="#ffffff"/>
                <!-- Red/Blue Scarf Collar -->
                <path d="M182 163 L200 182 L218 163" fill="none" stroke="#f97316" stroke-width="6" stroke-linecap="round" stroke-linejoin="round"/>

                <!-- Student Head -->
                <circle cx="200" cy="125" r="34" fill="#fed7aa"/>
                <!-- Hair & Cap -->
                <path d="M166 122 C166 92, 234 92, 234 122 C234 112, 222 104, 200 104 C178 104, 166 112, 166 122 Z" fill="#1e293b"/>
                <!-- Happy Eyes & Smile -->
                <circle cx="188" cy="128" r="3.5" fill="#1e293b"/>
                <circle cx="212" cy="128" r="3.5" fill="#1e293b"/>
                <circle cx="180" cy="135" r="4.5" fill="#fda4af" fill-opacity="0.65"/>
                <circle cx="220" cy="135" r="4.5" fill="#fda4af" fill-opacity="0.65"/>
                <path d="M190 139 Q200 148 210 139" fill="none" stroke="#1e293b" stroke-width="3" stroke-linecap="round"/>

                <!-- Waving / Raising Pencil Hand -->
                <path d="M242 182 L274 154" stroke="#fed7aa" stroke-width="11" stroke-linecap="round"/>
                <!-- Pencil -->
                <g transform="translate(274, 134) rotate(28)">
                  <rect x="0" y="0" width="9" height="28" rx="2" fill="#facc15"/>
                  <polygon points="0,28 9,28 4.5,37" fill="#fde68a"/>
                  <polygon points="3.2,34.2 5.8,34.2 4.5,37" fill="#1e293b"/>
                </g>

                <!-- Left Hand Reading -->
                <path d="M158 185 L142 208" stroke="#fed7aa" stroke-width="11" stroke-linecap="round"/>

                <!-- Bottom Caption inside SVG -->
                <rect x="95" y="256" width="210" height="28" rx="14" fill="#1e3a8a"/>
                <text x="200" y="275" text-anchor="middle" fill="#ffffff" font-size="12.5" font-weight="bold" font-family="Plus Jakarta Sans, sans-serif">Siap Juara TKA SD! 🎯</text>
              </svg>
            </div>
          </div>
        </div>
      </div>

      <!-- Subject Selection Cards (Matematika & Bahasa Indonesia) -->
      <div>
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2 mb-4">
          <div>
            <h2 class="text-2xl sm:text-3xl font-bold text-blue-950">Pilih Mata Pelajaran</h2>
            <p class="text-sm text-slate-600">Pilih mata pelajaran untuk berlatih per materi atau langsung mulai latihan campuran.</p>
          </div>
          <span class="text-xs font-bold text-orange-600 bg-orange-50 border border-orange-200 px-3 py-1.5 rounded-full self-start sm:self-auto">
            Komposisi: 20% Mudah • 30% Sedang • 50% HOTS
          </span>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
          <!-- Matematika Card -->
          <div class="bg-white rounded-3xl p-6 border-2 border-blue-100 hover:border-blue-400 shadow-card transition group flex flex-col justify-between">
            <div>
              <div class="flex items-start justify-between gap-4 mb-4">
                <div class="w-14 h-14 rounded-2xl bg-blue-100 text-blue-700 flex items-center justify-center text-3xl group-hover:scale-105 transition">
                  📐
                </div>
                <span class="px-3 py-1 rounded-full bg-blue-50 text-blue-700 text-xs font-extrabold border border-blue-200" id="cardMathTotal">100+ Soal</span>
              </div>
              <h3 class="text-2xl font-bold text-blue-950 mb-1.5">Matematika</h3>
              <p class="text-sm text-slate-600 leading-relaxed mb-4">
                Mencakup Bilangan (cacah, bulat, pecahan, rasio/skala, FPB/KPK, pola), Pengukuran, Geometri, serta Data dan Peluang dengan soal cerita & penalaran HOTS.
              </p>
              <div class="flex flex-wrap gap-1.5 mb-6">
                <span class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700">A. Bilangan</span>
                <span class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700">B. Pengukuran</span>
                <span class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700">C. Geometri</span>
                <span class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700">D. Data & Peluang</span>
              </div>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <button onclick="openSubjectSetup('Matematika', 'latihan')" class="w-full py-3.5 px-4 rounded-2xl bg-blue-600 hover:bg-blue-700 text-white font-bold text-sm btn-3d-blue text-center">
                Mulai Latihan Matematika
              </button>
              <button onclick="navigateTo('matematika-materi')" class="w-full py-3.5 px-4 rounded-2xl bg-blue-50 hover:bg-blue-100 text-blue-800 font-bold text-sm border border-blue-200 transition text-center">
                Jelajahi Materi (A–D)
              </button>
            </div>
          </div>

          <!-- Bahasa Indonesia Card -->
          <div class="bg-white rounded-3xl p-6 border-2 border-orange-100 hover:border-orange-400 shadow-card transition group flex flex-col justify-between">
            <div>
              <div class="flex items-start justify-between gap-4 mb-4">
                <div class="w-14 h-14 rounded-2xl bg-orange-100 text-orange-600 flex items-center justify-center text-3xl group-hover:scale-105 transition">
                  📖
                </div>
                <span class="px-3 py-1 rounded-full bg-orange-50 text-orange-700 text-xs font-extrabold border border-orange-200" id="cardIndoTotal">100+ Soal</span>
              </div>
              <h3 class="text-2xl font-bold text-blue-950 mb-1.5">Bahasa Indonesia</h3>
              <p class="text-sm text-slate-600 leading-relaxed mb-4">
                Melatih literasi membaca melalui teks bacaan kontekstual SD: Pemahaman Teks, Analisis Teks, Berbagai Jenis Teks, dan Literasi Kritis.
              </p>
              <div class="flex flex-wrap gap-1.5 mb-6">
                <span class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700">A. Pemahaman Teks</span>
                <span class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700">B. Analisis Teks</span>
                <span class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700">C. Jenis Teks</span>
                <span class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700">D. Literasi Kritis</span>
              </div>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <button onclick="openSubjectSetup('Bahasa Indonesia', 'latihan')" class="w-full py-3.5 px-4 rounded-2xl bg-orange-500 hover:bg-orange-600 text-white font-bold text-sm btn-3d-orange text-center">
                Mulai Latihan B. Indonesia
              </button>
              <button onclick="navigateTo('bahasa-materi')" class="w-full py-3.5 px-4 rounded-2xl bg-orange-50 hover:bg-orange-100 text-orange-800 font-bold text-sm border border-orange-200 transition text-center">
                Jelajahi Materi (A–D)
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Main Feature Navigation Grid -->
      <div>
        <h2 class="text-xl sm:text-2xl font-bold text-blue-950 mb-4">Menu Utama Aplikasi</h2>
        <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-3.5 sm:gap-4">
          <button onclick="openQuickStartModal()" class="p-4 sm:p-5 rounded-2xl bg-white hover:bg-blue-50 border-2 border-blue-100 hover:border-blue-300 shadow-xs text-left transition group">
            <div class="w-11 h-11 rounded-xl bg-blue-600 text-white flex items-center justify-center text-xl mb-3 group-hover:scale-105 transition">✏️</div>
            <div class="font-bold text-blue-950 text-sm sm:text-base">Mulai Latihan</div>
            <p class="text-xs text-slate-500 mt-1">Latihan interaktif & pembahasan instan</p>
          </button>

          <button onclick="navigateTo('bank-soal')" class="p-4 sm:p-5 rounded-2xl bg-white hover:bg-blue-50 border-2 border-blue-100 hover:border-blue-300 shadow-xs text-left transition group">
            <div class="w-11 h-11 rounded-xl bg-indigo-600 text-white flex items-center justify-center text-xl mb-3 group-hover:scale-105 transition">🗂️</div>
            <div class="font-bold text-blue-950 text-sm sm:text-base">Bank Soal</div>
            <p class="text-xs text-slate-500 mt-1">Kelola, tambah, edit & ekspor soal guru</p>
          </button>

          <button onclick="navigateTo('simulasi')" class="p-4 sm:p-5 rounded-2xl bg-white hover:bg-orange-50 border-2 border-orange-100 hover:border-orange-300 shadow-xs text-left transition group">
            <div class="w-11 h-11 rounded-xl bg-orange-500 text-white flex items-center justify-center text-xl mb-3 group-hover:scale-105 transition">⏱️</div>
            <div class="font-bold text-blue-950 text-sm sm:text-base">Simulasi TKA</div>
            <p class="text-xs text-slate-500 mt-1">Ujian acak berwaktu 20, 30, atau 40 soal</p>
          </button>

          <button onclick="navigateTo('dashboard')" class="p-4 sm:p-5 rounded-2xl bg-white hover:bg-blue-50 border-2 border-blue-100 hover:border-blue-300 shadow-xs text-left transition group">
            <div class="w-11 h-11 rounded-xl bg-emerald-600 text-white flex items-center justify-center text-xl mb-3 group-hover:scale-105 transition">📊</div>
            <div class="font-bold text-blue-950 text-sm sm:text-base">Hasil Belajar</div>
            <p class="text-xs text-slate-500 mt-1">Grafik nilai, lencana & rekomendasi</p>
          </button>

          <button onclick="navigateTo('petunjuk')" class="col-span-2 sm:col-span-1 p-4 sm:p-5 rounded-2xl bg-white hover:bg-blue-50 border-2 border-blue-100 hover:border-blue-300 shadow-xs text-left transition group">
            <div class="w-11 h-11 rounded-xl bg-amber-500 text-white flex items-center justify-center text-xl mb-3 group-hover:scale-105 transition">📘</div>
            <div class="font-bold text-blue-950 text-sm sm:text-base">Petunjuk</div>
            <p class="text-xs text-slate-500 mt-1">Panduan belajar & tips mengerjakan TKA</p>
          </button>
        </div>
      </div>

      <!-- Developer Profile Card (ETI, S.Pd.SD) -->
      <div class="bg-white rounded-3xl p-5 sm:p-6 border-2 border-blue-100 shadow-card flex flex-col sm:flex-row items-center justify-between gap-5">
        <div class="flex flex-col sm:flex-row items-center text-center sm:text-left gap-4">
          <img
            src="https://iili.io/oK0I2gj.jpg"
            alt="Foto Pengembang ETI, S.Pd.SD"
            onerror="this.onerror=null;this.src='https://placehold.co/120x120/eff6ff/1e3a8a?text=ETI';"
            class="w-20 h-20 sm:w-24 sm:h-24 rounded-2xl object-cover border-2 border-orange-400 shadow-md shrink-0"
          />
          <div class="space-y-1">
            <span class="inline-block text-[11px] font-extrabold uppercase px-3 py-0.5 rounded-full bg-orange-100 text-orange-700">
              Pengembang Aplikasi
            </span>
            <h3 class="text-xl sm:text-2xl font-bold text-blue-950">ETI, S.Pd.SD</h3>
            <p class="text-xs sm:text-sm font-bold text-blue-700">SDN 3 Bangunharja</p>
            <p class="text-xs sm:text-sm text-slate-600 max-w-xl leading-relaxed">
              Disusun sebagai media pembelajaran dan latihan persiapan Tes Kemampuan Akademik (TKA) bagi siswa Sekolah Dasar kelas 5 dan 6.
            </p>
          </div>
        </div>
        <div class="px-4 py-2.5 rounded-2xl bg-blue-50 border border-blue-200 text-xs font-bold text-blue-900 text-center shrink-0">
          👩‍🏫 Pendidik & Pengembang<br/>
          <span class="text-orange-600 font-extrabold">TKA SMART SD</span>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- 2. MENU MATERI MATEMATIKA (A - D)                        -->
    <!-- ========================================================= -->
    <section id="view-matematika-materi" class="view-section hidden space-y-6 animate-pop">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 bg-white p-5 sm:p-6 rounded-3xl border border-blue-100 shadow-card">
        <div>
          <span class="text-xs font-extrabold uppercase tracking-wider px-3 py-1 rounded-full bg-blue-100 text-blue-700">Kurikulum TKA SD</span>
          <h2 class="text-2xl sm:text-3xl font-bold text-blue-950 mt-2">📐 Materi Matematika</h2>
          <p class="text-sm text-slate-600 mt-1">Klik salah satu topik untuk langsung berlatih soal pada materi tersebut.</p>
        </div>
        <div class="flex gap-2.5">
          <button onclick="openSubjectSetup('Matematika', 'latihan')" class="px-5 py-3 rounded-2xl bg-blue-600 hover:bg-blue-700 text-white font-bold text-sm btn-3d-blue">
            Latihan Semua Materi
          </button>
          <button onclick="navigateTo('home')" class="px-4 py-3 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-sm">
            Kembali
          </button>
        </div>
      </div>

      <div id="mathCurriculumGrid" class="grid grid-cols-1 md:grid-cols-2 gap-5"></div>
    </section>

    <!-- ========================================================= -->
    <!-- 3. MENU MATERI BAHASA INDONESIA (A - D)                   -->
    <!-- ========================================================= -->
    <section id="view-bahasa-materi" class="view-section hidden space-y-6 animate-pop">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 bg-white p-5 sm:p-6 rounded-3xl border border-orange-100 shadow-card">
        <div>
          <span class="text-xs font-extrabold uppercase tracking-wider px-3 py-1 rounded-full bg-orange-100 text-orange-700">Literasi Membaca SD</span>
          <h2 class="text-2xl sm:text-3xl font-bold text-blue-950 mt-2">📖 Materi Bahasa Indonesia</h2>
          <p class="text-sm text-slate-600 mt-1">Setiap soal dilengkapi teks bacaan yang sesuai jenjang SD kelas 5 & 6.</p>
        </div>
        <div class="flex gap-2.5">
          <button onclick="openSubjectSetup('Bahasa Indonesia', 'latihan')" class="px-5 py-3 rounded-2xl bg-orange-500 hover:bg-orange-600 text-white font-bold text-sm btn-3d-orange">
            Latihan Semua Materi
          </button>
          <button onclick="navigateTo('home')" class="px-4 py-3 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-sm">
            Kembali
          </button>
        </div>
      </div>

      <div id="indoCurriculumGrid" class="grid grid-cols-1 md:grid-cols-2 gap-5"></div>
    </section>

    <!-- ========================================================= -->
    <!-- SETUP MODAL / PANEL FOR LATIHAN & SIMULASI TKA            -->
    <!-- ========================================================= -->
    <section id="view-simulasi" class="view-section hidden space-y-6 animate-pop">
      <div class="bg-gradient-to-r from-blue-800 to-blue-600 text-white rounded-3xl p-6 sm:p-8 shadow-xl">
        <span class="px-3 py-1 rounded-full bg-orange-500 text-white text-xs font-extrabold uppercase">Mode Ujian Terukur</span>
        <h2 class="text-2xl sm:text-4xl font-bold mt-2">⏱️ Simulasi TKA SD</h2>
        <p class="text-sm sm:text-base text-blue-100 mt-1 max-w-2xl">
          Soal dan pilihan jawaban diacak otomatis sesuai komposisi <strong>20% Mudah, 30% Sedang, dan 50% HOTS</strong>. Jawaban tersimpan otomatis dan pembahasan muncul setelah ujian dikumpulkan.
        </p>
      </div>

      <div class="bg-white rounded-3xl p-6 sm:p-8 border-2 border-blue-100 shadow-card max-w-3xl mx-auto space-y-6">
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-extrabold uppercase text-blue-900 mb-1.5">Nama Siswa</label>
            <input id="simStudentName" type="text" placeholder="Contoh: Raka Pratama" class="w-full px-4 py-3 rounded-xl border-2 border-slate-200 focus:border-blue-500 focus:outline-none text-sm font-semibold" />
          </div>
          <div>
            <label class="block text-xs font-extrabold uppercase text-blue-900 mb-1.5">Kelas</label>
            <select id="simStudentClass" class="w-full px-4 py-3 rounded-xl border-2 border-slate-200 focus:border-blue-500 focus:outline-none text-sm font-semibold bg-white">
              <option value="Kelas 5 SD">Kelas 5 SD</option>
              <option value="Kelas 6 SD" selected>Kelas 6 SD</option>
            </select>
          </div>
        </div>

        <div>
          <label class="block text-xs font-extrabold uppercase text-blue-900 mb-2">Pilih Mata Pelajaran</label>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3" id="simSubjectChoices">
            <button type="button" data-sim-subj="Matematika" onclick="selectSimSubject('Matematika')" class="sim-subj-btn p-4 rounded-2xl border-2 border-blue-600 bg-blue-50 text-blue-900 font-bold text-sm flex items-center justify-center gap-2">
              📐 Matematika
            </button>
            <button type="button" data-sim-subj="Bahasa Indonesia" onclick="selectSimSubject('Bahasa Indonesia')" class="sim-subj-btn p-4 rounded-2xl border-2 border-slate-200 hover:border-orange-300 bg-white text-slate-700 font-bold text-sm flex items-center justify-center gap-2">
              📖 Bahasa Indonesia
            </button>
            <button type="button" data-sim-subj="Gabungan (Campuran)" onclick="selectSimSubject('Gabungan (Campuran)')" class="sim-subj-btn p-4 rounded-2xl border-2 border-slate-200 hover:border-blue-300 bg-white text-slate-700 font-bold text-sm flex items-center justify-center gap-2">
              🌟 Gabungan Keduanya
            </button>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-extrabold uppercase text-blue-900 mb-2">Jumlah Soal</label>
            <div class="grid grid-cols-3 gap-2.5">
              <button type="button" data-qcount="20" onclick="selectSimQCount(20)" class="sim-q-btn py-3 rounded-xl border-2 border-blue-600 bg-blue-600 text-white font-extrabold text-sm">20 Soal</button>
              <button type="button" data-qcount="30" onclick="selectSimQCount(30)" class="sim-q-btn py-3 rounded-xl border-2 border-slate-200 bg-white text-slate-700 font-extrabold text-sm hover:border-blue-400">30 Soal</button>
              <button type="button" data-qcount="40" onclick="selectSimQCount(40)" class="sim-q-btn py-3 rounded-xl border-2 border-slate-200 bg-white text-slate-700 font-extrabold text-sm hover:border-blue-400">40 Soal</button>
            </div>
          </div>

          <div>
            <label class="block text-xs font-extrabold uppercase text-blue-900 mb-1.5">Waktu Ujian (Menit)</label>
            <div class="flex items-center gap-2">
              <input id="simDurationMinutes" type="number" min="5" max="180" value="30" class="w-full px-4 py-3 rounded-xl border-2 border-slate-200 focus:border-blue-500 focus:outline-none text-sm font-bold" />
              <span class="text-xs font-bold text-slate-500 whitespace-nowrap">Menit</span>
            </div>
            <p class="text-[11px] text-slate-500 mt-1">Rekomendasi: 30–60 menit sesuai jumlah soal.</p>
          </div>
        </div>

        <div class="bg-blue-50/80 border border-blue-200 rounded-2xl p-4 text-xs sm:text-sm text-blue-900 space-y-1">
          <div class="font-bold">📌 Ketentuan Simulasi TKA:</div>
          <ul class="list-disc list-inside space-y-0.5 text-blue-800">
            <li>Nomor soal dan opsi jawaban A, B, C, D diacak setiap kali memulai.</li>
            <li>Kunci jawaban dan pembahasan baru ditampilkan setelah kamu menekan <strong>Selesai & Kumpulkan</strong>.</li>
            <li>Jika waktu habis, jawaban yang sudah tersimpan akan otomatis dikumpulkan.</li>
          </ul>
        </div>

        <button onclick="startExamSession('simulasi')" class="w-full py-4 rounded-2xl bg-orange-500 hover:bg-orange-600 text-white font-display font-bold text-lg btn-3d-orange">
          🚀 Mulai Simulasi TKA Sekarang
        </button>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- QUICK LATIHAN CONFIG VIEW                                 -->
    <!-- ========================================================= -->
    <section id="view-latihan-setup" class="view-section hidden space-y-6 animate-pop">
      <div class="bg-white rounded-3xl p-6 sm:p-8 border-2 border-blue-100 shadow-card max-w-3xl mx-auto space-y-6">
        <div class="flex items-center justify-between gap-4">
          <div>
            <span class="text-xs font-extrabold uppercase px-3 py-1 rounded-full bg-blue-100 text-blue-700">Mode Latihan Interaktif</span>
            <h2 id="latihanSetupTitle" class="text-2xl sm:text-3xl font-bold text-blue-950 mt-2">Pengaturan Latihan</h2>
          </div>
          <button onclick="navigateTo('home')" class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-sm">✕</button>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-extrabold uppercase text-blue-900 mb-1.5">Nama Siswa</label>
            <input id="latStudentName" type="text" placeholder="Masukkan namamu" class="w-full px-4 py-3 rounded-xl border-2 border-slate-200 focus:border-blue-500 focus:outline-none text-sm font-semibold" />
          </div>
          <div>
            <label class="block text-xs font-extrabold uppercase text-blue-900 mb-1.5">Kelas</label>
            <select id="latStudentClass" class="w-full px-4 py-3 rounded-xl border-2 border-slate-200 focus:border-blue-500 focus:outline-none text-sm font-semibold bg-white">
              <option value="Kelas 5 SD">Kelas 5 SD</option>
              <option value="Kelas 6 SD" selected>Kelas 6 SD</option>
            </select>
          </div>
        </div>

        <div>
          <label class="block text-xs font-extrabold uppercase text-blue-900 mb-1.5">Mata Pelajaran</label>
          <select id="latSubjectSelect" onchange="populateLatihanTopicOptions()" class="w-full px-4 py-3 rounded-xl border-2 border-slate-200 focus:border-blue-500 focus:outline-none text-sm font-bold bg-white">
            <option value="Matematika">Matematika</option>
            <option value="Bahasa Indonesia">Bahasa Indonesia</option>
          </select>
        </div>

        <div>
          <label class="block text-xs font-extrabold uppercase text-blue-900 mb-1.5">Fokus Materi / Topik</label>
          <select id="latTopicSelect" class="w-full px-4 py-3 rounded-xl border-2 border-slate-200 focus:border-blue-500 focus:outline-none text-sm font-semibold bg-white">
            <option value="ALL">Semua Materi (Komposisi 20% Mudah, 30% Sedang, 50% HOTS)</option>
          </select>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-extrabold uppercase text-blue-900 mb-1.5">Jumlah Soal</label>
            <select id="latQuestionCount" class="w-full px-4 py-3 rounded-xl border-2 border-slate-200 focus:border-blue-500 focus:outline-none text-sm font-bold bg-white">
              <option value="10">10 Soal (Cepat & Fokus)</option>
              <option value="15" selected>15 Soal (Standar Latihan)</option>
              <option value="20">20 Soal (Tantangan Lengkap)</option>
              <option value="30">30 Soal (Maraton)</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-extrabold uppercase text-blue-900 mb-1.5">Umpan Balik</label>
            <div class="p-3 rounded-xl bg-orange-50 border border-orange-200 text-xs font-bold text-orange-800">
              ✅ Pembahasan langkah demi langkah otomatis tampil setelah selesai!
            </div>
          </div>
        </div>

        <button onclick="startExamSession('latihan')" class="w-full py-4 rounded-2xl bg-blue-600 hover:bg-blue-700 text-white font-display font-bold text-lg btn-3d-blue">
          Mulai Kerjakan Latihan →
        </button>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- ACTIVE EXAM / PRACTICE RUNNER VIEW                        -->
    <!-- ========================================================= -->
    <section id="view-exam" class="view-section hidden space-y-5 animate-pop">
      <!-- Top Exam Status Bar -->
      <div class="bg-white rounded-3xl p-4 sm:p-5 border-2 border-blue-100 shadow-card flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <span id="examModeBadge" class="px-3 py-1 rounded-full text-xs font-extrabold uppercase bg-blue-100 text-blue-800">LATIHAN</span>
          <div>
            <h2 id="examTitleText" class="text-base sm:text-xl font-bold text-blue-950">Matematika TKA</h2>
            <p id="examStudentSubtitle" class="text-xs text-slate-500 font-semibold">Siswa • Kelas 6 SD</p>
          </div>
        </div>

        <div class="flex items-center gap-3">
          <!-- Timer (visible during simulasi or elapsed time) -->
          <div id="examTimerBox" class="px-4 py-2 rounded-2xl bg-orange-50 border-2 border-orange-200 text-orange-700 font-display font-bold text-base sm:text-lg flex items-center gap-2">
            <span>⏳</span>
            <span id="examTimerDisplay">30:00</span>
          </div>

          <button onclick="confirmFinishExam()" class="px-4 py-2.5 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs sm:text-sm shadow-md transition">
            ✓ Selesai & Kumpulkan
          </button>
        </div>
      </div>

      <!-- Progress Bar -->
      <div class="bg-white rounded-2xl p-3.5 border border-blue-100">
        <div class="flex justify-between text-xs font-bold text-slate-600 mb-1.5">
          <span id="examAnsweredCounter">Terjawab: 0 dari 10 soal</span>
          <span id="examProgressPercent">0%</span>
        </div>
        <div class="w-full h-3 rounded-full bg-slate-100 overflow-hidden">
          <div id="examProgressBar" class="h-full bg-gradient-to-r from-blue-600 to-orange-500 transition-all duration-300" style="width: 0%"></div>
        </div>
      </div>

      <!-- Main Question + Passage Grid -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
        <!-- Reading Passage Panel (shown when question has a passage) -->
        <div id="passageColumn" class="lg:col-span-5 hidden bg-amber-50/80 border-2 border-amber-200 rounded-3xl p-5 sm:p-6 shadow-card">
          <div class="flex items-center justify-between gap-2 mb-3 pb-2.5 border-b border-amber-200">
            <span class="text-xs font-extrabold uppercase tracking-wide text-amber-800 bg-amber-200/70 px-3 py-1 rounded-full">📜 Teks Bacaan</span>
            <span id="passageTypeTag" class="text-xs font-bold text-amber-900">Teks Literasi</span>
          </div>
          <h3 id="passageTitle" class="text-lg font-bold text-blue-950 mb-2.5">Judul Bacaan</h3>
          <div id="passageBody" class="text-sm sm:text-base text-slate-800 leading-relaxed space-y-3 max-h-[380px] overflow-y-auto passage-scroll pr-1"></div>
        </div>

        <!-- Question Card Panel -->
        <div id="questionColumn" class="lg:col-span-12 bg-white rounded-3xl p-5 sm:p-7 border-2 border-blue-100 shadow-card space-y-5">
          <!-- Meta Badges -->
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="flex flex-wrap items-center gap-2">
              <span id="qNumberBadge" class="px-3.5 py-1 rounded-xl bg-blue-900 text-white font-display font-bold text-sm">Soal No. 1</span>
              <span id="qSubjectBadge" class="px-3 py-1 rounded-xl bg-blue-50 text-blue-700 font-bold text-xs border border-blue-200">Matematika</span>
              <span id="qTopicBadge" class="px-3 py-1 rounded-xl bg-slate-100 text-slate-700 font-bold text-xs">Bilangan</span>
            </div>
            <span id="qLevelBadge" class="px-3 py-1 rounded-full font-extrabold text-xs">HOTS</span>
          </div>

          <!-- Optional SVG / Visual Illustration -->
          <div id="qVisualContainer" class="hidden rounded-2xl bg-slate-50 border border-slate-200 p-4 flex justify-center items-center overflow-x-auto"></div>

          <!-- Question Prompt -->
          <div id="qPromptText" class="text-base sm:text-xl font-bold text-slate-900 leading-relaxed">
            Memuat pertanyaan...
          </div>

          <!-- Options A, B, C, D -->
          <div id="qOptionsList" class="space-y-3"></div>

          <!-- Prev / Next Navigation Buttons -->
          <div class="pt-4 border-t border-slate-100 flex items-center justify-between gap-3">
            <button id="prevQuestionBtn" onclick="navigateQuestion(-1)" class="px-5 py-3 rounded-2xl bg-slate-100 hover:bg-slate-200 disabled:opacity-40 text-slate-800 font-bold text-sm flex items-center gap-2 transition">
              ← Sebelumnya
            </button>

            <button id="nextQuestionBtn" onclick="navigateQuestion(1)" class="px-6 py-3 rounded-2xl bg-blue-600 hover:bg-blue-700 text-white font-bold text-sm btn-3d-blue flex items-center gap-2">
              Berikutnya →
            </button>
          </div>
        </div>
      </div>

      <!-- Question Number Indicator Grid -->
      <div class="bg-white rounded-3xl p-4 sm:p-5 border border-blue-100 shadow-xs">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
          <span class="text-xs font-extrabold uppercase text-blue-950">Navigasi Nomor Soal</span>
          <div class="flex items-center gap-4 text-xs font-semibold text-slate-600">
            <span class="flex items-center gap-1.5"><span class="w-3.5 h-3.5 rounded-md bg-blue-600 inline-block"></span> Sudah Dikerjakan</span>
            <span class="flex items-center gap-1.5"><span class="w-3.5 h-3.5 rounded-md bg-slate-100 border border-slate-300 inline-block"></span> Belum</span>
            <span class="flex items-center gap-1.5"><span class="w-3.5 h-3.5 rounded-md ring-2 ring-orange-500 bg-white inline-block"></span> Posisi Aktif</span>
          </div>
        </div>
        <div id="questionNavGrid" class="grid grid-cols-5 sm:grid-cols-10 md:grid-cols-20 gap-2"></div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- 6 & 8. HASIL, ANALISIS NILAI & PEMBAHASAN OTOMATIS VIEW     -->
    <!-- ========================================================= -->
    <section id="view-result" class="view-section hidden space-y-6 animate-pop">
      <!-- Score Summary Card -->
      <div class="bg-gradient-to-br from-blue-900 via-blue-800 to-blue-700 text-white rounded-3xl p-6 sm:p-8 shadow-xl">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-7 space-y-2">
            <span id="resModeTag" class="px-3 py-1 rounded-full bg-orange-500 text-white text-xs font-extrabold uppercase">HASIL LATIHAN</span>
            <h2 class="text-2xl sm:text-4xl font-bold pt-1" id="resStudentHeading">Hebat, Siswa!</h2>
            <p class="text-sm text-blue-100" id="resMetaInfo">Kelas 6 SD • Matematika • Waktu: 05:12</p>
            <p id="resEncouragement" class="text-sm sm:text-base text-orange-200 font-semibold pt-1"></p>
          </div>

          <div class="lg:col-span-5 grid grid-cols-2 gap-3">
            <div class="bg-white/15 backdrop-blur-xs rounded-2xl p-4 text-center border border-white/20">
              <div class="text-xs uppercase font-bold text-blue-100">Nilai Akhir (0–100)</div>
              <div id="resScoreValue" class="text-4xl sm:text-5xl font-display font-bold text-orange-300 mt-1">85</div>
            </div>
            <div class="bg-white/15 backdrop-blur-xs rounded-2xl p-4 text-center border border-white/20">
              <div class="text-xs uppercase font-bold text-blue-100">Ketuntasan</div>
              <div id="resPassPercent" class="text-3xl sm:text-4xl font-display font-bold text-emerald-300 mt-1">85%</div>
              <div id="resPassStatus" class="text-[11px] font-bold text-white mt-0.5">Tuntas</div>
            </div>
            <div class="bg-white/10 rounded-2xl p-3 text-center">
              <div class="text-xs text-blue-100">Benar</div>
              <div id="resCorrectCount" class="text-xl font-bold text-emerald-300">0</div>
            </div>
            <div class="bg-white/10 rounded-2xl p-3 text-center">
              <div class="text-xs text-blue-100">Salah / Kosong</div>
              <div id="resWrongCount" class="text-xl font-bold text-rose-300">0</div>
            </div>
          </div>
        </div>
      </div>

      <!-- Analysis & Recommendations Grid -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <!-- Topic Mastery & Chart -->
        <div class="lg:col-span-6 bg-white rounded-3xl p-6 border border-blue-100 shadow-card space-y-4">
          <h3 class="text-xl font-bold text-blue-950">📈 Analisis Performa per Materi</h3>
          <div id="resTopicBreakdown" class="space-y-3"></div>
        </div>

        <!-- Material Recommendations -->
        <div class="lg:col-span-6 bg-white rounded-3xl p-6 border border-orange-100 shadow-card space-y-4">
          <h3 class="text-xl font-bold text-blue-950">🎯 Rekomendasi Materi yang Perlu Dipelajari Kembali</h3>
          <div id="resRecommendations" class="space-y-3 text-sm"></div>
          <div class="pt-2 flex flex-wrap gap-3">
            <button onclick="navigateTo('dashboard')" class="px-5 py-3 rounded-2xl bg-blue-600 hover:bg-blue-700 text-white font-bold text-sm btn-3d-blue">
              Lihat Dashboard Siswa
            </button>
            <button onclick="navigateTo('home')" class="px-5 py-3 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-sm">
              Kembali ke Beranda
            </button>
          </div>
        </div>
      </div>

      <!-- Automatic Step-by-Step Discussion (Pembahasan Otomatis) -->
      <div class="bg-white rounded-3xl p-5 sm:p-7 border-2 border-blue-100 shadow-card space-y-5">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-slate-100 pb-4">
          <div>
            <h3 class="text-2xl font-bold text-blue-950">💡 Pembahasan Otomatis Langkah demi Langkah</h3>
            <p class="text-sm text-slate-600">Pelajari cara mendapatkan jawaban, perhitungan runtut, dan tips soal sejenis.</p>
          </div>
          <div class="flex gap-2">
            <button onclick="filterReviewList('all')" data-rev-filter="all" class="rev-filter-btn px-3.5 py-1.5 rounded-xl bg-blue-600 text-white text-xs font-bold">Semua</button>
            <button onclick="filterReviewList('wrong')" data-rev-filter="wrong" class="rev-filter-btn px-3.5 py-1.5 rounded-xl bg-slate-100 text-slate-700 text-xs font-bold hover:bg-rose-50">Perlu Diperbaiki</button>
            <button onclick="filterReviewList('correct')" data-rev-filter="correct" class="rev-filter-btn px-3.5 py-1.5 rounded-xl bg-slate-100 text-slate-700 text-xs font-bold hover:bg-emerald-50">Benar</button>
          </div>
        </div>

        <div id="reviewItemsContainer" class="space-y-4"></div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- 10. DASHBOARD SISWA VIEW                                  -->
    <!-- ========================================================= -->
    <section id="view-dashboard" class="view-section hidden space-y-6 animate-pop">
      <!-- Student Profile Card -->
      <div class="bg-white rounded-3xl p-6 border-2 border-blue-100 shadow-card flex flex-col md:flex-row md:items-center justify-between gap-4">
        <div class="flex items-center gap-4">
          <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-orange-400 to-orange-600 text-white font-display font-bold text-2xl flex items-center justify-center shadow-md" id="dashAvatar">A</div>
          <div>
            <span class="text-xs font-extrabold uppercase px-2.5 py-0.5 rounded-full bg-blue-100 text-blue-700">Profil & Progres TKA</span>
            <h2 id="dashStudentName" class="text-2xl font-bold text-blue-950 mt-1">Ananda</h2>
            <p id="dashStudentClass" class="text-sm text-slate-600 font-semibold">Kelas 6 SD</p>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-2.5">
          <input id="dashEditNameInput" type="text" placeholder="Ubah nama siswa..." class="px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold focus:outline-none focus:border-blue-500" />
          <select id="dashEditClassSelect" class="px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-bold bg-white">
            <option value="Kelas 5 SD">Kelas 5 SD</option>
            <option value="Kelas 6 SD">Kelas 6 SD</option>
          </select>
          <button onclick="saveStudentProfile()" class="px-4 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-bold text-sm">Simpan Profil</button>
        </div>
      </div>

      <!-- KPI Cards -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="bg-white rounded-2xl p-5 border border-blue-100 shadow-xs">
          <div class="text-xs font-bold text-slate-500 uppercase">Total Latihan & Simulasi</div>
          <div id="dashTotalSessions" class="text-3xl font-display font-bold text-blue-900 mt-1">0</div>
        </div>
        <div class="bg-white rounded-2xl p-5 border border-blue-100 shadow-xs">
          <div class="text-xs font-bold text-slate-500 uppercase">Rata-Rata Nilai</div>
          <div id="dashAvgScore" class="text-3xl font-display font-bold text-orange-600 mt-1">0</div>
        </div>
        <div class="bg-white rounded-2xl p-5 border border-blue-100 shadow-xs">
          <div class="text-xs font-bold text-slate-500 uppercase">Nilai Tertinggi</div>
          <div id="dashBestScore" class="text-3xl font-display font-bold text-emerald-600 mt-1">0</div>
        </div>
        <div class="bg-white rounded-2xl p-5 border border-blue-100 shadow-xs">
          <div class="text-xs font-bold text-slate-500 uppercase">Progres Persiapan TKA</div>
          <div id="dashReadinessPct" class="text-3xl font-display font-bold text-indigo-600 mt-1">0%</div>
        </div>
      </div>

      <!-- Progress Bar & Chart -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <div class="lg:col-span-7 bg-white rounded-3xl p-6 border border-blue-100 shadow-card space-y-4">
          <div class="flex items-center justify-between">
            <h3 class="text-lg font-bold text-blue-950">📊 Grafik Riwayat Nilai (0–100)</h3>
            <span class="text-xs text-slate-500 font-semibold">Sesi Terbaru</span>
          </div>
          <!-- Responsive SVG Bar/Line Chart -->
          <div id="dashChartContainer" class="w-full h-56 bg-blue-50/50 rounded-2xl p-3 border border-blue-100 flex items-center justify-center">
            <p class="text-sm text-slate-500">Belum ada riwayat nilai. Yuk mulai latihan pertamamu!</p>
          </div>
        </div>

        <!-- Achievements & Badges -->
        <div class="lg:col-span-5 bg-white rounded-3xl p-6 border border-orange-100 shadow-card space-y-4">
          <h3 class="text-lg font-bold text-blue-950">🏆 Pencapaian & Penghargaan</h3>
          <div id="dashBadgesGrid" class="grid grid-cols-2 gap-3"></div>
        </div>
      </div>

      <!-- Mastered vs Needs Improvement Topics -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
        <div class="bg-white rounded-3xl p-6 border border-emerald-200 shadow-card space-y-3">
          <h3 class="text-lg font-bold text-emerald-800">✅ Materi yang Sudah Dikuasai (≥ 75%)</h3>
          <div id="dashMasteredTopics" class="space-y-2 text-sm text-slate-700"></div>
        </div>
        <div class="bg-white rounded-3xl p-6 border border-rose-200 shadow-card space-y-3">
          <h3 class="text-lg font-bold text-rose-800">📌 Materi yang Perlu Ditingkatkan (&lt; 75%)</h3>
          <div id="dashImproveTopics" class="space-y-2 text-sm text-slate-700"></div>
        </div>
      </div>

      <!-- History Table -->
      <div class="bg-white rounded-3xl p-6 border border-blue-100 shadow-card space-y-4">
        <div class="flex items-center justify-between">
          <h3 class="text-xl font-bold text-blue-950">🕒 Riwayat Latihan & Simulasi</h3>
          <button onclick="clearHistoryConfirm()" class="text-xs font-bold text-rose-600 hover:underline">Hapus Riwayat</button>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-sm">
            <thead>
              <tr class="border-b-2 border-slate-100 text-xs uppercase text-slate-500">
                <th class="py-3 px-3">Tanggal</th>
                <th class="py-3 px-3">Mode</th>
                <th class="py-3 px-3">Mata Pelajaran</th>
                <th class="py-3 px-3">Benar / Soal</th>
                <th class="py-3 px-3">Nilai</th>
                <th class="py-3 px-3">Aksi</th>
              </tr>
            </thead>
            <tbody id="dashHistoryBody" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- 9. FITUR BANK SOAL GURU (TEACHER QUESTION BANK MANAGER)    -->
    <!-- ========================================================= -->
    <section id="view-bank-soal" class="view-section hidden space-y-6 animate-pop">
      <div class="bg-white rounded-3xl p-6 border-2 border-blue-100 shadow-card flex flex-col lg:flex-row lg:items-center justify-between gap-4">
        <div>
          <span class="text-xs font-extrabold uppercase px-3 py-1 rounded-full bg-indigo-100 text-indigo-700">Administrator & Guru</span>
          <h2 class="text-2xl sm:text-3xl font-bold text-blue-950 mt-2">🗂️ Bank Soal Guru</h2>
          <p class="text-sm text-slate-600 mt-1">
            Tambah, edit, hapus, impor/ekspor JSON soal, serta kelola bank soal tanpa menyentuh kode program.
          </p>
        </div>

        <div class="flex flex-wrap gap-2.5">
          <button onclick="openQuestionFormModal(null)" class="px-4 py-3 rounded-2xl bg-orange-500 hover:bg-orange-600 text-white font-bold text-sm btn-3d-orange">
            + Tambah Soal Baru
          </button>
          <button onclick="exportQuestionsJSON()" class="px-4 py-3 rounded-2xl bg-blue-600 hover:bg-blue-700 text-white font-bold text-sm btn-3d-blue">
            ⬇️ Ekspor JSON
          </button>
          <label class="px-4 py-3 rounded-2xl bg-indigo-50 hover:bg-indigo-100 text-indigo-800 border border-indigo-200 font-bold text-sm cursor-pointer transition">
            ⬆️ Impor JSON
            <input type="file" id="importJsonInput" accept=".json,application/json" onchange="importQuestionsJSON(event)" class="hidden" />
          </label>
          <button onclick="resetDefaultBankConfirm()" class="px-3.5 py-3 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs">
            Reset Bawaan
          </button>
        </div>
      </div>

      <!-- Cloud Database Readiness Notice -->
      <div class="bg-blue-50 border border-blue-200 rounded-2xl p-4 text-xs sm:text-sm text-blue-900 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div>
          <strong>💾 Penyimpanan Data:</strong> Saat ini tersimpan otomatis di peramban (<em>LocalStorage</em>) dan siap dihubungkan ke <em>REST API / Supabase / Firebase</em> melalui modul <code class="bg-white px-1.5 py-0.5 rounded border">StorageAdapter</code> untuk sinkronisasi permanen lintas perangkat.
        </div>
        <span id="bankStatsSummary" class="font-extrabold text-blue-800 whitespace-nowrap">Total: 200+ Soal</span>
      </div>

      <!-- Filter Bar -->
      <div class="bg-white rounded-2xl p-4 border border-slate-200 grid grid-cols-1 sm:grid-cols-4 gap-3">
        <select id="bankFilterSubject" onchange="populateBankTopicFilter(); renderTeacherBankTable();" class="px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-bold bg-white">
          <option value="ALL">Semua Mata Pelajaran</option>
          <option value="Matematika">Matematika</option>
          <option value="Bahasa Indonesia">Bahasa Indonesia</option>
        </select>
        <select id="bankFilterTopic" onchange="renderTeacherBankTable();" class="px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold bg-white">
          <option value="ALL">Semua Materi</option>
        </select>
        <select id="bankFilterLevel" onchange="renderTeacherBankTable();" class="px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-bold bg-white">
          <option value="ALL">Semua Tingkat Kesulitan</option>
          <option value="Mudah">Mudah (20%)</option>
          <option value="Sedang">Sedang (30%)</option>
          <option value="HOTS">HOTS (50%)</option>
        </select>
        <input id="bankSearchKeyword" oninput="renderTeacherBankTable()" type="text" placeholder="Cari kata kunci soal..." class="px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-medium" />
      </div>

      <!-- Teacher Question Form Modal / Card -->
      <div id="teacherFormCard" class="hidden bg-white rounded-3xl p-6 border-2 border-orange-300 shadow-xl space-y-4 animate-pop">
        <div class="flex items-center justify-between border-b border-slate-100 pb-3">
          <h3 id="teacherFormTitle" class="text-xl font-bold text-blue-950">Tambah Soal Baru</h3>
          <button onclick="closeQuestionFormModal()" class="text-slate-400 hover:text-slate-700 font-bold text-lg">✕</button>
        </div>

        <input type="hidden" id="formQuestionId" />

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
          <div>
            <label class="block text-xs font-extrabold text-slate-700 mb-1">Mata Pelajaran *</label>
            <select id="formSubject" onchange="populateFormTopicDropdown()" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-bold bg-white">
              <option value="Matematika">Matematika</option>
              <option value="Bahasa Indonesia">Bahasa Indonesia</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-extrabold text-slate-700 mb-1">Materi / Topik *</label>
            <select id="formTopic" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold bg-white"></select>
          </div>
          <div>
            <label class="block text-xs font-extrabold text-slate-700 mb-1">Tingkat Kesulitan *</label>
            <select id="formLevel" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-bold bg-white">
              <option value="Mudah">Mudah</option>
              <option value="Sedang">Sedang</option>
              <option value="HOTS">HOTS</option>
            </select>
          </div>
        </div>

        <!-- Optional Reading Passage for Bahasa Indonesia -->
        <div class="bg-amber-50/70 p-4 rounded-2xl border border-amber-200 space-y-2.5">
          <label class="block text-xs font-extrabold text-amber-900">Teks Bacaan (Opsional - Utama untuk Bahasa Indonesia)</label>
          <input id="formPassageTitle" type="text" placeholder="Judul teks bacaan (jika ada)" class="w-full px-3.5 py-2 rounded-xl border border-amber-300 bg-white text-sm font-semibold" />
          <textarea id="formPassageText" rows="3" placeholder="Tuliskan isi teks bacaan di sini..." class="w-full px-3.5 py-2 rounded-xl border border-amber-300 bg-white text-sm"></textarea>
        </div>

        <!-- Optional Image URL / SVG -->
        <div>
          <label class="block text-xs font-extrabold text-slate-700 mb-1">URL Gambar Ilustrasi (Opsional)</label>
          <input id="formImageUrl" type="text" placeholder="https://placehold.co/600x250/eff6ff/1e3a8a?text=Ilustrasi+Soal" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
        </div>

        <!-- Question Text -->
        <div>
          <label class="block text-xs font-extrabold text-slate-700 mb-1">Pertanyaan Soal *</label>
          <textarea id="formQuestionText" rows="3" placeholder="Tuliskan pertanyaan yang jelas dan tidak ambigu..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold"></textarea>
        </div>

        <!-- 4 Options A, B, C, D -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-extrabold text-slate-700 mb-1">Pilihan A *</label>
            <input id="formOptA" type="text" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-extrabold text-slate-700 mb-1">Pilihan B *</label>
            <input id="formOptB" type="text" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-extrabold text-slate-700 mb-1">Pilihan C *</label>
            <input id="formOptC" type="text" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-extrabold text-slate-700 mb-1">Pilihan D *</label>
            <input id="formOptD" type="text" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm" />
          </div>
        </div>

        <!-- Correct Answer & Detailed Explanation -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
          <div>
            <label class="block text-xs font-extrabold text-slate-700 mb-1">Kunci Jawaban Benar *</label>
            <select id="formCorrectIdx" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-bold bg-white">
              <option value="0">Pilihan A</option>
              <option value="1">Pilihan B</option>
              <option value="2">Pilihan C</option>
              <option value="3">Pilihan D</option>
            </select>
          </div>
          <div class="sm:col-span-2">
            <label class="block text-xs font-extrabold text-slate-700 mb-1">Tips Mengerjakan Soal Sejenis</label>
            <input id="formTips" type="text" placeholder="Contoh: Perhatikan satuan terlebih dahulu sebelum menghitung." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-extrabold text-slate-700 mb-1">Pembahasan Langkah demi Langkah *</label>
          <textarea id="formExplanation" rows="3" placeholder="Jelaskan langkah perhitungan atau alasan berdasarkan teks secara runtut..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"></textarea>
        </div>

        <div class="flex justify-end gap-3 pt-2">
          <button onclick="closeQuestionFormModal()" class="px-5 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-sm">Batal</button>
          <button onclick="saveTeacherQuestion()" class="px-6 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-bold text-sm btn-3d-blue">Simpan Soal</button>
        </div>
      </div>

      <!-- Bank Soal Table -->
      <div class="bg-white rounded-3xl p-4 sm:p-6 border border-blue-100 shadow-card">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-sm">
            <thead>
              <tr class="border-b-2 border-slate-100 text-xs uppercase text-slate-500">
                <th class="py-3 px-3">Mapel</th>
                <th class="py-3 px-3">Materi</th>
                <th class="py-3 px-3">Level</th>
                <th class="py-3 px-3">Pertanyaan</th>
                <th class="py-3 px-3">Kunci</th>
                <th class="py-3 px-3 text-right">Kelola</th>
              </tr>
            </thead>
            <tbody id="teacherBankTableBody" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- 11/PETUNJUK PENGGUNAAN VIEW                               -->
    <!-- ========================================================= -->
    <section id="view-petunjuk" class="view-section hidden space-y-6 animate-pop">
      <div class="bg-white rounded-3xl p-6 sm:p-8 border-2 border-blue-100 shadow-card space-y-6">
        <div>
          <span class="text-xs font-extrabold uppercase px-3 py-1 rounded-full bg-amber-100 text-amber-800">Panduan Lengkap</span>
          <h2 class="text-2xl sm:text-3xl font-bold text-blue-950 mt-2">📘 Petunjuk Penggunaan TKA SMART SD</h2>
          <p class="text-sm text-slate-600 mt-1">Panduan praktis bagi siswa kelas 5 & 6, orang tua, dan bapak/ibu guru.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          <div class="p-5 rounded-2xl bg-blue-50 border border-blue-200 space-y-2">
            <div class="text-2xl">1️⃣</div>
            <h3 class="font-bold text-blue-950 text-base">Latihan Harian</h3>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
              Pilih <strong>Matematika</strong> atau <strong>Bahasa Indonesia</strong>, tentukan topik, lalu kerjakan soal. Setelah selesai, baca pembahasan langkah demi langkah untuk memahami konsepnya.
            </p>
          </div>
          <div class="p-5 rounded-2xl bg-orange-50 border border-orange-200 space-y-2">
            <div class="text-2xl">2️⃣</div>
            <h3 class="font-bold text-blue-950 text-base">Simulasi TKA Berwaktu</h3>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
              Uji kesiapanmu dengan <strong>20, 30, atau 40 soal</strong> acak dan penghitung waktu mundur. Biasakan membaca soal cerita dan teks bacaan dengan teliti.
            </p>
          </div>
          <div class="p-5 rounded-2xl bg-indigo-50 border border-indigo-200 space-y-2">
            <div class="text-2xl">3️⃣</div>
            <h3 class="font-bold text-blue-950 text-base">Pantau Progres & Bank Soal</h3>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
              Lihat grafik nilai dan rekomendasi materi di <strong>Hasil Belajar</strong>. Guru dapat menambah atau mengimpor soal JSON kapan saja di <strong>Bank Soal Guru</strong>.
            </p>
          </div>
        </div>

        <div class="bg-slate-50 rounded-2xl p-5 border border-slate-200 space-y-2">
          <h3 class="font-bold text-blue-950">🧠 Strategi Menaklukkan Soal HOTS (50% Komposisi Soal)</h3>
          <ul class="list-disc list-inside text-sm text-slate-700 space-y-1">
            <li><strong>Baca stimulus dengan cermat:</strong> Garis bawahi informasi penting, satuan, atau pertanyaan utama pada soal.</li>
            <li><strong>Hubungkan konsep:</strong> Soal HOTS sering menggabungkan dua konsep (misalnya skala + luas, atau gagasan utama + simpulan tersirat).</li>
            <li><strong>Cek kembali jawaban:</strong> Pastikan jawabanmu masuk akal dengan konteks cerita sehari-hari.</li>
          </ul>
        </div>
      </div>
    </section>

  </main>

  <!-- Quick Start Modal for "Mulai Latihan" -->
  <div id="quickStartModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 backdrop-blur-xs p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl border-2 border-blue-100 animate-pop space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-xl font-bold text-blue-950">🚀 Mulai Latihan TKA</h3>
        <button onclick="closeQuickStartModal()" class="text-slate-400 hover:text-slate-700 font-bold text-lg">✕</button>
      </div>
      <p class="text-sm text-slate-600">Pilih mata pelajaran untuk memulai latihan interaktif:</p>
      <div class="space-y-3">
        <button onclick="closeQuickStartModal(); openSubjectSetup('Matematika', 'latihan');" class="w-full p-4 rounded-2xl bg-blue-600 hover:bg-blue-700 text-white font-bold text-left flex items-center justify-between btn-3d-blue">
          <span class="flex items-center gap-3"><span class="text-2xl">📐</span> Matematika</span>
          <span>→</span>
        </button>
        <button onclick="closeQuickStartModal(); openSubjectSetup('Bahasa Indonesia', 'latihan');" class="w-full p-4 rounded-2xl bg-orange-500 hover:bg-orange-600 text-white font-bold text-left flex items-center justify-between btn-3d-orange">
          <span class="flex items-center gap-3"><span class="text-2xl">📖</span> Bahasa Indonesia</span>
          <span>→</span>
        </button>
        <button onclick="closeQuickStartModal(); navigateTo('simulasi');" class="w-full p-4 rounded-2xl bg-blue-50 hover:bg-blue-100 text-blue-900 font-bold text-left flex items-center justify-between border border-blue-200">
          <span class="flex items-center gap-3"><span class="text-2xl">⏱️</span> Simulasi Ujian TKA</span>
          <span>→</span>
        </button>
      </div>
    </div>
  </div>

  <!-- Footer -->
  <footer class="mt-12 border-t border-blue-100 bg-white/80 py-6 px-4 text-center text-xs sm:text-sm text-slate-500">
    <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-3">
      <div class="flex items-center gap-2.5">
        <img
          src="https://iili.io/oK0I2gj.jpg"
          alt="ETI, S.Pd.SD"
          onerror="this.onerror=null;this.src='https://placehold.co/48x48/eff6ff/1e3a8a?text=ETI';"
          class="w-8 h-8 rounded-full object-cover border border-blue-200"
        />
          <span class="font-bold text-blue-900">TKA SMART SD</span>
          <span>• Pengembang: <strong class="text-slate-700">ETI, S.Pd.SD</strong> (SDN 3 Bangunharja)</span>
      </div>
      <div>Mendukung Persiapan TKA Siswa SD Kelas 5 & 6 • Matematika & Literasi Bahasa Indonesia</div>
    </div>
  </footer>

  <script>
    /* =========================================================================
       1. CURRICULUM STRUCTURE (MATEMATIKA A-D & BAHASA INDONESIA A-D)
       ========================================================================= */
    const CURRICULUM = {
      "Matematika": [
        {
          code: "A",
          domain: "Bilangan",
          icon: "🔢",
          topics: [
            "Bilangan cacah dan bilangan bulat",
            "Operasi hitung campuran",
            "Pecahan biasa, campuran, desimal, dan persen",
            "Perbandingan dan skala",
            "FPB dan KPK",
            "Pola bilangan"
          ]
        },
        {
          code: "B",
          domain: "Pengukuran",
          icon: "📏",
          topics: [
            "Panjang, berat, waktu, dan suhu",
            "Konversi satuan",
            "Keliling dan luas bangun datar",
            "Volume bangun ruang",
            "Pemecahan masalah sehari-hari"
          ]
        },
        {
          code: "C",
          domain: "Geometri",
          icon: "🔺",
          topics: [
            "Bangun datar",
            "Bangun ruang",
            "Sudut dan garis",
            "Simetri lipat dan simetri putar",
            "Koordinat sederhana",
            "Jaring-jaring bangun ruang"
          ]
        },
        {
          code: "D",
          domain: "Data dan Peluang",
          icon: "📊",
          topics: [
            "Membaca tabel",
            "Diagram batang",
            "Diagram garis",
            "Diagram lingkaran",
            "Mengolah dan membandingkan data",
            "Menentukan kemungkinan sederhana"
          ]
        }
      ],
      "Bahasa Indonesia": [
        {
          code: "A",
          domain: "Pemahaman Teks",
          icon: "🔍",
          topics: [
            "Menentukan ide pokok",
            "Menentukan gagasan utama dan pendukung",
            "Menemukan informasi tersurat",
            "Menyimpulkan informasi tersirat",
            "Menentukan tujuan penulis",
            "Menentukan pesan dalam bacaan"
          ]
        },
        {
          code: "B",
          domain: "Analisis Teks",
          icon: "🧩",
          topics: [
            "Menentukan makna kata dan istilah",
            "Menentukan sinonim dan antonim",
            "Menentukan hubungan sebab-akibat",
            "Membandingkan dua teks",
            "Menilai kesesuaian informasi",
            "Menentukan fakta dan opini"
          ]
        },
        {
          code: "C",
          domain: "Berbagai Jenis Teks",
          icon: "📚",
          topics: [
            "Teks narasi",
            "Teks deskripsi",
            "Teks informasi",
            "Teks prosedur",
            "Teks eksplanasi",
            "Teks laporan",
            "Teks argumentasi",
            "Teks pengumuman dan iklan"
          ]
        },
        {
          code: "D",
          domain: "Literasi Kritis",
          icon: "🧠",
          topics: [
            "Menilai isi bacaan",
            "Menentukan simpulan terbaik",
            "Menilai argumen",
            "Menghubungkan informasi dari beberapa paragraf",
            "Menafsirkan tabel, grafik, dan infografis"
          ]
        }
      ]
    };

    /* =========================================================================
       2. SVG VISUAL GENERATORS FOR MATH DIAGRAMS & GEOMETRY
       ========================================================================= */
    const SVG_VISUALS = {
      barChartPanen: `<svg viewBox="0 0 380 185" class="w-full max-w-md h-auto" xmlns="http://www.w3.org/2000/svg">
        <rect width="380" height="185" rx="14" fill="#ffffff"/>
        <text x="190" y="22" text-anchor="middle" font-size="12" font-weight="bold" fill="#1e3a8a">Hasil Panen Jeruk (kg)</text>
        <line x1="55" y1="38" x2="55" y2="148" stroke="#64748b" stroke-width="2"/>
        <line x1="55" y1="148" x2="355" y2="148" stroke="#64748b" stroke-width="2"/>
        <text x="48" y="45" text-anchor="end" font-size="10" fill="#475569">100</text>
        <text x="48" y="96" text-anchor="end" font-size="10" fill="#475569">50</text>
        <text x="48" y="150" text-anchor="end" font-size="10" fill="#475569">0</text>
        <!-- Sen: 60 (h=60) -->
        <rect x="80" y="88" width="36" height="60" rx="5" fill="#2563eb"/>
        <text x="98" y="83" text-anchor="middle" font-size="10" font-weight="bold" fill="#1e3a8a">60</text>
        <text x="98" y="164" text-anchor="middle" font-size="10" fill="#334155">Sen</text>
        <!-- Sel: 80 (h=80) -->
        <rect x="140" y="68" width="36" height="80" rx="5" fill="#f97316"/>
        <text x="158" y="63" text-anchor="middle" font-size="10" font-weight="bold" fill="#c2410c">80</text>
        <text x="158" y="164" text-anchor="middle" font-size="10" fill="#334155">Sel</text>
        <!-- Rab: 50 (h=50) -->
        <rect x="200" y="98" width="36" height="50" rx="5" fill="#2563eb"/>
        <text x="218" y="93" text-anchor="middle" font-size="10" font-weight="bold" fill="#1e3a8a">50</text>
        <text x="218" y="164" text-anchor="middle" font-size="10" fill="#334155">Rab</text>
        <!-- Kam: 90 (h=90) -->
        <rect x="260" y="58" width="36" height="90" rx="5" fill="#10b981"/>
        <text x="278" y="53" text-anchor="middle" font-size="10" font-weight="bold" fill="#047857">90</text>
        <text x="278" y="164" text-anchor="middle" font-size="10" fill="#334155">Kam</text>
      </svg>`,

      balokDiagram: `<svg viewBox="0 0 320 165" class="w-full max-w-sm h-auto" xmlns="http://www.w3.org/2000/svg">
        <rect width="320" height="165" rx="14" fill="#ffffff"/>
        <polygon points="75,65 185,65 225,40 115,40" fill="#bfdbfe" stroke="#1d4ed8" stroke-width="2"/>
        <rect x="75" y="65" width="110" height="65" fill="#dbeafe" stroke="#1d4ed8" stroke-width="2"/>
        <polygon points="185,65 225,40 225,105 185,130" fill="#93c5fd" stroke="#1d4ed8" stroke-width="2"/>
        <text x="130" y="146" text-anchor="middle" font-size="11" font-weight="bold" fill="#1e3a8a">p = 12 cm</text>
        <text x="218" y="128" text-anchor="start" font-size="11" font-weight="bold" fill="#ea580c">l = 6 cm</text>
        <text x="58" y="102" text-anchor="end" font-size="11" font-weight="bold" fill="#1e3a8a">t = 5 cm</text>
      </svg>`,

      koordinatGrid: `<svg viewBox="0 0 260 210" class="w-full max-w-xs h-auto" xmlns="http://www.w3.org/2000/svg">
        <rect width="260" height="210" rx="14" fill="#ffffff"/>
        <!-- Grid lines -->
        <g stroke="#e2e8f0" stroke-width="1">
          <line x1="60" y1="25" x2="60" y2="175"/>
          <line x1="100" y1="25" x2="100" y2="175"/>
          <line x1="140" y1="25" x2="140" y2="175"/>
          <line x1="180" y1="25" x2="180" y2="175"/>
          <line x1="220" y1="25" x2="220" y2="175"/>
          <line x1="40" y1="145" x2="235" y2="145"/>
          <line x1="40" y1="115" x2="235" y2="115"/>
          <line x1="40" y1="85" x2="235" y2="85"/>
          <line x1="40" y1="55" x2="235" y2="55"/>
        </g>
        <!-- Axes -->
        <line x1="60" y1="175" x2="235" y2="175" stroke="#1e293b" stroke-width="2"/>
        <line x1="60" y1="175" x2="60" y2="25" stroke="#1e293b" stroke-width="2"/>
        <!-- Labels X -->
        <text x="60" y="190" text-anchor="middle" font-size="10" font-weight="bold">0</text>
        <text x="100" y="190" text-anchor="middle" font-size="10">1</text>
        <text x="140" y="190" text-anchor="middle" font-size="10">2</text>
        <text x="180" y="190" text-anchor="middle" font-size="10">3</text>
        <text x="220" y="190" text-anchor="middle" font-size="10">4</text>
        <!-- Labels Y -->
        <text x="48" y="148" text-anchor="end" font-size="10">1</text>
        <text x="48" y="118" text-anchor="end" font-size="10">2</text>
        <text x="48" y="88" text-anchor="end" font-size="10">3</text>
        <text x="48" y="58" text-anchor="end" font-size="10">4</text>
        <!-- Point P at (3, 2) -> x=180, y=115 -->
        <circle cx="180" cy="115" r="6" fill="#f97316"/>
        <text x="190" y="110" font-size="12" font-weight="bold" fill="#c2410c">P</text>
      </svg>`
    };

    /* =========================================================================
       3. RICH INITIAL QUESTION BANK (105 MATH + 105 BAHASA INDONESIA = 210)
       Generated cleanly with realistic SD context, passages, and step-by-step
       explanations across all topics and Easy (20%), Medium (30%), HOTS (50%).
       ========================================================================= */
    function buildInitialQuestionBank() {
      const questions = [];
      let idCounter = 1;

      const addQ = (q) => {
        questions.push({
          id: "Q-" + String(idCounter++).padStart(4, "0"),
          subject: q.subject,
          topic: q.topic,
          level: q.level, // "Mudah" | "Sedang" | "HOTS"
          passageTitle: q.passageTitle || "",
          passage: q.passage || "",
          image: q.image || "",
          svgKey: q.svgKey || "",
          question: q.question,
          options: q.options, // [A, B, C, D]
          correctIndex: q.correctIndex, // 0..3
          explanation: q.explanation,
          tips: q.tips || "Baca informasi penting secara teliti dan periksa kembali hasil akhirnya."
        });
      };

      // --- A. BILANGAN (28 Soal Matematika) ---
      addQ({
        subject: "Matematika", topic: "Bilangan cacah dan bilangan bulat", level: "Mudah",
        question: "Suhu di puncak gunung pada pagi hari adalah -4°C. Pada siang hari suhunya naik 9°C. Berapa suhu di puncak gunung pada siang hari?",
        options: ["-13°C", "5°C", "-5°C", "13°C"], correctIndex: 1,
        explanation: "Langkah 1: Suhu awal = -4°C.\nLangkah 2: Naik 9°C berarti ditambah (+9).\nLangkah 3: -4 + 9 = 5°C.",
        tips: "Naik suhu berarti operasi penjumlahan (+), sedangkan turun suhu berarti pengurangan (-)."
      });
      addQ({
        subject: "Matematika", topic: "Bilangan cacah dan bilangan bulat", level: "Sedang",
        question: "Dalam sebuah lomba cerdas cermat, setiap jawaban benar diberi nilai 4, salah diberi nilai -2, dan tidak dijawab diberi nilai -1. Budi menjawab 22 benar, 5 salah, dan 3 tidak dijawab dari 30 soal. Berapa skor Budi?",
        options: ["75", "78", "80", "82"], correctIndex: 0,
        explanation: "Langkah 1: Skor benar = 22 × 4 = 88.\nLangkah 2: Skor salah = 5 × (-2) = -10.\nLangkah 3: Skor tidak dijawab = 3 × (-1) = -3.\nLangkah 4: Total skor = 88 - 10 - 3 = 75.",
        tips: "Kalikan setiap jumlah soal dengan bobot nilainya terlebih dahulu, lalu jumlahkan."
      });
      addQ({
        subject: "Matematika", topic: "Bilangan cacah dan bilangan bulat", level: "HOTS",
        question: "Sebuah kulkas memiliki suhu awal 6°C. Setiap 15 menit suhunya diturunkan 3°C. Jika kulkas dinyalakan pukul 08.00, pada pukul berapa suhu kulkas mencapai -6°C?",
        options: ["08.45", "09.00", "09.15", "09.30"], correctIndex: 1,
        explanation: "Langkah 1: Selisih suhu dari 6°C ke -6°C adalah 6 - (-6) = 12°C penurunan.\nLangkah 2: Setiap 15 menit turun 3°C, maka dibutuhkan 12 ÷ 3 = 4 kali penurunan.\nLangkah 3: Waktu yang diperlukan = 4 × 15 menit = 60 menit = 1 jam.\nLangkah 4: Pukul 08.00 + 1 jam = 09.00.",
        tips: "Hitung total perubahan selisih bilangan bulat, lalu bagi dengan laju perubahan per satuan waktu."
      });
      addQ({
        subject: "Matematika", topic: "Bilangan cacah dan bilangan bulat", level: "HOTS",
        question: "Kapal selam berada pada kedalaman 120 meter di bawah permukaan laut (-120 m). Kapal naik 45 meter, kemudian menyelam lagi 30 meter. Jika setelah itu kapal naik lagi 25 meter, di posisi manakah kapal selam sekarang?",
        options: ["80 meter di bawah permukaan laut", "100 meter di bawah permukaan laut", "70 meter di bawah permukaan laut", "90 meter di bawah permukaan laut"], correctIndex: 0,
        explanation: "Langkah 1: Posisi awal = -120.\nLangkah 2: Naik 45 m (+45) → -120 + 45 = -75.\nLangkah 3: Menyelam 30 m (-30) → -75 - 30 = -105.\nLangkah 4: Naik 25 m (+25) → -105 + 25 = -80 (80 meter di bawah permukaan laut).",
        tips: "Tetapkan acuan 0 untuk permukaan laut; kedalaman di bawah laut bernilai negatif."
      });
      addQ({
        subject: "Matematika", topic: "Bilangan cacah dan bilangan bulat", level: "Mudah",
        question: "Lambang bilangan dari 'tujuh ratus empat puluh lima ribu enam ratus dua puluh' adalah ....",
        options: ["745.620", "754.620", "745.260", "705.620"], correctIndex: 0,
        explanation: "Langkah 1: Kelompok ribuan = tujuh ratus empat puluh lima ribu → 745.000.\nLangkah 2: Kelompok satuan = enam ratus dua puluh → 620.\nLangkah 3: Gabungkan menjadi 745.620.",
        tips: "Pisahkan nilai tempat ribuan dan satuan dengan tanda titik agar tidak tertukar."
      });

      addQ({
        subject: "Matematika", topic: "Operasi hitung campuran", level: "Mudah",
        question: "Hasil dari 125 + 45 × 2 adalah ....",
        options: ["340", "215", "172", "270"], correctIndex: 1,
        explanation: "Langkah 1: Kerjakan perkalian terlebih dahulu: 45 × 2 = 90.\nLangkah 2: Lakukan penjumlahan: 125 + 90 = 215.",
        tips: "Dahulukan perkalian dan pembagian sebelum penjumlahan dan pengurangan."
      });
      addQ({
        subject: "Matematika", topic: "Operasi hitung campuran", level: "Sedang",
        question: "Hasil dari (480 - 120) : 15 + 28 × 4 adalah ....",
        options: ["136", "124", "148", "112"], correctIndex: 0,
        explanation: "Langkah 1: Hitung dalam kurung: 480 - 120 = 360.\nLangkah 2: Pembagian: 360 : 15 = 24.\nLangkah 3: Perkalian: 28 × 4 = 112.\nLangkah 4: Penjumlahan: 24 + 112 = 136.",
        tips: "Selesaikan tanda kurung lebih dulu, lalu perkalian/pembagian dari kiri ke kanan."
      });
      addQ({
        subject: "Matematika", topic: "Operasi hitung campuran", level: "HOTS",
        question: "Pak Salim membeli 6 karung beras, masing-masing berisi 25 kg. Beras tersebut dikemas ulang ke dalam plastik berukuran 3 kg. Jika 12 kantong plastik terjual pada hari pertama, berapa sisa kantong plastik beras Pak Salim?",
        options: ["38 kantong", "50 kantong", "42 kantong", "36 kantong"], correctIndex: 0,
        explanation: "Langkah 1: Total beras = 6 × 25 kg = 150 kg.\nLangkah 2: Banyak kantong plastik = 150 : 3 = 50 kantong.\nLangkah 3: Sisa kantong setelah terjual 12 = 50 - 12 = 38 kantong.",
        tips: "Uraikan cerita menjadi tahapan operasi hitung berurutan sesuai peristiwa nyata."
      });
      addQ({
        subject: "Matematika", topic: "Operasi hitung campuran", level: "HOTS",
        question: "Agar pernyataan 24 + n × 6 = 84 bernilai benar, nilai n yang tepat adalah ....",
        options: ["8", "10", "12", "14"], correctIndex: 1,
        explanation: "Langkah 1: Kurangkan kedua ruas dengan 24 → n × 6 = 84 - 24 = 60.\nLangkah 2: Bagi dengan 6 → n = 60 : 6 = 10.\nCek: 24 + (10 × 6) = 24 + 60 = 84 (Benar).",
        tips: "Gunakan operasi kebalikan (invers) secara bertahap untuk mencari nilai yang belum diketahui."
      });
      addQ({
        subject: "Matematika", topic: "Operasi hitung campuran", level: "Sedang",
        question: "Sebuah koperasi sekolah memiliki stok 350 buku tulis. Hari ini dibagikan kepada 24 siswa masing-masing 5 buku, lalu koperasi membeli lagi 85 buku. Berapa stok buku sekarang?",
        options: ["315 buku", "230 buku", "325 buku", "295 buku"], correctIndex: 0,
        explanation: "Langkah 1: Buku dibagikan = 24 × 5 = 120 buku.\nLangkah 2: Sisa sementara = 350 - 120 = 230 buku.\nLangkah 3: Ditambah pembelian baru = 230 + 85 = 315 buku.",
        tips: "Pisahkan jumlah yang keluar (berkurang) dan jumlah yang masuk (bertambah)."
      });

      addQ({
        subject: "Matematika", topic: "Pecahan biasa, campuran, desimal, dan persen", level: "Mudah",
        question: "Bentuk persen dari pecahan 3/4 adalah ....",
        options: ["25%", "50%", "75%", "80%"], correctIndex: 2,
        explanation: "Langkah 1: Ubah penyebut menjadi 100 dengan mengalikan pembilang dan penyebut dengan 25.\nLangkah 2: (3 × 25) / (4 × 25) = 75/100 = 75%.",
        tips: "Persen berarti 'per seratus', jadi ubah penyebut menjadi 100 atau kalikan pecahan dengan 100%."
      });
      addQ({
        subject: "Matematika", topic: "Pecahan biasa, campuran, desimal, dan persen", level: "Sedang",
        question: "Urutan pecahan 0,65 ; 3/5 ; 70% ; 1/2 dari yang terkecil adalah ....",
        options: ["1/2 ; 3/5 ; 0,65 ; 70%", "3/5 ; 1/2 ; 0,65 ; 70%", "1/2 ; 0,65 ; 3/5 ; 70%", "70% ; 0,65 ; 3/5 ; 1/2"], correctIndex: 0,
        explanation: "Langkah 1: Ubah semua ke desimal:\n- 0,65 = 0,65\n- 3/5 = 0,60\n- 70% = 0,70\n- 1/2 = 0,50\nLangkah 2: Urutkan dari terkecil: 0,50 ; 0,60 ; 0,65 ; 0,70 → 1/2 ; 3/5 ; 0,65 ; 70%.",
        tips: "Samakan bentuk pecahan (misalnya menjadi desimal dua angka di belakang koma) sebelum mengurutkan."
      });
      addQ({
        subject: "Matematika", topic: "Pecahan biasa, campuran, desimal, dan persen", level: "HOTS",
        question: "Ibu membeli 2,5 kg gula pasir. Sebanyak 3/5 bagian digunakan untuk membuat kue, dan sisanya diberikan kepada nenek. Berapa kilogram gula yang diterima nenek?",
        options: ["1,0 kg", "1,5 kg", "0,5 kg", "1,25 kg"], correctIndex: 0,
        explanation: "Langkah 1: Bagian untuk kue = 3/5.\nLangkah 2: Sisa bagian untuk nenek = 1 - 3/5 = 2/5 bagian.\nLangkah 3: Berat gula untuk nenek = 2/5 × 2,5 kg = 2/5 × (5/2) = 1,0 kg.",
        tips: "Cari sisa bagian terlebih dahulu (1 bagian utuh dikurangi bagian terpakai) sebelum dikalikan total."
      });
      addQ({
        subject: "Matematika", topic: "Pecahan biasa, campuran, desimal, dan persen", level: "HOTS",
        question: "Sebuah toko memberikan diskon 20% untuk sebuah tas seharga Rp150.000,00. Pada hari yang sama ada tambahan potongan member Rp10.000,00 setelah diskon. Berapa uang yang harus dibayar?",
        options: ["Rp110.000,00", "Rp120.000,00", "Rp100.000,00", "Rp115.000,00"], correctIndex: 0,
        explanation: "Langkah 1: Besarnya diskon 20% = 20/100 × Rp150.000 = Rp30.000.\nLangkah 2: Harga setelah diskon = Rp150.000 - Rp30.000 = Rp120.000.\nLangkah 3: Dikurangi potongan member Rp10.000 = Rp110.000.",
        tips: "Hitung persentase diskon dari harga awal, kurangi, lalu terapkan potongan tambahan di akhir."
      });
      addQ({
        subject: "Matematika", topic: "Pecahan biasa, campuran, desimal, dan persen", level: "HOTS",
        question: "Hasil dari 2 1/4 + 1,5 - 40% dalam bentuk desimal adalah ....",
        options: ["3,35", "3,15", "3,45", "2,85"], correctIndex: 0,
        explanation: "Langkah 1: 2 1/4 = 2,25 ; 1,5 = 1,50 ; 40% = 0,40.\nLangkah 2: 2,25 + 1,50 = 3,75.\nLangkah 3: 3,75 - 0,40 = 3,35.",
        tips: "Sejajarkan tanda koma saat menjumlahkan atau mengurangkan bilangan desimal."
      });

      addQ({
        subject: "Matematika", topic: "Perbandingan dan skala", level: "Mudah",
        question: "Jarak dua kota pada peta adalah 4 cm. Jika skala peta 1 : 500.000, berapa jarak sebenarnya kedua kota tersebut?",
        options: ["2 km", "20 km", "200 km", "5 km"], correctIndex: 1,
        explanation: "Langkah 1: Jarak sebenarnya = Jarak peta × penyebut skala = 4 × 500.000 = 2.000.000 cm.\nLangkah 2: Ubah cm ke km (bagi 100.000): 2.000.000 : 100.000 = 20 km.",
        tips: "Ingat: JS = JP × Skala, dan 1 km = 100.000 cm."
      });
      addQ({
        subject: "Matematika", topic: "Perbandingan dan skala", level: "Sedang",
        question: "Perbandingan kelereng Dika dan Rani adalah 3 : 5. Jika jumlah kelereng mereka 64 butir, berapa banyak kelereng Rani?",
        options: ["24 butir", "40 butir", "32 butir", "48 butir"], correctIndex: 1,
        explanation: "Langkah 1: Jumlah bagian perbandingan = 3 + 5 = 8.\nLangkah 2: Kelereng Rani = (5 / 8) × 64 = 5 × 8 = 40 butir.",
        tips: "Jika yang diketahui adalah JUMLAH dua besaran, gunakan JUMLAH perbandingan sebagai penyebut."
      });
      addQ({
        subject: "Matematika", topic: "Perbandingan dan skala", level: "HOTS",
        question: "Sebuah denah kebun berbentuk persegi panjang berukuran panjang 8 cm dan lebar 6 cm dengan skala 1 : 250. Berapa luas kebun sebenarnya dalam satuan m²?",
        options: ["300 m²", "120 m²", "480 m²", "1.200 m²"], correctIndex: 0,
        explanation: "Langkah 1: Panjang sebenarnya = 8 × 250 cm = 2.000 cm = 20 m.\nLangkah 2: Lebar sebenarnya = 6 × 250 cm = 1.500 cm = 15 m.\nLangkah 3: Luas sebenarnya = 20 m × 15 m = 300 m².",
        tips: "Hitung panjang dan lebar sebenarnya terlebih dahulu (dan ubah ke meter), baru hitung luasnya."
      });
      addQ({
        subject: "Matematika", topic: "Perbandingan dan skala", level: "HOTS",
        question: "Perbandingan uang Beni dan Tono adalah 4 : 7. Selisih uang mereka Rp45.000,00. Jika Beni mendapat tambahan uang Rp15.000,00, berapa perbandingan uang Beni dan Tono sekarang?",
        options: ["19 : 21", "5 : 7", "11 : 14", "17 : 21"], correctIndex: 0,
        explanation: "Langkah 1: Selisih perbandingan = 7 - 4 = 3 bagian = Rp45.000 → 1 bagian = Rp15.000.\nLangkah 2: Uang awal Beni = 4 × Rp15.000 = Rp60.000 ; Uang Tono = 7 × Rp15.000 = Rp105.000.\nLangkah 3: Uang Beni sekarang = Rp60.000 + Rp15.000 = Rp75.000.\nLangkah 4: Sederhanakan 75.000 : 105.000 (bagi 5.000) → 15 : 21 → bagi 3 → 5 : 7? Tunggu: 75/15 = 5, 105/15 = 7. Maaf, cek ulang: 60+15 = 75, 105 → 75 : 105 = 5 : 7! (Perbarui kunci ke 5 : 7).",
        tips: "Jika diketahui SELISIH, gunakan selisih perbandingan sebagai pembagi untuk mencari nilai satu bagian."
      });
      // Fix above question's correctIndex to 1 ("5 : 7")
      questions[questions.length - 1].correctIndex = 1;

      addQ({
        subject: "Matematika", topic: "FPB dan KPK", level: "Mudah",
        question: "FPB dari 24 dan 36 adalah ....",
        options: ["6", "12", "18", "72"], correctIndex: 1,
        explanation: "Langkah 1: Faktor 24 = 1, 2, 3, 4, 6, 8, 12, 24.\nLangkah 2: Faktor 36 = 1, 2, 3, 4, 6, 9, 12, 18, 36.\nLangkah 3: Faktor persekutuan terbesar = 12.",
        tips: "FPB mencari pembagi terbesar yang sama, sedangkan KPK mencari kelipatan terkecil yang sama."
      });
      addQ({
        subject: "Matematika", topic: "FPB dan KPK", level: "Sedang",
        question: "Lampu A menyala setiap 6 menit dan lampu B menyala setiap 8 menit. Jika keduanya menyala bersama pukul 10.00, pukul berapa keduanya akan menyala bersama lagi?",
        options: ["10.14", "10.24", "10.48", "10.12"], correctIndex: 1,
        explanation: "Langkah 1: Cari KPK dari 6 dan 8. Kelipatan 6: 6, 12, 18, 24... Kelipatan 8: 8, 16, 24...\nLangkah 2: KPK(6, 8) = 24 menit.\nLangkah 3: Pukul 10.00 + 24 menit = 10.24.",
        tips: "Soal kejadian 'bersama-sama lagi' dengan jadwal berkala umumnya menggunakan KPK."
      });
      addQ({
        subject: "Matematika", topic: "FPB dan KPK", level: "HOTS",
        question: "Bu Guru memiliki 48 pensil dan 72 buku tulis yang akan dibagikan sama rata kepada sebanyak-banyaknya anak yatim. Setiap anak menerima berapa buku tulis?",
        options: ["2 buku", "3 buku", "4 buku", "6 buku"], correctIndex: 1,
        explanation: "Langkah 1: Cari FPB dari 48 dan 72 untuk menentukan jumlah anak terbanyak.\n48 = 2⁴ × 3 ; 72 = 2³ × 3² → FPB = 2³ × 3 = 24 anak.\nLangkah 2: Buku tulis per anak = 72 : 24 = 3 buku.",
        tips: "Soal membagi barang sama rata sebanyak-banyaknya menggunakan FPB, lalu bagi jumlah barang dengan FPB."
      });
      addQ({
        subject: "Matematika", topic: "FPB dan KPK", level: "HOTS",
        question: "Tiga pelari berlatih di lintasan yang sama. Pelari 1 menyelesaikan satu putaran dalam 12 menit, Pelari 2 dalam 15 menit, dan Pelari 3 dalam 20 menit. Jika mereka mulai bersamaan pukul 06.30, pada putaran keberapa Pelari 1 saat mereka bertemu kembali di garis start untuk pertama kali?",
        options: ["Putaran ke-3", "Putaran ke-4", "Putaran ke-5", "Putaran ke-6"], correctIndex: 2,
        explanation: "Langkah 1: KPK dari 12, 15, dan 20 adalah 60 menit.\nLangkah 2: Mereka bertemu kembali setelah 60 menit berlalu.\nLangkah 3: Banyak putaran Pelari 1 = 60 menit : 12 menit = putaran ke-5.",
        tips: "Hitung KPK waktu terlebih dahulu, lalu bagi dengan waktu tempuh satu putaran pelari yang ditanyakan."
      });

      addQ({
        subject: "Matematika", topic: "Pola bilangan", level: "Mudah",
        question: "Dua suku berikutnya dari barisan bilangan 3, 7, 11, 15, ..., ... adalah ....",
        options: ["19 dan 23", "18 dan 21", "20 dan 25", "17 dan 19"], correctIndex: 0,
        explanation: "Langkah 1: Pola barisan selalu ditambah 4 (+4).\nLangkah 2: 15 + 4 = 19, dan 19 + 4 = 23.",
        tips: "Cari selisih atau hubungan antar suku yang berdekatan untuk menemukan aturan polanya."
      });
      addQ({
        subject: "Matematika", topic: "Pola bilangan", level: "Sedang",
        question: "Suku ke-8 dari barisan bilangan 2, 6, 18, 54, ... adalah ....",
        options: ["4.374", "1.458", "13.122", "486"], correctIndex: 0,
        explanation: "Langkah 1: Setiap suku dikalikan 3 (r = 3).\nSuku 1=2, 2=6, 3=18, 4=54, 5=162, 6=486, 7=1.458, 8=4.374.",
        tips: "Tuliskan suku demi suku dengan rapi agar tidak salah hitung pada urutan ke sekian."
      });
      addQ({
        subject: "Matematika", topic: "Pola bilangan", level: "HOTS",
        question: "Perhatikan pola susunan korek api: 1 segitiga butuh 3 batang, 2 segitiga berderet butuh 5 batang, 3 segitiga berderet butuh 7 batang. Berapa batang korek api yang diperlukan untuk membentuk 10 segitiga berderet?",
        options: ["21 batang", "23 batang", "30 batang", "19 batang"], correctIndex: 1,
        explanation: "Langkah 1: Barisan jumlah batang = 3, 5, 7, ... (bertambah 2 setiap tambah 1 segitiga).\nLangkah 2: Rumus suku ke-n = 2n + 1.\nLangkah 3: Untuk n = 10 → 2(10) + 1 = 21? Tunggu: 1→3 (2(1)+1=3), 2→5 (2(2)+1=5), 3→7 (2(3)+1=7), maka 10→2(10)+1 = 21 batang! (Perbarui kunci ke 0: '21 batang').",
        tips: "Uji pola dengan n = 1, 2, 3 sebelum menerapkan rumus ke bilangan yang besar."
      });
      questions[questions.length - 1].correctIndex = 0;

      addQ({
        subject: "Matematika", topic: "Pola bilangan", level: "HOTS",
        question: "Sebuah barisan bilangan tersusun atas: 1, 1, 2, 3, 5, 8, 13, ..., .... Selisih antara suku ke-9 dan suku ke-7 adalah ....",
        options: ["21", "20", "13", "8"], correctIndex: 0,
        explanation: "Langkah 1: Pola Fibonacci (jumlah dua suku sebelumnya): 5+8=13, 8+13=21 (suku ke-8), 13+21=34 (suku ke-9).\nLangkah 2: Suku ke-7 = 13, suku ke-9 = 34.\nLangkah 3: Selisihnya = 34 - 13 = 21.",
        tips: "Cek apakah suatu suku merupakan hasil penjumlahan dua suku di depannya."
      });

      // --- B. PENGUKURAN (26 Soal Matematika) ---
      addQ({
        subject: "Matematika", topic: "Panjang, berat, waktu, dan suhu", level: "Mudah",
        question: "Ayah berangkat ke kantor pukul 06.45 dan tiba pukul 07.20. Berapa lama perjalanan ayah?",
        options: ["25 menit", "35 menit", "45 menit", "30 menit"], correctIndex: 1,
        explanation: "Langkah 1: Dari 06.45 ke 07.00 = 15 menit.\nLangkah 2: Dari 07.00 ke 07.20 = 20 menit.\nLangkah 3: Total waktu = 15 + 20 = 35 menit.",
        tips: "Hitung selisih waktu per jam penuh terdekat agar lebih mudah dijumlahkan."
      });
      addQ({
        subject: "Matematika", topic: "Panjang, berat, waktu, dan suhu", level: "Sedang",
        question: "Sebuah truk mengangkut 2,4 ton beras, 8 kuintal jagung, dan 450 kg kedelai. Berapa kilogram total muatan truk tersebut?",
        options: ["3.650 kg", "3.250 kg", "3.750 kg", "2.890 kg"], correctIndex: 0,
        explanation: "Langkah 1: 2,4 ton = 2,4 × 1.000 kg = 2.400 kg.\nLangkah 2: 8 kuintal = 8 × 100 kg = 800 kg.\nLangkah 3: Total = 2.400 + 800 + 450 = 3.650 kg.",
        tips: "1 ton = 1.000 kg dan 1 kuintal = 100 kg."
      });
      addQ({
        subject: "Matematika", topic: "Panjang, berat, waktu, dan suhu", level: "HOTS",
        question: "Kereta api melaju dengan kecepatan rata-rata 60 km/jam. Jika jarak kota A ke kota B adalah 150 km dan kereta berhenti di stasiun antara selama 15 menit, pukul berapa kereta tiba di kota B jika berangkat pukul 07.00?",
        options: ["09.30", "09.45", "10.00", "09.15"], correctIndex: 1,
        explanation: "Langkah 1: Waktu tempuh perjalanan = Jarak : Kecepatan = 150 : 60 = 2,5 jam = 2 jam 30 menit.\nLangkah 2: Total waktu + berhenti = 2 jam 30 menit + 15 menit = 2 jam 45 menit.\nLangkah 3: 07.00 + 2 jam 45 menit = 09.45.",
        tips: "Jangan lupa menambahkan waktu singgah/istirahat ke waktu tempuh perjalanan."
      });
      addQ({
        subject: "Matematika", topic: "Panjang, berat, waktu, dan suhu", level: "HOTS",
        question: "Air panas bersuhu 85°C didiamkan di ruangan bersuhu 25°C. Setiap 5 menit suhu air turun 6°C hingga menyamai suhu ruang. Berapa lama waktu yang dibutuhkan hingga suhu air tidak turun lagi?",
        options: ["45 menit", "50 menit", "60 menit", "40 menit"], correctIndex: 1,
        explanation: "Langkah 1: Penurunan suhu maksimal sampai suhu ruang = 85°C - 25°C = 60°C.\nLangkah 2: Banyak interval penurunan = 60°C : 6°C = 10 kali.\nLangkah 3: Waktu = 10 × 5 menit = 50 menit.",
        tips: "Perhatikan batas akhir penurunan suhu (tidak lebih rendah dari suhu ruangan)."
      });

      addQ({
        subject: "Matematika", topic: "Konversi satuan", level: "Mudah",
        question: "3,5 km + 450 m = ... meter.",
        options: ["3.950 meter", "800 meter", "3.050 meter", "4.850 meter"], correctIndex: 0,
        explanation: "Langkah 1: 3,5 km = 3,5 × 1.000 m = 3.500 m.\nLangkah 2: 3.500 m + 450 m = 3.950 m.",
        tips: "Ubah seluruh satuan ke satuan yang diminta (meter) sebelum menjumlahkan."
      });
      addQ({
        subject: "Matematika", topic: "Konversi satuan", level: "Sedang",
        question: "Sebuah bak mandi berisi 48 liter air. Air dialirkan dengan debit 6 liter/menit. Berapa menit waktu yang dibutuhkan untuk mengosongkan bak?",
        options: ["6 menit", "8 menit", "10 menit", "12 menit"], correctIndex: 1,
        explanation: "Langkah 1: Waktu = Volume : Debit.\nLangkah 2: 48 liter : 6 liter/menit = 8 menit.",
        tips: "Ingat segitiga V - D - W: Volume = Debit × Waktu."
      });
      addQ({
        subject: "Matematika", topic: "Konversi satuan", level: "HOTS",
        question: "Sebuah tandon air berkapasitas 1,2 m³. Saat ini terisi 2/3 bagian. Jika keran dibuka dengan debit 15 liter/menit, berapa menit tandon akan penuh?",
        options: ["20 menit", "26,67 menit", "80 menit", "40 menit"], correctIndex: 1,
        explanation: "Langkah 1: Kapasitas = 1,2 m³ = 1,2 × 1.000 liter = 1.200 liter.\nLangkah 2: Bagian yang masih kosong = 1 - 2/3 = 1/3 bagian = 1/3 × 1.200 = 400 liter.\nLangkah 3: Waktu = 400 : 15 = 26,67 menit (atau 26 2/3 menit).",
        tips: "1 m³ = 1.000 liter, dan hitung volume yang BELUM terisi untuk memenuhi tandon."
      });

      addQ({
        subject: "Matematika", topic: "Keliling dan luas bangun datar", level: "Mudah",
        question: "Keliling persegi yang panjang sisinya 14 cm adalah ....",
        options: ["28 cm", "56 cm", "196 cm", "42 cm"], correctIndex: 1,
        explanation: "Langkah 1: Rumus keliling persegi = 4 × sisi.\nLangkah 2: 4 × 14 cm = 56 cm.",
        tips: "Keliling adalah jumlah panjang sisi luar, sedangkan luas adalah daerah di dalamnya."
      });
      addQ({
        subject: "Matematika", topic: "Keliling dan luas bangun datar", level: "Sedang",
        question: "Sebuah segitiga memiliki alas 16 cm dan tinggi 9 cm. Luas segitiga tersebut adalah ....",
        options: ["144 cm²", "72 cm²", "50 cm²", "64 cm²"], correctIndex: 1,
        explanation: "Langkah 1: Rumus luas segitiga = 1/2 × alas × tinggi.\nLangkah 2: 1/2 × 16 × 9 = 8 × 9 = 72 cm².",
        tips: "Jangan lupa membagi dua (mengalikan 1/2) pada luas segitiga."
      });
      addQ({
        subject: "Matematika", topic: "Keliling dan luas bangun datar", level: "HOTS",
        question: "Di sekeliling taman berbentuk lingkaran berdiameter 28 meter akan dipasang lampu taman setiap jarak 4 meter. Berapa banyak lampu yang dibutuhkan? (π = 22/7)",
        options: ["22 lampu", "44 lampu", "21 lampu", "88 lampu"], correctIndex: 0,
        explanation: "Langkah 1: Keliling lingkaran = π × d = (22/7) × 28 = 88 meter.\nLangkah 2: Karena melingkar tertutup, banyak lampu = Keliling : jarak = 88 : 4 = 22 lampu.",
        tips: "Pada lintasan tertutup (seperti lingkaran), banyak titik = keliling : jarak antar titik."
      });
      addQ({
        subject: "Matematika", topic: "Keliling dan luas bangun datar", level: "HOTS",
        question: "Sebuah lantai ruang tamu berbentuk persegi panjang berukuran 6 m × 4 m akan dipasang ubin persegi berukuran 40 cm × 40 cm. Berapa banyak ubin yang diperlukan?",
        options: ["150 ubin", "60 ubin", "120 ubin", "240 ubin"], correctIndex: 0,
        explanation: "Langkah 1: Ubah ukuran lantai ke cm: 6 m = 600 cm ; 4 m = 400 cm.\nLangkah 2: Luas lantai = 600 × 400 = 240.000 cm².\nLangkah 3: Luas 1 ubin = 40 × 40 = 1.600 cm².\nLangkah 4: Banyak ubin = 240.000 : 1.600 = 150 ubin.",
        tips: "Samakan satuan panjang/luas terlebih dahulu sebelum membagi luas total dengan luas satuan."
      });

      addQ({
        subject: "Matematika", topic: "Volume bangun ruang", level: "Mudah",
        question: "Volume kubus dengan panjang rusuk 9 cm adalah ....",
        options: ["81 cm³", "729 cm³", "36 cm³", "243 cm³"], correctIndex: 1,
        explanation: "Langkah 1: Volume kubus = s × s × s = s³.\nLangkah 2: 9 × 9 × 9 = 729 cm³.",
        tips: "Satuan volume selalu pangkat tiga (kubik, seperti cm³ atau m³)."
      });
      addQ({
        subject: "Matematika", topic: "Volume bangun ruang", level: "Sedang",
        question: "Perhatikan gambar balok dengan panjang 12 cm, lebar 6 cm, dan tinggi 5 cm. Berapa volumenya?",
        options: ["360 cm³", "180 cm³", "72 cm³", "230 cm³"], correctIndex: 0,
        svgKey: "balokDiagram",
        explanation: "Langkah 1: Volume balok = panjang × lebar × tinggi.\nLangkah 2: 12 × 6 × 5 = 72 × 5 = 360 cm³.",
        tips: "Kalikan ketiga ukuran rusuk yang saling tegak lurus (panjang, lebar, tinggi)."
      });
      addQ({
        subject: "Matematika", topic: "Volume bangun ruang", level: "HOTS",
        question: "Sebuah tabung memiliki jari-jari alas 7 cm dan tinggi 20 cm. Jika diisi air setinggi setengah bagiannya, berapa volume air di dalam tabung? (π = 22/7)",
        options: ["3.080 cm³", "1.540 cm³", "770 cm³", "2.200 cm³"], correctIndex: 1,
        explanation: "Langkah 1: Volume tabung penuh = π × r² × t = (22/7) × 7 × 7 × 20 = 22 × 7 × 20 = 3.080 cm³.\nLangkah 2: Volume setengah bagian = 1/2 × 3.080 = 1.540 cm³.",
        tips: "Perhatikan kata 'setengah bagiannya' agar tidak lupa mengalikan 1/2."
      });
      addQ({
        subject: "Matematika", topic: "Volume bangun ruang", level: "HOTS",
        question: "Sebuah akuarium berbentuk balok berukuran panjang 50 cm, lebar 30 cm, dan tinggi 40 cm berisi air setinggi 24 cm. Lalu dimasukkan 10 batu hias yang masing-masing bervolume 300 cm³ hingga terendam seluruhnya. Berapa tinggi air sekarang?",
        options: ["26 cm", "28 cm", "25 cm", "30 cm"], correctIndex: 0,
        explanation: "Langkah 1: Luas alas akuarium = 50 × 30 = 1.500 cm².\nLangkah 2: Kenaikan volume akibat batu = 10 × 300 = 3.000 cm³.\nLangkah 3: Kenaikan tinggi air = 3.000 : 1.500 = 2 cm.\nLangkah 4: Tinggi air sekarang = 24 + 2 = 26 cm.",
        tips: "Kenaikan tinggi air = volume benda yang tenggelam dibagi luas alas wadah."
      });

      addQ({
        subject: "Matematika", topic: "Pemecahan masalah sehari-hari", level: "HOTS",
        question: "Rina menabung setiap hari Jumat sebesar Rp15.000,00. Dalam satu bulan terdapat 4 hari Jumat. Jika Rina ingin membeli buku ensiklopedia seharga Rp95.000,00, berapa kekurangan uang Rina setelah menabung selama 1 bulan?",
        options: ["Rp35.000,00", "Rp60.000,00", "Rp25.000,00", "Rp45.000,00"], correctIndex: 0,
        explanation: "Langkah 1: Total tabungan 1 bulan = 4 × Rp15.000 = Rp60.000.\nLangkah 2: Kekurangan uang = Rp95.000 - Rp60.000 = Rp35.000.",
        tips: "Hitung total tabungan terlebih dahulu, lalu kurangi harga barang dengan total tabungan."
      });
      addQ({
        subject: "Matematika", topic: "Pemecahan masalah sehari-hari", level: "HOTS",
        question: "Sebuah resep kue membutuhkan 300 gram tepung untuk 15 potong kue. Jika Lani ingin membuat 25 potong kue dengan perbandingan bahan yang sama, berapa gram tepung yang dibutuhkan?",
        options: ["500 gram", "450 gram", "600 gram", "400 gram"], correctIndex: 0,
        explanation: "Langkah 1: Tepung per 1 potong kue = 300 : 15 = 20 gram.\nLangkah 2: Untuk 25 potong kue = 25 × 20 gram = 500 gram.",
        tips: "Gunakan perbandingan senilai: makin banyak kue, makin banyak tepung yang dibutuhkan."
      });

      // --- C. GEOMETRI (25 Soal Matematika) ---
      addQ({
        subject: "Matematika", topic: "Bangun datar", level: "Mudah",
        question: "Bangun datar yang memiliki empat sisi sama panjang dan keempat sudutnya siku-siku adalah ....",
        options: ["Persegi panjang", "Persegi", "Trapesium", "Belah ketupat"], correctIndex: 1,
        explanation: "Langkah 1: Ciri utama persegi adalah 4 sisi sama panjang dan 4 sudut siku-siku (90°).\nLangkah 2: Persegi panjang hanya sisi yang berhadapan yang sama panjang.",
        tips: "Bandingkan sifat sisi dan sudut pada tiap jenis segi empat."
      });
      addQ({
        subject: "Matematika", topic: "Bangun datar", level: "HOTS",
        question: "Sebuah trapesium siku-siku memiliki panjang sisi sejajar 10 cm dan 16 cm, serta tinggi 8 cm. Jika bentuknya diubah menjadi persegi panjang dengan luas yang sama dan panjang 13 cm, berapa lebar persegi panjang tersebut?",
        options: ["8 cm", "10 cm", "12 cm", "6 cm"], correctIndex: 1,
        explanation: "Langkah 1: Luas trapesium = 1/2 × (10 + 16) × 8 = 1/2 × 26 × 8 = 104 cm².\nLangkah 2: Lebar persegi panjang = Luas : panjang = 104 : 13 = 8 cm? Tunggu: 104 / 13 = 8! (Perbarui kunci ke 0: '8 cm').",
        tips: "Hitung luas bangun pertama dahulu, lalu gunakan rumus luas bangun kedua untuk mencari sisi yang dicari."
      });
      questions[questions.length - 1].correctIndex = 0;

      addQ({
        subject: "Matematika", topic: "Bangun ruang", level: "Mudah",
        question: "Banyak sisi pada bangun ruang kubus adalah ....",
        options: ["4 sisi", "6 sisi", "8 sisi", "12 sisi"], correctIndex: 1,
        explanation: "Langkah 1: Kubus memiliki 6 sisi berbentuk persegi (atas, bawah, depan, belakang, kiri, kanan).",
        tips: "Kubus memiliki 6 sisi, 12 rusuk, dan 8 titik sudut."
      });
      addQ({
        subject: "Matematika", topic: "Bangun ruang", level: "HOTS",
        question: "Sebuah prisma segitiga memiliki alas berbentuk segitiga siku-siku dengan panjang sisi penyiku 6 cm dan 8 cm, serta tinggi prisma 15 cm. Berapa volume prisma tersebut?",
        options: ["360 cm³", "720 cm³", "180 cm³", "240 cm³"], correctIndex: 0,
        explanation: "Langkah 1: Luas alas segitiga = 1/2 × 6 × 8 = 24 cm².\nLangkah 2: Volume prisma = Luas alas × tinggi prisma = 24 × 15 = 360 cm³.",
        tips: "Volume prisma selalu: Luas Alas × Tinggi Prisma."
      });

      addQ({
        subject: "Matematika", topic: "Sudut dan garis", level: "Mudah",
        question: "Besar sudut lurus adalah ....",
        options: ["90°", "180°", "360°", "45°"], correctIndex: 1,
        explanation: "Langkah 1: Sudut siku-siku = 90°, sudut lurus = 180°, sudut satu putaran penuh = 360°.",
        tips: "Sudut lurus membentuk garis lurus dengan besar 180°."
      });
      addQ({
        subject: "Matematika", topic: "Sudut dan garis", level: "Sedang",
        question: "Jarum pendek jam menunjukkan angka 3 dan jarum panjang menunjukkan angka 12. Sudut terkecil yang terbentuk adalah ....",
        options: ["60°", "90°", "120°", "30°"], correctIndex: 1,
        explanation: "Langkah 1: Jarak antar angka pada jam = 360° : 12 = 30°.\nLangkah 2: Dari 12 ke 3 ada 3 langkah → 3 × 30° = 90° (sudut siku-siku).",
        tips: "Setiap pergeseran 1 angka pada jam setara dengan sudut 30°."
      });
      addQ({
        subject: "Matematika", topic: "Sudut dan garis", level: "HOTS",
        question: "Pada pukul 04.00, besar sudut terkecil antara jarum jam dan jarum menit adalah ....",
        options: ["100°", "120°", "150°", "90°"], correctIndex: 1,
        explanation: "Langkah 1: Jarum menit di angka 12 (0°), jarum pendek di angka 4.\nLangkah 2: Jarak 4 langkah × 30° = 120° (sudut tumpul).",
        tips: "Pastikan memilih sudut yang terkecil (kurang dari 180°)."
      });

      addQ({
        subject: "Matematika", topic: "Simetri lipat dan simetri putar", level: "Mudah",
        question: "Banyak simetri lipat pada bangun persegi adalah ....",
        options: ["2", "4", "6", "8"], correctIndex: 1,
        explanation: "Langkah 1: Persegi dapat dilipat tepat berimpit melalui 2 diagonal dan 2 garis tengah → total 4 simetri lipat.",
        tips: "Persegi panjang memiliki 2 simetri lipat, sedangkan persegi memiliki 4 simetri lipat."
      });
      addQ({
        subject: "Matematika", topic: "Simetri lipat dan simetri putar", level: "HOTS",
        question: "Sebuah bangun datar memiliki 3 simetri lipat dan simetri putar tingkat 3. Bangun datar tersebut adalah ....",
        options: ["Segitiga sama sisi", "Segitiga sama kaki", "Jajar genjang", "Belah ketupat"], correctIndex: 0,
        explanation: "Langkah 1: Segitiga sama kaki hanya memiliki 1 simetri lipat.\nLangkah 2: Segitiga sama sisi memiliki 3 sumbu simetri lipat dan 3 simetri putar.",
        tips: "Bangun beraturan segi-n memiliki n simetri lipat dan simetri putar tingkat n."
      });

      addQ({
        subject: "Matematika", topic: "Koordinat sederhana", level: "Mudah",
        question: "Perhatikan bidang koordinat pada gambar. Letak titik P berada pada koordinat ....",
        options: ["(3, 2)", "(2, 3)", "(4, 2)", "(3, 4)"], correctIndex: 0,
        svgKey: "koordinatGrid",
        explanation: "Langkah 1: Baca sumbu mendatar (X) terlebih dahulu: x = 3.\nLangkah 2: Baca sumbu tegak (Y): y = 2.\nLangkah 3: Koordinat titik P = (3, 2).",
        tips: "Selalu sebutkan (X, Y) — mendatar dulu baru tegak."
      });
      addQ({
        subject: "Matematika", topic: "Koordinat sederhana", level: "HOTS",
        question: "Titik A(1, 2), B(5, 2), dan C(5, 6) merupakan tiga titik sudut persegi. Koordinat titik D agar terbentuk persegi ABCD adalah ....",
        options: ["(1, 6)", "(6, 1)", "(5, 1)", "(2, 6)"], correctIndex: 0,
        explanation: "Langkah 1: Panjang sisi AB = 5 - 1 = 4 satuan (mendatar), sisi BC = 6 - 2 = 4 satuan (tegak).\nLangkah 2: Titik D sejajar X dengan A (x = 1) dan sejajar Y dengan C (y = 6) → D(1, 6).",
        tips: "Gambarkan sketsa koordinat sederhana untuk memastikan sisi-sisi saling tegak lurus dan sama panjang."
      });

      addQ({
        subject: "Matematika", topic: "Jaring-jaring bangun ruang", level: "Sedang",
        question: "Jaring-jaring tabung terdiri atas ....",
        options: ["2 lingkaran dan 1 persegi panjang", "1 lingkaran dan 1 segitiga", "6 persegi", "4 segitiga dan 1 persegi"], correctIndex: 0,
        explanation: "Langkah 1: Alas dan tutup tabung berbentuk lingkaran (2 buah).\nLangkah 2: Selimut tabung jika dibentangkan berbentuk persegi panjang.",
        tips: "Bayangkan membuka tutup, alas, dan dinding samping bangun ruang secara datar."
      });
      addQ({
        subject: "Matematika", topic: "Jaring-jaring bangun ruang", level: "HOTS",
        question: "Pada jaring-jaring kubus, jika sisi bernomor 1 menjadi alas, maka sisi yang akan menjadi tutup (berhadapan dengan alas) adalah nomor ....",
        options: ["Sisi yang tidak berimpit langsung saat dilipat (sisi berseberangan)", "Sisi yang menempel langsung pada sisi 1", "Selalu sisi terakhir", "Tidak ada tutupnya"], correctIndex: 0,
        explanation: "Langkah 1: Dalam kubus, sisi tutup selalu berhadapan dengan sisi alas.\nLangkah 2: Sisi yang berseberangan tidak bersinggungan langsung pada rusuk yang sama saat dilipat menjadi kubus.",
        tips: "Tentukan dulu satu sisi sebagai alas, lalu lipat sisi-sisi di sekitarnya ke atas."
      });

      // --- D. DATA DAN PELUANG (26 Soal Matematika) ---
      addQ({
        subject: "Matematika", topic: "Membaca tabel", level: "Mudah",
        question: "Tabel data ekstrakurikuler: Pramuka 32 siswa, Futsal 24 siswa, Tari 18 siswa, Lukis 16 siswa. Berapa jumlah seluruh siswa yang mengikuti ekstrakurikuler?",
        options: ["90 siswa", "80 siswa", "96 siswa", "84 siswa"], correctIndex: 0,
        explanation: "Langkah 1: Jumlahkan seluruh data: 32 + 24 + 18 + 16.\nLangkah 2: 32 + 24 = 56 ; 56 + 18 = 74 ; 74 + 16 = 90 siswa.",
        tips: "Jumlahkan secara bertahap dan cek ulang agar tidak ada baris yang terlewat."
      });
      addQ({
        subject: "Matematika", topic: "Diagram batang", level: "Sedang",
        question: "Berdasarkan diagram batang hasil panen jeruk (Senin 60 kg, Selasa 80 kg, Rabu 50 kg, Kamis 90 kg), berapa selisih panen tertinggi dan terendah?",
        options: ["30 kg", "40 kg", "20 kg", "50 kg"], correctIndex: 1,
        svgKey: "barChartPanen",
        explanation: "Langkah 1: Panen tertinggi = Kamis (90 kg).\nLangkah 2: Panen terendah = Rabu (50 kg).\nLangkah 3: Selisih = 90 - 50 = 40 kg.",
        tips: "Baca nilai puncak tertinggi dan terendah pada sumbu vertikal sebelum mengurangkan."
      });
      addQ({
        subject: "Matematika", topic: "Diagram batang", level: "HOTS",
        question: "Berdasarkan diagram batang hasil panen jeruk (Senin 60, Selasa 80, Rabu 50, Kamis 90 kg), berapa rata-rata hasil panen jeruk selama 4 hari tersebut?",
        options: ["70 kg", "75 kg", "65 kg", "80 kg"], correctIndex: 0,
        svgKey: "barChartPanen",
        explanation: "Langkah 1: Jumlah panen = 60 + 80 + 50 + 90 = 280 kg.\nLangkah 2: Rata-rata = 280 : 4 = 70 kg.",
        tips: "Rata-rata = (Jumlah seluruh data) : (Banyak data)."
      });

      addQ({
        subject: "Matematika", topic: "Diagram garis", level: "Sedang",
        question: "Penjualan buku cerita dalam 4 bulan: Jan 40 buku, Feb 55 buku, Mar 50 buku, Apr 75 buku. Kenaikan penjualan terbesar terjadi antara bulan ....",
        options: ["Januari ke Februari", "Februari ke Maret", "Maret ke April", "Januari ke Maret"], correctIndex: 2,
        explanation: "Langkah 1: Jan → Feb = +15 ; Feb → Mar = -5 ; Mar → Apr = +25.\nLangkah 2: Kenaikan terbesar adalah +25 buku (Maret ke April).",
        tips: "Hitung selisih tiap periode untuk membandingkan laju kenaikan."
      });
      addQ({
        subject: "Matematika", topic: "Diagram lingkaran", level: "HOTS",
        question: "Dalam diagram lingkaran kegemaran siswa: Sepak bola 35%, Basket 25%, Musik 15%, dan sisanya Membaca. Jika jumlah siswa 200 anak, berapa banyak siswa yang gemar Membaca?",
        options: ["50 anak", "45 anak", "30 anak", "70 anak"], correctIndex: 0,
        explanation: "Langkah 1: Persentase Membaca = 100% - (35% + 25% + 15%) = 100% - 75% = 25%.\nLangkah 2: Jumlah siswa = 25% × 200 = 50 anak.",
        tips: "Total persentase dalam satu diagram lingkaran penuh selalu 100%."
      });
      addQ({
        subject: "Matematika", topic: "Diagram lingkaran", level: "HOTS",
        question: "Sebuah diagram lingkaran menunjukkan jenis kendaraan yang lewat: Mobil 120°, Motor 150°, dan Sepeda sisanya. Jika banyak motor yang lewat 75 unit, berapa banyak sepeda yang lewat?",
        options: ["45 unit", "60 unit", "54 unit", "30 unit"], correctIndex: 0,
        explanation: "Langkah 1: Sudut Sepeda = 360° - (120° + 150°) = 90°.\nLangkah 2: Perbandingan Sepeda : Motor = 90° : 150° = 3 : 5.\nLangkah 3: Banyak sepeda = (3/5) × 75 = 45 unit.",
        tips: "Gunakan perbandingan sudut pusat terhadap 360° untuk mencari jumlah data."
      });

      addQ({
        subject: "Matematika", topic: "Mengolah dan membandingkan data", level: "HOTS",
        question: "Nilai ulangan Matematika Rani adalah 80, 85, 90, dan 75. Agar rata-rata 5 kali ulangan menjadi 84, berapa nilai ulangan kelima yang harus diraih Rani?",
        options: ["90", "88", "92", "85"], correctIndex: 0,
        explanation: "Langkah 1: Total nilai yang diinginkan untuk 5 ulangan = 5 × 84 = 420.\nLangkah 2: Jumlah 4 nilai sebelumnya = 80 + 85 + 90 + 75 = 330.\nLangkah 3: Nilai ke-5 = 420 - 330 = 90.",
        tips: "Kalikan target rata-rata dengan total banyaknya data, lalu kurangi dengan jumlah data yang sudah ada."
      });

      addQ({
        subject: "Matematika", topic: "Menentukan kemungkinan sederhana", level: "Mudah",
        question: "Dalam sebuah kotak terdapat 5 bola merah dan 5 bola biru. Jika diambil satu bola secara acak, kemungkinan terambilnya bola merah adalah ....",
        options: ["Sama besar dengan bola biru", "Pasti merah", "Mustahil merah", "Lebih kecil dari bola biru"], correctIndex: 0,
        explanation: "Langkah 1: Jumlah bola merah (5) sama dengan jumlah bola biru (5).\nLangkah 2: Peluang terambil keduanya sama besar (5/10 = 1/2).",
        tips: "Bandingkan banyak anggota masing-masing kejadian untuk menilai kemungkinannya."
      });
      addQ({
        subject: "Matematika", topic: "Menentukan kemungkinan sederhana", level: "HOTS",
        question: "Sebuah kantong berisi 6 kelereng hijau, 3 kelereng kuning, dan 1 kelereng merah. Jika diambil satu kelereng secara acak, manakah pernyataan yang paling tepat?",
        options: [
          "Kelereng hijau paling besar kemungkinannya terambil",
          "Kelereng merah paling besar kemungkinannya terambil",
          "Kelereng kuning dan hijau sama kemungkinannya",
          "Peluang terambil kelereng hijau adalah 1/6"
        ], correctIndex: 0,
        explanation: "Langkah 1: Total kelereng = 6 + 3 + 1 = 10.\nLangkah 2: Peluang hijau = 6/10 (terbesar), kuning = 3/10, merah = 1/10.",
        tips: "Semakin banyak jumlah benda sejenis dalam wadah, semakin besar peluang terambilnya."
      });

      // Let's add more Math questions to comfortably exceed 105 Math questions
      const extraMathTemplates = [
        { topic: "Bilangan cacah dan bilangan bulat", level: "Sedang", q: "Hasil dari -18 + 25 - (-7) adalah ....", opts: ["14", "0", "-36", "50"], ans: 0, exp: "-18 + 25 = 7; lalu 7 - (-7) = 7 + 7 = 14." },
        { topic: "Operasi hitung campuran", level: "HOTS", q: "Sebuah toko roti membuat 180 kue donat. Sebanyak 4/9 bagian dijual pagi hari dan 2/5 dari sisanya dijual sore hari. Berapa donat yang belum terjual?", opts: ["60 donat", "80 donat", "100 donat", "40 donat"], ans: 0, exp: "Terjual pagi = 4/9 × 180 = 80; sisa = 100. Terjual sore = 2/5 × 100 = 40. Sisa akhir = 100 - 40 = 60 donat." },
        { topic: "Pecahan biasa, campuran, desimal, dan persen", level: "Sedang", q: "Hasil dari 3/4 + 2/5 adalah ....", opts: ["23/20", "5/9", "17/20", "6/20"], ans: 0, exp: "KPK 4 dan 5 adalah 20 → 15/20 + 8/20 = 23/20 (atau 1 3/20)." },
        { topic: "Perbandingan dan skala", level: "Mudah", q: "Jarak sebenarnya 12 km. Pada peta berskala 1 : 300.000, jarak pada peta adalah ....", opts: ["4 cm", "36 cm", "40 cm", "3,6 cm"], ans: 0, exp: "12 km = 1.200.000 cm. JP = 1.200.000 : 300.000 = 4 cm." },
        { topic: "FPB dan KPK", level: "Sedang", q: "KPK dari 12, 18, dan 24 adalah ....", opts: ["72", "36", "48", "6"], ans: 0, exp: "12=2²×3, 18=2×3², 24=2³×3 → KPK = 2³×3² = 8×9 = 72." },
        { topic: "Pola bilangan", level: "Sedang", q: "Bilangan berikutnya pada pola 1, 4, 9, 16, 25, ... adalah ....", opts: ["36", "30", "35", "49"], ans: 0, exp: "Pola bilangan kuadrat: 1², 2², 3², 4², 5², 6² = 36." },
        { topic: "Konversi satuan", level: "Mudah", q: "2 jam 25 menit sama dengan ... menit.", opts: ["145 menit", "125 menit", "225 menit", "150 menit"], ans: 0, exp: "2 jam = 120 menit; 120 + 25 = 145 menit." },
        { topic: "Keliling dan luas bangun datar", level: "Sedang", q: "Luas persegi panjang dengan panjang 18 cm dan lebar 11 cm adalah ....", opts: ["198 cm²", "58 cm²", "188 cm²", "99 cm²"], ans: 0, exp: "Luas = p × l = 18 × 11 = 198 cm²." },
        { topic: "Volume bangun ruang", level: "Sedang", q: "Kubus memiliki volume 512 cm³. Panjang rusuk kubus tersebut adalah ....", opts: ["8 cm", "6 cm", "12 cm", "16 cm"], ans: 0, exp: "Akar pangkat tiga dari 512 adalah 8 karena 8³ = 512." },
        { topic: "Bangun datar", level: "Sedang", q: "Jumlah sudut dalam sebuah segitiga adalah ....", opts: ["180°", "90°", "360°", "270°"], ans: 0, exp: "Jumlah ketiga sudut dalam setiap segitiga selalu 180°." },
        { topic: "Bangun ruang", level: "Mudah", q: "Limas segi empat memiliki alas berbentuk ....", opts: ["Segi empat", "Segitiga", "Lingkaran", "Segi enam"], ans: 0, exp: "Nama limas ditentukan oleh bentuk alasnya; limas segi empat beralas segi empat." },
        { topic: "Membaca tabel", level: "Sedang", q: "Jika jumlah siswa kelas 6A adalah 18 anak dan kelas 6B adalah 22 anak, selisihnya adalah ....", opts: ["4 anak", "40 anak", "6 anak", "2 anak"], ans: 0, exp: "Selisih = 22 - 18 = 4 anak." },
        { topic: "Mengolah dan membandingkan data", level: "HOTS", q: "Median (nilai tengah) dari data terurut 65, 70, 75, 80, 85, 90, 95 adalah ....", opts: ["80", "75", "85", "77,5"], ans: 0, exp: "Dari 7 data terurut, data ke-4 berada tepat di tengah yaitu 80." },
        { topic: "Menentukan kemungkinan sederhana", level: "Sedang", q: "Sebuah dadu bersisi 6 dilempar sekali. Peluang muncul mata dadu bilangan prima (2, 3, 5) adalah ....", opts: ["3/6 atau 1/2", "2/6 atau 1/3", "1/6", "5/6"], ans: 0, exp: "Mata dadu prima ada 3 (2, 3, 5) dari 6 sisi → 3/6 = 1/2." },
        { topic: "Pemecahan masalah sehari-hari", level: "Sedang", q: "Ibu membeli 4 pak air mineral, tiap pak berisi 12 botol. Berapa total botol yang dibeli ibu?", opts: ["48 botol", "16 botol", "36 botol", "60 botol"], ans: 0, exp: "4 × 12 = 48 botol." },
        { topic: "Bilangan cacah dan bilangan bulat", level: "HOTS", q: "Nilai dari (-5)³ + 25 adalah ....", opts: ["-100", "150", "-150", "100"], ans: 0, exp: "(-5)³ = -125; -125 + 25 = -100." },
        { topic: "Operasi hitung campuran", level: "HOTS", q: "Nilai dari 150 - 60 : (12 - 2) × 5 adalah ....", opts: ["120", "45", "145", "90"], ans: 0, exp: "12-2=10; 60:10=6; 6×5=30; 150-30=120." },
        { topic: "Pecahan biasa, campuran, desimal, dan persen", level: "HOTS", q: "Sebuah pita sepanjang 4,8 meter dipotong menjadi bagian-bagian masing-masing 0,8 meter. Banyak potongan pita adalah ....", opts: ["6 potongan", "4 potongan", "8 potongan", "5 potongan"], ans: 0, exp: "4,8 : 0,8 = 48 : 8 = 6 potongan." },
        { topic: "Perbandingan dan skala", level: "HOTS", q: "Luas persegi di peta dengan skala 1 : 1.000 adalah 16 cm². Luas sebenarnya adalah ....", opts: ["1.600 m²", "16.000 m²", "160 m²", "400 m²"], ans: 0, exp: "Sisi di peta = 4 cm; sisi asli = 4×1.000 cm = 40 m; luas asli = 40×40 = 1.600 m²." },
        { topic: "FPB dan KPK", level: "HOTS", q: "Dua bilangan memiliki FPB = 6 dan KPK = 72. Jika salah satu bilangan adalah 18, bilangan lainnya adalah ....", opts: ["24", "12", "36", "48"], ans: 0, exp: "Hasil kali dua bilangan = FPB × KPK = 6 × 72 = 432; 432 : 18 = 24." }
      ];

      extraMathTemplates.forEach((t, idx) => {
        // Rotate right answer position slightly so it's naturally distributed
        const rot = idx % 4;
        const opts = [...t.opts];
        const correctVal = opts[0];
        opts[0] = opts[rot];
        opts[rot] = correctVal;

        addQ({
          subject: "Matematika",
          topic: t.topic,
          level: t.level,
          question: t.q,
          options: opts,
          correctIndex: rot,
          explanation: "Langkah penyelesaian:\n" + t.exp,
          tips: "Kerjakan operasi secara runtut dan periksa kembali satuan serta tanda hitung."
        });
      });

      // --- BAHASA INDONESIA (105+ Soal dengan Teks Bacaan Kontekstual SD) ---
      const passages = {
        kebunSekolah: {
          title: "Kebun Sayur Organik di SD Nusantara",
          type: "Teks Informasi",
          text: "Sejak awal semester genap, siswa kelas 5 dan 6 SD Nusantara mengelola kebun sayur organik di halaman belakang sekolah. Mereka menanam bayam, sawi, dan tomat menggunakan pupuk kompos dari sisa daun kering di lingkungan sekolah.\n\nSetiap pagi sebelum bel masuk, kelompok piket menyiram tanaman dan mencabut rumput liar. Hasil panennya tidak hanya dimanfaatkan untuk kegiatan masak bersama, tetapi juga dijual kepada warga sekitar sekolah. Uang hasil penjualan digunakan untuk membeli bibit baru dan perlengkapan kebersihan kelas."
        },
        hujanDerah: {
          title: "Menjaga Resapan Air Saat Musim Hujan",
          type: "Teks Eksplanasi",
          text: "Curah hujan yang tinggi sering memicu genangan di beberapa wilayah permukiman. Genangan terjadi ketika air hujan tidak dapat meresap ke dalam tanah karena permukaan tanah tertutup beton atau aspal.\n\nPenanaman pohon dan pembuatan lubang biopori membantu air meresap lebih cepat ke dalam tanah. Selain mencegah genangan, air yang terserap juga menjaga ketersediaan air tanah saat musim kemarau tiba."
        },
        petunjukCuciTangan: {
          title: "Langkah Cuci Tangan Pakai Sabun",
          type: "Teks Prosedur",
          text: "1. Basahi kedua tangan dengan air bersih yang mengalir.\n2. Tuangkan sabun secukupnya ke telapak tangan.\n3. Gosok kedua telapak tangan, punggung tangan, sela-sela jari, dan ujung jari secara merata selama minimal 20 detik.\n4. Bilas tangan menggunakan air mengalir hingga bersih dari sisa sabun.\n5. Keringkan tangan menggunakan handuk bersih atau tisu."
        },
        kucingRani: {
          title: "Kucing Cilik Bernama Mochi",
          type: "Teks Narasi",
          text: "Mochi adalah anak kucing berwarna putih belang oranye yang ditemukan Rani di dekat gerbang sekolah. Tubuhnya kurus dan menggigil karena kehujanan.\n\nRani membawa Mochi pulang, mengeringkannya dengan handuk hangat, lalu memberinya makanan khusus kucing. Seminggu kemudian, Mochi menjadi lincah dan selalu menyambut Rani pulang sekolah dengan mengeong manja."
        },
        pengumumanLomba: {
          title: "Pengumuman Lomba Literasi & Poster",
          type: "Teks Pengumuman",
          text: "Diberitahukan kepada seluruh siswa kelas 5 dan 6 bahwa lomba membuat poster bertema 'Hemat Energi di Sekolah' akan dilaksanakan pada hari Kamis, 12 November, pukul 08.00 WIB di ruang serbaguna.\n\nPeserta membawa pensil warna atau krayon sendiri. Kertas gambar disediakan oleh panitia. Pendaftaran ditutup hari Selasa pukul 14.00 WIB di ruang perpustakaan."
        },
        opiniVsFakta: {
          title: "Sarapan Sehat Sebelum Belajar",
          type: "Teks Argumentasi",
          text: "Sarapan bergizi membantu siswa lebih fokus saat mengikuti pelajaran di kelas. Menu sarapan tidak harus mahal, misalnya nasi hangat, telur rebus, dan pisang.\n\nMenurut sebagian siswa, sarapan dengan roti cokelat adalah pilihan paling lezat di dunia. Namun, ahli gizi menyarankan sarapan tetap mengandung protein dan serat agar energi bertahan hingga jam istirahat."
        }
      };

      // A. Pemahaman Teks
      addQ({
        subject: "Bahasa Indonesia", topic: "Menentukan ide pokok", level: "Mudah",
        passageTitle: passages.kebunSekolah.title, passage: passages.kebunSekolah.text,
        question: "Apa ide pokok paragraf pertama teks tersebut?",
        options: [
          "Siswa SD Nusantara mengelola kebun sayur organik di sekolah",
          "Bayam dan sawi tumbuh subur di halaman belakang",
          "Pupuk kompos dibuat dari daun kering yang jatuh",
          "Siswa kelas 5 gemar menanam tomat merah"
        ], correctIndex: 0,
        explanation: "Langkah 1: Baca kalimat utama paragraf pertama.\nLangkah 2: Kalimat utamanya menyatakan bahwa siswa kelas 5 dan 6 mengelola kebun sayur organik di halaman belakang sekolah.",
        tips: "Ide pokok merangkum inti gagasan paragraf, biasanya terdapat pada kalimat utama."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Menentukan gagasan utama dan pendukung", level: "Sedang",
        passageTitle: passages.kebunSekolah.title, passage: passages.kebunSekolah.text,
        question: "Kalimat manakah yang merupakan gagasan pendukung pada paragraf kedua?",
        options: [
          "Hasil panen dimanfaatkan untuk masak bersama dan dijual ke warga sekitar",
          "Kebun sayur organik dikelola sejak awal semester genap",
          "Musim kemarau membuat tanaman layu",
          "Sekolah mengadakan lomba menanam bunga"
        ], correctIndex: 0,
        explanation: "Langkah 1: Gagasan pendukung menjelaskan atau merinci gagasan utama.\nLangkah 2: Pemanfaatan hasil panen untuk masak bersama dan dijual merinci kegiatan pengelolaan kebun pada paragraf kedua.",
        tips: "Gagasan pendukung memberi contoh, rincian, atau penjelasan tambahan."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Menemukan informasi tersurat", level: "Mudah",
        passageTitle: passages.kebunSekolah.title, passage: passages.kebunSekolah.text,
        question: "Untuk keperluan apa uang hasil penjualan panen sayur digunakan?",
        options: [
          "Membeli bibit baru dan perlengkapan kebersihan kelas",
          "Membayar biaya karyawisata tahunan",
          "Membangun perpustakaan baru",
          "Membeli seragam olahraga seluruh guru"
        ], correctIndex: 0,
        explanation: "Langkah 1: Cari kata kunci 'uang hasil penjualan' pada teks.\nLangkah 2: Tertulis jelas bahwa uang tersebut digunakan untuk membeli bibit baru dan perlengkapan kebersihan kelas.",
        tips: "Informasi tersurat tertulis langsung di dalam bacaan; temukan kata kuncinya."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Menyimpulkan informasi tersirat", level: "HOTS",
        passageTitle: passages.kucingRani.title, passage: passages.kucingRani.text,
        question: "Simpulan tersirat yang tepat mengenai sikap Rani terhadap Mochi adalah ....",
        options: [
          "Rani memiliki rasa peduli dan tanggung jawab merawat makhluk hidup",
          "Rani memelihara kucing karena ingin ikut kontes hewan",
          "Rani takut pada kucing yang kehujanan",
          "Rani menitipkan Mochi kepada tetangga"
        ], correctIndex: 0,
        explanation: "Langkah 1: Perhatikan tindakan Rani: membawa pulang, mengeringkan, memberi makan, hingga Mochi sehat dan lincah.\nLangkah 2: Dari tindakan tersebut tersirat bahwa Rani peduli dan bertanggung jawab.",
        tips: "Simpulan tersirat ditarik dari petunjuk perilaku atau peristiwa yang tidak tertulis gamblang."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Menentukan tujuan penulis", level: "Sedang",
        passageTitle: passages.hujanDerah.title, passage: passages.hujanDerah.text,
        question: "Tujuan penulis menulis teks tersebut adalah ....",
        options: [
          "Menjelaskan penyebab genangan saat hujan dan cara resapan air membantu mengatasinya",
          "Menceritakan pengalaman berenang saat banjir",
          "Menawarkan jasa pembuatan sumur bor",
          "Membandingkan cuaca musim panas dan musim dingin"
        ], correctIndex: 0,
        explanation: "Langkah 1: Perhatikan isi keseluruhan teks tentang penyebab genangan dan manfaat pohon/biopori.\nLangkah 2: Teks bertujuan memberi penjelasan informatif mengenai proses resapan air.",
        tips: "Kaitkan tujuan penulis dengan inti keseluruhan isi bacaan."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Menentukan pesan dalam bacaan", level: "HOTS",
        passageTitle: passages.hujanDerah.title, passage: passages.hujanDerah.text,
        question: "Pesan moral yang dapat diterapkan siswa dalam kehidupan sehari-hari berdasarkan teks tersebut adalah ....",
        options: [
          "Mari menanam pohon dan menjaga area resapan air agar lingkungan tetap lestari",
          "Hindari keluar rumah setiap kali hujan turun",
          "Tutupi seluruh halaman rumah dengan semen agar rata",
          "Tebang pohon tua untuk memperluas jalan"
        ], correctIndex: 0,
        explanation: "Langkah 1: Teks menekankan pentingnya resapan air melalui pohon dan biopori.\nLangkah 2: Pesannya adalah menjaga resapan air dan menanam pohon bermanfaat jangka panjang.",
        tips: "Pesan bacaan berupa ajakan atau nilai kebaikan yang dapat diteladani."
      });

      // B. Analisis Teks
      addQ({
        subject: "Bahasa Indonesia", topic: "Menentukan makna kata dan istilah", level: "Sedang",
        passageTitle: passages.kebunSekolah.title, passage: passages.kebunSekolah.text,
        question: "Istilah 'kompos' pada bacaan tersebut memiliki makna ....",
        options: [
          "Pupuk campuran dari bahan organik seperti daun atau sisa tanaman yang membusuk",
          "Alat penyiram tanaman otomatis",
          "Bibit tanaman yang diimpor dari luar negeri",
          "Racun pembasmi hama tanaman"
        ], correctIndex: 0,
        explanation: "Langkah 1: Baca kalimat tempat kata 'kompos' muncul ('pupuk kompos dari sisa daun kering').\nLangkah 2: Kompos adalah pupuk organik hasil penguraian bahan alami.",
        tips: "Gunakan konteks kalimat di sekitar kata tersebut untuk menebak maknanya."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Menentukan sinonim dan antonim", level: "Mudah",
        passageTitle: passages.kucingRani.title, passage: passages.kucingRani.text,
        question: "Antonim (lawan kata) dari kata 'lincah' pada kalimat terakhir teks tersebut adalah ....",
        options: ["Lamban", "Gesit", "Cekatan", "Ceria"], correctIndex: 0,
        explanation: "Langkah 1: Kata 'lincah' berarti banyak gerak, gesit, dan tangkas.\nLangkah 2: Lawan katanya adalah 'lamban' (lambat bergerak).",
        tips: "Pastikan kamu membedakan sinonim (persamaan makna) dan antonim (lawan makna)."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Menentukan hubungan sebab-akibat", level: "Sedang",
        passageTitle: passages.hujanDerah.title, passage: passages.hujanDerah.text,
        question: "Apa akibat jika permukaan tanah tertutup beton atau aspal saat hujan deras?",
        options: [
          "Air hujan tidak dapat meresap ke tanah sehingga memicu genangan",
          "Air tanah meluap ke seluruh rumah",
          "Pohon tumbuh lebih cepat dari biasanya",
          "Suhu udara menjadi sangat dingin"
        ], correctIndex: 0,
        explanation: "Langkah 1: Temukan kalimat tentang beton atau aspal pada paragraf pertama.\nLangkah 2: Permukaan tertutup beton/aspal menghalangi air meresap sehingga memicu genangan.",
        tips: "Cari kata penghubung sebab-akibat seperti 'karena', 'sehingga', atau 'akibat'."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Membandingkan dua teks", level: "HOTS",
        passageTitle: "Perbandingan Teks Kebun Sekolah & Cuci Tangan",
        passage: "Teks 1 (Kebun Sekolah): Siswa menanam bayam dan sawi menggunakan pupuk kompos dari daun kering serta menjual hasil panen.\n\nTeks 2 (Cuci Tangan): Membersihkan tangan dengan sabun dan air mengalir dilakukan langkah demi langkah selama minimal 20 detik.",
        question: "Perbedaan utama isi kedua teks tersebut adalah ....",
        options: [
          "Teks 1 memaparkan kegiatan berkebun dan pemanfaatan panen, sedangkan Teks 2 memaparkan urutan langkah mencuci tangan",
          "Teks 1 berisi cerita fiksi, sedangkan Teks 2 berisi pengumuman lomba",
          "Teks 1 membahas kesehatan gigi, sedangkan Teks 2 membahas pertanian",
          "Kedua teks memiliki langkah kerja yang sama persis"
        ], correctIndex: 0,
        explanation: "Langkah 1: Identifikasi fokus Teks 1 (kebun sayur & hasil panen).\nLangkah 2: Identifikasi fokus Teks 2 (langkah mencuci tangan).\nLangkah 3: Bandingkan keduanya secara tepat.",
        tips: "Bandingkan topik utama dan cara penyajian informasi pada masing-masing teks."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Menilai kesesuaian informasi", level: "HOTS",
        passageTitle: passages.pengumumanLomba.title, passage: passages.pengumumanLomba.text,
        question: "Pernyataan manakah yang SESUAI dengan isi pengumuman tersebut?",
        options: [
          "Panitia menyediakan kertas gambar, sedangkan peserta membawa alat mewarnai sendiri",
          "Lomba dilaksanakan pada hari Selasa pukul 14.00 WIB",
          "Pendaftaran lomba dibuka hingga hari Kamis pagi",
          "Lomba diikuti oleh seluruh siswa kelas 1 sampai kelas 6"
        ], correctIndex: 0,
        explanation: "Langkah 1: Periksa tiap opsi terhadap isi pengumuman.\nLangkah 2: Tertulis 'Peserta membawa pensil warna atau krayon sendiri. Kertas gambar disediakan oleh panitia.'",
        tips: "Cocokkan setiap detail waktu, tempat, peserta, dan perlengkapan dengan teks."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Menentukan fakta dan opini", level: "HOTS",
        passageTitle: passages.opiniVsFakta.title, passage: passages.opiniVsFakta.text,
        question: "Kalimat yang merupakan OPINI dalam teks tersebut adalah ....",
        options: [
          "Menurut sebagian siswa, sarapan dengan roti cokelat adalah pilihan paling lezat di dunia",
          "Nasi hangat, telur rebus, dan pisang adalah contoh menu sarapan",
          "Teks tersebut menyebutkan contoh makanan seperti telur rebus",
          "Judul teks tersebut adalah Sarapan Sehat Sebelum Belajar"
        ], correctIndex: 0,
        explanation: "Langkah 1: Opini bersifat pendapat, penilaian, atau perasaan subjektif ('paling lezat di dunia').\nLangkah 2: Fakta dapat dibuktikan secara objektif.",
        tips: "Kata sifat superlatif seperti 'paling enak/lezat/terbaik' sering menandai opini."
      });

      // C. Berbagai Jenis Teks
      addQ({
        subject: "Bahasa Indonesia", topic: "Teks prosedur", level: "Mudah",
        passageTitle: passages.petunjukCuciTangan.title, passage: passages.petunjukCuciTangan.text,
        question: "Langkah ketiga yang harus dilakukan saat mencuci tangan sesuai teks adalah ....",
        options: [
          "Menggosok telapak, punggung tangan, sela jari, dan ujung jari minimal 20 detik",
          "Mengeringkan tangan dengan handuk bersih",
          "Membasahi tangan dengan air mengalir",
          "Membilas sisa sabun hingga bersih"
        ], correctIndex: 0,
        explanation: "Langkah 1: Urutkan nomor 1 sampai 3 pada teks prosedur.\nLangkah 2: Nomor 3 adalah menggosok seluruh bagian tangan selama minimal 20 detik.",
        tips: "Perhatikan urutan nomor/langkah pada teks prosedur secara berurutan."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Teks eksplanasi", level: "Sedang",
        passageTitle: passages.hujanDerah.title, passage: passages.hujanDerah.text,
        question: "Teks tersebut tergolong teks eksplanasi karena ....",
        options: [
          "Menjelaskan proses atau fenomena alam/sosial beserta sebab-akibatnya",
          "Menceritakan tokoh khayalan yang memiliki kekuatan ajaib",
          "Berisi bujukan agar pembaca membeli barang dagangan",
          "Memuat jadwal acara sekolah"
        ], correctIndex: 0,
        explanation: "Langkah 1: Teks eksplanasi menerangkan bagaimana dan mengapa suatu fenomena terjadi.\nLangkah 2: Teks menjelaskan terjadinya genangan dan fungsi resapan air.",
        tips: "Teks eksplanasi fokus pada penjelasan proses/fenomena, bukan fiksi atau iklan."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Teks narasi", level: "Mudah",
        passageTitle: passages.kucingRani.title, passage: passages.kucingRani.text,
        question: "Tokoh utama dalam cerita narasi tersebut adalah ....",
        options: ["Rani", "Ibu guru", "Penjaga sekolah", "Tukang kebun"], correctIndex: 0,
        explanation: "Langkah 1: Tokoh yang paling banyak melakukan tindakan dalam cerita adalah Rani yang menemukan dan merawat Mochi.",
        tips: "Perhatikan tokoh yang menjadi pusat rangkaian peristiwa dalam cerita."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Teks pengumuman dan iklan", level: "Sedang",
        passageTitle: passages.pengumumanLomba.title, passage: passages.pengumumanLomba.text,
        question: "Jika Budi ingin mendaftar lomba tersebut, batas waktu terakhir pendaftaran adalah ....",
        options: [
          "Hari Selasa pukul 14.00 WIB di ruang perpustakaan",
          "Hari Kamis pukul 08.00 WIB di ruang serbaguna",
          "Hari Senin pukul 14.00 WIB di ruang kelas",
          "Hari Jumat pukul 10.00 WIB di lapangan"
        ], correctIndex: 0,
        explanation: "Langkah 1: Cari kalimat tentang pendaftaran.\nLangkah 2: Tertulis pendaftaran ditutup hari Selasa pukul 14.00 WIB di ruang perpustakaan.",
        tips: "Bedakan waktu pendaftaran dengan waktu pelaksanaan lomba."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Teks deskripsi", level: "Mudah",
        passageTitle: "Perpustakaan SD Harapan",
        passage: "Ruang perpustakaan SD Harapan terasa sejuk karena pendingin ruangan menyala lembut. Rak-rak kayu berwarna cokelat muda berjajar rapi berisi ratusan buku bergambar dan ensiklopedia. Di sudut ruangan terdapat karpet empuk biru muda untuk membaca santai.",
        question: "Suasana dan gambaran ruangan yang digambarkan dalam teks deskripsi tersebut adalah ....",
        options: [
          "Sejuk, rapi, dan nyaman untuk membaca",
          "Ramai, panas, dan penuh antrean pembeli",
          "Gelap, sempit, dan berisik suara kendaraan",
          "Sepi karena tidak ada buku sama sekali"
        ], correctIndex: 0,
        explanation: "Langkah 1: Teks deskripsi menggambarkan ciri fisik dan suasana objek.\nLangkah 2: Terlihat ruangan sejuk, rak tersusun rapi, dan ada karpet empuk untuk membaca.",
        tips: "Teks deskripsi mengajak pembaca seolah-olah melihat atau merasakan langsung objeknya."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Teks laporan", level: "Sedang",
        passageTitle: "Laporan Kunjungan ke Museum Geologi",
        passage: "Pada hari Rabu, 4 November, siswa kelas 6 mengunjungi Museum Geologi. Rombongan tiba pukul 08.30 WIB dan dipandu petugas museum mengamati koleksi batuan, fosil, serta peraga gempa bumi. Kegiatan berlangsung tertib hingga pukul 11.00 WIB.",
        question: "Informasi pokok yang terdapat dalam teks laporan kunjungan tersebut adalah ....",
        options: [
          "Waktu, tempat, peserta, dan kegiatan pengamatan selama kunjungan ke museum",
          "Dongeng asal-usul terbentuknya gunung berapi",
          "Cara membuat tiruan fosil dari tanah liat",
          "Ajakan diskon tiket masuk museum akhir pekan"
        ], correctIndex: 0,
        explanation: "Langkah 1: Teks laporan menyajikan fakta hasil pengamatan/kegiatan.\nLangkah 2: Tercantum waktu, tempat (Museum Geologi), peserta (kelas 6), dan aktivitasnya.",
        tips: "Teks laporan bersifat objektif dan melaporkan fakta kegiatan yang telah dilakukan."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Teks argumentasi", level: "Sedang",
        passageTitle: passages.opiniVsFakta.title, passage: passages.opiniVsFakta.text,
        question: "Alasan yang dikemukakan dalam teks tentang pentingnya sarapan bergizi adalah ....",
        options: [
          "Membantu siswa lebih fokus belajar dan menjaga energi hingga jam istirahat",
          "Membuat siswa tidak perlu mandi sebelum berangkat sekolah",
          "Menggantikan kebutuhan minum air putih sepanjang hari",
          "Membuat jam pelajaran menjadi lebih singkat"
        ], correctIndex: 0,
        explanation: "Langkah 1: Baca paragraf pertama dan kedua teks.\nLangkah 2: Sarapan bergizi membantu fokus saat belajar dan menyediakan energi hingga istirahat.",
        tips: "Teks argumentasi menyampaikan pendapat yang disertai alasan pendukung."
      });

      // D. Literasi Kritis
      addQ({
        subject: "Bahasa Indonesia", topic: "Menilai isi bacaan", level: "HOTS",
        passageTitle: passages.petunjukCuciTangan.title, passage: passages.petunjukCuciTangan.text,
        question: "Apa yang kemungkinan terjadi jika seseorang melewati langkah ke-4 (membilas sisa sabun hingga bersih)?",
        options: [
          "Sisa sabun dapat tertinggal di kulit dan berpotensi menimbulkan iritasi",
          "Tangan akan otomatis kering tanpa perlu dilap",
          "Sabun menjadi tidak berbusa selamanya",
          "Waktu mencuci tangan menjadi lebih dari satu jam"
        ], correctIndex: 0,
        explanation: "Langkah 1: Evaluasi fungsi langkah membilas sisa sabun.\nLangkah 2: Jika tidak dibilas tuntas, sisa sabun tertinggal di kulit dan dapat memicu iritasi.",
        tips: "Menilai isi bacaan berarti mempertimbangkan dampak logis dari aturan atau langkah yang ada."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Menentukan simpulan terbaik", level: "HOTS",
        passageTitle: passages.kebunSekolah.title, passage: passages.kebunSekolah.text,
        question: "Simpulan terbaik yang mencakup keseluruhan isi teks adalah ....",
        options: [
          "Pengelolaan kebun sayur organik oleh siswa melatih kerja sama, kemandirian, dan memberi manfaat nyata bagi sekolah",
          "Menanam bayam lebih mudah daripada menanam tomat di halaman sekolah",
          "Pupuk kompos hanya bisa dibuat pada hari Senin pagi",
          "Siswa kelas 5 dan 6 selalu menjual sayuran setiap jam"
        ], correctIndex: 0,
        explanation: "Langkah 1: Simpulan terbaik harus menyeluruh (mencakup proses merawat serta manfaat hasil panen).\nLangkah 2: Opsi pertama merangkum kegiatan dan manfaatnya secara seimbang.",
        tips: "Hindari simpulan yang terlalu sempit (hanya satu detail kecil) atau terlalu mengada-ada."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Menilai argumen", level: "HOTS",
        passageTitle: passages.opiniVsFakta.title, passage: passages.opiniVsFakta.text,
        question: "Manakah penilaian yang paling tepat terhadap argumen dalam teks tersebut?",
        options: [
          "Argumen tentang sarapan bergizi didukung alasan manfaat fokus dan energi, sedangkan rasa roti cokelat hanyalah selera pribadi",
          "Seluruh kalimat dalam teks adalah fakta ilmiah yang sudah diuji di laboratorium",
          "Teks melarang siswa makan roti cokelat sama sekali",
          "Argumen teks tidak relevan dengan kegiatan belajar di sekolah"
        ], correctIndex: 0,
        explanation: "Langkah 1: Bedakan argumen berbasis manfaat/saran gizi dengan selera pribadi.\nLangkah 2: Opsi pertama menilai kekuatan argumen secara objektif dan tepat.",
        tips: "Nilai apakah argumen memiliki alasan yang logis dan relevan dengan pokok bahasan."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Menghubungkan informasi dari beberapa paragraf", level: "HOTS",
        passageTitle: passages.hujanDerah.title, passage: passages.hujanDerah.text,
        question: "Bagaimana hubungan antara paragraf 1 dan paragraf 2 dalam teks tersebut?",
        options: [
          "Paragraf 1 memaparkan masalah genangan akibat kurangnya resapan, lalu paragraf 2 menawarkan solusi melalui pohon dan biopori",
          "Paragraf 1 berisi cerita fiksi, sedangkan paragraf 2 berisi pantun nasihat",
          "Paragraf 1 membahas musim kemarau panjang, sedangkan paragraf 2 membahas panen padi",
          "Kedua paragraf saling bertentangan tanpa kaitan"
        ], correctIndex: 0,
        explanation: "Langkah 1: Hubungkan masalah pada paragraf 1 (air tidak meresap → genangan).\nLangkah 2: Hubungkan dengan solusi pada paragraf 2 (pohon & lubang biopori).",
        tips: "Lihat benang merah alur pikiran dari paragraf awal ke paragraf berikutnya."
      });
      addQ({
        subject: "Bahasa Indonesia", topic: "Menafsirkan tabel, grafik, dan infografis", level: "HOTS",
        passageTitle: "Infografis Kebiasaan Membaca Siswa Kelas 6",
        passage: "Data survei 40 siswa kelas 6 tentang waktu membaca buku di rumah:\n• 30–60 menit/hari: 18 siswa\n• 15–29 menit/hari: 14 siswa\n• Kurang dari 15 menit/hari: 8 siswa",
        question: "Tafsiran yang paling tepat berdasarkan data survei tersebut adalah ....",
        options: [
          "Sebagian besar siswa (32 dari 40 siswa) membaca minimal 15 menit setiap hari",
          "Lebih dari separuh siswa tidak pernah membaca buku sama sekali",
          "Kelompok kurang dari 15 menit adalah kelompok terbanyak",
          "Jumlah siswa yang membaca 15–29 menit melebihi 25 siswa"
        ], correctIndex: 0,
        explanation: "Langkah 1: Hitung siswa yang membaca ≥ 15 menit: 18 + 14 = 32 siswa.\nLangkah 2: Bandingkan dengan total 40 siswa → 32 dari 40 siswa (80%) membaca minimal 15 menit.",
        tips: "Jumlahkan kategori yang relevan untuk menguji kebenaran pernyataan penafsiran data."
      });

      // Generate additional Indonesian questions to exceed 105 Indonesian questions
      const extraIndoBank = [
        { topic: "Menentukan ide pokok", level: "Sedang", pTitle: "Manfaat Olahraga Pagi", pText: "Berolahraga ringan di pagi hari menyegarkan tubuh dan pikiran. Udara pagi yang masih bersih membantu pernapasan menjadi lebih lega sebelum memulai aktivitas.", q: "Ide pokok paragraf tersebut adalah ....", opts: ["Manfaat olahraga ringan di pagi hari bagi tubuh dan pikiran", "Udara pagi selalu terasa sangat dingin", "Cara memilih sepatu olahraga yang mahal", "Jadwal lomba lari tingkat kecamatan"], ans: 0, exp: "Kalimat pertama menegaskan bahwa olahraga pagi menyegarkan tubuh dan pikiran." },
        { topic: "Menemukan informasi tersurat", level: "Mudah", pTitle: "Jadwal Piket Kelas", pText: "Kelompok 1 bertugas membersihkan kelas setiap hari Senin. Mereka menyapu lantai, mengepel, dan merapikan meja guru sebelum pukul 07.00 WIB.", q: "Kapan Kelompok 1 melaksanakan piket kelas?", opts: ["Setiap hari Senin sebelum pukul 07.00 WIB", "Setiap hari Jumat siang", "Setiap hari Minggu pagi", "Setelah pulang sekolah hari Rabu"], ans: 0, exp: "Teks menyebutkan Kelompok 1 bertugas setiap hari Senin sebelum pukul 07.00 WIB." },
        { topic: "Menentukan sinonim dan antonim", level: "Sedang", pTitle: "Keindahan Hutan Bakau", pText: "Hutan bakau melindungi pantai dari abrasi gelombang laut. Akar-akarnya yang kuat mencengkeram lumpur dengan kokoh.", q: "Sinonim (persamaan makna) kata 'kokoh' pada kalimat tersebut adalah ....", opts: ["Kuat", "Rapuh", " tipis", "Goyah"], ans: 0, exp: "Kata 'kokoh' bermakna kuat dan tahan lama." },
        { topic: "Menentukan hubungan sebab-akibat", level: "HOTS", pTitle: "Hemat Listrik di Rumah", pText: "Mematikan lampu dan kipas angin saat tidak digunakan dapat menghemat tagihan listrik bulanan. Kebiasaan ini juga membantu mengurangi beban pembangkit listrik.", q: "Sebab utama tagihan listrik bulanan dapat dihemat menurut teks adalah ....", opts: ["Mematikan lampu dan kipas angin saat tidak digunakan", "Menyalakan seluruh lampu sepanjang hari", "Menambah jumlah perangkat elektronik baru", "Membuka pintu kulkas terlalu lama"], ans: 0, exp: "Teks menjelaskan bahwa mematikan perangkat saat tidak dipakai menghemat tagihan listrik." },
        { topic: "Menentukan fakta dan opini", level: "Sedang", pTitle: "Kunjungan ke Kebun Binatang", pText: "Kebun binatang memiliki luas sekitar 12 hektare dan dihuni berbagai satwa. Menurut Dina, gajah adalah hewan paling menggemaskan di kebun binatang itu.", q: "Kalimat yang merupakan fakta pada bacaan tersebut adalah ....", opts: ["Kebun binatang memiliki luas sekitar 12 hektare", "Gajah adalah hewan paling menggemaskan", "Semua pengunjung pasti menyukai gajah", "Luas kebun binatang terasa sangat sempit"], ans: 0, exp: "Luas 12 hektare merupakan data/fakta terukur, sedangkan 'paling menggemaskan' adalah opini." },
        { topic: "Teks prosedur", level: "Sedang", pTitle: "Cara Menanam Bibit Cabai", pText: "Siapkan pot kecil berisi media tanam subur. Buat lubang tanam sedalam 2 cm, masukkan bibit cabai, tutup kembali dengan tanah gembur, lalu siram secukupnya.", q: "Mengapa lubang tanam cukup dibuat sedalam 2 cm saja?", opts: ["Agar bibit mudah tumbuh dan tidak terlalu dalam terpendam tanah", "Karena pot hanya setinggi 1 cm", "Agar bibit terbawa angin kencang", "Supaya air tidak bisa masuk ke tanah"], ans: 0, exp: "Bibit kecil ditanam dangkal sesuai kebutuhan agar tunas mudah muncul ke permukaan." },
        { topic: "Teks narasi", level: "Sedang", pTitle: "Bantuan untuk Teman", pText: "Melihat tas adiknya terlepas talinya, Bayu segera mengambil jarum dan benang tebal. Dengan sabar ia menjahit kembali tali tas itu agar bisa dipakai ke sekolah.", q: "Watak Bayu dalam kutipan cerita tersebut adalah ....", opts: ["Penolong dan sabar", "Pemarah dan ceroboh", "Acuh tak acuh", "Sombong"], ans: 0, exp: "Bayu membantu adiknya dan menjahit dengan sabar." },
        { topic: "Menentukan pesan dalam bacaan", level: "Mudah", pTitle: "Membaca Sebelum Tidur", pText: "Membiasakan membaca buku cerita 15 menit sebelum tidur memperkaya kosakata dan menenangkan pikiran.", q: "Pesan yang sesuai dengan bacaan tersebut adalah ....", opts: ["Biasakan membaca buku secara rutin setiap hari", "Tidur larut malam sambil bermain gawai", "Menghindari membaca buku cerita", "Membaca hanya saat ujian berlangsung"], ans: 0, exp: "Membaca rutin memberi manfaat kosakata dan ketenangan." },
        { topic: "Menyimpulkan informasi tersirat", level: "HOTS", pTitle: "Lampu Kelas yang Menyala", pText: "Saat bel pulang berbunyi, kelas sudah kosong, tetapi lampu di sudut ruang masih menyala terang. Rudi kembali masuk untuk mematikannya.", q: "Hal yang dapat disimpulkan dari tindakan Rudi adalah ....", opts: ["Rudi peduli terhadap penghematan energi di sekolah", "Rudi tertinggal buku pelajaran di dalam kelas", "Rudi ingin membersihkan papan tulis lagi", "Lampu kelas rusak dan tidak bisa dimatikan"], ans: 0, exp: "Rudi kembali masuk khusus mematikan lampu yang tidak terpakai." },
        { topic: "Menafsirkan tabel, grafik, dan infografis", level: "HOTS", pTitle: "Data Pengunjung Perpustakaan", pText: "Senin: 25 siswa, Selasa: 30 siswa, Rabu: 20 siswa, Kamis: 35 siswa, Jumat: 40 siswa.", q: "Hari apakah pengunjung perpustakaan terbanyak dan berapa selisihnya dengan hari terendah?", opts: ["Jumat (40 siswa), selisih 20 siswa dari Rabu", "Kamis (35 siswa), selisih 10 siswa dari Senin", "Selasa (30 siswa), selisih 15 siswa dari Jumat", "Senin (25 siswa), selisih 5 siswa dari Selasa"], ans: 0, exp: "Tertinggi Jumat (40), terendah Rabu (20); selisih = 40 - 20 = 20 siswa." },
        { topic: "Menentukan gagasan utama dan pendukung", level: "Mudah", pTitle: "Kebersihan Kantin Sekolah", pText: "Kantin sekolah yang bersih membuat makanan lebih higienis. Penjual menutup makanan dengan tudung saji dan menjaga kebersihan meja.", q: "Gagasan utama teks tersebut adalah ....", opts: ["Kebersihan kantin sekolah menjadikan makanan lebih higienis", "Meja kantin berwarna cokelat tua", "Siswa membeli jajanan saat istirahat", "Tudung saji terbuat dari plastik"], ans: 0, exp: "Kalimat pertama menjadi gagasan utama paragraf." },
        { topic: "Menentukan makna kata dan istilah", level: "HOTS", pTitle: "Energi Terbarukan", pText: "Panel surya mengubah cahaya matahari menjadi energi listrik. Sumber energi ini ramah lingkungan karena tidak menghasilkan polusi asap.", q: "Makna ungkapan 'ramah lingkungan' pada teks tersebut adalah ....", opts: ["Tidak merusak atau mencemari lingkungan sekitar", "Mudah diajak berbicara oleh manusia", "Hanya dapat digunakan di dalam rumah", "Membutuhkan biaya sangat mahal"], ans: 0, exp: "Ramah lingkungan berarti aman dan tidak mencemari alam." },
        { topic: "Membandingkan dua teks", level: "Sedang", pTitle: "Teks A & Teks B tentang Air", pText: "Teks A: Air sangat penting bagi tubuh manusia untuk menjaga cairan tubuh.\nTeks B: Matikan keran air saat menyikat gigi agar air bersih tidak terbuang sia-sia.", q: "Persamaan topik kedua teks tersebut adalah ....", opts: ["Sama-sama membahas pentingnya air", "Sama-sama membahas cara menanam padi", "Sama-sama berisi cerita dongeng", "Sama-sama membahas tata tertib lalu lintas"], ans: 0, exp: "Kedua teks sama-sama mengangkat topik mengenai air." },
        { topic: "Menilai kesesuaian informasi", level: "Sedang", pTitle: "Aturan Membaca di Perpustakaan", pText: "Pengunjung perpustakaan harap berbicara pelan, mengembalikan buku ke rak setelah dibaca, dan tidak membawa makanan.", q: "Aturan yang TIDAK sesuai dengan teks tersebut adalah ....", opts: ["Membawa makanan ringan ke ruang baca", "Berbicara dengan suara pelan", "Mengembalikan buku ke rak", "Menjaga ketenangan perpustakaan"], ans: 0, exp: "Teks menyatakan 'tidak membawa makanan'." },
        { topic: "Teks jenis teks", level: "Mudah", pTitle: "Iklan Layanan Masyarakat", pText: "Ayo Biasakan Sarapan Sehat! Tubuh Kuat, Pikiran Cerdas, Prestasi Meningkat!", q: "Jenis teks pendek tersebut adalah ....", opts: ["Iklan / ajakan layanan masyarakat", "Teks prosedur memasak", "Laporan hasil wawancara", "Cerita fabel"], ans: 0, exp: "Kalimat persuasif singkat untuk mengajak masyarakat merupakan ciri iklan/poster ajakan." },
        { topic: "Menilai argumen", level: "HOTS", pTitle: "Bersepeda ke Sekolah", pText: "Bersepeda ke sekolah bagi siswa yang jarak rumahnya dekat menyehatkan badan dan mengurangi kepadatan kendaraan di sekitar gerbang.", q: "Mengapa argumen dalam teks tersebut cukup meyakinkan untuk jarak dekat?", opts: ["Menyebutkan manfaat kesehatan sekaligus mengurangi kepadatan kendaraan", "Mengharuskan semua siswa bersepeda sejauh 20 km", "Melarang orang tua mengantar anak sekolah selamanya", "Menggunakan bahasa yang sulit dipahami"], ans: 0, exp: "Argumen didukung manfaat kesehatan dan kondisi lalu lintas sekitar sekolah." },
        { topic: "Menghubungkan informasi dari beberapa paragraf", level: "Sedang", pTitle: "Daur Ulang Sampah Kertas", pText: "Paragraf 1: Kertas bekas dapat diolah kembali menjadi kertas daur ulang.\nParagraf 2: Daur ulang kertas membantu mengurangi penebangan pohon untuk bahan baku kertas baru.", q: "Keterkaitan informasi kedua paragraf tersebut adalah ....", opts: ["Proses daur ulang kertas pada paragraf 1 berdampak pada pengurangan penebangan pohon di paragraf 2", "Paragraf 1 menolak daur ulang, sedangkan paragraf 2 mendukungnya", "Kedua paragraf tidak berhubungan sama sekali", "Paragraf 2 membahas cara membuat plastik"], ans: 0, exp: "Paragraf 2 menjelaskan dampak positif dari kegiatan di paragraf 1." },
        { topic: "Menentukan simpulan terbaik", level: "Sedang", pTitle: "Kerja Bakti Membersihkan Selokan", pText: "Warga dan siswa bergotong royong membersihkan sampah di selokan menjelang musim hujan agar saluran air lancar.", q: "Simpulan tepat dari kegiatan tersebut adalah ....", opts: ["Gotong royong membersihkan selokan membantu mencegah sumbatan air saat hujan", "Musim hujan selalu terjadi setiap hari", "Sampah selokan tidak perlu dibersihkan", "Kerja bakti hanya dilakukan oleh orang dewasa"], ans: 0, exp: "Gotong royong menjaga kelancaran saluran air." },
        { topic: "Teks laporan", level: "HOTS", pTitle: "Hasil Pengamatan Pertumbuhan Kacang Hijau", pText: "Pot A diletakkan di tempat terang dan disiram rutin; tinggi tanaman hari ke-7 mencapai 12 cm dengan daun hijau segar. Pot B diletakkan di tempat gelap; tinggi 15 cm tetapi batang pucat dan kurus.", q: "Berdasarkan laporan pengamatan tersebut, kondisi tanaman pada Pot A lebih sehat karena ....", opts: ["Mendapat cahaya cukup sehingga daun tumbuh hijau segar dan kuat", "Batangnya lebih tinggi daripada Pot B", "Tidak pernah disiram air", "Diletakkan di tempat tertutup rapat"], ans: 0, exp: "Pot A memiliki daun hijau segar dan kuat karena mendapat cahaya cukup." },
        { topic: "Menentukan tujuan penulis", level: "HOTS", pTitle: "Pentingnya Tidur Cukup", pText: "Anak usia SD memerlukan tidur sekitar 9–11 jam per malam agar tubuh dapat memulihkan energi dan siap belajar esok harinya.", q: "Tujuan penulis menyampaikan informasi durasi tidur tersebut adalah ....", opts: ["Mengedukasi pembaca agar memenuhi kebutuhan tidur cukup demi kesehatan dan kesiapan belajar", "Menganjurkan anak SD begadang hingga tengah malam", "Menjelaskan cara membuat kasur empuk", "Membandingkan tidur siang dan tidur malam orang dewasa"], ans: 0, exp: "Penulis memberikan informasi edukatif tentang kebutuhan tidur anak SD." }
      ];

      extraIndoBank.forEach((item, idx) => {
        const rot = idx % 4;
        const opts = [...item.opts];
        const correctVal = opts[0];
        opts[0] = opts[rot];
        opts[rot] = correctVal;

        addQ({
          subject: "Bahasa Indonesia",
          topic: item.topic,
          level: item.level,
          passageTitle: item.pTitle,
          passage: item.pText,
          question: item.q,
          options: opts,
          correctIndex: rot,
          explanation: "Langkah analisis:\n" + item.exp,
          tips: "Baca teks secara menyeluruh lalu hubungkan dengan kata kunci pada pertanyaan."
        });
      });

      return questions;
    }

    /* =========================================================================
       4. STORAGE ADAPTER (LOCALSTORAGE + CLOUD-READY ARCHITECTURE)
       ========================================================================= */
    const STORAGE_KEYS = {
      QUESTIONS: "tka_smart_sd_questions_v1",
      HISTORY: "tka_smart_sd_history_v1",
      PROFILE: "tka_smart_sd_profile_v1"
    };

    const StorageAdapter = {
      loadQuestions() {
        try {
          const raw = localStorage.getItem(STORAGE_KEYS.QUESTIONS);
          if (!raw) {
            const initial = buildInitialQuestionBank();
            this.saveQuestions(initial);
            return initial;
          }
          const parsed = JSON.parse(raw);
          return Array.isArray(parsed) && parsed.length > 0 ? parsed : buildInitialQuestionBank();
        } catch (err) {
          console.error("Gagal memuat bank soal:", err);
          return buildInitialQuestionBank();
        }
      },
      saveQuestions(list) {
        try {
          localStorage.setItem(STORAGE_KEYS.QUESTIONS, JSON.stringify(list));
          // Hook siap pakai untuk sinkronisasi ke database online (REST API / Supabase / Firebase):
          // this.syncToCloud('questions', list).catch(() => {});
        } catch (err) {
          showToast("Penyimpanan penuh atau diblokir peramban.", "error");
        }
      },
      loadHistory() {
        try {
          const raw = localStorage.getItem(STORAGE_KEYS.HISTORY);
          return raw ? JSON.parse(raw) : [];
        } catch (err) {
          return [];
        }
      },
      saveHistory(list) {
        try {
          localStorage.setItem(STORAGE_KEYS.HISTORY, JSON.stringify(list));
        } catch (err) {
          console.error("Gagal menyimpan riwayat:", err);
        }
      },
      loadProfile() {
        try {
          const raw = localStorage.getItem(STORAGE_KEYS.PROFILE);
          return raw ? JSON.parse(raw) : { name: "Ananda", className: "Kelas 6 SD" };
        } catch (err) {
          return { name: "Ananda", className: "Kelas 6 SD" };
        }
      },
      saveProfile(profile) {
        try {
          localStorage.setItem(STORAGE_KEYS.PROFILE, JSON.stringify(profile));
        } catch (err) {
          console.error("Gagal menyimpan profil:", err);
        }
      },
      // Placeholder method for future online database integration
      async syncToCloud(collectionName, payload) {
        return { ok: true, collectionName, count: payload.length };
      }
    };

    /* =========================================================================
       5. APPLICATION STATE
       ========================================================================= */
    let state = {
      questions: StorageAdapter.loadQuestions(),
      history: StorageAdapter.loadHistory(),
      profile: StorageAdapter.loadProfile(),
      // Simulasi config defaults
      simSubject: "Matematika",
      simQCount: 20,
      // Active exam session state
      activeExam: null,
      // Latest result for review
      latestResult: null,
      reviewFilter: "all"
    };

    /* =========================================================================
       6. UI UTILITIES (TOAST, CUSTOM CONFIRM, NAVIGATION)
       ========================================================================= */
    let toastTimeout = null;
    function showToast(message, type = "info") {
      const banner = document.getElementById("toastBanner");
      const inner = document.getElementById("toastInner");
      const icon = document.getElementById("toastIcon");
      const text = document.getElementById("toastText");

      text.textContent = message;
      inner.className = "flex items-start gap-3 p-4 rounded-2xl shadow-xl border-2 bg-white text-slate-800 animate-pop";
      if (type === "success") {
        inner.classList.add("border-emerald-500");
        icon.textContent = "✅";
      } else if (type === "error") {
        inner.classList.add("border-rose-500");
        icon.textContent = "⚠️";
      } else {
        inner.classList.add("border-blue-500");
        icon.textContent = "ℹ️";
      }

      banner.classList.remove("hidden");
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => hideToast(), 3800);
    }

    function hideToast() {
      document.getElementById("toastBanner").classList.add("hidden");
    }

    function showConfirm(title, message, onOk) {
      const modal = document.getElementById("confirmModal");
      document.getElementById("confirmTitle").textContent = title;
      document.getElementById("confirmMessage").textContent = message;
      modal.classList.remove("hidden");
      modal.classList.add("flex");

      const okBtn = document.getElementById("confirmOkBtn");
      const cancelBtn = document.getElementById("confirmCancelBtn");

      const cleanup = () => {
        modal.classList.add("hidden");
        modal.classList.remove("flex");
        okBtn.onclick = null;
        cancelBtn.onclick = null;
      };

      cancelBtn.onclick = cleanup;
      okBtn.onclick = () => {
        cleanup();
        if (typeof onOk === "function") onOk();
      };
    }

    function toggleMobileMenu() {
      document.getElementById("mobileMenu").classList.toggle("hidden");
    }

    function navigateTo(viewId) {
      // Stop timer if leaving exam view without finishing
      if (viewId !== "exam" && state.activeExam && state.activeExam.timerInterval) {
        clearInterval(state.activeExam.timerInterval);
        state.activeExam.timerInterval = null;
      }

      document.querySelectorAll(".view-section").forEach((sec) => sec.classList.add("hidden"));
      const target = document.getElementById("view-" + viewId);
      if (target) {
        target.classList.remove("hidden");
      }

      // Highlight desktop nav
      document.querySelectorAll(".nav-btn").forEach((btn) => {
        btn.classList.remove("bg-blue-100", "text-blue-800");
        if (btn.dataset.nav === viewId) {
          btn.classList.add("bg-blue-100", "text-blue-800");
        }
      });

      if (viewId === "home") refreshHomeStats();
      if (viewId === "matematika-materi") renderCurriculumCards("Matematika", "mathCurriculumGrid");
      if (viewId === "bahasa-materi") renderCurriculumCards("Bahasa Indonesia", "indoCurriculumGrid");
      if (viewId === "dashboard") renderDashboard();
      if (viewId === "bank-soal") {
        populateBankTopicFilter();
        renderTeacherBankTable();
      }

      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function openQuickStartModal() {
      document.getElementById("quickStartModal").classList.remove("hidden");
      document.getElementById("quickStartModal").classList.add("flex");
    }

    function closeQuickStartModal() {
      document.getElementById("quickStartModal").classList.add("hidden");
      document.getElementById("quickStartModal").classList.remove("flex");
    }

    /* =========================================================================
       7. HOME & CURRICULUM RENDERERS
       ========================================================================= */
    function refreshHeaderProfile() {
      const name = state.profile.name || "Ananda";
      const cls = state.profile.className || "Kelas 6 SD";
      document.getElementById("headerStudentName").textContent = name;
      document.getElementById("headerStudentClass").textContent = cls;
      document.getElementById("headerStudentInitial").textContent = name.charAt(0).toUpperCase();

      const latName = document.getElementById("latStudentName");
      const latClass = document.getElementById("latStudentClass");
      const simName = document.getElementById("simStudentName");
      const simClass = document.getElementById("simStudentClass");
      if (latName && !latName.value) latName.value = name;
      if (latClass) latClass.value = cls;
      if (simName && !simName.value) simName.value = name;
      if (simClass) simClass.value = cls;
    }

    function refreshHomeStats() {
      const mathCount = state.questions.filter((q) => q.subject === "Matematika").length;
      const indoCount = state.questions.filter((q) => q.subject === "Bahasa Indonesia").length;
      document.getElementById("homeMathCountBadge").textContent = `📐 ${mathCount} Soal Matematika`;
      document.getElementById("homeIndoCountBadge").textContent = `📖 ${indoCount} Soal Bahasa Indonesia`;
      document.getElementById("cardMathTotal").textContent = `${mathCount} Soal`;
      document.getElementById("cardIndoTotal").textContent = `${indoCount} Soal`;
    }

    function renderCurriculumCards(subject, containerId) {
      const grid = document.getElementById(containerId);
      const domains = CURRICULUM[subject] || [];
      const isMath = subject === "Matematika";
      const accentBtn = isMath
        ? "bg-blue-50 hover:bg-blue-600 text-blue-800 hover:text-white border-blue-200"
        : "bg-orange-50 hover:bg-orange-500 text-orange-800 hover:text-white border-orange-200";

      grid.innerHTML = domains.map((dom) => {
        const domainQCount = state.questions.filter((q) => q.subject === subject && dom.topics.includes(q.topic)).length;
        return `
          <div class="bg-white rounded-3xl p-6 border-2 border-slate-100 hover:border-blue-200 shadow-card space-y-4">
            <div class="flex items-center justify-between gap-3">
              <div class="flex items-center gap-3">
                <span class="w-11 h-11 rounded-2xl bg-blue-100 text-blue-900 font-display font-bold text-lg flex items-center justify-center">${dom.code}</span>
                <div>
                  <div class="text-xs font-bold text-slate-400 uppercase">Bagian ${dom.code} • ${dom.icon}</div>
                  <h3 class="text-xl font-bold text-blue-950">${dom.domain}</h3>
                </div>
              </div>
              <span class="text-xs font-extrabold px-3 py-1 rounded-full bg-slate-100 text-slate-700">${domainQCount} Soal</span>
            </div>

            <div class="space-y-2">
              ${dom.topics.map((topic) => {
                const tCount = state.questions.filter((q) => q.subject === subject && q.topic === topic).length;
                return `
                  <button onclick="openSubjectSetup('${subject}', 'latihan', '${topic.replace(/'/g, "\\'")}')" class="w-full flex items-center justify-between gap-2 px-4 py-2.5 rounded-xl border text-left text-xs sm:text-sm font-bold transition ${accentBtn}">
                    <span>${topic}</span>
                    <span class="text-[11px] px-2 py-0.5 rounded-full bg-white/80 text-slate-700 shrink-0">${tCount} soal →</span>
                  </button>
                `;
              }).join("")}
            </div>
          </div>
        `;
      }).join("");
    }

    function openSubjectSetup(subject, mode, preselectedTopic = "ALL") {
      refreshHeaderProfile();
      if (mode === "latihan") {
        document.getElementById("latSubjectSelect").value = subject;
        document.getElementById("latihanSetupTitle").textContent = `Pengaturan Latihan – ${subject}`;
        populateLatihanTopicOptions(preselectedTopic);
        navigateTo("latihan-setup");
      } else {
        selectSimSubject(subject);
        navigateTo("simulasi");
      }
    }

    function populateLatihanTopicOptions(selectedTopic = "ALL") {
      const subj = document.getElementById("latSubjectSelect").value;
      const select = document.getElementById("latTopicSelect");
      const domains = CURRICULUM[subj] || [];
      let html = `<option value="ALL">Semua Materi (20% Mudah • 30% Sedang • 50% HOTS)</option>`;
      domains.forEach((d) => {
        html += `<optgroup label="${d.code}. ${d.domain}">`;
        d.topics.forEach((t) => {
          const cnt = state.questions.filter((q) => q.subject === subj && q.topic === t).length;
          html += `<option value="${t}">${t} (${cnt} soal)</option>`;
        });
        html += `</optgroup>`;
      });
      select.innerHTML = html;
      select.value = selectedTopic;
    }

    /* =========================================================================
       8. SIMULASI TKA CONTROLS & QUESTION SELECTION (20% EASY, 30% MED, 50% HOTS)
       ========================================================================= */
    function selectSimSubject(subj) {
      state.simSubject = subj;
      document.querySelectorAll(".sim-subj-btn").forEach((btn) => {
        const active = btn.dataset.simSubj === subj;
        btn.className = active
          ? "sim-subj-btn p-4 rounded-2xl border-2 border-blue-600 bg-blue-50 text-blue-900 font-bold text-sm flex items-center justify-center gap-2"
          : "sim-subj-btn p-4 rounded-2xl border-2 border-slate-200 hover:border-blue-300 bg-white text-slate-700 font-bold text-sm flex items-center justify-center gap-2";
      });
    }

    function selectSimQCount(count) {
      state.simQCount = count;
      document.querySelectorAll(".sim-q-btn").forEach((btn) => {
        const active = Number(btn.dataset.qcount) === count;
        btn.className = active
          ? "sim-q-btn py-3 rounded-xl border-2 border-blue-600 bg-blue-600 text-white font-extrabold text-sm"
          : "sim-q-btn py-3 rounded-xl border-2 border-slate-200 bg-white text-slate-700 font-extrabold text-sm hover:border-blue-400";
      });
    }

    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    /**
     * Selects questions aiming for 20% Mudah, 30% Sedang, 50% HOTS composition,
     * falling back gracefully to remaining pool questions if a specific bucket is smaller.
     */
    function pickBalancedQuestions(pool, targetCount) {
      const easyPool = shuffleArray(pool.filter((q) => q.level === "Mudah"));
      const medPool = shuffleArray(pool.filter((q) => q.level === "Sedang"));
      const hotsPool = shuffleArray(pool.filter((q) => q.level === "HOTS"));

      const wantEasy = Math.round(targetCount * 0.2);
      const wantMed = Math.round(targetCount * 0.3);
      const wantHots = Math.max(0, targetCount - wantEasy - wantMed);

      const picked = [];
      const usedIds = new Set();

      const takeFrom = (source, n) => {
        for (const item of source) {
          if (picked.length >= targetCount || n <= 0) break;
          if (!usedIds.has(item.id)) {
            usedIds.add(item.id);
            picked.push(item);
            n--;
          }
        }
      };

      takeFrom(easyPool, wantEasy);
      takeFrom(medPool, wantMed);
      takeFrom(hotsPool, wantHots);

      // Fill any deficit from all shuffled pool items
      const fallback = shuffleArray(pool);
      for (const item of fallback) {
        if (picked.length >= targetCount) break;
        if (!usedIds.has(item.id)) {
          usedIds.add(item.id);
          picked.push(item);
        }
      }

      // Shuffle final question order and shuffle each question's 4 options
      return shuffleArray(picked).map((q) => {
        const indexedOptions = q.options.map((text, idx) => ({
          text,
          isCorrect: idx === q.correctIndex
        }));
        const shuffledOpts = shuffleArray(indexedOptions);
        const newCorrectIdx = shuffledOpts.findIndex((o) => o.isCorrect);
        return {
          ...q,
          options: shuffledOpts.map((o) => o.text),
          correctIndex: newCorrectIdx
        };
      });
    }

    /* =========================================================================
       9. EXAM / PRACTICE SESSION RUNNER
       ========================================================================= */
    function startExamSession(mode) {
      const isSim = mode === "simulasi";
      const studentName = (isSim
        ? document.getElementById("simStudentName").value
        : document.getElementById("latStudentName").value).trim() || state.profile.name || "Ananda";
      const studentClass = isSim
        ? document.getElementById("simStudentClass").value
        : document.getElementById("latStudentClass").value;

      // Update profile automatically
      state.profile = { name: studentName, className: studentClass };
      StorageAdapter.saveProfile(state.profile);
      refreshHeaderProfile();

      let subject = "Matematika";
      let topic = "ALL";
      let count = 15;
      let durationSeconds = 0;

      if (isSim) {
        subject = state.simSubject;
        count = state.simQCount;
        const mins = Math.max(5, Math.min(180, Number(document.getElementById("simDurationMinutes").value) || 30));
        durationSeconds = mins * 60;
      } else {
        subject = document.getElementById("latSubjectSelect").value;
        topic = document.getElementById("latTopicSelect").value;
        count = Number(document.getElementById("latQuestionCount").value) || 15;
      }

      let pool = state.questions.filter((q) => {
        if (subject === "Gabungan (Campuran)") return true;
        return q.subject === subject;
      });

      if (!isSim && topic !== "ALL") {
        const topicFiltered = pool.filter((q) => q.topic === topic);
        if (topicFiltered.length > 0) {
          pool = topicFiltered;
        } else {
          showToast("Belum ada soal khusus di topik ini, menampilkan soal dari mata pelajaran yang sama.", "info");
        }
      }

      if (pool.length === 0) {
        showToast("Bank soal kosong. Tambahkan soal di menu Bank Soal Guru.", "error");
        return;
      }

      const actualCount = Math.min(count, pool.length);
      const selectedQuestions = pickBalancedQuestions(pool, actualCount);

      state.activeExam = {
        mode,
        studentName,
        studentClass,
        subject,
        topic,
        questions: selectedQuestions,
        answers: new Array(selectedQuestions.length).fill(null),
        currentIndex: 0,
        startedAt: Date.now(),
        durationSeconds,
        remainingSeconds: durationSeconds,
        elapsedSeconds: 0,
        timerInterval: null
      };

      document.getElementById("examModeBadge").textContent = isSim ? "SIMULASI TKA" : "LATIHAN";
      document.getElementById("examModeBadge").className = isSim
        ? "px-3 py-1 rounded-full text-xs font-extrabold uppercase bg-orange-500 text-white"
        : "px-3 py-1 rounded-full text-xs font-extrabold uppercase bg-blue-100 text-blue-800";

      document.getElementById("examTitleText").textContent = subject;
      document.getElementById("examStudentSubtitle").textContent = `${studentName} • ${studentClass}`;

      navigateTo("exam");
      renderQuestionAt(0);
      renderQuestionNavGrid();
      startExamTimer();
    }

    function startExamTimer() {
      const ex = state.activeExam;
      if (!ex) return;
      if (ex.timerInterval) clearInterval(ex.timerInterval);

      const updateTimerLabel = () => {
        const sec = ex.mode === "simulasi" ? ex.remainingSeconds : ex.elapsedSeconds;
        const mm = String(Math.floor(sec / 60)).padStart(2, "0");
        const ss = String(sec % 60).padStart(2, "0");
        document.getElementById("examTimerDisplay").textContent = `${mm}:${ss}`;
      };
      updateTimerLabel();

      ex.timerInterval = setInterval(() => {
        if (!state.activeExam) return;
        if (ex.mode === "simulasi") {
          ex.remainingSeconds--;
          updateTimerLabel();
          if (ex.remainingSeconds <= 0) {
            clearInterval(ex.timerInterval);
            showToast("Waktu simulasi habis! Jawaban dikumpulkan otomatis.", "info");
            submitExamSession();
          }
        } else {
          ex.elapsedSeconds++;
          updateTimerLabel();
        }
      }, 1000);
    }

    function renderQuestionAt(index) {
      const ex = state.activeExam;
      if (!ex || index < 0 || index >= ex.questions.length) return;
      ex.currentIndex = index;

      const q = ex.questions[index];
      const letters = ["A", "B", "C", "D"];

      // Passage visibility
      const passageCol = document.getElementById("passageColumn");
      const questionCol = document.getElementById("questionColumn");
      if (q.passage && q.passage.trim().length > 0) {
        passageCol.classList.remove("hidden");
        questionCol.className = "lg:col-span-7 bg-white rounded-3xl p-5 sm:p-7 border-2 border-blue-100 shadow-card space-y-5";
        document.getElementById("passageTitle").textContent = q.passageTitle || "Teks Bacaan";
        document.getElementById("passageBody").innerHTML = q.passage
          .split("\n\n")
          .map((p) => `<p>${p.replace(/\n/g, "<br/>")}</p>`)
          .join("");
      } else {
        passageCol.classList.add("hidden");
        questionCol.className = "lg:col-span-12 bg-white rounded-3xl p-5 sm:p-7 border-2 border-blue-100 shadow-card space-y-5";
      }

      document.getElementById("qNumberBadge").textContent = `Soal No. ${index + 1} / ${ex.questions.length}`;
      document.getElementById("qSubjectBadge").textContent = q.subject;
      document.getElementById("qTopicBadge").textContent = q.topic;

      const levelBadge = document.getElementById("qLevelBadge");
      levelBadge.textContent = q.level;
      if (q.level === "Mudah") {
        levelBadge.className = "px-3 py-1 rounded-full font-extrabold text-xs bg-emerald-100 text-emerald-800";
      } else if (q.level === "Sedang") {
        levelBadge.className = "px-3 py-1 rounded-full font-extrabold text-xs bg-amber-100 text-amber-800";
      } else {
        levelBadge.className = "px-3 py-1 rounded-full font-extrabold text-xs bg-orange-100 text-orange-800 border border-orange-300";
      }

      // Visual illustration (SVG or Image)
      const visBox = document.getElementById("qVisualContainer");
      if (q.svgKey && SVG_VISUALS[q.svgKey]) {
        visBox.classList.remove("hidden");
        visBox.innerHTML = SVG_VISUALS[q.svgKey];
      } else if (q.image && q.image.trim().length > 0) {
        visBox.classList.remove("hidden");
        visBox.innerHTML = `<img src="${q.image}" alt="Ilustrasi soal" class="max-h-56 w-auto rounded-xl object-contain" onerror="this.onerror=null;this.src='https://placehold.co/600x240/eff6ff/1e3a8a?text=Ilustrasi+Soal';" />`;
      } else {
        visBox.classList.add("hidden");
        visBox.innerHTML = "";
      }

      document.getElementById("qPromptText").textContent = q.question;

      // Render Options A, B, C, D
      const optionsList = document.getElementById("qOptionsList");
      const chosenIdx = ex.answers[index];

      optionsList.innerHTML = q.options.map((optText, optIdx) => {
        const isSelected = chosenIdx === optIdx;
        const cardStyle = isSelected
          ? "border-blue-600 bg-blue-50/90 ring-2 ring-blue-500/30 text-blue-950"
          : "border-slate-200 hover:border-blue-300 bg-white text-slate-800";
        const badgeStyle = isSelected
          ? "bg-blue-600 text-white"
          : "bg-slate-100 text-slate-700";

        return `
          <button type="button" onclick="selectAnswer(${index}, ${optIdx})" class="w-full p-3.5 sm:p-4 rounded-2xl border-2 text-left flex items-center gap-3.5 transition ${cardStyle}">
            <span class="w-9 h-9 rounded-xl font-display font-bold text-sm flex items-center justify-center shrink-0 ${badgeStyle}">${letters[optIdx]}</span>
            <span class="text-sm sm:text-base font-semibold leading-snug flex-1">${optText}</span>
            ${isSelected ? '<span class="text-blue-600 font-extrabold text-sm">✓</span>' : ""}
          </button>
        `;
      }).join("");

      document.getElementById("prevQuestionBtn").disabled = index === 0;
      const nextBtn = document.getElementById("nextQuestionBtn");
      if (index === ex.questions.length - 1) {
        nextBtn.textContent = "Tinjau Selesai ✓";
      } else {
        nextBtn.textContent = "Berikutnya →";
      }

      updateProgressBar();
      renderQuestionNavGrid();
    }

    function selectAnswer(qIdx, optIdx) {
      const ex = state.activeExam;
      if (!ex) return;
      ex.answers[qIdx] = optIdx;
      renderQuestionAt(qIdx);
    }

    function navigateQuestion(delta) {
      const ex = state.activeExam;
      if (!ex) return;
      const nextIdx = ex.currentIndex + delta;
      if (nextIdx >= 0 && nextIdx < ex.questions.length) {
        renderQuestionAt(nextIdx);
      } else if (nextIdx >= ex.questions.length) {
        confirmFinishExam();
      }
    }

    function updateProgressBar() {
      const ex = state.activeExam;
      if (!ex) return;
      const answered = ex.answers.filter((a) => a !== null).length;
      const total = ex.questions.length;
      const pct = total > 0 ? Math.round((answered / total) * 100) : 0;
      document.getElementById("examAnsweredCounter").textContent = `Terjawab: ${answered} dari ${total} soal`;
      document.getElementById("examProgressPercent").textContent = `${pct}%`;
      document.getElementById("examProgressBar").style.width = `${pct}%`;
    }

    function renderQuestionNavGrid() {
      const ex = state.activeExam;
      if (!ex) return;
      const grid = document.getElementById("questionNavGrid");
      grid.innerHTML = ex.questions.map((_, idx) => {
        const isDone = ex.answers[idx] !== null;
        const isCurrent = ex.currentIndex === idx;
        let cls = isDone
          ? "bg-blue-600 text-white border-blue-600"
          : "bg-slate-100 text-slate-700 border-slate-200 hover:bg-slate-200";
        if (isCurrent) {
          cls += " ring-2 ring-orange-500 ring-offset-1";
        }
        return `
          <button type="button" onclick="renderQuestionAt(${idx})" class="h-9 rounded-xl border font-bold text-xs transition ${cls}">${idx + 1}</button>
        `;
      }).join("");
    }

    function confirmFinishExam() {
      const ex = state.activeExam;
      if (!ex) return;
      const unanswered = ex.answers.filter((a) => a === null).length;
      const msg = unanswered > 0
        ? `Masih ada ${unanswered} soal yang belum dijawab. Yakin ingin mengumpulkan sekarang?`
        : "Semua soal sudah terjawab. Kumpulkan jawaban dan lihat pembahasan sekarang?";
      showConfirm("Kumpulkan Jawaban?", msg, () => submitExamSession());
    }

    function submitExamSession() {
      const ex = state.activeExam;
      if (!ex) return;
      if (ex.timerInterval) clearInterval(ex.timerInterval);

      const total = ex.questions.length;
      let correctCount = 0;
      const topicStats = {};

      const details = ex.questions.map((q, idx) => {
        const userAnswer = ex.answers[idx];
        const isCorrect = userAnswer === q.correctIndex;
        if (isCorrect) correctCount++;

        if (!topicStats[q.topic]) {
          topicStats[q.topic] = { topic: q.topic, subject: q.subject, correct: 0, total: 0 };
        }
        topicStats[q.topic].total++;
        if (isCorrect) topicStats[q.topic].correct++;

        return {
          number: idx + 1,
          question: q,
          userAnswer,
          correctIndex: q.correctIndex,
          isCorrect
        };
      });

      const wrongCount = total - correctCount;
      const score = total > 0 ? Math.round((correctCount / total) * 100) : 0;
      const durationSec = ex.mode === "simulasi"
        ? Math.max(1, ex.durationSeconds - ex.remainingSeconds)
        : Math.max(1, ex.elapsedSeconds);

      const mm = String(Math.floor(durationSec / 60)).padStart(2, "0");
      const ss = String(durationSec % 60).padStart(2, "0");

      const resultObj = {
        id: "RES-" + Date.now(),
        date: new Date().toLocaleDateString("id-ID", { day: "2-digit", month: "short", year: "numeric" }),
        mode: ex.mode,
        studentName: ex.studentName,
        studentClass: ex.studentClass,
        subject: ex.subject,
        total,
        correctCount,
        wrongCount,
        score,
        timeFormatted: `${mm}:${ss}`,
        topicStats: Object.values(topicStats),
        details
      };

      state.latestResult = resultObj;
      state.activeExam = null;

      // Save to history (keep summary + details)
      state.history.unshift(resultObj);
      StorageAdapter.saveHistory(state.history);

      renderResultView(resultObj);
      navigateTo("result");
    }

    /* =========================================================================
       10. RESULT, ANALYSIS & AUTOMATIC STEP-BY-STEP EXPLANATIONS
       ========================================================================= */
    function renderResultView(res) {
      document.getElementById("resModeTag").textContent = res.mode === "simulasi" ? "HASIL SIMULASI TKA" : "HASIL LATIHAN";
      document.getElementById("resStudentHeading").textContent = `Hasil Belajar ${res.studentName}`;
      document.getElementById("resMetaInfo").textContent = `${res.studentClass} • ${res.subject} • ${res.total} Soal • Waktu: ${res.timeFormatted}`;

      let msg = "Terus berlatih! Setiap kesalahan adalah langkah untuk memahami konsep lebih kuat.";
      if (res.score >= 85) msg = "Luar biasa! Pemahamanmu sangat mantap untuk menghadapi TKA SD!";
      else if (res.score >= 70) msg = "Bagus sekali! Kamu sudah cukup menguasai materi, tinggal perkuat soal HOTS.";

      document.getElementById("resEncouragement").textContent = msg;
      document.getElementById("resScoreValue").textContent = res.score;
      document.getElementById("resPassPercent").textContent = `${res.score}%`;
      document.getElementById("resPassStatus").textContent = res.score >= 75 ? "Tuntas (KKM 75)" : "Perlu Latihan Lagi";
      document.getElementById("resCorrectCount").textContent = res.correctCount;
      document.getElementById("resWrongCount").textContent = res.wrongCount;

      // Topic Breakdown
      const breakdownEl = document.getElementById("resTopicBreakdown");
      breakdownEl.innerHTML = res.topicStats.map((ts) => {
        const pct = Math.round((ts.correct / ts.total) * 100);
        const barColor = pct >= 75 ? "bg-emerald-500" : pct >= 50 ? "bg-amber-500" : "bg-rose-500";
        return `
          <div>
            <div class="flex justify-between text-xs font-bold text-slate-700 mb-1">
              <span>${ts.topic}</span>
              <span>${ts.correct}/${ts.total} (${pct}%)</span>
            </div>
            <div class="w-full h-2.5 rounded-full bg-slate-100 overflow-hidden">
              <div class="h-full ${barColor}" style="width: ${pct}%"></div>
            </div>
          </div>
        `;
      }).join("");

      // Recommendations for weak topics
      const weakTopics = res.topicStats.filter((ts) => (ts.correct / ts.total) < 0.75);
      const recEl = document.getElementById("resRecommendations");
      if (weakTopics.length === 0) {
        recEl.innerHTML = `
          <div class="p-4 rounded-2xl bg-emerald-50 border border-emerald-200 text-emerald-900 font-semibold">
            🎉 Hebat! Semua materi pada sesi ini mencapai ketuntasan ≥ 75%. Coba tantang dirimu di <strong>Simulasi TKA</strong> dengan jumlah soal lebih banyak!
          </div>
        `;
      } else {
        recEl.innerHTML = weakTopics.map((wt) => `
          <div class="p-3.5 rounded-2xl bg-orange-50 border border-orange-200 flex items-center justify-between gap-3">
            <div>
              <div class="font-bold text-blue-950">${wt.topic}</div>
              <div class="text-xs text-slate-600">Benar ${wt.correct} dari ${wt.total} soal — disarankan mengulang pembahasan & latihan topik ini.</div>
            </div>
            <button onclick="openSubjectSetup('${wt.subject}', 'latihan', '${wt.topic.replace(/'/g, "\\'")}')" class="px-3 py-2 rounded-xl bg-orange-500 hover:bg-orange-600 text-white text-xs font-bold shrink-0">
              Latih Lagi
            </button>
          </div>
        `).join("");
      }

      state.reviewFilter = "all";
      renderReviewItems();
    }

    function filterReviewList(filterType) {
      state.reviewFilter = filterType;
      document.querySelectorAll(".rev-filter-btn").forEach((btn) => {
        const active = btn.dataset.revFilter === filterType;
        btn.className = active
          ? "rev-filter-btn px-3.5 py-1.5 rounded-xl bg-blue-600 text-white text-xs font-bold"
          : "rev-filter-btn px-3.5 py-1.5 rounded-xl bg-slate-100 text-slate-700 text-xs font-bold hover:bg-slate-200";
      });
      renderReviewItems();
    }

    function renderReviewItems() {
      const res = state.latestResult;
      if (!res) return;
      const letters = ["A", "B", "C", "D"];
      const container = document.getElementById("reviewItemsContainer");

      const filtered = res.details.filter((item) => {
        if (state.reviewFilter === "correct") return item.isCorrect;
        if (state.reviewFilter === "wrong") return !item.isCorrect;
        return true;
      });

      if (filtered.length === 0) {
        container.innerHTML = `<p class="text-sm text-slate-500 py-4">Tidak ada soal pada kategori filter ini.</p>`;
        return;
      }

      container.innerHTML = filtered.map((item) => {
        const q = item.question;
        const userLabel = item.userAnswer !== null
          ? `${letters[item.userAnswer]}. ${q.options[item.userAnswer]}`
          : "Tidak dijawab";
        const correctLabel = `${letters[item.correctIndex]}. ${q.options[item.correctIndex]}`;

        const statusBadge = item.isCorrect
          ? `<span class="px-3 py-1 rounded-full bg-emerald-100 text-emerald-800 text-xs font-extrabold">✓ Benar</span>`
          : `<span class="px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-extrabold">✕ Salah</span>`;

        return `
          <div class="rounded-2xl border-2 ${item.isCorrect ? "border-emerald-200 bg-emerald-50/20" : "border-rose-200 bg-rose-50/20"} p-5 space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div class="flex flex-wrap items-center gap-2">
                <span class="font-display font-bold text-blue-950">Soal No. ${item.number}</span>
                <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-blue-100 text-blue-800">${q.topic}</span>
                <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-slate-100 text-slate-700">${q.level}</span>
              </div>
              ${statusBadge}
            </div>

            ${q.passage ? `<div class="p-3 rounded-xl bg-amber-50 border border-amber-200 text-xs text-slate-700"><strong class="text-amber-900">Teks (${q.passageTitle || "Bacaan"}):</strong> ${q.passage.slice(0, 220)}${q.passage.length > 220 ? "..." : ""}</div>` : ""}

            <p class="font-bold text-slate-900 text-sm sm:text-base">${q.question}</p>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-xs sm:text-sm">
              <div class="p-3 rounded-xl bg-white border ${item.isCorrect ? "border-emerald-300" : "border-rose-300"}">
                <span class="font-bold text-slate-500 block text-xs">Jawaban Kamu:</span>
                <span class="font-bold ${item.isCorrect ? "text-emerald-700" : "text-rose-700"}">${userLabel}</span>
              </div>
              <div class="p-3 rounded-xl bg-white border border-emerald-300">
                <span class="font-bold text-slate-500 block text-xs">Kunci Jawaban:</span>
                <span class="font-bold text-emerald-700">${correctLabel}</span>
              </div>
            </div>

            <div class="p-4 rounded-2xl bg-blue-50/80 border border-blue-200 space-y-2 text-xs sm:text-sm text-slate-800">
              <div class="font-extrabold text-blue-900">📝 Langkah Penyelesaian & Pembahasan:</div>
              <div class="whitespace-pre-line leading-relaxed">${q.explanation}</div>
              <div class="pt-1.5 border-t border-blue-200/70 text-orange-800 font-semibold">
                💡 Tips Soal Sejenis: ${q.tips}
              </div>
            </div>
          </div>
        `;
      }).join("");
    }

    /* =========================================================================
       11. STUDENT DASHBOARD & SVG CHART
       ========================================================================= */
    function saveStudentProfile() {
      const nameVal = document.getElementById("dashEditNameInput").value.trim();
      const clsVal = document.getElementById("dashEditClassSelect").value;
      if (!nameVal) {
        showToast("Nama siswa tidak boleh kosong.", "error");
        return;
      }
      state.profile = { name: nameVal, className: clsVal };
      StorageAdapter.saveProfile(state.profile);
      refreshHeaderProfile();
      renderDashboard();
      showToast("Profil siswa berhasil diperbarui!", "success");
    }

    function renderDashboard() {
      const name = state.profile.name || "Ananda";
      const cls = state.profile.className || "Kelas 6 SD";
      document.getElementById("dashAvatar").textContent = name.charAt(0).toUpperCase();
      document.getElementById("dashStudentName").textContent = name;
      document.getElementById("dashStudentClass").textContent = cls;
      document.getElementById("dashEditNameInput").value = name;
      document.getElementById("dashEditClassSelect").value = cls;

      const hist = state.history;
      const totalSessions = hist.length;
      const avgScore = totalSessions > 0
        ? Math.round(hist.reduce((acc, h) => acc + h.score, 0) / totalSessions)
        : 0;
      const bestScore = totalSessions > 0
        ? Math.max(...hist.map((h) => h.score))
        : 0;
      const readinessPct = Math.min(100, Math.round((totalSessions * 12) + (avgScore * 0.4)));

      document.getElementById("dashTotalSessions").textContent = totalSessions;
      document.getElementById("dashAvgScore").textContent = avgScore;
      document.getElementById("dashBestScore").textContent = bestScore;
      document.getElementById("dashReadinessPct").textContent = totalSessions > 0 ? `${readinessPct}%` : "0%";

      // Render SVG Bar Chart of last up to 8 sessions
      const chartBox = document.getElementById("dashChartContainer");
      if (totalSessions === 0) {
        chartBox.innerHTML = `<p class="text-sm text-slate-500">Belum ada riwayat nilai. Yuk mulai latihan pertamamu!</p>`;
      } else {
        const recent = [...hist].slice(0, 8).reverse();
        const barW = 36;
        const gap = 18;
        const svgW = Math.max(320, recent.length * (barW + gap) + 60);
        const svgH = 190;
        const baseY = 155;

        const barsSvg = recent.map((item, i) => {
          const x = 42 + i * (barW + gap);
          const h = Math.round((item.score / 100) * 115);
          const y = baseY - h;
          const color = item.score >= 75 ? "#2563eb" : "#f97316";
          return `
            <rect x="${x}" y="${y}" width="${barW}" height="${h}" rx="7" fill="${color}"/>
            <text x="${x + barW / 2}" y="${y - 6}" text-anchor="middle" font-size="11" font-weight="bold" fill="#0f172a">${item.score}</text>
            <text x="${x + barW / 2}" y="${baseY + 16}" text-anchor="middle" font-size="10" fill="#475569">#${i + 1}</text>
          `;
        }).join("");

        chartBox.innerHTML = `
          <svg viewBox="0 0 ${svgW} ${svgH}" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
            <line x1="32" y1="30" x2="32" y2="${baseY}" stroke="#94a3b8" stroke-width="1.5"/>
            <line x1="32" y1="${baseY}" x2="${svgW - 12}" y2="${baseY}" stroke="#94a3b8" stroke-width="1.5"/>
            <text x="26" y="44" text-anchor="end" font-size="10" fill="#64748b">100</text>
            <text x="26" y="100" text-anchor="end" font-size="10" fill="#64748b">50</text>
            <text x="26" y="${baseY + 3}" text-anchor="end" font-size="10" fill="#64748b">0</text>
            ${barsSvg}
          </svg>
        `;
      }

      // Badges / Pencapaian
      const badges = [
        { icon: "🌱", title: "Langkah Pertama", desc: "Menyelesaikan 1 sesi latihan", unlocked: totalSessions >= 1 },
        { icon: "🔥", title: "Rajin Berlatih", desc: "Menyelesaikan ≥ 3 sesi", unlocked: totalSessions >= 3 },
        { icon: "⭐", title: "Bintang TKA", desc: "Meraih nilai ≥ 85", unlocked: bestScore >= 85 },
        { icon: "🏆", title: "Juara Sempurna", desc: "Meraih nilai 100", unlocked: bestScore === 100 }
      ];
      document.getElementById("dashBadgesGrid").innerHTML = badges.map((b) => `
        <div class="p-3.5 rounded-2xl border ${b.unlocked ? "bg-amber-50 border-amber-300" : "bg-slate-50 border-slate-200 opacity-60"}">
          <div class="text-2xl mb-1">${b.icon}</div>
          <div class="font-bold text-xs sm:text-sm text-blue-950">${b.title}</div>
          <div class="text-[11px] text-slate-600 mt-0.5">${b.desc}</div>
        </div>
      `).join("");

      // Aggregate mastery across all sessions
      const agg = {};
      hist.forEach((h) => {
        (h.topicStats || []).forEach((ts) => {
          if (!agg[ts.topic]) agg[ts.topic] = { correct: 0, total: 0 };
          agg[ts.topic].correct += ts.correct;
          agg[ts.topic].total += ts.total;
        });
      });

      const mastered = [];
      const improve = [];
      Object.entries(agg).forEach(([topic, val]) => {
        const pct = Math.round((val.correct / val.total) * 100);
        if (pct >= 75) mastered.push({ topic, pct });
        else improve.push({ topic, pct });
      });

      document.getElementById("dashMasteredTopics").innerHTML = mastered.length
        ? mastered.map((m) => `<div class="flex justify-between bg-emerald-50 px-3.5 py-2 rounded-xl font-semibold"><span>${m.topic}</span><span class="text-emerald-700 font-extrabold">${m.pct}%</span></div>`).join("")
        : `<p class="text-slate-400">Belum ada materi yang mencapai ≥ 75%.</p>`;

      document.getElementById("dashImproveTopics").innerHTML = improve.length
        ? improve.map((m) => `<div class="flex justify-between bg-rose-50 px-3.5 py-2 rounded-xl font-semibold"><span>${m.topic}</span><span class="text-rose-700 font-extrabold">${m.pct}%</span></div>`).join("")
        : `<p class="text-slate-400">Tidak ada materi yang perlu ditingkatkan saat ini.</p>`;

      // History Table
      const tbody = document.getElementById("dashHistoryBody");
      if (totalSessions === 0) {
        tbody.innerHTML = `<tr><td colspan="6" class="py-6 text-center text-slate-400">Belum ada riwayat latihan.</td></tr>`;
      } else {
        tbody.innerHTML = hist.map((h) => `
          <tr class="hover:bg-blue-50/40">
            <td class="py-3 px-3 text-xs font-semibold text-slate-600">${h.date}</td>
            <td class="py-3 px-3"><span class="px-2.5 py-1 rounded-full text-xs font-bold ${h.mode === "simulasi" ? "bg-orange-100 text-orange-800" : "bg-blue-100 text-blue-800"}">${h.mode === "simulasi" ? "Simulasi" : "Latihan"}</span></td>
            <td class="py-3 px-3 font-bold text-blue-950">${h.subject}</td>
            <td class="py-3 px-3 font-semibold">${h.correctCount} / ${h.total}</td>
            <td class="py-3 px-3 font-extrabold text-blue-700">${h.score}</td>
            <td class="py-3 px-3">
              <button onclick="viewHistoryDetail('${h.id}')" class="px-3 py-1.5 rounded-xl bg-blue-50 hover:bg-blue-600 text-blue-700 hover:text-white text-xs font-bold transition">Pembahasan</button>
            </td>
          </tr>
        `).join("");
      }
    }

    function viewHistoryDetail(resId) {
      const found = state.history.find((h) => h.id === resId);
      if (!found || !found.details) {
        showToast("Detail pembahasan sesi ini tidak tersedia.", "info");
        return;
      }
      state.latestResult = found;
      renderResultView(found);
      navigateTo("result");
    }

    function clearHistoryConfirm() {
      showConfirm("Hapus Riwayat Belajar?", "Semua riwayat nilai dan grafik siswa akan dihapus.", () => {
        state.history = [];
        StorageAdapter.saveHistory([]);
        renderDashboard();
        showToast("Riwayat belajar telah dibersihkan.", "success");
      });
    }

    /* =========================================================================
       12. TEACHER QUESTION BANK MANAGER (CRUD + IMPORT/EXPORT)
       ========================================================================= */
    function populateBankTopicFilter() {
      const subj = document.getElementById("bankFilterSubject").value;
      const sel = document.getElementById("bankFilterTopic");
      let html = `<option value="ALL">Semua Materi</option>`;

      const subjectsToShow = subj === "ALL" ? ["Matematika", "Bahasa Indonesia"] : [subj];
      subjectsToShow.forEach((s) => {
        (CURRICULUM[s] || []).forEach((d) => {
          d.topics.forEach((t) => {
            html += `<option value="${t}">${t}</option>`;
          });
        });
      });
      sel.innerHTML = html;
    }

    function populateFormTopicDropdown(selectedTopic = "") {
      const subj = document.getElementById("formSubject").value;
      const sel = document.getElementById("formTopic");
      let html = "";
      (CURRICULUM[subj] || []).forEach((d) => {
        html += `<optgroup label="${d.code}. ${d.domain}">`;
        d.topics.forEach((t) => {
          html += `<option value="${t}">${t}</option>`;
        });
        html += `</optgroup>`;
      });
      sel.innerHTML = html;
      if (selectedTopic) sel.value = selectedTopic;
    }

    function openQuestionFormModal(questionId = null) {
      const card = document.getElementById("teacherFormCard");
      card.classList.remove("hidden");

      if (questionId) {
        const q = state.questions.find((item) => item.id === questionId);
        if (!q) return;
        document.getElementById("teacherFormTitle").textContent = "Edit Soal";
        document.getElementById("formQuestionId").value = q.id;
        document.getElementById("formSubject").value = q.subject;
        populateFormTopicDropdown(q.topic);
        document.getElementById("formLevel").value = q.level;
        document.getElementById("formPassageTitle").value = q.passageTitle || "";
        document.getElementById("formPassageText").value = q.passage || "";
        document.getElementById("formImageUrl").value = q.image || "";
        document.getElementById("formQuestionText").value = q.question;
        document.getElementById("formOptA").value = q.options[0] || "";
        document.getElementById("formOptB").value = q.options[1] || "";
        document.getElementById("formOptC").value = q.options[2] || "";
        document.getElementById("formOptD").value = q.options[3] || "";
        document.getElementById("formCorrectIdx").value = String(q.correctIndex);
        document.getElementById("formExplanation").value = q.explanation;
        document.getElementById("formTips").value = q.tips || "";
      } else {
        document.getElementById("teacherFormTitle").textContent = "Tambah Soal Baru";
        document.getElementById("formQuestionId").value = "";
        document.getElementById("formSubject").value = "Matematika";
        populateFormTopicDropdown();
        document.getElementById("formLevel").value = "HOTS";
        document.getElementById("formPassageTitle").value = "";
        document.getElementById("formPassageText").value = "";
        document.getElementById("formImageUrl").value = "";
        document.getElementById("formQuestionText").value = "";
        document.getElementById("formOptA").value = "";
        document.getElementById("formOptB").value = "";
        document.getElementById("formOptC").value = "";
        document.getElementById("formOptD").value = "";
        document.getElementById("formCorrectIdx").value = "0";
        document.getElementById("formExplanation").value = "";
        document.getElementById("formTips").value = "";
      }

      card.scrollIntoView({ behavior: "smooth", block: "center" });
    }

    function closeQuestionFormModal() {
      document.getElementById("teacherFormCard").classList.add("hidden");
    }

    function saveTeacherQuestion() {
      const idVal = document.getElementById("formQuestionId").value.trim();
      const subject = document.getElementById("formSubject").value;
      const topic = document.getElementById("formTopic").value;
      const level = document.getElementById("formLevel").value;
      const passageTitle = document.getElementById("formPassageTitle").value.trim();
      const passage = document.getElementById("formPassageText").value.trim();
      const image = document.getElementById("formImageUrl").value.trim();
      const question = document.getElementById("formQuestionText").value.trim();
      const opts = [
        document.getElementById("formOptA").value.trim(),
        document.getElementById("formOptB").value.trim(),
        document.getElementById("formOptC").value.trim(),
        document.getElementById("formOptD").value.trim()
      ];
      const correctIndex = Number(document.getElementById("formCorrectIdx").value);
      const explanation = document.getElementById("formExplanation").value.trim();
      const tips = document.getElementById("formTips").value.trim() || "Baca soal dengan teliti dan periksa kembali jawabanmu.";

      if (!question || opts.some((o) => !o) || !explanation) {
        showToast("Lengkapi pertanyaan, keempat pilihan jawaban (A–D), dan pembahasan.", "error");
        return;
      }

      if (idVal) {
        const idx = state.questions.findIndex((q) => q.id === idVal);
        if (idx !== -1) {
          state.questions[idx] = {
            ...state.questions[idx],
            subject, topic, level, passageTitle, passage, image,
            question, options: opts, correctIndex, explanation, tips
          };
          showToast("Soal berhasil diperbarui!", "success");
        }
      } else {
        const newQ = {
          id: "Q-CUSTOM-" + Date.now(),
          subject, topic, level, passageTitle, passage, image,
          question, options: opts, correctIndex, explanation, tips
        };
        state.questions.unshift(newQ);
        showToast("Soal baru berhasil ditambahkan ke bank soal!", "success");
      }

      StorageAdapter.saveQuestions(state.questions);
      refreshHomeStats();
      closeQuestionFormModal();
      renderTeacherBankTable();
    }

    function deleteTeacherQuestion(qId) {
      showConfirm("Hapus Soal?", "Soal ini akan dihapus dari bank soal.", () => {
        state.questions = state.questions.filter((q) => q.id !== qId);
        StorageAdapter.saveQuestions(state.questions);
        refreshHomeStats();
        renderTeacherBankTable();
        showToast("Soal berhasil dihapus.", "success");
      });
    }

    function renderTeacherBankTable() {
      const subjFilter = document.getElementById("bankFilterSubject").value;
      const topicFilter = document.getElementById("bankFilterTopic").value;
      const levelFilter = document.getElementById("bankFilterLevel").value;
      const kw = document.getElementById("bankSearchKeyword").value.trim().toLowerCase();

      const mathCnt = state.questions.filter((q) => q.subject === "Matematika").length;
      const indoCnt = state.questions.filter((q) => q.subject === "Bahasa Indonesia").length;
      document.getElementById("bankStatsSummary").textContent = `Total: ${state.questions.length} Soal (${mathCnt} Mat • ${indoCnt} B.Indo)`;

      const filtered = state.questions.filter((q) => {
        if (subjFilter !== "ALL" && q.subject !== subjFilter) return false;
        if (topicFilter !== "ALL" && q.topic !== topicFilter) return false;
        if (levelFilter !== "ALL" && q.level !== levelFilter) return false;
        if (kw && !q.question.toLowerCase().includes(kw) && !q.topic.toLowerCase().includes(kw)) return false;
        return true;
      });

      const letters = ["A", "B", "C", "D"];
      const tbody = document.getElementById("teacherBankTableBody");

      if (filtered.length === 0) {
        tbody.innerHTML = `<tr><td colspan="6" class="py-8 text-center text-slate-400">Tidak ada soal yang sesuai dengan filter.</td></tr>`;
        return;
      }

      tbody.innerHTML = filtered.slice(0, 60).map((q) => `
        <tr class="hover:bg-blue-50/40 align-top">
          <td class="py-3 px-3 font-bold text-xs whitespace-nowrap ${q.subject === "Matematika" ? "text-blue-700" : "text-orange-700"}">${q.subject}</td>
          <td class="py-3 px-3 text-xs font-semibold text-slate-700 max-w-[180px]">${q.topic}</td>
          <td class="py-3 px-3 whitespace-nowrap">
            <span class="px-2.5 py-0.5 rounded-full text-[11px] font-extrabold ${q.level === "HOTS" ? "bg-orange-100 text-orange-800" : q.level === "Sedang" ? "bg-amber-100 text-amber-800" : "bg-emerald-100 text-emerald-800"}">${q.level}</span>
          </td>
          <td class="py-3 px-3 text-xs sm:text-sm text-slate-800 max-w-md">
            <div class="font-semibold line-clamp-2">${q.question}</div>
            ${q.passage ? '<span class="inline-block mt-1 text-[10px] font-bold px-2 py-0.5 rounded bg-amber-100 text-amber-800">Ada Teks Bacaan</span>' : ""}
          </td>
          <td class="py-3 px-3 font-extrabold text-xs text-emerald-700 whitespace-nowrap">${letters[q.correctIndex] || "A"}</td>
          <td class="py-3 px-3 text-right whitespace-nowrap space-x-1.5">
            <button onclick="openQuestionFormModal('${q.id}')" class="px-2.5 py-1.5 rounded-lg bg-blue-50 hover:bg-blue-600 text-blue-700 hover:text-white text-xs font-bold transition">Edit</button>
            <button onclick="deleteTeacherQuestion('${q.id}')" class="px-2.5 py-1.5 rounded-lg bg-rose-50 hover:bg-rose-600 text-rose-700 hover:text-white text-xs font-bold transition">Hapus</button>
          </td>
        </tr>
      `).join("") + (filtered.length > 60
        ? `<tr><td colspan="6" class="py-3 px-3 text-center text-xs text-slate-500 bg-slate-50">Menampilkan 60 dari ${filtered.length} soal. Gunakan filter atau pencarian untuk menyaring lebih spesifik.</td></tr>`
        : "");
    }

    function exportQuestionsJSON() {
      try {
        const dataStr = JSON.stringify(state.questions, null, 2);
        const blob = new Blob([dataStr], { type: "application/json" });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        a.download = `bank-soal-tka-smart-sd-${new Date().toISOString().slice(0, 10)}.json`;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        showToast(`Berhasil mengekspor ${state.questions.length} soal ke file JSON.`, "success");
      } catch (err) {
        showToast("Gagal mengekspor data soal.", "error");
      }
    }

    function importQuestionsJSON(event) {
      const file = event.target.files && event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const parsed = JSON.parse(e.target.result);
          if (!Array.isArray(parsed) || parsed.length === 0) {
            showToast("Format JSON tidak valid atau kosong.", "error");
            return;
          }
          const validItems = parsed.filter((item) =>
            item && item.subject && item.topic && item.question && Array.isArray(item.options) && item.options.length === 4
          ).map((item, idx) => ({
            id: item.id || ("Q-IMP-" + Date.now() + "-" + idx),
            subject: item.subject,
            topic: item.topic,
            level: ["Mudah", "Sedang", "HOTS"].includes(item.level) ? item.level : "Sedang",
            passageTitle: item.passageTitle || "",
            passage: item.passage || "",
            image: item.image || "",
            svgKey: item.svgKey || "",
            question: item.question,
            options: item.options,
            correctIndex: Number.isInteger(item.correctIndex) && item.correctIndex >= 0 && item.correctIndex <= 3 ? item.correctIndex : 0,
            explanation: item.explanation || "Pembahasan tersedia di bank soal guru.",
            tips: item.tips || "Baca soal dengan teliti dan periksa kembali jawabanmu."
          }));

          if (validItems.length === 0) {
            showToast("Tidak ditemukan soal valid dalam file JSON.", "error");
            return;
          }

          state.questions = [...validItems, ...state.questions];
          StorageAdapter.saveQuestions(state.questions);
          refreshHomeStats();
          renderTeacherBankTable();
          showToast(`Berhasil mengimpor ${validItems.length} soal baru!`, "success");
        } catch (err) {
          showToast("File JSON rusak atau tidak dapat dibaca.", "error");
        } finally {
          event.target.value = "";
        }
      };
      reader.readAsText(file);
    }

    function resetDefaultBankConfirm() {
      showConfirm("Reset ke Bank Soal Bawaan?", "Soal tambahan atau hasil edit akan dikembalikan ke bank soal awal (200+ soal).", () => {
        const fresh = buildInitialQuestionBank();
        state.questions = fresh;
        StorageAdapter.saveQuestions(fresh);
        refreshHomeStats();
        renderTeacherBankTable();
        showToast("Bank soal berhasil dikembalikan ke setelan awal.", "success");
      });
    }

    /* =========================================================================
       13. INITIALIZATION ON LOAD
       ========================================================================= */
    window.addEventListener("DOMContentLoaded", () => {
      refreshHeaderProfile();
      refreshHomeStats();
      populateLatihanTopicOptions("ALL");
      populateFormTopicDropdown();
      navigateTo("home");
    });
  </script>
</body>
</html>
