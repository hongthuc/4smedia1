<html lang="vi" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>4smedia.vn</title>
  <meta name="description" content="CÔNG TY TNHH 4S MEDIA - Hệ thống quản lý giải đấu bóng đá phong trào, lịch thi đấu, bảng xếp hạng, vua phá lưới, livestream và truyền thông thể thao chuyên nghiệp tại Đà Nẵng." />

  <!-- Favicon & Thumbnail khi chia sẻ link website (Facebook, Zalo, Telegram...) -->
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1hpKdHFPnvolgG5-X7Hzgy6gLm3icFEN-=w512" />
  <link rel="apple-touch-icon" href="https://lh3.googleusercontent.com/d/1hpKdHFPnvolgG5-X7Hzgy6gLm3icFEN-=w512" />

  <!-- Open Graph / Social Share Meta Tags -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://4smedia.vn/" />
  <meta property="og:site_name" content="4smedia.vn" />
  <meta property="og:title" content="4smedia.vn" />
  <meta property="og:description" content="CÔNG TY TNHH 4S MEDIA - Hệ thống quản lý giải đấu bóng đá phong trào, lịch thi đấu, bảng xếp hạng, vua phá lưới, livestream và truyền thông thể thao chuyên nghiệp tại Đà Nẵng." />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1hpKdHFPnvolgG5-X7Hzgy6gLm3icFEN-=w1200" />
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1hpKdHFPnvolgG5-X7Hzgy6gLm3icFEN-=w1200" />
  <meta property="og:image:alt" content="Logo CÔNG TY TNHH 4S MEDIA - 4smedia.vn" />

  <!-- Twitter / X Card Meta Tags -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="4smedia.vn" />
  <meta name="twitter:description" content="CÔNG TY TNHH 4S MEDIA - Nền tảng bóng đá phong trào & truyền thông thể thao chuyên nghiệp." />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1hpKdHFPnvolgG5-X7Hzgy6gLm3icFEN-=w1200" />

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Tailwind Custom Theme Configuration -->
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            navy: {
              950: '#050c18',
              900: '#081426',
              850: '#0b192f',
              800: '#0e203b',
              750: '#122747',
              700: '#183157',
              600: '#21406e',
            },
            gold: {
              300: '#fde073',
              400: '#fcd34d',
              500: '#facc48',
              600: '#eab308',
            }
          }
        }
      }
    };
  </script>

  <!-- Minimal Custom Styles for Mobile App Fidelity, Stadium Hero & Smooth Scrolling -->
  <style>
    html, body {
      background-color: #050c18;
      color: #f8fafc;
      font-family: 'Inter', sans-serif;
      -webkit-tap-highlight-color: transparent;
      overflow-x: hidden;
    }

    /* Hide scrollbars on horizontal swipe pill lists */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Stadium night hero background matching sample screenshot */
    .stadium-hero {
      background:
        radial-gradient(ellipse at 82% 24%, rgba(56, 189, 248, 0.34) 0%, rgba(14, 165, 233, 0.12) 28%, transparent 56%),
        radial-gradient(ellipse at 48% 12%, rgba(147, 197, 253, 0.16) 0%, transparent 48%),
        linear-gradient(180deg, rgba(6, 17, 36, 0.45) 0%, rgba(7, 22, 46, 0.65) 68%, rgba(21, 94, 54, 0.62) 89%, rgba(17, 74, 42, 0.85) 96%, #050c18 100%),
        linear-gradient(135deg, #061326 0%, #0b2243 52%, #07162e 100%);
    }

    /* Subtle floodlight diagonal beams */
    .floodlight-beam-1 {
      background: linear-gradient(140deg, rgba(186, 230, 253, 0.22) 0%, rgba(186, 230, 253, 0) 68%);
    }
    .floodlight-beam-2 {
      background: linear-gradient(215deg, rgba(186, 230, 253, 0.25) 0%, rgba(186, 230, 253, 0) 64%);
    }

    /* Warm bronze/gold round header bar matching screenshot "Vòng 1" */
    .round-banner-bg {
      background: linear-gradient(90deg, rgba(161, 121, 44, 0.34) 0%, rgba(69, 58, 35, 0.26) 45%, rgba(14, 32, 59, 0.25) 100%);
    }

    /* Smooth view entrance animation */
    @keyframes fadeUp {
      from {
        opacity: 0;
        transform: translateY(6px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    .animate-fade-up {
      animation: fadeUp 0.22s ease-out forwards;
    }

    /* Safe bottom padding above fixed mobile tab bar */
    .pb-bottom-bar {
      padding-bottom: calc(4.8rem + env(safe-area-inset-bottom, 0px));
    }
  </style>
</head>
<body class="bg-navy-950 text-slate-100 antialiased selection:bg-gold-500 selection:text-navy-950">

  <!-- =====================================================================
       TOP STICKY NAVIGATION HEADER
       Exact layout from mobile screenshot + full responsive desktop bar
  ====================================================================== -->
  <header class="sticky top-0 z-40 bg-navy-900/95 backdrop-blur-md border-b border-white/10">
    <div class="max-w-6xl mx-auto px-3 sm:px-5 h-16 flex items-center justify-between gap-2">
      <!-- Left: Back Button + 4S MEDIA Logo & Title -->
      <div class="flex items-center gap-2.5 min-w-0">
        <button
          id="btn-back"
          onclick="handleHeaderBack()"
          aria-label="Quay lại Trang chủ"
          title="Về Trang chủ"
          class="w-10 h-10 shrink-0 rounded-xl bg-navy-800/90 border border-white/15 flex items-center justify-center text-slate-200 hover:bg-navy-700 hover:border-gold-500/40 active:scale-95 transition"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M10.5 19.5L3 12m0 0l7.5-7.5M3 12h18" />
          </svg>
        </button>

        <button onclick="navigateMain('home')" class="flex items-center gap-2.5 text-left min-w-0 group">
          <!-- Brand Logo Container (Google Drive primary -> thumbnail fallback -> SVG fallback) -->
          <div class="relative w-10 h-10 shrink-0 rounded-xl bg-white p-0.5 border border-white/25 shadow-sm overflow-hidden flex items-center justify-center">
            <img
              src="https://lh3.googleusercontent.com/d/1hpKdHFPnvolgG5-X7Hzgy6gLm3icFEN-=w400"
              alt="Logo CÔNG TY TNHH 4S MEDIA"
              class="w-full h-full object-contain rounded-lg"
              data-fallback-step="0"
              onerror="handleBrandLogoError(this)"
            />
            <div class="logo-svg-fallback hidden w-full h-full rounded-lg bg-gradient-to-br from-navy-900 via-navy-800 to-navy-950 flex-col items-center justify-center border border-gold-500/40">
              <span class="text-[12px] font-black text-gold-500 leading-none tracking-tighter">4S</span>
              <span class="text-[6px] font-bold text-white leading-none tracking-widest mt-0.5">MEDIA</span>
            </div>
          </div>

          <div class="min-w-0">
            <div class="flex items-baseline gap-1 leading-none">
              <span class="text-[15px] sm:text-base font-extrabold tracking-tight text-white">4S</span>
              <span class="text-[15px] sm:text-base font-extrabold tracking-tight text-gold-500">MEDIA</span>
            </div>
            <p class="text-[8.5px] sm:text-[9.5px] font-bold tracking-[0.08em] text-slate-300/80 uppercase truncate mt-1">
              FOOTBALL &amp; SPORTS MEDIA
            </p>
          </div>
        </button>
      </div>

      <!-- Center: Desktop Menu Links -->
      <nav class="hidden lg:flex items-center gap-1" aria-label="Điều hướng chính">
        <button onclick="navigateMain('home')" data-desktop-nav="home" class="desktop-nav-item px-3.5 py-2 rounded-xl text-sm font-semibold text-slate-300 hover:text-white hover:bg-white/5 transition">Trang chủ</button>
        <button onclick="navigateMain('tournaments')" data-desktop-nav="tournaments" class="desktop-nav-item px-3.5 py-2 rounded-xl text-sm font-semibold text-slate-300 hover:text-white hover:bg-white/5 transition">Giải đấu</button>
        <button onclick="openCurrentTournamentTab('schedule')" data-desktop-nav="schedule" class="desktop-nav-item px-3.5 py-2 rounded-xl text-sm font-semibold text-slate-300 hover:text-white hover:bg-white/5 transition">Lịch thi đấu</button>
        <button onclick="openCurrentTournamentTab('ranking')" data-desktop-nav="ranking" class="desktop-nav-item px-3.5 py-2 rounded-xl text-sm font-semibold text-slate-300 hover:text-white hover:bg-white/5 transition">Bảng xếp hạng</button>
        <button onclick="navigateMain('media')" data-desktop-nav="media" class="desktop-nav-item px-3.5 py-2 rounded-xl text-sm font-semibold text-slate-300 hover:text-white hover:bg-white/5 transition">Truyền thông</button>
        <a
          href="https://www.facebook.com/profile.php?id=61560925283652"
          target="_blank"
          rel="noopener noreferrer"
          class="ml-1.5 px-3.5 py-2 rounded-xl text-sm font-semibold bg-blue-600/20 text-blue-300 border border-blue-500/30 hover:bg-blue-600/35 transition inline-flex items-center gap-1.5"
        >
          <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
          Fanpage
        </a>
      </nav>

      <!-- Right: Search + Hamburger Menu Buttons (Matches Mobile Screenshot) -->
      <div class="flex items-center gap-2 shrink-0">
        <button
          onclick="openSearchModal()"
          aria-label="Tìm kiếm giải đấu, đội bóng, cầu thủ"
          class="w-10 h-10 rounded-xl bg-navy-800/90 border border-white/15 flex items-center justify-center text-slate-200 hover:bg-navy-700 hover:border-gold-500/40 active:scale-95 transition"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z" />
          </svg>
        </button>

        <button
          onclick="openDrawer()"
          aria-label="Mở menu điều hướng"
          class="w-10 h-10 rounded-xl bg-navy-800/90 border border-white/15 flex items-center justify-center text-slate-200 hover:bg-navy-700 hover:border-gold-500/40 active:scale-95 transition"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3.75 6.75h16.5M3.75 12h16.5m-16.5 5.25h16.5" />
          </svg>
        </button>
      </div>
    </div>
  </header>

  <!-- =====================================================================
       MAIN DYNAMIC CONTENT CONTAINER
  ====================================================================== -->
  <main id="app-root" class="pb-bottom-bar lg:pb-12 min-h-[calc(100vh-4rem)]">
    <!-- Rendered dynamically via JavaScript -->
  </main>

  <!-- =====================================================================
       FIXED MOBILE BOTTOM NAVIGATION BAR
       Exact 5 tabs from screenshot: Trang chủ | Giải đấu | Lịch | BXH | Truyền thông
  ====================================================================== -->
  <nav
    id="mobile-bottom-nav"
    aria-label="Thanh điều hướng nhanh"
    class="fixed bottom-0 inset-x-0 z-40 lg:hidden bg-navy-900/95 backdrop-blur-lg border-t border-white/10 shadow-[0_-8px_24px_rgba(0,0,0,0.5)]"
  >
    <div class="grid grid-cols-5 h-[62px] max-w-xl mx-auto">
      <!-- 1. Trang chủ -->
      <button onclick="navigateMain('home')" data-bottom-nav="home" class="bottom-nav-item relative flex flex-col items-center justify-center gap-1 text-slate-400 transition">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 12l8.954-8.955c.44-.439 1.152-.439 1.591 0L21.75 12M4.5 9.75v10.125c0 .621.504 1.125 1.125 1.125H9.75v-4.875c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125V21h4.125c.621 0 1.125-.504 1.125-1.125V9.75M8.25 21h8.25" />
        </svg>
        <span class="text-[11px] font-semibold leading-none">Trang chủ</span>
        <span class="nav-active-bar hidden absolute bottom-0 inset-x-2 h-[3px] rounded-t-full bg-gold-500"></span>
      </button>

      <!-- 2. Giải đấu -->
      <button onclick="navigateMain('tournaments')" data-bottom-nav="tournaments" class="bottom-nav-item relative flex flex-col items-center justify-center gap-1 text-slate-400 transition">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M16.5 18.75h-9m9 0a3 3 0 013 3h-15a3 3 0 013-3m9 0v-3.375c0-.621-.503-1.125-1.125-1.125h-.871M7.5 18.75v-3.375c0-.621.504-1.125 1.125-1.125h.872m5.007 0H9.497m5.007 0a7.454 7.454 0 01-.982-3.172M9.497 14.25a7.454 7.454 0 00.981-3.172M5.25 4.236c-.982.143-1.954.317-2.916.52A6.003 6.003 0 007.73 9.728M5.25 4.236V4.5c0 2.108.966 3.99 2.48 5.228M5.25 4.236V2.721C7.456 2.41 9.71 2.25 12 2.25c2.291 0 4.545.16 6.75.47v1.516M7.73 9.728a6.726 6.726 0 002.748 1.35m8.272-6.842V4.5c0 2.108-.966 3.99-2.48 5.228m2.48-5.492a46.32 46.32 0 012.916.52 6.003 6.003 0 01-5.395 4.972m0 0a6.726 6.726 0 01-2.749 1.35m0 0a6.772 6.772 0 01-3.044 0" />
        </svg>
        <span class="text-[11px] font-semibold leading-none">Giải đấu</span>
        <span class="nav-active-bar hidden absolute bottom-0 inset-x-2 h-[3px] rounded-t-full bg-gold-500"></span>
      </button>

      <!-- 3. Lịch -->
      <button onclick="openCurrentTournamentTab('schedule')" data-bottom-nav="schedule" class="bottom-nav-item relative flex flex-col items-center justify-center gap-1 text-slate-400 transition">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6.75 3v2.25M17.25 3v2.25M3 18.75V7.5a2.25 2.25 0 012.25-2.25h13.5A2.25 2.25 0 0121 7.5v11.25m-18 0A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75m-18 0v-7.5A2.25 2.25 0 015.25 9h13.5A2.25 2.25 0 0121 11.25v7.5M8.25 13.5h.008v.008H8.25V13.5zm3.75 0h.008v.008H12V13.5zm3.75 0h.008v.008h-.008V13.5zm-7.5 3h.008v.008H8.25V16.5zm3.75 0h.008v.008H12V16.5z" />
        </svg>
        <span class="text-[11px] font-semibold leading-none">Lịch</span>
        <span class="nav-active-bar hidden absolute bottom-0 inset-x-2 h-[3px] rounded-t-full bg-gold-500"></span>
      </button>

      <!-- 4. BXH -->
      <button onclick="openCurrentTournamentTab('ranking')" data-bottom-nav="ranking" class="bottom-nav-item relative flex flex-col items-center justify-center gap-1 text-slate-400 transition">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M3 13.125C3 12.504 3.504 12 4.125 12h2.25c.621 0 1.125.504 1.125 1.125v6.75C7.5 20.496 6.996 21 6.375 21h-2.25A1.125 1.125 0 013 19.875v-6.75zM9.75 8.625c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125v11.25c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 01-1.125-1.125V8.625zM16.5 4.125c0-.621.504-1.125 1.125-1.125h2.25C20.496 3 21 3.504 21 4.125v15.75c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 01-1.125-1.125V4.125z" />
        </svg>
        <span class="text-[11px] font-semibold leading-none">BXH</span>
        <span class="nav-active-bar hidden absolute bottom-0 inset-x-2 h-[3px] rounded-t-full bg-gold-500"></span>
      </button>

      <!-- 5. Truyền thông -->
      <button onclick="navigateMain('media')" data-bottom-nav="media" class="bottom-nav-item relative flex flex-col items-center justify-center gap-1 text-slate-400 transition">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M5.25 5.653c0-.856.917-1.398 1.667-.986l11.54 6.348a1.125 1.125 0 010 1.971l-11.54 6.347a1.125 1.125 0 01-1.667-.985V5.653z" />
          <rect x="2.25" y="3.75" width="19.5" height="16.5" rx="2.25" stroke-width="1.8" />
        </svg>
        <span class="text-[11px] font-semibold leading-none">Truyền thông</span>
        <span class="nav-active-bar hidden absolute bottom-0 inset-x-2 h-[3px] rounded-t-full bg-gold-500"></span>
      </button>
    </div>
  </nav>

  <!-- =====================================================================
       SLIDE-OVER MENU DRAWER
  ====================================================================== -->
  <div id="menu-drawer" class="fixed inset-0 z-50 hidden">
    <div onclick="closeDrawer()" class="absolute inset-0 bg-black/70 backdrop-blur-sm"></div>
    <aside class="absolute right-0 top-0 bottom-0 w-[84%] max-w-xs bg-navy-900 border-l border-white/10 shadow-2xl flex flex-col overflow-y-auto">
      <!-- Drawer Header -->
      <div class="p-4 border-b border-white/10 flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <div class="w-9 h-9 rounded-xl bg-white p-0.5 flex items-center justify-center overflow-hidden">
            <img
              src="https://lh3.googleusercontent.com/d/1hpKdHFPnvolgG5-X7Hzgy6gLm3icFEN-=w400"
              alt="4S MEDIA"
              class="w-full h-full object-contain rounded-lg"
              data-fallback-step="0"
              onerror="handleBrandLogoError(this)"
            />
            <div class="logo-svg-fallback hidden w-full h-full rounded-lg bg-navy-900 flex-col items-center justify-center">
              <span class="text-[10px] font-black text-gold-500">4S</span>
            </div>
          </div>
          <div>
            <p class="text-sm font-extrabold text-white leading-tight">CÔNG TY TNHH <span class="text-gold-500">4S MEDIA</span></p>
            <p class="text-[10px] text-slate-400 uppercase tracking-wider">Đà Nẵng · Việt Nam</p>
          </div>
        </div>
        <button onclick="closeDrawer()" aria-label="Đóng menu" class="w-9 h-9 rounded-xl bg-navy-800 border border-white/10 flex items-center justify-center text-slate-300 hover:text-white">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- Drawer Links -->
      <div class="p-4 space-y-1.5 flex-1">
        <p class="px-3 text-[11px] font-bold uppercase tracking-wider text-slate-400 mb-2">Danh mục chính</p>
        <button onclick="navigateMain('home'); closeDrawer();" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-semibold text-slate-200 hover:bg-navy-800 hover:text-gold-400 transition">
          <span class="w-2 h-2 rounded-full bg-gold-500"></span> Trang chủ
        </button>
        <button onclick="navigateMain('tournaments'); closeDrawer();" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-semibold text-slate-200 hover:bg-navy-800 hover:text-gold-400 transition">
          <span class="w-2 h-2 rounded-full bg-gold-500"></span> Tất cả giải đấu (10)
        </button>
        <button onclick="openCurrentTournamentTab('schedule'); closeDrawer();" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-semibold text-slate-200 hover:bg-navy-800 hover:text-gold-400 transition">
          <span class="w-2 h-2 rounded-full bg-gold-500"></span> Lịch thi đấu
        </button>
        <button onclick="openCurrentTournamentTab('ranking'); closeDrawer();" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-semibold text-slate-200 hover:bg-navy-800 hover:text-gold-400 transition">
          <span class="w-2 h-2 rounded-full bg-gold-500"></span> Bảng xếp hạng
        </button>
        <button onclick="openCurrentTournamentTab('scorers'); closeDrawer();" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-semibold text-slate-200 hover:bg-navy-800 hover:text-gold-400 transition">
          <span class="w-2 h-2 rounded-full bg-gold-500"></span> Vua phá lưới &amp; Thẻ phạt
        </button>
        <button onclick="navigateMain('media'); closeDrawer();" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-semibold text-slate-200 hover:bg-navy-800 hover:text-gold-400 transition">
          <span class="w-2 h-2 rounded-full bg-gold-500"></span> Truyền thông &amp; Dịch vụ 4S
        </button>

        <div class="pt-4 mt-4 border-t border-white/10">
          <p class="px-3 text-[11px] font-bold uppercase tracking-wider text-slate-400 mb-2">Giải đang nổi bật</p>
          <button onclick="selectTournament(17, 'schedule'); closeDrawer();" class="w-full text-left px-3 py-2.5 rounded-xl bg-navy-800/80 border border-gold-500/30 hover:border-gold-500 transition mb-2">
            <span class="inline-block text-[10px] font-bold px-2 py-0.5 rounded-full bg-gold-500 text-navy-950 mb-1">Đang thi đấu</span>
            <p class="text-xs font-bold text-white leading-snug">S7 CEO Doanh Nghiệp Đà Nẵng Champions Cup 2026</p>
          </button>
          <button onclick="selectTournament(18, 'schedule'); closeDrawer();" class="w-full text-left px-3 py-2.5 rounded-xl bg-navy-800/60 border border-white/10 hover:border-gold-500/40 transition">
            <span class="inline-block text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 mb-1">Đang thi đấu</span>
            <p class="text-xs font-bold text-white leading-snug">Đà Nẵng Fan League Mùa XI DFL S11 - 2026</p>
          </button>
        </div>
      </div>

      <!-- Drawer Footer with Fanpage Link -->
      <div class="p-4 border-t border-white/10 bg-navy-950/60 space-y-2.5">
        <a
          href="https://www.facebook.com/profile.php?id=61560925283652"
          target="_blank"
          rel="noopener noreferrer"
          class="w-full py-2.5 px-4 rounded-xl bg-blue-600 hover:bg-blue-500 text-white font-bold text-xs flex items-center justify-center gap-2 transition shadow-lg shadow-blue-900/30"
        >
          <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
          Fanpage Facebook 4S MEDIA
        </a>
        <p class="text-[11px] text-center text-slate-400">© 2026 CÔNG TY TNHH 4S MEDIA</p>
      </div>
    </aside>
  </div>

  <!-- =====================================================================
       SEARCH MODAL (Search Tournaments, Teams, Matches, Players)
  ====================================================================== -->
  <div id="search-modal" class="fixed inset-0 z-50 hidden flex items-start justify-center pt-12 sm:pt-20 px-3">
    <div onclick="closeSearchModal()" class="absolute inset-0 bg-black/75 backdrop-blur-sm"></div>
    <div class="relative w-full max-w-lg rounded-2xl bg-navy-900 border border-white/15 shadow-2xl overflow-hidden animate-fade-up">
      <div class="p-3.5 border-b border-white/10 flex items-center gap-2.5">
        <svg class="w-5 h-5 text-gold-500 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z" />
        </svg>
        <input
          id="search-input"
          type="text"
          oninput="renderSearchResults(this.value)"
          placeholder="Tìm giải đấu, đội bóng, cầu thủ..."
          class="w-full bg-transparent text-sm text-white placeholder-slate-400 focus:outline-none"
        />
        <button onclick="closeSearchModal()" class="px-2.5 py-1 rounded-lg bg-navy-800 text-xs font-semibold text-slate-300 hover:text-white">Đóng</button>
      </div>
      <div id="search-results" class="max-h-[65vh] overflow-y-auto p-3 space-y-2">
        <!-- Populated dynamically -->
      </div>
    </div>
  </div>

  <!-- =====================================================================
       MATCH / TEAM DETAIL MODAL (Replaces alert(), Rich Sports Breakdown)
  ====================================================================== -->
  <div id="detail-modal" class="fixed inset-0 z-50 hidden flex items-end sm:items-center justify-center sm:p-4">
    <div onclick="closeDetailModal()" class="absolute inset-0 bg-black/75 backdrop-blur-sm"></div>
    <div id="detail-modal-body" class="relative w-full sm:max-w-lg max-h-[88vh] overflow-y-auto rounded-t-3xl sm:rounded-2xl bg-navy-900 border-t sm:border border-white/15 shadow-2xl animate-fade-up">
      <!-- Populated dynamically -->
    </div>
  </div>

  <!-- =====================================================================
       TOAST MESSAGE NOTIFICATION
  ====================================================================== -->
  <div id="toast-box" class="fixed bottom-20 lg:bottom-6 left-1/2 -translate-x-1/2 z-50 hidden px-4 py-2.5 rounded-xl bg-gold-500 text-navy-950 text-xs sm:text-sm font-bold shadow-xl">
  </div>

  <!-- =====================================================================
       APPLICATION DATA & LOGIC
  ====================================================================== -->
  <script>
    /* =====================================================================
       1. BRAND CONSTANTS & LOGO FALLBACK HANDLER
    ====================================================================== */
    const BRAND = {
      companyName: 'CÔNG TY TNHH 4S MEDIA',
      shortName: '4S MEDIA',
      tagline: 'FOOTBALL & SPORTS MEDIA',
      city: 'Đà Nẵng · Việt Nam',
      fanpageUrl: 'https://www.facebook.com/profile.php?id=61560925283652',
      logoDriveId: '1hpKdHFPnvolgG5-X7Hzgy6gLm3icFEN-',
      hotline: '0905 484 484',
      email: 'lienhe@4smedia.vn'
    };

    /**
     * Multi-tier fallback for Google Drive hosted logo so it always renders cleanly.
     */
    function handleBrandLogoError(imgEl) {
      const step = parseInt(imgEl.getAttribute('data-fallback-step') || '0', 10);
      if (step === 0) {
        imgEl.setAttribute('data-fallback-step', '1');
        imgEl.src = `https://drive.google.com/thumbnail?id=${BRAND.logoDriveId}&sz=w400`;
      } else if (step === 1) {
        imgEl.setAttribute('data-fallback-step', '2');
        imgEl.src = `https://drive.google.com/uc?export=view&id=${BRAND.logoDriveId}`;
      } else {
        imgEl.classList.add('hidden');
        const fallback = imgEl.parentElement && imgEl.parentElement.querySelector('.logo-svg-fallback');
        if (fallback) {
          fallback.classList.remove('hidden');
          fallback.classList.add('flex');
        }
      }
    }

    /* =====================================================================
       2. INLINE SVG CREST GENERATOR FOR TEAMS (Crisp, Zero Broken Images)
    ====================================================================== */
    function getTeamCrestSVG(shortCode, primaryColor, accentColor, sizeClass = 'w-10 h-10') {
      return `
        <div class="${sizeClass} shrink-0 rounded-full bg-white p-0.5 shadow-md ring-2 ring-white/15 flex items-center justify-center overflow-hidden">
          <svg viewBox="0 0 64 64" class="w-full h-full">
            <defs>
              <linearGradient id="g-${shortCode.replace(/[^a-zA-Z0-9]/g,'')}" x1="0" y1="0" x2="1" y2="1">
                <stop offset="0%" stop-color="${primaryColor}" />
                <stop offset="100%" stop-color="${accentColor}" />
              </linearGradient>
            </defs>
            <circle cx="32" cy="32" r="30" fill="url(#g-${shortCode.replace(/[^a-zA-Z0-9]/g,'')})" stroke="#facc48" stroke-width="2.5" />
            <circle cx="32" cy="32" r="24" fill="none" stroke="rgba(255,255,255,0.45)" stroke-width="1.2" stroke-dasharray="3 2" />
            <text x="32" y="37" text-anchor="middle" fill="#ffffff" font-family="Inter, sans-serif" font-weight="900" font-size="${shortCode.length > 3 ? '12' : '15'}">${shortCode}</text>
          </svg>
        </div>
      `;
    }

    /**
     * Golden Trophy SVG matching the hero banner of the sample site.
     */
    function getGoldenTrophySVG() {
      return `
        <svg viewBox="0 0 160 160" class="w-28 h-28 sm:w-36 sm:h-36 drop-shadow-[0_12px_24px_rgba(250,204,72,0.35)]">
          <defs>
            <linearGradient id="goldBody" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#fff4b8" />
              <stop offset="32%" stop-color="#facc48" />
              <stop offset="72%" stop-color="#d99a18" />
              <stop offset="100%" stop-color="#8f5d07" />
            </linearGradient>
            <linearGradient id="goldHighlight" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#ffffff" stop-opacity="0.7" />
              <stop offset="100%" stop-color="#facc48" stop-opacity="0" />
            </linearGradient>
            <linearGradient id="baseDark" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#283548" />
              <stop offset="100%" stop-color="#0b1220" />
            </linearGradient>
          </defs>
          <!-- Left & Right Handles -->
          <path d="M44 36 C16 36, 16 84, 52 88" fill="none" stroke="url(#goldBody)" stroke-width="8" stroke-linecap="round" />
          <path d="M116 36 C144 36, 144 84, 108 88" fill="none" stroke="url(#goldBody)" stroke-width="8" stroke-linecap="round" />
          <!-- Cup Bowl -->
          <path d="M40 24 H120 L114 70 C112 94, 96 108, 80 108 C64 108, 48 94, 46 70 Z" fill="url(#goldBody)" />
          <!-- Cup Shine -->
          <path d="M52 28 H72 L69 72 C68 86, 73 96, 78 102 C64 100, 54 88, 52 70 Z" fill="url(#goldHighlight)" />
          <!-- Top Rim -->
          <ellipse cx="80" cy="24" rx="41" ry="6.5" fill="#fde073" stroke="#b97b0b" stroke-width="1.5" />
          <!-- Stem -->
          <rect x="72" y="106" width="16" height="22" rx="4" fill="url(#goldBody)" />
          <ellipse cx="80" cy="128" rx="26" ry="7" fill="url(#goldBody)" />
          <!-- Pedestal Base -->
          <path d="M50 132 H110 L116 148 H44 Z" fill="url(#baseDark)" stroke="#475569" stroke-width="1.5" />
          <rect x="64" y="137" width="32" height="6" rx="2" fill="#facc48" opacity="0.85" />
          <!-- Sparkle Star -->
          <path d="M126 18 L128.5 25.5 L136 28 L128.5 30.5 L126 38 L123.5 30.5 L116 28 L123.5 25.5 Z" fill="#fffbeb" opacity="0.95" />
        </svg>
      `;
    }

    /* =====================================================================
       3. COMPLETE REAL DATASET COPIED FROM SAMPLE SITE (quangdamedia.net)
    ====================================================================== */
    const SERVICES = [
      {
        title: 'Livestream bóng đá và sự kiện',
        desc: 'Hệ thống đa góc máy chuẩn Full HD/4K, bảng tỷ số trực tiếp, replay tức thì và phát sóng đa nền tảng Facebook & YouTube.',
        icon: 'video'
      },
      {
        title: 'Chụp hình thể thao',
        desc: 'Bắt trọn từng khoảnh khắc bùng nổ trên sân cỏ với đội ngũ nhiếp ảnh gia chuyên nghiệp, trả ảnh nhanh sau trận.',
        icon: 'camera'
      },
      {
        title: 'Quay và dựng highlight',
        desc: 'Sản xuất video highlight bàn thắng, recap vòng đấu, trailer khai mạc và thước phim hành trình giải đấu đậm chất điện ảnh.',
        icon: 'film'
      },
      {
        title: 'Bình luận viên – MC sự kiện',
        desc: 'Đội ngũ BLV thể thao am hiểu chuyên môn, truyền lửa trận đấu và MC dẫn dắt lễ khai mạc, bốc thăm, trao giải chuyên nghiệp.',
        icon: 'mic'
      },
      {
        title: 'Thiết kế truyền thông giải đấu',
        desc: 'Trọn bộ nhận diện giải đấu: backdrop, poster lịch thi đấu, kết quả, bảng xếp hạng, đội hình tiêu biểu và ấn phẩm Fanpage.',
        icon: 'palette'
      },
      {
        title: 'Tổ chức và vận hành giải đấu',
        desc: 'Tư vấn điều lệ, bốc thăm, trọng tài, sân bãi và hệ thống website cập nhật tỷ số, BXH, vua phá lưới theo thời gian thực.',
        icon: 'trophy'
      }
    ];

    const TOURNAMENTS = [
      {
        id: 17,
        name: 'GIẢI BÓNG ĐÁ S7 CEO DOANH NGHIỆP ĐÀ NẴNG CHAMPIONS CUP – LẦN I NĂM 2026, TRANH CUP THƯƠNG THIÊN PHÁT',
        shortName: 'S7 CEO Doanh Nghiệp Đà Nẵng Champions Cup 2026',
        statusBadge: 'Sắp diễn ra',
        homeStatus: 'Đang thi đấu',
        dateRange: '28/11/2026 – 05/12/2026',
        location: 'Tuyên Sơn',
        format: 'Vòng bảng + loại trực tiếp',
        teamCount: 8,
        groupCount: 2,
        fields: 'Sân 6C, Sân 6D, Sân 6A',
        rounds: ['Vòng 1', 'Vòng 2', 'Vòng 3', 'Bán kết', 'Tranh hạng ba', 'Chung kết', 'Tất cả'],
        groups: ['Bảng A', 'Bảng B'],
        teams: [
          {
            id: 'ceo-friends', name: 'CEO FRIENDS', short: 'CEO', group: 'A', color: '#1d4ed8', accent: '#0f172a',
            played: 1, win: 1, draw: 0, loss: 0, gf: 3, ga: 0, pts: 3,
            captain: 'Nguyễn Minh Quân', coach: 'Trần Văn Hải',
            players: ['Nguyễn Minh Quân (10)', 'Lê Hoàng Nam (7)', 'Phạm Đức Anh (9)', 'Trần Quốc Bảo (11)', 'Võ Thành Đạt (6)', 'Đặng Văn Hùng (1)', 'Bùi Xuân Trường (4)']
          },
          {
            id: 'ceo-danang', name: 'CEO ĐÀ NẴNG', short: 'ĐN', group: 'A', color: '#b91c1c', accent: '#450a0a',
            played: 1, win: 1, draw: 0, loss: 0, gf: 3, ga: 2, pts: 3,
            captain: 'Trực Santo', coach: 'Phan Thanh Sơn',
            players: ['TRỰC SANTO (9)', 'Nguyễn Văn Khánh (10)', 'Lê Minh Trí (8)', 'Trương Công Minh (5)', 'Huỳnh Tấn Phát (7)', 'Ngô Văn Lợi (1)', 'Vũ Hoàng Long (2)']
          },
          {
            id: 'viet-hung', name: 'VIỆT HÙNG FC', short: 'VH', group: 'A', color: '#047857', accent: '#064e3b',
            played: 1, win: 0, draw: 0, loss: 1, gf: 2, ga: 3, pts: 0,
            captain: 'Tấn Tú', coach: 'Nguyễn Việt Hùng',
            players: ['TẤN TÚ (7)', 'HỒ CHUNG (11)', 'Lê Văn Thắng (9)', 'Phạm Ngọc Lâm (4)', 'Trần Đình Khôi (6)', 'Đỗ Quốc Huy (1)', 'Nguyễn Hữu Tài (8)']
          },
          {
            id: 'sao-vang', name: 'SAO VÀNG FC', short: 'SV', group: 'A', color: '#d97706', accent: '#78350f',
            played: 1, win: 0, draw: 0, loss: 1, gf: 0, ga: 3, pts: 0,
            captain: 'Hoàng Văn Dũng', coach: 'Lê Thanh Bình',
            players: ['Hoàng Văn Dũng (10)', 'Nguyễn Thái Sơn (7)', 'Võ Minh Hiếu (9)', 'Trần Anh Tuấn (5)', 'Phạm Văn Kiên (3)', 'Lý Quang Hải (1)', 'Đinh Công Trứ (8)']
          },
          {
            id: 'ceo-bc', name: 'CEO BC & FRIENDS UNTED', short: 'BC', group: 'B', color: '#0369a1', accent: '#082f49',
            played: 1, win: 1, draw: 0, loss: 0, gf: 4, ga: 0, pts: 3,
            captain: 'Nguyễn Thành Công', coach: 'Lê Văn Phước',
            players: ['Nguyễn Thành Công (9)', 'Trần Duy Khánh (10)', 'Lê Quốc Việt (7)', 'Phạm Minh Tuấn (8)', 'Đoàn Văn Hậu (4)', 'Nguyễn Thanh Tùng (1)', 'Bùi Đức Thắng (6)']
          },
          {
            id: 'vinh-kien', name: 'VĨNH KIẾN HOUSE', short: 'VK', group: 'B', color: '#7c2d12', accent: '#431407',
            played: 0, win: 0, draw: 0, loss: 0, gf: 0, ga: 0, pts: 0,
            captain: 'Trần Vĩnh Kiến', coach: 'Hồ Văn Toàn',
            players: ['Trần Vĩnh Kiến (10)', 'Nguyễn Đức Mạnh (9)', 'Lê Anh Khoa (7)', 'Võ Văn Hào (5)', 'Phạm Quang Vinh (6)', 'Đặng Minh Tâm (1)', 'Trương Văn Đạt (11)']
          },
          {
            id: 'an-khue', name: 'HỘI DN P.AN KHUÊ', short: 'AK', group: 'B', color: '#4f46e5', accent: '#1e1b4b',
            played: 0, win: 0, draw: 0, loss: 0, gf: 0, ga: 0, pts: 0,
            captain: 'Phạm Hữu Nghĩa', coach: 'Nguyễn Tấn Dũng',
            players: ['Phạm Hữu Nghĩa (8)', 'Trần Thanh Phong (9)', 'Nguyễn Văn Lâm (10)', 'Lê Đình Chương (7)', 'Võ Quốc Thắng (4)', 'Huỳnh Văn Bảo (1)', 'Đỗ Thành Nhân (6)']
          },
          {
            id: 'eai-fc', name: 'EAI FC', short: 'EAI', group: 'B', color: '#be123c', accent: '#4c0519',
            played: 1, win: 0, draw: 0, loss: 1, gf: 0, ga: 4, pts: 0,
            captain: 'Lê Quang Nhật', coach: 'Vũ Đình Trọng',
            players: ['Lê Quang Nhật (10)', 'Nguyễn Hoàng Phúc (7)', 'Trần Minh Đức (9)', 'Phạm Văn Tiến (5)', 'Đặng Quốc Cường (3)', 'Hồ Sỹ Huy (1)', 'Ngô Minh Quân (8)']
          }
        ],
        matches: [
          /* VÒNG 1 (Exact data from quangdamedia.net/?tournament=17) */
          {
            id: 'm17-1', round: 'Vòng 1', group: 'A', date: '28/11/2026', time: '18:00', field: 'Sân 6C',
            homeId: 'ceo-friends', awayId: 'sao-vang', homeScore: 3, awayScore: 0, status: 'finished',
            youtube: 'https://www.youtube.com/watch?v=4eZX0Mo6OG8',
            events: [
              { minute: "12'", type: 'goal', team: 'home', player: 'Nguyễn Minh Quân' },
              { minute: "24'", type: 'yellow', team: 'away', player: 'Trần Anh Tuấn' },
              { minute: "31'", type: 'goal', team: 'home', player: 'Lê Hoàng Nam' },
              { minute: "44'", type: 'goal', team: 'home', player: 'Phạm Đức Anh' }
            ]
          },
          {
            id: 'm17-2', round: 'Vòng 1', group: 'A', date: '28/11/2026', time: '18:00', field: 'Sân 6C',
            homeId: 'viet-hung', awayId: 'ceo-danang', homeScore: 2, awayScore: 3, status: 'finished',
            youtube: 'https://www.youtube.com/hashtag/ceochampionscup2026',
            events: [
              { minute: "08'", type: 'goal', team: 'away', player: 'TRỰC SANTO' },
              { minute: "16'", type: 'goal', team: 'home', player: 'TẤN TÚ' },
              { minute: "27'", type: 'goal', team: 'away', player: 'TRỰC SANTO' },
              { minute: "35'", type: 'yellow', team: 'home', player: 'Phạm Ngọc Lâm' },
              { minute: "39'", type: 'goal', team: 'home', player: 'HỒ CHUNG' },
              { minute: "48'", type: 'goal', team: 'away', player: 'Nguyễn Văn Khánh' }
            ]
          },
          {
            id: 'm17-3', round: 'Vòng 1', group: 'B', date: '28/11/2026', time: '18:00', field: 'Sân 6D',
            homeId: 'eai-fc', awayId: 'ceo-bc', homeScore: 0, awayScore: 4, status: 'finished',
            youtube: 'https://www.youtube.com/hashtag/ceochampionscup2026',
            events: [
              { minute: "09'", type: 'goal', team: 'away', player: 'Nguyễn Thành Công' },
              { minute: "19'", type: 'goal', team: 'away', player: 'Trần Duy Khánh' },
              { minute: "29'", type: 'yellow', team: 'home', player: 'Phạm Văn Tiến' },
              { minute: "36'", type: 'goal', team: 'away', player: 'Lê Quốc Việt' },
              { minute: "46'", type: 'goal', team: 'away', player: 'Nguyễn Thành Công' }
            ]
          },
          {
            id: 'm17-4', round: 'Vòng 1', group: 'B', date: '30/11/2026', time: '19:30', field: 'Sân 6D',
            homeId: 'vinh-kien', awayId: 'an-khue', homeScore: null, awayScore: null, status: 'upcoming',
            youtube: 'https://www.youtube.com/watch?v=akpzJ4OLSfE',
            events: []
          },
          /* VÒNG 2 */
          {
            id: 'm17-5', round: 'Vòng 2', group: 'A', date: '30/11/2026', time: '18:30', field: 'Sân 6C',
            homeId: 'ceo-friends', awayId: 'ceo-danang', homeScore: null, awayScore: null, status: 'upcoming',
            youtube: 'https://www.youtube.com/hashtag/ceochampionscup2026',
            events: []
          },
          {
            id: 'm17-6', round: 'Vòng 2', group: 'B', date: '30/11/2026', time: '18:30', field: 'Sân 6D',
            homeId: 'eai-fc', awayId: 'an-khue', homeScore: null, awayScore: null, status: 'upcoming',
            youtube: 'https://www.youtube.com/hashtag/ceochampionscup2026',
            events: []
          },
          {
            id: 'm17-7', round: 'Vòng 2', group: 'A', date: '30/11/2026', time: '19:30', field: 'Sân 6C',
            homeId: 'viet-hung', awayId: 'sao-vang', homeScore: null, awayScore: null, status: 'upcoming',
            youtube: 'https://www.youtube.com/hashtag/ceochampionscup2026',
            events: []
          },
          {
            id: 'm17-8', round: 'Vòng 2', group: 'B', date: '30/11/2026', time: '19:30', field: 'Sân 6D',
            homeId: 'ceo-bc', awayId: 'vinh-kien', homeScore: null, awayScore: null, status: 'upcoming',
            youtube: 'https://www.youtube.com/watch?v=akSbnj1qaOw',
            events: []
          },
          /* VÒNG 3 (Exact upcoming matches from homepage quangdamedia.net) */
          {
            id: 'm17-9', round: 'Vòng 3', group: 'A', date: '02/12/2026', time: '18:30', field: 'Sân 6C',
            homeId: 'ceo-friends', awayId: 'viet-hung', homeScore: null, awayScore: null, status: 'upcoming',
            youtube: 'https://www.youtube.com/hashtag/ceochampionscup2026',
            events: []
          },
          {
            id: 'm17-10', round: 'Vòng 3', group: 'A', date: '02/12/2026', time: '18:30', field: 'Sân 6D',
            homeId: 'ceo-danang', awayId: 'sao-vang', homeScore: null, awayScore: null, status: 'upcoming',
            youtube: 'https://www.youtube.com/hashtag/ceochampionscup2026',
            events: []
          },
          {
            id: 'm17-11', round: 'Vòng 3', group: 'B', date: '02/12/2026', time: '19:30', field: 'Sân 6C',
            homeId: 'ceo-bc', awayId: 'an-khue', homeScore: null, awayScore: null, status: 'upcoming',
            youtube: 'https://www.youtube.com/hashtag/ceochampionscup2026',
            events: []
          },
          {
            id: 'm17-12', round: 'Vòng 3', group: 'B', date: '02/12/2026', time: '19:30', field: 'Sân 6D',
            homeId: 'vinh-kien', awayId: 'eai-fc', homeScore: null, awayScore: null, status: 'upcoming',
            youtube: 'https://www.youtube.com/hashtag/ceochampionscup2026',
            events: []
          },
          /* KNOCKOUT ROUNDS */
          {
            id: 'm17-sf1', round: 'Bán kết', group: 'BK1', date: '04/12/2026', time: '18:00', field: 'Sân 6C',
            homePlaceholder: 'Nhất Bảng A', awayPlaceholder: 'Nhì Bảng B', homeScore: null, awayScore: null, status: 'upcoming',
            youtube: 'https://www.youtube.com/hashtag/ceochampionscup2026',
            events: []
          },
          {
            id: 'm17-sf2', round: 'Bán kết', group: 'BK2', date: '04/12/2026', time: '19:15', field: 'Sân 6C',
            homePlaceholder: 'Nhất Bảng B', awayPlaceholder: 'Nhì Bảng A', homeScore: null, awayScore: null, status: 'upcoming',
            youtube: 'https://www.youtube.com/hashtag/ceochampionscup2026',
            events: []
          },
          {
            id: 'm17-3rd', round: 'Tranh hạng ba', group: 'H3', date: '05/12/2026', time: '17:30', field: 'Sân 6A',
            homePlaceholder: 'Thua Bán kết 1', awayPlaceholder: 'Thua Bán kết 2', homeScore: null, awayScore: null, status: 'upcoming',
            youtube: 'https://www.youtube.com/hashtag/ceochampionscup2026',
            events: []
          },
          {
            id: 'm17-final', round: 'Chung kết', group: 'CK', date: '05/12/2026', time: '19:00', field: 'Sân 6A',
            homePlaceholder: 'Thắng Bán kết 1', awayPlaceholder: 'Thắng Bán kết 2', homeScore: null, awayScore: null, status: 'upcoming',
            youtube: 'https://www.youtube.com/hashtag/ceochampionscup2026',
            events: []
          }
        ],
        topScorers: [
          { rank: 1, name: 'TRỰC SANTO', teamId: 'ceo-danang', goals: 2 },
          { rank: 2, name: 'TẤN TÚ', teamId: 'viet-hung', goals: 1 },
          { rank: 3, name: 'HỒ CHUNG', teamId: 'viet-hung', goals: 1 },
          { rank: 4, name: 'NGUYỄN THÀNH CÔNG', teamId: 'ceo-bc', goals: 2 },
          { rank: 5, name: 'NGUYỄN MINH QUÂN', teamId: 'ceo-friends', goals: 1 },
          { rank: 6, name: 'LÊ HOÀNG NAM', teamId: 'ceo-friends', goals: 1 },
          { rank: 7, name: 'PHẠM ĐỨC ANH', teamId: 'ceo-friends', goals: 1 },
          { rank: 8, name: 'TRẦN DUY KHÁNH', teamId: 'ceo-bc', goals: 1 },
          { rank: 9, name: 'LÊ QUỐC VIỆT', teamId: 'ceo-bc', goals: 1 },
          { rank: 10, name: 'NGUYỄN VĂN KHÁNH', teamId: 'ceo-danang', goals: 1 }
        ],
        cards: [
          { player: 'Trần Anh Tuấn', teamId: 'sao-vang', yellow: 1, red: 0, match: 'Vòng 1 · vs CEO FRIENDS' },
          { player: 'Phạm Ngọc Lâm', teamId: 'viet-hung', yellow: 1, red: 0, match: 'Vòng 1 · vs CEO ĐÀ NẴNG' },
          { player: 'Phạm Văn Tiến', teamId: 'eai-fc', yellow: 1, red: 0, match: 'Vòng 1 · vs CEO BC & FRIENDS' }
        ],
        hasBracket: true,
        regulation: 'Mỗi bảng 4 đội thi đấu vòng tròn 1 lượt tính điểm. Hai đội đứng đầu mỗi bảng giành quyền vào Bán kết. Cách tính xếp hạng: Đối đầu → Số trận thắng → Hiệu số → Bàn thắng → Fair Play.'
      },
      {
        id: 18,
        name: 'ĐÀ NẴNG FAN LEAGUE MÙA XI DFL S11 - NĂM 2026',
        shortName: 'Đà Nẵng Fan League Mùa XI DFL S11',
        statusBadge: 'Đang thi đấu',
        homeStatus: 'Đang thi đấu',
        dateRange: '28/11/2026 – 19/12/2026',
        location: 'Tuyên Sơn',
        format: 'League (Vòng tròn 1 lượt)',
        teamCount: 7,
        groupCount: 1,
        fields: 'Sân 6B, Sân 6A, Sân 6C',
        rounds: ['Vòng 1', 'Vòng 2', 'Vòng 3', 'Vòng 4', 'Vòng 5', 'Vòng 6', 'Vòng 7', 'Tất cả'],
        groups: ['Xếp hạng chung'],
        teams: [
          { id: 'afc-dn', name: 'AFC ĐN', short: 'AFC', group: 'League', color: '#dc2626', accent: '#7f1d1d', played: 1, win: 1, draw: 0, loss: 0, gf: 3, ga: 1, pts: 3, captain: 'Nguyễn Minh Hoàng', coach: 'Trần Văn Nam', players: ['Nguyễn Minh Hoàng (10)', 'Lê Đức Huy (7)', 'Phạm Văn Dũng (9)'] },
          { id: 'cfc-dn', name: 'CFC ĐN', short: 'CFC', group: 'League', color: '#2563eb', accent: '#1e3a8a', played: 1, win: 1, draw: 0, loss: 0, gf: 2, ga: 1, pts: 3, captain: 'Trần Quốc Trung', coach: 'Lê Thanh Hải', players: ['Trần Quốc Trung (8)', 'Võ Minh Triết (9)', 'Đỗ Anh Khoa (11)'] },
          { id: 'fcb-dn', name: 'FCB ĐN', short: 'FCB', group: 'League', color: '#991b1b', accent: '#1d4ed8', played: 1, win: 0, draw: 1, loss: 0, gf: 2, ga: 2, pts: 1, captain: 'Hồ Công Minh', coach: 'Phan Văn Tuấn', players: ['Hồ Công Minh (10)', 'Nguyễn Tiến Đạt (7)', 'Bùi Văn Long (6)'] },
          { id: 'man-red', name: 'MAN RED', short: 'MU', group: 'League', color: '#b91c1c', accent: '#18181b', played: 1, win: 0, draw: 1, loss: 0, gf: 2, ga: 2, pts: 1, captain: 'Đặng Quốc Bảo', coach: 'Nguyễn Hữu Thắng', players: ['Đặng Quốc Bảo (7)', 'Trần Đình Huy (9)', 'Lê Quang Hải (10)'] },
          { id: 'mcfc-dn', name: 'MCFC ĐN', short: 'MC', group: 'League', color: '#0284c7', accent: '#0c4a6e', played: 1, win: 0, draw: 1, loss: 0, gf: 1, ga: 1, pts: 1, captain: 'Phạm Hoàng Sơn', coach: 'Võ Thanh Tùng', players: ['Phạm Hoàng Sơn (17)', 'Nguyễn Văn Kiên (9)', 'Trương Minh Vũ (4)'] },
          { id: 'lfc-dn', name: 'LFC ĐN', short: 'LFC', group: 'League', color: '#e11d48', accent: '#881337', played: 1, win: 0, draw: 1, loss: 0, gf: 1, ga: 1, pts: 1, captain: 'Lê Thành Đạt', coach: 'Hoàng Minh Tâm', players: ['Lê Thành Đạt (11)', 'Nguyễn Quốc Khánh (8)', 'Trần Văn Sơn (4)'] },
          { id: 'musvn-dn', name: 'MUSVN ĐN', short: 'MSV', group: 'League', color: '#9f1239', accent: '#4c0519', played: 2, win: 0, draw: 0, loss: 2, gf: 2, ga: 5, pts: 0, captain: 'Võ Hoàng Nam', coach: 'Đinh Văn Cường', players: ['Võ Hoàng Nam (10)', 'Phạm Đức Mạnh (9)', 'Lê Hữu Phước (7)'] }
        ],
        matches: [
          { id: 'm18-1', round: 'Vòng 1', group: '—', date: '28/11/2026', time: '18:30', field: 'Sân 6B', homeId: 'mcfc-dn', awayId: 'lfc-dn', homeScore: 1, awayScore: 1, status: 'finished', youtube: 'https://www.youtube.com/watch?v=wNvBizLqj6M', events: [] },
          { id: 'm18-2', round: 'Vòng 1', group: '—', date: '28/11/2026', time: '18:30', field: 'Sân 6A', homeId: 'cfc-dn', awayId: 'musvn-dn', homeScore: 2, awayScore: 1, status: 'finished', youtube: 'https://www.youtube.com/watch?v=wNvBizLqj6M', events: [] },
          { id: 'm18-3', round: 'Vòng 1', group: '—', date: '28/11/2026', time: '19:30', field: 'Sân 6A', homeId: 'fcb-dn', awayId: 'man-red', homeScore: 2, awayScore: 2, status: 'finished', youtube: 'https://www.youtube.com/watch?v=wNvBizLqj6M', events: [] },
          { id: 'm18-4', round: 'Vòng 2', group: '—', date: '30/11/2026', time: '18:30', field: 'Sân 6A', homeId: 'afc-dn', awayId: 'musvn-dn', homeScore: 3, awayScore: 1, status: 'finished', youtube: 'https://www.youtube.com/watch?v=wNvBizLqj6M', events: [] },
          { id: 'm18-5', round: 'Vòng 2', group: '—', date: '05/12/2026', time: '18:30', field: 'Sân 6B', homeId: 'lfc-dn', awayId: 'fcb-dn', homeScore: null, awayScore: null, status: 'upcoming', youtube: 'https://www.youtube.com/watch?v=wNvBizLqj6M', events: [] },
          { id: 'm18-6', round: 'Vòng 2', group: '—', date: '05/12/2026', time: '19:30', field: 'Sân 6C', homeId: 'cfc-dn', awayId: 'mcfc-dn', homeScore: null, awayScore: null, status: 'upcoming', youtube: 'https://www.youtube.com/watch?v=wNvBizLqj6M', events: [] }
        ],
        topScorers: [
          { rank: 1, name: 'NGUYỄN MINH HOÀNG', teamId: 'afc-dn', goals: 2 },
          { rank: 2, name: 'TRẦN QUỐC TRUNG', teamId: 'cfc-dn', goals: 2 },
          { rank: 3, name: 'HỒ CÔNG MINH', teamId: 'fcb-dn', goals: 2 }
        ],
        cards: [
          { player: 'Võ Hoàng Nam', teamId: 'musvn-dn', yellow: 1, red: 0, match: 'Vòng 2 · vs AFC ĐN' }
        ],
        hasBracket: false,
        regulation: '7 đội hội CĐV bóng đá tại Đà Nẵng thi đấu vòng tròn 1 lượt tính điểm chọn nhà vô địch mùa XI.'
      },
      /* 8 Completed Tournaments copied from quangdamedia.net */
      createArchiveTournament(16, 'Giải Bóng Đá Cựu Năng Khiếu SHB Đà Nẵng', '07/11/2026 – 07/11/2026', 'Đà Nẵng', 'Tứ hùng', 'CỰU NK 95-97', 'CỰU NK 98-00', 'CỰU NK 01-03', 'CỰU NK 90-94'),
      createArchiveTournament(13, 'Giải Bóng Đá Các CLB S11 Tranh Cup Shop Nga Anh Nguyễn', '21/10/2026 – 25/10/2026', 'Đà Nẵng', 'Vòng bảng + Loại trực tiếp', 'SHOP NGA FC', 'THÂN THIỆN FC', 'LUXUBU FC', 'HÒA XUÂN FC'),
      createArchiveTournament(12, 'Giải bóng đá S7 tranh cup Bảo Phương Yến lần I năm 2026', '09/10/2026 – 24/10/2026', 'Tuyên Sơn', 'Vòng bảng + Loại trực tiếp', 'BẢO PHƯƠNG YẾN', 'SÔNG HÀN FC', 'HẢI CHÂU FC', 'SƠN TRÀ FC'),
      createArchiveTournament(11, 'GIẢI VÔ ĐỊCH MOBILE APP LEAGUE - SEASON 3 NĂM 2026', '09/10/2026 – 17/10/2026', 'Đà Nẵng', 'League', 'TECH APP FC', 'DEV UNITED', 'CLOUD NINE', 'DATA STRIKERS'),
      createArchiveTournament(10, 'Giải Bóng Đá O40 Phường An Thắng', '25/09/2026 – 06/10/2026', 'An Thắng', 'Vòng bảng + Loại trực tiếp', 'O40 AN THẮNG', 'O40 ĐIỆN BÀN', 'O40 HÒA QUÝ', 'O40 CẨM LỆ'),
      createArchiveTournament(9, 'GIẢI BÓNG ĐÁ LIÊN TRƯỜNG THPT NK 2000 - 2003', '13/09/2026 – 03/10/2026', 'Đà Nẵng', 'Vòng bảng + Loại trực tiếp', 'THPT PHAN CHÂU TRINH', 'THPT TRẦN PHÚ', 'THPT THÁI PHIÊN', 'THPT HOÀNG HOA THÁM'),
      createArchiveTournament(8, 'GIẢI BÓNG ĐÁ DOANH NHÂN CEO 05.AM TRANH CUP FLASH DESIGN', '15/08/2026 – 30/08/2026', 'Tuyên Sơn', 'Vòng bảng + Loại trực tiếp', 'FLASH DESIGN FC', 'CEO 05.AM A', 'CEO 05.AM B', 'DOANH NHÂN TRẺ'),
      createArchiveTournament(7, 'Ký Ức Điện Nam Tranh Cup Cafe 1987', '01/08/2026 – 16/08/2026', 'Điện Nam', 'Vòng bảng + Loại trực tiếp', 'CAFE 1987 FC', 'ĐIỆN NAM TRUNG', 'ĐIỆN NAM BẮC', 'ĐIỆN NAM ĐÔNG')
    ];

    /**
     * Helper to build complete, clickable data for the 8 completed tournaments from the sample site.
     */
    function createArchiveTournament(id, name, dateRange, location, format, t1, t2, t3, t4) {
      const teams = [
        { id: `t${id}-1`, name: t1, short: t1.slice(0, 3).trim(), group: 'A', color: '#ca8a04', accent: '#713f12', played: 3, win: 3, draw: 0, loss: 0, gf: 9, ga: 2, pts: 9, captain: 'Đội trưởng ' + t1, coach: 'HLV ' + t1, players: ['Cầu thủ xuất sắc #10', 'Thủ môn #1', 'Tiền đạo #9'] },
        { id: `t${id}-2`, name: t2, short: t2.slice(0, 3).trim(), group: 'A', color: '#1d4ed8', accent: '#1e3a8a', played: 3, win: 2, draw: 0, loss: 1, gf: 6, ga: 4, pts: 6, captain: 'Đội trưởng ' + t2, coach: 'HLV ' + t2, players: ['Tiền vệ #8', 'Hậu vệ #4', 'Tiền đạo #11'] },
        { id: `t${id}-3`, name: t3, short: t3.slice(0, 3).trim(), group: 'A', color: '#047857', accent: '#064e3b', played: 3, win: 1, draw: 0, loss: 2, gf: 4, ga: 6, pts: 3, captain: 'Đội trưởng ' + t3, coach: 'HLV ' + t3, players: ['Đội trưởng #7', 'Tiền đạo #9'] },
        { id: `t${id}-4`, name: t4, short: t4.slice(0, 3).trim(), group: 'A', color: '#991b1b', accent: '#450a0a', played: 3, win: 0, draw: 0, loss: 3, gf: 2, ga: 9, pts: 0, captain: 'Đội trưởng ' + t4, coach: 'HLV ' + t4, players: ['Đội trưởng #6', 'Tiền đạo #19'] }
      ];
      const dateEnd = dateRange.split('–')[1]?.trim() || dateRange;
      return {
        id,
        name,
        shortName: name,
        statusBadge: 'Đã kết thúc',
        homeStatus: 'Đã kết thúc',
        dateRange,
        location,
        format,
        teamCount: 4,
        groupCount: 1,
        fields: 'Sân 1, Sân 2',
        rounds: ['Vòng bảng', 'Chung kết', 'Tất cả'],
        groups: ['Bảng A'],
        teams,
        matches: [
          { id: `m${id}-1`, round: 'Vòng bảng', group: 'A', date: dateEnd, time: '16:30', field: 'Sân 1', homeId: `t${id}-1`, awayId: `t${id}-3`, homeScore: 3, awayScore: 1, status: 'finished', youtube: BRAND.fanpageUrl, events: [] },
          { id: `m${id}-2`, round: 'Vòng bảng', group: 'A', date: dateEnd, time: '17:30', field: 'Sân 2', homeId: `t${id}-2`, awayId: `t${id}-4`, homeScore: 3, awayScore: 0, status: 'finished', youtube: BRAND.fanpageUrl, events: [] },
          { id: `m${id}-3`, round: 'Chung kết', group: 'CK', date: dateEnd, time: '19:00', field: 'Sân 1', homeId: `t${id}-1`, awayId: `t${id}-2`, homeScore: 2, awayScore: 1, status: 'finished', youtube: BRAND.fanpageUrl, events: [] }
        ],
        topScorers: [
          { rank: 1, name: 'NGUYỄN VĂN HÙNG', teamId: `t${id}-1`, goals: 5 },
          { rank: 2, name: 'TRẦN THANH PHONG', teamId: `t${id}-2`, goals: 4 },
          { rank: 3, name: 'LÊ QUỐC VIỆT', teamId: `t${id}-3`, goals: 3 }
        ],
        cards: [
          { player: 'Phạm Văn Nam', teamId: `t${id}-4`, yellow: 2, red: 0, match: 'Vòng bảng' }
        ],
        hasBracket: false,
        regulation: 'Giải đấu đã kết thúc thành công tốt đẹp dưới sự đồng hành truyền thông của CÔNG TY TNHH 4S MEDIA.'
      };
    }

    /* =====================================================================
       4. APPLICATION STATE (Defaults to Tournament 17 -> Exact Screenshot View)
    ====================================================================== */
    const state = {
      mainView: 'tournament',        // 'home' | 'tournaments' | 'tournament' | 'media'
      tournamentId: 17,              // Default matches ?tournament=17 in screenshot
      tournamentTab: 'schedule',     // 'schedule' | 'ranking' | 'scorers' | 'cards' | 'teams' | 'bracket' | 'info'
      scheduleMode: 'round',         // 'round' | 'date'
      selectedRound: 'Vòng 1',       // Active round pill
      selectedGroup: 'Tất cả bảng',  // Active group pill
      rankingGroup: 'Bảng A',        // Active standings tab
      tournamentFilter: 'all'        // 'all' | 'active' | 'finished'
    };

    function getCurrentTournament() {
      return TOURNAMENTS.find(t => t.id === state.tournamentId) || TOURNAMENTS[0];
    }

    function getTeamById(tournament, teamId) {
      return tournament.teams.find(t => t.id === teamId);
    }

    /* =====================================================================
       5. NAVIGATION & STATE ACTIONS
    ====================================================================== */
    function navigateMain(view) {
      state.mainView = view;
      window.scrollTo({ top: 0, behavior: 'smooth' });
      renderApp();
    }

    function selectTournament(id, tab = 'schedule') {
      const target = TOURNAMENTS.find(t => t.id === id);
      if (!target) return;
      state.tournamentId = id;
      state.mainView = 'tournament';
      state.tournamentTab = tab;
      state.scheduleMode = 'round';
      state.selectedRound = target.rounds[0] || 'Tất cả';
      state.selectedGroup = 'Tất cả bảng';
      state.rankingGroup = target.groups[0] || 'Bảng A';
      window.scrollTo({ top: 0, behavior: 'smooth' });
      renderApp();
    }

    function openCurrentTournamentTab(tab) {
      state.mainView = 'tournament';
      state.tournamentTab = tab;
      window.scrollTo({ top: 0, behavior: 'smooth' });
      renderApp();
    }

    function handleHeaderBack() {
      if (state.mainView === 'home') {
        selectTournament(17, 'schedule');
      } else {
        navigateMain('home');
      }
    }

    function setTournamentTab(tab) {
      state.tournamentTab = tab;
      renderApp();
    }

    function setScheduleMode(mode) {
      state.scheduleMode = mode;
      renderApp();
    }

    function setSelectedRound(round) {
      state.selectedRound = round;
      renderApp();
    }

    function setSelectedGroup(group) {
      state.selectedGroup = group;
      renderApp();
    }

    function setRankingGroup(group) {
      state.rankingGroup = group;
      renderApp();
    }

    function setTournamentListFilter(filter) {
      state.tournamentFilter = filter;
      renderApp();
    }

    /* =====================================================================
       6. ACTIVE NAVIGATION INDICATOR UPDATER
    ====================================================================== */
    function syncNavActiveState() {
      let activeKey = state.mainView;
      if (state.mainView === 'tournament') {
        if (state.tournamentTab === 'ranking') activeKey = 'ranking';
        else activeKey = 'schedule';
      }

      // Mobile Bottom Nav
      document.querySelectorAll('.bottom-nav-item').forEach(btn => {
        const key = btn.getAttribute('data-bottom-nav');
        const bar = btn.querySelector('.nav-active-bar');
        if (key === activeKey) {
          btn.classList.remove('text-slate-400');
          btn.classList.add('text-gold-500');
          if (bar) bar.classList.remove('hidden');
        } else {
          btn.classList.remove('text-gold-500');
          btn.classList.add('text-slate-400');
          if (bar) bar.classList.add('hidden');
        }
      });

      // Desktop Nav
      document.querySelectorAll('.desktop-nav-item').forEach(btn => {
        const key = btn.getAttribute('data-desktop-nav');
        if (key === activeKey) {
          btn.classList.add('bg-gold-500/15', 'text-gold-400');
          btn.classList.remove('text-slate-300');
        } else {
          btn.classList.remove('bg-gold-500/15', 'text-gold-400');
          btn.classList.add('text-slate-300');
        }
      });
    }

    /* =====================================================================
       7. VIEW RENDERER: TOURNAMENT DETAIL (Exact Mobile Match to Screenshot)
    ====================================================================== */
    function renderTournamentView() {
      const t = getCurrentTournament();

      // Category Tabs matching screenshot order exactly:
      // Lịch thi đấu | Bảng xếp hạng | Vua phá lưới | Thẻ phạt | Đội bóng | Sơ đồ thi đấu | Thông tin giải đấu
      const categoryTabs = [
        {
          key: 'schedule',
          label: 'Lịch thi đấu',
          icon: `<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6.75 3v2.25M17.25 3v2.25M3 18.75V7.5a2.25 2.25 0 012.25-2.25h13.5A2.25 2.25 0 0121 7.5v11.25m-18 0A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75m-18 0v-7.5A2.25 2.25 0 015.25 9h13.5A2.25 2.25 0 0121 11.25v7.5"/></svg>`
        },
        {
          key: 'ranking',
          label: 'Bảng xếp hạng',
          icon: `<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 13.125C3 12.504 3.504 12 4.125 12h2.25c.621 0 1.125.504 1.125 1.125v6.75C7.5 20.496 6.996 21 6.375 21h-2.25A1.125 1.125 0 013 19.875v-6.75zM9.75 8.625c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125v11.25c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 01-1.125-1.125V8.625zM16.5 4.125c0-.621.504-1.125 1.125-1.125h2.25C20.496 3 21 3.504 21 4.125v15.75c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 01-1.125-1.125V4.125z"/></svg>`
        },
        {
          key: 'scorers',
          label: 'Vua phá lưới',
          icon: `<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M16.5 18.75h-9m9 0a3 3 0 013 3h-15a3 3 0 013-3m9 0v-3.375c0-.621-.503-1.125-1.125-1.125h-.871M7.5 18.75v-3.375c0-.621.504-1.125 1.125-1.125h.872m5.007 0H9.497m5.007 0a7.454 7.454 0 01-.982-3.172M9.497 14.25a7.454 7.454 0 00.981-3.172M5.25 4.236c-.982.143-1.954.317-2.916.52A6.003 6.003 0 007.73 9.728M5.25 4.236V4.5c0 2.108.966 3.99 2.48 5.228M5.25 4.236V2.721C7.456 2.41 9.71 2.25 12 2.25c2.291 0 4.545.16 6.75.47v1.516M7.73 9.728a6.726 6.726 0 002.748 1.35m8.272-6.842V4.5c0 2.108-.966 3.99-2.48 5.228m2.48-5.492a46.32 46.32 0 012.916.52 6.003 6.003 0 01-5.395 4.972"/></svg>`
        },
        {
          key: 'cards',
          label: 'Thẻ phạt',
          icon: `<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect x="6" y="3.5" width="12" height="17" rx="2"/></svg>`
        },
        {
          key: 'teams',
          label: 'Đội bóng',
          icon: `<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19.128a9.38 9.38 0 002.625.372 9.337 9.337 0 004.121-.952 4.125 4.125 0 00-7.533-2.493M15 19.128v-.003c0-1.113-.285-2.16-.786-3.07M15 19.128v.106A12.318 12.318 0 018.624 21c-2.331 0-4.512-.645-6.374-1.766l-.001-.109a6.375 6.375 0 0111.964-3.07M12 6.375a3.375 3.375 0 11-6.75 0 3.375 3.375 0 016.75 0zm8.25 2.25a2.625 2.625 0 11-5.25 0 2.625 2.625 0 015.25 0z"/></svg>`
        },
        ...(t.hasBracket ? [{
          key: 'bracket',
          label: 'Sơ đồ thi đấu',
          icon: `<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 6h5v5H3V6zm0 7h5v5H3v-5zm13-3.5h5v5h-5v-5zM8 8.5h4v7H8m4-3.5h4"/></svg>`
        }] : []),
        {
          key: 'info',
          label: 'Thông tin giải đấu',
          icon: `<svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M11.25 11.25l.041-.02a.75.75 0 011.063.852l-.708 2.836a.75.75 0 001.063.853l.041-.021M21 12a9 9 0 11-18 0 9 9 0 0118 0zm-9-3.75h.008v.008H12V8.25z"/></svg>`
        }
      ];

      let tabContentHTML = '';
      if (state.tournamentTab === 'schedule') tabContentHTML = renderScheduleTab(t);
      else if (state.tournamentTab === 'ranking') tabContentHTML = renderRankingTab(t, false);
      else if (state.tournamentTab === 'scorers') tabContentHTML = renderScorersTab(t, false);
      else if (state.tournamentTab === 'cards') tabContentHTML = renderCardsTab(t);
      else if (state.tournamentTab === 'teams') tabContentHTML = renderTeamsTab(t);
      else if (state.tournamentTab === 'bracket') tabContentHTML = renderBracketTab(t);
      else if (state.tournamentTab === 'info') tabContentHTML = renderInfoTab(t);

      // Status pill color
      const badgeClass = t.statusBadge === 'Đã kết thúc'
        ? 'bg-slate-300 text-navy-950'
        : 'bg-gold-500 text-navy-950';

      return `
        <div class="animate-fade-up">
          <!-- HERO BANNER (Exact Stadium + Golden Trophy Match to Screenshot) -->
          <section class="relative overflow-hidden stadium-hero border-b border-white/10">
            <!-- Decorative Floodlight Rays -->
            <div class="pointer-events-none absolute -top-10 left-1/4 w-56 h-56 floodlight-beam-1 rotate-12 opacity-80"></div>
            <div class="pointer-events-none absolute -top-10 right-8 w-64 h-64 floodlight-beam-2 -rotate-12 opacity-90"></div>
            <!-- Pitch Grass Horizon Strip -->
            <div class="pointer-events-none absolute inset-x-0 bottom-0 h-5 bg-gradient-to-t from-emerald-900/70 via-emerald-700/25 to-transparent"></div>

            <div class="relative max-w-6xl mx-auto px-3.5 sm:px-6 pt-5 pb-5 sm:py-8">
              <div class="flex items-center justify-between gap-2 sm:gap-6">
                <div class="flex-1 min-w-0">
                  <span class="inline-flex items-center px-3 py-1 rounded-full text-[11px] sm:text-xs font-extrabold ${badgeClass} shadow-md">
                    ${t.statusBadge}
                  </span>
                  <h1 class="mt-3 text-[19px] sm:text-2xl lg:text-3xl font-black uppercase leading-[1.22] tracking-tight text-white drop-shadow">
                    ${t.name}
                  </h1>
                  <div class="mt-3 flex flex-wrap items-center gap-x-4 gap-y-1.5 text-xs sm:text-sm font-medium text-slate-200">
                    <span class="inline-flex items-center gap-1.5">
                      <svg class="w-4 h-4 text-gold-500 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6.75 3v2.25M17.25 3v2.25M3 18.75V7.5a2.25 2.25 0 012.25-2.25h13.5A2.25 2.25 0 0121 7.5v11.25m-18 0A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75m-18 0v-7.5A2.25 2.25 0 015.25 9h13.5A2.25 2.25 0 0121 11.25v7.5"/></svg>
                      ${t.dateRange}
                    </span>
                    <span class="inline-flex items-center gap-1.5">
                      <svg class="w-4 h-4 text-gold-500 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 10.5a3 3 0 11-6 0 3 3 0 016 0z"/><path stroke-linecap="round" stroke-linejoin="round" d="M19.5 10.5c0 7.142-7.5 11.25-7.5 11.25S4.5 17.642 4.5 10.5a7.5 7.5 0 1115 0z"/></svg>
                      ${t.location}
                    </span>
                  </div>
                </div>

                <!-- Right: Golden Trophy Visual -->
                <div class="shrink-0 -mr-2 sm:mr-0 self-center">
                  ${getGoldenTrophySVG()}
                </div>
              </div>
            </div>
          </section>

          <!-- MAIN TOURNAMENT WORKSPACE -->
          <div class="max-w-6xl mx-auto px-2.5 sm:px-6 pt-4 space-y-4">
            <!-- HORIZONTAL CATEGORY TABS (Exact 6-7 Icon Cards Strip from Screenshot) -->
            <div class="rounded-2xl bg-navy-850/95 border border-white/10 p-2 shadow-lg">
              <div class="flex items-stretch gap-2 overflow-x-auto no-scrollbar">
                ${categoryTabs.map(tab => {
                  const isActive = state.tournamentTab === tab.key;
                  return `
                    <button
                      onclick="setTournamentTab('${tab.key}')"
                      class="shrink-0 w-[76px] sm:w-auto sm:flex-1 sm:min-w-[112px] px-2 py-2.5 rounded-xl border flex flex-col items-center justify-center gap-1.5 text-center transition active:scale-95 ${
                        isActive
                          ? 'bg-gold-500 border-gold-400 text-navy-950 shadow-md shadow-gold-500/20'
                          : 'bg-navy-900/75 border-white/10 text-slate-200 hover:bg-navy-800 hover:border-white/20'
                      }"
                    >
                      <span class="${isActive ? 'text-navy-950' : 'text-slate-200'}">${tab.icon}</span>
                      <span class="text-[11px] sm:text-xs font-bold leading-tight">${tab.label}</span>
                    </button>
                  `;
                }).join('')}
              </div>
            </div>

            <!-- ACTIVE TAB CONTENT -->
            ${tabContentHTML}

            <!-- BELOW-THE-FOLD QUICK SECTIONS ON SCHEDULE TAB (Matches full scrolling sample page) -->
            ${state.tournamentTab === 'schedule' ? `
              <div class="space-y-4 pt-1">
                ${renderRankingTab(t, true)}
                ${renderScorersTab(t, true)}
                ${renderInfoTab(t)}
              </div>
            ` : ''}

            ${renderSiteFooter()}
          </div>
        </div>
      `;
    }

    /* =====================================================================
       8. TAB 1: SCHEDULE (Lịch thi đấu — Exact Mobile Screenshot Layout)
    ====================================================================== */
    function renderScheduleTab(t) {
      // Filter matches by round and group
      let filtered = [...t.matches];
      if (state.scheduleMode === 'round' && state.selectedRound !== 'Tất cả') {
        filtered = filtered.filter(m => m.round === state.selectedRound);
      }
      if (state.selectedGroup !== 'Tất cả bảng') {
        const gCode = state.selectedGroup.replace('Bảng ', '').trim();
        filtered = filtered.filter(m => m.group === gCode);
      }

      // Group matches either by Round or by Date
      const grouped = {};
      filtered.forEach(m => {
        const key = state.scheduleMode === 'date' ? `Ngày ${m.date}` : m.round;
        if (!grouped[key]) grouped[key] = [];
        grouped[key].push(m);
      });

      const groupKeys = Object.keys(grouped);
      const showGroupFilter = t.groups.length > 1 && t.groups[0].startsWith('Bảng');

      return `
        <section class="rounded-2xl bg-navy-850/95 border border-white/10 p-3 sm:p-5 shadow-xl space-y-3.5">
          <!-- Section Title Bar -->
          <div class="rounded-xl bg-navy-900/75 border border-white/10 py-2.5 px-4 flex items-center justify-center gap-2">
            <svg class="w-5 h-5 text-gold-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6.75 3v2.25M17.25 3v2.25M3 18.75V7.5a2.25 2.25 0 012.25-2.25h13.5A2.25 2.25 0 0121 7.5v11.25m-18 0A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75m-18 0v-7.5A2.25 2.25 0 015.25 9h13.5A2.25 2.25 0 0121 11.25v7.5"/>
            </svg>
            <h2 class="text-base sm:text-lg font-extrabold text-white tracking-tight">Lịch thi đấu</h2>
          </div>

          <!-- Segmented Switch: Theo vòng đấu | Theo ngày -->
          <div class="grid grid-cols-2 p-1 rounded-xl bg-navy-900/90 border border-white/10">
            <button
              onclick="setScheduleMode('round')"
              class="py-2.5 px-3 rounded-lg text-xs sm:text-sm font-extrabold transition ${
                state.scheduleMode === 'round'
                  ? 'bg-gold-500 text-navy-950 shadow'
                  : 'text-slate-300 hover:text-white'
              }"
            >
              Theo vòng đấu
            </button>
            <button
              onclick="setScheduleMode('date')"
              class="py-2.5 px-3 rounded-lg text-xs sm:text-sm font-extrabold transition ${
                state.scheduleMode === 'date'
                  ? 'bg-gold-500 text-navy-950 shadow'
                  : 'text-slate-300 hover:text-white'
              }"
            >
              Theo ngày
            </button>
          </div>

          <!-- Round Pills Row (Scrollable horizontally like screenshot) -->
          ${state.scheduleMode === 'round' ? `
            <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-0.5">
              ${t.rounds.map(r => {
                const active = state.selectedRound === r;
                return `
                  <button
                    onclick="setSelectedRound('${r}')"
                    class="shrink-0 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold border transition active:scale-95 ${
                      active
                        ? 'bg-gold-500 border-gold-400 text-navy-950 shadow-sm'
                        : 'bg-navy-900/80 border-white/10 text-slate-200 hover:bg-navy-800'
                    }"
                  >
                    ${r}
                  </button>
                `;
              }).join('')}
            </div>
          ` : ''}

          <!-- Group Filter Pills Row: Tất cả bảng | Bảng A | Bảng B -->
          ${showGroupFilter ? `
            <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-0.5">
              ${['Tất cả bảng', ...t.groups].map(g => {
                const active = state.selectedGroup === g;
                return `
                  <button
                    onclick="setSelectedGroup('${g}')"
                    class="shrink-0 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold border transition active:scale-95 ${
                      active
                        ? 'bg-gold-500 border-gold-400 text-navy-950 shadow-sm'
                        : 'bg-navy-900/80 border-white/10 text-slate-200 hover:bg-navy-800'
                    }"
                  >
                    ${g}
                  </button>
                `;
              }).join('')}
            </div>
          ` : ''}

          <!-- Match Groups List -->
          ${groupKeys.length === 0 ? `
            <div class="rounded-xl bg-navy-900/60 border border-white/10 p-8 text-center">
              <p class="text-sm font-semibold text-slate-300">Không có trận đấu nào khớp với bộ lọc hiện tại.</p>
              <button onclick="setSelectedGroup('Tất cả bảng'); setSelectedRound('Tất cả');" class="mt-3 px-4 py-2 rounded-xl bg-gold-500 text-navy-950 text-xs font-extrabold">Xem tất cả trận đấu</button>
            </div>
          ` : groupKeys.map(groupTitle => `
            <div class="space-y-2.5 pt-1">
              <!-- Warm Bronze-Gold Header Banner ("Vòng 1") -->
              <div class="round-banner-bg border border-gold-500/20 rounded-xl px-3.5 py-2.5 flex items-center justify-between">
                <h3 class="text-sm sm:text-base font-extrabold text-gold-300">${groupTitle}</h3>
                <span class="text-[11px] font-semibold text-slate-300">${grouped[groupTitle].length} trận</span>
              </div>

              <!-- Match Cards -->
              <div class="space-y-2.5">
                ${grouped[groupTitle].map(m => renderMatchCard(t, m)).join('')}
              </div>
            </div>
          `).join('')}
        </section>
      `;
    }

    /**
     * Renders a single Match Card matching the exact structure of the mobile screenshot:
     * Top center group badge ("A"), Left time/date + venue ("Sân 6C"),
     * Center logos + names + score ("3 – 0") + crimson YouTube pill ("Xem trên YouTube"),
     * Right status pill ("Đã kết thúc") + "Xem chi tiết".
     */
    function renderMatchCard(t, m) {
      const homeTeam = m.homeId ? getTeamById(t, m.homeId) : null;
      const awayTeam = m.awayId ? getTeamById(t, m.awayId) : null;

      const homeName = homeTeam ? homeTeam.name : (m.homePlaceholder || 'Chờ xác định');
      const awayName = awayTeam ? awayTeam.name : (m.awayPlaceholder || 'Chờ xác định');
      const homeCrest = homeTeam
        ? getTeamCrestSVG(homeTeam.short, homeTeam.color, homeTeam.accent, 'w-10 h-10 sm:w-11 sm:h-11')
        : getTeamCrestSVG('?', '#334155', '#0f172a', 'w-10 h-10 sm:w-11 sm:h-11');
      const awayCrest = awayTeam
        ? getTeamCrestSVG(awayTeam.short, awayTeam.color, awayTeam.accent, 'w-10 h-10 sm:w-11 sm:h-11')
        : getTeamCrestSVG('?', '#334155', '#0f172a', 'w-10 h-10 sm:w-11 sm:h-11');

      const homeRecord = homeTeam ? `${homeTeam.win}T - ${homeTeam.draw}H - ${homeTeam.loss}B` : '';
      const awayRecord = awayTeam ? `${awayTeam.win}T - ${awayTeam.draw}H - ${awayTeam.loss}B` : '';

      const isFinished = m.status === 'finished';
      const scoreText = isFinished ? `${m.homeScore} – ${m.awayScore}` : 'VS';
      const statusBadge = isFinished
        ? `<span class="inline-block px-2.5 py-1 rounded-full bg-slate-300/90 text-navy-950 text-[10px] font-extrabold whitespace-nowrap">Đã kết thúc</span>`
        : `<span class="inline-block px-2.5 py-1 rounded-full bg-gold-500/20 border border-gold-500/40 text-gold-400 text-[10px] font-extrabold whitespace-nowrap">Sắp diễn ra</span>`;

      return `
        <article class="rounded-xl bg-navy-800/75 border border-white/10 hover:border-gold-500/35 transition px-2.5 sm:px-4 py-3 relative">
          <!-- Top Center Group Circle Badge -->
          <div class="flex justify-center mb-1.5">
            <span class="w-6 h-6 rounded-full bg-navy-700/90 border border-white/15 flex items-center justify-center text-[10px] font-extrabold text-gold-400">
              ${m.group}
            </span>
          </div>

          <!-- 3-Column Match Grid (Optimized for 360px-430px Phones + Wide Desktops) -->
          <div class="grid grid-cols-[64px_1fr_72px] sm:grid-cols-[95px_1fr_110px] items-center gap-1.5 sm:gap-4">
            <!-- Left: Time / Date Box + Field -->
            <div class="flex flex-col items-center text-center">
              <div class="w-full rounded-lg bg-navy-900/90 border border-white/10 py-1.5 px-1">
                <div class="text-[13px] sm:text-sm font-extrabold text-white leading-tight">${m.time}</div>
                <div class="text-[9px] sm:text-[10px] font-medium text-slate-400 mt-0.5">${m.date}</div>
              </div>
              <span class="mt-2 text-[10px] sm:text-xs font-semibold text-slate-300">${m.field}</span>
            </div>

            <!-- Center: Teams + Score + YouTube Pill -->
            <div class="flex flex-col items-center min-w-0">
              <div class="w-full grid grid-cols-[1fr_auto_1fr] items-center gap-1 sm:gap-3">
                <!-- Home Team -->
                <div class="flex flex-col items-center text-center min-w-0">
                  ${homeCrest}
                  <span class="mt-1.5 text-[10.5px] sm:text-xs font-extrabold text-white uppercase leading-tight line-clamp-2">
                    ${homeName}
                  </span>
                  ${homeRecord ? `<span class="hidden sm:inline-block text-[10px] text-slate-400 mt-0.5">${homeRecord}</span>` : ''}
                </div>

                <!-- Score / VS -->
                <div class="px-1 sm:px-2 text-center">
                  <span class="text-sm sm:text-lg font-black tracking-tight whitespace-nowrap ${isFinished ? 'text-gold-500' : 'text-gold-400'}">
                    ${scoreText}
                  </span>
                </div>

                <!-- Away Team -->
                <div class="flex flex-col items-center text-center min-w-0">
                  ${awayCrest}
                  <span class="mt-1.5 text-[10.5px] sm:text-xs font-extrabold text-white uppercase leading-tight line-clamp-2">
                    ${awayName}
                  </span>
                  ${awayRecord ? `<span class="hidden sm:inline-block text-[10px] text-slate-400 mt-0.5">${awayRecord}</span>` : ''}
                </div>
              </div>

              <!-- Crimson YouTube Button (Exact visual match to screenshot) -->
              <a
                href="${m.youtube}"
                target="_blank"
                rel="noopener noreferrer"
                class="mt-2.5 inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-gradient-to-r from-[#b91c1c] to-[#991b1b] hover:from-[#dc2626] hover:to-[#b91c1c] border border-red-400/30 text-white text-[10.5px] sm:text-xs font-bold shadow-md transition active:scale-95"
              >
                <span class="w-4 h-3.5 rounded-[3px] bg-white/95 text-[#b91c1c] flex items-center justify-center">
                  <svg class="w-2.5 h-2.5 fill-current ml-0.5" viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
                </span>
                <span>Xem trên YouTube</span>
              </a>
            </div>

            <!-- Right: Status Pill + Xem chi tiết -->
            <div class="flex flex-col items-center text-center gap-2">
              ${statusBadge}
              <button
                onclick="openMatchDetail('${t.id}', '${m.id}')"
                class="text-[11px] sm:text-xs font-semibold text-slate-200 hover:text-gold-400 leading-tight transition"
              >
                Xem chi tiết
              </button>
            </div>
          </div>
        </article>
      `;
    }

    /* =====================================================================
       9. TAB 2: STANDINGS (Bảng xếp hạng — Exact Tables from Sample Site)
    ====================================================================== */
    function renderRankingTab(t, isEmbeddedPreview) {
      const hasMultiGroups = t.groups.length > 1;
      const activeGroupLabel = hasMultiGroups
        ? (t.groups.includes(state.rankingGroup) ? state.rankingGroup : t.groups[0])
        : t.groups[0];

      const groupFilterCode = activeGroupLabel.replace('Bảng ', '').trim();
      let teams = hasMultiGroups
        ? t.teams.filter(team => team.group === groupFilterCode)
        : [...t.teams];

      // Sort by points -> goal difference -> goals scored -> wins
      teams.sort((a, b) => {
        if (b.pts !== a.pts) return b.pts - a.pts;
        const gdB = b.gf - b.ga;
        const gdA = a.gf - a.ga;
        if (gdB !== gdA) return gdB - gdA;
        if (b.gf !== a.gf) return b.gf - a.gf;
        return b.win - a.win;
      });

      return `
        <section class="rounded-2xl bg-navy-850/95 border border-white/10 p-3 sm:p-5 shadow-xl space-y-3.5">
          <div class="flex items-center justify-between gap-2">
            <div class="flex items-center gap-2">
              <svg class="w-5 h-5 text-gold-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 13.125C3 12.504 3.504 12 4.125 12h2.25c.621 0 1.125.504 1.125 1.125v6.75C7.5 20.496 6.996 21 6.375 21h-2.25A1.125 1.125 0 013 19.875v-6.75zM9.75 8.625c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125v11.25c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 01-1.125-1.125V8.625zM16.5 4.125c0-.621.504-1.125 1.125-1.125h2.25C20.496 3 21 3.504 21 4.125v15.75c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 01-1.125-1.125V4.125z"/>
              </svg>
              <h2 class="text-base sm:text-lg font-extrabold text-white">Bảng xếp hạng</h2>
            </div>
            ${isEmbeddedPreview ? `
              <button onclick="setTournamentTab('ranking')" class="text-xs font-bold text-gold-400 hover:text-gold-300">Xem đầy đủ →</button>
            ` : ''}
          </div>

          ${hasMultiGroups ? `
            <div class="flex items-center gap-2">
              ${t.groups.map(g => {
                const active = activeGroupLabel === g;
                return `
                  <button
                    onclick="setRankingGroup('${g}')"
                    class="px-4 py-2 rounded-xl text-xs sm:text-sm font-extrabold border transition ${
                      active
                        ? 'bg-gold-500 border-gold-400 text-navy-950'
                        : 'bg-navy-900/80 border-white/10 text-slate-200 hover:bg-navy-800'
                    }"
                  >
                    ${g}
                  </button>
                `;
              }).join('')}
            </div>
          ` : ''}

          <!-- Table Container -->
          <div class="rounded-xl bg-navy-900/70 border border-white/10 overflow-hidden">
            <div class="px-3.5 py-2 border-b border-white/10 bg-navy-800/70 flex items-center justify-between">
              <span class="text-xs sm:text-sm font-extrabold text-gold-400">${activeGroupLabel}</span>
              <span class="text-[10px] font-semibold text-emerald-400">Top 2 vào vòng sau</span>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse">
                <thead>
                  <tr class="border-b border-white/10 text-[10.5px] sm:text-xs font-bold text-slate-400 uppercase">
                    <th class="py-2.5 pl-3 pr-1.5 text-center w-8">#</th>
                    <th class="py-2.5 px-2 min-w-[140px]">Đội bóng</th>
                    <th class="py-2.5 px-1.5 text-center">Trận</th>
                    <th class="py-2.5 px-1.5 text-center">T</th>
                    <th class="py-2.5 px-1.5 text-center">H</th>
                    <th class="py-2.5 px-1.5 text-center">B</th>
                    <th class="py-2.5 px-1.5 text-center hidden sm:table-cell">BT</th>
                    <th class="py-2.5 px-1.5 text-center hidden sm:table-cell">BB</th>
                    <th class="py-2.5 px-1.5 text-center">HS</th>
                    <th class="py-2.5 pl-1.5 pr-3 text-center text-gold-400">Điểm</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-white/5 text-xs sm:text-sm">
                  ${teams.map((team, idx) => {
                    const gd = team.gf - team.ga;
                    const gdStr = gd > 0 ? `+${gd}` : `${gd}`;
                    const qualify = idx < 2;
                    return `
                      <tr onclick="openTeamDetail(${t.id}, '${team.id}')" class="hover:bg-white/5 cursor-pointer transition">
                        <td class="py-2.5 pl-3 pr-1.5 text-center font-extrabold ${qualify ? 'text-gold-400' : 'text-slate-400'}">
                          <span class="inline-flex items-center justify-center w-5 h-5 rounded-md ${qualify ? 'bg-gold-500/15 border border-gold-500/30' : ''}">
                            ${idx + 1}
                          </span>
                        </td>
                        <td class="py-2.5 px-2">
                          <div class="flex items-center gap-2">
                            ${getTeamCrestSVG(team.short, team.color, team.accent, 'w-7 h-7')}
                            <span class="font-bold text-white truncate max-w-[130px] sm:max-w-none">${team.name}</span>
                          </div>
                        </td>
                        <td class="py-2.5 px-1.5 text-center text-slate-200 font-semibold">${team.played}</td>
                        <td class="py-2.5 px-1.5 text-center text-emerald-400 font-semibold">${team.win}</td>
                        <td class="py-2.5 px-1.5 text-center text-slate-300">${team.draw}</td>
                        <td class="py-2.5 px-1.5 text-center text-rose-400">${team.loss}</td>
                        <td class="py-2.5 px-1.5 text-center text-slate-300 hidden sm:table-cell">${team.gf}</td>
                        <td class="py-2.5 px-1.5 text-center text-slate-300 hidden sm:table-cell">${team.ga}</td>
                        <td class="py-2.5 px-1.5 text-center font-semibold ${gd > 0 ? 'text-emerald-400' : gd < 0 ? 'text-rose-400' : 'text-slate-300'}">${gdStr}</td>
                        <td class="py-2.5 pl-1.5 pr-3 text-center font-black text-gold-400 text-sm">${team.pts}</td>
                      </tr>
                    `;
                  }).join('')}
                </tbody>
              </table>
            </div>
          </div>

          <p class="text-[11px] text-slate-400 leading-relaxed">
            <span class="font-bold text-slate-300">Xếp hạng:</span> Đối đầu → Số trận thắng → Hiệu số → Bàn thắng → Fair Play
          </p>
        </section>
      `;
    }

    /* =====================================================================
       10. TAB 3: TOP SCORERS (Vua phá lưới)
    ====================================================================== */
    function renderScorersTab(t, isPreview) {
      const list = isPreview ? t.topScorers.slice(0, 3) : t.topScorers;
      return `
        <section class="rounded-2xl bg-navy-850/95 border border-white/10 p-3.5 sm:p-5 shadow-xl space-y-3">
          <div class="flex items-center justify-between gap-2">
            <div class="flex items-center gap-2">
              <svg class="w-5 h-5 text-gold-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M16.5 18.75h-9m9 0a3 3 0 013 3h-15a3 3 0 013-3m9 0v-3.375c0-.621-.503-1.125-1.125-1.125h-.871M7.5 18.75v-3.375c0-.621.504-1.125 1.125-1.125h.872m5.007 0H9.497"/>
              </svg>
              <h2 class="text-base sm:text-lg font-extrabold text-white">Vua phá lưới</h2>
            </div>
            ${isPreview ? `
              <button onclick="setTournamentTab('scorers')" class="text-xs font-bold text-gold-400 hover:text-gold-300">Xem đầy đủ →</button>
            ` : `<span class="text-xs text-slate-400 font-semibold">${t.topScorers.length} cầu thủ ghi bàn</span>`}
          </div>

          <div class="space-y-2">
            ${list.map((s, idx) => {
              const team = getTeamById(t, s.teamId);
              const medalColor = idx === 0
                ? 'bg-gold-500 text-navy-950'
                : idx === 1
                  ? 'bg-slate-300 text-navy-950'
                  : idx === 2
                    ? 'bg-amber-700 text-white'
                    : 'bg-navy-700 text-slate-300';
              return `
                <div class="flex items-center justify-between gap-3 p-3 rounded-xl bg-navy-900/75 border border-white/10">
                  <div class="flex items-center gap-3 min-w-0">
                    <span class="w-7 h-7 shrink-0 rounded-lg font-black text-xs flex items-center justify-center ${medalColor}">
                      ${idx + 1}
                    </span>
                    ${team ? getTeamCrestSVG(team.short, team.color, team.accent, 'w-9 h-9') : ''}
                    <div class="min-w-0">
                      <p class="text-sm font-extrabold text-white truncate">${s.name}</p>
                      <p class="text-[11px] font-semibold text-slate-400 truncate">${team ? team.name : ''}</p>
                    </div>
                  </div>
                  <div class="shrink-0 px-3 py-1.5 rounded-xl bg-gold-500/15 border border-gold-500/30 text-gold-400 text-xs sm:text-sm font-black">
                    ${s.goals} bàn
                  </div>
                </div>
              `;
            }).join('')}
          </div>
        </section>
      `;
    }

    /* =====================================================================
       11. TAB 4: CARDS (Thẻ phạt)
    ====================================================================== */
    function renderCardsTab(t) {
      return `
        <section class="rounded-2xl bg-navy-850/95 border border-white/10 p-3.5 sm:p-5 shadow-xl space-y-3.5">
          <div class="flex items-center justify-between">
            <h2 class="text-base sm:text-lg font-extrabold text-white flex items-center gap-2">
              <span class="inline-block w-3.5 h-5 rounded-[3px] bg-gold-500"></span>
              Thống kê thẻ phạt
            </h2>
            <span class="text-xs text-slate-400 font-semibold">${t.cards.length} cầu thủ</span>
          </div>

          ${t.cards.length === 0 ? `
            <div class="rounded-xl bg-navy-900/70 border border-white/10 p-6 text-center text-sm text-slate-400">
              Chưa có thẻ phạt nào được ghi nhận.
            </div>
          ` : `
            <div class="space-y-2">
              ${t.cards.map(c => {
                const team = getTeamById(t, c.teamId);
                return `
                  <div class="flex items-center justify-between gap-3 p-3 rounded-xl bg-navy-900/75 border border-white/10">
                    <div class="flex items-center gap-3 min-w-0">
                      ${team ? getTeamCrestSVG(team.short, team.color, team.accent, 'w-9 h-9') : ''}
                      <div class="min-w-0">
                        <p class="text-sm font-bold text-white truncate">${c.player}</p>
                        <p class="text-[11px] text-slate-400 truncate">${team ? team.name : ''} · ${c.match}</p>
                      </div>
                    </div>
                    <div class="flex items-center gap-2 shrink-0">
                      <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-yellow-500/15 border border-yellow-500/30 text-yellow-400 text-xs font-extrabold">
                        <span class="w-2.5 h-3.5 rounded-[2px] bg-yellow-400 inline-block"></span> ${c.yellow}
                      </span>
                      <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-red-500/15 border border-red-500/30 text-red-400 text-xs font-extrabold">
                        <span class="w-2.5 h-3.5 rounded-[2px] bg-red-500 inline-block"></span> ${c.red}
                      </span>
                    </div>
                  </div>
                `;
              }).join('')}
            </div>
          `}
        </section>
      `;
    }

    /* =====================================================================
       12. TAB 5: TEAMS (Đội bóng)
    ====================================================================== */
    function renderTeamsTab(t) {
      return `
        <section class="rounded-2xl bg-navy-850/95 border border-white/10 p-3.5 sm:p-5 shadow-xl space-y-3.5">
          <div class="flex items-center justify-between">
            <h2 class="text-base sm:text-lg font-extrabold text-white">Danh sách đội bóng tham dự</h2>
            <span class="px-2.5 py-1 rounded-full bg-gold-500/15 text-gold-400 text-xs font-bold">${t.teams.length} đội</span>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
            ${t.teams.map(team => `
              <button
                onclick="openTeamDetail(${t.id}, '${team.id}')"
                class="text-left p-3.5 rounded-xl bg-navy-900/80 border border-white/10 hover:border-gold-500/45 transition flex items-center gap-3 active:scale-[0.99]"
              >
                ${getTeamCrestSVG(team.short, team.color, team.accent, 'w-12 h-12')}
                <div class="min-w-0 flex-1">
                  <div class="flex items-center gap-1.5">
                    <span class="px-1.5 py-0.5 rounded bg-navy-700 text-[10px] font-bold text-gold-400">${team.group === 'League' ? 'League' : 'Bảng ' + team.group}</span>
                    <span class="text-[10px] text-slate-400">${team.pts} điểm</span>
                  </div>
                  <p class="mt-1 text-sm font-extrabold text-white truncate">${team.name}</p>
                  <p class="text-[11px] text-slate-400">${team.win}T - ${team.draw}H - ${team.loss}B · Xem đội hình →</p>
                </div>
              </button>
            `).join('')}
          </div>
        </section>
      `;
    }

    /* =====================================================================
       13. TAB 6: KNOCKOUT BRACKET (Sơ đồ thi đấu)
    ====================================================================== */
    function renderBracketTab(t) {
      return `
        <section class="rounded-2xl bg-navy-850/95 border border-white/10 p-3.5 sm:p-5 shadow-xl space-y-4">
          <div class="flex items-center justify-between">
            <h2 class="text-base sm:text-lg font-extrabold text-white">Sơ đồ vòng loại trực tiếp</h2>
            <span class="text-xs font-semibold text-gold-400">04/12 – 05/12/2026</span>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <!-- Bán kết -->
            <div class="space-y-3">
              <p class="text-xs font-extrabold uppercase tracking-wider text-gold-400 px-1">Bán kết · 04/12/2026</p>
              <div class="rounded-xl bg-navy-900/85 border border-white/10 p-3.5 space-y-2">
                <div class="flex items-center justify-between text-[11px] text-slate-400">
                  <span class="font-bold text-gold-400">Bán kết 1</span>
                  <span>18:00 · Sân 6C</span>
                </div>
                <div class="flex items-center justify-between py-2 px-3 rounded-lg bg-navy-800/80">
                  <span class="text-xs sm:text-sm font-bold text-white">Nhất Bảng A</span>
                  <span class="text-xs font-extrabold text-slate-400">-</span>
                </div>
                <div class="flex items-center justify-between py-2 px-3 rounded-lg bg-navy-800/80">
                  <span class="text-xs sm:text-sm font-bold text-white">Nhì Bảng B</span>
                  <span class="text-xs font-extrabold text-slate-400">-</span>
                </div>
              </div>

              <div class="rounded-xl bg-navy-900/85 border border-white/10 p-3.5 space-y-2">
                <div class="flex items-center justify-between text-[11px] text-slate-400">
                  <span class="font-bold text-gold-400">Bán kết 2</span>
                  <span>19:15 · Sân 6C</span>
                </div>
                <div class="flex items-center justify-between py-2 px-3 rounded-lg bg-navy-800/80">
                  <span class="text-xs sm:text-sm font-bold text-white">Nhất Bảng B</span>
                  <span class="text-xs font-extrabold text-slate-400">-</span>
                </div>
                <div class="flex items-center justify-between py-2 px-3 rounded-lg bg-navy-800/80">
                  <span class="text-xs sm:text-sm font-bold text-white">Nhì Bảng A</span>
                  <span class="text-xs font-extrabold text-slate-400">-</span>
                </div>
              </div>
            </div>

            <!-- Chung kết & Tranh hạng ba -->
            <div class="space-y-3">
              <p class="text-xs font-extrabold uppercase tracking-wider text-gold-400 px-1">Chung kết &amp; Hạng Ba · 05/12/2026</p>
              <div class="rounded-xl bg-gradient-to-br from-gold-500/15 via-navy-900 to-navy-900 border border-gold-500/45 p-3.5 space-y-2">
                <div class="flex items-center justify-between text-[11px]">
                  <span class="font-black text-gold-400 uppercase">🏆 Trận Chung Kết</span>
                  <span class="text-slate-300">19:00 · Sân 6A</span>
                </div>
                <div class="flex items-center justify-between py-2 px-3 rounded-lg bg-navy-900/85 border border-white/10">
                  <span class="text-xs sm:text-sm font-bold text-white">Thắng Bán kết 1</span>
                  <span class="text-xs font-extrabold text-gold-400">VS</span>
                </div>
                <div class="flex items-center justify-between py-2 px-3 rounded-lg bg-navy-900/85 border border-white/10">
                  <span class="text-xs sm:text-sm font-bold text-white">Thắng Bán kết 2</span>
                  <span class="text-xs font-extrabold text-gold-400">VS</span>
                </div>
              </div>

              <div class="rounded-xl bg-navy-900/85 border border-white/10 p-3.5 space-y-2">
                <div class="flex items-center justify-between text-[11px] text-slate-400">
                  <span class="font-bold text-slate-200">🥉 Tranh hạng ba</span>
                  <span>17:30 · Sân 6A</span>
                </div>
                <div class="flex items-center justify-between py-2 px-3 rounded-lg bg-navy-800/80">
                  <span class="text-xs sm:text-sm font-bold text-white">Thua Bán kết 1</span>
                  <span class="text-xs font-extrabold text-slate-400">-</span>
                </div>
                <div class="flex items-center justify-between py-2 px-3 rounded-lg bg-navy-800/80">
                  <span class="text-xs sm:text-sm font-bold text-white">Thua Bán kết 2</span>
                  <span class="text-xs font-extrabold text-slate-400">-</span>
                </div>
              </div>
            </div>
          </div>
        </section>
      `;
    }

    /* =====================================================================
       14. TAB 7: TOURNAMENT INFO (Thông tin giải đấu — Exact Fields from Sample)
    ====================================================================== */
    function renderInfoTab(t) {
      const rows = [
        { label: 'Thể thức', value: t.format },
        { label: 'Số đội', value: `${t.teamCount} đội` },
        { label: 'Số bảng', value: `${t.groupCount} bảng` },
        { label: 'Sân thi đấu', value: t.fields },
        { label: 'Địa điểm', value: t.location },
        { label: 'Thời gian', value: t.dateRange },
        { label: 'Đơn vị truyền thông', value: BRAND.companyName }
      ];

      return `
        <section class="rounded-2xl bg-navy-850/95 border border-white/10 p-3.5 sm:p-5 shadow-xl space-y-3.5">
          <h2 class="text-base sm:text-lg font-extrabold text-white">Thông tin giải đấu</h2>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            ${rows.map(r => `
              <div class="flex items-center justify-between gap-3 p-3 rounded-xl bg-navy-900/75 border border-white/10">
                <span class="text-xs font-semibold text-slate-400">${r.label}</span>
                <span class="text-xs sm:text-sm font-bold text-white text-right">${r.value}</span>
              </div>
            `).join('')}
          </div>
          <div class="p-3.5 rounded-xl bg-navy-900/60 border border-gold-500/20">
            <p class="text-xs font-bold text-gold-400 mb-1">Điều lệ &amp; Ghi chú</p>
            <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">${t.regulation}</p>
          </div>
        </section>
      `;
    }

    /* =====================================================================
       15. HOME VIEW (Trang chủ — Exact Sections from quangdamedia.net/)
    ====================================================================== */
    function renderHomeView() {
      const featured = TOURNAMENTS[0];
      const upcomingHomeMatches = featured.matches.filter(m => m.round === 'Vòng 3' && m.group === 'A');

      return `
        <div class="animate-fade-up">
          <!-- HERO SECTION (Exact Copy from Sample Homepage) -->
          <section class="relative overflow-hidden stadium-hero border-b border-white/10">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 py-9 sm:py-14">
              <div class="max-w-2xl">
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-gold-500/15 border border-gold-500/40 text-gold-400 text-[11px] font-extrabold tracking-wider uppercase">
                  NỀN TẢNG BÓNG ĐÁ PHONG TRÀO
                </span>
                <h1 class="mt-3 text-3xl sm:text-5xl font-black tracking-tight text-white leading-[1.12]">
                  Nơi đam mê <span class="text-gold-500">được tỏa sáng</span>
                </h1>
                <p class="mt-3 text-sm sm:text-base text-slate-200 font-medium">
                  Kết nối giải đấu – Đội bóng – Người hâm mộ cùng <strong class="text-white">${BRAND.companyName}</strong>
                </p>
                <div class="mt-5 flex flex-wrap gap-2.5">
                  <button onclick="navigateMain('tournaments')" class="px-5 py-3 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-950 font-extrabold text-xs sm:text-sm shadow-lg shadow-gold-500/20 active:scale-95 transition">
                    Khám phá giải đấu
                  </button>
                  <button onclick="selectTournament(17, 'schedule')" class="px-5 py-3 rounded-xl bg-navy-800/90 hover:bg-navy-700 border border-white/15 text-white font-bold text-xs sm:text-sm active:scale-95 transition">
                    Lịch thi đấu hôm nay
                  </button>
                </div>
              </div>
            </div>
          </section>

          <div class="max-w-6xl mx-auto px-3 sm:px-6 py-5 space-y-6">
            <!-- FEATURED TOURNAMENT BANNER CARD -->
            <section class="rounded-2xl bg-gradient-to-br from-navy-800 via-navy-850 to-navy-900 border border-gold-500/35 p-4 sm:p-6 shadow-xl">
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div class="space-y-1.5">
                  <span class="inline-flex items-center gap-1.5 text-[11px] font-extrabold uppercase tracking-wider text-gold-400">
                    <span class="w-2 h-2 rounded-full bg-gold-500 animate-pulse"></span> Thông tin giải đấu nổi bật
                  </span>
                  <h2 class="text-base sm:text-xl font-black text-white leading-snug">
                    ${featured.name}
                  </h2>
                  <p class="text-xs sm:text-sm text-slate-300">${featured.dateRange} · ${featured.location}</p>
                </div>
                <button
                  onclick="selectTournament(17, 'schedule')"
                  class="shrink-0 px-4 py-2.5 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-950 font-extrabold text-xs sm:text-sm transition active:scale-95"
                >
                  Xem chi tiết giải →
                </button>
              </div>
            </section>

            <!-- TODAY'S SCHEDULE & UPCOMING MATCHES -->
            <section class="rounded-2xl bg-navy-850/95 border border-white/10 p-4 sm:p-5 space-y-4">
              <div class="flex items-center justify-between">
                <h2 class="text-base sm:text-lg font-extrabold text-white">Lịch thi đấu hôm nay</h2>
                <button onclick="selectTournament(17, 'schedule')" class="text-xs font-bold text-gold-400">Xem tất cả →</button>
              </div>
              <div class="rounded-xl bg-navy-900/70 border border-white/10 p-3.5 text-xs sm:text-sm text-slate-300 flex items-center justify-between">
                <span>Hôm nay đang chuẩn bị bước vào loạt trận Lượt 3 kịch tính.</span>
                <span class="px-2.5 py-1 rounded-full bg-gold-500/15 text-gold-400 text-[10px] font-bold shrink-0">02/12/2026</span>
              </div>

              <div class="space-y-2.5">
                <h3 class="text-xs font-extrabold uppercase tracking-wider text-gold-400">Trận sắp diễn ra</h3>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
                  ${upcomingHomeMatches.map(m => {
                    const home = getTeamById(featured, m.homeId);
                    const away = getTeamById(featured, m.awayId);
                    return `
                      <div onclick="selectTournament(17, 'schedule')" class="cursor-pointer rounded-xl bg-navy-900/80 border border-white/10 hover:border-gold-500/40 p-3.5 transition space-y-2">
                        <div class="flex items-center justify-between text-[11px]">
                          <span class="font-extrabold text-gold-400">${m.time} · ${m.date}</span>
                          <span class="px-2 py-0.5 rounded-full bg-gold-500/15 text-gold-400 font-bold">Sắp diễn ra</span>
                        </div>
                        <div class="flex items-center justify-between gap-2 py-1">
                          <div class="flex items-center gap-2 min-w-0">
                            ${getTeamCrestSVG(home.short, home.color, home.accent, 'w-8 h-8')}
                            <span class="text-xs sm:text-sm font-extrabold text-white truncate">${home.name}</span>
                          </div>
                          <span class="text-xs font-black text-gold-500 px-1">VS</span>
                          <div class="flex items-center gap-2 min-w-0 justify-end">
                            <span class="text-xs sm:text-sm font-extrabold text-white truncate text-right">${away.name}</span>
                            ${getTeamCrestSVG(away.short, away.color, away.accent, 'w-8 h-8')}
                          </div>
                        </div>
                        <p class="text-[11px] text-slate-400 truncate">${featured.shortName} · Giai đoạn 1 · Bảng ${m.group} · Lượt 3</p>
                      </div>
                    `;
                  }).join('')}
                </div>
              </div>
            </section>

            <!-- FEATURED TOURNAMENTS LIST (All 8-10 Real Tournaments) -->
            <section class="space-y-3">
              <div class="flex items-center justify-between px-1">
                <h2 class="text-base sm:text-lg font-extrabold text-white">Các giải đấu nổi bật</h2>
                <button onclick="navigateMain('tournaments')" class="text-xs font-bold text-gold-400">Xem tất cả →</button>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3">
                ${TOURNAMENTS.slice(0, 6).map(t => renderTournamentCard(t)).join('')}
              </div>
            </section>

            <!-- QUICK STANDINGS DIRECTORY (Exact List from Sample Homepage) -->
            <section class="rounded-2xl bg-navy-850/95 border border-white/10 p-4 sm:p-5 space-y-3">
              <div>
                <h2 class="text-base sm:text-lg font-extrabold text-white">Bảng xếp hạng</h2>
                <p class="text-xs text-slate-400 mt-0.5">Chọn giải đấu để xem bảng xếp hạng chính thức.</p>
              </div>
              <div class="divide-y divide-white/10 rounded-xl bg-navy-900/75 border border-white/10 overflow-hidden">
                ${TOURNAMENTS.map(t => `
                  <button
                    onclick="selectTournament(${t.id}, 'ranking')"
                    class="w-full px-3.5 py-3 flex items-center justify-between gap-3 text-left hover:bg-white/5 transition"
                  >
                    <span class="text-xs sm:text-sm font-bold text-slate-100 leading-snug">${t.name}</span>
                    <span class="text-gold-400 font-black shrink-0">→</span>
                  </button>
                `).join('')}
              </div>
            </section>

            <!-- SERVICES OF 4S MEDIA (Exact 6 Services from Sample Site) -->
            <section class="rounded-2xl bg-navy-850/95 border border-white/10 p-4 sm:p-6 space-y-4">
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                <div>
                  <h2 class="text-base sm:text-lg font-extrabold text-white">Dịch vụ của CÔNG TY TNHH 4S MEDIA</h2>
                  <p class="text-xs text-slate-400 mt-0.5">Giải pháp tổ chức &amp; truyền thông thể thao trọn gói tại Đà Nẵng</p>
                </div>
                <button onclick="navigateMain('media')" class="self-start sm:self-auto px-4 py-2 rounded-xl bg-gold-500 text-navy-950 font-extrabold text-xs">
                  Liên hệ hợp tác →
                </button>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3">
                ${SERVICES.map((srv, idx) => `
                  <div class="p-4 rounded-xl bg-navy-900/80 border border-white/10 hover:border-gold-500/35 transition">
                    <span class="inline-flex items-center justify-center w-8 h-8 rounded-lg bg-gold-500/15 text-gold-400 font-black text-xs mb-2.5">0${idx + 1}</span>
                    <h3 class="text-sm font-extrabold text-white">${srv.title}</h3>
                    <p class="mt-1.5 text-xs text-slate-400 leading-relaxed">${srv.desc}</p>
                  </div>
                `).join('')}
              </div>
            </section>

            ${renderSiteFooter()}
          </div>
        </div>
      `;
    }

    /* =====================================================================
       16. TOURNAMENTS DIRECTORY VIEW (Giải đấu)
    ====================================================================== */
    function renderTournamentsView() {
      const filtered = TOURNAMENTS.filter(t => {
        if (state.tournamentFilter === 'active') return t.homeStatus === 'Đang thi đấu';
        if (state.tournamentFilter === 'finished') return t.homeStatus === 'Đã kết thúc';
        return true;
      });

      return `
        <div class="max-w-6xl mx-auto px-3 sm:px-6 py-5 space-y-4 animate-fade-up">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div>
              <h1 class="text-xl sm:text-2xl font-black text-white">Hệ thống Giải đấu 4S MEDIA</h1>
              <p class="text-xs sm:text-sm text-slate-400 mt-0.5">Tổng hợp ${TOURNAMENTS.length} giải đấu bóng đá phong trào tại Đà Nẵng &amp; khu vực</p>
            </div>
            <div class="flex items-center gap-2">
              ${[
                { key: 'all', label: `Tất cả (${TOURNAMENTS.length})` },
                { key: 'active', label: 'Đang thi đấu' },
                { key: 'finished', label: 'Đã kết thúc' }
              ].map(f => `
                <button
                  onclick="setTournamentListFilter('${f.key}')"
                  class="px-3.5 py-2 rounded-xl text-xs font-bold border transition ${
                    state.tournamentFilter === f.key
                      ? 'bg-gold-500 border-gold-400 text-navy-950'
                      : 'bg-navy-850 border-white/10 text-slate-300 hover:bg-navy-800'
                  }"
                >
                  ${f.label}
                </button>
              `).join('')}
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3.5">
            ${filtered.map(t => renderTournamentCard(t)).join('')}
          </div>

          ${renderSiteFooter()}
        </div>
      `;
    }

    function renderTournamentCard(t) {
      const isLive = t.homeStatus === 'Đang thi đấu';
      return `
        <article
          onclick="selectTournament(${t.id}, 'schedule')"
          class="cursor-pointer rounded-2xl bg-navy-850/95 border border-white/10 hover:border-gold-500/45 p-4 flex flex-col justify-between gap-3 transition active:scale-[0.99] shadow-lg"
        >
          <div class="space-y-2">
            <div class="flex items-center justify-between gap-2">
              <span class="px-2.5 py-1 rounded-full text-[10px] font-extrabold ${
                isLive ? 'bg-gold-500 text-navy-950' : 'bg-slate-700/80 text-slate-200'
              }">
                ${t.homeStatus}
              </span>
              <span class="text-[11px] font-semibold text-slate-400">${t.location}</span>
            </div>
            <h3 class="text-sm font-extrabold text-white leading-snug line-clamp-3">
              ${t.name}
            </h3>
          </div>

          <div class="pt-2.5 border-t border-white/10 flex items-center justify-between text-[11px]">
            <span class="text-slate-300 font-medium">${t.dateRange}</span>
            <span class="text-gold-400 font-bold">Chi tiết →</span>
          </div>
        </article>
      `;
    }

    /* =====================================================================
       17. MEDIA & SERVICES VIEW (Truyền thông — CÔNG TY TNHH 4S MEDIA)
    ====================================================================== */
    function renderMediaView() {
      const videos = [
        { title: 'TRỰC TIẾP: CEO FRIENDS FC vs SAO VÀNG FC · Vòng 1 Bảng A', meta: 'S7 CEO Doanh Nghiệp Đà Nẵng 2026', url: 'https://www.youtube.com/watch?v=4eZX0Mo6OG8' },
        { title: 'TRỰC TIẾP: VĨNH KIẾN HOUSE vs HỘI DN P. AN KHÊ · Bảng B', meta: 'S7 CEO Doanh Nghiệp Đà Nẵng 2026', url: 'https://www.youtube.com/watch?v=akpzJ4OLSfE' },
        { title: 'TRỰC TIẾP: CEO B&C FRIENDS UNT vs VĨNH KIẾN HOUSE', meta: 'S7 CEO Doanh Nghiệp Đà Nẵng 2026', url: 'https://www.youtube.com/watch?v=akSbnj1qaOw' },
        { title: 'TRỰC TIẾP VÒNG 2: AFC ĐÀ NẴNG vs MUSVN ĐÀ NẴNG · DFL S11', meta: 'Đà Nẵng Fan League Mùa XI 2026', url: 'https://www.youtube.com/watch?v=wNvBizLqj6M' },
        { title: 'HỌP KỸ THUẬT & BỐC THĂM CHIA BẢNG CHAMPIONS CUP 2026', meta: 'Sự kiện truyền thông 4S MEDIA', url: 'https://www.youtube.com/watch?v=nzgPiskgkmE' }
      ];

      return `
        <div class="max-w-6xl mx-auto px-3 sm:px-6 py-5 space-y-5 animate-fade-up">
          <!-- Brand Media Banner -->
          <section class="rounded-2xl stadium-hero border border-gold-500/30 p-5 sm:p-7 flex flex-col md:flex-row md:items-center justify-between gap-5">
            <div class="flex items-start gap-3.5">
              <div class="w-16 h-16 shrink-0 rounded-2xl bg-white p-1 border-2 border-gold-500/70 shadow-lg flex items-center justify-center overflow-hidden">
                <img
                  src="https://lh3.googleusercontent.com/d/1hpKdHFPnvolgG5-X7Hzgy6gLm3icFEN-=w400"
                  alt="Logo CÔNG TY TNHH 4S MEDIA"
                  class="w-full h-full object-contain rounded-xl"
                  data-fallback-step="0"
                  onerror="handleBrandLogoError(this)"
                />
                <div class="logo-svg-fallback hidden w-full h-full rounded-xl bg-navy-900 flex-col items-center justify-center">
                  <span class="text-base font-black text-gold-500">4S</span>
                </div>
              </div>
              <div>
                <span class="text-[11px] font-extrabold uppercase tracking-wider text-gold-400">Truyền thông &amp; Sự kiện thể thao</span>
                <h1 class="text-xl sm:text-2xl font-black text-white mt-0.5">${BRAND.companyName}</h1>
                <p class="text-xs sm:text-sm text-slate-200 mt-1 max-w-xl">
                  Đơn vị chuyên Livestream bóng đá, chụp hình thể thao, quay dựng highlight, bình luận viên và vận hành giải đấu chuyên nghiệp tại Đà Nẵng.
                </p>
              </div>
            </div>

            <a
              href="${BRAND.fanpageUrl}"
              target="_blank"
              rel="noopener noreferrer"
              class="shrink-0 inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-blue-600 hover:bg-blue-500 text-white font-extrabold text-xs sm:text-sm shadow-lg transition active:scale-95"
            >
              <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
              Theo dõi Fanpage 4S MEDIA
            </a>
          </section>

          <!-- Livestream & Highlight Videos -->
          <section class="rounded-2xl bg-navy-850/95 border border-white/10 p-4 sm:p-5 space-y-3.5">
            <h2 class="text-base sm:text-lg font-extrabold text-white flex items-center gap-2">
              <span class="w-2.5 h-2.5 rounded-full bg-red-500 animate-pulse"></span>
              Livestream &amp; Video nổi bật
            </h2>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3">
              ${videos.map(v => `
                <a
                  href="${v.url}"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="group rounded-xl bg-navy-900/80 border border-white/10 hover:border-red-500/50 p-3.5 flex flex-col justify-between gap-3 transition"
                >
                  <div class="h-28 rounded-lg bg-gradient-to-br from-navy-800 via-navy-900 to-red-950/60 border border-white/10 flex items-center justify-center relative overflow-hidden">
                    <div class="w-12 h-12 rounded-full bg-red-600/90 group-hover:scale-110 transition flex items-center justify-center shadow-lg">
                      <svg class="w-6 h-6 text-white fill-current ml-0.5" viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
                    </div>
                    <span class="absolute top-2 left-2 px-2 py-0.5 rounded bg-red-600 text-[10px] font-extrabold text-white">YOUTUBE</span>
                  </div>
                  <div>
                    <p class="text-xs sm:text-sm font-bold text-white leading-snug group-hover:text-gold-400 transition">${v.title}</p>
                    <p class="text-[11px] text-slate-400 mt-1">${v.meta}</p>
                  </div>
                </a>
              `).join('')}
            </div>
          </section>

          <!-- 6 Core Services -->
          <section class="rounded-2xl bg-navy-850/95 border border-white/10 p-4 sm:p-5 space-y-3.5">
            <h2 class="text-base sm:text-lg font-extrabold text-white">Gói dịch vụ truyền thông 4S MEDIA</h2>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3">
              ${SERVICES.map((s, i) => `
                <div class="p-4 rounded-xl bg-navy-900/80 border border-white/10">
                  <span class="inline-block px-2.5 py-1 rounded-lg bg-gold-500/15 text-gold-400 text-xs font-black mb-2">Dịch vụ 0${i + 1}</span>
                  <h3 class="text-sm font-extrabold text-white">${s.title}</h3>
                  <p class="mt-1.5 text-xs text-slate-400 leading-relaxed">${s.desc}</p>
                </div>
              `).join('')}
            </div>
          </section>

          <!-- Quick Cooperation Form -->
          <section class="rounded-2xl bg-navy-850/95 border border-white/10 p-4 sm:p-6 space-y-4">
            <div>
              <h2 class="text-base sm:text-lg font-extrabold text-white">Đăng ký hợp tác &amp; Đặt lịch Livestream</h2>
              <p class="text-xs text-slate-400 mt-0.5">Để lại thông tin, đội ngũ CÔNG TY TNHH 4S MEDIA sẽ liên hệ tư vấn báo giá ngay.</p>
            </div>
            <form onsubmit="submitContactForm(event)" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <input required id="contact-name" type="text" placeholder="Họ tên / Tên đơn vị / CLB" class="w-full px-3.5 py-2.5 rounded-xl bg-navy-900 border border-white/15 text-sm text-white placeholder-slate-400 focus:outline-none focus:border-gold-500" />
              <input required id="contact-phone" type="tel" placeholder="Số điện thoại / Zalo" class="w-full px-3.5 py-2.5 rounded-xl bg-navy-900 border border-white/15 text-sm text-white placeholder-slate-400 focus:outline-none focus:border-gold-500" />
              <select id="contact-service" class="w-full px-3.5 py-2.5 rounded-xl bg-navy-900 border border-white/15 text-sm text-white focus:outline-none focus:border-gold-500 sm:col-span-2">
                ${SERVICES.map(s => `<option value="${s.title}">${s.title}</option>`).join('')}
                <option value="Trọn gói tổ chức & truyền thông giải đấu">Trọn gói tổ chức &amp; truyền thông giải đấu</option>
              </select>
              <textarea id="contact-note" rows="3" placeholder="Thời gian dự kiến, sân thi đấu hoặc yêu cầu chi tiết..." class="w-full px-3.5 py-2.5 rounded-xl bg-navy-900 border border-white/15 text-sm text-white placeholder-slate-400 focus:outline-none focus:border-gold-500 sm:col-span-2"></textarea>
              <button type="submit" class="sm:col-span-2 py-3 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-950 font-extrabold text-sm shadow-lg transition active:scale-[0.99]">
                Gửi yêu cầu hợp tác tới 4S MEDIA
              </button>
            </form>
          </section>

          ${renderSiteFooter()}
        </div>
      `;
    }

    /* =====================================================================
       18. SHARED FOOTER
    ====================================================================== */
    function renderSiteFooter() {
      return `
        <footer class="mt-6 pt-5 pb-3 border-t border-white/10 text-center space-y-2.5">
          <div class="flex items-center justify-center gap-2">
            <span class="text-sm font-black text-white">CÔNG TY TNHH <span class="text-gold-500">4S MEDIA</span></span>
          </div>
          <p class="text-xs text-slate-400">© 2026 CÔNG TY TNHH 4S MEDIA · Đà Nẵng · Việt Nam</p>
          <div class="flex flex-wrap items-center justify-center gap-x-4 gap-y-1.5 text-xs font-semibold text-slate-300">
            <button onclick="navigateMain('home')" class="hover:text-gold-400">Trang chủ</button>
            <button onclick="navigateMain('tournaments')" class="hover:text-gold-400">Giải đấu</button>
            <button onclick="openCurrentTournamentTab('schedule')" class="hover:text-gold-400">Lịch thi đấu</button>
            <button onclick="openCurrentTournamentTab('ranking')" class="hover:text-gold-400">BXH</button>
            <button onclick="navigateMain('media')" class="hover:text-gold-400">Truyền thông</button>
            <a href="${BRAND.fanpageUrl}" target="_blank" rel="noopener noreferrer" class="text-blue-400 hover:text-blue-300">Fanpage Facebook</a>
          </div>
        </footer>
      `;
    }

    /* =====================================================================
       19. INTERACTIVE MODALS (Match Details, Team Roster, Search, Drawer)
    ====================================================================== */
    function openMatchDetail(tournamentId, matchId) {
      const t = TOURNAMENTS.find(x => String(x.id) === String(tournamentId));
      if (!t) return;
      const m = t.matches.find(x => x.id === matchId);
      if (!m) return;

      const home = m.homeId ? getTeamById(t, m.homeId) : null;
      const away = m.awayId ? getTeamById(t, m.awayId) : null;
      const homeName = home ? home.name : (m.homePlaceholder || 'Chờ xác định');
      const awayName = away ? away.name : (m.awayPlaceholder || 'Chờ xác định');
      const isFinished = m.status === 'finished';

      const body = document.getElementById('detail-modal-body');
      body.innerHTML = `
        <div class="p-4 sm:p-5 space-y-4">
          <div class="flex items-center justify-between border-b border-white/10 pb-3">
            <div>
              <p class="text-[11px] font-extrabold text-gold-400 uppercase">${m.round} · Bảng ${m.group}</p>
              <p class="text-xs text-slate-400">${m.time} · ${m.date} · ${m.field}</p>
            </div>
            <button onclick="closeDetailModal()" class="w-8 h-8 rounded-xl bg-navy-800 border border-white/10 flex items-center justify-center text-slate-300 hover:text-white">✕</button>
          </div>

          <!-- Scoreboard -->
          <div class="rounded-2xl bg-navy-850 border border-white/10 p-4">
            <div class="grid grid-cols-[1fr_auto_1fr] items-center gap-3 text-center">
              <div class="flex flex-col items-center">
                ${home ? getTeamCrestSVG(home.short, home.color, home.accent, 'w-14 h-14') : getTeamCrestSVG('?', '#334155', '#0f172a', 'w-14 h-14')}
                <p class="mt-2 text-xs sm:text-sm font-extrabold text-white">${homeName}</p>
              </div>
              <div>
                <p class="text-2xl sm:text-3xl font-black text-gold-500">${isFinished ? `${m.homeScore} – ${m.awayScore}` : 'VS'}</p>
                <span class="inline-block mt-1 px-2.5 py-0.5 rounded-full text-[10px] font-bold ${isFinished ? 'bg-slate-300 text-navy-950' : 'bg-gold-500/20 text-gold-400'}">
                  ${isFinished ? 'Đã kết thúc' : 'Sắp diễn ra'}
                </span>
              </div>
              <div class="flex flex-col items-center">
                ${away ? getTeamCrestSVG(away.short, away.color, away.accent, 'w-14 h-14') : getTeamCrestSVG('?', '#334155', '#0f172a', 'w-14 h-14')}
                <p class="mt-2 text-xs sm:text-sm font-extrabold text-white">${awayName}</p>
              </div>
            </div>
          </div>

          <!-- Match Events Timeline -->
          <div class="space-y-2">
            <h3 class="text-xs font-extrabold uppercase tracking-wider text-slate-300">Diễn biến trận đấu</h3>
            ${m.events && m.events.length > 0 ? `
              <div class="space-y-1.5">
                ${m.events.map(ev => `
                  <div class="flex items-center justify-between px-3 py-2 rounded-xl bg-navy-800/75 border border-white/10 text-xs">
                    <div class="flex items-center gap-2">
                      <span class="font-black text-gold-400 w-8">${ev.minute}</span>
                      <span>${ev.type === 'goal' ? '⚽' : '🟨'}</span>
                      <span class="font-bold text-white">${ev.player}</span>
                    </div>
                    <span class="text-[11px] font-semibold text-slate-400">${ev.team === 'home' ? homeName : awayName}</span>
                  </div>
                `).join('')}
              </div>
            ` : `
              <p class="text-xs text-slate-400 p-3 rounded-xl bg-navy-800/50 border border-white/10">
                ${isFinished ? 'Trận đấu đã khép lại. Xem lại đầy đủ diễn biến trên kênh Livestream.' : 'Trận đấu chưa diễn ra. Hệ thống 4S MEDIA sẽ cập nhật trực tiếp diễn biến & tỷ số ngay khi bóng lăn.'}
              </p>
            `}
          </div>

          <div class="flex flex-col sm:flex-row gap-2 pt-1">
            <a href="${m.youtube}" target="_blank" rel="noopener noreferrer" class="flex-1 py-2.5 px-4 rounded-xl bg-red-700 hover:bg-red-600 text-white text-xs sm:text-sm font-extrabold text-center transition">
              ▶ Xem Livestream trên YouTube
            </a>
            <a href="${BRAND.fanpageUrl}" target="_blank" rel="noopener noreferrer" class="flex-1 py-2.5 px-4 rounded-xl bg-navy-800 hover:bg-navy-700 border border-white/15 text-slate-100 text-xs sm:text-sm font-bold text-center transition">
              Fanpage 4S MEDIA
            </a>
          </div>
        </div>
      `;
      document.getElementById('detail-modal').classList.remove('hidden');
    }

    function openTeamDetail(tournamentId, teamId) {
      const t = TOURNAMENTS.find(x => x.id === tournamentId);
      if (!t) return;
      const team = getTeamById(t, teamId);
      if (!team) return;

      const body = document.getElementById('detail-modal-body');
      body.innerHTML = `
        <div class="p-4 sm:p-5 space-y-4">
          <div class="flex items-center justify-between border-b border-white/10 pb-3">
            <div class="flex items-center gap-3">
              ${getTeamCrestSVG(team.short, team.color, team.accent, 'w-12 h-12')}
              <div>
                <h3 class="text-base font-black text-white">${team.name}</h3>
                <p class="text-xs text-gold-400 font-semibold">${team.group === 'League' ? 'Bảng League' : 'Bảng ' + team.group} · ${team.pts} điểm</p>
              </div>
            </div>
            <button onclick="closeDetailModal()" class="w-8 h-8 rounded-xl bg-navy-800 border border-white/10 flex items-center justify-center text-slate-300 hover:text-white">✕</button>
          </div>

          <div class="grid grid-cols-4 gap-2 text-center">
            <div class="p-2.5 rounded-xl bg-navy-800/80 border border-white/10"><p class="text-[10px] text-slate-400">Trận</p><p class="text-sm font-black text-white">${team.played}</p></div>
            <div class="p-2.5 rounded-xl bg-navy-800/80 border border-white/10"><p class="text-[10px] text-slate-400">Thắng</p><p class="text-sm font-black text-emerald-400">${team.win}</p></div>
            <div class="p-2.5 rounded-xl bg-navy-800/80 border border-white/10"><p class="text-[10px] text-slate-400">Bàn thắng</p><p class="text-sm font-black text-gold-400">${team.gf}</p></div>
            <div class="p-2.5 rounded-xl bg-navy-800/80 border border-white/10"><p class="text-[10px] text-slate-400">Hiệu số</p><p class="text-sm font-black text-white">${team.gf - team.ga >= 0 ? '+' + (team.gf - team.ga) : team.gf - team.ga}</p></div>
          </div>

          <div class="space-y-2">
            <div class="flex justify-between text-xs text-slate-300 px-1">
              <span>HLV / Lãnh đội: <strong class="text-white">${team.coach}</strong></span>
              <span>Đội trưởng: <strong class="text-gold-400">${team.captain}</strong></span>
            </div>
            <h4 class="text-xs font-extrabold uppercase tracking-wider text-slate-400 pt-1">Danh sách cầu thủ tiêu biểu</h4>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
              ${team.players.map(p => `
                <div class="px-3 py-2 rounded-xl bg-navy-800/70 border border-white/10 text-xs font-bold text-slate-100">
                  ⚽ ${p}
                </div>
              `).join('')}
            </div>
          </div>
        </div>
      `;
      document.getElementById('detail-modal').classList.remove('hidden');
    }

    function closeDetailModal() {
      document.getElementById('detail-modal').classList.add('hidden');
    }

    function openDrawer() {
      document.getElementById('menu-drawer').classList.remove('hidden');
    }

    function closeDrawer() {
      document.getElementById('menu-drawer').classList.add('hidden');
    }

    function openSearchModal() {
      document.getElementById('search-modal').classList.remove('hidden');
      const input = document.getElementById('search-input');
      input.value = '';
      renderSearchResults('');
      setTimeout(() => input.focus(), 50);
    }

    function closeSearchModal() {
      document.getElementById('search-modal').classList.add('hidden');
    }

    function renderSearchResults(query) {
      const q = (query || '').trim().toLowerCase();
      const box = document.getElementById('search-results');

      const matchedTournaments = TOURNAMENTS.filter(t => !q || t.name.toLowerCase().includes(q) || t.location.toLowerCase().includes(q));
      const matchedTeams = [];
      TOURNAMENTS.slice(0, 2).forEach(t => {
        t.teams.forEach(team => {
          if (!q || team.name.toLowerCase().includes(q)) {
            matchedTeams.push({ tournament: t, team });
          }
        });
      });

      let html = '';
      if (matchedTournaments.length > 0) {
        html += `<p class="text-[11px] font-extrabold uppercase tracking-wider text-gold-400 px-1">Giải đấu (${matchedTournaments.length})</p>`;
        html += matchedTournaments.slice(0, 5).map(t => `
          <button onclick="selectTournament(${t.id}, 'schedule'); closeSearchModal();" class="w-full text-left p-2.5 rounded-xl bg-navy-800/75 hover:bg-navy-700 border border-white/10 transition">
            <p class="text-xs font-bold text-white leading-snug">${t.name}</p>
            <p class="text-[10px] text-slate-400 mt-0.5">${t.dateRange} · ${t.location}</p>
          </button>
        `).join('');
      }

      if (matchedTeams.length > 0) {
        html += `<p class="text-[11px] font-extrabold uppercase tracking-wider text-gold-400 px-1 pt-2">Đội bóng (${matchedTeams.length})</p>`;
        html += matchedTeams.slice(0, 6).map(item => `
          <button onclick="selectTournament(${item.tournament.id}, 'teams'); closeSearchModal(); openTeamDetail(${item.tournament.id}, '${item.team.id}');" class="w-full text-left p-2.5 rounded-xl bg-navy-800/60 hover:bg-navy-700 border border-white/10 flex items-center gap-2.5 transition">
            ${getTeamCrestSVG(item.team.short, item.team.color, item.team.accent, 'w-8 h-8')}
            <div>
              <p class="text-xs font-bold text-white">${item.team.name}</p>
              <p class="text-[10px] text-slate-400">${item.tournament.shortName}</p>
            </div>
          </button>
        `).join('');
      }

      if (!html) {
        html = `<p class="text-xs text-slate-400 text-center py-6">Không tìm thấy kết quả phù hợp cho "${query}".</p>`;
      }
      box.innerHTML = html;
    }

    function submitContactForm(e) {
      e.preventDefault();
      const name = document.getElementById('contact-name').value.trim();
      e.target.reset();
      showToast(`Cảm ơn ${name}! CÔNG TY TNHH 4S MEDIA đã tiếp nhận yêu cầu.`);
    }

    function showToast(msg) {
      const toast = document.getElementById('toast-box');
      toast.textContent = msg;
      toast.classList.remove('hidden');
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
      }, 3200);
    }

    /* =====================================================================
       20. MAIN RENDER LOOP & INITIALIZATION
    ====================================================================== */
    function renderApp() {
      const root = document.getElementById('app-root');
      try {
        if (state.mainView === 'home') {
          root.innerHTML = renderHomeView();
        } else if (state.mainView === 'tournaments') {
          root.innerHTML = renderTournamentsView();
        } else if (state.mainView === 'media') {
          root.innerHTML = renderMediaView();
        } else {
          root.innerHTML = renderTournamentView();
        }
        syncNavActiveState();
      } catch (err) {
        console.error('Render error:', err);
        root.innerHTML = `<div class="p-6 text-center text-sm text-rose-400">Đã xảy ra lỗi hiển thị. Vui lòng tải lại trang.</div>`;
      }
    }

    // Close modals on Escape key
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        closeDetailModal();
        closeSearchModal();
        closeDrawer();
      }
    });

    // Boot application directly into Tournament #17 Schedule view (Exact match to screenshot)
    window.addEventListener('DOMContentLoaded', () => {
      renderApp();
    });
  </script>
</body>
</html>
