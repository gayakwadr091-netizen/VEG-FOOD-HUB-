# VEG-FOOD-HUB-```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>VEG FOOD HUB • 3D Luxury Restaurant Digital Menu</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Luxury Display, Geometric Sans & Crisp Devanagari Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@700;800;900&family=Noto+Sans+Devanagari:wght@400;600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            display: ['Cinzel', 'serif'],
            sans: ['"Plus Jakarta Sans"', '"Noto Sans Devanagari"', 'sans-serif'],
            hindi: ['"Noto Sans Devanagari"', '"Plus Jakarta Sans"', 'sans-serif'],
          },
          colors: {
            obsidian: '#080706',
            espresso: '#120e0a',
            goldLight: '#ffe794',
            goldMid: '#f5b82e',
            goldDeep: '#b87614',
            crimsonGlow: '#dc2626',
            crimsonDeep: '#7f1d1d',
            emeraldPure: '#16a34a',
          },
        },
      },
    };
  </script>

  <style>
    body {
      font-family: 'Plus Jakarta Sans', 'Noto Sans Devanagari', sans-serif;
      background-color: #070605;
      background-image:
        radial-gradient(ellipse 85% 45% at 50% -5%, rgba(245, 158, 11, 0.24), transparent 65%),
        radial-gradient(circle at 10% 35%, rgba(220, 38, 38, 0.14), transparent 40%),
        radial-gradient(circle at 90% 55%, rgba(217, 119, 6, 0.14), transparent 42%),
        radial-gradient(ellipse 75% 50% at 50% 100%, rgba(180, 83, 9, 0.18), transparent 60%);
      color: #f8fafc;
      overflow-x: hidden;
      perspective: 1400px;
    }

    /* Architectural Luxury Gold Grid */
    .luxury-grid-bg {
      background-size: 44px 44px;
      background-image:
        linear-gradient(to right, rgba(245, 184, 46, 0.03) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(245, 184, 46, 0.03) 1px, transparent 1px);
    }

    /* 3D Embossed Metallic Flame Gold Typography */
    .text-3d-gold {
      background: linear-gradient(180deg, #fff8d6 0%, #ffd55a 32%, #f59e0b 68%, #9a4d06 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter:
        drop-shadow(0 2px 0 #592604)
        drop-shadow(0 4px 0 #3a1702)
        drop-shadow(0 12px 24px rgba(245, 158, 11, 0.45));
    }

    /* 3D Perspective Tilt Card */
    .tilt-card {
      transform-style: preserve-3d;
      transition: transform 0.18s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.25s ease, border-color 0.25s ease;
      position: relative;
      overflow: hidden;
    }

    .tilt-card::before {
      content: '';
      position: absolute;
      inset: 0;
      background: radial-gradient(
        circle at var(--mouse-x, 50%) var(--mouse-y, 50%),
        rgba(255, 226, 130, 0.14),
        transparent 60%
      );
      opacity: 0;
      transition: opacity 0.3s ease;
      pointer-events: none;
      z-index: 1;
    }

    .tilt-card:hover::before {
      opacity: 1;
    }

    .tilt-card-inner {
      transform: translateZ(16px);
      position: relative;
      z-index: 2;
    }

    /* Metallic Gold Foil Border Frame */
    .gold-frame {
      background: linear-gradient(160deg, rgba(26, 20, 14, 0.95) 0%, rgba(12, 10, 8, 0.98) 100%);
      border: 1px solid rgba(245, 184, 46, 0.35);
      box-shadow:
        0 20px 50px rgba(0, 0, 0, 0.85),
        inset 0 1px 0 rgba(255, 231, 148, 0.25),
        inset 0 0 30px rgba(245, 158, 11, 0.04);
    }

    /* 3D Tactile Buttons */
    .btn-3d-gold {
      background: linear-gradient(180deg, #ffe27a 0%, #f5b01e 55%, #c97a08 100%);
      color: #160d02;
      box-shadow:
        0 3px 0 #784203,
        0 6px 14px rgba(245, 176, 30, 0.3),
        inset 0 1px 0 rgba(255, 255, 255, 0.65);
      transition: transform 0.12s ease, box-shadow 0.12s ease, filter 0.15s ease;
    }
    .btn-3d-gold:hover {
      filter: brightness(1.07);
    }
    .btn-3d-gold:active {
      transform: translateY(2px);
      box-shadow: 0 1px 0 #784203, 0 3px 8px rgba(245, 176, 30, 0.25);
    }

    .btn-3d-crimson {
      background: linear-gradient(180deg, #f87171 0%, #dc2626 50%, #991b1b 100%);
      color: #ffffff;
      box-shadow:
        0 3px 0 #580c0c,
        0 6px 14px rgba(220, 38, 38, 0.32),
        inset 0 1px 0 rgba(255, 255, 255, 0.35);
      transition: transform 0.12s ease, box-shadow 0.12s ease, filter 0.15s ease;
    }
    .btn-3d-crimson:hover {
      filter: brightness(1.08);
    }
    .btn-3d-crimson:active {
      transform: translateY(2px);
      box-shadow: 0 1px 0 #580c0c, 0 3px 8px rgba(220, 38, 38, 0.25);
    }

    /* Animated Flame Shimmer on Ribbon */
    @keyframes shimmerSweep {
      0% { transform: translateX(-120%) skewX(-20deg); }
      100% { transform: translateX(260%) skewX(-20deg); }
    }
    .shimmer-bar {
      position: relative;
      overflow: hidden;
    }
    .shimmer-bar::after {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 35%;
      height: 100%;
      background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.35), transparent);
      animation: shimmerSweep 4s infinite ease-in-out;
      pointer-events: none;
    }

    /* Floating 3D Food Dish Bobbing */
    @keyframes float3D {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-7px) rotate(2deg); }
    }
    .animate-float-3d {
      animation: float3D 4.5s ease-in-out infinite;
    }

    /* 3D Studio Dish Pedestal */
    .dish-stage-3d {
      background: radial-gradient(circle at 50% 35%, rgba(255, 215, 100, 0.22), rgba(20, 14, 9, 0.94) 72%);
      box-shadow:
        inset 0 1px 1px rgba(255, 235, 160, 0.35),
        inset 0 -8px 18px rgba(0, 0, 0, 0.85),
        0 10px 22px rgba(0, 0, 0, 0.75);
      transition: transform 0.3s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.3s ease;
    }
    .tilt-card:hover .dish-stage-3d {
      transform: translateY(-4px) scale(1.04);
      box-shadow:
        inset 0 1px 2px rgba(255, 235, 160, 0.55),
        inset 0 -8px 18px rgba(0, 0, 0, 0.85),
        0 14px 28px rgba(245, 158, 11, 0.32);
    }
    .dish-svg-3d {
      filter: drop-shadow(0 10px 12px rgba(0, 0, 0, 0.85));
      transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .tilt-card:hover .dish-svg-3d {
      transform: translateY(-3px) scale(1.06) rotate(-2deg);
    }

    /* Glowing Ember Particles Canvas */
    #embers-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 0;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #0b0907;
    }
    ::-webkit-scrollbar-thumb {
      background: #473314;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #f5b82e;
    }
  </style>
</head>
<body class="luxury-grid-bg min-h-screen pb-32 selection:bg-amber-400 selection:text-black">

  <!-- Ambient 3D Golden Embers Canvas -->
  <canvas id="embers-canvas"></canvas>

  <!-- Toast Notification Banner (No alert() used) -->
  <div id="toast-container" class="fixed top-4 left-1/2 -translate-x-1/2 z-50 pointer-events-none transition-all duration-300 opacity-0 -translate-y-4">
    <div class="bg-gradient-to-r from-[#1f160c] via-[#2b1e10] to-[#1f160c] text-amber-200 font-bold px-5 py-2.5 rounded-full shadow-[0_10px_30px_rgba(0,0,0,0.85)] border border-amber-400/60 text-xs sm:text-sm flex items-center gap-2.5">
      <span class="w-2.5 h-2.5 rounded-full bg-amber-400 animate-ping"></span>
      <span id="toast-text">Added to Order / ऑर्डर में जोड़ा गया!</span>
    </div>
  </div>

  <!-- Main Content Wrapper -->
  <div class="relative z-10 max-w-5xl mx-auto px-3 sm:px-6 pt-4 sm:pt-7">

    <!-- ==================== 3D LUXURY RESTAURANT HERO HEADER ==================== -->
    <header class="tilt-card gold-frame rounded-[2rem] p-4 sm:p-7 relative overflow-hidden">
      <!-- Radial Golden & Crimson Halos -->
      <div class="absolute -top-24 left-1/2 -translate-x-1/2 w-80 sm:w-[32rem] h-64 bg-amber-500/20 blur-3xl rounded-full pointer-events-none"></div>
      <div class="absolute -bottom-24 right-10 w-64 h-48 bg-red-600/15 blur-3xl rounded-full pointer-events-none"></div>

      <div class="tilt-card-inner">
        <!-- Top Row: 100% Pure Veg Seal + Center 3D Brand Logo + Steamer Basket -->
        <div class="flex items-start justify-between gap-2">
          <!-- 100% Pure Veg Badge -->
          <div class="bg-white/95 text-emerald-800 border-2 border-emerald-600 rounded-2xl px-3 py-2 shadow-[0_8px_20px_rgba(22,163,74,0.3)] flex flex-col items-center shrink-0">
            <div class="flex items-center gap-1.5">
              <span class="w-5 h-5 border-2 border-emerald-600 rounded-sm flex items-center justify-center bg-white">
                <span class="w-2.5 h-2.5 rounded-full bg-emerald-600"></span>
              </span>
              <svg class="w-5 h-5 text-emerald-600" viewBox="0 0 24 24" fill="currentColor">
                <path d="M17,8C8,10 5.9,16.17 3.82,21.34L5.71,22L6.66,19.7C7.14,19.87 7.64,20 8,20C19,20 22,3 22,3C21,5 14,5.25 9,6.25C4,7.25 2,11.5 2,13.5C2,15.5 3.75,17.25 3.75,17.25C7,8 17,8 17,8Z"/>
              </svg>
            </div>
            <div class="font-black text-xs sm:text-sm leading-tight mt-1 tracking-tight text-emerald-800">100%</div>
            <div class="font-extrabold text-[11px] sm:text-xs leading-none text-emerald-700">Pure Veg</div>
            <div class="font-hindi font-bold text-[10px] text-emerald-900 mt-0.5">100% शुद्ध शाकाहारी</div>
          </div>

          <!-- Center 3D Embossed Title: VEG FOOD HUB -->
          <div class="flex-1 text-center px-1 pt-1">
            <div class="inline-flex items-center gap-1.5 px-3 py-0.5 rounded-full bg-amber-500/10 border border-amber-400/30 text-[10px] sm:text-xs font-bold text-amber-300 tracking-widest uppercase mb-1.5">
              <span>🔥</span>
              <span>VEG FOOD HUB • रेस्टोरेंट डिजिटल मेनू</span>
              <span>🔥</span>
            </div>

            <h1 class="font-display font-black text-4xl sm:text-6xl md:text-7xl tracking-wider leading-[0.95] text-3d-gold select-none">
              VEG<br class="sm:hidden" />
              <span class="inline-flex items-center justify-center">
                FO<span class="inline-block text-amber-400 mx-0.5 transform -translate-y-0.5 text-3xl sm:text-5xl md:text-6xl">🔥</span>OD
              </span><br />
              HUB
            </h1>

            <!-- Crimson & Gold Subtitle Banner -->
            <div class="mt-3 inline-block shimmer-bar bg-gradient-to-r from-[#6b1414] via-[#a31d1d] to-[#6b1414] border border-amber-400/60 rounded-full px-4 sm:px-7 py-1.5 shadow-[0_6px_20px_rgba(185,28,28,0.45)]">
              <p class="text-[11px] sm:text-sm md:text-base font-extrabold tracking-[0.14em] text-amber-200 uppercase">
                DIGITAL STREET FOOD MENU • FRESH &amp; HOT
              </p>
            </div>
            <p class="font-hindi text-xs sm:text-sm font-semibold text-amber-100/85 mt-1.5">
              वेज फूड हब • ताज़ा और गरमागरम स्ट्रीट फ़ूड (Lahod / लहौद)
            </p>
          </div>

          <!-- Right 3D Floating Bamboo Momo Steamer Illustration -->
          <div class="hidden sm:flex flex-col items-center justify-center bg-black/45 border border-amber-500/25 rounded-2xl p-2.5 shadow-xl animate-float-3d shrink-0">
            <svg class="w-16 h-16 drop-shadow-[0_10px_14px_rgba(0,0,0,0.9)]" viewBox="0 0 80 80" fill="none">
              <ellipse cx="40" cy="56" rx="30" ry="12" fill="#925822" stroke="#f5b82e" stroke-width="1.5"/>
              <path d="M10 44V56C10 62.6 23.4 68 40 68C56.6 68 70 62.6 70 56V44" fill="#b87333" stroke="#ffd55a" stroke-width="1.5"/>
              <ellipse cx="40" cy="44" rx="30" ry="12" fill="#4a2c11" stroke="#ffd55a" stroke-width="2"/>
              <circle cx="28" cy="42" r="7.5" fill="#fff5d6" stroke="#d9a05b" stroke-width="1.2"/>
              <circle cx="52" cy="42" r="7.5" fill="#fff5d6" stroke="#d9a05b" stroke-width="1.2"/>
              <circle cx="33" cy="35" r="7.5" fill="#fff8e3" stroke="#d9a05b" stroke-width="1.2"/>
              <circle cx="47" cy="35" r="7.5" fill="#fff8e3" stroke="#d9a05b" stroke-width="1.2"/>
              <ellipse cx="40" cy="44" rx="8" ry="4.5" fill="#dc2626" stroke="#1f1610" stroke-width="1.5"/>
              <path d="M30 22C28 17 32 13 30 8M40 20C38 15 42 11 40 6M50 22C48 17 52 13 50 8" stroke="#ffe794" stroke-opacity="0.7" stroke-width="2" stroke-linecap="round"/>
            </svg>
            <span class="text-[10px] font-bold text-amber-300 mt-1">Fresh Steamed</span>
          </div>
        </div>

        <!-- Restaurant Dine-In Table / Takeaway Selector Strip -->
        <div class="mt-4 pt-3.5 border-t border-amber-500/20 flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-2.5 bg-black/45 rounded-2xl p-3 border border-amber-400/20">
          <div class="flex items-center gap-2 text-xs sm:text-sm font-bold text-amber-200">
            <span class="text-base">🍽️</span>
            <span>Order Mode / टेबल या पार्सल चुनें:</span>
          </div>

          <div class="flex flex-wrap items-center gap-2">
            <select
              id="table-mode-select"
              aria-label="Select Dine-In Table or Takeaway"
              class="bg-[#1b140d] text-amber-200 text-xs sm:text-sm font-extrabold px-3.5 py-2 rounded-xl border border-amber-400/45 focus:outline-none focus:border-amber-300"
            >
              <option value="Takeaway / पार्सल">🥡 Takeaway / पार्सल (Parcel)</option>
              <option value="Table 01 (टेबल 1)">🪑 Dine-In: Table 01 (टेबल 1)</option>
              <option value="Table 02 (टेबल 2)">🪑 Dine-In: Table 02 (टेबल 2)</option>
              <option value="Table 03 (टेबल 3)">🪑 Dine-In: Table 03 (टेबल 3)</option>
              <option value="Table 04 (टेबल 4)">🪑 Dine-In: Table 04 (टेबल 4)</option>
              <option value="Table 05 (टेबल 5)">🪑 Dine-In: Table 05 (टेबल 5)</option>
              <option value="Table 06 (टेबल 6)">🪑 Dine-In: Table 06 (टेबल 6)</option>
              <option value="Table 07 (टेबल 7)">🪑 Dine-In: Table 07 (टेबल 7)</option>
              <option value="Table 08 (टेबल 8)">🪑 Dine-In: Table 08 (टेबल 8)</option>
              <option value="Table 09 (टेबल 9)">🪑 Dine-In: Table 09 (टेबल 9)</option>
              <option value="Table 10 (टेबल 10)">🪑 Dine-In: Table 10 (टेबल 10)</option>
            </select>

            <a
              href="#offers-pay-section"
              class="px-3 py-2 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-400/35 text-amber-200 text-xs font-extrabold transition flex items-center gap-1.5"
            >
              <span>📲</span>
              <span>UPI Pay QR</span>
            </a>
          </div>
        </div>
      </div>
    </header>

    <!-- ==================== SEARCH, CATEGORY TABS & 3D VIEW SWITCHER ==================== -->
    <section class="sticky top-2 z-30 mt-4 bg-[#100c08]/95 backdrop-blur-xl border border-amber-500/30 rounded-2xl p-2.5 sm:p-3.5 shadow-[0_14px_35px_rgba(0,0,0,0.85)]">
      <div class="flex flex-col lg:flex-row gap-2.5 items-stretch lg:items-center justify-between">
        <!-- Bilingual Live Search Bar -->
        <div class="relative flex-1">
          <span class="absolute left-3.5 top-1/2 -translate-y-1/2 text-amber-400 text-sm">🔍</span>
          <input
            id="search-input"
            type="text"
            placeholder="Search Momos, Paneer, Noodles, Combo / डिश खोजें..."
            class="w-full bg-black/70 text-amber-50 placeholder-amber-200/45 text-xs sm:text-sm rounded-xl pl-10 pr-8 py-2.5 border border-amber-500/25 focus:outline-none focus:border-amber-400 transition"
          />
          <button
            id="clear-search"
            type="button"
            class="hidden absolute right-2.5 top-1/2 -translate-y-1/2 text-amber-300 hover:text-white text-xs bg-amber-500/20 rounded-full w-5 h-5 flex items-center justify-center"
            aria-label="Clear search"
          >✕</button>
        </div>

        <!-- Category Filter Tabs -->
        <div id="category-tabs" class="flex items-center gap-1.5 overflow-x-auto pb-1 lg:pb-0">
          <button data-cat="all" class="cat-btn active shrink-0 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-extrabold btn-3d-gold">
            ✨ All / सभी
          </button>
          <button data-cat="momos" class="cat-btn shrink-0 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-white/5 text-amber-100 hover:bg-amber-500/15 border border-amber-500/20 transition">
            🥟 Momos Special / मोमोज
          </button>
          <button data-cat="chinese" class="cat-btn shrink-0 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-white/5 text-amber-100 hover:bg-amber-500/15 border border-amber-500/20 transition">
            🍜 Chinese &amp; Snacks / चाइनीज़
          </button>
          <button data-cat="offers" class="cat-btn shrink-0 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-red-950/60 text-amber-200 hover:bg-red-900/60 border border-red-500/40 transition">
            🔥 Offers &amp; Pay / ऑफर और पेमेंट
          </button>
        </div>

        <!-- 3D Photo Grid / Classic Menu View Toggle -->
        <div class="flex items-center gap-1 bg-black/70 p-1 rounded-xl border border-amber-500/25 shrink-0 self-end lg:self-auto">
          <button
            id="view-grid-btn"
            type="button"
            class="px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-extrabold btn-3d-gold transition"
          >
            📸 3D Photo Grid
          </button>
          <button
            id="view-list-btn"
            type="button"
            class="px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-bold text-amber-200/80 hover:text-amber-100 transition"
          >
            📋 Classic Menu View
          </button>
        </div>
      </div>
    </section>

    <!-- ==================== MENU SECTIONS CONTAINER ==================== -->
    <main id="menu-container" class="mt-5 space-y-7">
      <!-- Dynamically populated -->
    </main>

    <!-- Empty Search State -->
    <div id="empty-state" class="hidden text-center py-12 gold-frame rounded-3xl mt-5">
      <div class="text-4xl mb-2">🥟</div>
      <h3 class="text-lg font-extrabold text-amber-200">No Matching Dish Found / कोई डिश नहीं मिली</h3>
      <p class="text-xs sm:text-sm text-amber-100/60 mt-1">Try another keyword or reset filters / कृपया दूसरा नाम खोजें।</p>
      <button id="reset-filters-btn" class="mt-4 px-5 py-2.5 btn-3d-gold font-extrabold rounded-xl text-xs sm:text-sm">
        View Full Menu / पूरा मेनू देखें
      </button>
    </div>

    <!-- ==================== SPECIAL OFFERS + PAY HERE (UPI QR) SECTION ==================== -->
    <section id="offers-pay-section" class="mt-7 grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
      <!-- Left 7 Cols: SPECIAL OFFERS (HOT DEAL COMBO @ ₹49) -->
      <div class="lg:col-span-7 tilt-card gold-frame rounded-3xl p-4 sm:p-6 border-2 border-amber-400/60 relative overflow-hidden flex flex-col justify-between">
        <div class="absolute -right-10 -top-10 w-44 h-44 bg-red-600/20 blur-2xl rounded-full pointer-events-none"></div>

        <div class="tilt-card-inner flex flex-col justify-between h-full">
          <div>
            <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
              <div class="inline-flex items-center gap-2 bg-gradient-to-r from-red-800 via-red-600 to-red-800 border border-amber-300/70 px-4 py-1 rounded-full shadow-lg">
                <span class="text-amber-300 text-xs">★</span>
                <span class="font-display font-black text-xs sm:text-sm tracking-widest text-amber-100 uppercase">
                  SPECIAL OFFERS • स्पेशल ऑफर
                </span>
                <span class="text-amber-300 text-xs">★</span>
              </div>

              <span class="bg-red-600 text-white text-[11px] font-black uppercase tracking-wider px-3 py-1 rounded-full shadow animate-pulse border border-amber-300/50">
                🔥 HOT DEAL
              </span>
            </div>

            <div class="bg-black/60 border border-amber-400/35 rounded-2xl p-4 flex flex-col sm:flex-row items-center gap-4">
              <!-- Clickable 3D Combo Visual -->
              <button
                type="button"
                id="combo-preview-trigger"
                class="dish-stage-3d w-24 h-24 rounded-2xl border border-amber-400/40 flex items-center justify-center shrink-0 relative cursor-pointer"
                title="Tap to view 3D Combo Photo"
              >
                <div id="combo-3d-thumb" class="w-20 h-20 dish-svg-3d"></div>
                <span class="absolute bottom-1 right-1 bg-black/80 text-amber-300 text-[9px] font-bold px-1.5 py-0.5 rounded-md border border-amber-400/30">
                  3D 🔍
                </span>
              </button>

              <div class="text-center sm:text-left">
                <div class="text-amber-400 font-black text-xs uppercase tracking-wider">COMBO OFFER • कॉम्बो ऑफर</div>
                <h3 class="text-xl sm:text-2xl font-black text-white mt-0.5">
                  Any Momos + Fries <span class="text-amber-300">@ ₹49</span>
                </h3>
                <p class="font-hindi text-xs sm:text-sm text-amber-100/80 mt-1">
                  कोई भी मोमोज + फ्राइज सिर्फ <strong class="text-amber-300">₹49</strong> में! अपनी पसंद का फ्लेवर चुनें:
                </p>
              </div>
            </div>
          </div>

          <!-- Combo Flavor Selector & Add Button -->
          <div class="mt-4 flex flex-col sm:flex-row items-stretch sm:items-center gap-2.5">
            <select
              id="combo-momo-select"
              aria-label="Choose Momos flavor for Combo"
              class="flex-1 bg-[#1a130c] text-amber-100 text-xs sm:text-sm font-bold px-3.5 py-3 rounded-xl border border-amber-400/40 focus:outline-none focus:border-amber-300"
            >
              <option value="Veg Steam Momos">🥟 Veg Steam Momos + Fries</option>
              <option value="Veg Fried Momos">🔥 Veg Fried Momos + Fries</option>
              <option value="Soya Steam Momos">🌿 Soya Steam Momos + Fries</option>
              <option value="Soya Fried Momos">✨ Soya Fried Momos + Fries</option>
              <option value="Paneer Momos">🧀 Paneer Momos + Fries</option>
              <option value="Kurkure Momos">💥 Kurkure Momos + Fries</option>
            </select>

            <button
              id="add-combo-btn"
              type="button"
              class="btn-3d-crimson px-5 py-3 rounded-xl font-black text-xs sm:text-sm flex items-center justify-center gap-2 shrink-0"
            >
              <span>+ Add Combo / जोड़ें</span>
              <span class="bg-black/30 px-2 py-0.5 rounded text-amber-200">₹49</span>
            </button>
          </div>
        </div>
      </div>

      <!-- Right 5 Cols: PAY HERE / UPI QR CODE CARD (Matching Poster Bottom-Right) -->
      <div class="lg:col-span-5 tilt-card gold-frame rounded-3xl p-4 sm:p-5 border-2 border-amber-400/60 flex flex-col justify-between">
        <div class="tilt-card-inner">
          <div class="flex items-center justify-between gap-2 mb-3">
            <span class="font-display font-black text-xs sm:text-sm tracking-widest text-amber-300 uppercase">
              💳 PAY HERE • ऑनलाइन पेमेंट
            </span>
            <span class="px-2.5 py-0.5 rounded-full bg-purple-600/25 border border-purple-400/40 text-purple-200 text-[10px] font-extrabold">
              PhonePe / UPI
            </span>
          </div>

          <div class="flex items-center gap-3.5 bg-black/55 border border-amber-400/25 rounded-2xl p-3">
            <!-- Crisp Scannable-Style UPI QR Graphic with PhonePe Center Emblem -->
            <div class="bg-white p-2 rounded-xl shadow-lg shrink-0">
              <svg class="w-24 h-24 sm:w-28 sm:h-28" viewBox="0 0 120 120" fill="none">
                <rect width="120" height="120" rx="6" fill="#ffffff"/>
                <!-- Top-Left Finder Pattern -->
                <rect x="8" y="8" width="28" height="28" rx="3" stroke="#111827" stroke-width="5"/>
                <rect x="16" y="16" width="12" height="12" rx="1.5" fill="#111827"/>
                <!-- Top-Right Finder Pattern -->
                <rect x="84" y="8" width="28" height="28" rx="3" stroke="#111827" stroke-width="5"/>
                <rect x="92" y="16" width="12" height="12" rx="1.5" fill="#111827"/>
                <!-- Bottom-Left Finder Pattern -->
                <rect x="8" y="84" width="28" height="28" rx="3" stroke="#111827" stroke-width="5"/>
                <rect x="16" y="92" width="12" height="12" rx="1.5" fill="#111827"/>
                <!-- QR Data Modules -->
                <g fill="#111827">
                  <rect x="44" y="10" width="6" height="6"/><rect x="56" y="10" width="12" height="6"/><rect x="72" y="16" width="6" height="12"/>
                  <rect x="44" y="24" width="12" height="6"/><rect x="62" y="28" width="6" height="10"/><rect x="10" y="44" width="12" height="6"/>
                  <rect x="28" y="44" width="8" height="12"/><rect x="14" y="60" width="10" height="12"/><rect x="30" y="68" width="6" height="8"/>
                  <rect x="84" y="44" width="12" height="6"/><rect x="102" y="44" width="10" height="12"/><rect x="88" y="62" width="14" height="6"/>
                  <rect x="104" y="68" width="8" height="12"/><rect x="44" y="84" width="10" height="6"/><rect x="62" y="84" width="12" height="8"/>
                  <rect x="46" y="98" width="14" height="12"/><rect x="68" y="100" width="10" height="10"/><rect x="86" y="88" width="12" height="10"/>
                  <rect x="102" y="96" width="10" height="14"/><rect x="84" y="104" width="12" height="8"/>
                </g>
                <!-- PhonePe Purple Center Logo -->
                <circle cx="60" cy="60" r="16" fill="#5f259f" stroke="#ffffff" stroke-width="3"/>
                <text x="60" y="66" text-anchor="middle" fill="#ffffff" font-family="sans-serif" font-weight="900" font-size="18">पे</text>
              </svg>
            </div>

            <!-- UPI ID & One-Click Copy + Direct UPI App Pay -->
            <div class="flex-1 min-w-0">
              <div class="text-[11px] font-bold text-amber-200/75 uppercase">UPI ID / यूपीआई आईडी</div>
              <div class="mt-0.5 bg-black/80 border border-amber-400/35 rounded-lg px-2.5 py-1.5 font-mono text-xs sm:text-sm font-extrabold text-amber-300 truncate select-all">
                Q303977429@ybl
              </div>

              <div class="mt-2.5 flex flex-col gap-1.5">
                <button
                  type="button"
                  onclick="copyUpiId()"
                  class="w-full py-1.5 px-3 rounded-lg bg-white/10 hover:bg-white/20 text-amber-100 font-extrabold text-xs border border-amber-400/30 transition flex items-center justify-center gap-1.5"
                >
                  <span>📋</span>
                  <span>Copy UPI ID / कॉपी करें</span>
                </button>

                <a
                  id="section-upi-pay-link"
                  href="upi://pay?pa=Q303977429@ybl&pn=Veg%20Food%20Hub&cu=INR"
                  class="w-full py-2 px-3 rounded-lg btn-3d-gold font-black text-xs flex items-center justify-center gap-1.5 text-center"
                >
                  <span>⚡</span>
                  <span>Pay via UPI App / पे करें</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== LUXURY CONTACT FOOTER ==================== -->
    <footer class="mt-7 shimmer-bar bg-gradient-to-r from-[#4a0d0d] via-[#7f1616] to-[#4a0d0d] border-2 border-amber-400/60 rounded-3xl p-4 sm:p-5 shadow-[0_14px_35px_rgba(127,22,22,0.55)]">
      <div class="flex flex-col sm:flex-row items-center justify-between gap-3 text-center sm:text-left">
        <div class="flex items-center gap-3">
          <a
            href="https://wa.me/919301649464"
            target="_blank"
            rel="noopener noreferrer"
            class="w-11 h-11 rounded-2xl bg-emerald-500 hover:bg-emerald-400 text-white flex items-center justify-center shadow-lg transition shrink-0"
            aria-label="Chat on WhatsApp"
          >
            <svg class="w-6 h-6" viewBox="0 0 24 24" fill="currentColor">
              <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824z"/>
            </svg>
          </a>
          <div>
            <div class="text-xs sm:text-sm font-bold text-amber-200">
              Contact / Order Now • अभी ऑर्डर करें:
            </div>
            <a href="tel:9301649464" class="text-2xl sm:text-3xl font-black text-white tracking-wider hover:text-amber-300 transition">
              9301649464
            </a>
          </div>
        </div>

        <div class="text-xs sm:text-sm font-bold text-amber-100/90 bg-black/35 px-4 py-2 rounded-2xl border border-amber-400/25">
          <div>📍 Location: <span class="text-amber-300">Lahod (लहौद)</span></div>
          <div class="text-[11px] text-emerald-300 mt-0.5">100% Pure Veg • Fresh &amp; Hot</div>
        </div>
      </div>
    </footer>
  </div>

  <!-- ==================== FLOATING 3D ORDER BAR ==================== -->
  <div id="floating-cart-bar" class="fixed bottom-3 left-1/2 -translate-x-1/2 w-[94%] max-w-2xl z-40 transition-all duration-300 translate-y-28 opacity-0 pointer-events-none">
    <div class="bg-[#130e09]/95 backdrop-blur-xl border-2 border-amber-400 rounded-2xl p-3 sm:px-5 sm:py-3.5 shadow-[0_14px_40px_rgba(0,0,0,0.92)] flex items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="relative btn-3d-gold w-11 h-11 rounded-xl flex items-center justify-center font-black text-lg">
          🛒
          <span id="bar-item-count" class="absolute -top-2 -right-2 bg-red-600 text-white text-xs font-black w-6 h-6 rounded-full flex items-center justify-center border-2 border-[#130e09]">
            0
          </span>
        </div>
        <div>
          <div class="text-[11px] sm:text-xs text-amber-200/80 font-bold">Total Bill / कुल राशि</div>
          <div class="text-xl sm:text-2xl font-black text-amber-300 leading-none">
            ₹<span id="bar-total-price">0</span>
          </div>
        </div>
      </div>

      <button
        id="open-cart-btn"
        type="button"
        class="btn-3d-gold font-black text-xs sm:text-base px-4 sm:px-6 py-3 rounded-xl flex items-center gap-2"
      >
        <span>View Order / ऑर्डर देखें</span>
        <span>➔</span>
      </button>
    </div>
  </div>

  <!-- ==================== 3D ORDER SUMMARY, UPI CHECKOUT & WHATSAPP DRAWER ==================== -->
  <div id="cart-modal" class="fixed inset-0 z-50 hidden">
    <div id="cart-backdrop" class="absolute inset-0 bg-black/85 backdrop-blur-md"></div>

    <div class="relative z-10 max-w-lg mx-auto mt-4 sm:mt-8 gold-frame rounded-3xl overflow-hidden flex flex-col max-h-[92vh] mx-3 sm:mx-auto border-2 border-amber-400/60">
      <!-- Modal Header -->
      <div class="bg-gradient-to-r from-[#23180e] to-[#140e08] px-5 py-3.5 border-b border-amber-500/25 flex items-center justify-between">
        <div>
          <h2 class="text-lg sm:text-xl font-black text-amber-300 flex items-center gap-2">
            <span>🧾</span> Order Summary &amp; Checkout
          </h2>
          <p class="text-xs text-amber-100/70">VEG FOOD HUB • 100% Pure Veg (Lahod)</p>
        </div>
        <button id="close-cart-btn" class="w-9 h-9 rounded-full bg-white/10 hover:bg-white/20 text-amber-200 font-bold flex items-center justify-center transition">
          ✕
        </button>
      </div>

      <!-- Scrollable Cart Content -->
      <div class="p-4 sm:p-5 overflow-y-auto space-y-4 flex-1">
        <!-- Dine-In Table / Takeaway Sync in Checkout -->
        <div class="bg-black/55 border border-amber-400/25 rounded-2xl p-3 flex items-center justify-between gap-2">
          <span class="text-xs font-bold text-amber-200">🍽️ Table / Mode:</span>
          <select
            id="modal-table-select"
            class="bg-[#1b140d] text-amber-200 text-xs font-extrabold px-3 py-1.5 rounded-xl border border-amber-400/40 focus:outline-none"
          >
            <option value="Takeaway / पार्सल">🥡 Takeaway / पार्सल</option>
            <option value="Table 01 (टेबल 1)">🪑 Table 01 (टेबल 1)</option>
            <option value="Table 02 (टेबल 2)">🪑 Table 02 (टेबल 2)</option>
            <option value="Table 03 (टेबल 3)">🪑 Table 03 (टेबल 3)</option>
            <option value="Table 04 (टेबल 4)">🪑 Table 04 (टेबल 4)</option>
            <option value="Table 05 (टेबल 5)">🪑 Table 05 (टेबल 5)</option>
            <option value="Table 06 (टेबल 6)">🪑 Table 06 (टेबल 6)</option>
            <option value="Table 07 (टेबल 7)">🪑 Table 07 (टेबल 7)</option>
            <option value="Table 08 (टेबल 8)">🪑 Table 08 (टेबल 8)</option>
            <option value="Table 09 (टेबल 9)">🪑 Table 09 (टेबल 9)</option>
            <option value="Table 10 (टेबल 10)">🪑 Table 10 (टेबल 10)</option>
          </select>
        </div>

        <!-- Cart Items List -->
        <div id="cart-items-list" class="space-y-2.5"></div>

        <!-- Customer Note -->
        <div>
          <label for="customer-note" class="block text-xs font-bold text-amber-200/80 mb-1">
            Name / Special Instructions (आपका नाम / विशेष निर्देश):
          </label>
          <input
            id="customer-note"
            type="text"
            placeholder="e.g., Rahul - Extra spicy chutney / पैक कर दें"
            class="w-full bg-black/70 text-white placeholder-gray-500 text-xs sm:text-sm rounded-xl px-3.5 py-2.5 border border-amber-500/25 focus:outline-none focus:border-amber-400"
          />
        </div>

        <!-- Instant Dynamic UPI Payment Box Inside Checkout -->
        <div class="bg-gradient-to-br from-[#1f160d] to-[#110c07] border border-amber-400/40 rounded-2xl p-3.5">
          <div class="flex items-center justify-between gap-2 mb-2">
            <span class="text-xs font-black text-amber-300 uppercase">💳 Instant UPI Payment (PhonePe / GPay)</span>
            <button
              type="button"
              onclick="copyUpiId()"
              class="text-[11px] font-bold text-amber-200 underline hover:text-white"
            >
              Copy: Q303977429@ybl
            </button>
          </div>
          <a
            id="checkout-upi-btn"
            href="upi://pay?pa=Q303977429@ybl&pn=Veg%20Food%20Hub&cu=INR"
            class="w-full py-2.5 px-4 rounded-xl btn-3d-gold font-black text-xs sm:text-sm flex items-center justify-center gap-2 text-center"
          >
            <span>⚡ Pay ₹<span id="upi-btn-amount">0</span> via UPI App / पे करें</span>
          </a>
        </div>
      </div>

      <!-- Modal Footer -->
      <div class="bg-[#0d0a07] px-4 sm:px-5 py-3.5 border-t border-amber-500/25 space-y-2.5">
        <div class="flex items-center justify-between">
          <span class="text-sm sm:text-base font-bold text-amber-100">Total Payable / कुल राशि:</span>
          <span class="text-2xl font-black text-amber-300">₹<span id="modal-total-price">0</span></span>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
          <button
            id="copy-order-btn"
            type="button"
            class="w-full py-3 px-4 rounded-xl bg-white/10 hover:bg-white/20 text-amber-100 font-extrabold text-xs sm:text-sm border border-amber-400/30 transition flex items-center justify-center gap-2"
          >
            <span>📋</span>
            <span>Copy Order / कॉपी करें</span>
          </button>

          <a
            id="whatsapp-order-btn"
            href="#"
            target="_blank"
            rel="noopener noreferrer"
            class="w-full py-3 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-black text-xs sm:text-sm shadow-lg shadow-emerald-950 transition flex items-center justify-center gap-2 text-center"
          >
            <span>💬</span>
            <span>Send on WhatsApp</span>
          </a>
        </div>

        <div class="text-center">
          <button id="clear-cart-btn" type="button" class="text-xs text-red-400 hover:text-red-300 underline font-semibold">
            Clear Cart / ऑर्डर खाली करें
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== 3D STUDIO DISH PHOTO LIGHTBOX MODAL ==================== -->
  <div id="dish-preview-modal" class="fixed inset-0 z-50 hidden">
    <div id="dish-preview-backdrop" class="absolute inset-0 bg-black/85 backdrop-blur-md"></div>

    <div class="relative z-10 max-w-md mx-auto mt-8 sm:mt-14 gold-frame rounded-[2rem] overflow-hidden mx-3 sm:mx-auto border-2 border-amber-400/70 shadow-[0_25px_70px_rgba(0,0,0,0.95)]">
      <div class="bg-gradient-to-r from-[#24180c] to-[#130d07] px-5 py-3.5 border-b border-amber-500/25 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="w-4 h-4 bg-white border-2 border-emerald-600 rounded-sm flex items-center justify-center">
            <span class="w-2 h-2 rounded-full bg-emerald-600"></span>
          </span>
          <span id="preview-badge" class="text-[11px] font-extrabold uppercase tracking-wider text-amber-300">
            3D STUDIO VIEW
          </span>
        </div>
        <button id="close-preview-btn" type="button" class="w-8 h-8 rounded-full bg-white/10 hover:bg-white/20 text-amber-200 font-bold flex items-center justify-center transition">
          ✕
        </button>
      </div>

      <div class="p-5 sm:p-6 text-center">
        <div class="tilt-card dish-stage-3d w-52 h-52 sm:w-60 sm:h-60 mx-auto rounded-3xl border-2 border-amber-400/45 flex items-center justify-center relative">
          <div class="tilt-card-inner w-44 h-44 sm:w-52 sm:h-52 flex items-center justify-center">
            <div id="preview-3d-art" class="w-full h-full dish-svg-3d animate-float-3d"></div>
          </div>
          <span class="absolute bottom-2.5 px-3 py-0.5 rounded-full bg-black/75 border border-amber-400/35 text-[10px] font-bold text-amber-200">
            ✨ 3D Studio Dish Render • ताज़ा और गरमागरम
          </span>
        </div>

        <h3 id="preview-en-title" class="mt-4 text-xl sm:text-2xl font-black text-white"></h3>
        <div id="preview-hi-title" class="font-hindi text-sm sm:text-base font-bold text-amber-300"></div>
        <p id="preview-desc" class="text-xs sm:text-sm text-amber-100/75 mt-2 leading-relaxed"></p>

        <div id="preview-tags" class="mt-3 flex flex-wrap items-center justify-center gap-1.5"></div>
        <div id="preview-actions" class="mt-5 grid grid-cols-2 gap-2.5"></div>
      </div>
    </div>
  </div>

  <!-- ==================== INTERACTIVE 3D, CART & UPI SCRIPT ==================== -->
  <script>
    const UPI_ID = 'Q303977429@ybl';
    const WHATSAPP_NUMBER = '919301649464';

    /**
     * Custom 3D Studio Culinary SVG Generator for all 14 dishes + Combo Offer
     */
    function get3DDishSVG(dishId) {
      const arts = {
        'veg-steam-momos': `
          <svg viewBox="0 0 120 120" class="w-full h-full" fill="none">
            <defs>
              <radialGradient id="steamGrad" cx="40%" cy="35%" r="65%">
                <stop offset="0%" stop-color="#fffdf7"/>
                <stop offset="65%" stop-color="#f5e6c8"/>
                <stop offset="100%" stop-color="#c9a875"/>
              </radialGradient>
              <linearGradient id="bambooRim" x1="0" y1="0" x2="1" y2="1">
                <stop offset="0%" stop-color="#d9944a"/>
                <stop offset="50%" stop-color="#9e5e22"/>
                <stop offset="100%" stop-color="#693b10"/>
              </linearGradient>
            </defs>
            <ellipse cx="60" cy="86" rx="46" ry="18" fill="#542e0c"/>
            <path d="M14 66V84C14 94 34.6 102 60 102C85.4 102 106 94 106 84V66" fill="url(#bambooRim)" stroke="#f6c042" stroke-width="1.5"/>
            <ellipse cx="60" cy="66" rx="46" ry="18" fill="#3a2008" stroke="#ffe082" stroke-width="2"/>
            <ellipse cx="60" cy="67" rx="38" ry="13" fill="#2d6a31"/>
            <ellipse cx="42" cy="64" rx="12" ry="9.5" fill="url(#steamGrad)" stroke="#bfa06a" stroke-width="0.8"/>
            <path d="M38 57L42 61L46 57M40 56L42 61L44 56" stroke="#c49e63" stroke-width="1"/>
            <ellipse cx="78" cy="64" rx="12" ry="9.5" fill="url(#steamGrad)" stroke="#bfa06a" stroke-width="0.8"/>
            <path d="M74 57L78 61L82 57M76 56L78 61L80 56" stroke="#c49e63" stroke-width="1"/>
            <ellipse cx="48" cy="54" rx="11.5" ry="9" fill="url(#steamGrad)" stroke="#bfa06a" stroke-width="0.8"/>
            <ellipse cx="72" cy="54" rx="11.5" ry="9" fill="url(#steamGrad)" stroke="#bfa06a" stroke-width="0.8"/>
            <ellipse cx="60" cy="73" rx="12" ry="9.5" fill="url(#steamGrad)" stroke="#bfa06a" stroke-width="0.8"/>
            <ellipse cx="60" cy="62" rx="11" ry="6.5" fill="#18120e" stroke="#f5b82e" stroke-width="1"/>
            <ellipse cx="60" cy="61.5" rx="8.5" ry="4.5" fill="#dc2626"/>
            <path d="M44 38C41 31 47 26 44 19M60 35C57 28 63 23 60 16M76 38C73 31 79 26 76 19" stroke="#fff3c4" stroke-opacity="0.75" stroke-width="2.2" stroke-linecap="round"/>
          </svg>
        `,
        'veg-fried-momos': `
          <svg viewBox="0 0 120 120" class="w-full h-full" fill="none">
            <defs>
              <radialGradient id="friedGold" cx="35%" cy="30%" r="70%">
                <stop offset="0%" stop-color="#fde08d"/>
                <stop offset="55%" stop-color="#d97706"/>
                <stop offset="100%" stop-color="#78350f"/>
              </radialGradient>
            </defs>
            <ellipse cx="60" cy="84" rx="48" ry="18" fill="#171412" stroke="#f5b82e" stroke-width="1.4"/>
            <ellipse cx="60" cy="82" rx="40" ry="13" fill="#241f1b"/>
            <ellipse cx="43" cy="75" rx="13" ry="10" fill="url(#friedGold)" stroke="#92400e" stroke-width="1"/>
            <ellipse cx="76" cy="75" rx="13" ry="10" fill="url(#friedGold)" stroke="#92400e" stroke-width="1"/>
            <ellipse cx="52" cy="64" rx="12.5" ry="9.5" fill="url(#friedGold)" stroke="#92400e" stroke-width="1"/>
            <ellipse cx="69" cy="65" rx="12.5" ry="9.5" fill="url(#friedGold)" stroke="#92400e" stroke-width="1"/>
            <ellipse cx="60" cy="79" rx="13" ry="10" fill="url(#friedGold)" stroke="#92400e" stroke-width="1"/>
            <circle cx="50" cy="61" r="1.2" fill="#ef4444"/><circle cx="67" cy="63" r="1.2" fill="#ef4444"/>
            <ellipse cx="92" cy="87" rx="12" ry="6.5" fill="#111" stroke="#fbbf24" stroke-width="1"/>
            <ellipse cx="92" cy="86" rx="9" ry="4.5" fill="#b91c1c"/>
          </svg>
        `,
        'soya-steam-momos': `
          <svg viewBox="0 0 120 120" class="w-full h-full" fill="none">
            <defs>
              <radialGradient id="soyaSteam" cx="38%" cy="32%" r="68%">
                <stop offset="0%" stop-color="#fff8eb"/>
                <stop offset="60%" stop-color="#edd5b1"/>
                <stop offset="100%" stop-color="#b58954"/>
              </radialGradient>
            </defs>
            <ellipse cx="60" cy="85" rx="46" ry="17" fill="#4b2a0b" stroke="#f5b82e" stroke-width="1.5"/>
            <ellipse cx="60" cy="70" rx="44" ry="16" fill="#7c4718" stroke="#ffd55a" stroke-width="1.6"/>
            <ellipse cx="44" cy="67" rx="12.5" ry="9.5" fill="url(#soyaSteam)" stroke="#a87c49" stroke-width="0.9"/>
            <ellipse cx="76" cy="67" rx="12.5" ry="9.5" fill="url(#soyaSteam)" stroke="#a87c49" stroke-width="0.9"/>
            <ellipse cx="60" cy="58" rx="12.5" ry="9.5" fill="url(#soyaSteam)" stroke="#a87c49" stroke-width="0.9"/>
            <ellipse cx="60" cy="74" rx="13" ry="10" fill="url(#soyaSteam)" stroke="#a87c49" stroke-width="0.9"/>
            <ellipse cx="32" cy="83" rx="10" ry="5" fill="#15803d" stroke="#fff" stroke-width="0.8"/>
            <ellipse cx="88" cy="83" rx="10" ry="5" fill="#dc2626" stroke="#fff" stroke-width="0.8"/>
            <path d="M50 37C48 31 53 26 50 20M68 37C66 31 71 26 68 20" stroke="#ffe794" stroke-opacity="0.7" stroke-width="2" stroke-linecap="round"/>
          </svg>
        `,
        'soya-fried-momos': `
          <svg viewBox="0 0 120 120" class="w-full h-full" fill="none">
            <defs>
              <radialGradient id="soyaBronze" cx="35%" cy="30%" r="70%">
                <stop offset="0%" stop-color="#fcd34d"/>
                <stop offset="55%" stop-color="#b45309"/>
                <stop offset="100%" stop-color="#5c2406"/>
              </radialGradient>
            </defs>
            <ellipse cx="60" cy="84" rx="47" ry="17" fill="#1c1612" stroke="#f5b82e" stroke-width="1.5"/>
            <ellipse cx="45" cy="73" rx="13" ry="10" fill="url(#soyaBronze)" stroke="#78350f"/>
            <ellipse cx="75" cy="73" rx="13" ry="10" fill="url(#soyaBronze)" stroke="#78350f"/>
            <ellipse cx="60" cy="61" rx="13" ry="10" fill="url(#soyaBronze)" stroke="#78350f"/>
            <ellipse cx="60" cy="77" rx="13.5" ry="10" fill="url(#soyaBronze)" stroke="#78350f"/>
            <circle cx="57" cy="57" r="2" fill="#22c55e"/><circle cx="63" cy="73" r="2" fill="#22c55e"/>
            <ellipse cx="89" cy="86" rx="11" ry="5.5" fill="#dc2626" stroke="#fbbf24" stroke-width="1"/>
          </svg>
        `,
        'paneer-steam-momos': `
          <svg viewBox="0 0 120 120" class="w-full h-full" fill="none">
            <defs>
              <radialGradient id="paneerPearl" cx="38%" cy="30%" r="68%">
                <stop offset="0%" stop-color="#ffffff"/>
                <stop offset="65%" stop-color="#fef3c7"/>
                <stop offset="100%" stop-color="#d6b47c"/>
              </radialGradient>
            </defs>
            <ellipse cx="60" cy="85" rx="47" ry="17" fill="#261c12" stroke="#fbbf24" stroke-width="1.6"/>
            <ellipse cx="43" cy="73" rx="13" ry="10" fill="url(#paneerPearl)" stroke="#d4a359"/>
            <ellipse cx="77" cy="73" rx="13" ry="10" fill="url(#paneerPearl)" stroke="#d4a359"/>
            <ellipse cx="60" cy="61" rx="13" ry="10" fill="url(#paneerPearl)" stroke="#d4a359"/>
            <ellipse cx="60" cy="77" rx="13.5" ry="10" fill="url(#paneerPearl)" stroke="#d4a359"/>
            <rect x="54" y="54" width="12" height="8" rx="2" fill="#fffbeb" stroke="#f59e0b" stroke-width="1"/>
            <circle cx="60" cy="58" r="1.5" fill="#ef4444"/>
            <path d="M47 36C45 30 50 25 47 19M71 36C69 30 74 25 71 19" stroke="#fff" stroke-opacity="0.75" stroke-width="2" stroke-linecap="round"/>
          </svg>
        `,
        'paneer-fried-momos': `
          <svg viewBox="0 0 120 120" class="w-full h-full" fill="none">
            <defs>
              <radialGradient id="paneerGold" cx="35%" cy="28%" r="70%">
                <stop offset="0%" stop-color="#fef08a"/>
                <stop offset="50%" stop-color="#eab308"/>
                <stop offset="100%" stop-color="#854d0e"/>
              </radialGradient>
            </defs>
            <ellipse cx="60" cy="84" rx="48" ry="17" fill="#18120c" stroke="#ffd55a" stroke-width="1.8"/>
            <ellipse cx="43" cy="73" rx="13.5" ry="10.5" fill="url(#paneerGold)" stroke="#713f12"/>
            <ellipse cx="77" cy="73" rx="13.5" ry="10.5" fill="url(#paneerGold)" stroke="#713f12"/>
            <ellipse cx="60" cy="60" rx="13.5" ry="10.5" fill="url(#paneerGold)" stroke="#713f12"/>
            <ellipse cx="60" cy="77" rx="14" ry="10.5" fill="url(#paneerGold)" stroke="#713f12"/>
            <path d="M60 36L62 41L67 43L62 45L60 50L58 45L53 43L58 41Z" fill="#fde047"/>
            <ellipse cx="90" cy="86" rx="11" ry="5.5" fill="#dc2626" stroke="#fde047" stroke-width="1"/>
          </svg>
        `,
        'kurkure-momos': `
          <svg viewBox="0 0 120 120" class="w-full h-full" fill="none">
            <defs>
              <radialGradient id="kurkureFire" cx="35%" cy="30%" r="70%">
                <stop offset="0%" stop-color="#fdba74"/>
                <stop offset="55%" stop-color="#ea580c"/>
                <stop offset="100%" stop-color="#7c2d12"/>
              </radialGradient>
            </defs>
            <ellipse cx="60" cy="85" rx="48" ry="17" fill="#16110e" stroke="#fb923c" stroke-width="1.6"/>
            <path d="M32 73L36 65L44 63L52 66L55 74L49 81L37 81Z" fill="url(#kurkureFire)" stroke="#fed7aa" stroke-width="1"/>
            <path d="M65 73L69 65L77 63L85 66L88 74L82 81L70 81Z" fill="url(#kurkureFire)" stroke="#fed7aa" stroke-width="1"/>
            <path d="M48 61L52 53L60 51L68 53L72 61L66 69L54 69Z" fill="url(#kurkureFire)" stroke="#fed7aa" stroke-width="1"/>
            <path d="M47 78L51 70L60 68L69 70L73 78L67 86L53 86Z" fill="url(#kurkureFire)" stroke="#fed7aa" stroke-width="1"/>
            <circle cx="43" cy="71" r="1.5" fill="#fef08a"/><circle cx="60" cy="59" r="1.5" fill="#fef08a"/>
            <circle cx="77" cy="71" r="1.5" fill="#fef08a"/><circle cx="60" cy="77" r="1.5" fill="#fef08a"/>
            <ellipse cx="91" cy="86" rx="11" ry="5.5" fill="#b91c1c" stroke="#fbbf24" stroke-width="1"/>
          </svg>
        `,
        'gravy-momos': `
          <svg viewBox="0 0 120 120" class="w-full h-full" fill="none">
            <defs>
              <radialGradient id="richGravy" cx="45%" cy="40%" r="65%">
                <stop offset="0%" stop-color="#ef4444"/>
                <stop offset="65%" stop-color="#991b1b"/>
                <stop offset="100%" stop-color="#450a0a"/>
              </radialGradient>
            </defs>
            <path d="M18 62C18 86 36 98 60 98C84 98 102 86 102 62H18Z" fill="#1c1510" stroke="#f5b82e" stroke-width="1.8"/>
            <ellipse cx="60" cy="62" rx="42" ry="15" fill="url(#richGravy)" stroke="#fca5a5" stroke-width="1.2"/>
            <ellipse cx="45" cy="62" rx="11" ry="7.5" fill="#dc2626" stroke="#fecaca" stroke-width="0.9"/>
            <ellipse cx="75" cy="62" rx="11" ry="7.5" fill="#dc2626" stroke="#fecaca" stroke-width="0.9"/>
            <ellipse cx="60" cy="56" rx="11" ry="7.5" fill="#ef4444" stroke="#fecaca" stroke-width="0.9"/>
            <ellipse cx="60" cy="67" rx="11.5" ry="7.5" fill="#dc2626" stroke="#fecaca" stroke-width="0.9"/>
            <circle cx="52" cy="58" r="2.2" stroke="#4ade80" stroke-width="1.4"/>
            <circle cx="68" cy="64" r="2.2" stroke="#4ade80" stroke-width="1.4"/>
            <circle cx="60" cy="61" r="2" stroke="#4ade80" stroke-width="1.4"/>
          </svg>
        `,
        'spring-roll': `
          <svg viewBox="0 0 120 120" class="w-full h-full" fill="none">
            <defs>
              <linearGradient id="rollCrust" x1="0" y1="0" x2="1" y2="1">
                <stop offset="0%" stop-color="#fde68a"/>
                <stop offset="50%" stop-color="#d97706"/>
                <stop offset="100%" stop-color="#78350f"/>
              </linearGradient>
            </defs>
            <ellipse cx="60" cy="86" rx="48" ry="16" fill="#18130f" stroke="#f5b82e" stroke-width="1.5"/>
            <g transform="rotate(-18 60 68)">
              <rect x="26" y="54" width="66" height="15" rx="7" fill="url(#rollCrust)" stroke="#fef3c7" stroke-width="1"/>
              <ellipse cx="90" cy="61.5" rx="5" ry="7" fill="#fef3c7"/>
              <circle cx="89" cy="60" r="1.5" fill="#16a34a"/><circle cx="91" cy="63" r="1.5" fill="#ea580c"/>
              <rect x="30" y="70" width="66" height="15" rx="7" fill="url(#rollCrust)" stroke="#fef3c7" stroke-width="1"/>
              <ellipse cx="94" cy="77.5" rx="5" ry="7" fill="#fef3c7"/>
              <circle cx="93" cy="76" r="1.5" fill="#16a34a"/><circle cx="95" cy="79" r="1.5" fill="#dc2626"/>
            </g>
            <ellipse cx="92" cy="88" rx="11" ry="5.5" fill="#dc2626" stroke="#fbbf24" stroke-width="1"/>
          </svg>
        `,
        'french-fries': `
          <svg viewBox="0 0 120 120" class="w-full h-full" fill="none">
            <defs>
              <linearGradient id="fryGold" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#fef08a"/>
                <stop offset="60%" stop-color="#f59e0b"/>
                <stop offset="100%" stop-color="#b45309"/>
              </linearGradient>
            </defs>
            <g stroke="#78350f" stroke-width="0.9">
              <rect x="38" y="28" width="7" height="44" rx="2" transform="rotate(-14 38 28)" fill="url(#fryGold)"/>
              <rect x="48" y="22" width="7" height="48" rx="2" transform="rotate(-5 48 22)" fill="url(#fryGold)"/>
              <rect x="58" y="20" width="7" height="50" rx="2" fill="url(#fryGold)"/>
              <rect x="68" y="24" width="7" height="46" rx="2" transform="rotate(8 68 24)" fill="url(#fryGold)"/>
              <rect x="76" y="30" width="7" height="42" rx="2" transform="rotate(16 76 30)" fill="url(#fryGold)"/>
            </g>
            <path d="M34 56H86L79 98H41L34 56Z" fill="#991b1b" stroke="#ffd55a" stroke-width="2"/>
            <path d="M35 63H85" stroke="#ffd55a" stroke-width="1.5"/>
            <ellipse cx="93" cy="92" rx="11" ry="5.5" fill="#dc2626" stroke="#fff" stroke-width="0.9"/>
          </svg>
        `,
        'gravy-manchurian': `
          <svg viewBox="0 0 120 120" class="w-full h-full" fill="none">
            <defs>
              <radialGradient id="manchBall" cx="35%" cy="30%" r="70%">
                <stop offset="0%" stop-color="#d97706"/>
                <stop offset="55%" stop-color="#7c2d12"/>
                <stop offset="100%" stop-color="#2a0a04"/>
              </radialGradient>
            </defs>
            <path d="M18 62C18 87 36 99 60 99C84 99 102 87 102 62H18Z" fill="#17120e" stroke="#f5b82e" stroke-width="1.8"/>
            <ellipse cx="60" cy="62" rx="42" ry="15" fill="#7f1d1d" stroke="#f59e0b" stroke-width="1.2"/>
            <circle cx="44" cy="62" r="9.5" fill="url(#manchBall)" stroke="#fca5a5" stroke-width="0.7"/>
            <circle cx="76" cy="62" r="9.5" fill="url(#manchBall)" stroke="#fca5a5" stroke-width="0.7"/>
            <circle cx="60" cy="54" r="9.5" fill="url(#manchBall)" stroke="#fca5a5" stroke-width="0.7"/>
            <circle cx="60" cy="68" r="10" fill="url(#manchBall)" stroke="#fca5a5" stroke-width="0.7"/>
            <circle cx="44" cy="59" r="2" fill="#4ade80"/><circle cx="60" cy="51" r="2" fill="#4ade80"/>
            <circle cx="76" cy="59" r="2" fill="#4ade80"/><circle cx="60" cy="65" r="2" fill="#4ade80"/>
          </svg>
        `,
        'chilli-potato': `
          <svg viewBox="0 0 120 120" class="w-full h-full" fill="none">
            <ellipse cx="60" cy="84" rx="48" ry="17" fill="#18120e" stroke="#f5b82e" stroke-width="1.6"/>
            <g stroke="#fecaca" stroke-width="0.7">
              <rect x="34" y="68" width="32" height="7" rx="3" transform="rotate(-16 34 68)" fill="#dc2626"/>
              <rect x="52" y="58" width="34" height="7" rx="3" transform="rotate(14 52 58)" fill="#b91c1c"/>
              <rect x="38" y="75" width="36" height="7" rx="3" transform="rotate(6 38 75)" fill="#ef4444"/>
              <rect x="50" y="70" width="34" height="7" rx="3" transform="rotate(-10 50 70)" fill="#dc2626"/>
            </g>
            <circle cx="48" cy="67" r="1.2" fill="#fef9c3"/><circle cx="64" cy="63" r="1.2" fill="#fef9c3"/>
            <circle cx="56" cy="76" r="1.2" fill="#fef9c3"/><circle cx="72" cy="72" r="2.2" fill="#22c55e"/>
          </svg>
        `,
        'hakka-noodles': `
          <svg viewBox="0 0 120 120" class="w-full h-full" fill="none">
            <path d="M18 64C18 88 36 100 60 100C84 100 102 88 102 64H18Z" fill="#17120e" stroke="#f5b82e" stroke-width="1.8"/>
            <ellipse cx="60" cy="64" rx="42" ry="15" fill="#291d12"/>
            <path d="M28 65C36 48 84 48 92 65" stroke="#fde047" stroke-width="4" stroke-linecap="round"/>
            <path d="M32 69C44 53 76 53 88 69" stroke="#f59e0b" stroke-width="3.8" stroke-linecap="round"/>
            <path d="M36 73C48 59 72 59 84 73" stroke="#fef08a" stroke-width="3.5" stroke-linecap="round"/>
            <circle cx="48" cy="58" r="2.2" fill="#22c55e"/><circle cx="70" cy="60" r="2.2" fill="#ef4444"/>
            <line x1="66" y1="24" x2="48" y2="62" stroke="#fde68a" stroke-width="2.5" stroke-linecap="round"/>
            <line x1="76" y1="26" x2="54" y2="63" stroke="#f59e0b" stroke-width="2.5" stroke-linecap="round"/>
          </svg>
        `,
        'chinese-pakoda': `
          <svg viewBox="0 0 120 120" class="w-full h-full" fill="none">
            <defs>
              <radialGradient id="pakodaCrunch" cx="35%" cy="30%" r="70%">
                <stop offset="0%" stop-color="#fbbf24"/>
                <stop offset="55%" stop-color="#c2410c"/>
                <stop offset="100%" stop-color="#5c1d06"/>
              </radialGradient>
            </defs>
            <ellipse cx="60" cy="85" rx="48" ry="17" fill="#18120e" stroke="#f5b82e" stroke-width="1.6"/>
            <path d="M34 74L39 64L49 63L54 72L47 80L36 79Z" fill="url(#pakodaCrunch)" stroke="#fde68a" stroke-width="0.9"/>
            <path d="M64 74L69 64L80 63L85 72L78 80L66 79Z" fill="url(#pakodaCrunch)" stroke="#fde68a" stroke-width="0.9"/>
            <path d="M49 61L54 51L65 51L70 61L63 69L52 69Z" fill="url(#pakodaCrunch)" stroke="#fde68a" stroke-width="0.9"/>
            <path d="M48 79L53 70L65 70L70 79L63 87L52 87Z" fill="url(#pakodaCrunch)" stroke="#fde68a" stroke-width="0.9"/>
            <ellipse cx="91" cy="86" rx="11" ry="5.5" fill="#dc2626" stroke="#fbbf24" stroke-width="1"/>
          </svg>
        `,
        'combo-offer': `
          <svg viewBox="0 0 120 120" class="w-full h-full" fill="none">
            <ellipse cx="42" cy="78" rx="28" ry="12" fill="#854d0e" stroke="#ffd55a" stroke-width="1.4"/>
            <ellipse cx="34" cy="72" rx="9" ry="7" fill="#fff8e3" stroke="#d97706"/>
            <ellipse cx="50" cy="72" rx="9" ry="7" fill="#fff8e3" stroke="#d97706"/>
            <ellipse cx="42" cy="65" rx="9" ry="7" fill="#fff8e3" stroke="#d97706"/>
            <rect x="74" y="34" width="5" height="28" rx="1.5" transform="rotate(-8 74 34)" fill="#fde047"/>
            <rect x="81" y="31" width="5" height="31" rx="1.5" fill="#facc15"/>
            <rect x="88" y="34" width="5" height="28" rx="1.5" transform="rotate(10 88 34)" fill="#f59e0b"/>
            <path d="M68 54H98L93 84H73L68 54Z" fill="#b91c1c" stroke="#ffd55a" stroke-width="1.5"/>
            <ellipse cx="60" cy="86" rx="10" ry="5" fill="#dc2626" stroke="#fde047" stroke-width="1.2"/>
          </svg>
        `,
      };
      return arts[dishId] || arts['veg-steam-momos'];
    }

    /**
     * Exact Menu Items & Prices Matching Poster (44576.png)
     */
    const MENU_SECTIONS = [
      {
        id: 'momos',
        enTitle: 'MOMOS SPECIAL',
        hiTitle: 'मोमोज स्पेशल',
        subtitle: 'Steamed, Golden Fried, Soya, Paneer & Signature Crunchy Momos',
        icon: '🥟',
        items: [
          {
            id: 'veg-steam-momos',
            enName: 'Veg Steam Momos',
            hiName: 'वेज स्टीम मोमोज',
            desc: 'Soft steamed dumplings stuffed with garden-fresh veggies & served with fiery red chutney.',
            halfPrice: 20,
            fullPrice: 30,
            badge: 'Bestseller • सबसे लोकप्रिय',
          },
          {
            id: 'veg-fried-momos',
            enName: 'Veg Fried Momos',
            hiName: 'वेज फ्राइड मोमोज',
            desc: 'Golden-fried crispy veg momos tossed in aromatic chaat masala & schezwan dip.',
            halfPrice: 20,
            fullPrice: 30,
            badge: 'Crispy • क्रिस्पी',
          },
          {
            id: 'soya-steam-momos',
            enName: 'Soya Steam Momos',
            hiName: 'सोया स्टीम मोमोज',
            desc: 'Protein-rich spiced soya granules steamed to juicy perfection.',
            halfPrice: 20,
            fullPrice: 30,
            badge: 'Healthy • हेल्दी',
          },
          {
            id: 'soya-fried-momos',
            enName: 'Soya Fried Momos',
            hiName: 'सोया फ्राइड मोमोज',
            desc: 'Crunchy golden fried soya dumplings with bold street-style spices.',
            halfPrice: 20,
            fullPrice: 30,
            badge: 'Crunchy • मज़ेदार',
          },
          {
            id: 'paneer-steam-momos',
            enName: 'Paneer Steam Momos',
            hiName: 'पनीर स्टीम मोमोज',
            desc: 'Soft cottage cheese & fresh herbs wrapped in delicate steamed dough.',
            halfPrice: 30,
            fullPrice: 50,
            badge: 'Paneer Special • पनीर',
          },
          {
            id: 'paneer-fried-momos',
            enName: 'Paneer Fried Momos',
            hiName: 'पनीर फ्राइड मोमोज',
            desc: 'Rich, creamy paneer filling inside a golden-brown crispy shell.',
            halfPrice: 35,
            fullPrice: 60,
            badge: 'Chef Royal • शाही स्वाद',
          },
          {
            id: 'kurkure-momos',
            enName: 'Kurkure Momos',
            hiName: 'कुरकुरे मोमोज',
            desc: 'Extra-crunchy coated signature momos bursting with spicy street flavor.',
            halfPrice: 30,
            fullPrice: 50,
            badge: 'Super Crunchy • कुरकुरे',
          },
          {
            id: 'gravy-momos',
            enName: 'Gravy Momos',
            hiName: 'ग्रेवी मोमोज',
            desc: 'Juicy momos simmered in thick, tangy Indo-Chinese garlic-chilli gravy.',
            halfPrice: 30,
            fullPrice: 50,
            badge: 'Spicy Gravy • चटपटा',
          },
        ],
      },
      {
        id: 'chinese',
        enTitle: 'CHINESE & SNACKS',
        hiTitle: 'चाइनीज़ और स्नैक्स',
        subtitle: 'Wok-Tossed Noodles, Crispy Rolls, Fries & Hot Indo-Chinese Classics',
        icon: '🍜',
        items: [
          {
            id: 'spring-roll',
            enName: 'Spring Roll',
            hiName: 'स्प्रिंग रोल',
            desc: 'Crispy golden rolls stuffed with seasoned julienned vegetables & noodles.',
            halfPrice: 20,
            fullPrice: 40,
            badge: 'Crispy • क्रिस्पी',
          },
          {
            id: 'french-fries',
            enName: 'French Fries',
            hiName: 'फ्रेंच फ्राइज',
            desc: 'Hot, golden-salted potato fries dusted with special peri-peri chaat spice.',
            halfPrice: 20,
            fullPrice: 30,
            badge: 'Kids Love • सदाबहार',
          },
          {
            id: 'gravy-manchurian',
            enName: 'Gravy Manchurian',
            hiName: 'ग्रेवी मंचूरियन',
            desc: 'Soft veggie balls dunked in rich soy-garlic & spring onion Manchurian gravy.',
            halfPrice: 30,
            fullPrice: 50,
            badge: 'Hot Favorite • लाजवाब',
          },
          {
            id: 'chilli-potato',
            enName: 'Chilli Potato',
            hiName: 'चिली पोटैटो',
            desc: 'Crispy potato fingers wok-tossed in sweet, tangy & spicy chilli sauce.',
            halfPrice: 30,
            fullPrice: 50,
            badge: 'Tangy Spicy • चटपटा',
          },
          {
            id: 'hakka-noodles',
            enName: 'Hakka Noodles',
            hiName: 'हक्का नूडल्स',
            desc: 'Smoky wok-tossed noodles loaded with crunchy capsicum, cabbage & carrots.',
            halfPrice: 30,
            fullPrice: 50,
            badge: 'Wok Special • स्पेशल',
          },
          {
            id: 'chinese-pakoda',
            enName: 'Chinese Pakoda',
            hiName: 'चाइनीज़ पकौड़ा',
            desc: 'Crunchy Indo-Chinese veggie fritters served piping hot with spicy red sauce.',
            halfPrice: 20,
            fullPrice: 30,
            badge: 'Street Hit • गरमागरम',
          },
        ],
      },
    ];

    // Application State
    let activeCategory = 'all';
    let searchQuery = '';
    let viewMode = 'grid'; // 'grid' (3D Photo Grid) | 'list' (Classic Menu View)
    let orderMode = 'Takeaway / पार्सल';
    const cart = {}; // key -> { key, title, portionLabel, price, qty }

    // DOM Elements
    const menuContainer = document.getElementById('menu-container');
    const emptyState = document.getElementById('empty-state');
    const offersPaySection = document.getElementById('offers-pay-section');
    const searchInput = document.getElementById('search-input');
    const clearSearchBtn = document.getElementById('clear-search');
    const resetFiltersBtn = document.getElementById('reset-filters-btn');
    const categoryButtons = document.querySelectorAll('.cat-btn');

    const tableModeSelect = document.getElementById('table-mode-select');
    const modalTableSelect = document.getElementById('modal-table-select');

    const viewGridBtn = document.getElementById('view-grid-btn');
    const viewListBtn = document.getElementById('view-list-btn');

    const comboMomoSelect = document.getElementById('combo-momo-select');
    const addComboBtn = document.getElementById('add-combo-btn');
    const combo3dThumb = document.getElementById('combo-3d-thumb');
    const comboPreviewTrigger = document.getElementById('combo-preview-trigger');

    const sectionUpiPayLink = document.getElementById('section-upi-pay-link');
    const checkoutUpiBtn = document.getElementById('checkout-upi-btn');
    const upiBtnAmount = document.getElementById('upi-btn-amount');

    const floatingCartBar = document.getElementById('floating-cart-bar');
    const barItemCount = document.getElementById('bar-item-count');
    const barTotalPrice = document.getElementById('bar-total-price');
    const openCartBtn = document.getElementById('open-cart-btn');

    const cartModal = document.getElementById('cart-modal');
    const cartBackdrop = document.getElementById('cart-backdrop');
    const closeCartBtn = document.getElementById('close-cart-btn');
    const cartItemsList = document.getElementById('cart-items-list');
    const modalTotalPrice = document.getElementById('modal-total-price');
    const customerNoteInput = document.getElementById('customer-note');
    const copyOrderBtn = document.getElementById('copy-order-btn');
    const whatsappOrderBtn = document.getElementById('whatsapp-order-btn');
    const clearCartBtn = document.getElementById('clear-cart-btn');

    const dishPreviewModal = document.getElementById('dish-preview-modal');
    const dishPreviewBackdrop = document.getElementById('dish-preview-backdrop');
    const closePreviewBtn = document.getElementById('close-preview-btn');
    const previewBadge = document.getElementById('preview-badge');
    const preview3dArt = document.getElementById('preview-3d-art');
    const previewEnTitle = document.getElementById('preview-en-title');
    const previewHiTitle = document.getElementById('preview-hi-title');
    const previewDesc = document.getElementById('preview-desc');
    const previewTags = document.getElementById('preview-tags');
    const previewActions = document.getElementById('preview-actions');

    const toastContainer = document.getElementById('toast-container');
    const toastText = document.getElementById('toast-text');
    let toastTimer = null;

    function showToast(msg) {
      toastText.textContent = msg;
      toastContainer.classList.remove('opacity-0', '-translate-y-4');
      toastContainer.classList.add('opacity-100', 'translate-y-0');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toastContainer.classList.add('opacity-0', '-translate-y-4');
        toastContainer.classList.remove('opacity-100', 'translate-y-0');
      }, 2200);
    }

    /**
     * Copy UPI ID to Clipboard (iFrame safe)
     */
    window.copyUpiId = function () {
      const tempArea = document.createElement('textarea');
      tempArea.value = UPI_ID;
      document.body.appendChild(tempArea);
      tempArea.select();
      try {
        document.execCommand('copy');
        showToast(`UPI ID Copied: ${UPI_ID}`);
      } catch (e) {
        showToast(`UPI ID: ${UPI_ID}`);
      }
      document.body.removeChild(tempArea);
    };

    // Sync Table / Takeaway Selector between Header & Checkout Modal
    tableModeSelect.addEventListener('change', (e) => {
      orderMode = e.target.value;
      modalTableSelect.value = orderMode;
      updateCartUI();
      showToast(`Selected: ${orderMode}`);
    });

    modalTableSelect.addEventListener('change', (e) => {
      orderMode = e.target.value;
      tableModeSelect.value = orderMode;
      updateCartUI();
    });

    /**
     * Render Menu Sections & Cards
     */
    function renderMenu() {
      const q = searchQuery.trim().toLowerCase();
      let totalRendered = 0;
      let html = '';

      if (activeCategory === 'offers') {
        menuContainer.innerHTML = '';
        emptyState.classList.add('hidden');
        offersPaySection.classList.remove('hidden');
        return;
      }

      MENU_SECTIONS.forEach((section) => {
        if (activeCategory !== 'all' && activeCategory !== section.id) return;

        const matched = section.items.filter((item) => {
          if (!q) return true;
          return (
            item.enName.toLowerCase().includes(q) ||
            item.hiName.toLowerCase().includes(q) ||
            item.desc.toLowerCase().includes(q) ||
            section.enTitle.toLowerCase().includes(q)
          );
        });

        if (matched.length === 0) return;
        totalRendered += matched.length;

        html += `
          <section class="gold-frame rounded-3xl p-4 sm:p-6">
            <div class="flex flex-col items-center text-center mb-5">
              <div class="shimmer-bar inline-flex items-center gap-2.5 bg-gradient-to-r from-[#7f1616] via-[#b91c1c] to-[#7f1616] border-2 border-amber-400/80 px-5 sm:px-8 py-2 rounded-full shadow-[0_8px_24px_rgba(185,28,28,0.45)]">
                <span class="text-lg sm:text-xl">${section.icon}</span>
                <h2 class="font-display font-black text-base sm:text-xl tracking-wider text-amber-100">
                  ${section.enTitle}
                </h2>
                <span class="text-amber-300 font-hindi font-extrabold text-xs sm:text-base">
                  (${section.hiTitle})
                </span>
              </div>
              <p class="text-[11px] sm:text-xs text-amber-200/65 mt-2 font-medium">
                ${section.subtitle}
              </p>
            </div>

            <div class="${
              viewMode === 'grid'
                ? 'grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-5'
                : 'grid grid-cols-1 md:grid-cols-2 gap-3.5 sm:gap-4'
            }">
              ${matched.map((item) => renderMenuCard(item)).join('')}
            </div>
          </section>
        `;
      });

      menuContainer.innerHTML = html;

      if (totalRendered === 0) {
        emptyState.classList.remove('hidden');
        offersPaySection.classList.add('hidden');
      } else {
        emptyState.classList.add('hidden');
        offersPaySection.classList.remove('hidden');
      }

      attach3DTiltEffects();
    }

    /**
     * Render Individual 3D Menu Item Card
     */
    function renderMenuCard(item) {
      const halfKey = `${item.id}_half`;
      const fullKey = `${item.id}_full`;
      const halfQty = cart[halfKey]?.qty || 0;
      const fullQty = cart[fullKey]?.qty || 0;
      const dishArt = get3DDishSVG(item.id);

      const actionButtonsHTML = `
        <div class="mt-3.5 pt-3 border-t border-amber-500/15 grid grid-cols-2 gap-2">
          <div>
            ${
              halfQty === 0
                ? `<button
                    type="button"
                    onclick="modifyCartItem('${halfKey}', '${item.enName} (${item.hiName})', 'HALF / हाफ', ${item.halfPrice}, 1)"
                    class="w-full btn-3d-gold rounded-xl py-2 px-2.5 flex items-center justify-between text-xs sm:text-sm font-black"
                  >
                    <span class="uppercase tracking-wide">HALF <span class="font-hindi text-[10px] font-bold">हाफ</span></span>
                    <span>₹${item.halfPrice} +</span>
                  </button>`
                : `<div class="w-full btn-3d-gold rounded-xl py-1.5 px-2 flex items-center justify-between text-xs sm:text-sm font-black">
                    <button type="button" onclick="modifyCartItem('${halfKey}', '', '', 0, -1)" class="w-6 h-6 rounded-lg bg-black/15 hover:bg-black/25 flex items-center justify-center">−</button>
                    <span>HALF × ${halfQty}</span>
                    <button type="button" onclick="modifyCartItem('${halfKey}', '', '', 0, 1)" class="w-6 h-6 rounded-lg bg-black/15 hover:bg-black/25 flex items-center justify-center">+</button>
                  </div>`
            }
          </div>

          <div>
            ${
              fullQty === 0
                ? `<button
                    type="button"
                    onclick="modifyCartItem('${fullKey}', '${item.enName} (${item.hiName})', 'FULL / फुल', ${item.fullPrice}, 1)"
                    class="w-full btn-3d-crimson rounded-xl py-2 px-2.5 flex items-center justify-between text-xs sm:text-sm font-black"
                  >
                    <span class="uppercase tracking-wide">FULL <span class="font-hindi text-[10px] font-bold">फुल</span></span>
                    <span>₹${item.fullPrice} +</span>
                  </button>`
                : `<div class="w-full btn-3d-crimson rounded-xl py-1.5 px-2 flex items-center justify-between text-xs sm:text-sm font-black">
                    <button type="button" onclick="modifyCartItem('${fullKey}', '', '', 0, -1)" class="w-6 h-6 rounded-lg bg-black/25 hover:bg-black/40 flex items-center justify-center">−</button>
                    <span>FULL × ${fullQty}</span>
                    <button type="button" onclick="modifyCartItem('${fullKey}', '', '', 0, 1)" class="w-6 h-6 rounded-lg bg-black/25 hover:bg-black/40 flex items-center justify-center">+</button>
                  </div>`
            }
          </div>
        </div>
      `;

      if (viewMode === 'grid') {
        return `
          <div class="tilt-card rounded-3xl bg-gradient-to-b from-[#21180f] via-[#150f0a] to-[#0d0a07] border border-amber-500/30 hover:border-amber-400/80 p-4 shadow-[0_14px_32px_rgba(0,0,0,0.8)] flex flex-col justify-between">
            <div class="tilt-card-inner">
              <div class="flex items-center justify-between gap-2 mb-2.5">
                <span class="w-4 h-4 bg-white border-2 border-emerald-600 rounded-sm flex items-center justify-center shrink-0">
                  <span class="w-2 h-2 rounded-full bg-emerald-600"></span>
                </span>
                <span class="text-[10px] font-extrabold px-2.5 py-0.5 rounded-full bg-amber-500/15 text-amber-300 border border-amber-400/35">
                  ${item.badge}
                </span>
              </div>

              <button
                type="button"
                onclick="openDishPreview('${item.id}')"
                class="dish-stage-3d w-full h-36 sm:h-40 rounded-2xl border border-amber-400/30 flex items-center justify-center relative cursor-pointer group"
                title="Tap for 3D Zoom View"
              >
                <div class="w-28 h-28 sm:w-32 sm:h-32 dish-svg-3d">${dishArt}</div>
                <span class="absolute bottom-2 right-2 bg-black/75 text-amber-200 text-[10px] font-bold px-2 py-0.5 rounded-full border border-amber-400/30 group-hover:border-amber-300">
                  3D View 🔍
                </span>
              </button>

              <div class="mt-3 text-center">
                <h3 class="text-base sm:text-lg font-extrabold text-white leading-tight">${item.enName}</h3>
                <div class="font-hindi text-xs sm:text-sm font-bold text-amber-300">${item.hiName}</div>
                <p class="text-[11px] text-amber-100/60 mt-1 line-clamp-2">${item.desc}</p>
              </div>

              ${actionButtonsHTML}
            </div>
          </div>
        `;
      }

      return `
        <div class="tilt-card rounded-2xl bg-gradient-to-br from-[#1d160f] via-[#140f0a] to-[#0e0b08] border border-amber-500/25 hover:border-amber-400/70 p-3.5 sm:p-4 shadow-[0_12px_28px_rgba(0,0,0,0.75)] flex flex-col justify-between">
          <div class="tilt-card-inner">
            <div class="flex items-center gap-3">
              <button
                type="button"
                onclick="openDishPreview('${item.id}')"
                class="dish-stage-3d w-20 h-20 sm:w-24 sm:h-24 rounded-2xl border border-amber-400/35 flex items-center justify-center shrink-0 relative cursor-pointer group"
                title="Tap to inspect 3D Dish Photo"
              >
                <div class="w-16 h-16 sm:w-20 sm:h-20 dish-svg-3d">${dishArt}</div>
                <span class="absolute bottom-1 right-1 bg-black/80 text-amber-300 text-[9px] font-bold px-1.5 py-0.5 rounded-md border border-amber-400/30">
                  3D 🔍
                </span>
              </button>

              <div class="flex-1 min-w-0">
                <div class="flex items-start justify-between gap-1.5">
                  <div class="flex items-start gap-1.5 min-w-0">
                    <span class="mt-1 w-3.5 h-3.5 bg-white border-2 border-emerald-600 rounded-sm flex items-center justify-center shrink-0">
                      <span class="w-1.5 h-1.5 rounded-full bg-emerald-600"></span>
                    </span>
                    <div class="truncate">
                      <h3 class="text-base sm:text-lg font-extrabold text-white leading-tight truncate">
                        ${item.enName}
                      </h3>
                      <div class="font-hindi text-xs sm:text-sm font-bold text-amber-300/95">
                        ${item.hiName}
                      </div>
                    </div>
                  </div>

                  <span class="text-[10px] font-extrabold px-2 py-0.5 rounded-full bg-amber-500/15 text-amber-300 border border-amber-400/30 shrink-0">
                    ${item.badge}
                  </span>
                </div>

                <p class="text-[11px] sm:text-xs text-amber-100/60 mt-1.5 leading-relaxed line-clamp-2">
                  ${item.desc}
                </p>
              </div>
            </div>

            ${actionButtonsHTML}
          </div>
        </div>
      `;
    }

    /**
     * Open 3D Studio Dish Photo Lightbox Modal
     */
    window.openDishPreview = function (itemId) {
      if (itemId === 'combo-offer') {
        const chosenMomo = comboMomoSelect.value;
        previewBadge.textContent = '🔥 HOT DEAL • SPECIAL COMBO OFFER';
        preview3dArt.innerHTML = get3DDishSVG('combo-offer');
        previewEnTitle.textContent = `${chosenMomo} + French Fries`;
        previewHiTitle.textContent = 'कॉम्बो ऑफर: कोई भी मोमोज + फ्रेंच फ्राइज';
        previewDesc.textContent = 'Enjoy a piping-hot plate of your favorite momos paired with crispy masala French fries & spicy chutney!';
        previewTags.innerHTML = `
          <span class="px-2.5 py-1 rounded-full bg-emerald-500/15 text-emerald-300 border border-emerald-400/30 text-[11px] font-bold">🌿 100% Pure Veg</span>
          <span class="px-2.5 py-1 rounded-full bg-amber-500/15 text-amber-300 border border-amber-400/30 text-[11px] font-bold">🔥 Fresh &amp; Hot</span>
          <span class="px-2.5 py-1 rounded-full bg-red-500/20 text-red-200 border border-red-400/30 text-[11px] font-bold">💰 Best Value @ ₹49</span>
        `;
        previewActions.innerHTML = `
          <button
            type="button"
            onclick="addComboBtn.click(); dishPreviewModal.classList.add('hidden');"
            class="col-span-2 btn-3d-crimson py-3 px-4 rounded-xl font-black text-sm flex items-center justify-center gap-2"
          >
            <span>+ Add Combo to Order / ऑर्डर में जोड़ें</span>
            <span class="bg-black/30 px-2.5 py-0.5 rounded text-amber-200">₹49</span>
          </button>
        `;
        dishPreviewModal.classList.remove('hidden');
        attach3DTiltEffects();
        return;
      }

      let foundItem = null;
      for (const sec of MENU_SECTIONS) {
        const match = sec.items.find((i) => i.id === itemId);
        if (match) {
          foundItem = match;
          break;
        }
      }
      if (!foundItem) return;

      const halfKey = `${foundItem.id}_half`;
      const fullKey = `${foundItem.id}_full`;

      previewBadge.textContent = `✨ ${foundItem.badge}`;
      preview3dArt.innerHTML = get3DDishSVG(foundItem.id);
      previewEnTitle.textContent = foundItem.enName;
      previewHiTitle.textContent = foundItem.hiName;
      previewDesc.textContent = foundItem.desc;
      previewTags.innerHTML = `
        <span class="px-2.5 py-1 rounded-full bg-emerald-500/15 text-emerald-300 border border-emerald-400/30 text-[11px] font-bold">🌿 100% Pure Veg</span>
        <span class="px-2.5 py-1 rounded-full bg-amber-500/15 text-amber-300 border border-amber-400/30 text-[11px] font-bold">🌶️ Spicy Chutney Included</span>
        <span class="px-2.5 py-1 rounded-full bg-white/10 text-amber-100 border border-white/15 text-[11px] font-bold">⚡ Made Fresh</span>
      `;
      previewActions.innerHTML = `
        <button
          type="button"
          onclick="modifyCartItem('${halfKey}', '${foundItem.enName} (${foundItem.hiName})', 'HALF / हाफ', ${foundItem.halfPrice}, 1); dishPreviewModal.classList.add('hidden');"
          class="btn-3d-gold py-3 px-3 rounded-xl font-black text-xs sm:text-sm flex items-center justify-between"
        >
          <span>HALF / हाफ</span>
          <span>₹${foundItem.halfPrice} +</span>
        </button>
        <button
          type="button"
          onclick="modifyCartItem('${fullKey}', '${foundItem.enName} (${foundItem.hiName})', 'FULL / फुल', ${foundItem.fullPrice}, 1); dishPreviewModal.classList.add('hidden');"
          class="btn-3d-crimson py-3 px-3 rounded-xl font-black text-xs sm:text-sm flex items-center justify-between"
        >
          <span>FULL / फुल</span>
          <span>₹${foundItem.fullPrice} +</span>
        </button>
      `;

      dishPreviewModal.classList.remove('hidden');
      attach3DTiltEffects();
    };

    closePreviewBtn.addEventListener('click', () => dishPreviewModal.classList.add('hidden'));
    dishPreviewBackdrop.addEventListener('click', () => dishPreviewModal.classList.add('hidden'));
    comboPreviewTrigger.addEventListener('click', () => openDishPreview('combo-offer'));

    // View Mode Toggle Handlers
    viewGridBtn.addEventListener('click', () => {
      viewMode = 'grid';
      viewGridBtn.classList.add('btn-3d-gold', 'font-extrabold');
      viewGridBtn.classList.remove('text-amber-200/80', 'font-bold');
      viewListBtn.classList.remove('btn-3d-gold', 'font-extrabold');
      viewListBtn.classList.add('text-amber-200/80', 'font-bold');
      renderMenu();
    });

    viewListBtn.addEventListener('click', () => {
      viewMode = 'list';
      viewListBtn.classList.add('btn-3d-gold', 'font-extrabold');
      viewListBtn.classList.remove('text-amber-200/80', 'font-bold');
      viewGridBtn.classList.remove('btn-3d-gold', 'font-extrabold');
      viewGridBtn.classList.add('text-amber-200/80', 'font-bold');
      renderMenu();
    });

    /**
     * Add / Increment / Decrement Cart Item
     */
    window.modifyCartItem = function (key, title, portionLabel, price, delta) {
      if (!cart[key]) {
        if (delta <= 0) return;
        cart[key] = { key, title, portionLabel, price, qty: delta };
        showToast(`Added: ${title} (${portionLabel})`);
      } else {
        cart[key].qty += delta;
        if (cart[key].qty <= 0) {
          delete cart[key];
          showToast('Item removed / आइटम हटाया गया');
        } else if (delta > 0) {
          showToast(`Updated: ${cart[key].title} × ${cart[key].qty}`);
        }
      }
      renderMenu();
      updateCartUI();
    };

    // Combo Offer Button Handler
    addComboBtn.addEventListener('click', () => {
      const chosenMomo = comboMomoSelect.value;
      const comboKey = `combo_${chosenMomo.toLowerCase().replace(/\s+/g, '_')}`;
      modifyCartItem(
        comboKey,
        `COMBO: ${chosenMomo} + Fries`,
        'HOT DEAL @ ₹49',
        49,
        1
      );
    });

    /**
     * Update Floating Bar, Cart Modal, Dynamic UPI Link & WhatsApp Link
     */
    function updateCartUI() {
      const items = Object.values(cart);
      const totalItems = items.reduce((acc, i) => acc + i.qty, 0);
      const totalAmount = items.reduce((acc, i) => acc + i.price * i.qty, 0);

      barItemCount.textContent = totalItems;
      barTotalPrice.textContent = totalAmount;
      modalTotalPrice.textContent = totalAmount;
      upiBtnAmount.textContent = totalAmount;

      // Update Dynamic UPI Deep Links with exact bill amount
      const baseUpiUrl = `upi://pay?pa=${encodeURIComponent(UPI_ID)}&pn=${encodeURIComponent('Veg Food Hub')}&cu=INR`;
      const amountUpiUrl = totalAmount > 0 ? `${baseUpiUrl}&am=${totalAmount}` : baseUpiUrl;
      sectionUpiPayLink.href = amountUpiUrl;
      checkoutUpiBtn.href = amountUpiUrl;

      if (totalItems > 0) {
        floatingCartBar.classList.remove('translate-y-28', 'opacity-0', 'pointer-events-none');
        floatingCartBar.classList.add('translate-y-0', 'opacity-100');
      } else {
        floatingCartBar.classList.add('translate-y-28', 'opacity-0', 'pointer-events-none');
        floatingCartBar.classList.remove('translate-y-0', 'opacity-100');
      }

      if (items.length === 0) {
        cartItemsList.innerHTML = `
          <div class="text-center py-8 text-amber-200/60">
            <div class="text-3xl mb-2">🛒</div>
            <p class="font-bold text-sm">Your order cart is empty / कार्ट खाली है</p>
            <p class="text-xs mt-1">Select HALF or FULL plates from the menu!</p>
          </div>
        `;
      } else {
        cartItemsList.innerHTML = items
          .map(
            (item) => `
            <div class="bg-black/55 border border-amber-500/20 rounded-2xl p-3 flex items-center justify-between gap-2.5">
              <div class="min-w-0">
                <div class="font-extrabold text-xs sm:text-sm text-white truncate">${item.title}</div>
                <div class="flex items-center gap-2 mt-1">
                  <span class="text-[10px] font-black px-2 py-0.5 rounded ${
                    item.portionLabel.includes('FULL')
                      ? 'bg-red-600/30 text-red-200 border border-red-500/40'
                      : 'bg-amber-500/20 text-amber-300 border border-amber-400/35'
                  }">
                    ${item.portionLabel}
                  </span>
                  <span class="text-xs font-bold text-amber-200/80">₹${item.price} × ${item.qty} = ₹${item.price * item.qty}</span>
                </div>
              </div>

              <div class="flex items-center gap-1.5 bg-[#1b140c] border border-amber-400/30 rounded-xl p-1 shrink-0">
                <button type="button" onclick="modifyCartItem('${item.key}', '', '', 0, -1)" class="w-7 h-7 rounded-lg bg-white/10 hover:bg-white/20 text-amber-200 font-black">−</button>
                <span class="w-6 text-center font-black text-xs text-white">${item.qty}</span>
                <button type="button" onclick="modifyCartItem('${item.key}', '', '', 0, 1)" class="w-7 h-7 rounded-lg btn-3d-gold font-black">+</button>
              </div>
            </div>
          `
          )
          .join('');
      }

      const orderSummaryText = buildWhatsAppMessage(items, totalAmount);
      whatsappOrderBtn.href = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(orderSummaryText)}`;
    }

    /**
     * Build Bilingual Order Summary for WhatsApp & Clipboard
     */
    function buildWhatsAppMessage(items, totalAmount) {
      const note = customerNoteInput.value.trim();
      const lines = [
        '🔥 *VEG FOOD HUB (वेज फूड हब) - NEW ORDER* 🔥',
        '100% Pure Veg • Lahod (लहौद)',
        `🍽️ *Mode / टेबल:* ${orderMode}`,
        '--------------------------------',
      ];

      if (items.length === 0) {
        lines.push('Menu inquiry / मेनू जानकारी');
      } else {
        items.forEach((item, idx) => {
          lines.push(`${idx + 1}. *${item.title}* [${item.portionLabel}] × ${item.qty} = *₹${item.price * item.qty}*`);
        });
        lines.push('--------------------------------');
        lines.push(`💰 *Total Bill / कुल राशि: ₹${totalAmount}*`);
        lines.push(`💳 *UPI ID:* ${UPI_ID}`);
      }

      if (note) {
        lines.push(`📝 *Note / निर्देश:* ${note}`);
      }

      lines.push('🙏 कृपया मेरा ऑर्डर तैयार करें!');
      return lines.join('\n');
    }

    // Category Tabs Filtering
    categoryButtons.forEach((btn) => {
      btn.addEventListener('click', () => {
        categoryButtons.forEach((b) => {
          b.classList.remove('active', 'btn-3d-gold', 'font-extrabold');
          b.classList.add('bg-white/5', 'text-amber-100', 'font-bold');
        });
        btn.classList.add('active', 'btn-3d-gold', 'font-extrabold');
        btn.classList.remove('bg-white/5', 'text-amber-100', 'font-bold');

        activeCategory = btn.dataset.cat;
        renderMenu();
      });
    });

    // Live Search Listeners
    searchInput.addEventListener('input', (e) => {
      searchQuery = e.target.value;
      clearSearchBtn.classList.toggle('hidden', searchQuery.length === 0);
      renderMenu();
    });

    clearSearchBtn.addEventListener('click', () => {
      searchQuery = '';
      searchInput.value = '';
      clearSearchBtn.classList.add('hidden');
      renderMenu();
    });

    resetFiltersBtn.addEventListener('click', () => {
      searchQuery = '';
      searchInput.value = '';
      clearSearchBtn.classList.add('hidden');
      categoryButtons[0].click();
    });

    // Modal Open / Close
    openCartBtn.addEventListener('click', () => {
      updateCartUI();
      cartModal.classList.remove('hidden');
    });
    closeCartBtn.addEventListener('click', () => cartModal.classList.add('hidden'));
    cartBackdrop.addEventListener('click', () => cartModal.classList.add('hidden'));

    customerNoteInput.addEventListener('input', updateCartUI);

    clearCartBtn.addEventListener('click', () => {
      Object.keys(cart).forEach((k) => delete cart[k]);
      renderMenu();
      updateCartUI();
      showToast('Cart cleared / ऑर्डर खाली कर दिया गया');
    });

    copyOrderBtn.addEventListener('click', () => {
      const items = Object.values(cart);
      const totalAmount = items.reduce((acc, i) => acc + i.price * i.qty, 0);
      const text = buildWhatsAppMessage(items, totalAmount);

      const tempArea = document.createElement('textarea');
      tempArea.value = text;
      document.body.appendChild(tempArea);
      tempArea.select();
      try {
        document.execCommand('copy');
        showToast('Order copied! / ऑर्डर कॉपी हो गया!');
      } catch (err) {
        showToast('Unable to copy order');
      }
      document.body.removeChild(tempArea);
    });

    /**
     * Interactive 3D Perspective Tilt & Light Glare on Cards
     */
    function attach3DTiltEffects() {
      const cards = document.querySelectorAll('.tilt-card');
      cards.forEach((card) => {
        if (card.dataset.tiltBound) return;
        card.dataset.tiltBound = 'true';

        card.addEventListener('mousemove', (e) => {
          const rect = card.getBoundingClientRect();
          const x = e.clientX - rect.left;
          const y = e.clientY - rect.top;
          const centerX = rect.width / 2;
          const centerY = rect.height / 2;
          const rotateX = ((y - centerY) / centerY) * -4.5;
          const rotateY = ((x - centerX) / centerX) * 4.5;

          card.style.setProperty('--mouse-x', `${(x / rect.width) * 100}%`);
          card.style.setProperty('--mouse-y', `${(y / rect.height) * 100}%`);
          card.style.transform = `perspective(1000px) rotateX(${rotateX.toFixed(2)}deg) rotateY(${rotateY.toFixed(2)}deg) translateZ(4px)`;
        });

        card.addEventListener('mouseleave', () => {
          card.style.transform = 'perspective(1000px) rotateX(0deg) rotateY(0deg) translateZ(0px)';
        });
      });
    }

    /**
     * Ambient Floating Golden Flame Embers Background Canvas
     */
    function initEmbersCanvas() {
      const canvas = document.getElementById('embers-canvas');
      const ctx = canvas.getContext('2d');
      let width = (canvas.width = window.innerWidth);
      let height = (canvas.height = window.innerHeight);

      window.addEventListener('resize', () => {
        width = canvas.width = window.innerWidth;
        height = canvas.height = window.innerHeight;
      });

      const particles = Array.from({ length: 34 }, () => ({
        x: Math.random() * width,
        y: Math.random() * height,
        r: Math.random() * 2.2 + 0.8,
        vy: -(Math.random() * 0.45 + 0.18),
        vx: (Math.random() - 0.5) * 0.25,
        alpha: Math.random() * 0.55 + 0.15,
      }));

      function loop() {
        ctx.clearRect(0, 0, width, height);
        for (const p of particles) {
          p.x += p.vx;
          p.y += p.vy;
          if (p.y < -10) {
            p.y = height + 10;
            p.x = Math.random() * width;
          }
          ctx.beginPath();
          ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
          ctx.fillStyle = `rgba(251, 191, 36, ${p.alpha})`;
          ctx.shadowBlur = 8;
          ctx.shadowColor = '#f59e0b';
          ctx.fill();
        }
        requestAnimationFrame(loop);
      }
      loop();
    }

    // Boot Application
    window.addEventListener('load', () => {
      combo3dThumb.innerHTML = get3DDishSVG('combo-offer');
      initEmbersCanvas();
      renderMenu();
      updateCartUI();
    });
  </script>
</body>
</html>
```
