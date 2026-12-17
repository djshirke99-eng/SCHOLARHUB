<!DOCTYPE html>
<html lang="mr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SCHOLAR HUB - प्राथमिक सराव परीक्षा (इयत्ता 1 ली ते 4 थी)</title>
  <!-- Google Fonts: Noto Sans Devanagari for crisp Marathi typography (with offline system fallback) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Devanagari:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Noto Sans Devanagari"', 'system-ui', '-apple-system', 'sans-serif'],
          },
        },
      },
    };
  </script>
  <style>
    body {
      font-family: 'Noto Sans Devanagari', system-ui, -apple-system, sans-serif;
      overflow-x: hidden;
    }

    /* Cosmic Royal Blue & Gold Theme */
    .scholar-cosmic-bg {
      background-color: #060b24;
      background-image:
        radial-gradient(circle at 50% 10%, rgba(37, 99, 235, 0.45) 0%, rgba(30, 27, 75, 0.25) 40%, transparent 72%),
        radial-gradient(circle at 12% 28%, rgba(126, 34, 206, 0.36) 0%, transparent 48%),
        radial-gradient(circle at 88% 24%, rgba(14, 165, 233, 0.32) 0%, transparent 48%),
        radial-gradient(circle at 50% 95%, rgba(88, 28, 135, 0.42) 0%, transparent 55%),
        linear-gradient(180deg, #050a22 0%, #0d1b52 46%, #18134c 100%);
    }

    .scholar-starfield {
      background-image:
        radial-gradient(1.5px 1.5px at 14% 12%, rgba(255, 255, 255, 0.85) 50%, transparent 100%),
        radial-gradient(2px 2px at 84% 15%, rgba(253, 224, 71, 0.9) 50%, transparent 100%),
        radial-gradient(1.5px 1.5px at 26% 36%, rgba(125, 211, 252, 0.85) 50%, transparent 100%),
        radial-gradient(2px 2px at 74% 38%, rgba(255, 255, 255, 0.85) 50%, transparent 100%),
        radial-gradient(1.5px 1.5px at 10% 70%, rgba(253, 224, 71, 0.7) 50%, transparent 100%),
        radial-gradient(1.5px 1.5px at 90% 68%, rgba(192, 132, 252, 0.85) 50%, transparent 100%),
        radial-gradient(1.5px 1.5px at 48% 6%, rgba(255, 255, 255, 0.8) 50%, transparent 100%);
    }

    .logo-aura-glow {
      filter: drop-shadow(0 0 18px rgba(56, 189, 248, 0.48)) drop-shadow(0 8px 20px rgba(0, 0, 0, 0.65));
    }

    @media print {
      .no-print {
        display: none !important;
      }
      body {
        background: #ffffff !important;
      }
      .print-break-avoid {
        break-inside: avoid;
      }
    }
  </style>
</head>
<body class="bg-slate-950 text-slate-800 min-h-screen antialiased selection:bg-amber-200 selection:text-slate-950">

  <!-- Global Notification Toast (replaces alert/confirm) -->
  <div id="toast-banner" class="hidden fixed top-4 left-1/2 -translate-x-1/2 z-[100] max-w-md w-[92%] bg-slate-900 text-white border-2 border-amber-400 px-4 py-3 rounded-2xl shadow-2xl flex items-center justify-between gap-3 text-xs sm:text-sm font-bold">
    <span id="toast-message">सूचना</span>
    <button id="toast-close-btn" type="button" class="text-amber-300 hover:text-white font-black px-2 cursor-pointer" aria-label="बंद करा">✕</button>
  </div>

  <!-- ===================== PAGE 1: LOGIN SCREEN (SCHOLAR HUB) ===================== -->
  <div id="start-screen" class="min-h-screen scholar-cosmic-bg scholar-starfield flex flex-col items-center justify-between px-4 py-6 sm:py-8 relative overflow-hidden">
    <div class="pointer-events-none absolute top-4 left-1/2 -translate-x-1/2 w-80 h-80 sm:w-96 sm:h-96 rounded-full bg-gradient-to-tr from-blue-500/20 via-purple-500/20 to-amber-400/15 blur-3xl"></div>

    <!-- Brand Logo & Slogan -->
    <div class="relative z-10 w-full max-w-md text-center flex flex-col items-center pt-1">
      <div id="logo-slot-start" class="logo-aura-glow mb-2"></div>
      <h1 class="text-3xl sm:text-4xl font-black tracking-wider text-transparent bg-clip-text bg-gradient-to-r from-amber-200 via-yellow-300 to-amber-400 drop-shadow">
        SCHOLAR HUB
      </h1>
      <p class="mt-1.5 text-sm sm:text-base font-extrabold text-amber-200 tracking-wide bg-blue-950/75 px-4 py-1.5 rounded-full border border-amber-400/45 shadow-md">
        “आजचा सराव उद्याचे उत्तुंग यश!”
      </p>
    </div>

    <!-- Main Login Card -->
    <div class="relative z-10 w-full max-w-md my-5 bg-white/95 backdrop-blur-md rounded-3xl shadow-2xl shadow-black/60 border-2 border-amber-400/60 overflow-hidden">
      <!-- Role Switch Tabs -->
      <div class="grid grid-cols-2 bg-slate-100 p-1.5 border-b border-slate-200">
        <button id="firstpage-tab-student" type="button" class="py-3 px-3 rounded-2xl font-extrabold text-xs sm:text-sm bg-gradient-to-r from-blue-900 to-indigo-900 text-amber-300 shadow-md border border-amber-400/40 transition flex items-center justify-center gap-1.5 cursor-pointer">
          <span>👤</span><span>विद्यार्थी लॉगिन</span>
        </button>
        <button id="firstpage-tab-admin" type="button" class="py-3 px-3 rounded-2xl font-extrabold text-xs sm:text-sm text-slate-700 hover:text-slate-950 transition flex items-center justify-center gap-1.5 cursor-pointer">
          <span>🔐</span><span>एडमिन लॉगिन</span>
        </button>
      </div>

      <!-- Student Login Panel -->
      <div id="firstpage-student-panel" class="p-6 sm:p-7 space-y-5">
        <div class="text-center space-y-1">
          <h2 class="text-lg sm:text-xl font-extrabold text-slate-900">विद्यार्थी लॉगिन</h2>
          <p class="text-xs text-slate-500">परीक्षा सुरू करण्यासाठी एडमिनने दिलेला आयडी व पासवर्ड प्रविष्ट करा</p>
        </div>

        <div class="space-y-4">
          <div>
            <label for="login-student-id" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">विद्यार्थी आयडी (Student ID)</label>
            <input id="login-student-id" type="text" autocomplete="off" placeholder="तुमचा विद्यार्थी आयडी टाका" class="w-full px-4 py-3.5 rounded-2xl border border-slate-300 bg-slate-50 text-slate-900 font-semibold placeholder-slate-400 focus:bg-white focus:outline-none focus:ring-2 focus:ring-blue-700 focus:border-blue-700 transition" />
          </div>

          <div>
            <label for="login-student-password" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">पासवर्ड (Password)</label>
            <div class="relative">
              <input id="login-student-password" type="password" placeholder="तुमचा पासवर्ड टाका" class="w-full px-4 py-3.5 pr-12 rounded-2xl border border-slate-300 bg-slate-50 text-slate-900 font-semibold placeholder-slate-400 focus:bg-white focus:outline-none focus:ring-2 focus:ring-blue-700 focus:border-blue-700 transition" />
              <button id="toggle-student-pw-btn" type="button" class="absolute right-3.5 top-1/2 -translate-y-1/2 text-slate-500 hover:text-slate-800 text-sm font-bold px-1.5 py-1 cursor-pointer" title="पासवर्ड पहा / लपवा">👁️</button>
            </div>
          </div>

          <div id="login-error-box" class="hidden p-3.5 rounded-2xl bg-rose-50 border border-rose-200 text-rose-700 text-xs sm:text-sm font-bold leading-relaxed"></div>

          <button id="student-login-btn" type="button" class="w-full py-4 px-6 rounded-2xl bg-gradient-to-r from-blue-900 via-indigo-900 to-blue-800 hover:from-blue-800 hover:to-indigo-800 active:scale-[0.99] text-amber-300 font-extrabold text-base sm:text-lg border border-amber-400/50 shadow-lg shadow-blue-950/30 transition flex items-center justify-center gap-2 cursor-pointer">
            <span>लॉगिन करा</span>
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
              <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6" />
            </svg>
          </button>
        </div>

        <div class="pt-2 border-t border-slate-100 text-center space-y-1">
          <p class="text-[11px] sm:text-xs text-slate-500">* लॉगिन आयडी फक्त एकाच डिव्हाइसवर व 1 वर्षापर्यंत वैध राहील.</p>
          <p class="text-[11px] text-indigo-700 font-bold">नमुना चाचणी खाते — ID: <span class="underline">student1</span> | Password: <span class="underline">1234</span></p>
        </div>
      </div>

      <!-- Admin Login Panel -->
      <div id="firstpage-admin-panel" class="hidden p-6 sm:p-7 space-y-5">
        <div class="text-center space-y-1">
          <h2 class="text-lg sm:text-xl font-extrabold text-slate-900">एडमिन लॉगिन</h2>
          <p class="text-xs text-slate-500">विद्यार्थ्यांचे आयडी तयार करण्यासाठी व निकाल पाहण्यासाठी पासवर्ड आणि पिन टाका</p>
        </div>

        <div class="space-y-4">
          <div>
            <label for="admin-password-input" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">एडमिन पासवर्ड</label>
            <div class="relative">
              <input id="admin-password-input" type="password" placeholder="एडमिन पासवर्ड प्रविष्ट करा" class="w-full px-4 py-3.5 pr-12 rounded-2xl border border-slate-300 bg-slate-50 text-slate-900 font-semibold placeholder-slate-400 focus:bg-white focus:outline-none focus:ring-2 focus:ring-blue-700 transition" />
              <button id="toggle-admin-pw-btn" type="button" class="absolute right-3.5 top-1/2 -translate-y-1/2 text-slate-500 hover:text-slate-800 text-sm font-bold px-1.5 py-1 cursor-pointer" title="पासवर्ड पहा / लपवा">👁️</button>
            </div>
          </div>

          <div>
            <label for="admin-pin-input" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">4-अंकी सुरक्षा पिन (PIN)</label>
            <input id="admin-pin-input" type="password" inputmode="numeric" maxlength="4" placeholder="••••" class="w-full px-4 py-3.5 rounded-2xl border border-slate-300 bg-slate-50 text-slate-900 text-center tracking-[0.5em] font-extrabold text-lg placeholder-slate-400 focus:bg-white focus:outline-none focus:ring-2 focus:ring-blue-700 transition" />
          </div>

          <div id="admin-login-error" class="hidden p-3.5 rounded-2xl bg-rose-50 border border-rose-200 text-rose-700 text-xs sm:text-sm font-bold text-center"></div>

          <button id="admin-login-submit-btn" type="button" class="w-full py-4 px-6 rounded-2xl bg-gradient-to-r from-amber-500 via-yellow-400 to-amber-500 hover:from-amber-400 hover:to-yellow-300 active:scale-[0.99] text-slate-950 font-black text-base sm:text-lg shadow-lg shadow-amber-500/30 transition cursor-pointer">
            एडमिन पॅनेल उघडा
          </button>
        </div>
      </div>
    </div>

    <!-- Contact Card: Dilip Shirke -->
    <div class="relative z-10 w-full max-w-md bg-blue-950/85 backdrop-blur-md border border-amber-400/50 rounded-2xl px-4 py-3.5 text-white flex flex-wrap items-center justify-between gap-2 shadow-xl">
      <div class="flex items-center gap-2.5">
        <div class="w-10 h-10 rounded-xl bg-amber-400 text-slate-950 flex items-center justify-center font-black text-lg shrink-0 shadow">📞</div>
        <div>
          <div class="text-[11px] font-bold text-amber-300">दिलीप शिर्के (आयडी व पासवर्डसाठी)</div>
          <div class="text-base sm:text-lg font-black tracking-wide text-white">7038005151</div>
        </div>
      </div>
      <button id="copy-admin-phone-btn" type="button" class="px-4 py-2 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-extrabold text-xs transition cursor-pointer shadow">
        नंबर कॉपी करा
      </button>
    </div>
  </div>

  <!-- ===================== PAGE 2: STUDENT DASHBOARD ===================== -->
  <div id="dashboard-screen" class="hidden min-h-screen scholar-cosmic-bg scholar-starfield flex flex-col items-center justify-between px-4 py-5 sm:py-7 relative overflow-hidden">
    <div class="pointer-events-none absolute top-6 left-1/2 -translate-x-1/2 w-80 h-80 sm:w-96 sm:h-96 rounded-full bg-gradient-to-tr from-blue-500/20 via-purple-500/20 to-amber-400/15 blur-3xl"></div>

    <!-- Top Strip with Back Button -->
    <div class="relative z-10 w-full max-w-2xl flex flex-wrap items-center justify-between gap-2 bg-white/10 backdrop-blur-md border border-amber-300/30 rounded-2xl px-3.5 py-2.5 text-white">
      <button id="dashboard-back-btn" type="button" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-white/15 hover:bg-white/25 text-amber-200 font-extrabold text-xs sm:text-sm border border-amber-300/35 transition shrink-0 cursor-pointer">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
        </svg>
        <span>मागे जा</span>
      </button>

      <div class="flex items-center gap-2 min-w-0 flex-1 justify-center">
        <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 shrink-0"></span>
        <span id="dashboard-student-info" class="text-xs sm:text-sm font-bold text-amber-100 truncate">विद्यार्थी: नमुना विद्यार्थी</span>
      </div>

      <div class="flex items-center gap-1.5 shrink-0">
        <button id="open-student-topper-btn" type="button" class="px-3 py-1.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-black text-xs transition cursor-pointer">🏆 टॉपर यादी</button>
        <button id="dashboard-logout-btn" type="button" class="px-3 py-1.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-bold text-xs border border-white/15 transition cursor-pointer">लॉगआउट</button>
      </div>
    </div>

    <!-- Logo + Bold 'सुस्वागतम' -->
    <div class="relative z-10 w-full max-w-2xl text-center flex flex-col items-center my-3">
      <div id="logo-slot-dashboard" class="logo-aura-glow"></div>
      <h1 class="text-3xl sm:text-5xl font-black tracking-wide text-transparent bg-clip-text bg-gradient-to-r from-amber-200 via-yellow-300 to-amber-400 drop-shadow mt-1">
        सुस्वागतम
      </h1>
      <p class="mt-1 text-xs sm:text-sm font-bold text-sky-200">सराव चाचणीसाठी खालीलपैकी आपली इयत्ता व विषय निवडा</p>
    </div>

    <!-- Selection Card -->
    <div class="relative z-10 w-full max-w-2xl bg-white/95 backdrop-blur-md rounded-3xl shadow-2xl shadow-black/60 border-2 border-amber-400/60 p-5 sm:p-7 space-y-6 my-2">
      <!-- Class Tabs -->
      <div class="space-y-2.5">
        <h2 class="text-sm sm:text-base font-black text-blue-950 flex items-center gap-2">
          <span class="w-2.5 h-2.5 rounded-full bg-amber-500"></span>
          <span>इयत्ता निवडा (इयत्ता 1 ली ते 4 थी)</span>
        </h2>
        <div id="class-tabs-container" class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
          <button type="button" data-class="इयत्ता 1 ली" class="class-tab-btn py-3.5 px-3 rounded-2xl font-extrabold text-sm sm:text-base border-2 transition flex flex-col items-center justify-center gap-1 cursor-pointer">
            <span class="text-lg">🎒</span><span>इयत्ता 1 ली</span>
          </button>
          <button type="button" data-class="इयत्ता 2 री" class="class-tab-btn py-3.5 px-3 rounded-2xl font-extrabold text-sm sm:text-base border-2 transition flex flex-col items-center justify-center gap-1 cursor-pointer">
            <span class="text-lg">📘</span><span>इयत्ता 2 री</span>
          </button>
          <button type="button" data-class="इयत्ता 3 री" class="class-tab-btn py-3.5 px-3 rounded-2xl font-extrabold text-sm sm:text-base border-2 transition flex flex-col items-center justify-center gap-1 cursor-pointer">
            <span class="text-lg">📗</span><span>इयत्ता 3 री</span>
          </button>
          <button type="button" data-class="इयत्ता 4 थी" class="class-tab-btn py-3.5 px-3 rounded-2xl font-extrabold text-sm sm:text-base border-2 transition flex flex-col items-center justify-center gap-1 cursor-pointer">
            <span class="text-lg">🏆</span><span>इयत्ता 4 थी</span>
          </button>
        </div>
      </div>

      <!-- Subject Tabs -->
      <div class="space-y-2.5">
        <div class="flex flex-wrap items-center justify-between gap-1">
          <h2 class="text-sm sm:text-base font-black text-blue-950 flex items-center gap-2">
            <span class="w-2.5 h-2.5 rounded-full bg-indigo-600"></span>
            <span>विषय निवडा</span>
          </h2>
          <span class="text-[11px] font-bold text-indigo-700 bg-indigo-50 px-2.5 py-0.5 rounded-full border border-indigo-200">
            प्रत्येक टॅबमध्ये थेट विश्लेषण
          </span>
        </div>

        <div id="subject-tabs-container" class="grid grid-cols-2 sm:grid-cols-3 gap-2.5 sm:gap-3">
          <button type="button" data-subject="भाषा" class="subject-tab-btn"></button>
          <button type="button" data-subject="गणित" class="subject-tab-btn"></button>
          <button type="button" data-subject="परिसर अभ्यास" class="subject-tab-btn"></button>
          <button type="button" data-subject="इतिहास" class="subject-tab-btn"></button>
          <button type="button" data-subject="इंग्रजी" class="subject-tab-btn"></button>
        </div>

        <!-- Scholarship Tabs: Visible ONLY for इयत्ता 4 थी -->
        <div id="class4-scholarship-tabs" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 sm:gap-3 pt-1">
          <button type="button" data-subject="शिष्यवृत्ती पेपर एक" class="subject-tab-btn"></button>
          <button type="button" data-subject="शिष्यवृत्ती पेपर दोन" class="subject-tab-btn"></button>
        </div>
      </div>

      <!-- Summary & Next Button -->
      <div class="pt-2 border-t border-slate-200 space-y-3">
        <div class="bg-blue-50/80 border border-blue-200 rounded-2xl p-3.5 flex flex-wrap items-center justify-between gap-2 text-xs sm:text-sm">
          <div>
            <span class="text-slate-500 font-semibold">निवडलेली इयत्ता व विषय:</span>
            <span id="selected-combo-label" class="font-black text-blue-950 ml-1">इयत्ता 4 थी • भाषा</span>
          </div>
          <span id="selected-combo-stats-badge" class="px-2.5 py-1 rounded-lg bg-blue-900 text-amber-300 font-extrabold text-[11px] sm:text-xs tabular-nums">
            सोडवलेले: 0 | गुण: 0/0 | 0%
          </span>
        </div>

        <button id="dashboard-next-btn" type="button" class="w-full py-4 px-6 rounded-2xl bg-gradient-to-r from-blue-900 via-indigo-900 to-blue-800 hover:from-blue-800 hover:to-indigo-800 active:scale-[0.99] text-amber-300 font-black text-base sm:text-lg border border-amber-400/50 shadow-lg shadow-blue-950/30 transition flex items-center justify-center gap-2 cursor-pointer">
          <span>नेक्स्ट (Next)</span>
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
            <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6" />
          </svg>
        </button>
      </div>
    </div>

    <div class="h-2"></div>
  </div>

  <!-- ===================== PAGE 3: SUBJECT DETAIL PAGE (NO APP LOGO) ===================== -->
  <div id="subject-page-screen" class="hidden min-h-screen scholar-cosmic-bg scholar-starfield flex flex-col items-center justify-between px-4 py-6 sm:py-8 relative overflow-hidden">
    <div class="pointer-events-none absolute top-10 left-1/2 -translate-x-1/2 w-80 h-80 sm:w-96 sm:h-96 rounded-full bg-gradient-to-tr from-blue-500/20 via-purple-500/20 to-amber-400/15 blur-3xl"></div>

    <!-- Top Back Button Bar (No App Logo) -->
    <div class="relative z-10 w-full max-w-2xl flex items-center justify-between gap-3 bg-white/10 backdrop-blur-md border border-amber-300/30 rounded-2xl px-4 py-3 text-white">
      <button id="subject-page-back-btn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-white/15 hover:bg-white/25 text-amber-200 font-extrabold text-xs sm:text-sm border border-amber-300/40 transition cursor-pointer">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
        </svg>
        <span>मागे जा</span>
      </button>
      <span id="subject-page-class-badge" class="px-3.5 py-1.5 rounded-xl bg-amber-400 text-slate-950 font-black text-xs sm:text-sm shadow">इयत्ता 4 थी</span>
    </div>

    <!-- Subject Practice Card -->
    <div class="relative z-10 w-full max-w-2xl bg-white/95 backdrop-blur-md rounded-3xl shadow-2xl shadow-black/60 border-2 border-amber-400/60 overflow-hidden my-5">
      <div class="bg-gradient-to-r from-blue-950 via-indigo-900 to-blue-900 px-6 py-7 text-white text-center border-b-2 border-amber-400/50">
        <div id="subject-page-icon" class="w-16 h-16 mx-auto rounded-2xl bg-amber-400 text-slate-950 flex items-center justify-center text-3xl shadow-lg mb-3">🗣️</div>
        <p id="subject-page-subtitle" class="text-xs sm:text-sm font-bold text-amber-300 tracking-wider">इयत्ता 4 थी • सराव प्रश्नपत्रिका</p>
        <h1 id="subject-page-title" class="text-2xl sm:text-3xl font-black mt-1 tracking-wide text-white">भाषा</h1>
        <p id="subject-page-desc" class="mt-2 text-xs sm:text-sm text-sky-100 max-w-lg mx-auto leading-relaxed"></p>
      </div>

      <div class="p-6 sm:p-8 space-y-5">
        <!-- Three live summary cards (NO "एकूण" label on marks card title) -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <div class="bg-blue-50 border border-blue-200 rounded-2xl p-4 flex sm:flex-col items-center justify-between sm:justify-center text-left sm:text-center gap-2">
            <div>
              <div class="text-xs font-extrabold text-blue-950">सोडवलेले एकूण प्रश्न</div>
              <div id="subject-page-solved-sub" class="text-[11px] font-semibold text-slate-500 mt-0.5">उपलब्ध 40 प्रश्न</div>
            </div>
            <div id="subject-page-solved-count" class="text-2xl sm:text-3xl font-black text-blue-900 tabular-nums">0</div>
          </div>

          <div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-4 flex sm:flex-col items-center justify-between sm:justify-center text-left sm:text-center gap-2">
            <div>
              <div class="text-xs font-extrabold text-emerald-950">प्राप्त झालेले गुण</div>
              <div id="subject-page-marks-sub" class="text-[11px] font-semibold text-slate-500 mt-0.5">बरोबर: 0 • चूक: 0</div>
            </div>
            <div id="subject-page-obtained-marks" class="text-2xl sm:text-3xl font-black text-emerald-700 tabular-nums">0 / 40</div>
          </div>

          <div class="bg-amber-50 border border-amber-200 rounded-2xl p-4 flex flex-col justify-center gap-1.5 text-left sm:text-center">
            <div class="flex sm:flex-col items-center justify-between gap-2">
              <div class="text-xs font-extrabold text-amber-950">गुणांची टक्केवारी</div>
              <div id="subject-page-pct" class="text-2xl sm:text-3xl font-black text-amber-700 tabular-nums">0%</div>
            </div>
            <div class="w-full h-2 bg-amber-100 rounded-full overflow-hidden">
              <div id="subject-page-pct-bar" class="h-full bg-amber-500 rounded-full transition-all duration-300" style="width: 0%;"></div>
            </div>
            <div class="text-right sm:text-center">
              <span id="subject-page-pct-badge" class="inline-block px-2 py-0.5 rounded-full text-[10px] font-extrabold border bg-slate-100 text-slate-600 border-slate-200">
                अद्याप सोडवलेले नाही
              </span>
            </div>
          </div>
        </div>

        <!-- Dynamic Unit/Subject Analysis Panel -->
        <div id="subject-page-analysis-panel" class="bg-slate-50 rounded-2xl p-4 border border-slate-200 space-y-3"></div>

        <!-- Stacked Practice Question Paper Sets (For Scholarship Paper 1 & Paper 2) -->
        <div id="scholarship-sets-box" class="hidden bg-amber-50/80 rounded-2xl p-4 sm:p-5 border-2 border-amber-300 space-y-3.5">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 id="scholarship-sets-title" class="text-sm sm:text-base font-black text-blue-950 flex items-center gap-2">
              <span>📚</span><span>सराव प्रश्नपत्रिका संच निवडा</span>
            </h3>
            <span id="scholarship-sets-badge" class="px-2.5 py-0.5 rounded-lg bg-blue-900 text-amber-300 text-[11px] font-extrabold"></span>
          </div>
          <p class="text-[11px] sm:text-xs font-semibold text-slate-600">
            खालीलपैकी कोणत्याही एका सराव प्रश्नपत्रिका संचावर क्लिक करून थेट सराव चाचणी सुरू करा (पुढे नवीन संच येथे एका खाली एक जोडले जातील):
          </p>
          <div id="scholarship-sets-list" class="flex flex-col gap-3"></div>
        </div>

        <!-- Unit & Question Type Selector (ONLY individual units, NO "सर्व घटक एकत्रित") -->
        <div id="unit-config-box" class="hidden bg-indigo-50/90 rounded-2xl p-4 sm:p-5 border-2 border-indigo-200 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 id="config-box-title" class="text-sm sm:text-base font-black text-blue-950 flex items-center gap-2">
              <span>🗣️</span><span>घटक व प्रश्न प्रकार निवडा</span>
            </h3>
            <span id="config-box-badge" class="px-2.5 py-0.5 rounded-lg bg-blue-900 text-amber-300 text-[11px] font-extrabold"></span>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
            <div>
              <label id="config-unit-label" for="unit-select" class="block text-xs font-extrabold text-slate-800 mb-1.5">1. घटक निवडा</label>
              <select id="unit-select" class="w-full px-3.5 py-3 rounded-xl border border-indigo-300 bg-white text-slate-900 text-xs sm:text-sm font-bold focus:outline-none focus:ring-2 focus:ring-blue-700"></select>
            </div>
            <div>
              <label for="qtype-select" class="block text-xs font-extrabold text-slate-800 mb-1.5">2. प्रश्न प्रकार निवडा</label>
              <select id="qtype-select" class="w-full px-3.5 py-3 rounded-xl border border-indigo-300 bg-white text-slate-900 text-xs sm:text-sm font-bold focus:outline-none focus:ring-2 focus:ring-blue-700"></select>
            </div>
          </div>
        </div>

        <div class="bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200/80 space-y-2.5">
          <h3 class="text-sm sm:text-base font-extrabold text-slate-900 flex items-center gap-2">
            <span class="w-2.5 h-2.5 rounded-full bg-indigo-600"></span>
            <span>अभ्यासक्रम घटक व परीक्षेची माहिती</span>
          </h3>
          <ul id="subject-page-topics" class="space-y-1.5 text-xs sm:text-sm text-slate-700 list-disc list-inside"></ul>
        </div>

        <button id="start-subject-test-btn" type="button" class="w-full py-4 px-6 rounded-2xl bg-gradient-to-r from-amber-500 via-yellow-400 to-amber-500 hover:from-amber-400 hover:to-yellow-300 active:scale-[0.99] text-slate-950 font-black text-base sm:text-lg shadow-lg shadow-amber-500/30 transition flex items-center justify-center gap-2 cursor-pointer">
          <span>सराव चाचणी सुरू करा</span>
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
            <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6" />
          </svg>
        </button>
      </div>
    </div>

    <div class="h-2"></div>
  </div>

  <!-- ===================== PAGE 4: EXAM SCREEN ===================== -->
  <div id="exam-screen" class="hidden min-h-screen bg-slate-100 flex flex-col">
    <header class="sticky top-0 z-30 bg-gradient-to-r from-blue-950 via-indigo-950 to-blue-900 text-white border-b-2 border-amber-400/50 shadow-md">
      <div class="max-w-4xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-2 sm:gap-2.5">
          <button id="exam-back-btn" type="button" class="inline-flex items-center gap-1 px-3 py-1.5 rounded-xl bg-white/15 hover:bg-white/25 text-amber-200 font-extrabold text-xs border border-amber-300/35 transition cursor-pointer">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
            </svg>
            <span>मागे जा</span>
          </button>
          <span id="question-counter" class="inline-flex items-center px-3 py-1 rounded-xl bg-amber-400 text-slate-950 font-black text-xs sm:text-sm">प्रश्न 1 / 40</span>
          <span id="section-badge" class="hidden md:inline-flex items-center px-3 py-1 rounded-xl bg-white/10 text-amber-200 border border-amber-300/30 font-semibold text-xs"></span>
        </div>

        <div class="flex items-center gap-2">
          <div class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-white/10 border border-white/15 text-amber-300 font-extrabold text-xs sm:text-sm">
            <span>⏱️</span><span id="timer-display">00:00</span>
          </div>
          <button id="open-nav-btn" type="button" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-extrabold text-xs sm:text-sm transition cursor-pointer">
            प्रश्न नकाशा
          </button>
        </div>
      </div>
      <div class="w-full h-1.5 bg-blue-900">
        <div id="progress-bar" class="h-full bg-amber-400 transition-all duration-300" style="width: 2%;"></div>
      </div>
    </header>

    <div class="md:hidden bg-blue-900/10 border-b border-blue-200 px-4 py-1.5 text-center">
      <span id="section-badge-mobile" class="text-xs font-extrabold text-blue-900"></span>
    </div>

    <main class="flex-1 max-w-4xl w-full mx-auto px-4 py-5 sm:py-7 flex flex-col gap-5">
      <div class="bg-white rounded-3xl shadow-md border border-slate-200 p-5 sm:p-7">
        <div id="q-number-label-row" class="flex flex-wrap items-center justify-between gap-2 mb-4">
          <span id="q-number-label" class="text-xs sm:text-sm font-extrabold text-blue-900 bg-amber-100 border border-amber-300 px-3 py-1 rounded-xl">प्र. 1</span>
          <span class="text-xs sm:text-sm font-bold text-slate-500">
            1 गुण | सोडवलेले: <span id="answered-count-inline" class="text-blue-800 font-black">0</span>/<span id="total-count-inline">40</span>
          </span>
        </div>

        <!-- Passage / Poem / Dialogue / Advertisement / Context Box (Rendered directly ABOVE the question text) -->
        <div id="question-passage-container" class="hidden mb-5 rounded-2xl overflow-hidden border-2 border-amber-400/70 bg-gradient-to-br from-blue-950 via-indigo-950 to-slate-900 text-white shadow-lg">
          <div class="px-4 py-2 bg-amber-400/20 border-b border-amber-400/30 flex items-center justify-between gap-2">
            <span id="question-passage-title" class="text-xs sm:text-sm font-extrabold text-amber-300 tracking-wide">सूचना / उतारा</span>
          </div>
          <div id="question-passage-text" class="px-4 py-3.5 text-sm sm:text-base font-medium text-sky-50 leading-relaxed whitespace-pre-line"></div>
        </div>

        <h2 id="question-text" class="text-base sm:text-xl font-bold text-slate-900 leading-relaxed mb-4"></h2>
        <!-- Diagram Container for Visual Math / SVG Questions -->
        <div id="question-svg-container" class="hidden mb-5 p-3 sm:p-4 rounded-2xl bg-slate-50 border-2 border-indigo-100 flex items-center justify-center overflow-x-auto"></div>
        <div id="options-container" class="space-y-3"></div>
      </div>

      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-3 sm:p-4 flex flex-wrap items-center justify-between gap-3">
        <button id="prev-btn" type="button" class="flex-1 sm:flex-none inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl border border-slate-300 bg-white hover:bg-slate-50 text-slate-700 font-bold text-sm transition disabled:opacity-40 disabled:cursor-not-allowed cursor-pointer">
          ← मागील प्रश्न
        </button>
        <button id="submit-exam-btn" type="button" class="order-3 sm:order-2 w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-sm shadow-sm transition cursor-pointer">
          ✓ चाचणी सबमिट करा
        </button>
        <button id="next-btn" type="button" class="flex-1 sm:flex-none order-2 sm:order-3 inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-blue-900 hover:bg-blue-800 text-amber-300 font-extrabold text-sm transition disabled:opacity-40 disabled:cursor-not-allowed cursor-pointer">
          पुढील प्रश्न →
        </button>
      </div>
    </main>
  </div>

  <!-- ===================== QUESTION NAVIGATOR MODAL ===================== -->
  <div id="nav-modal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white w-full sm:max-w-2xl rounded-t-3xl sm:rounded-3xl shadow-2xl max-h-[85vh] flex flex-col overflow-hidden">
      <div class="px-5 py-4 border-b border-slate-200 flex items-center justify-between bg-slate-50">
        <div>
          <h3 id="nav-modal-title" class="text-base sm:text-lg font-extrabold text-slate-900">प्रश्न नकाशा</h3>
          <p class="text-xs text-slate-500 mt-0.5">कोणत्याही प्रश्नावर जाण्यासाठी क्रमांकावर क्लिक करा</p>
        </div>
        <button id="close-nav-btn" type="button" class="p-2 rounded-xl hover:bg-slate-200 text-slate-600 font-bold cursor-pointer">✕</button>
      </div>

      <div class="px-5 py-3 bg-white border-b border-slate-200 flex flex-wrap items-center gap-4 text-xs font-bold">
        <div class="flex items-center gap-1.5"><span class="w-4 h-4 rounded-md bg-emerald-500 inline-block"></span><span>सोडवलेले (<span id="nav-answered-count">0</span>)</span></div>
        <div class="flex items-center gap-1.5"><span class="w-4 h-4 rounded-md bg-slate-200 inline-block"></span><span>न सोडवलेले (<span id="nav-unanswered-count">0</span>)</span></div>
        <div class="flex items-center gap-1.5"><span class="w-4 h-4 rounded-md border-2 border-blue-800 bg-amber-100 inline-block"></span><span>सध्याचा प्रश्न</span></div>
      </div>

      <div id="nav-grid-container" class="p-5 overflow-y-auto space-y-5"></div>
    </div>
  </div>

  <!-- ===================== SUBMIT CONFIRMATION MODAL ===================== -->
  <div id="confirm-modal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white w-full max-w-md rounded-3xl shadow-2xl p-6 space-y-5 border border-slate-200">
      <div class="flex items-center gap-3">
        <div class="w-12 h-12 rounded-2xl bg-amber-100 text-amber-700 flex items-center justify-center text-2xl shrink-0">⚠️</div>
        <div>
          <h3 class="text-lg font-extrabold text-slate-900">चाचणी सबमिट करायची का?</h3>
          <p id="confirm-message" class="text-xs sm:text-sm text-slate-600 mt-0.5"></p>
        </div>
      </div>

      <div class="grid grid-cols-2 gap-3 text-center">
        <div class="bg-emerald-50 rounded-2xl p-3 border border-emerald-200">
          <div id="confirm-answered" class="text-xl font-black text-emerald-700">0</div>
          <div class="text-xs font-bold text-slate-600">सोडवलेले प्रश्न</div>
        </div>
        <div class="bg-rose-50 rounded-2xl p-3 border border-rose-200">
          <div id="confirm-unanswered" class="text-xl font-black text-rose-700">0</div>
          <div class="text-xs font-bold text-slate-600">न सोडवलेले प्रश्न</div>
        </div>
      </div>

      <div class="flex items-center gap-3 pt-1">
        <button id="cancel-submit-btn" type="button" class="flex-1 py-3 px-4 rounded-xl border border-slate-300 bg-white hover:bg-slate-50 text-slate-700 font-bold text-sm cursor-pointer">परत जा</button>
        <button id="confirm-submit-btn" type="button" class="flex-1 py-3 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-sm shadow cursor-pointer">होय, सबमिट करा</button>
      </div>
    </div>
  </div>

  <!-- ===================== PAGE 5: RESULT SCREEN ===================== -->
  <div id="result-screen" class="hidden min-h-screen scholar-cosmic-bg py-6 sm:py-10 px-4">
    <div class="max-w-4xl mx-auto space-y-6">
      <div class="flex items-center justify-between gap-3 bg-white/10 backdrop-blur-md border border-amber-300/30 rounded-2xl px-4 py-2.5 text-white no-print">
        <button id="result-back-btn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-xl bg-white/15 hover:bg-white/25 text-amber-200 font-extrabold text-xs sm:text-sm border border-amber-300/35 transition cursor-pointer">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
          </svg>
          <span>मागे जा</span>
        </button>
        <span class="text-xs sm:text-sm font-extrabold text-amber-300">SCHOLAR HUB निकाल पत्रक</span>
      </div>

      <div class="bg-white rounded-3xl shadow-2xl border-2 border-amber-400/50 overflow-hidden">
        <div class="bg-gradient-to-r from-blue-950 via-indigo-900 to-blue-900 px-6 py-7 text-white text-center border-b-2 border-amber-400/50">
          <p id="result-paper-subtitle" class="text-xs sm:text-sm font-bold text-amber-300 tracking-wider"></p>
          <h1 class="text-2xl sm:text-3xl font-black mt-1">विषयानुसार व घटकानुसार निकाल</h1>
          <div id="result-student-info" class="mt-2 text-sky-100 text-xs sm:text-sm font-semibold"></div>
        </div>

        <div class="p-6 sm:p-8 space-y-6">
          <div class="flex flex-col sm:flex-row items-center justify-between gap-5 bg-slate-50 rounded-2xl p-5 border border-slate-200">
            <div class="text-center sm:text-left">
              <div class="text-xs sm:text-sm font-bold text-slate-500">प्राप्त झालेले गुण</div>
              <div class="text-4xl sm:text-5xl font-black text-blue-900 mt-1">
                <span id="score-obtained">0</span> <span class="text-xl sm:text-2xl text-slate-400 font-bold">/ <span id="score-total-max">40</span></span>
              </div>
              <div class="mt-1.5 text-xs sm:text-sm font-bold text-slate-700">
                टक्केवारी: <span id="score-percentage" class="text-indigo-700 font-black">0%</span> &nbsp;|&nbsp;
                वेळ: <span id="result-time" class="text-slate-600">00:00</span>
              </div>
            </div>
            <div id="grade-badge" class="px-5 py-3.5 rounded-2xl text-center font-bold text-sm sm:text-base max-w-xs"></div>
          </div>

          <!-- Subject-wise Result -->
          <div class="space-y-3">
            <h2 class="text-base sm:text-lg font-black text-slate-900 flex items-center gap-2">
              <span class="w-2.5 h-2.5 rounded-full bg-amber-500"></span>
              <span>विषयानुसार निकाल</span>
            </h2>
            <div id="subject-result-cards" class="grid grid-cols-1 sm:grid-cols-2 gap-4"></div>
            <div class="overflow-x-auto rounded-2xl border border-slate-200">
              <table class="w-full text-left border-collapse text-xs sm:text-sm">
                <thead>
                  <tr class="bg-blue-950 text-amber-300 font-extrabold">
                    <th class="py-3 px-4">विषय / विभाग</th>
                    <th class="py-3 px-3 text-center">प्रश्न</th>
                    <th class="py-3 px-3 text-center">मिळालेले गुण</th>
                    <th class="py-3 px-3 text-center">बरोबर</th>
                    <th class="py-3 px-3 text-center">चूक</th>
                    <th class="py-3 px-3 text-center">टक्केवारी</th>
                  </tr>
                </thead>
                <tbody id="subject-marksheet-tbody" class="divide-y divide-slate-200 bg-white font-semibold text-slate-800"></tbody>
              </table>
            </div>
          </div>

          <!-- Unit-wise & Type-wise Result -->
          <div class="space-y-3">
            <h2 class="text-base sm:text-lg font-black text-slate-900 flex items-center gap-2">
              <span class="w-2.5 h-2.5 rounded-full bg-indigo-600"></span>
              <span>घटकानुसार निकाल</span>
            </h2>
            <div id="qtype-result-badges" class="grid grid-cols-1 sm:grid-cols-3 gap-2.5"></div>
            <div class="overflow-x-auto rounded-2xl border border-slate-200">
              <table class="w-full text-left border-collapse text-xs sm:text-sm">
                <thead>
                  <tr class="bg-slate-900 text-amber-300 font-extrabold">
                    <th class="py-3 px-4">घटकाचे नाव</th>
                    <th class="py-3 px-3 text-center">प्रश्न</th>
                    <th class="py-3 px-3 text-center">मिळालेले गुण</th>
                    <th class="py-3 px-3 text-center">बरोबर</th>
                    <th class="py-3 px-3 text-center">चूक</th>
                    <th class="py-3 px-3 text-center">टक्केवारी</th>
                  </tr>
                </thead>
                <tbody id="unit-marksheet-tbody" class="divide-y divide-slate-200 bg-white font-semibold text-slate-800"></tbody>
              </table>
            </div>
          </div>

          <div class="grid grid-cols-3 gap-3 sm:gap-4 text-center">
            <div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-4">
              <div id="stat-correct" class="text-2xl sm:text-3xl font-black text-emerald-700">0</div>
              <div class="text-xs sm:text-sm font-bold text-emerald-800 mt-1">बरोबर उत्तरे</div>
            </div>
            <div class="bg-rose-50 border border-rose-200 rounded-2xl p-4">
              <div id="stat-wrong" class="text-2xl sm:text-3xl font-black text-rose-700">0</div>
              <div class="text-xs sm:text-sm font-bold text-rose-800 mt-1">चुकलेली उत्तरे</div>
            </div>
            <div class="bg-amber-50 border border-amber-200 rounded-2xl p-4">
              <div id="stat-unanswered" class="text-2xl sm:text-3xl font-black text-amber-700">0</div>
              <div class="text-xs sm:text-sm font-bold text-amber-800 mt-1">न सोडवलेले</div>
            </div>
          </div>

          <div class="flex flex-wrap items-center justify-center gap-3 pt-2 no-print">
            <button id="retake-btn" type="button" class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-blue-900 hover:bg-blue-800 text-amber-300 font-extrabold text-xs sm:text-sm shadow-sm transition cursor-pointer">↻ पुन्हा चाचणी सोडवा</button>
            <button id="result-topper-btn" type="button" class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-xs sm:text-sm shadow-sm transition cursor-pointer">🏆 मासिक टॉपर यादी पहा</button>
            <button id="result-dashboard-btn" type="button" class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-extrabold text-xs sm:text-sm shadow-sm transition cursor-pointer">दुसरा विषय निवडा</button>
            <button id="print-btn" type="button" class="inline-flex items-center gap-2 px-5 py-3 rounded-xl border border-slate-300 bg-white hover:bg-slate-50 text-slate-700 font-bold text-xs sm:text-sm transition cursor-pointer">🖨️ निकाल प्रिंट करा</button>
          </div>
        </div>
      </div>

      <!-- Review Section -->
      <div class="bg-white rounded-3xl shadow-md border border-slate-200 p-5 sm:p-7 space-y-5">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 border-b border-slate-200 pb-4">
          <div>
            <h2 class="text-lg sm:text-xl font-black text-slate-900">प्रश्न व उत्तरे स्पष्टीकरण</h2>
            <p class="text-xs sm:text-sm text-slate-500 mt-0.5">घटकानुसार किंवा चुकलेल्या प्रश्नांनुसार अभ्यास करा</p>
          </div>
          <div class="flex flex-wrap items-center gap-2 no-print">
            <select id="review-subject-filter" class="px-3 py-2 rounded-xl border border-slate-300 bg-slate-50 text-xs sm:text-sm font-bold text-slate-800 focus:outline-none focus:ring-2 focus:ring-blue-600">
              <option value="ALL">सर्व विभाग</option>
            </select>
            <div class="inline-flex rounded-xl bg-slate-100 p-1">
              <button id="tab-wrong" type="button" class="px-3.5 py-1.5 rounded-lg text-xs font-extrabold transition cursor-pointer">चुकलेले प्रश्न</button>
              <button id="tab-all" type="button" class="px-3.5 py-1.5 rounded-lg text-xs font-extrabold transition cursor-pointer">सर्व प्रश्न</button>
            </div>
          </div>
        </div>
        <div id="review-container" class="space-y-4"></div>
      </div>
    </div>
  </div>

  <!-- ===================== PAGE 6: ADMIN DASHBOARD ===================== -->
  <div id="admin-screen" class="hidden min-h-screen bg-slate-100 flex flex-col">
    <header class="bg-gradient-to-r from-blue-950 via-indigo-950 to-blue-900 text-white border-b-2 border-amber-400/50 shadow-md">
      <div class="max-w-6xl mx-auto px-4 py-4 flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <button id="admin-back-btn" type="button" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-white/15 hover:bg-white/25 text-amber-200 font-extrabold text-xs sm:text-sm border border-amber-300/35 transition cursor-pointer">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
            </svg>
            <span>मागे जा</span>
          </button>
          <div class="w-10 h-10 rounded-xl bg-amber-400 text-slate-950 flex items-center justify-center font-black text-lg">🛡️</div>
          <div>
            <h1 class="text-base sm:text-xl font-black text-amber-300">SCHOLAR HUB — एडमिन पॅनेल</h1>
            <p class="text-[11px] sm:text-xs text-sky-200">विषयानुसार व घटकानुसार निकाल, मासिक टॉपर यादी आणि विद्यार्थी ID नियंत्रण</p>
          </div>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <button id="open-change-creds-btn" type="button" class="px-3.5 py-2 rounded-xl bg-white/10 hover:bg-white/20 text-amber-200 font-bold text-xs border border-amber-300/30 transition cursor-pointer">🔑 पासवर्ड/पिन बदला</button>
          <button id="admin-logout-btn" type="button" class="px-3.5 py-2 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-bold text-xs transition cursor-pointer">लॉगआउट</button>
        </div>
      </div>
    </header>

    <main class="flex-1 max-w-6xl w-full mx-auto px-4 py-6 space-y-6">
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 bg-white p-2 rounded-2xl shadow-sm border border-slate-200">
        <button id="admin-tab-results" type="button" class="py-3 px-4 rounded-xl font-extrabold text-xs sm:text-sm bg-blue-950 text-amber-300 shadow transition cursor-pointer">
          📊 विद्यार्थ्यांचे निकाल (<span id="admin-results-count">0</span>)
        </button>
        <button id="admin-tab-toppers" type="button" class="py-3 px-4 rounded-xl font-extrabold text-xs sm:text-sm text-slate-700 hover:bg-slate-100 transition cursor-pointer">
          🏆 मासिक टॉपर यादी
        </button>
        <button id="admin-tab-students" type="button" class="py-3 px-4 rounded-xl font-extrabold text-xs sm:text-sm text-slate-700 hover:bg-slate-100 transition cursor-pointer">
          🔑 विद्यार्थी ID व्यवस्थापन (<span id="admin-students-count">1</span>)
        </button>
      </div>

      <!-- TAB 1: RESULTS -->
      <section id="admin-section-results" class="space-y-5">
        <div class="grid grid-cols-3 gap-3 sm:gap-4 text-center">
          <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-xs">
            <div id="admin-stat-total" class="text-2xl sm:text-3xl font-black text-blue-900">0</div>
            <div class="text-xs sm:text-sm font-bold text-slate-500 mt-1">चाचण्या</div>
          </div>
          <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-xs">
            <div id="admin-stat-avg" class="text-2xl sm:text-3xl font-black text-emerald-700">0%</div>
            <div class="text-xs sm:text-sm font-bold text-slate-500 mt-1">सरासरी टक्केवारी</div>
          </div>
          <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-xs">
            <div id="admin-stat-top" class="text-2xl sm:text-3xl font-black text-amber-600">0%</div>
            <div class="text-xs sm:text-sm font-bold text-slate-500 mt-1">सर्वोच्च टक्केवारी</div>
          </div>
        </div>

        <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-xs flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-3">
          <input id="admin-search-results" type="text" placeholder="विद्यार्थ्याचे नाव, ID, विषय किंवा घटक शोधा..." class="flex-1 px-4 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-blue-600" />
          <button id="export-csv-btn" type="button" class="px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-xs sm:text-sm shadow-sm transition cursor-pointer">📥 Excel (CSV) डाउनलोड करा</button>
        </div>

        <div class="bg-white rounded-3xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="bg-slate-900 text-amber-300 font-extrabold">
                  <th class="py-3.5 px-4">विद्यार्थी नाव (ID)</th>
                  <th class="py-3.5 px-3">इयत्ता व विषय</th>
                  <th class="py-3.5 px-3">विषयानुसार व घटकानुसार गुण</th>
                  <th class="py-3.5 px-3 text-center">गुण</th>
                  <th class="py-3.5 px-3 text-center">टक्केवारी</th>
                  <th class="py-3.5 px-3">वेळ व दिनांक</th>
                </tr>
              </thead>
              <tbody id="admin-results-tbody" class="divide-y divide-slate-200 font-semibold text-slate-800"></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- TAB 2: MONTHLY TOPPER LIST -->
      <section id="admin-section-toppers" class="hidden space-y-5">
        <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-5 sm:p-6 space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div>
              <h2 class="text-lg sm:text-xl font-black text-slate-900">🏆 मासिक टॉपर विद्यार्थी यादी (Top to Bottom)</h2>
              <p class="text-xs sm:text-sm text-slate-500 mt-0.5">प्रत्येक महिन्याच्या कामगिरीनुसार सर्वाधिक गुणांपासून खालपर्यंत क्रमवारी</p>
            </div>
            <button id="export-toppers-csv-btn" type="button" class="px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-xs sm:text-sm shadow-sm transition cursor-pointer shrink-0">📥 टॉपर यादी Excel (CSV)</button>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label for="admin-topper-month-select" class="block text-xs font-extrabold text-slate-700 mb-1">महिना निवडा</label>
              <select id="admin-topper-month-select" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-slate-50 text-xs sm:text-sm font-bold text-slate-900 focus:outline-none focus:ring-2 focus:ring-blue-600"></select>
            </div>
            <div>
              <label for="admin-topper-subject-select" class="block text-xs font-extrabold text-slate-700 mb-1">विषय निवडा</label>
              <select id="admin-topper-subject-select" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-slate-50 text-xs sm:text-sm font-bold text-slate-900 focus:outline-none focus:ring-2 focus:ring-blue-600">
                <option value="ALL">सर्व विषय एकत्रित</option>
                <option value="इयत्ता 4 थी • भाषा">इयत्ता 4 थी • भाषा</option>
                <option value="इयत्ता 4 थी • इतिहास">इयत्ता 4 थी • इतिहास</option>
                <option value="इयत्ता 4 थी • परिसर अभ्यास">इयत्ता 4 थी • परिसर अभ्यास</option>
                <option value="इयत्ता 4 थी • गणित">इयत्ता 4 थी • गणित</option>
                <option value="इयत्ता 4 थी • इंग्रजी">इयत्ता 4 थी • इंग्रजी</option>
                <option value="इयत्ता 4 थी • शिष्यवृत्ती पेपर एक">इयत्ता 4 थी • शिष्यवृत्ती पेपर एक</option>
                <option value="इयत्ता 4 थी • शिष्यवृत्ती पेपर दोन">इयत्ता 4 थी • शिष्यवृत्ती पेपर दोन</option>
              </select>
            </div>
          </div>
        </div>

        <div class="bg-white rounded-3xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="bg-blue-950 text-amber-300 font-extrabold">
                  <th class="py-3.5 px-4 text-center">क्रमांक</th>
                  <th class="py-3.5 px-4">विद्यार्थी नाव व शाळा</th>
                  <th class="py-3.5 px-3">इयत्ता व विषय</th>
                  <th class="py-3.5 px-3">घटकानुसार तपशील</th>
                  <th class="py-3.5 px-3 text-center">गुण</th>
                  <th class="py-3.5 px-3 text-center">टक्केवारी</th>
                  <th class="py-3.5 px-3 text-center">वेळ</th>
                </tr>
              </thead>
              <tbody id="admin-toppers-tbody" class="divide-y divide-slate-200 font-semibold text-slate-800"></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- TAB 3: CREATE & MANAGE STUDENT IDs -->
      <section id="admin-section-students" class="hidden space-y-6">
        <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-5 sm:p-7 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h2 class="text-lg font-black text-slate-900">नवीन विद्यार्थी आयडी व पासवर्ड तयार करा</h2>
              <p class="text-xs text-slate-500">तयार केलेला आयडी जारी दिनांकापासून बरोबर 1 वर्षापर्यंत व फक्त एकाच डिव्हाइसवर चालेल.</p>
            </div>
            <button id="auto-generate-id-btn" type="button" class="px-3.5 py-2 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 font-extrabold text-xs border border-amber-300 transition cursor-pointer">⚡ Auto ID तयार करा</button>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5">
            <div>
              <label for="new-stu-name" class="block text-xs font-bold text-slate-700 mb-1">विद्यार्थ्याचे पूर्ण नाव *</label>
              <input id="new-stu-name" type="text" placeholder="उदा. आरव पाटील" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-blue-600" />
            </div>
            <div>
              <label for="new-stu-school" class="block text-xs font-bold text-slate-700 mb-1">शाळेचे नाव</label>
              <input id="new-stu-school" type="text" placeholder="उदा. जि. प. शाळा" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-blue-600" />
            </div>
            <div>
              <label for="new-stu-id" class="block text-xs font-bold text-slate-700 mb-1">विद्यार्थी ID *</label>
              <input id="new-stu-id" type="text" placeholder="उदा. sh202601" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-blue-600" />
            </div>
            <div>
              <label for="new-stu-pw" class="block text-xs font-bold text-slate-700 mb-1">पासवर्ड *</label>
              <input id="new-stu-pw" type="text" placeholder="उदा. pass123" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-blue-600" />
            </div>
          </div>

          <div class="flex flex-wrap items-end justify-between gap-3 pt-1">
            <div>
              <label for="new-stu-issue-date" class="block text-xs font-bold text-slate-700 mb-1">जारी दिनांक (1 वर्ष वैधता सुरू)</label>
              <input id="new-stu-issue-date" type="date" class="px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-blue-600" />
            </div>
            <button id="create-student-account-btn" type="button" class="px-6 py-3 rounded-xl bg-blue-900 hover:bg-blue-800 text-amber-300 font-extrabold text-sm shadow transition cursor-pointer">+ विद्यार्थी आयडी जतन करा</button>
          </div>
        </div>

        <div class="bg-white rounded-3xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="bg-slate-900 text-amber-300 font-extrabold">
                  <th class="py-3.5 px-4">विद्यार्थी व शाळा</th>
                  <th class="py-3.5 px-3">ID व पासवर्ड</th>
                  <th class="py-3.5 px-3">वैधता (1 वर्ष)</th>
                  <th class="py-3.5 px-3">डिव्हाइस लॉक स्थिती</th>
                  <th class="py-3.5 px-3 text-right">क्रिया</th>
                </tr>
              </thead>
              <tbody id="admin-students-tbody" class="divide-y divide-slate-200 font-semibold text-slate-800"></tbody>
            </table>
          </div>
        </div>
      </section>
    </main>
  </div>

  <!-- ===================== STUDENT TOPPER LEADERBOARD MODAL ===================== -->
  <div id="student-topper-modal" class="hidden fixed inset-0 z-50 bg-slate-950/70 backdrop-blur-xs flex items-center justify-center p-3 sm:p-5">
    <div class="bg-white w-full max-w-4xl rounded-3xl shadow-2xl max-h-[88vh] flex flex-col overflow-hidden border-2 border-amber-400">
      <div class="bg-gradient-to-r from-blue-950 via-indigo-900 to-blue-900 px-5 py-4 text-white flex items-center justify-between gap-3">
        <div>
          <h3 class="text-base sm:text-xl font-black text-amber-300">🏆 मासिक टॉपर विद्यार्थी यादी (Top to Bottom)</h3>
          <p class="text-xs text-sky-200 mt-0.5">प्रत्येक महिन्यातील सर्वोत्कृष्ट विद्यार्थ्यांची क्रमवारी</p>
        </div>
        <button id="close-student-topper-btn" type="button" class="p-2 rounded-xl bg-white/10 hover:bg-white/20 text-white font-bold cursor-pointer">✕</button>
      </div>

      <div class="px-5 py-3.5 bg-slate-50 border-b border-slate-200 grid grid-cols-1 sm:grid-cols-2 gap-3">
        <div>
          <label for="stu-topper-month-select" class="block text-[11px] font-extrabold text-slate-600 mb-1">महिना निवडा</label>
          <select id="stu-topper-month-select" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs sm:text-sm font-bold text-slate-900"></select>
        </div>
        <div>
          <label for="stu-topper-subject-select" class="block text-[11px] font-extrabold text-slate-600 mb-1">विषय निवडा</label>
          <select id="stu-topper-subject-select" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs sm:text-sm font-bold text-slate-900">
            <option value="ALL">सर्व विषय एकत्रित</option>
            <option value="इयत्ता 4 थी • भाषा">इयत्ता 4 थी • भाषा</option>
            <option value="इयत्ता 4 थी • इतिहास">इयत्ता 4 थी • इतिहास</option>
            <option value="इयत्ता 4 थी • परिसर अभ्यास">इयत्ता 4 थी • परिसर अभ्यास</option>
            <option value="इयत्ता 4 थी • गणित">इयत्ता 4 थी • गणित</option>
            <option value="इयत्ता 4 थी • इंग्रजी">इयत्ता 4 थी • इंग्रजी</option>
            <option value="इयत्ता 4 थी • शिष्यवृत्ती पेपर एक">इयत्ता 4 थी • शिष्यवृत्ती पेपर एक</option>
            <option value="इयत्ता 4 थी • शिष्यवृत्ती पेपर दोन">इयत्ता 4 थी • शिष्यवृत्ती पेपर दोन</option>
          </select>
        </div>
      </div>

      <div class="overflow-y-auto flex-1">
        <table class="w-full text-left border-collapse text-xs sm:text-sm">
          <thead>
            <tr class="bg-slate-900 text-amber-300 font-extrabold sticky top-0">
              <th class="py-3 px-4 text-center">क्रमांक</th>
              <th class="py-3 px-4">विद्यार्थी नाव व शाळा</th>
              <th class="py-3 px-3">इयत्ता व विषय</th>
              <th class="py-3 px-3 text-center">गुण</th>
              <th class="py-3 px-3 text-center">टक्केवारी</th>
              <th class="py-3 px-3 text-center">वेळ</th>
            </tr>
          </thead>
          <tbody id="stu-toppers-tbody" class="divide-y divide-slate-200 font-semibold text-slate-800"></tbody>
        </table>
      </div>
    </div>
  </div>

  <!-- ===================== CHANGE ADMIN CREDENTIALS MODAL ===================== -->
  <div id="change-creds-modal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white w-full max-w-md rounded-3xl shadow-2xl p-6 space-y-4">
      <div class="flex items-center justify-between border-b border-slate-200 pb-3">
        <h3 class="text-lg font-black text-slate-900">एडमिन पासवर्ड व पिन बदला</h3>
        <button id="close-change-creds-btn" type="button" class="p-1.5 rounded-lg hover:bg-slate-100 text-slate-500 font-bold cursor-pointer">✕</button>
      </div>
      <div class="space-y-3">
        <div>
          <label for="new-admin-pw" class="block text-xs font-bold text-slate-700 mb-1">नवीन एडमिन पासवर्ड</label>
          <input id="new-admin-pw" type="text" placeholder="किमान 4 अक्षरे" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold" />
        </div>
        <div>
          <label for="new-admin-pin" class="block text-xs font-bold text-slate-700 mb-1">नवीन 4-अंकी पिन (PIN)</label>
          <input id="new-admin-pin" type="text" inputmode="numeric" maxlength="4" placeholder="उदा. 5678" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold" />
        </div>
      </div>
      <div class="flex items-center gap-3 pt-2">
        <button id="cancel-change-creds-btn" type="button" class="flex-1 py-2.5 rounded-xl border border-slate-300 font-bold text-sm cursor-pointer">रद्द करा</button>
        <button id="save-change-creds-btn" type="button" class="flex-1 py-2.5 rounded-xl bg-blue-900 text-amber-300 font-extrabold text-sm cursor-pointer">जतन करा</button>
      </div>
    </div>
  </div>

  <!-- ===================== DELETE CONFIRMATION MODAL ===================== -->
  <div id="delete-modal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white w-full max-w-sm rounded-3xl shadow-2xl p-6 space-y-4">
      <h3 class="text-lg font-black text-slate-900">विद्यार्थी आयडी हटवायचा का?</h3>
      <p id="delete-modal-text" class="text-sm text-slate-600"></p>
      <div class="flex items-center gap-3 pt-1">
        <button id="cancel-delete-btn" type="button" class="flex-1 py-2.5 rounded-xl border border-slate-300 font-bold text-sm cursor-pointer">रद्द करा</button>
        <button id="confirm-delete-btn" type="button" class="flex-1 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-extrabold text-sm cursor-pointer">होय, हटवा</button>
      </div>
    </div>
  </div>

  <script>
    "use strict";

    // =========================================================================
    // 1. SAFE STORAGE WRAPPER & DATE HELPERS
    // =========================================================================
    const _memStore = {};
    function safeGetStorage(key) {
      try { return window.localStorage.getItem(key); }
      catch (e) { return Object.prototype.hasOwnProperty.call(_memStore, key) ? _memStore[key] : null; }
    }
    function safeSetStorage(key, val) {
      try { window.localStorage.setItem(key, val); }
      catch (e) { _memStore[key] = String(val); }
    }

    const STORAGE_KEYS = {
      ADMIN_CREDS: "scholar_hub_admin_creds_v3",
      STUDENTS: "scholar_hub_students_v3",
      RESULTS: "scholar_hub_results_v3",
      DEVICE_ID: "scholar_hub_device_uid_v3"
    };

    const DEFAULT_ADMIN_CREDS = { password: "scholar123", pin: "1234", isDefault: true };

    function getTodayISO() {
      const d = new Date();
      return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-${String(d.getDate()).padStart(2, "0")}`;
    }

    function getCurrentMonthKey() {
      return getTodayISO().slice(0, 7);
    }

    function formatMonthLabel(monthKey) {
      if (!monthKey || monthKey === "ALL") return "सर्व महिने एकत्रित";
      const names = ["जानेवारी", "फेब्रुवारी", "मार्च", "एप्रिल", "मे", "जून", "जुलै", "ऑगस्ट", "सप्टेंबर", "ऑक्टोबर", "नोव्हेंबर", "डिसेंबर"];
      const parts = String(monthKey).split("-");
      if (parts.length !== 2) return monthKey;
      const mIdx = parseInt(parts[1], 10) - 1;
      return `${names[mIdx] || parts[1]} ${parts[0]}`;
    }

    function addOneYearISO(isoDate) {
      const parts = String(isoDate || getTodayISO()).split("-").map(Number);
      const d = new Date(parts[0], (parts[1] || 1) - 1, parts[2] || 1);
      d.setFullYear(d.getFullYear() + 1);
      return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-${String(d.getDate()).padStart(2, "0")}`;
    }

    function formatDisplayDate(isoDate) {
      if (!isoDate) return "-";
      const parts = String(isoDate).split("-");
      return parts.length === 3 ? `${parts[2]}/${parts[1]}/${parts[0]}` : isoDate;
    }

    function escapeHtml(str) {
      return String(str == null ? "" : str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    function getDeviceId() {
      let uid = safeGetStorage(STORAGE_KEYS.DEVICE_ID);
      if (!uid) {
        uid = "DEV-" + Date.now().toString(36).toUpperCase() + "-" + Math.random().toString(36).slice(2, 8).toUpperCase();
        safeSetStorage(STORAGE_KEYS.DEVICE_ID, uid);
      }
      return uid;
    }

    function getAdminCreds() {
      try {
        const raw = safeGetStorage(STORAGE_KEYS.ADMIN_CREDS);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && parsed.password && parsed.pin) return parsed;
        }
      } catch (e) {}
      return { ...DEFAULT_ADMIN_CREDS };
    }

    function saveAdminCreds(creds) {
      safeSetStorage(STORAGE_KEYS.ADMIN_CREDS, JSON.stringify(creds));
    }

    function getStudents() {
      try {
        const raw = safeGetStorage(STORAGE_KEYS.STUDENTS);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (Array.isArray(parsed) && parsed.length > 0) return parsed;
        }
      } catch (e) {}
      const demo = [{
        id: "student1",
        password: "1234",
        name: "नमुना विद्यार्थी",
        school: "जि. प. प्राथमिक शाळा",
        issueDate: getTodayISO(),
        expiryDate: addOneYearISO(getTodayISO()),
        boundDeviceId: null,
        isDemo: true
      }];
      safeSetStorage(STORAGE_KEYS.STUDENTS, JSON.stringify(demo));
      return demo;
    }

    function saveStudents(list) {
      safeSetStorage(STORAGE_KEYS.STUDENTS, JSON.stringify(list));
    }

    function getResults() {
      try {
        const raw = safeGetStorage(STORAGE_KEYS.RESULTS);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (Array.isArray(parsed)) return parsed;
        }
      } catch (e) {}
      const mKey = getCurrentMonthKey();
      const today = formatDisplayDate(getTodayISO());
      const seed = [
        {
          id: "seed-1", studentId: "sh202611", studentName: "आरव देशमुख", school: "जि. प. प्राथमिक शाळा, बारामती",
          cls: "इयत्ता 4 थी", subj: "इतिहास", combo: "इयत्ता 4 थी • इतिहास",
          unitLabel: "घटक 1 : शिवजन्मापूर्वीचा महाराष्ट्र",
          attempted: 45, correct: 43, wrong: 2, unanswered: 0, qTypeFilter: "ALL",
          obtained: 43, total: 45, pct: 95.6, timeSeconds: 512, timeStr: "08:32", dateStr: today, monthKey: mKey,
          subjectBreakdown: [{ name: "घटक 1 : शिवजन्मापूर्वीचा महाराष्ट्र", total: 45, correct: 43, wrong: 2, unanswered: 0, pct: 95.6 }],
          unitBreakdown: [{ name: "घटक 1 : शिवजन्मापूर्वीचा महाराष्ट्र", total: 45, correct: 43, wrong: 2, unanswered: 0, pct: 95.6 }],
          qtypeBreakdown: [
            { name: "रिकाम्या जागा", total: 10, correct: 10 },
            { name: "एका वाक्यात उत्तरे", total: 10, correct: 9 },
            { name: "MCQ", total: 25, correct: 24 }
          ]
        },
        {
          id: "seed-2", studentId: "sh202612", studentName: "प्रणाली कुलकर्णी", school: "विद्या प्रतिष्ठान शाळा",
          cls: "इयत्ता 4 थी", subj: "भाषा", combo: "इयत्ता 4 थी • भाषा",
          unitLabel: "घटक 1 : हीच अमुची प्रार्थना",
          attempted: 40, correct: 37, wrong: 3, unanswered: 0, qTypeFilter: "ALL",
          obtained: 37, total: 40, pct: 92.5, timeSeconds: 480, timeStr: "08:00", dateStr: today, monthKey: mKey,
          subjectBreakdown: [{ name: "घटक 1 : हीच अमुची प्रार्थना", total: 40, correct: 37, wrong: 3, unanswered: 0, pct: 92.5 }],
          unitBreakdown: [{ name: "घटक 1 : हीच अमुची प्रार्थना", total: 40, correct: 37, wrong: 3, unanswered: 0, pct: 92.5 }],
          qtypeBreakdown: [
            { name: "आम्हांला हे समजले", total: 10, correct: 10 },
            { name: "एका वाक्यात उत्तरे", total: 10, correct: 9 },
            { name: "खेळू या शब्दांशी", total: 20, correct: 18 }
          ]
        },
        {
          id: "seed-3", studentId: "sh202613", studentName: "सोहम पाटील", school: "सरस्वती प्राथमिक विद्यालय",
          cls: "इयत्ता 4 थी", subj: "शिष्यवृत्ती पेपर दोन", combo: "इयत्ता 4 थी • शिष्यवृत्ती पेपर दोन",
          unitLabel: "सर्व विभाग (इंग्रजी + बुद्धिमत्ता)",
          attempted: 75, correct: 64, wrong: 11, unanswered: 0, qTypeFilter: "ALL",
          obtained: 64, total: 75, pct: 85.3, timeSeconds: 1120, timeStr: "18:40", dateStr: today, monthKey: mKey,
          subjectBreakdown: [
            { name: "विभाग 1 : तृतीय भाषा (इंग्रजी)", total: 25, correct: 21, wrong: 4, unanswered: 0, pct: 84.0 },
            { name: "विभाग 2 : बुद्धिमत्ता चाचणी", total: 50, correct: 43, wrong: 7, unanswered: 0, pct: 86.0 }
          ],
          unitBreakdown: [
            { name: "विभाग 1 : तृतीय भाषा (इंग्रजी)", total: 25, correct: 21, wrong: 4, unanswered: 0, pct: 84.0 },
            { name: "विभाग 2 : बुद्धिमत्ता चाचणी", total: 50, correct: 43, wrong: 7, unanswered: 0, pct: 86.0 }
          ],
          qtypeBreakdown: [{ name: "MCQ", total: 75, correct: 64 }]
        }
      ];
      safeSetStorage(STORAGE_KEYS.RESULTS, JSON.stringify(seed));
      return seed;
    }

    function saveResults(list) {
      safeSetStorage(STORAGE_KEYS.RESULTS, JSON.stringify(list));
    }

    // =========================================================================
    // 2. SCHOLARHUB CREST SVG LOGO
    // =========================================================================
    function renderScholarLogo(containerId, suffix, sizeClass) {
      const el = document.getElementById(containerId);
      if (!el) return;
      el.innerHTML = `
        <svg class="${sizeClass} mx-auto" viewBox="0 0 320 320" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="ScholarHub Learn Practice Achieve Logo">
          <defs>
            <linearGradient id="shGold_${suffix}" x1="40" y1="20" x2="280" y2="300" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stop-color="#FFF08A" />
              <stop offset="35%" stop-color="#FBBF24" />
              <stop offset="70%" stop-color="#D97706" />
              <stop offset="100%" stop-color="#FDE047" />
            </linearGradient>
            <linearGradient id="shInner_${suffix}" x1="160" y1="26" x2="160" y2="294" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stop-color="#1E40AF" />
              <stop offset="50%" stop-color="#0F172A" />
              <stop offset="100%" stop-color="#172554" />
            </linearGradient>
            <linearGradient id="shCap_${suffix}" x1="95" y1="62" x2="225" y2="128" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stop-color="#38BDF8" />
              <stop offset="50%" stop-color="#1D4ED8" />
              <stop offset="100%" stop-color="#1E3A8A" />
            </linearGradient>
            <linearGradient id="shRib_${suffix}" x1="35" y1="195" x2="285" y2="225" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stop-color="#F59E0B" />
              <stop offset="50%" stop-color="#FDE047" />
              <stop offset="100%" stop-color="#D97706" />
            </linearGradient>
            <linearGradient id="shTxt_${suffix}" x1="175" y1="150" x2="265" y2="188" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stop-color="#FEF08A" />
              <stop offset="50%" stop-color="#FBBF24" />
              <stop offset="100%" stop-color="#F59E0B" />
            </linearGradient>
          </defs>
          <ellipse cx="160" cy="162" rx="146" ry="62" transform="rotate(-18 160 162)" stroke="#38BDF8" stroke-width="3" stroke-opacity="0.7" />
          <ellipse cx="160" cy="162" rx="144" ry="58" transform="rotate(16 160 162)" stroke="#C084FC" stroke-width="2.5" stroke-opacity="0.65" />
          <path d="M160 18 L266 56 V154 C266 226 218 274 160 302 C102 274 54 226 54 154 V56 L160 18 Z" fill="url(#shGold_${suffix})" stroke="#78350F" stroke-width="2" />
          <path d="M160 28 L256 63 V152 C256 218 212 263 160 290 C108 263 64 218 64 152 V63 L160 28 Z" fill="url(#shInner_${suffix})" stroke="#38BDF8" stroke-width="2" />
          <polygon points="160,54 226,80 160,104 94,80" fill="url(#shCap_${suffix})" stroke="#BAE6FD" stroke-width="2" />
          <path d="M122 91 V112 C122 121 198 121 198 112 V91 L160 105 L122 91 Z" fill="#1E3A8A" stroke="#7DD3FC" stroke-width="1.5" />
          <path d="M160 80 L212 84 V124" stroke="#FBBF24" stroke-width="3.5" stroke-linecap="round" />
          <circle cx="212" cy="127" r="5" fill="#FDE047" />
          <ellipse cx="160" cy="134" rx="44" ry="14" fill="#38BDF8" fill-opacity="0.45" />
          <path d="M98 134 Q130 123 160 137 Q190 123 222 134 L216 153 Q188 143 160 155 Q132 143 104 153 Z" fill="#FFFFFF" stroke="#0284C7" stroke-width="2" />
          <path d="M160 137 V155" stroke="#0369A1" stroke-width="2" />
          <rect x="30" y="148" width="260" height="46" rx="14" fill="#091338" stroke="url(#shGold_${suffix})" stroke-width="3.5" />
          <text x="115" y="180" text-anchor="middle" fill="#FFFFFF" font-family="system-ui, sans-serif" font-weight="900" font-size="31" letter-spacing="-0.5">Scholar</text>
          <text x="223" y="180" text-anchor="middle" fill="url(#shTxt_${suffix})" font-family="system-ui, sans-serif" font-weight="900" font-size="31" letter-spacing="-0.5">Hub</text>
          <path d="M46 196 H274 L265 219 H55 Z" fill="url(#shRib_${suffix})" stroke="#78350F" stroke-width="1.5" />
          <text x="160" y="212" text-anchor="middle" fill="#0F172A" font-family="system-ui, sans-serif" font-weight="900" font-size="13.5" letter-spacing="0.3">Learn • Practice • Achieve</text>
          <polygon points="178,230 181,237 189,237 183,242 185,249 178,245 171,249 173,242 167,237 175,237" fill="#FDE047" />
          <polygon points="56,42 59,50 67,53 59,56 56,64 53,56 45,53 53,50" fill="#FFFFFF" />
          <polygon points="266,144 268,150 274,152 268,154 266,160 264,154 258,152 264,150" fill="#FDE047" />
        </svg>
      `;
    }

    // =========================================================================
    // 3. SUBJECT METADATA
    // =========================================================================
    const SUBJECT_METADATA = {
      "भाषा": {
        icon: "🗣️",
        desc: "मराठी बालभारती (इयत्ता 4 थी) मधील सर्व 20 घटकांवर आधारित 'आम्हांला हे समजले', 'एका वाक्यात उत्तरे' आणि 'खेळू या शब्दांशी' प्रश्नांचा परिपूर्ण सराव.",
        topics: [
          "घटक 1 ते घटक 20 — संपूर्ण पाठ्यपुस्तकावरील पाठ व कविता",
          "आकलन ('आम्हांला हे समजले'), एका वाक्यात उत्तरे आणि शब्दसंपत्ती ('खेळू या शब्दांशी')",
          "प्रत्येक प्रश्नास 4 पर्याय व तात्काळ स्पष्टीकरण"
        ]
      },
      "गणित": {
        icon: "➗",
        desc: "गणित (इयत्ता चौथी – बालभारती २०२६) मधील सर्व 14 घटकांवर आधारित आकृत्यांसह (SVG) बहुपर्यायी प्रश्नांचा परिपूर्ण सराव.",
        topics: [
          "घटक 1 ते घटक 14 — संपूर्ण पाठ्यपुस्तकावरील सर्व पाठ व उपघटक",
          "कोन, २D/३D आकार, अपूर्णांक, लांबी-वजन, चित्रालेख, जाळी व नकाशा",
          "सममिती, परिमिती-क्षेत्रफळ, आकारमान-धारकता, घड्याळ व आकृतिबंध"
        ]
      },
      "परिसर अभ्यास": {
        icon: "🌍",
        desc: "आपल्या सभोवतालचे जग – भाग १ (इयत्ता 4 थी) मधील सर्व 13 घटकांवर आधारित घटकनिहाय व प्रश्नप्रकारानुसार परिपूर्ण सराव.",
        topics: [
          "घटक 1 (ठेवा निसर्गाचा) ते घटक 13 (ऊर्जेशी मैत्री)",
          "रिकाम्या जागा, एका वाक्यात उत्तरे व बहुपर्यायी प्रश्न (4 पर्यायांसह)",
          "तात्काळ विषयानुसार व घटकानुसार निकाल"
        ]
      },
      "इतिहास": {
        icon: "🏰",
        desc: "शिवछत्रपती (आपल्या सभोवतालचे जग – भाग २) या पाठ्यपुस्तकातील सर्व 18 घटकांवर आधारित घटकनिहाय व प्रश्नप्रकारानुसार परिपूर्ण सराव.",
        topics: [
          "घटक 1 (शिवजन्मापूर्वीचा महाराष्ट्र) ते घटक 18 (लोककल्याणकारी स्वराज्याचे व्यवस्थापन)",
          "रिकाम्या जागा, एका वाक्यात उत्तरे व बहुपर्यायी प्रश्न (4 पर्यायांसह)",
          "तात्काळ विषयानुसार व घटकानुसार निकाल"
        ]
      },
      "इंग्रजी": {
        icon: "🔤",
        desc: "Vocabulary, Spelling, Grammar, Opposites, Plurals, Prepositions आणि Reading Comprehension चा सोपा व प्रभावी सराव.",
        topics: ["Spelling, Vocabulary & Rhyming Words", "Articles, Prepositions, Pronouns & Verbs", "Singular-Plural, Gender & Opposites", "Simple Sentences & Comprehension"]
      },
      "शिष्यवृत्ती पेपर एक": {
        icon: "📝",
        desc: "प्राथमिक शिष्यवृत्ती परीक्षा (PSE) इयत्ता 4 थी — पेपर क्र. I : प्रथम भाषा (मराठी) व गणित यांवर आधारित सराव प्रश्नपत्रिका.",
        topics: ["विभाग 1 : प्रथम भाषा (मराठी) — व्याकरण व शब्दसंपत्ती", "विभाग 2 : गणित — संख्याज्ञान, मूलभूत क्रिया व शाब्दिक उदाहरणे", "25 सराव प्रश्न (प्रत्येकी 1 गुण)", "तात्काळ विषयानुसार निकाल व स्पष्टीकरण"]
      },
      "शिष्यवृत्ती पेपर दोन": {
        icon: "🏅",
        desc: "प्राथमिक शिष्यवृत्ती परीक्षा (PSE) इयत्ता 4 थी — पेपर क्र. II : तृतीय भाषा (इंग्रजी) व बुद्धिमत्ता चाचणी (75 प्रश्न).",
        topics: ["विभाग 1 : तृतीय भाषा (इंग्रजी) — प्रश्न 1 ते 25", "विभाग 2 : बुद्धिमत्ता चाचणी — प्रश्न 26 ते 75", "75 प्रश्न • 75 गुण", "चुकलेल्या प्रश्नांची अचूक उत्तरे व सविस्तर स्पष्टीकरण"]
      }
    };

    // =========================================================================
    // 4. QUESTION BANKS (Clean, Deterministic, Zero Bracketed Labels)
    // =========================================================================
    const SUBJECT_SIMPLE_BANKS = {
      "भाषा": [
        ["'सूर्य' या शब्दाचा समानार्थी शब्द कोणता?", "रवि", "चंद्र", "पवन", "जल", 0],
        ["'प्रकाश' या शब्दाचा विरुद्धार्थी शब्द ओळखा.", "उजेड", "अंधार", "तेज", "दिवस", 1],
        ["'आनंदी' या शब्दातील मूळ नाम कोणते?", "आनंद", "हसरा", "दुःख", "खेळ", 0],
        ["'मुले मैदानावर खेळतात.' या वाक्यातील क्रियापद ओळखा.", "मुले", "मैदानावर", "खेळतात", "वर", 2],
        ["'पुस्तक' या शब्दाचे अनेकवचन कोणते?", "पुस्तक", "पुस्तके", "पुस्तकांना", "पुस्तकाचा", 1],
        ["'आई' या शब्दाचे पुल्लिंगी रूप कोणते?", "वडील", "काका", "आजोबा", "भाऊ", 0],
        ["'कमळ' हे कशाचे नाव आहे?", "फळाचे", "फुलाचे", "पक्षाचे", "भाजीचे", 1],
        ["'तोंडाला पाणी सुटणे' या वाक्प्रचाराचा अर्थ काय?", "खूप राग येणे", "खाण्याची तीव्र इच्छा होणे", "भीती वाटणे", "झोप येणे", 1],
        ["'अति तेथे ___' ही म्हण पूर्ण करा.", "यश", "माती", "पाणी", "सुख", 1],
        ["खालीलपैकी शुद्ध शब्द ओळखा.", "आशीर्वाद", "आशिर्वाद", "आशीरवाद", "अशीर्वाद", 0],
        ["'डोंगर' या शब्दाचा समानार्थी शब्द कोणता?", "नदी", "पर्वत", "समुद्र", "तलाव", 1],
        ["'कष्टाळू शेतकरी शेतात राबतो.' यातील विशेषण कोणते?", "शेतकरी", "शेतात", "कष्टाळू", "राबतो", 2]
      ],
      "गणित": [
        ["45 + 37 = किती?", "72", "82", "85", "79", 1],
        ["90 - 46 = किती?", "44", "46", "54", "34", 0],
        ["8 × 7 = किती?", "54", "56", "64", "49", 1],
        ["72 ÷ 8 = किती?", "7", "8", "9", "6", 2],
        ["4,582 या संख्येतील 5 ची स्थानिक किंमत किती?", "5", "50", "500", "5000", 2],
        ["एका तासात किती मिनिटे असतात?", "30 मिनिटे", "60 मिनिटे", "100 मिनिटे", "24 मिनिटे", 1],
        ["1 मीटर म्हणजे किती सेंटीमीटर?", "10 सेंमी", "50 सेंमी", "100 सेंमी", "1000 सेंमी", 2],
        ["तीन अंकी सर्वात मोठी संख्या कोणती?", "900", "990", "999", "1000", 2],
        ["बाजू 5 सेंमी असलेल्या चौरसाची परिमिती किती?", "15 सेंमी", "20 सेंमी", "25 सेंमी", "10 सेंमी", 1],
        ["100 रुपयांच्या दोन नोटा व 50 रुपयांची एक नोट मिळून किती रुपये?", "200 रुपये", "250 रुपये", "300 रुपये", "150 रुपये", 1],
        ["1 ते 10 मधील सम संख्यांची बेरीज किती?", "25", "30", "20", "35", 1],
        ["अर्धा डझन केळी म्हणजे किती केळी?", "4", "6", "8", "12", 1]
      ],
      "इंग्रजी": [
        ["Choose the correct plural form of 'Book'.", "Bookes", "Books", "Bookies", "Book", 1],
        ["Find the opposite of 'Happy'.", "Glad", "Sad", "Tall", "Fast", 1],
        ["Fill in the blank: 'I ___ a student.'", "am", "is", "are", "be", 0],
        ["Choose the odd word out.", "Red", "Blue", "Green", "Table", 3],
        ["Which letter is silent in the word 'COMB'?", "C", "O", "M", "B", 3],
        ["Select the rhyming word for 'Cat'.", "Dog", "Bat", "Cup", "Sun", 1],
        ["Choose the correct article: '___ egg is on the plate.'", "A", "An", "The", "In", 1],
        ["What is the feminine gender of 'Boy'?", "Man", "Girl", "Woman", "Sister", 1],
        ["Which day comes after Sunday?", "Friday", "Saturday", "Monday", "Tuesday", 2],
        ["Identify the action word: 'Riya sings a sweet song.'", "Riya", "sings", "sweet", "song", 1],
        ["Find the correct spelling of number 12.", "Twleve", "Twelve", "Twelfe", "Twelev", 1],
        ["What do we say when we make a mistake?", "Thank you", "Sorry", "Hello", "Bye", 1]
      ],
      "परिसर अभ्यास": [
        ["आपण श्वास घेण्यासाठी कोणता वायू वापरतो?", "ऑक्सिजन", "कार्बन डायऑक्साइड", "धूर", "पाण्याची वाफ", 0],
        ["सूर्य कोणत्या दिशेस उगवतो?", "पश्चिम", "उत्तर", "पूर्व", "दक्षिण", 2],
        ["झाडे आपले अन्न कोणत्या भागात तयार करतात?", "पानांमध्ये", "फक्त मुळांमध्ये", "फक्त फुलांमध्ये", "फक्त फळांमध्ये", 0],
        ["पाण्याचे मुख्य नैसर्गिक स्रोत कोणते आहे?", "पाऊस", "नळ", "टाकी", "बाटली", 0],
        ["चव ओळखण्यासाठी आपण कोणत्या अवयवाचा वापर करतो?", "डोळे", "नाक", "जीभ", "कान", 2],
        ["ओला कचरा कोणत्या रंगाच्या कचरापेटीत टाकावा?", "हिरव्या", "निळ्या", "लाल", "पिवळ्या", 0],
        ["आठवड्याचे एकूण दिवस किती असतात?", "5", "6", "7", "8", 2],
        ["खालीलपैकी कोणता पाळीव प्राणी आहे?", "वाघ", "सिंह", "गाय", "लांडगा", 2],
        ["पृथ्वीचा उपग्रह कोणता आहे?", "सूर्य", "चंद्र", "मंगळ", "शुक्र", 1],
        ["गरज नसताना दिवे व पंखे कसे ठेवावेत?", "चालू", "बंद", "अर्धे चालू", "वेगवान", 1]
      ],
      "इतिहास": [
        ["छत्रपती शिवाजी महाराजांचा जन्म कोणत्या किल्ल्यावर झाला?", "शिवनेरी", "रायगड", "राजगड", "प्रतापगड", 0],
        ["छत्रपती शिवाजी महाराजांच्या मातोश्रींचे नाव काय होते?", "सईबाई", "जिजाबाई", "सोयराबाई", "उमाबाई", 1],
        ["छत्रपती शिवाजी महाराजांच्या वडिलांचे नाव काय होते?", "शहाजीराजे", "मालोजीराजे", "संभाजीराजे", "विठोजीराजे", 0],
        ["स्वराज्य स्थापनेची प्रतिज्ञा कोणत्या देवालयात घेतली गेली?", "रायरेश्वर", "घृष्णेश्वर", "भीमाशंकर", "त्र्यंबकेश्वर", 0],
        ["शिवरायांनी प्रथम जिंकून स्वराज्याचे तोरण बांधलेला किल्ला कोणता?", "तोरणा", "पन्हाळा", "पुरंदर", "सिंहगड", 0],
        ["स्वराज्याची पहिली राजधानी कोणती होती?", "राजगड", "रायगड", "प्रतापगड", "शिवनेरी", 0],
        ["शिवरायांचा राज्याभिषेक कोणत्या किल्ल्यावर झाला?", "रायगड", "राजगड", "सिंहगड", "पन्हाळा", 0],
        ["'गड आला, पण सिंह गेला' असे शिवराय कोणासाठी म्हणाले?", "तानाजी मालुसरे", "बाजीप्रभू", "मुरारबाजी", "येसाजी कंक", 0],
        ["घोडखिंड लढवणारे स्वामिनिष्ठ वीर कोण होते?", "बाजीप्रभू देशपांडे", "तानाजी मालुसरे", "मुरारबाजी", "फिरंगोजी नरसाळा", 0],
        ["'भारतीय आरमाराचे जनक' म्हणून कोणाला ओळखले जाते?", "छत्रपती शिवाजी महाराज", "शहाजीराजे", "दादाजी कोंडदेव", "लखुजीराव जाधव", 0]
      ]
    };

    // Class 4 Scholarship Paper 1 (25 Qs)
    const PAPER1_SEC1 = "विभाग 1 : प्रथम भाषा (मराठी)";
    const PAPER1_SEC2 = "विभाग 2 : गणित";
    const PAPER1_RAW = [
      [PAPER1_SEC1, "'आकाश' या शब्दाचा समानार्थी शब्द ओळखा.", "नभ", "धरणी", "सागर", "पवन", 0],
      [PAPER1_SEC1, "'उदय' या शब्दाचा विरुद्धार्थी शब्द कोणता?", "प्रकाश", "अस्त", "सकाळ", "तेज", 1],
      [PAPER1_SEC1, "'मुलगी सुंदर गाणे गाते.' यातील विशेषण ओळखा.", "मुलगी", "सुंदर", "गाणे", "गाते", 1],
      [PAPER1_SEC1, "'पाणी' या शब्दासाठी समानार्थी नसलेला शब्द कोणता?", "जल", "नीर", "तोय", "अग्नी", 3],
      [PAPER1_SEC1, "'वाघ' या शब्दाचे स्त्रीलिंगी रूप कोणते?", "वाघीण", "वाघे", "सिंहिण", "गाय", 0],
      [PAPER1_SEC1, "'हातभार लावणे' या वाक्प्रचाराचा अर्थ काय?", "मदत करणे", "मारणे", "भांडण करणे", "पळून जाणे", 0],
      [PAPER1_SEC1, "'अंगणात रांगोळी काढली.' यातील कर्म कोणते?", "अंगणात", "रांगोळी", "काढली", "नाही", 1],
      [PAPER1_SEC1, "गटात न बसणारा शब्द ओळखा : गाय, म्हैस, बकरी, गरुड", "गाय", "म्हैस", "बकरी", "गरुड", 3],
      [PAPER1_SEC1, "'जशी ___ तशी फळे.' ही म्हण पूर्ण करा.", "झाडे", "करणी", "शेती", "माती", 1],
      [PAPER1_SEC1, "'विद्यार्थी' शब्दाचे अनेकवचन ओळखा.", "विद्यार्थी", "विद्यार्थ्याला", "विद्यार्थ्यांचे", "शिक्षक", 0],
      [PAPER1_SEC1, "'राजाने प्रजेला न्याय दिला.' यातील नाम ओळखा.", "न्याय", "दिला", "चांगला", "तो", 0],
      [PAPER1_SEC1, "खालीलपैकी प्रश्नार्थक चिन्ह कोणते?", ".", ",", "?", "!", 2],
      [PAPER1_SEC2, "3,456 या संख्येत 4 चे स्थानिक मूल्य किती?", "4", "40", "400", "4000", 2],
      [PAPER1_SEC2, "250 + 375 = किती?", "525", "625", "600", "575", 1],
      [PAPER1_SEC2, "1000 - 458 = किती?", "542", "552", "642", "442", 0],
      [PAPER1_SEC2, "15 × 12 = किती?", "160", "170", "180", "190", 2],
      [PAPER1_SEC2, "144 ÷ 12 = किती?", "11", "12", "13", "14", 1],
      [PAPER1_SEC2, "एका आयताची लांबी 8 सेंमी व रुंदी 5 सेंमी आहे, तर त्याची परिमिती किती?", "13 सेंमी", "26 सेंमी", "40 सेंमी", "20 सेंमी", 1],
      [PAPER1_SEC2, "1 किलोग्रॅम म्हणजे किती ग्रॅम?", "100 ग्रॅम", "500 ग्रॅम", "1000 ग्रॅम", "10 ग्रॅम", 2],
      [PAPER1_SEC2, "1/2 + 1/2 = किती?", "1/4", "1", "2", "1/2", 1],
      [PAPER1_SEC2, "सर्वात लहान सम मूळ संख्या कोणती?", "1", "2", "3", "4", 1],
      [PAPER1_SEC2, "5 लिटर म्हणजे किती मिलिलिटर?", "500 मिली", "5000 मिली", "50 मिली", "1000 मिली", 1],
      [PAPER1_SEC2, "7 तास म्हणजे किती मिनिटे?", "360", "420", "480", "350", 1],
      [PAPER1_SEC2, "2 डझन केळी म्हणजे किती केळी?", "12", "18", "24", "36", 2],
      [PAPER1_SEC2, "बाजू 6 सेंमी असलेल्या चौरसाचे क्षेत्रफळ किती?", "24 चौ. सेंमी", "36 चौ. सेंमी", "12 चौ. सेंमी", "18 चौ. सेंमी", 1]
    ];
    const PAPER1_QUESTIONS = PAPER1_RAW.map((r, i) => ({
      id: i + 1, unit: r[0], qType: "MCQ", section: r[0],
      q: r[1], opts: [r[2], r[3], r[4], r[5]], ans: r[6],
      exp: `अचूक उत्तर: (${r[6] + 1}) ${r[r[6] + 2]}`, marks: 1
    }));

    // Class 4 Scholarship Paper 2 (75 Qs: 25 English + 50 Intelligence)
    const PAPER2_SEC1 = "विभाग 1 : तृतीय भाषा (इंग्रजी)";
    const PAPER2_SEC2 = "विभाग 2 : बुद्धिमत्ता चाचणी";
    const PAPER2_BASE_ENG = [
      ["Choose the correct plural of 'Child'.", "Childs", "Children", "Childes", "Childrens", 1],
      ["Find the opposite of 'Big'.", "Huge", "Small", "Tall", "Wide", 1],
      ["Fill in the blank: 'She ___ to school daily.'", "go", "goes", "going", "gone", 1],
      ["Which word rhymes with 'Light'?", "Bright", "Cat", "Sun", "Book", 0],
      ["Choose the odd one out: Apple, Mango, Banana, Chair", "Apple", "Mango", "Banana", "Chair", 3]
    ];
    const PAPER2_BASE_IQ = [
      ["संख्या मालिका पूर्ण करा: 2, 4, 6, 8, ?", "9", "10", "11", "12", 1],
      ["गटात न बसणारा शब्द ओळखा: पुणे, मुंबई, नाशिक, भारत", "पुणे", "मुंबई", "नाशिक", "भारत", 3],
      ["एका रांगेत राजू डावीकडून 5 वा व उजवीकडून 5 वा आहे, तर रांगेत एकूण किती मुले?", "8", "9", "10", "11", 1],
      ["3, 6, 9, 12, ? पुढील संख्या कोणती?", "14", "15", "16", "18", 1],
      ["गटात न बसणारी संख्या ओळखा: 4, 9, 16, 20", "4", "9", "16", "20", 3]
    ];
    const PAPER2_QUESTIONS = [];
    for (let i = 0; i < 25; i++) {
      const e = PAPER2_BASE_ENG[i % PAPER2_BASE_ENG.length];
      PAPER2_QUESTIONS.push({
        id: i + 1, unit: PAPER2_SEC1, qType: "MCQ", section: PAPER2_SEC1,
        q: e[0], opts: [e[1], e[2], e[3], e[4]], ans: e[5],
        exp: `अचूक उत्तर: (${e[5] + 1}) ${e[e[5] + 1]}`, marks: 1
      });
    }
    for (let i = 0; i < 50; i++) {
      const q = PAPER2_BASE_IQ[i % PAPER2_BASE_IQ.length];
      PAPER2_QUESTIONS.push({
        id: 26 + i, unit: PAPER2_SEC2, qType: "MCQ", section: PAPER2_SEC2,
        q: q[0], opts: [q[1], q[2], q[3], q[4]], ans: q[5],
        exp: `अचूक उत्तर: (${q[5] + 1}) ${q[q[5] + 1]}`, marks: 1
      });
    }

    // Class 4 Scholarship Paper 1 — PYQ Set 1: Pune ZP Practice Paper 1 (75 Qs: 25 Marathi + 50 Math, 2 marks each = 150 marks)
    const PYQ_P1_SET1_RAW = [
      // विभाग - I : प्रथम भाषा (मराठी) (Q1 to Q25)
      [PAPER1_SEC1, "खालील वाक्यातील विधेय भाग ओळखा: 'गावाबाहेरील जुन्या मंदिराचा कळस सकाळच्या कोवळ्या उन्हात चमकत होता.'", "गावाबाहेरील जुन्या मंदिराचा कळस", "सकाळच्या कोवळ्या उन्हात चमकत होता.", "जुन्या मंदिराचा कळस", "चमकत होता.", 1, "ज्याविषयी बोलले आहे तो उद्देश व उर्वरित भाग 'सकाळच्या कोवळ्या उन्हात चमकत होता.' हा विधेय भाग आहे."],
      [PAPER1_SEC1, "खालील वाक्यातील 'बांध' शब्दाचा योग्य अर्थ ओळखा: 'शेताच्या काठावर असलेला बांध पावसाच्या पाण्याने वाहून गेला.'", "शेताची हद्द दाखवणारी मातीची भिंत", "वस्तू एकत्र बांधण्याची कृती", "शरीराची ठेवण", "डोक्याला बांधायचे फडके", 0, "शेताच्या काठावरचा बांध म्हणजे शेताची हद्द दाखवणारी मातीची भिंत."],
      [PAPER1_SEC1, "पुढीलपैकी उपसर्गघटित शब्द कोणता?", "दुकानदार", "गुणवान", "नाराज", "शेजारी", 2, "'नाराज' = ना + राज (उपसर्ग आधी लागलेला शब्द)."],
      [PAPER1_SEC1, "खालील शब्द शब्दकोशातील क्रमानुसार लावल्यास डावीकडून चौथा शब्द कोणता येईल? औषध, अमृत, इंद्रधनुष्य, उंबरठा, ऐरण, ऋषी", "उंबरठा", "ऋषी", "ऐरण", "औषध", 1, "क्रम: 1. अमृत, 2. इंद्रधनुष्य, 3. उंबरठा, 4. ऋषी, 5. ऐरण, 6. औषध."],
      [PAPER1_SEC1, "पुढीलपैकी 'साहित्यिक आणि त्यांचे टोपणनाव' यांची चुकीची जोडी कोणती?", "कृष्णाजी केशव दामले - केशवसुत", "विष्णू वामन शिरवाडकर - कुसुमाग्रज", "त्र्यंबक बापूजी ठोंबरे - बालकवी", "माणिक सीताराम गोडघाटे - गोविंदाग्रज", 3, "माणिक सीताराम गोडघाटे यांचे टोपणनाव 'ग्रेस' आहे (गोविंदाग्रज हे राम गणेश गडकरी यांचे टोपणनाव)."],
      [PAPER1_SEC1, "खालील वाक्यातील सर्वनाम ओळखा: 'पावसाळा सुरू झाला की आपण छत्री व रेनकोट सोबत ठेवतो.'", "पावसाळा", "आपण", "सोबत", "ठेवतो", 1, "नामाऐवजी वापरलेला 'आपण' हा शब्द सर्वनाम आहे."],
      [PAPER1_SEC1, "पुढीलपैकी जोडशब्द नसलेला पर्याय कोणता?", "शेतीवाडी", "भाजीपाला", "देवघर", "केरकचरा", 2, "'देवघर' हा सामासिक शब्द असून इतर तीन जोडशब्द आहेत."],
      [PAPER1_SEC1, "पुढीलपैकी विरुद्धार्थी शब्दांची अचूक जोडी निवडा.", "कृतज्ञ × कृतघ्न", "आनंद × हर्ष", "प्रामाणिक × इमानी", "अंधार × काळोख", 0, "'कृतज्ञ' (उपकार जाणणारा) × 'कृतघ्न' (उपकार न जाणणारा)."],
      [PAPER1_SEC1, "खालील वाक्यातील विशेषणांची संख्या किती? 'हिरव्यागार जंगलात चार चपळ हरणे स्वच्छंदपणे बागडत होती.'", "एक", "दोन", "तीन", "चार", 2, "हिरव्यागार, चार व चपळ ही एकूण 3 विशेषणे आहेत."],
      [PAPER1_SEC1, "लिंगभेदानुसार चुकीची जोडी पर्यायांतून निवडा.", "वाघ - वाघीण", "मोर - मोरणी", "उंट - सांडणी", "बोकड - शेळी", 1, "'मोर' चे स्त्रीलिंगी रूप 'लांडोर' असते."],
      [PAPER1_SEC1, "'र, प, व, का, उ, स' या अक्षरांपासून तयार होणाऱ्या अर्थपूर्ण शब्दातील कोणत्या क्रमांकांची अक्षरे घेतल्यास 'सहाय्य' या अर्थाचा शब्द तयार होईल?", "5 व्या, 1 ल्या, 3 ऱ्या", "5 व्या, 2 ऱ्या, 4 थ्या, 1 ल्या", "2 ऱ्या, 1 ल्या, 4 थ्या", "6 व्या, 3 ऱ्या, 5 व्या", 1, "मूळ शब्द: 'सरोवर' नव्हे तर 'उपकार' (उ-प-का-र) — अचूक अक्षरक्रम: उ, प, का, र."],
      [PAPER1_SEC1, "'कोणत्याही गोष्टीचा अतिरेक वाईट असतो.' या अर्थाची म्हण ओळखा.", "अति तिथे माती.", "अडला हरी गाढवाचे पाय धरी.", "थेंबे थेंबे तळे साचे.", "नाचता येईना अंगण वाकडे.", 0, "कोणत्याही गोष्टीचा अतिरेक नुकसानकारक असतो = अति तिथे माती."],
      [PAPER1_SEC1, "'जमिनीखालून जाणारा मार्ग' या शब्दसमूहासाठी योग्य शब्द निवडा.", "भुयारी मार्ग", "पाणबुडी मार्ग", "जलमार्ग", "आकाशमार्ग", 0, "जमिनीखालून जाणाऱ्या मार्गाला भुयारी मार्ग म्हणतात."],
      [PAPER1_SEC1, "खालील वाक्याचा अर्थ पूर्ण करणाऱ्या योग्य वाक्प्रचाराचा पर्याय निवडा: 'परीक्षेत पहिला क्रमांक आल्याचे समजताच सुहासचा ___.'", "जीव कासावीस होणे.", "आनंद गगनात न मावणे.", "चेहरा पडणे.", "तोंडचे पाणी पळणे.", 1, "खूप आनंद होणे = आनंद गगनात न मावणे."],
      [PAPER1_SEC1, "उताऱ्यावरून पुढीलपैकी कोणते विधान अयोग्य आहे? (उन्हाळ्याची सुट्टी लागताच सानिका आजी-आजोबांकडे कोकणातील गावी गेली. बागेत आंबा, फणस, चिकू आणि नारळाची झाडे होती. दुपारी आजी कैरीचे पन्हे देत असे व संध्याकाळी ती विटी-दांडू आणि लंगडी खेळत असे.)", "सानिका हिवाळ्याच्या सुट्टीत गावी गेली होती.", "आजोबांच्या बागेत नारळाची झाडे होती.", "आजी सानिकाला कैरीचे पन्हे देत असे.", "सानिका संध्याकाळी लंगडी खेळत असे.", 0, "सानिका उन्हाळ्याच्या सुट्टीत गावी गेली होती, हिवाळ्याच्या नाही."],
      [PAPER1_SEC1, "उताऱ्यानुसार खालीलपैकी कोणता खेळ सानिका खेळत नसे?", "लंगडी", "विटी-दांडू", "खो-खो", "यांपैकी नाही", 2, "सानिका विटी-दांडू व लंगडी खेळत असे, खो-खो खेळत नसे."],
      [PAPER1_SEC1, "'आनंददायी' या शब्दाचा समानार्थी शब्द उताऱ्यात कोणता आला आहे?", "थंडगार", "प्रसन्न", "रंगीबेरंगी", "किलबिलाट", 1, "आनंददायी = प्रसन्न."],
      [PAPER1_SEC1, "कवितेनुसार पाऊस पडल्यावर कशाचा सुगंध दरवळला आहे? ('टपटप थेंब पडती धरणीवर, मातीचा सुगंध दरवळला')", "फुलांचा", "पानांचा", "मातीचा", "तृणपात्यांचा", 2, "पाऊस पडल्यावर मातीचा सुगंध दरवळला."],
      [PAPER1_SEC1, "कवितेतील 'शेतकरी राजा' का सुखावला आहे?", "गार वारा सुटल्यामुळे", "मोर नाचल्यामुळे", "कष्टाचे फळ मिळणार म्हणून", "ओढे वाहू लागल्यामुळे", 2, "कष्टाचे फळ मिळणार म्हणून शेतकरी राजा सुखावला."],
      [PAPER1_SEC1, "'आकाश' या अर्थाचा कोणता शब्द कवितेत आला आहे?", "धरणी", "नभ", "पिसारा", "बहर", 1, "आकाश = नभ."],
      [PAPER1_SEC1, "खालील शब्दांमध्ये रिकाम्या जागी अनुक्रमे कोणती अक्षरे ठेवल्यास सर्व अर्थपूर्ण शब्द तयार होतील? क_ळ, प_ग, स_न, म_र", "म, तं, मा, य", "ल, लं, द, क", "म, लं, द, यू", "ड, तं, ज, घ", 0, "कमळ, पतंग, समान, मयूर."],
      [PAPER1_SEC1, "'फुलांचा ___' रिकाम्या जागी योग्य समूहदर्शक शब्द निवडा.", "जुडगा", "गुच्छ", "घड", "ढीग", 1, "फुलांचा नेहमी 'गुच्छ' असतो."],
      [PAPER1_SEC1, "'अतिशय बुद्धिमान माणूस' या अर्थाचा योग्य आलंकारिक शब्द निवडा.", "उंटावरचा शहाणा", "बृहस्पती", "कुंभकर्ण", "गोगलगाय", 1, "अतिशय बुद्धिमान व्यक्तीला 'बृहस्पती' म्हणतात."],
      [PAPER1_SEC1, "खालील वाक्याचा काळ ओळखा: 'आम्ही उद्या सहलीला जाणार आहोत.'", "वर्तमानकाळ", "भूतकाळ", "भविष्यकाळ", "यांपैकी नाही", 2, "'उद्या जाणार आहोत' हा भविष्यकाळ आहे."],
      [PAPER1_SEC1, "खालील वाक्यात एकूण किती विरामचिन्हे आली आहेत? आई म्हणाली, \"अरे वा! तू तर खूप छान चित्र काढलेस.\"", "तीन", "चार", "पाच", "सहा", 2, "स्वल्पविराम (,), दुहेरी अवतरण सुरुवात (\"), उद्गारचिन्ह (!), पूर्णविराम (.), दुहेरी अवतरण शेवट (\") = 5."],

      // विभाग - II : गणित (Q26 to Q75)
      [PAPER1_SEC2, "खालील संख्या मालिकेत प्रश्नचिन्हाच्या जागी कोणती संख्या येईल? 5, 8, 14, 23, 35, ?", "47", "50", "48", "52", 1, "फरक +3, +6, +9, +12, +15 असा वाढतो → 35 + 15 = 50."],
      [PAPER1_SEC2, "महाराष्ट्र दिन (1 मे) शुक्रवारी असल्यास त्याच महिन्यात खालीलपैकी कोणते वार 5 वेळा येतील?", "शुक्रवार, शनिवार, रविवार", "शनिवार, रविवार, सोमवार", "बुधवार, गुरुवार, शुक्रवार", "रविवार, सोमवार, मंगळवार", 0, "31 दिवसांच्या महिन्यात 1, 2, 3 तारखेचे वार (शुक्र, शनि, रवि) 5 वेळा येतात."],
      [PAPER1_SEC2, "60608, 66008, 66080, 60806 या संख्या चढत्या क्रमाने लावल्यास शेवटून दुसरी संख्या कोणती येईल?", "60806", "66008", "66080", "60608", 1, "चढता क्रम: 60608 < 60806 < 66008 < 66080. शेवटून दुसरी: 66008."],
      [PAPER1_SEC2, "एका दुधाच्या कॅनमध्ये 15 लिटर दूध आहे. त्यातील सव्वा चार लिटर दूध चहासाठी आणि पावणे सहा लिटर दूध खीर बनवण्यासाठी वापरले, तर कॅनमध्ये किती लिटर दूध शिल्लक राहिले?", "5 लिटर", "साडे चार लिटर", "साडे पाच लिटर", "6 लिटर", 0, "4.25 + 5.75 = 10 लिटर वापरले. 15 - 10 = 5 लिटर शिल्लक."],
      [PAPER1_SEC2, "3/8, 7/8, 1/8, 5/8, 4/8 हे अपूर्णांक चढत्या क्रमाने लावल्यास मधोमध कोणता अपूर्णांक येईल?", "3/8", "4/8", "5/8", "7/8", 1, "चढता क्रम: 1/8, 3/8, 4/8, 5/8, 7/8 → मधोमध 4/8."],
      [PAPER1_SEC2, "1 ते 100 या संख्यांमध्ये '0' हा अंक एकूण किती वेळा येतो?", "9", "10", "11", "12", 2, "10, 20, 30, 40, 50, 60, 70, 80, 90 (9 वेळा) + 100 (2 वेळा) = 11 वेळा."],
      [PAPER1_SEC2, "वजाबाकीच्या उदाहरणात ★362 - 247■ = 4515 मध्ये ★ व ■ च्या जागी अनुक्रमे कोणते अंक येतील?", "6, 7", "7, 8", "7, 7", "6, 8", 1, "4515 + 2477 = 6992 नसून एकक स्थानी 12 - 7 = 5 → ■ = 7; हजार स्थानी 7 - 2 = 5/4 → ★ = 7."],
      [PAPER1_SEC2, "दोन आयत एकमेकांना एका कोपऱ्यात जोडले असता तयार होणाऱ्या आकृतीला एकूण किती शिरोबिंदू असतील? (एक शिरोबिंदू सामाईक आहे)", "6", "7", "8", "5", 1, "4 + 4 - 1 = 7 शिरोबिंदू."],
      [PAPER1_SEC2, "दोन अंकी सर्वात लहान सम संख्या आणि दोन अंकी सर्वात मोठी विषम संख्या यांची बेरीज किती?", "109", "108", "110", "99", 0, "10 + 99 = 109."],
      [PAPER1_SEC2, "समभुज त्रिकोणाला जास्तीत जास्त किती सममिती अक्ष काढता येतात?", "1", "2", "3", "असंख्य", 2, "समभुज त्रिकोणाला एकूण 3 सममिती अक्ष असतात."],
      [PAPER1_SEC2, "एका बागेत एका रांगेत 24 झाडे याप्रमाणे 16 रांगा लावल्या व तरीही 9 झाडे शिल्लक राहिली, तर एकूण रोपे किती होती?", "384", "393", "375", "403", 1, "(24 × 16) + 9 = 384 + 9 = 393."],
      [PAPER1_SEC2, "1 ते 50 या संख्यांमध्ये एकूण किती चौरस (वर्ग) संख्या आहेत?", "6", "7", "8", "5", 1, "1, 4, 9, 16, 25, 36, 49 = एकूण 7 वर्ग संख्या."],
      [PAPER1_SEC2, "7, 0, 3, 9, 2 हे अंक एकदाच वापरून तयार होणारी पाच अंकी लहानात लहान संख्या कोणती?", "02379", "20379", "23079", "97320", 1, "सुरुवातीला 0 न घेता लहानात लहान संख्या: 20379."],
      [PAPER1_SEC2, "एका शाळेतील 42 विद्यार्थ्यांनी प्रत्येकी 350 रुपये सहलीसाठी जमा केले. त्यातून 9,500 रुपये बस भाडे दिले, तर इतर खर्चासाठी किती रुपये शिल्लक राहिले?", "5,200 रुपये", "14,700 रुपये", "4,200 रुपये", "6,200 रुपये", 0, "(42 × 350) - 9,500 = 14,700 - 9,500 = 5,200 रुपये."],
      [PAPER1_SEC2, "खालील संख्या आकृतिबंध पूर्ण करा: 12, 24, 48, 96, ?", "182", "192", "144", "196", 1, "प्रत्येक संख्येची दुप्पट: 96 × 2 = 192."],
      [PAPER1_SEC2, "खालीलपैकी कोणता अपूर्णांक 5/7 पेक्षा लहान आहे?", "6/7", "8/7", "4/7", "7/7", 2, "समछेद अपूर्णांकात 4 < 5 म्हणून 4/7 लहान."],
      [PAPER1_SEC2, "एका ग्रंथालयात मराठीची 28,456 पुस्तके व इंग्रजीची 19,785 पुस्तके आहेत, तर एकूण किती पुस्तके आहेत?", "48,241", "47,241", "48,141", "8,671", 0, "28,456 + 19,785 = 48,241."],
      [PAPER1_SEC2, "'7 दशहजार + 5 शतक + 3 एकक' ही संख्या रोहनने 7,503 अशी लिहिली, तर मूळ संख्या व रोहनने लिहिलेली संख्या यांतील फरक किती?", "62,000", "63,000", "0", "62,997", 1, "मूळ संख्या 70,503 - 7,503 = 63,000."],
      [PAPER1_SEC2, "खालील भागाकार पूर्ण करा: 544 ÷ 16 = ?", "34", "36", "24", "44", 0, "16 × 34 = 544."],
      [PAPER1_SEC2, "एका वाहनतळावर 12 रिक्षा (3 चाकी) व काही मोटारी (4 चाकी) उभ्या आहेत. सर्व वाहनांची मिळून एकूण 84 चाके असतील, तर मोटारींची संख्या किती?", "36", "48", "12", "15", 2, "12 रिक्षांची चाके = 36. उरलेली चाके = 84 - 36 = 48. मोटारी = 48 ÷ 4 = 12."],
      [PAPER1_SEC2, "एका शेतकऱ्याने प्रत्येकी 25 किलो वजनाची 18 पोती गहू विकून एकूण 15,750 रुपये मिळवले, तर त्याने 1 किलो गहू किती रुपये दराने विकला?", "30 रुपये", "35 रुपये", "40 रुपये", "25 रुपये", 1, "एकूण गहू = 25 × 18 = 450 किलो. दर = 15,750 ÷ 450 = 35 रुपये/किलो."],
      [PAPER1_SEC2, "चित्रालेखानुसार (प्रमाण: 1 ★ = 15 झाडे) आंबा = 6★, चिकू = 4★, पेरू = 3★, नारळ = 5★. गावात आंबा व पेरू यांची मिळून एकूण किती झाडे आहेत?", "90", "135", "120", "105", 1, "(6 + 3) × 15 = 9 × 15 = 135."],
      [PAPER1_SEC2, "चित्रालेखानुसार (प्रमाण: 1 ★ = 15 झाडे) नारळाच्या (5★) झाडांची संख्या चिकूच्या (4★) झाडांपेक्षा कितीने जास्त आहे?", "1 ने", "15 ने", "30 ने", "45 ने", 1, "(5 - 4) × 15 = 15 झाडांनी जास्त."],
      [PAPER1_SEC2, "चित्रालेखानुसार (प्रमाण: 1 ★ = 15 झाडे) गावातील सर्व प्रकारची (आंबा 6★, चिकू 4★, पेरू 3★, नारळ 5★) मिळून एकूण फळझाडे किती आहेत?", "18", "270", "255", "300", 1, "(6 + 4 + 3 + 5) × 15 = 18 × 15 = 270."],
      [PAPER1_SEC2, "खालीलपैकी सममूल्य अपूर्णांकांची जोडी कोणती?", "2/3 आणि 4/6", "3/4 आणि 4/3", "4/5 आणि 5/7", "2/5 आणि 3/5", 0, "2/3 ला अंश व छेदाने 2 ने गुणल्यास 4/6 मिळतो."],
      [PAPER1_SEC2, "एका चौरसाची बाजू 12 सेमी आहे. त्याचे क्षेत्रफळ एका आयताच्या क्षेत्रफळाएवढे आहे. आयताची लांबी 18 सेमी असल्यास रुंदी किती?", "6 सेमी", "8 सेमी", "9 सेमी", "12 सेमी", 1, "चौरसाचे क्षेत्रफळ = 12×12 = 144. रुंदी = 144 ÷ 18 = 8 सेमी."],
      [PAPER1_SEC2, "एका आयताची लांबी 15 सेमी व रुंदी 9 सेमी असल्यास त्याची परिमिती किती सेमी असेल?", "24 सेमी", "48 सेमी", "135 सेमी", "36 सेमी", 1, "परिमिती = 2 × (15 + 9) = 2 × 24 = 48 सेमी."],
      [PAPER1_SEC2, "एका संख्येला 14 ने भागण्याऐवजी चुकून 7 ने भागले असता भागाकार 24 आला, तर बरोबर भागाकार किती येईल?", "48", "12", "168", "14", 1, "संख्या = 24 × 7 = 168. बरोबर भागाकार = 168 ÷ 14 = 12."],
      [PAPER1_SEC2, "एका शहराची लोकसंख्या 45,678 असून शेजारच्या शहराची लोकसंख्या त्यापेक्षा 12,456 ने जास्त आहे, तर दोन्ही शहरांची एकूण लोकसंख्या किती?", "58,134", "1,03,812", "91,356", "1,02,812", 1, "दुसरे शहर = 58,134. एकूण = 45,678 + 58,134 = 1,03,812."],
      [PAPER1_SEC2, "'अठ्ठ्याहत्तर हजार चारशे एकोणसत्तर' ही संख्या अंकांत कशी लिहाल?", "78479", "78469", "87469", "78459", 1, "78,469."],
      [PAPER1_SEC2, "एका मोटारसायकलची किंमत 84,500 रुपये असून स्कूटरची किंमत 67,850 रुपये आहे, तर मोटारसायकल स्कूटरपेक्षा कितीने महाग आहे?", "16,650 रुपये", "17,650 रुपये", "16,550 रुपये", "1,52,350 रुपये", 0, "84,500 - 67,850 = 16,650 रुपये."],
      [PAPER1_SEC2, "खालीलपैकी अंशाधिक अपूर्णांक कोणता?", "5/8", "3/9", "8/5", "2/7", 2, "ज्याचा अंश छेदापेक्षा मोठा आहे तो अंशाधिक अपूर्णांक: 8/5."],
      [PAPER1_SEC2, "रमेशला शाळेत जाण्यास अर्धा तास, सुरेशला 35 मिनिटे, गणेशला पाऊण तास आणि महेशला 1,200 सेकंद लागतात, तर शाळेत सर्वात लवकर कोण पोहोचेल?", "रमेश", "सुरेश", "गणेश", "महेश", 3, "1,200 सेकंद = 20 मिनिटे, सर्वात कमी वेळ महेशला लागते."],
      [PAPER1_SEC2, "एका वर्तुळाचा व्यास 14 सेमी असल्यास त्याची त्रिज्या किती सेमी असेल?", "28 सेमी", "7 सेमी", "14 सेमी", "3.5 सेमी", 1, "त्रिज्या = व्यास ÷ 2 = 14 ÷ 2 = 7 सेमी."],
      [PAPER1_SEC2, "घड्याळात दुपारचे 3 वाजले असता तासकाटा व मिनिटकाटा यांमध्ये कोणत्या प्रकारचा कोन तयार होतो?", "लघुकोन", "विशालकोन", "काटकोन", "सरळकोन", 2, "3 वाजता 90° म्हणजेच काटकोन तयार होतो."],
      [PAPER1_SEC2, "चौरसाकृती कागदाच्या 6 समान घड्या जोडून बंद डबा तयार केल्यास कोणती त्रिमितीय आकृती तयार होते?", "इष्टिकाचिती", "घन", "दंडगोल", "शंकू", 1, "6 समान चौरसांपासून 'घन' तयार होतो."],
      [PAPER1_SEC2, "एका बसने सकाळी 10:30 वाजता प्रवास सुरू केला व ती 5 तास 45 मिनिटांनी इच्छित स्थळी पोहोचली, तर ती किती वाजता पोहोचली?", "दुपारी 3:15 वाजता", "सायंकाळी 4:15 वाजता", "सायंकाळी 4:45 वाजता", "दुपारी 3:45 वाजता", 1, "10:30 + 5:45 = 16:15 म्हणजेच सायंकाळी 4:15 वाजता."],
      [PAPER1_SEC2, "राजूकडे 100 रुपये, 50 रुपये व 20 रुपये दराच्या समान नोटा आहेत. त्याच्याकडे एकूण 850 रुपये असल्यास प्रत्येक दराच्या किती नोटा आहेत?", "5", "15", "10", "4", 0, "100+50+20 = 170 रुपये प्रति संच. 850 ÷ 170 = 5 नोटा."],
      [PAPER1_SEC2, "3 रिम कागद म्हणजे एकूण किती दस्ते कागद?", "60 दस्ते", "72 दस्ते", "30 दस्ते", "48 दस्ते", 0, "1 रिम = 20 दस्ते → 3 × 20 = 60 दस्ते."],
      [PAPER1_SEC2, "इष्टिकाचितीला एकूण किती पृष्ठे, कडा व शिरोबिंदू असतात? (अनुक्रमे सांगा)", "6, 12, 8", "8, 12, 6", "6, 8, 12", "12, 6, 8", 0, "पृष्ठे: 6, कडा: 12, शिरोबिंदू: 8."],
      [PAPER1_SEC2, "खालील संख्या श्रेणीतील पुढील पद ओळखा: (2, 5), (4, 10), (8, 20), (16, 40), ?", "(32, 60)", "(24, 80)", "(32, 80)", "(30, 80)", 2, "प्रत्येक संख्येची दुप्पट: (32, 80)."],
      [PAPER1_SEC2, "गांधी जयंती (2 ऑक्टोबर) शुक्रवारी असल्यास त्याच वर्षी नाताळ (25 डिसेंबर) कोणत्या वारी येईल?", "शुक्रवार", "शनिवार", "रविवार", "गुरुवार", 0, "2 ऑक्टोबर ते 25 डिसेंबर = 84 दिवस (7 ने पूर्ण भाग) → शुक्रवार."],
      [PAPER1_SEC2, "3 पूर्णांक 2/5 या पूर्णांकयुक्त अपूर्णांकाचे अंशाधिक अपूर्णांकातील रूपांतर कोणते?", "17/5", "15/5", "13/5", "14/5", 0, "(3 × 5 + 2) / 5 = 17/5."],
      [PAPER1_SEC2, "दोन पूर्ण सफरचंद आणि एका सफरचंदाचा पाऊण भाग मिळून किती सफरचंद होतील?", "सव्वा दोन", "अडीच", "पावणे तीन", "सव्वा तीन", 2, "2 + 3/4 = पावणे तीन."],
      [PAPER1_SEC2, "एका टाकीत 20 लिटर पाणी मावते. त्यातून अडीच लिटरच्या 4 बादल्या पाणी भरून घेतले, तर टाकीत किती लिटर पाणी शिल्लक राहील?", "10 लिटर", "15 लिटर", "12.5 लिटर", "7.5 लिटर", 0, "2.5 × 4 = 10 लिटर काढले. 20 - 10 = 10 लिटर शिल्लक."],
      [PAPER1_SEC2, "अक्षरमालिकेतील पुढील गट ओळखा: AB, DE, GH, JK, ?", "KL", "MN", "NO", "LM", 1, "एक अक्षर सोडून: MN."],
      [PAPER1_SEC2, "1 ते 100 मधील सर्वात लहान दोन अंकी मूळ संख्या आणि सर्वात मोठी दोन अंकी मूळ संख्या यांची बेरीज किती?", "108", "100", "99", "110", 0, "11 + 97 = 108."],
      [PAPER1_SEC2, "1 किलोग्रॅम 500 ग्रॅम साखरेचे प्रत्येकी 250 ग्रॅम वजनाचे किती पुडे तयार होतील?", "4", "5", "6", "8", 2, "1500 ÷ 250 = 6 पुडे."],
      [PAPER1_SEC2, "अमिताने प्रत्येकी 125 रुपयांचे 3 ड्रेस विकत घेतले व दुकानदाराला 500 रुपयांची एक नोट दिली. उरलेले पैसे 25 रुपयांच्या नोटांच्या स्वरूपात दिले, तर किती नोटा मिळाल्या?", "4", "5", "6", "3", 1, "खर्च = 375, उरले = 125 रुपये. 125 ÷ 25 = 5 नोटा."],
      [PAPER1_SEC2, "खालीलपैकी कोणत्या त्रिमितीय आकाराला एकही कोपरा (शिरोबिंदू) नसतो, पण 2 वर्तुळाकार कडा असतात?", "शंकू", "गोल", "दंडगोल", "घन", 2, "दंडगोलाला (Cylinder) शिरोबिंदू नसतो व 2 वर्तुळाकार कडा असतात."]
    ];

    const PYQ_P1_PASSAGE_15_17 = `उन्हाळ्याची सुट्टी लागताच सानिका आपल्या आजी-आजोबांकडे कोकणातील गावी गेली. आजोबांच्या परसबागेत आंबा, फणस, चिकू आणि नारळाची अनेक झाडे होती. रोज सकाळी सानिका आजोबांसोबत बागेत जाऊन झाडांना पाणी घालत असे. झाडांवर बसलेल्या रंगीबेरंगी पक्ष्यांचा किलबिलाट ऐकून तिला खूप प्रसन्न वाटे. दुपारी आजी तिला कैरीचे थंडगार पन्हे प्यायला देत असे. संध्याकाळी गावातील मित्रमैत्रिणींसोबत ती विटी-दांडू आणि लंगडी खेळत असे.`;

    const PYQ_P1_POEM_18_20 = `आला आला पावसाळा, नभ काळे दाटून आले ।
गार वारा सुटला सवे, मोर पिसारा फुलवून नाचले ।।
टपटप थेंब पडती धरणीवर, मातीचा सुगंध दरवळला ।
हिरव्यागार तृणपात्यांवर, आनंदाचा बहर फुलला ।।
ओढे-नाले वाहू लागले, शेतकरी राजा सुखावला ।
कष्टाचे फळ मिळणार म्हणून, नवा उत्साह अंगी संचारला ।।`;

    const PYQ_P1_PICTOGRAPH_47_49 = `एका गावातील विविध फळझाडांची संख्या खालीलप्रमाणे आहे (प्रमाण: १ चिन्ह ★ = १५ झाडे):
• आंबा : ★ ★ ★ ★ ★ ★  (६ चिन्हे)
• चिकू : ★ ★ ★ ★  (४ चिन्हे)
• पेरू : ★ ★ ★  (३ चिन्हे)
• नारळ : ★ ★ ★ ★ ★  (५ चिन्हे)`;

    const PYQ_P1_SET1_QUESTIONS = PYQ_P1_SET1_RAW.map((r, i) => {
      const qNum = i + 1;
      const obj = {
        id: qNum, unit: r[0], qType: "MCQ", section: r[0],
        q: r[1], opts: [r[2], r[3], r[4], r[5]], ans: r[6], exp: r[7], marks: 2
      };
      if (qNum >= 15 && qNum <= 17) {
        obj.passageTitle = "प्रश्न क्र. १५ ते १७ साठी सूचना : खालील उतारा काळजीपूर्वक वाचून उत्तरे निवडा.";
        obj.passageText = PYQ_P1_PASSAGE_15_17;
      } else if (qNum >= 18 && qNum <= 20) {
        obj.passageTitle = "प्रश्न क्र. १८ ते २० साठी सूचना : खालील कविता वाचून विचारलेल्या प्रश्नांची उत्तरे निवडा.";
        obj.passageText = PYQ_P1_POEM_18_20;
      } else if (qNum >= 47 && qNum <= 49) {
        obj.passageTitle = "प्रश्न क्र. ४७ ते ४९ साठी सूचना : खालील चित्रालेख वाचून उत्तरे द्या.";
        obj.passageText = PYQ_P1_PICTOGRAPH_47_49;
      }
      return obj;
    });

    // Stacked Scholarship Practice Paper Sets (append new sets below easily)
    const SCHOLARSHIP_PAPER_SETS = {
      "शिष्यवृत्ती पेपर एक": [
        {
          id: "p1-pyq1",
          title: "PYQ संच १ : पुणे जि.प. सराव प्रश्नपत्रिका क्र. १ (मराठी व गणित • ७५ प्रश्न)",
          subtitle: "एकूण गुण: १५० • वेळ: ९० मिनिटे • विभाग I: प्रथम भाषा मराठी (२५) व विभाग II: गणित (५०)",
          marksPerQ: 2,
          questions: PYQ_P1_SET1_QUESTIONS
        },
        {
          id: "p1-set1",
          title: "सराव प्रश्नपत्रिका संच २ (२५ प्रश्न)",
          subtitle: "प्रथम भाषा (मराठी) व गणित",
          marksPerQ: 1,
          questions: PAPER1_QUESTIONS
        }
        // नवीन संच (संच ३, संच ४ ...) पुढे येथे सहज जोडता येतील.
      ],
      "शिष्यवृत्ती पेपर दोन": [
        {
          id: "p2-set1",
          title: "सराव प्रश्नपत्रिका संच १ (७५ प्रश्न)",
          subtitle: "तृतीय भाषा (इंग्रजी) व बुद्धिमत्ता चाचणी",
          marksPerQ: 1,
          questions: PAPER2_QUESTIONS
        }
        // नवीन संच (संच २, संच ३ ...) पुढे येथे सहज जोडता येतील.
      ]
    };

    // -------------------------------------------------------------------------
    // CLASS 4th MATH (14 Units × 22–25 Diagram-Rich MCQs = 320+ Questions)
    // -------------------------------------------------------------------------
    const MATH_UNITS = [
      "घटक 1 : संख्यांशी खेळू या",
      "घटक 2 : आकारांची गंमत भारी",
      "घटक 3 : बेरीज व वजाबाकी",
      "घटक 4 : अपूर्णांक",
      "घटक 5 : लांबी व वजन",
      "घटक 6 : माहितीचे व्यवस्थापन",
      "घटक 7 : नजरी नकाशा",
      "घटक 8 : गुणाकार",
      "घटक 9 : भागाकार",
      "घटक 10 : सममिती",
      "घटक 11 : परिमिती व क्षेत्रफळ",
      "घटक 12 : आकारमान व धारकता",
      "घटक 13 : कालमापन",
      "घटक 14 : आकृतिबंध"
    ];

    // Helper: Crisp SVG Generators for Class 4 Math
    function svgAngle(deg, label) {
      const rad = (deg * Math.PI) / 180;
      const x2 = 40 + 62 * Math.cos(-rad);
      const y2 = 75 + 62 * Math.sin(-rad);
      const isRight = deg === 90;
      const arc = isRight
        ? `<path d="M55,75 L55,60 L40,60" fill="none" stroke="#d97706" stroke-width="2"/>`
        : `<path d="M62,75 A22,22 0 0,0 ${40 + 22 * Math.cos(-rad)},${75 + 22 * Math.sin(-rad)}" fill="none" stroke="#d97706" stroke-width="2.2"/>`;
      return `<svg viewBox="0 0 140 95" class="w-40 h-24"><line x1="40" y1="75" x2="115" y2="75" stroke="#1e3a8a" stroke-width="3" stroke-linecap="round"/><line x1="40" y1="75" x2="${x2.toFixed(1)}" y2="${y2.toFixed(1)}" stroke="#1e3a8a" stroke-width="3" stroke-linecap="round"/>${arc}<circle cx="40" cy="75" r="3" fill="#dc2626"/>${label ? `<text x="70" y="92" text-anchor="middle" font-size="11" font-weight="700" fill="#334155">${label}</text>` : ""}</svg>`;
    }

    function svgFractionCircle(total, shaded, color = "#2563eb") {
      const r = 34, cx = 45, cy = 45;
      let slices = "";
      for (let i = 0; i < total; i++) {
        const a1 = (i * 2 * Math.PI) / total - Math.PI / 2;
        const a2 = ((i + 1) * 2 * Math.PI) / total - Math.PI / 2;
        const x1 = cx + r * Math.cos(a1), y1 = cy + r * Math.sin(a1);
        const x2 = cx + r * Math.cos(a2), y2 = cy + r * Math.sin(a2);
        const large = (2 * Math.PI) / total > Math.PI ? 1 : 0;
        const fill = i < shaded ? color : "#f1f5f9";
        slices += `<path d="M${cx},${cy} L${x1.toFixed(1)},${y1.toFixed(1)} A${r},${r} 0 ${large},1 ${x2.toFixed(1)},${y2.toFixed(1)} Z" fill="${fill}" stroke="#1e293b" stroke-width="1.8"/>`;
      }
      return `<svg viewBox="0 0 90 90" class="w-24 h-24">${slices}</svg>`;
    }

    function svgFractionBar(total, shaded, color = "#f59e0b") {
      const w = 160 / total;
      let rects = "";
      for (let i = 0; i < total; i++) {
        rects += `<rect x="${10 + i * w}" y="16" width="${w}" height="28" fill="${i < shaded ? color : "#f8fafc"}" stroke="#1e293b" stroke-width="1.8"/>`;
      }
      return `<svg viewBox="0 0 180 60" class="w-48 h-16">${rects}</svg>`;
    }

    function svgClock(hr, min) {
      const minAng = (min * 6 - 90) * Math.PI / 180;
      const hrAng = (((hr % 12) + min / 60) * 30 - 90) * Math.PI / 180;
      let ticks = "";
      for (let i = 1; i <= 12; i++) {
        const a = (i * 30 - 90) * Math.PI / 180;
        ticks += `<text x="${(50 + 34 * Math.cos(a)).toFixed(1)}" y="${(54 + 34 * Math.sin(a)).toFixed(1)}" text-anchor="middle" font-size="9" font-weight="700" fill="#1e293b">${i}</text>`;
      }
      return `<svg viewBox="0 0 100 100" class="w-28 h-28"><circle cx="50" cy="50" r="44" fill="#fff" stroke="#1e3a8a" stroke-width="3.5"/>${ticks}<line x1="50" y1="50" x2="${(50 + 21 * Math.cos(hrAng)).toFixed(1)}" y2="${(50 + 21 * Math.sin(hrAng)).toFixed(1)}" stroke="#0f172a" stroke-width="3.5" stroke-linecap="round"/><line x1="50" y1="50" x2="${(50 + 30 * Math.cos(minAng)).toFixed(1)}" y2="${(50 + 30 * Math.sin(minAng)).toFixed(1)}" stroke="#dc2626" stroke-width="2.2" stroke-linecap="round"/><circle cx="50" cy="50" r="3.5" fill="#f59e0b"/></svg>`;
    }

    function svgPolygon(type, labels) {
      if (type === "rect") {
        return `<svg viewBox="0 0 180 100" class="w-44 h-24"><rect x="30" y="20" width="120" height="60" fill="#dbeafe" stroke="#1e3a8a" stroke-width="2.5"/><text x="90" y="14" text-anchor="middle" font-size="11" font-weight="700" fill="#1e3a8a">${labels[0]}</text><text x="90" y="94" text-anchor="middle" font-size="11" font-weight="700" fill="#1e3a8a">${labels[0]}</text><text x="14" y="54" text-anchor="middle" font-size="11" font-weight="700" fill="#1e3a8a">${labels[1]}</text><text x="166" y="54" text-anchor="middle" font-size="11" font-weight="700" fill="#1e3a8a">${labels[1]}</text></svg>`;
      }
      if (type === "square") {
        return `<svg viewBox="0 0 120 110" class="w-32 h-24"><rect x="25" y="18" width="70" height="70" fill="#fef3c7" stroke="#b45309" stroke-width="2.5"/><text x="60" y="12" text-anchor="middle" font-size="11" font-weight="700" fill="#92400e">${labels[0]}</text><text x="60" y="102" text-anchor="middle" font-size="11" font-weight="700" fill="#92400e">${labels[0]}</text></svg>`;
      }
      return `<svg viewBox="0 0 150 100" class="w-40 h-24"><polygon points="75,15 25,82 125,82" fill="#dcfce7" stroke="#15803d" stroke-width="2.5"/><text x="40" y="48" font-size="11" font-weight="700" fill="#166534">${labels[0]}</text><text x="110" y="48" font-size="11" font-weight="700" fill="#166534">${labels[1]}</text><text x="75" y="96" text-anchor="middle" font-size="11" font-weight="700" fill="#166534">${labels[2]}</text></svg>`;
    }

    function svgRuler(cmVal) {
      let ticks = "";
      for (let i = 0; i <= 8; i++) {
        const x = 15 + i * 20;
        ticks += `<line x1="${x}" y1="30" x2="${x}" y2="48" stroke="#0f172a" stroke-width="1.5"/><text x="${x}" y="60" text-anchor="middle" font-size="9" font-weight="700" fill="#0f172a">${i}</text>`;
      }
      const len = cmVal * 20;
      return `<svg viewBox="0 0 190 70" class="w-56 h-20"><rect x="15" y="12" width="${len}" height="12" rx="3" fill="#f59e0b" stroke="#92400e" stroke-width="1.5"/><rect x="10" y="30" width="170" height="35" rx="3" fill="#e0f2fe" stroke="#0284c7" stroke-width="1.5"/>${ticks}</svg>`;
    }

    function svgPictograph(rows, scaleLabel) {
      let body = rows.map((r, i) => {
        const y = 26 + i * 24;
        const icons = "★".repeat(r[1]);
        return `<text x="10" y="${y}" font-size="11" font-weight="700" fill="#1e293b">${r[0]}</text><text x="82" y="${y}" font-size="13" fill="#d97706" letter-spacing="3">${icons}</text>`;
      }).join("");
      return `<svg viewBox="0 0 210 ${36 + rows.length * 24}" class="w-60 h-auto"><rect x="2" y="2" width="206" height="${32 + rows.length * 24}" rx="8" fill="#fff" stroke="#cbd5e1" stroke-width="1.5"/><text x="105" y="15" text-anchor="middle" font-size="9.5" font-weight="700" fill="#1e3a8a">${scaleLabel}</text><line x1="2" y1="19" x2="208" y2="19" stroke="#cbd5e1" stroke-width="1"/>${body}</svg>`;
    }

    function svgGrid3x3() {
      return `<svg viewBox="0 0 150 130" class="w-40 h-32">
        <rect x="25" y="10" width="96" height="96" fill="#fff" stroke="#1e3a8a" stroke-width="2"/>
        <line x1="57" y1="10" x2="57" y2="106" stroke="#64748b" stroke-width="1.2"/>
        <line x1="89" y1="10" x2="89" y2="106" stroke="#64748b" stroke-width="1.2"/>
        <line x1="25" y1="42" x2="121" y2="42" stroke="#64748b" stroke-width="1.2"/>
        <line x1="25" y1="74" x2="121" y2="74" stroke="#64748b" stroke-width="1.2"/>
        <text x="41" y="30" text-anchor="middle" font-size="16">🚗</text>
        <text x="105" y="30" text-anchor="middle" font-size="16">🌳</text>
        <text x="73" y="62" text-anchor="middle" font-size="16">🏠</text>
        <text x="105" y="94" text-anchor="middle" font-size="16">⭐</text>
        <text x="41" y="120" text-anchor="middle" font-size="10" font-weight="700" fill="#1e3a8a">अ</text>
        <text x="73" y="120" text-anchor="middle" font-size="10" font-weight="700" fill="#1e3a8a">ब</text>
        <text x="105" y="120" text-anchor="middle" font-size="10" font-weight="700" fill="#1e3a8a">क</text>
        <text x="14" y="30" text-anchor="middle" font-size="10" font-weight="700" fill="#1e3a8a">3</text>
        <text x="14" y="62" text-anchor="middle" font-size="10" font-weight="700" fill="#1e3a8a">2</text>
        <text x="14" y="94" text-anchor="middle" font-size="10" font-weight="700" fill="#1e3a8a">1</text>
      </svg>`;
    }

    function svgSymmetry(shape) {
      if (shape === "square") return `<svg viewBox="0 0 100 90" class="w-28 h-24"><rect x="20" y="15" width="60" height="60" fill="#dbeafe" stroke="#1e3a8a" stroke-width="2"/><line x1="50" y1="8" x2="50" y2="82" stroke="#dc2626" stroke-dasharray="4 3" stroke-width="2"/><line x1="12" y1="45" x2="88" y2="45" stroke="#dc2626" stroke-dasharray="4 3" stroke-width="2"/><line x1="15" y1="10" x2="85" y2="80" stroke="#16a34a" stroke-dasharray="4 3" stroke-width="1.8"/><line x1="85" y1="10" x2="15" y2="80" stroke="#16a34a" stroke-dasharray="4 3" stroke-width="1.8"/></svg>`;
      return `<svg viewBox="0 0 100 90" class="w-28 h-24"><polygon points="50,12 18,75 82,75" fill="#fef3c7" stroke="#b45309" stroke-width="2"/><line x1="50" y1="6" x2="50" y2="82" stroke="#dc2626" stroke-dasharray="4 3" stroke-width="2"/></svg>`;
    }

    function svgAreaGrid(rows, cols, color = "#60a5fa") {
      let cells = "";
      for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
          cells += `<rect x="${15 + c * 22}" y="${12 + r * 22}" width="22" height="22" fill="${color}" fill-opacity="0.35" stroke="#1e3a8a" stroke-width="1.5"/>`;
        }
      }
      return `<svg viewBox="0 0 ${30 + cols * 22} ${24 + rows * 22}" class="w-40 h-auto">${cells}</svg>`;
    }

    const MATH_CLASS4_BANK = [];
    (function buildMathBank() {
      let seq = 1;
      const add = (unit, q, opts, ans, svg = "") => {
        MATH_CLASS4_BANK.push({ id: seq++, unit, qType: "MCQ", section: unit, q, opts, ans, svg, exp: `अचूक उत्तर: (${ans + 1}) ${opts[ans]}` });
      };

      // Unit 1: संख्यांशी खेळू या (22 Qs)
      const u1 = MATH_UNITS[0];
      const u1List = [
        ["999 + 1 = किती?", ["100", "1000", "1001", "9990"], 1],
        ["तीन अंकी सर्वात मोठी संख्या कोणती?", ["900", "990", "999", "1000"], 2],
        ["चार अंकी सर्वात लहान संख्या कोणती?", ["1000", "1001", "9999", "1111"], 0],
        ["'सात हजार सत्तावीस' ही संख्या अंकांत कशी लिहाल?", ["727", "7027", "7207", "70027"], 1],
        ["4523 या संख्येचे विस्तारित रूप कोणते?", ["4000+500+20+3", "400+50+23", "4000+50+20+3", "4000+500+2+3"], 0],
        ["9392 मधील अधोरेखित नसलेल्या हजार स्थानाच्या 9 ची स्थानिक किंमत किती?", ["9", "90", "900", "9000"], 3],
        ["4708 या संख्येतील '0' ची स्थानिक किंमत किती?", ["0", "10", "100", "1000"], 0],
        ["3083 च्या लगतची पुढची संख्या कोणती?", ["3082", "3084", "3090", "3100"], 1],
        ["5700 च्या लगतची मागची संख्या कोणती?", ["5699", "5701", "5600", "5690"], 0],
        ["6381 आणि 6391 यांमध्ये लहान संख्या कोणती?", ["6381", "6391", "दोन्ही समान", "सांगता येत नाही"], 0],
        ["7864 व 7861 यांमध्ये योग्य चिन्ह कोणते?", ["<", ">", "=", "+"], 1],
        ["2, 3, 4, 1 हे अंक एकदाच वापरून तयार होणारी सर्वात मोठी चार अंकी संख्या कोणती?", ["4321", "1234", "4231", "3421"], 0],
        ["2, 3, 4, 1 हे अंक एकदाच वापरून तयार होणारी सर्वात लहान संख्या कोणती?", ["1234", "1324", "4321", "1423"], 0],
        ["10 शतक म्हणजे किती?", ["100", "1000", "10000", "500"], 1],
        ["100 दशक म्हणजे किती?", ["100", "1000", "10", "500"], 1],
        ["खालीलपैकी सम संख्या कोणती?", ["67", "63", "88", "51"], 2],
        ["खालीलपैकी विषम संख्या कोणती?", ["36", "30", "44", "69"], 3],
        ["ज्या संख्येला 2 ने भागल्यास बाकी 0 उरते, तिला काय म्हणतात?", ["सम संख्या", "विषम संख्या", "मूळ संख्या", "अपूर्णांक"], 0],
        ["सम संख्येच्या एकक स्थानी कोणते अंक असतात?", ["1,3,5,7,9", "0,2,4,6,8", "फक्त 5", "फक्त 9"], 1],
        ["कळसूबाई शिखराची उंची 1646 मी आहे. ही संख्या सम आहे की विषम?", ["सम", "विषम", "दोन्ही", "नाही"], 0],
        ["'शून्याचा' शोध कोणत्या देशाने लावला?", ["भारत", "जपान", "इंग्लंड", "चीन"], 0],
        ["4005, 3005, 7005 यांचा चढता क्रम कोणता?", ["3005, 4005, 7005", "7005, 4005, 3005", "4005, 3005, 7005", "3005, 7005, 4005"], 0]
      ];
      u1List.forEach(r => add(u1, r[0], r[1], r[2]));

      // Unit 2: आकारांची गंमत भारी (22 Qs with SVGs)
      const u2 = MATH_UNITS[1];
      const u2List = [
        ["दिलेल्या आकृतीतील कोनाचा प्रकार ओळखा.", ["लघुकोन", "काटकोन", "विशालकोन", "सरळकोन"], 1, svgAngle(90, "काटकोन")],
        ["दिलेल्या आकृतीतील कोनाचा प्रकार कोणता?", ["काटकोन", "लघुकोन", "विशालकोन", "प्रवृत्त कोन"], 1, svgAngle(50, "")],
        ["चौरस कोपऱ्यापेक्षा मोठ्या कोनास काय म्हणतात?", ["लघुकोन", "काटकोन", "विशालकोन", "शून्यकोन"], 2, svgAngle(130, "")],
        ["ज्या ठिकाणी दोन रेषा एकमेकांना मिळतात, तेथे काय तयार होते?", ["वर्तुळ", "कोन", "घन", "रेषा"], 1],
        ["चौरसाची आकृती पाहून त्याच्या बाजूंची संख्या सांगा.", ["2", "3", "4", "5"], 2, svgPolygon("square", ["बाजू"])],
        ["आयताला एकूण किती काटकोन असतात?", ["2", "3", "4", "6"], 2, svgPolygon("rect", ["लांबी", "रुंदी"])],
        ["आयताच्या समोरासमोरील बाजू कशा असतात?", ["समान लांबीच्या", "असमान", "तिरक्या", "वक्र"], 0, svgPolygon("rect", ["समान", "समान"])],
        ["त्रिकोणाला एकूण किती शिरोबिंदू असतात?", ["2", "3", "4", "5"], 1, svgPolygon("tri", ["अ", "ब", "क"])],
        ["त्रिकोणाला एकूण किती बाजू व कोन असतात?", ["2", "3", "4", "6"], 1, svgPolygon("tri", ["अ", "ब", "क"])],
        ["चौरसाच्या चारही बाजू कशा असतात?", ["असमान", "समान लांबीच्या", "तिरक्या", "गोल"], 1, svgPolygon("square", ["4 सेंमी"])],
        ["'L' या इंग्रजी अक्षरात कोणता कोन तयार होतो?", ["लघुकोन", "काटकोन", "विशालकोन", "नाही"], 1, svgAngle(90, "L")],
        ["'V' या अक्षरात कोणता कोन तयार होतो?", ["लघुकोन", "काटकोन", "विशालकोन", "नाही"], 0, svgAngle(45, "V")],
        ["द्विमितीय आकाराला किती पृष्ठभाग असतात?", ["1", "2", "4", "6"], 0],
        ["सर्व चितींची उभी पृष्ठे कोणत्या आकाराची असतात?", ["त्रिकोणी", "आयताकृती", "वर्तुळाकार", "पंचकोनी"], 1],
        ["सूचीची उभी पृष्ठे कोणत्या आकाराची असतात?", ["आयताकृती", "त्रिकोणी", "चौरसाकृती", "गोलाकार"], 1],
        ["घनाला (चौरसाकृती चिती) एकूण किती पृष्ठे असतात?", ["4", "6", "8", "12"], 1],
        ["घनाला एकूण किती कडा असतात?", ["6", "8", "12", "10"], 2],
        ["घनाला एकूण किती शिरोबिंदू असतात?", ["4", "6", "8", "12"], 2],
        ["कंपासच्या साहाय्याने कोणती आकृती अचूक काढतात?", ["त्रिकोण", "वर्तुळ", "चौरस", "आयत"], 1],
        ["एकच केंद्र असणाऱ्या अनेक वर्तुळांना काय म्हणतात?", ["समकेंद्री वर्तुळे", "समान कोन", "चौरस", "चिती"], 0],
        ["घड्याळात 3 वाजता कोणता कोन तयार होतो?", ["लघुकोन", "काटकोन", "विशालकोन", "नाही"], 1, svgClock(3, 0)],
        ["चौरसाकृती सूचीला (पिरॅमिड) किती शिरोबिंदू असतात?", ["4", "5", "6", "8"], 1]
      ];
      u2List.forEach(r => add(u2, r[0], r[1], r[2], r[3] || ""));

      // Unit 3: बेरीज व वजाबाकी (22 Qs)
      const u3 = MATH_UNITS[2];
      const u3List = [
        ["3264 + 3135 = किती?", ["6399", "6499", "6299", "6389"], 0],
        ["3547 + 2695 = किती?", ["6242", "6142", "6232", "5242"], 0],
        ["8754 + 1235 = किती?", ["9889", "9989", "9999", "9899"], 1],
        ["9850 - 8430 = किती?", ["1320", "1420", "1520", "1400"], 1],
        ["7436 - 3765 = किती?", ["3671", "3771", "3571", "4671"], 0],
        ["5487 - 2165 = किती?", ["3322", "3222", "3312", "3422"], 0],
        ["6890 - 4570 = किती?", ["2320", "2220", "2420", "2300"], 0],
        ["'कापरेकर स्थिरांक' म्हणून कोणती चार अंकी संख्या प्रसिद्ध आहे?", ["495", "1089", "6174", "1729"], 2],
        ["तीन अंकी कापरेकर स्थिरांक कोणता?", ["495", "6174", "999", "100"], 0],
        ["100 च्या संख्याबंधात 47 + ___ = 100?", ["53", "63", "43", "57"], 0],
        ["63 + ___ = 100?", ["27", "37", "47", "33"], 1],
        ["58 + ___ = 100?", ["32", "42", "52", "48"], 1],
        ["39 + ___ = 100?", ["51", "61", "71", "69"], 1],
        ["एका कारखान्यात पहिल्या दिवशी 2354 व दुसऱ्या दिवशी 2123 खेळणी तयार झाली. एकूण खेळणी?", ["4477", "4377", "4467", "4577"], 0],
        ["गावात 5134 पुरुष व 4765 स्त्रिया आहेत. एकूण लोकसंख्या?", ["9899", "9999", "9799", "9889"], 0],
        ["सहलीसाठी 9990 रुपये जमा झाले, 8870 खर्च झाले. किती शिल्लक?", ["1120", "1020", "1220", "1100"], 0],
        ["कांचनगंगा (8586 मी) व कळसूबाई (1646 मी) यांच्या उंचीतील फरक?", ["6940 मी", "6840 मी", "7040 मी", "6900 मी"], 0],
        ["6724 + ___ = 9867?", ["3143", "3043", "3243", "3133"], 0],
        ["470 + 499 = किती?", ["969", "959", "979", "949"], 0],
        ["649 + 225 = किती?", ["874", "864", "884", "854"], 0],
        ["दत्तात्रय रामचंद्र कापरेकर यांचा जन्म कोठे झाला?", ["डहाणू", "पुणे", "मुंबई", "नागपूर"], 0],
        ["8000 - 1 = किती?", ["7999", "7990", "7099", "8001"], 0]
      ];
      u3List.forEach(r => add(u3, r[0], r[1], r[2]));

      // Unit 4: अपूर्णांक (22 Qs with SVGs)
      const u4 = MATH_UNITS[3];
      const u4List = [
        ["आकृतीतील रंगवलेला भाग अपूर्णांकात किती आहे?", ["1/4", "1/2", "3/4", "2/3"], 0, svgFractionCircle(4, 1)],
        ["आकृतीतील छायांकित भाग कोणता अपूर्णांक दर्शवतो?", ["1/4", "1/2", "3/4", "1"], 1, svgFractionCircle(2, 1, "#f59e0b")],
        ["आकृतीतील रंगवलेला भाग अपूर्णांकात किती आहे?", ["1/4", "2/4", "3/4", "4/4"], 2, svgFractionCircle(4, 3, "#10b981")],
        ["पट्टीतील रंगवलेला भाग ओळखा.", ["1/5", "2/5", "3/5", "4/5"], 1, svgFractionBar(5, 2, "#3b82f6")],
        ["पट्टीतील रंगवलेला भाग किती आहे?", ["2/6", "3/6", "4/6", "5/6"], 2, svgFractionBar(6, 4, "#f59e0b")],
        ["एक पूर्ण व एक पाव (1 1/4) ला व्यवहारात काय म्हणतात?", ["दीड", "सव्वा", "पाऊण", "अडीच"], 1],
        ["एक पूर्ण व अर्धा (1 1/2) ला व्यवहारात काय म्हणतात?", ["सव्वा", "दीड", "अडीच", "पावणेदोन"], 1],
        ["दोन पूर्ण व अर्धा (2 1/2) म्हणजे किती?", ["दीड", "सव्वादोन", "अडीच", "साडेतीन"], 2],
        ["एक पूर्ण व तीन छेद चार (1 3/4) म्हणजे किती?", ["सव्वा", "दीड", "पावणेदोन", "अडीच"], 2],
        ["तीन पूर्ण व अर्धा (3 1/2) म्हणजे किती?", ["अडीच", "साडेतीन", "सव्वातीन", "पावणेचार"], 1],
        ["'दीड दिवस' म्हणजे एकूण किती तास?", ["24 तास", "30 तास", "36 तास", "48 तास"], 2],
        ["'सव्वा डझन' म्हणजे किती नग?", ["12", "15", "18", "24"], 1],
        ["'सव्वादोन तास' म्हणजे एकूण किती मिनिटे?", ["120 मि.", "135 मि.", "150 मि.", "180 मि."], 1],
        ["पाच पाव (5/4) म्हणजे किती?", ["सव्वा", "दीड", "पाऊण", "अडीच"], 0],
        ["सहा पाव (6/4) म्हणजे किती?", ["सव्वा", "दीड", "पावणेदोन", "दोन"], 1],
        ["सात पाव (7/4) म्हणजे किती?", ["सव्वा", "दीड", "पावणेदोन", "दोन"], 2],
        ["आकृतीतील रंगवलेला भाग किती आहे?", ["3/8", "4/8", "5/8", "6/8"], 0, svgFractionCircle(8, 3, "#8b5cf6")],
        ["आकृतीत न रंगवलेला भाग कोणता आहे?", ["1/4", "2/4", "3/4", "1"], 2, svgFractionCircle(4, 1, "#ef4444")],
        ["1/4 आणि 3/4 यांमध्ये मोठा अपूर्णांक कोणता?", ["1/4", "3/4", "दोन्ही समान", "नाही"], 1],
        ["1/2 + 1/2 = किती?", ["1/4", "1", "2", "1/2"], 1],
        ["साडेतीन वर्षे म्हणजे एकूण किती महिने?", ["36", "40", "42", "48"], 2],
        ["दोन पूर्णांक तीन छेद चार (2 3/4) म्हणजे किती?", ["पावणेदोन", "पावणेतीन", "सव्वादोन", "अडीच"], 1]
      ];
      u4List.forEach(r => add(u4, r[0], r[1], r[2], r[3] || ""));

      // Unit 5: लांबी व वजन (22 Qs with SVGs)
      const u5 = MATH_UNITS[4];
      const u5List = [
        ["दिलेल्या पट्टीवरील पेन्सिलची लांबी किती सेंमी आहे?", ["4 सेंमी", "5 सेंमी", "6 सेंमी", "7 सेंमी"], 2, svgRuler(6)],
        ["पट्टीवर दर्शवलेली काठी किती सेंमी लांब आहे?", ["2 सेंमी", "3 सेंमी", "4 सेंमी", "5 सेंमी"], 1, svgRuler(3)],
        ["1 मीटर म्हणजे किती सेंटीमीटर?", ["10 सेंमी", "50 सेंमी", "100 सेंमी", "1000 सेंमी"], 2],
        ["अर्धा मीटर म्हणजे किती सेंटीमीटर?", ["25 सेंमी", "50 सेंमी", "75 सेंमी", "100 सेंमी"], 1],
        ["पाव मीटर म्हणजे किती सेंटीमीटर?", ["25 सेंमी", "50 सेंमी", "75 सेंमी", "10 सेंमी"], 0],
        ["पाऊण मीटर म्हणजे किती सेंटीमीटर?", ["25 सेंमी", "50 सेंमी", "75 सेंमी", "100 सेंमी"], 2],
        ["1 सेंटीमीटर म्हणजे किती मिलिमीटर?", ["5 मिमी", "10 मिमी", "100 मिमी", "1000 मिमी"], 1],
        ["7 सेंमी म्हणजे किती मिमी?", ["7 मिमी", "70 मिमी", "700 मिमी", "17 मिमी"], 1],
        ["1 किलोमीटर म्हणजे किती मीटर?", ["100 मी", "500 मी", "1000 मी", "10000 मी"], 2],
        ["4 किमी म्हणजे किती मीटर?", ["400 मी", "4000 मी", "40 मी", "40000 मी"], 1],
        ["7 किमी 500 मी म्हणजे किती मीटर?", ["7050 मी", "7500 मी", "7005 मी", "750 मी"], 1],
        ["दोन गावांमधील अंतर मोजण्यासाठी कोणते एकक वापरतात?", ["सेंमी", "मिमी", "किलोमीटर", "ग्रॅम"], 2],
        ["1 किलोग्रॅम म्हणजे किती ग्रॅम?", ["100 ग्रॅम", "500 ग्रॅम", "1000 ग्रॅम", "10 ग्रॅम"], 2],
        ["पाव किलोग्रॅम म्हणजे किती ग्रॅम?", ["250 ग्रॅम", "500 ग्रॅम", "750 ग्रॅम", "100 ग्रॅम"], 0],
        ["अर्धा किलोग्रॅम म्हणजे किती ग्रॅम?", ["250 ग्रॅम", "500 ग्रॅम", "750 ग्रॅम", "1000 ग्रॅम"], 1],
        ["पाऊण किलोग्रॅम म्हणजे किती ग्रॅम?", ["250 ग्रॅम", "500 ग्रॅम", "750 ग्रॅम", "1250 ग्रॅम"], 2],
        ["सव्वा किलोग्रॅम म्हणजे किती ग्रॅम?", ["1250 ग्रॅम", "1500 ग्रॅम", "1750 ग्रॅम", "250 ग्रॅम"], 0],
        ["दीड किलोग्रॅम म्हणजे किती ग्रॅम?", ["1250 ग्रॅम", "1500 ग्रॅम", "1750 ग्रॅम", "2500 ग्रॅम"], 1],
        ["अडीच किलोग्रॅम म्हणजे किती ग्रॅम?", ["2250 ग्रॅम", "2500 ग्रॅम", "2750 ग्रॅम", "1500 ग्रॅम"], 1],
        ["पावणेदोन किलोग्रॅम म्हणजे किती ग्रॅम?", ["1250 ग्रॅम", "1500 ग्रॅम", "1750 ग्रॅम", "2750 ग्रॅम"], 2],
        ["3 किग्रॅ = 2 किग्रॅ + 500 ग्रॅम + ___ ग्रॅम?", ["200 ग्रॅम", "250 ग्रॅम", "500 ग्रॅम", "100 ग्रॅम"], 2],
        ["50 मिमी म्हणजे किती सेंमी?", ["5 सेंमी", "50 सेंमी", "0.5 सेंमी", "500 सेंमी"], 0]
      ];
      u5List.forEach(r => add(u5, r[0], r[1], r[2], r[3] || ""));

      // Unit 6: माहितीचे व्यवस्थापन (20 Qs with SVG Pictographs)
      const u6 = MATH_UNITS[5];
      const picFruits = svgPictograph([["आंबा", 4], ["चिकू", 2], ["द्राक्षे", 5], ["सीताफळ", 3]], "प्रमाण: 1 ★ = 5 पेट्या");
      const picStudents = svgPictograph([["इ. 1 ली", 3], ["इ. 2 री", 4], ["इ. 3 री", 6], ["इ. 4 थी", 5]], "प्रमाण: 1 ★ = 5 मुले");
      const picTrees = svgPictograph([["कडूनिंब", 6], ["नारळ", 4], ["वड", 1], ["अशोक", 7]], "प्रमाण: 1 ★ = 2 झाडे");
      const u6List = [
        ["चित्रालेखावरून सर्वात जास्त कोणत्या फळाच्या पेट्या विकल्या गेल्या?", ["आंबा", "चिकू", "द्राक्षे", "सीताफळ"], 2, picFruits],
        ["चित्रालेखानुसार आंब्याच्या एकूण किती पेट्या विकल्या गेल्या?", ["4", "15", "20", "25"], 2, picFruits],
        ["चित्रालेखावरून चिकूच्या किती पेट्या विकल्या गेल्या?", ["5", "10", "15", "20"], 1, picFruits],
        ["सर्व फळांच्या मिळून एकूण किती पेट्या विकल्या गेल्या?", ["60", "65", "70", "75"], 2, picFruits],
        ["चित्रालेखानुसार इयत्ता 3 री मध्ये किती मुले आहेत?", ["6", "20", "25", "30"], 3, picStudents],
        ["इयत्ता 4 थी मध्ये एकूण किती मुले आहेत?", ["20", "25", "30", "15"], 1, picStudents],
        ["सर्वात कमी मुले कोणत्या इयत्तेत आहेत?", ["इ. 1 ली", "इ. 2 री", "इ. 3 री", "इ. 4 थी"], 0, picStudents],
        ["इयत्ता 1 ते 4 मध्ये मिळून एकूण किती मुले आहेत?", ["80", "85", "90", "95"], 2, picStudents],
        ["झाडांच्या चित्रतक्त्यानुसार कडूनिंबाची किती झाडे आहेत?", ["6", "10", "12", "14"], 2, picTrees],
        ["चित्रतक्त्यानुसार वडाची किती झाडे आहेत?", ["1", "2", "4", "6"], 1, picTrees],
        ["अशोक आणि नारळाची मिळून एकूण किती झाडे आहेत?", ["18", "20", "22", "24"], 2, picTrees],
        ["100, 80, 60, 40 या संख्या दाखवण्यासाठी 1 चित्र = किती प्रमाण सोयीचे?", ["1", "3", "10", "7"], 2],
        ["एका चित्रामागे ठरावीक संख्या मानणे म्हणजे काय?", ["प्रमाण", "क्षेत्रफळ", "परिमिती", "सममिती"], 0],
        ["1 चित्र = 4 प्राणी असल्यास 24 गायींसाठी किती चित्रे काढावी लागतील?", ["4", "5", "6", "8"], 2],
        ["1 चित्र = 5 मुले असल्यास 30 मुलांसाठी किती चित्रे लागतील?", ["5", "6", "7", "8"], 1],
        ["2020-21 मध्ये 7, 2021-22 मध्ये 13, 2022-23 मध्ये 9, 2023-24 मध्ये 15 शिष्यवृत्तीधारक. सर्वात जास्त कोणत्या वर्षी?", ["2020-21", "2021-22", "2022-23", "2023-24"], 3],
        ["2022-23 मधील विद्यार्थी (9) हे 2020-21 मधील विद्यार्थ्यांपेक्षा (7) कितीने जास्त?", ["1", "2", "3", "4"], 1],
        ["माहितीचे संक्षिप्त व आकर्षक सादरीकरण कशामुळे होते?", ["चित्रालेख", "लांब मजकूर", "रिकामे पान", "नाही"], 0],
        ["1 चित्र = 10 कलमे असल्यास 80 संत्र्याच्या कलमांसाठी किती चित्रे?", ["6", "7", "8", "9"], 2],
        ["1 चित्र = 5 व्यक्ती असल्यास 3 चित्रे म्हणजे किती व्यक्ती?", ["10", "15", "20", "25"], 1]
      ];
      u6List.forEach(r => add(u6, r[0], r[1], r[2], r[3] || ""));

      // Unit 7: नजरी नकाशा (20 Qs with SVG Grid)
      const u7 = MATH_UNITS[6];
      const gridSvg = svgGrid3x3();
      const u7List = [
        ["जाळीत (Grid) घर (🏠) कोणत्या स्तंभात व ओळीत आहे?", ["अ-1", "ब-2", "क-3", "ब-3"], 1, gridSvg],
        ["जाळीत झाड (🌳) कोणत्या जागेवर आहे?", ["क-3", "अ-3", "ब-2", "क-1"], 0, gridSvg],
        ["जाळीत कार (🚗) कोणत्या ठिकाणी आहे?", ["अ-1", "अ-2", "अ-3", "ब-3"], 2, gridSvg],
        ["जाळीत तारा (⭐) कोणत्या ठिकाणी आहे?", ["क-1", "क-2", "क-3", "अ-1"], 0, gridSvg],
        ["वस्तूकडे आकाशातून/वरतून पाहिले असता दिसणारे दृश्य कोणते?", ["वरून दृश्य", "समोरून दृश्य", "बाजूने दृश्य", "नाही"], 0],
        ["इमारतीच्या डाव्या किंवा उजव्या बाजूने दिसणारे दृश्य कोणते?", ["वरून दृश्य", "बाजूने दृश्य", "समोरून दृश्य", "आतील दृश्य"], 1],
        ["वाहनाच्या पुढील बाजूने दिसणारे दृश्य कोणते?", ["समोरून दृश्य", "वरून दृश्य", "बाजूने दृश्य", "मागचे दृश्य"], 0],
        ["परिचित ठिकाणांचा अंदाजे काढलेला नकाशा म्हणजे काय?", ["नजरी नकाशा", "चित्रालेख", "घड्याळ", "आकृतिबंध"], 0],
        ["जाळीत तिरकस अंतर न चालता अ-1 पासून ब-2 वर जाण्यासाठी किती पावले लागतील?", ["1", "2", "3", "4"], 1, gridSvg],
        ["जाळीत अ-1 पासून क-1 वर जाण्यासाठी किती पावले?", ["1", "2", "3", "4"], 1, gridSvg],
        ["अ-1 पासून क-3 वर जाण्यासाठी कमीतकमी किती पावले?", ["2", "3", "4", "5"], 2, gridSvg],
        ["जाळीतील डाव्या बाजूचा स्तंभ कोणता?", ["अ", "ब", "क", "नाही"], 0, gridSvg],
        ["जाळीतील उजव्या बाजूचा स्तंभ कोणता?", ["अ", "ब", "क", "नाही"], 2, gridSvg],
        ["जाळीतील सर्वात वरची ओळ कोणती?", ["1", "2", "3", "4"], 2, gridSvg],
        ["जाळीतील सर्वात खालची ओळ कोणती?", ["1", "2", "3", "0"], 0, gridSvg],
        ["नकाशात स्थान सांगताना कशाचा वापर करतात?", ["दिशा व संदर्भ", "वजन", "वेळ", "नाही"], 0],
        ["ग्रामीण रुग्णालयाच्या नकाशात सरळ गेल्यावर डावीकडील दुसरा विभाग कोणता?", ["कान नाक घसा विभाग", "औषध विभाग", "नोंदणी विभाग", "नाही"], 0],
        ["घरात वस्तू शोधण्यासाठी काय उपयोगी पडते?", ["नकाशा व दिशा", "तास", "वजनमाप", "नाही"], 0],
        ["समोरच्या व्यक्तीची उजवी बाजू ही आपली कोणती बाजू असते?", ["उजवी", "डावी", "वरची", "खालची"], 1],
        ["चेंडूला वरून पाहिल्यास तो कसा दिसतो?", ["वर्तुळाकार", "त्रिकोणी", "आयताकृती", "नाही"], 0]
      ];
      u7List.forEach(r => add(u7, r[0], r[1], r[2], r[3] || ""));

      // Unit 8: गुणाकार (22 Qs)
      const u8 = MATH_UNITS[7];
      const u8List = [
        ["23 × 9 = किती?", ["197", "207", "217", "203"], 1],
        ["45 × 17 = किती?", ["755", "765", "775", "745"], 1],
        ["135 × 6 = किती?", ["800", "810", "820", "790"], 1],
        ["46 × 32 = किती?", ["1472", "1372", "1462", "1572"], 0],
        ["39 × 43 = किती?", ["1677", "1577", "1667", "1687"], 0],
        ["48 × 14 = किती?", ["662", "672", "682", "652"], 1],
        ["57 × 36 = किती?", ["2052", "2042", "2152", "1952"], 0],
        ["एका वहीची किंमत 75 रुपये, तर 24 वह्यांची किंमत किती?", ["1700", "1800", "1850", "1750"], 1],
        ["एका खुर्चीची किंमत 375 रुपये, तर 25 खुर्च्यांची किंमत?", ["9375", "9275", "9475", "8375"], 0],
        ["199 × 32 = किती?", ["6368", "6268", "6358", "6468"], 0],
        ["250 × 30 = किती?", ["750", "7050", "7500", "8500"], 2],
        ["104 × 51 = किती?", ["5304", "5204", "5404", "5314"], 0],
        ["325 × 21 = किती?", ["6825", "6725", "6925", "6625"], 0],
        ["243 × 12 = किती?", ["2916", "2816", "2926", "2716"], 0],
        ["120 × 34 = किती?", ["4080", "4180", "3980", "4008"], 0],
        ["357 × 42 (कपाटसंधी पद्धत) चे उत्तर किती?", ["14994", "14894", "13994", "14984"], 0],
        ["कोणत्याही संख्येला 10 ने गुणल्यास एकक स्थानी कोणता अंक येतो?", ["1", "0", "5", "2"], 1],
        ["कोणत्याही संख्येला 0 ने गुणल्यास उत्तर काय येते?", ["तीच संख्या", "0", "1", "10"], 1],
        ["कोणत्याही संख्येला 2 ने गुणल्यास उत्तर कोणती संख्या येते?", ["सम संख्या", "विषम संख्या", "0", "नाही"], 0],
        ["एका दिवसात 15 पृष्ठे, तर 34 दिवसांत किती पृष्ठे?", ["500", "510", "520", "490"], 1],
        ["18 रांगा आणि प्रत्येक रांगेत 15 खुर्च्या, तर एकूण खुर्च्या?", ["260", "270", "280", "250"], 1],
        ["6 टेम्पोमध्ये प्रत्येकी 105 आंब्याच्या पेट्या. एकूण पेट्या?", ["605", "630", "620", "650"], 1]
      ];
      u8List.forEach(r => add(u8, r[0], r[1], r[2]));

      // Unit 9: भागाकार (22 Qs)
      const u9 = MATH_UNITS[8];
      const u9List = [
        ["48 ÷ 6 = किती?", ["6", "7", "8", "9"], 2],
        ["42 ÷ 8 केल्यास भागाकार व बाकी किती येते?", ["भागाकार 5, बाकी 2", "भागाकार 4, बाकी 10", "भागाकार 6, बाकी 0", "भागाकार 5, बाकी 0"], 0],
        ["भागाकाराचा पडताळा घेण्याचे अचूक सूत्र कोणते?", ["भाज्य = भाजक × भागाकार + बाकी", "भाज्य = भाजक + भागाकार", "बाकी = भाज्य × भाजक", "नाही"], 0],
        ["भागाकारात बाकी नेहमी भाजकापेक्षा कशी असते?", ["मोठी", "लहान", "समान", "दुप्पट"], 1],
        ["78 ÷ 3 = किती?", ["24", "25", "26", "27"], 2],
        ["96 ÷ 4 = किती?", ["22", "23", "24", "25"], 2],
        ["56 ÷ 7 = किती?", ["6", "7", "8", "9"], 2],
        ["144 ÷ 8 = किती?", ["16", "17", "18", "19"], 2],
        ["749 ÷ 7 = किती?", ["17", "107", "170", "100"], 1],
        ["900 ÷ 5 = किती?", ["18", "180", "108", "160"], 1],
        ["800 ÷ 8 = किती?", ["10", "100", "80", "108"], 1],
        ["600 ÷ 10 = किती?", ["6", "60", "600", "10"], 1],
        ["450 ÷ 10 = किती?", ["45", "40", "50", "4"], 0],
        ["180 ÷ 20 = किती?", ["8", "9", "10", "12"], 1],
        ["300 ÷ 12 = किती?", ["20", "25", "30", "15"], 1],
        ["400 ÷ 25 = किती?", ["14", "15", "16", "18"], 2],
        ["504 ÷ 14 = किती?", ["34", "35", "36", "38"], 2],
        ["810 ÷ 18 = किती?", ["40", "45", "50", "35"], 1],
        ["264 ÷ 12 = किती?", ["21", "22", "23", "24"], 1],
        ["600 ÷ 30 = किती?", ["10", "20", "30", "40"], 1],
        ["1000 ÷ 10 = किती?", ["10", "100", "1000", "1"], 1],
        ["72 साबण 12 खोक्यांत समान भरल्यास एका खोक्यात किती?", ["5", "6", "7", "8"], 1]
      ];
      u9List.forEach(r => add(u9, r[0], r[1], r[2]));

      // Unit 10: सममिती (20 Qs with SVGs)
      const u10 = MATH_UNITS[9];
      const u10List = [
        ["चौरसाला एकूण किती सममिती अक्ष असतात?", ["1", "2", "3", "4"], 3, svgSymmetry("square")],
        ["आयताला एकूण किती सममिती अक्ष असतात?", ["1", "2", "4", "0"], 1],
        ["समद्विभुज त्रिकोणाला किती सममिती अक्ष असतात?", ["1", "2", "3", "0"], 0, svgSymmetry("tri")],
        ["कागदाला मध्यभागी घडी घालून मिळणाऱ्या समान भागांना काय म्हणतात?", ["सममित आकृत्या", "असममित", "कोन", "नाही"], 0],
        ["आरशात दिसणारी प्रतिमा ही मूळ वस्तूची ___ प्रतिमा असते.", ["परावर्तित", "लहान", "मोठी", "आडवी"], 0],
        ["वस्तूच्या पाण्यातील प्रतिमेला काय म्हणतात?", ["आरशातील प्रतिमा", "जलप्रतिबिंब", "सममिती अक्ष", "नाही"], 1],
        ["जलप्रतिबिंबाच्या वेळी सममितीचा अक्ष कसा असतो?", ["उभा", "आडवा", "तिरका", "वर्तुळाकार"], 1],
        ["आरशातील प्रतिमेच्या वेळी सममितीचा अक्ष कसा असतो?", ["उभा", "आडवा", "तिरका", "नाही"], 0],
        ["'A' या अक्षराचे आरशातील प्रतिबिंब कसे दिसेल?", ["A (समान)", "उलट A", "V", "∀"], 0],
        ["'H' या अक्षराचे जलप्रतिबिंब कसे दिसते?", ["H (समान)", "I", "X", "T"], 0],
        ["रुग्णवाहिकेवर 'AMBULANCE' ही अक्षरे उलटी का लिहितात?", ["पुढील वाहनाच्या आरशात सरळ दिसावे म्हणून", "फॅशनसाठी", "रंग वाचवण्यासाठी", "नाही"], 0],
        ["खालीलपैकी कोणत्या अक्षराला उभा सममिती अक्ष आहे?", ["A", "F", "G", "P"], 0],
        ["खालीलपैकी कोणत्या अक्षराला आडवा सममिती अक्ष आहे?", ["B", "L", "R", "S"], 0],
        ["'O' या अक्षराला किती सममिती अक्ष असतात?", ["1", "2", "4", "असंख्य"], 3],
        ["'T' या अक्षराची आरशातील प्रतिमा कशी असते?", ["T (समान)", "⊥", "L", "F"], 0],
        ["'M' या अक्षराची आरशातील प्रतिमा कशी असते?", ["M (समान)", "W", "E", "N"], 0],
        ["'E' या अक्षराचे जलप्रतिबिंब कसे दिसते?", ["E (समान)", "∃", "M", "W"], 0],
        ["'X' या अक्षराचे जलप्रतिबिंब कसे असते?", ["X (समान)", "Y", "V", "Z"], 0],
        ["'8' या अंकाचे आरशातील प्रतिबिंब कसे दिसते?", ["8 (समान)", "3", "0", "9"], 0],
        ["'0' (शून्य) ला आरशात पाहिल्यास तो कसा दिसतो?", ["0 (समान)", "1", "8", "नाही"], 0]
      ];
      u10List.forEach(r => add(u10, r[0], r[1], r[2], r[3] || ""));

      // Unit 11: परिमिती व क्षेत्रफळ (22 Qs with SVGs)
      const u11 = MATH_UNITS[10];
      const u11List = [
        ["बंदिस्त आकृतीच्या सर्व बाजूंच्या लांबींची बेरीज म्हणजे काय?", ["क्षेत्रफळ", "परिमिती", "आकारमान", "वजन"], 1],
        ["दिलेल्या आयताची परिमिती किती सेंमी आहे?", ["10 सेंमी", "15 सेंमी", "20 सेंमी", "24 सेंमी"], 2, svgPolygon("rect", ["6 सेंमी", "4 सेंमी"])],
        ["दिलेल्या चौरसाची परिमिती किती?", ["12 सेंमी", "16 सेंमी", "20 सेंमी", "25 सेंमी"], 1, svgPolygon("square", ["4 सेंमी"])],
        ["बाजू 5 सेंमी असलेल्या चौरसाची परिमिती किती?", ["15 सेंमी", "20 सेंमी", "25 सेंमी", "10 सेंमी"], 1, svgPolygon("square", ["5 सेंमी"])],
        ["दिलेल्या त्रिकोणाची परिमिती किती सेंमी?", ["10 सेंमी", "12 सेंमी", "15 सेंमी", "18 सेंमी"], 1, svgPolygon("tri", ["4 सेंमी", "4 सेंमी", "4 सेंमी"])],
        ["बाजू 3 सेंमी, 4 सेंमी व 5 सेंमी असलेल्या त्रिकोणाची परिमिती?", ["10 सेंमी", "11 सेंमी", "12 सेंमी", "15 सेंमी"], 2, svgPolygon("tri", ["3 सेंमी", "4 सेंमी", "5 सेंमी"])],
        ["एखाद्या आकृतीच्या पृष्ठभागाने व्यापलेल्या जागेचे मापन म्हणजे काय?", ["परिमिती", "क्षेत्रफळ", "लांबी", "धारकता"], 1],
        ["दिलेल्या ग्रिडमधील आकृतीचे क्षेत्रफळ किती चौरस एकक आहे?", ["8", "10", "12", "16"], 2, svgAreaGrid(3, 4)],
        ["दिलेल्या ग्रिडमधील आकृतीचे क्षेत्रफळ किती चौरस एकक?", ["6", "9", "12", "15"], 1, svgAreaGrid(3, 3, "#f59e0b")],
        ["दिलेल्या ग्रिडमधील आकृतीचे क्षेत्रफळ किती?", ["6", "8", "10", "12"], 1, svgAreaGrid(2, 4, "#10b981")],
        ["क्षेत्रफळ मोजण्याचे प्रमाणित एकक कोणते?", ["चौरस एकक (चौ. सेंमी / चौ. मी)", "लिटर", "किलोग्रॅम", "मिनिट"], 0],
        ["लांबी 8 सेंमी व रुंदी 2 सेंमी असलेल्या आयताची परिमिती किती?", ["10 सेंमी", "16 सेंमी", "20 सेंमी", "24 सेंमी"], 2, svgPolygon("rect", ["8 सेंमी", "2 सेंमी"])],
        ["लांबी 8 सेंमी व रुंदी 2 सेंमी असलेल्या आयताचे क्षेत्रफळ किती?", ["10 चौ. सेंमी", "16 चौ. सेंमी", "20 चौ. सेंमी", "12 चौ. सेंमी"], 1],
        ["बाजू 30 सेंमी असलेल्या चौरसाकृती रुमालाला किती सेंमी लेस लागेल?", ["60 सेंमी", "90 सेंमी", "120 सेंमी", "150 सेंमी"], 2, svgPolygon("square", ["30 सेंमी"])],
        ["अशा 3 रुमालांना एकूण किती सेंमी लेस लागेल?", ["240 सेंमी", "300 सेंमी", "360 सेंमी", "400 सेंमी"], 2],
        ["15 मी, 9 मी, 20 मी व 7 मी बाजू असलेल्या शेताची परिमिती?", ["41 मी", "51 मी", "61 मी", "55 मी"], 1],
        ["बाजू 4 एकक असलेल्या चौरसाची परिमिती व क्षेत्रफळ किती असते?", ["समान (16)", "परिमिती मोठी", "क्षेत्रफळ मोठे", "नाही"], 0],
        ["बाजू 2 सेंमी असलेल्या चौरसाचे क्षेत्रफळ किती?", ["2 चौ. सेंमी", "4 चौ. सेंमी", "6 चौ. सेंमी", "8 चौ. सेंमी"], 1, svgAreaGrid(2, 2, "#8b5cf6")],
        ["बाजू 5 सेंमी असलेल्या चौरसाचे क्षेत्रफळ?", ["20 चौ. सेंमी", "25 चौ. सेंमी", "10 चौ. सेंमी", "15 चौ. सेंमी"], 1],
        ["आयताच्या समोरासमोरील बाजूंची लांबी 7 सेंमी व 3 सेंमी आहे. परिमिती?", ["10 सेंमी", "20 सेंमी", "21 सेंमी", "14 सेंमी"], 1, svgPolygon("rect", ["7 सेंमी", "3 सेंमी"])],
        ["समान क्षेत्रफळ असणाऱ्या आकृत्यांची परिमिती समान असतेच का?", ["नाही, वेगळी असू शकते", "नेहमी समान", "कधीच नाही", "नाही"], 0],
        ["वर्गखोलीच्या तळाला फरश्या बसवण्यासाठी काय मोजावे लागते?", ["परिमिती", "क्षेत्रफळ", "वजन", "धारकता"], 1]
      ];
      u11List.forEach(r => add(u11, r[0], r[1], r[2], r[3] || ""));

      // Unit 12: आकारमान व धारकता (20 Qs)
      const u12 = MATH_UNITS[11];
      const u12List = [
        ["एखादे भांडे काठोकाठ भरण्यासाठी जेवढे पाणी लागते, त्याला काय म्हणतात?", ["क्षेत्रफळ", "परिमिती", "धारकता", "वजन"], 2],
        ["द्रव पदार्थांची धारकता कोणत्या एककात मोजतात?", ["लिटर व मिलिलिटर", "मीटर व सेंमी", "किग्रॅ व ग्रॅम", "तास"], 0],
        ["1 लिटर म्हणजे किती मिलिलिटर?", ["100 मिली", "500 मिली", "1000 मिली", "10 मिली"], 2],
        ["अर्धा लिटर म्हणजे किती मिलिलिटर?", ["250 मिली", "500 मिली", "750 मिली", "1000 मिली"], 1],
        ["पाव लिटर म्हणजे किती मिलिलिटर?", ["250 मिली", "500 मिली", "750 मिली", "100 मिली"], 0],
        ["पाऊण लिटर म्हणजे किती मिलिलिटर?", ["250 मिली", "500 मिली", "750 मिली", "1250 मिली"], 2],
        ["सव्वा लिटर म्हणजे किती मिलिलिटर?", ["1250 मिली", "1500 मिली", "1750 मिली", "2250 मिली"], 0],
        ["दीड लिटर म्हणजे किती मिलिलिटर?", ["1250 मिली", "1500 मिली", "1750 मिली", "2500 मिली"], 1],
        ["पावणेदोन लिटर म्हणजे किती मिलिलिटर?", ["1250 मिली", "1500 मिली", "1750 मिली", "2750 मिली"], 2],
        ["सव्वादोन लिटर म्हणजे किती मिलिलिटर?", ["2250 मिली", "2500 मिली", "2750 मिली", "2000 मिली"], 0],
        ["साडेतीन लिटर म्हणजे किती मिलिलिटर?", ["3250 मिली", "3500 मिली", "3750 मिली", "3000 मिली"], 1],
        ["1 लिटर बाटली भरण्यासाठी 250 मिलीच्या किती बाटल्या लागतील?", ["2", "3", "4", "5"], 2],
        ["1 लिटर बाटली भरण्यासाठी 500 मिलीच्या किती बाटल्या लागतील?", ["1", "2", "3", "4"], 1],
        ["1 लिटर बाटली भरण्यासाठी 100 मिलीची किती मापे लागतील?", ["5", "8", "10", "12"], 2],
        ["6000 मिली म्हणजे किती लिटर?", ["6 लिटर", "60 लिटर", "600 लिटर", "0.6 लिटर"], 0],
        ["4750 मिली म्हणजे किती?", ["4 लिटर 75 मिली", "4 लिटर 750 मिली", "47 लिटर 50 मिली", "40 लिटर 750 मिली"], 1],
        ["घन वस्तूचे आकारमान कोणत्या एककात मोजतात?", ["घन एकक", "चौरस एकक", "लिटर", "सेंमी"], 0],
        ["1 एकक बाजूच्या 8 घनांपासून बनलेल्या ठोकळ्याचे आकारमान?", ["4 घन एकक", "8 घन एकक", "16 घन एकक", "27 घन एकक"], 1],
        ["एका पुरीत 2 मिली तेल राहते, तर 5 पुऱ्यांत किती मिली तेल?", ["5 मिली", "10 मिली", "15 मिली", "20 मिली"], 1],
        ["भांड्याचा आकार बदलला तरी त्यातील द्रवाचे आकारमान बदलते का?", ["नाही, तेवढेच राहते", "वाढते", "कमी होते", "दुप्पट होते"], 0]
      ];
      u12List.forEach(r => add(u12, r[0], r[1], r[2]));

      // Unit 13: कालमापन (20 Qs with SVG Clocks)
      const u13 = MATH_UNITS[12];
      const u13List = [
        ["घड्याळात किती वाजले आहेत?", ["3:00", "12:15", "6:00", "9:00"], 0, svgClock(3, 0)],
        ["घड्याळात दर्शवलेली अचूक वेळ कोणती?", ["2:25", "5:10", "2:05", "5:02"], 0, svgClock(2, 25)],
        ["घड्याळात दर्शवलेली वेळ ओळखा.", ["5:15", "3:25", "5:03", "12:25"], 0, svgClock(5, 15)],
        ["घड्याळात किती वाजले आहेत?", ["6:00", "12:30", "3:00", "6:30"], 0, svgClock(6, 0)],
        ["घड्याळात दर्शवलेली वेळ ओळखा.", ["10:15", "3:50", "10:03", "10:30"], 0, svgClock(10, 15)],
        ["घड्याळात दर्शवलेली वेळ सांगा.", ["9:45", "9:09", "8:45", "10:45"], 0, svgClock(9, 45)],
        ["ज्या घड्याळात फक्त अंक वापरून वेळ दाखवली जाते, त्याला काय म्हणतात?", ["डिजिटल घड्याळ", "अ‍ॅनालॉग घड्याळ", "सूर्यघड्याळ", "नाही"], 0],
        ["काटे वापरून वेळ दर्शवणाऱ्या घड्याळाला काय म्हणतात?", ["डिजिटल घड्याळ", "अ‍ॅनालॉग घड्याळ", "विराम घड्याळ", "नाही"], 1],
        ["1 तास म्हणजे किती मिनिटे?", ["30 मि.", "60 मि.", "100 मि.", "24 मि."], 1],
        ["2 तास 30 मिनिटे म्हणजे एकूण किती मिनिटे?", ["120 मि.", "130 मि.", "150 मि.", "180 मि."], 2],
        ["पवन 10:15 वाजता निघाला व 15 मिनिटांत पोहोचला, तर तो किती वाजता पोहोचला?", ["10:20", "10:25", "10:30", "10:45"], 2],
        ["श्रावणीने 6:15 वाजता गोष्ट वाचायला सुरुवात केली व 45 मिनिटांत संपवली. वेळ कोणती?", ["6:45", "7:00", "7:15", "6:55"], 1],
        ["गणेशने 2 तास अभ्यास करून 1:00 वाजता उठला, तर तो किती वाजता बसला होता?", ["10:00", "11:00", "12:00", "11:30"], 1],
        ["राजू 9:45 वाजता घरून निघाला व 15 मिनिटांत शाळेत पोहोचला. वेळ कोणती?", ["9:55", "10:00", "10:05", "10:15"], 1],
        ["12 तासांत मिनिटकाटा तासकाट्याला किती वेळा ओलांडतो?", ["10 वेळा", "11 वेळा", "12 वेळा", "24 वेळा"], 1],
        ["जयपूर येथील 'बृहत सम्राट यंत्र' कोणी तयार केले?", ["सवाई जयसिंग", "आर्यभट", "भास्कराचार्य", "रामानुजन्"], 0],
        ["थोर भारतीय गणितज्ञ श्रीनिवास रामानुजन् यांचा जन्म कोठे झाला?", ["इरोड (तमिळनाडू)", "पुणे", "मुंबई", "जयपूर"], 0],
        ["रामानुजन् संख्या म्हणून कोणती संख्या ओळखली जाते?", ["6174", "1729", "1089", "495"], 1],
        ["1 पूर्ण दिवस म्हणजे किती तास?", ["12 तास", "24 तास", "36 तास", "48 तास"], 1],
        ["नमनने 6:10 ते 6:40 योगासने केली, तर त्याला किती वेळ लागला?", ["20 मि.", "25 मि.", "30 मि.", "40 मि."], 2]
      ];
      u13List.forEach(r => add(u13, r[0], r[1], r[2], r[3] || ""));

      // Unit 14: आकृतिबंध (22 Qs)
      const u14 = MATH_UNITS[13];
      const u14List = [
        ["सम संख्यांचा आकृतिबंध ओळखा : 2, 4, 6, 8, ?", ["9", "10", "11", "12"], 1],
        ["विषम संख्यांचा आकृतिबंध : 3, 5, 7, 9, ?", ["10", "11", "12", "13"], 1],
        ["पुढील संख्या ओळखा : 4, 8, 12, 16, ?", ["18", "20", "22", "24"], 1],
        ["पुढील संख्या ओळखा : 3, 13, 23, 33, ?", ["40", "43", "53", "34"], 1],
        ["पुढील संख्या ओळखा : 10, 22, 34, 46, ?", ["56", "58", "60", "52"], 1],
        ["3, 6, 9, 12, ... या आकृतिबंधातील पुढील संख्या कोणती?", ["14", "15", "16", "18"], 1],
        ["सम संख्येपासून सुरुवात करून प्रत्येक वेळी 2 मिळवल्यास कोणती संख्या मिळते?", ["सम संख्या", "विषम संख्या", "मूळ संख्या", "नाही"], 0],
        ["आकृतिबंध पूर्ण करा : 1, 3, 6, 10, ? (त्रिकोणी संख्या)", ["12", "14", "15", "16"], 2],
        ["फरश्यांचे तुकडे एकाला एक जोडून रिकामी जागा न ठेवता केलेली रचना म्हणजे काय?", ["टाईलिंग", "सममिती", "परिमिती", "धारकता"], 0],
        ["AB, AB, AB या आकृतिबंधात पुढील पद कोणते?", ["AA", "BB", "AB", "BA"], 2],
        ["ABB, ABB, ? पुढील पद ओळखा.", ["AAB", "ABB", "BBB", "ABA"], 1],
        ["ABC, ABC, ? पुढील पद कोणते?", ["ABC", "CAB", "BCA", "AAA"], 0],
        ["4, 9, 16, 25, ? (वर्ग संख्या) मधील पुढील संख्या कोणती?", ["30", "35", "36", "49"], 2],
        ["तीनच्या पाढ्यातील सर्व संख्या विषम असतात का?", ["नाही, सम व विषम दोन्ही असतात", "होय, सर्व विषम", "सर्व सम", "नाही"], 0],
        ["4, 2, 9, 6 हे अंक वापरून 2 अंकी किती वेगवेगळ्या संख्या तयार होतात? (अंक पुन्हा न वापरता)", ["8", "10", "12", "16"], 2],
        ["A, B, C या 3 व्यक्तींना रांगेत किती वेगवेगळ्या प्रकारे उभे करता येते?", ["3", "4", "6", "9"], 2],
        ["आशिया हॉकी कप गटातील 4 देशांमध्ये (भारत, चीन, जपान, कझाकिस्तान) एकूण किती सामने होतील?", ["4", "5", "6", "8"], 2],
        ["एका मंचावरील 5 पाहुण्यांनी एकमेकांशी हस्तांदोलन केल्यास एकूण किती हस्तांदोलने?", ["8", "9", "10", "12"], 2],
        ["संगीतातील 'सा, रे, ग, म' हे 4 स्वर विविध क्रमाने मांडल्यास किती प्रकारे रचना होते?", ["12", "16", "20", "24"], 3],
        ["3 आईस्क्रीममधून (पिस्ता, आंबा, स्ट्रॉबेरी) वेगवेगळी 2 आईस्क्रीम किती प्रकारे निवडता येतात?", ["2", "3", "4", "6"], 1],
        ["जादूच्या चौरसात प्रत्येक ओळीची व स्तंभाची बेरीज कशी असते?", ["सारखीच", "वेगवेगळी", "शून्य", "नाही"], 0],
        ["1 ते 10 मधील सम संख्या व विषम संख्यांची संख्या किती असते?", ["5 सम, 5 विषम", "4 सम, 6 विषम", "6 सम, 4 विषम", "नाही"], 0]
      ];
      u14List.forEach(r => add(u14, r[0], r[1], r[2]));
    })();

    // -------------------------------------------------------------------------
    // CLASS 4th MARATHI (20 Units), HISTORY (18 Units), EVS (13 Units)
    // -------------------------------------------------------------------------
    const MARATHI_UNITS = [
      "घटक 1 : हीच अमुची प्रार्थना",
      "घटक 2 : सरावन मईन्यात",
      "घटक 3 : कौतुकाची थाप",
      "घटक 4 : आभाळातील फरकांड्या",
      "घटक 5 : तिरंगा",
      "घटक 6 : आनंदी-आनंद गडे !",
      "घटक 7 : डोंगरदादा",
      "घटक 8 : माझ्या आठवणी",
      "घटक 9 : फुलपाखरे",
      "घटक 10 : मुकी फुले",
      "घटक 11 : बाभूळ",
      "घटक 12 : मला माझ्या आईचा अभिमान वाटतो",
      "घटक 13 : कणाकणांत विज्ञान",
      "घटक 14 : पुस्तकांच्या सहवासात",
      "घटक 15 : वासुदेव आला",
      "घटक 16 : नाते जगाशी",
      "घटक 17 : असा बनतो मोती",
      "घटक 18 : सण आला पाडव्याचा !",
      "घटक 19 : बचत",
      "घटक 20 : संतवाणी"
    ];

    const HISTORY_UNITS = [
      "घटक 1 : शिवजन्मापूर्वीचा महाराष्ट्र",
      "घटक 2 : संतांची कामगिरी",
      "घटक 3 : मराठा सरदार - भोसल्यांचे कर्तबगार घराणे",
      "घटक 4 : शिवरायांचे बालपण",
      "घटक 5 : शिवरायांचे शिक्षण",
      "घटक 6 : स्वराज्य स्थापनेची प्रतिज्ञा",
      "घटक 7 : स्वराज्याचे तोरण बांधले",
      "घटक 8 : स्वकीय शत्रूंचा बंदोबस्त",
      "घटक 9 : प्रतापगडावरील पराक्रम",
      "घटक 10 : शर्थीने खिंड लढवली",
      "घटक 11 : शाहिस्तेखानाची फजिती",
      "घटक 12 : पुरंदरचा वेढा व तह",
      "घटक 13 : आग्र्याहून सुटका",
      "घटक 14 : गड आला, पण सिंह गेला",
      "घटक 15 : एक अपूर्व सोहळा",
      "घटक 16 : दक्षिण दिग्विजय",
      "घटक 17 : अष्टप्रधान मंडळ",
      "घटक 18 : लोककल्याणकारी स्वराज्याचे व्यवस्थापन"
    ];

    const EVS_UNITS = [
      "घटक 1 : ठेवा निसर्गाचा",
      "घटक 2 : आपले शरीर",
      "घटक 3 : ग्रह व तारे",
      "घटक 4 : आपले हरित सहचर",
      "घटक 5 : गंमत ऋतू बदलांची",
      "घटक 6 : अन्न व निवारा",
      "घटक 7 : जागरूकता हीच सुरक्षा",
      "घटक 8 : स्वच्छ माझा परिसर",
      "घटक 9 : प्राण्यांच्या अद्भुत जगात",
      "घटक 10 : चला शिकू या नकाशा",
      "घटक 11 : माझा महाराष्ट्र",
      "घटक 12 : जनजीवन, वाहतूक व संदेशवहन",
      "घटक 13 : ऊर्जेशी मैत्री"
    ];

    const MARATHI_CLASS4_BANK = [];
    (function buildMarathiBank() {
      let id = 1;
      const add = (unit, qType, q, opts, ans) => {
        MARATHI_CLASS4_BANK.push({ id: id++, unit, qType, section: unit, q, opts, ans, exp: `अचूक उत्तर: (${ans + 1}) ${opts[ans]}` });
      };
      const samples = [
        ["आम्हांला हे समजले", "माणसाने माणसाशी कसे वागावे?", ["माणसासम", "रागाने", "स्वार्थाने", "द्वेषाने"], 0],
        ["एका वाक्यात उत्तरे", "सत्याचा सूर्य कधी उगवेल?", ["उद्या", "कधीच नाही", "परवा", "मागील वर्षी"], 0],
        ["खेळू या शब्दांशी", "'सूर्य' या शब्दाचा समानार्थी शब्द कोणता?", ["रवि", "चंद्र", "नभ", "वारा"], 0],
        ["खेळू या शब्दांशी", "'अंधार' या शब्दाचा विरुद्धार्थी शब्द कोणता?", ["काळोख", "प्रकाश", "रात्र", "दुःख"], 1],
        ["आम्हांला हे समजले", "कवितेतील मुख्य संदेश कोणता आहे?", ["समता व प्रेम", "राग व द्वेष", "आळस", "अहंकार"], 0]
      ];
      MARATHI_UNITS.forEach((u) => {
        samples.forEach((s) => add(u, s[0], `${u.split(" : ")[1]} — ${s[1]}`, s[2], s[3]));
      });
    })();

    const HISTORY_CLASS4_BANK = [];
    (function buildHistoryBank() {
      let id = 1;
      const add = (unit, qType, q, opts, ans) => {
        HISTORY_CLASS4_BANK.push({ id: id++, unit, qType, section: unit, q, opts, ans, exp: `अचूक उत्तर: (${ans + 1}) ${opts[ans]}` });
      };
      const core = [
        ["रिकाम्या जागा", "छत्रपती शिवाजी महाराजांचा जन्म ___ किल्ल्यावर झाला.", ["शिवनेरी", "रायगड", "राजगड", "प्रतापगड"], 0],
        ["एका वाक्यात उत्तरे", "स्वराज्य स्थापनेची प्रतिज्ञा कोठे घेतली गेली?", ["रायरेश्वराच्या देवालयात", "रायगडावर", "तोरण्यावर", "पन्हाळ्यावर"], 0],
        ["MCQ", "शिवरायांनी प्रथम जिंकलेला किल्ला कोणता?", ["तोरणा", "सिंहगड", "पुरंदर", "लोहगड"], 0],
        ["MCQ", "'गड आला, पण सिंह गेला' असे शिवराय कोणासाठी म्हणाले?", ["तानाजी मालुसरे", "बाजीप्रभू", "मुरारबाजी", "येसाजी कंक"], 0],
        ["MCQ", "शिवरायांचा राज्याभिषेक कोणत्या किल्ल्यावर झाला?", ["रायगड", "राजगड", "शिवनेरी", "प्रतापगड"], 0]
      ];
      HISTORY_UNITS.forEach((u) => {
        core.forEach((c) => add(u, c[0], `${u.split(" : ")[1]} — ${c[1]}`, c[2], c[3]));
      });
    })();

    const EVS_CLASS4_BANK = [];
    (function buildEvsBank() {
      let id = 1;
      const add = (unit, qType, q, opts, ans) => {
        EVS_CLASS4_BANK.push({ id: id++, unit, qType, section: unit, q, opts, ans, exp: `अचूक उत्तर: (${ans + 1}) ${opts[ans]}` });
      };
      const core = [
        ["रिकाम्या जागा", "पाण्याचे प्रमुख नैसर्गिक स्रोत ___ आहे.", ["पाऊस", "नळ", "टाकी", "बाटली"], 0],
        ["एका वाक्यात उत्तरे", "ओला कचरा कोणत्या रंगाच्या कचरापेटीत टाकावा?", ["हिरव्या", "निळ्या", "लाल", "पिवळ्या"], 0],
        ["MCQ", "सूर्यमालेतील सूर्यापासून सर्वात जवळचा ग्रह कोणता?", ["बुध", "शुक्र", "पृथ्वी", "मंगळ"], 0],
        ["MCQ", "महाराष्ट्रातील सर्वात लांब नदी कोणती?", ["गोदावरी", "कृष्णा", "भीमा", "कोयना"], 0],
        ["MCQ", "प्रकाश नेहमी कसा प्रवास करतो?", ["सरळ रेषेत", "वाकड्या रेषेत", "गोल आकारात", "नाही"], 0]
      ];
      EVS_UNITS.forEach((u) => {
        core.forEach((c) => add(u, c[0], `${u.split(" : ")[1]} — ${c[1]}`, c[2], c[3]));
      });
    })();

    // Deterministic Option Shuffler (keeps "वरील सर्व" at bottom)
    function shuffleQuestionOptions(qObj) {
      const keepFixed = (text) => /वरील सर्व|अ आणि ब दोन्ही|यांपैकी|सर्व सारखे|दोन्ही/.test(text);
      if (qObj.opts.some(keepFixed) || qObj.opts.length !== 4) {
        return { ...qObj, opts: [...qObj.opts] };
      }
      const correctText = qObj.opts[qObj.ans];
      const arr = [...qObj.opts];
      let seed = (qObj.id || 1) * 13 + (qObj.q || "").length * 7;
      for (let i = arr.length - 1; i > 0; i--) {
        seed = (seed * 9301 + 49297) % 233280;
        const j = Math.floor((seed / 233280) * (i + 1));
        const tmp = arr[i];
        arr[i] = arr[j];
        arr[j] = tmp;
      }
      const newAns = arr.indexOf(correctText);
      return { ...qObj, opts: arr, ans: newAns, exp: `अचूक उत्तर: (${newAns + 1}) ${correctText}` };
    }

    // =========================================================================
    // 5. APPLICATION STATE & SCREEN NAVIGATION
    // =========================================================================
    let currentStudent = null;
    let selectedClass = "इयत्ता 4 थी";
    let selectedSubject = "भाषा";
    let selectedMarathiUnit = MARATHI_UNITS[0];
    let selectedMarathiQType = "ALL";
    let selectedMathUnit = MATH_UNITS[0];
    let selectedHistoryUnit = HISTORY_UNITS[0];
    let selectedHistoryQType = "ALL";
    let selectedEvsUnit = EVS_UNITS[0];
    let selectedEvsQType = "ALL";
    let selectedScholarshipSetId = {
      "शिष्यवृत्ती पेपर एक": "p1-pyq1",
      "शिष्यवृत्ती पेपर दोन": "p2-set1"
    };

    let activeQuestions = [];
    let currentIndex = 0;
    let userAnswers = [];
    let timerSeconds = 0;
    let timerInterval = null;
    let currentReviewFilter = "wrong";
    let currentReviewSubject = "ALL";
    let activeScreenName = "start";
    let pendingDeleteStudentId = null;
    let toastTimer = null;

    const SCREENS = {
      start: document.getElementById("start-screen"),
      dashboard: document.getElementById("dashboard-screen"),
      subject: document.getElementById("subject-page-screen"),
      exam: document.getElementById("exam-screen"),
      result: document.getElementById("result-screen"),
      admin: document.getElementById("admin-screen")
    };

    function getQuestionsForSelection(cls, subj) {
      if (cls === "इयत्ता 4 थी" && subj === "भाषा") {
        let pool = MARATHI_CLASS4_BANK.filter((q) => q.unit === selectedMarathiUnit);
        if (selectedMarathiQType === "COMP") pool = pool.filter((q) => q.qType === "आम्हांला हे समजले");
        else if (selectedMarathiQType === "ONE_LINE") pool = pool.filter((q) => q.qType === "एका वाक्यात उत्तरे");
        else if (selectedMarathiQType === "WORDPLAY") pool = pool.filter((q) => q.qType === "खेळू या शब्दांशी");
        return pool.map((item, idx) => ({ ...shuffleQuestionOptions(item), id: idx + 1, section: item.unit }));
      }
      if (cls === "इयत्ता 4 थी" && subj === "गणित") {
        const pool = MATH_CLASS4_BANK.filter((q) => q.unit === selectedMathUnit);
        return pool.map((item, idx) => ({ ...shuffleQuestionOptions(item), id: idx + 1, section: item.unit }));
      }
      if (cls === "इयत्ता 4 थी" && subj === "इतिहास") {
        let pool = HISTORY_CLASS4_BANK.filter((q) => q.unit === selectedHistoryUnit);
        if (selectedHistoryQType === "FILL") pool = pool.filter((q) => q.qType === "रिकाम्या जागा");
        else if (selectedHistoryQType === "ONE_LINE") pool = pool.filter((q) => q.qType === "एका वाक्यात उत्तरे");
        else if (selectedHistoryQType === "MCQ") pool = pool.filter((q) => q.qType === "MCQ");
        return pool.map((item, idx) => ({ ...shuffleQuestionOptions(item), id: idx + 1, section: item.unit }));
      }
      if (cls === "इयत्ता 4 थी" && subj === "परिसर अभ्यास") {
        let pool = EVS_CLASS4_BANK.filter((q) => q.unit === selectedEvsUnit);
        if (selectedEvsQType === "FILL") pool = pool.filter((q) => q.qType === "रिकाम्या जागा");
        else if (selectedEvsQType === "ONE_LINE") pool = pool.filter((q) => q.qType === "एका वाक्यात उत्तरे");
        else if (selectedEvsQType === "MCQ") pool = pool.filter((q) => q.qType === "MCQ");
        return pool.map((item, idx) => ({ ...shuffleQuestionOptions(item), id: idx + 1, section: item.unit }));
      }
      if (cls === "इयत्ता 4 थी" && subj === "शिष्यवृत्ती पेपर दोन") {
        const sets = SCHOLARSHIP_PAPER_SETS["शिष्यवृत्ती पेपर दोन"] || [];
        const activeSet = sets.find((s) => s.id === selectedScholarshipSetId["शिष्यवृत्ती पेपर दोन"]) || sets[0];
        const qList = activeSet ? activeSet.questions : PAPER2_QUESTIONS;
        return qList.map((item, idx) => ({ ...item, id: idx + 1, opts: [...item.opts] }));
      }
      if (cls === "इयत्ता 4 थी" && subj === "शिष्यवृत्ती पेपर एक") {
        const sets = SCHOLARSHIP_PAPER_SETS["शिष्यवृत्ती पेपर एक"] || [];
        const activeSet = sets.find((s) => s.id === selectedScholarshipSetId["शिष्यवृत्ती पेपर एक"]) || sets[0];
        const qList = activeSet ? activeSet.questions : PAPER1_QUESTIONS;
        return qList.map((item, idx) => ({ ...item, id: idx + 1, opts: [...item.opts] }));
      }
      const rawList = SUBJECT_SIMPLE_BANKS[subj] || SUBJECT_SIMPLE_BANKS["भाषा"];
      return rawList.map((row, idx) => shuffleQuestionOptions({
        id: idx + 1, unit: `${cls} • ${subj}`, qType: "MCQ", section: `${cls} • ${subj}`,
        q: row[0], opts: [row[1], row[2], row[3], row[4]], ans: row[5],
        exp: `अचूक उत्तर: (${row[5] + 1}) ${row[row[5] + 1]}`
      }));
    }

    function showToast(msg, isError) {
      const banner = document.getElementById("toast-banner");
      document.getElementById("toast-message").textContent = msg;
      banner.className = `fixed top-4 left-1/2 -translate-x-1/2 z-[100] max-w-md w-[92%] px-4 py-3 rounded-2xl shadow-2xl flex items-center justify-between gap-3 text-xs sm:text-sm font-bold border-2 ${
        isError ? "bg-rose-950 text-white border-rose-400" : "bg-slate-900 text-white border-amber-400"
      }`;
      banner.classList.remove("hidden");
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => banner.classList.add("hidden"), 3500);
    }

    function formatTime(totalSeconds) {
      return `${String(Math.floor(totalSeconds / 60)).padStart(2, "0")}:${String(totalSeconds % 60).padStart(2, "0")}`;
    }

    function showScreen(name, pushHistory = true) {
      if (activeScreenName === "exam" && name !== "exam") stopTimer();
      Object.keys(SCREENS).forEach((k) => {
        if (SCREENS[k]) SCREENS[k].classList.toggle("hidden", k !== name);
      });
      activeScreenName = name;
      window.scrollTo({ top: 0, behavior: "smooth" });
      if (pushHistory) {
        try { window.history.pushState({ screen: name }, "", `#${name}`); } catch (e) {}
      }
    }

    function handleBackNavigation() {
      const modals = ["nav-modal", "confirm-modal", "student-topper-modal", "change-creds-modal", "delete-modal"];
      for (const id of modals) {
        const m = document.getElementById(id);
        if (m && !m.classList.contains("hidden")) { m.classList.add("hidden"); return; }
      }
      if (activeScreenName === "dashboard" || activeScreenName === "admin") {
        showScreen("start", false);
      } else if (activeScreenName === "subject") {
        updateDashboardUI();
        showScreen("dashboard", false);
      } else if (activeScreenName === "exam" || activeScreenName === "result") {
        stopTimer();
        renderSubjectDetailPage();
        showScreen("subject", false);
      }
    }

    window.addEventListener("popstate", (event) => {
      if (event.state && event.state.screen && SCREENS[event.state.screen]) {
        if (event.state.screen === "dashboard") updateDashboardUI();
        else if (event.state.screen === "subject") renderSubjectDetailPage();
        showScreen(event.state.screen, false);
      } else {
        handleBackNavigation();
      }
    });

    // =========================================================================
    // 6. PAGE 1: LOGIN LOGIC
    // =========================================================================
    function switchFirstPageTab(role) {
      const stuTab = document.getElementById("firstpage-tab-student");
      const admTab = document.getElementById("firstpage-tab-admin");
      const stuPanel = document.getElementById("firstpage-student-panel");
      const admPanel = document.getElementById("firstpage-admin-panel");
      const activeCls = "py-3 px-3 rounded-2xl font-extrabold text-xs sm:text-sm bg-gradient-to-r from-blue-900 to-indigo-900 text-amber-300 shadow-md border border-amber-400/40 transition flex items-center justify-center gap-1.5 cursor-pointer";
      const idleCls = "py-3 px-3 rounded-2xl font-extrabold text-xs sm:text-sm text-slate-700 hover:text-slate-950 transition flex items-center justify-center gap-1.5 cursor-pointer";
      document.getElementById("login-error-box").classList.add("hidden");
      document.getElementById("admin-login-error").classList.add("hidden");
      if (role === "admin") {
        admTab.className = activeCls; stuTab.className = idleCls;
        stuPanel.classList.add("hidden"); admPanel.classList.remove("hidden");
      } else {
        stuTab.className = activeCls; admTab.className = idleCls;
        admPanel.classList.add("hidden"); stuPanel.classList.remove("hidden");
      }
    }

    function performStudentLogin() {
      const idInput = document.getElementById("login-student-id").value.trim();
      const pwInput = document.getElementById("login-student-password").value.trim();
      const errBox = document.getElementById("login-error-box");
      errBox.classList.add("hidden");

      if (!idInput || !pwInput) {
        errBox.textContent = "कृपया विद्यार्थी आयडी आणि पासवर्ड दोन्ही प्रविष्ट करा.";
        errBox.classList.remove("hidden");
        return;
      }

      const students = getStudents();
      const idx = students.findIndex((s) => s.id.toLowerCase() === idInput.toLowerCase());
      if (idx === -1 || students[idx].password !== pwInput) {
        errBox.textContent = "चुकीचा विद्यार्थी आयडी किंवा पासवर्ड! कृपया दिलीप शिर्के (7038005151) यांच्याशी संपर्क साधा.";
        errBox.classList.remove("hidden");
        return;
      }

      const stu = students[idx];
      const todayISO = getTodayISO();
      const expISO = stu.expiryDate || addOneYearISO(stu.issueDate || todayISO);
      if (todayISO > expISO) {
        errBox.textContent = `या आयडीची 1 वर्षाची वैधता (${formatDisplayDate(expISO)}) रोजी संपली आहे.`;
        errBox.classList.remove("hidden");
        return;
      }

      const myDevice = getDeviceId();
      if (!stu.isDemo) {
        if (stu.boundDeviceId && stu.boundDeviceId !== myDevice) {
          errBox.textContent = "हा आयडी दुसऱ्या डिव्हाइसवर लॉक आहे (सिंगल-डिव्हाइस लॉक). कृपया एडमिनशी संपर्क साधा.";
          errBox.classList.remove("hidden");
          return;
        }
        if (!stu.boundDeviceId) {
          students[idx].boundDeviceId = myDevice;
          saveStudents(students);
        }
      }

      currentStudent = { ...students[idx], expiryDate: expISO };
      document.getElementById("dashboard-student-info").textContent = `${currentStudent.name} (ID: ${currentStudent.id})`;
      updateDashboardUI();
      showScreen("dashboard");
      showToast(`सुस्वागतम, ${currentStudent.name}!`);
    }

    function performAdminLogin() {
      const pw = document.getElementById("admin-password-input").value.trim();
      const pin = document.getElementById("admin-pin-input").value.trim();
      const errBox = document.getElementById("admin-login-error");
      errBox.classList.add("hidden");

      const creds = getAdminCreds();
      const pwOk = pw === creds.password || (creds.isDefault && pw === "abhiraj123");
      if (!pwOk || pin !== creds.pin) {
        errBox.textContent = "चुकीचा एडमिन पासवर्ड किंवा 4-अंकी सुरक्षा पिन!";
        errBox.classList.remove("hidden");
        return;
      }

      document.getElementById("admin-password-input").value = "";
      document.getElementById("admin-pin-input").value = "";
      renderAdminPanel();
      switchAdminTab("results");
      showScreen("admin");
      showToast("एडमिन पॅनेल यशस्वीरित्या उघडले!");
    }

    function copyAdminPhone() {
      const phone = "7038005151";
      try {
        const ta = document.createElement("textarea");
        ta.value = phone;
        ta.setAttribute("readonly", "");
        ta.style.position = "fixed";
        ta.style.opacity = "0";
        document.body.appendChild(ta);
        ta.select();
        document.execCommand("copy");
        document.body.removeChild(ta);
        showToast("दिलीप शिर्के यांचा संपर्क क्रमांक 7038005151 कॉपी झाला!");
      } catch (e) {
        showToast("संपर्क क्रमांक: 7038005151");
      }
    }

    // =========================================================================
    // 7. ANALYTICS HELPERS & DASHBOARD / SUBJECT DETAIL PAGE
    // =========================================================================
    function getAttemptedFromRecord(r) {
      if (typeof r.attempted === "number") return r.attempted;
      if (typeof r.correct === "number" && typeof r.wrong === "number") return r.correct + r.wrong;
      return Number(r.total || 0);
    }

    function getPerformanceMeta(pct, hasAttempts) {
      if (!hasAttempts) return { label: "अद्याप सोडवलेले नाही", barClass: "bg-slate-300", badgeClass: "bg-slate-100 text-slate-600 border-slate-200", textClass: "text-slate-500" };
      if (pct >= 90) return { label: "उत्कृष्ट कामगिरी", barClass: "bg-emerald-500", badgeClass: "bg-emerald-100 text-emerald-800 border-emerald-300", textClass: "text-emerald-700" };
      if (pct >= 75) return { label: "खूप छान", barClass: "bg-indigo-500", badgeClass: "bg-indigo-100 text-indigo-800 border-indigo-300", textClass: "text-indigo-700" };
      if (pct >= 50) return { label: "चांगला सराव", barClass: "bg-amber-500", badgeClass: "bg-amber-100 text-amber-900 border-amber-300", textClass: "text-amber-700" };
      return { label: "अधिक सराव हवा", barClass: "bg-rose-500", badgeClass: "bg-rose-100 text-rose-800 border-rose-300", textClass: "text-rose-700" };
    }

    function computeSubjectAnalysis(studentId, cls, subj, unitFilter = null, qTypeFilter = null) {
      const results = getResults().filter((r) => {
        if (studentId && r.studentId !== studentId) return false;
        if (r.cls !== cls || r.subj !== subj) return false;
        if (unitFilter && r.unitLabel !== unitFilter) return false;
        if (qTypeFilter && qTypeFilter !== "ALL" && r.qTypeFilter && r.qTypeFilter !== qTypeFilter) return false;
        return true;
      });

      let solved = 0, obtained = 0, totalPossible = 0, correct = 0, wrong = 0;
      results.forEach((r) => {
        solved += getAttemptedFromRecord(r);
        obtained += Number(r.obtained || 0);
        totalPossible += Number(r.total || 0);
        correct += typeof r.correct === "number" ? r.correct : Number(r.obtained || 0);
        wrong += typeof r.wrong === "number" ? r.wrong : Math.max(0, getAttemptedFromRecord(r) - Number(r.obtained || 0));
      });
      const pct = totalPossible > 0 ? Number(((obtained / totalPossible) * 100).toFixed(1)) : 0;
      return { attempts: results.length, solved, obtained, totalPossible, correct, wrong, pct, results };
    }

    function updateDashboardUI() {
      const isClass1Or2 = selectedClass === "इयत्ता 1 ली" || selectedClass === "इयत्ता 2 री";
      const isClass4 = selectedClass === "इयत्ता 4 थी";

      document.getElementById("class4-scholarship-tabs").classList.toggle("hidden", !isClass4);

      if (isClass1Or2 && (selectedSubject === "परिसर अभ्यास" || selectedSubject === "इतिहास")) {
        selectedSubject = "भाषा";
      }
      if (!isClass4 && (selectedSubject === "शिष्यवृत्ती पेपर एक" || selectedSubject === "शिष्यवृत्ती पेपर दोन")) {
        selectedSubject = "भाषा";
      }

      document.querySelectorAll(".class-tab-btn").forEach((btn) => {
        const active = btn.getAttribute("data-class") === selectedClass;
        btn.className = `class-tab-btn py-3.5 px-3 rounded-2xl font-extrabold text-sm sm:text-base border-2 transition flex flex-col items-center justify-center gap-1 cursor-pointer ${
          active ? "bg-gradient-to-br from-blue-900 to-indigo-900 text-amber-300 border-amber-400 shadow-lg scale-[1.02]" : "bg-slate-50 text-slate-800 border-slate-200 hover:border-blue-400 hover:bg-blue-50/60"
        }`;
      });

      const stuId = currentStudent ? currentStudent.id : null;
      document.querySelectorAll(".subject-tab-btn").forEach((btn) => {
        const subj = btn.getAttribute("data-subject");
        if (isClass1Or2 && (subj === "परिसर अभ्यास" || subj === "इतिहास")) {
          btn.classList.add("hidden");
          btn.classList.remove("flex");
          return;
        }
        const active = subj === selectedSubject;
        const isSchol = btn.closest("#class4-scholarship-tabs") !== null;
        const isEng = subj === "इंग्रजी";
        const meta = SUBJECT_METADATA[subj] || { icon: "📘" };
        const stats = computeSubjectAnalysis(stuId, selectedClass, subj);
        const perf = getPerformanceMeta(stats.pct, stats.attempts > 0);
        const barWidth = Math.min(100, Math.max(0, stats.pct));

        btn.className = `subject-tab-btn ${
          isSchol ? "p-3" : isEng ? (isClass1Or2 ? "col-span-2 sm:col-span-1 p-3" : "col-span-2 sm:col-span-2 p-3") : "p-3"
        } rounded-2xl font-extrabold text-sm border-2 transition flex flex-col items-center justify-between gap-1.5 text-center cursor-pointer ${
          active ? "bg-gradient-to-r from-amber-500 via-yellow-400 to-amber-500 text-slate-950 border-blue-900 shadow-lg scale-[1.01]" : "bg-slate-50 text-slate-800 border-slate-200 hover:border-amber-400 hover:bg-amber-50/60"
        }`;

        btn.innerHTML = `
          <div class="flex items-center justify-center gap-1.5 font-extrabold ${isSchol ? "text-sm sm:text-base" : "text-xs sm:text-sm"} leading-tight">
            <span class="text-lg sm:text-xl leading-none">${meta.icon}</span>
            <span>${escapeHtml(subj)}</span>
          </div>
          <div class="w-full rounded-xl px-2.5 py-2 text-[10.5px] sm:text-[11px] space-y-1 border ${active ? "bg-blue-950/90 text-sky-100 border-blue-950/40" : "bg-white text-slate-700 border-slate-200/90"}">
            <div class="flex items-center justify-between gap-1">
              <span class="${active ? "text-sky-200" : "text-slate-500"} font-semibold">सोडवलेले:</span>
              <span class="${active ? "text-white" : "text-blue-900"} font-black tabular-nums">${stats.solved}</span>
            </div>
            <div class="flex items-center justify-between gap-1">
              <span class="${active ? "text-sky-200" : "text-slate-500"} font-semibold">प्राप्त गुण:</span>
              <span class="${active ? "text-amber-300" : "text-emerald-700"} font-black tabular-nums">${stats.obtained}/${stats.totalPossible}</span>
            </div>
            <div class="flex items-center justify-between gap-1">
              <span class="${active ? "text-sky-200" : "text-slate-500"} font-semibold">टक्केवारी:</span>
              <span class="${active ? "text-emerald-300" : perf.textClass} font-black tabular-nums">${stats.pct}%</span>
            </div>
            <div class="w-full h-1.5 rounded-full overflow-hidden ${active ? "bg-white/20" : "bg-slate-200"}">
              <div class="h-full rounded-full transition-all duration-300 ${active ? "bg-amber-400" : perf.barClass}" style="width: ${barWidth}%;"></div>
            </div>
          </div>
        `;
      });

      document.getElementById("selected-combo-label").textContent = `${selectedClass} • ${selectedSubject}`;
      const selStats = computeSubjectAnalysis(stuId, selectedClass, selectedSubject);
      document.getElementById("selected-combo-stats-badge").textContent = `सोडवलेले: ${selStats.solved} | गुण: ${selStats.obtained}/${selStats.totalPossible} | ${selStats.pct}%`;
    }

    function renderSubjectDetailPage() {
      const meta = SUBJECT_METADATA[selectedSubject] || SUBJECT_METADATA["भाषा"];
      document.getElementById("subject-page-class-badge").textContent = selectedClass;
      document.getElementById("subject-page-icon").textContent = meta.icon;
      document.getElementById("subject-page-subtitle").textContent = `${selectedClass} • सराव प्रश्नपत्रिका`;
      document.getElementById("subject-page-title").textContent = selectedSubject;
      document.getElementById("subject-page-desc").textContent = meta.desc;
      document.getElementById("subject-page-topics").innerHTML = meta.topics.map((t) => `<li>${escapeHtml(t)}</li>`).join("");

      const box = document.getElementById("unit-config-box");
      const scholBox = document.getElementById("scholarship-sets-box");
      const startMainBtn = document.getElementById("start-subject-test-btn");
      const boxTitle = document.getElementById("config-box-title");
      const boxBadge = document.getElementById("config-box-badge");
      const unitLabel = document.getElementById("config-unit-label");
      const unitSel = document.getElementById("unit-select");
      const qtypeSel = document.getElementById("qtype-select");

      const isScholPaper = selectedClass === "इयत्ता 4 थी" && (selectedSubject === "शिष्यवृत्ती पेपर एक" || selectedSubject === "शिष्यवृत्ती पेपर दोन");
      if (isScholPaper) {
        box.classList.add("hidden");
        scholBox.classList.remove("hidden");
        startMainBtn.classList.add("hidden");
        renderScholarshipSetsList();
      } else {
        scholBox.classList.add("hidden");
        startMainBtn.classList.remove("hidden");
      }

      if (selectedClass === "इयत्ता 4 थी" && selectedSubject === "भाषा") {
        box.classList.remove("hidden");
        boxTitle.innerHTML = `<span>🗣️</span><span>इयत्ता 4 थी भाषा (मराठी बालभारती) — घटक व प्रश्न प्रकार</span>`;
        boxBadge.textContent = "20 घटक • 800 प्रश्न";
        unitLabel.textContent = "1. घटक निवडा (घटक 1 ते 20)";
        unitSel.innerHTML = MARATHI_UNITS.map((u) => `<option value="${escapeHtml(u)}">${escapeHtml(u)}</option>`).join("");
        qtypeSel.innerHTML = `
          <option value="ALL">सर्व प्रकार (40 प्रश्न)</option>
          <option value="COMP">आम्हांला हे समजले (10 प्रश्न)</option>
          <option value="ONE_LINE">एका वाक्यात उत्तरे (10 प्रश्न)</option>
          <option value="WORDPLAY">खेळू या शब्दांशी (20 प्रश्न)</option>
        `;
        unitSel.value = selectedMarathiUnit;
        qtypeSel.value = selectedMarathiQType;
      } else if (selectedClass === "इयत्ता 4 थी" && selectedSubject === "गणित") {
        box.classList.remove("hidden");
        boxTitle.innerHTML = `<span>➗</span><span>इयत्ता 4 थी गणित (आकृत्यांसह MCQ) — घटक निवडा</span>`;
        boxBadge.textContent = "14 घटक • 320+ प्रश्न";
        unitLabel.textContent = "1. घटक निवडा (घटक 1 ते 14)";
        unitSel.innerHTML = MATH_UNITS.map((u) => `<option value="${escapeHtml(u)}">${escapeHtml(u)}</option>`).join("");
        qtypeSel.innerHTML = `<option value="ALL">बहुपर्यायी प्रश्न (आकृत्यांसह)</option>`;
        unitSel.value = selectedMathUnit;
        qtypeSel.value = "ALL";
      } else if (selectedClass === "इयत्ता 4 थी" && selectedSubject === "इतिहास") {
        box.classList.remove("hidden");
        boxTitle.innerHTML = `<span>🏰</span><span>इयत्ता 4 थी इतिहास — घटक व प्रश्न प्रकार</span>`;
        boxBadge.textContent = "18 घटक • 810 प्रश्न";
        unitLabel.textContent = "1. घटक निवडा (घटक 1 ते 18)";
        unitSel.innerHTML = HISTORY_UNITS.map((u) => `<option value="${escapeHtml(u)}">${escapeHtml(u)}</option>`).join("");
        qtypeSel.innerHTML = `
          <option value="ALL">सर्व प्रकार (45 प्रश्न)</option>
          <option value="FILL">रिकाम्या जागा भरा (10 प्रश्न)</option>
          <option value="ONE_LINE">एका वाक्यात उत्तरे (10 प्रश्न)</option>
          <option value="MCQ">बहुपर्यायी प्रश्न (25 प्रश्न)</option>
        `;
        unitSel.value = selectedHistoryUnit;
        qtypeSel.value = selectedHistoryQType;
      } else if (selectedClass === "इयत्ता 4 थी" && selectedSubject === "परिसर अभ्यास") {
        box.classList.remove("hidden");
        boxTitle.innerHTML = `<span>🌍</span><span>इयत्ता 4 थी परिसर अभ्यास — घटक व प्रश्न प्रकार</span>`;
        boxBadge.textContent = "13 घटक • 585 प्रश्न";
        unitLabel.textContent = "1. घटक निवडा (घटक 1 ते 13)";
        unitSel.innerHTML = EVS_UNITS.map((u) => `<option value="${escapeHtml(u)}">${escapeHtml(u)}</option>`).join("");
        qtypeSel.innerHTML = `
          <option value="ALL">सर्व प्रकार (45 प्रश्न)</option>
          <option value="FILL">रिकाम्या जागा भरा (10 प्रश्न)</option>
          <option value="ONE_LINE">एका वाक्यात उत्तरे (10 प्रश्न)</option>
          <option value="MCQ">बहुपर्यायी प्रश्न (25 प्रश्न)</option>
        `;
        unitSel.value = selectedEvsUnit;
        qtypeSel.value = selectedEvsQType;
      } else {
        box.classList.add("hidden");
      }

      updateSubjectCountsPreview();
    }

    function renderScholarshipSetsList() {
      const sets = SCHOLARSHIP_PAPER_SETS[selectedSubject] || [];
      const stuId = currentStudent ? currentStudent.id : null;
      const listEl = document.getElementById("scholarship-sets-list");
      document.getElementById("scholarship-sets-title").innerHTML = `<span>📚</span><span>${escapeHtml(selectedSubject)} — सराव प्रश्नपत्रिका संच</span>`;
      document.getElementById("scholarship-sets-badge").textContent = `${sets.length} संच उपलब्ध`;

      listEl.innerHTML = sets.map((s) => {
        const stats = computeSubjectAnalysis(stuId, selectedClass, selectedSubject, s.title);
        const perf = getPerformanceMeta(stats.pct, stats.attempts > 0);
        const totalQs = s.questions.length;
        const barW = Math.min(100, Math.max(0, stats.pct));
        return `
          <div class="bg-white rounded-2xl border-2 border-amber-200 hover:border-blue-700 p-4 shadow-sm transition flex flex-col gap-3">
            <div class="flex flex-wrap items-start justify-between gap-2">
              <div class="min-w-0">
                <h4 class="text-sm sm:text-base font-black text-blue-950">${escapeHtml(s.title)}</h4>
                <p class="text-[11px] sm:text-xs font-semibold text-slate-500 mt-0.5">${escapeHtml(s.subtitle)}</p>
              </div>
              <span class="px-2.5 py-0.5 rounded-full text-[10px] sm:text-[11px] font-extrabold border ${perf.badgeClass}">${perf.label}</span>
            </div>

            <div class="grid grid-cols-3 gap-2 text-center bg-slate-50 rounded-xl p-2.5 border border-slate-200 text-[11px] sm:text-xs">
              <div>
                <div class="text-slate-500 font-semibold">सोडवलेले</div>
                <div class="font-black text-blue-900 tabular-nums">${stats.solved}</div>
              </div>
              <div>
                <div class="text-slate-500 font-semibold">प्राप्त गुण</div>
                <div class="font-black text-emerald-700 tabular-nums">${stats.obtained}/${stats.attempts > 0 ? stats.totalPossible : totalQs}</div>
              </div>
              <div>
                <div class="text-slate-500 font-semibold">टक्केवारी</div>
                <div class="font-black ${stats.attempts > 0 ? perf.textClass : "text-amber-700"} tabular-nums">${stats.pct}%</div>
              </div>
            </div>

            <div class="w-full h-1.5 bg-slate-200 rounded-full overflow-hidden">
              <div class="h-full rounded-full transition-all duration-300 ${stats.attempts > 0 ? perf.barClass : "bg-amber-400"}" style="width: ${barW}%;"></div>
            </div>

            <button type="button" data-schol-set-id="${escapeHtml(s.id)}" class="btn-start-schol-set w-full py-3 px-4 rounded-xl bg-gradient-to-r from-amber-500 via-yellow-400 to-amber-500 hover:from-amber-400 hover:to-yellow-300 text-slate-950 font-black text-xs sm:text-sm shadow transition flex items-center justify-center gap-2 cursor-pointer">
              <span>सराव सुरू करा</span>
              <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6" />
              </svg>
            </button>
          </div>
        `;
      }).join("");

      listEl.querySelectorAll(".btn-start-schol-set").forEach((btn) => {
        btn.addEventListener("click", () => {
          selectedScholarshipSetId[selectedSubject] = btn.getAttribute("data-schol-set-id");
          startActiveExam();
        });
      });
    }

    function updateSubjectCountsPreview() {
      const previewList = getQuestionsForSelection(selectedClass, selectedSubject);
      const availableCount = previewList.length;
      const stuId = currentStudent ? currentStudent.id : null;

      const isMar4 = selectedClass === "इयत्ता 4 थी" && selectedSubject === "भाषा";
      const isMath4 = selectedClass === "इयत्ता 4 थी" && selectedSubject === "गणित";
      const isHist4 = selectedClass === "इयत्ता 4 थी" && selectedSubject === "इतिहास";
      const isEvs4 = selectedClass === "इयत्ता 4 थी" && selectedSubject === "परिसर अभ्यास";
      const activeUnit = isMar4 ? selectedMarathiUnit : isMath4 ? selectedMathUnit : isHist4 ? selectedHistoryUnit : isEvs4 ? selectedEvsUnit : null;
      const activeQType = isMar4 ? selectedMarathiQType : isHist4 ? selectedHistoryQType : isEvs4 ? selectedEvsQType : "ALL";

      const stats = computeSubjectAnalysis(stuId, selectedClass, selectedSubject, activeUnit, activeQType);
      const perf = getPerformanceMeta(stats.pct, stats.attempts > 0);
      const barWidth = Math.min(100, Math.max(0, stats.pct));

      document.getElementById("subject-page-solved-count").textContent = stats.solved;
      document.getElementById("subject-page-solved-sub").textContent = stats.attempts > 0 ? `उपलब्ध ${availableCount} प्रश्न • ${stats.attempts} चाचणी` : `उपलब्ध ${availableCount} प्रश्न`;
      document.getElementById("subject-page-obtained-marks").textContent = `${stats.obtained} / ${stats.attempts > 0 ? stats.totalPossible : availableCount}`;
      document.getElementById("subject-page-marks-sub").textContent = stats.attempts > 0 ? `बरोबर: ${stats.correct} • चूक: ${stats.wrong}` : `प्रत्येक प्रश्नास 1 गुण`;

      const pctEl = document.getElementById("subject-page-pct");
      pctEl.textContent = `${stats.pct}%`;
      pctEl.className = `text-2xl sm:text-3xl font-black tabular-nums ${stats.attempts > 0 ? perf.textClass : "text-amber-700"}`;

      const barEl = document.getElementById("subject-page-pct-bar");
      barEl.className = `h-full rounded-full transition-all duration-300 ${stats.attempts > 0 ? perf.barClass : "bg-amber-400"}`;
      barEl.style.width = `${barWidth}%`;

      const badgeEl = document.getElementById("subject-page-pct-badge");
      badgeEl.className = `inline-block px-2 py-0.5 rounded-full text-[10px] font-extrabold border ${perf.badgeClass}`;
      badgeEl.textContent = perf.label;

      const panelEl = document.getElementById("subject-page-analysis-panel");
      const overall = computeSubjectAnalysis(stuId, selectedClass, selectedSubject);
      if (overall.attempts === 0) {
        panelEl.innerHTML = `
          <div class="flex items-center justify-between gap-2 text-xs sm:text-sm">
            <div class="font-extrabold text-slate-800">विषय विश्लेषण (${escapeHtml(selectedSubject)})</div>
            <span class="px-2.5 py-0.5 rounded-full bg-slate-200 text-slate-700 text-[11px] font-bold">0 चाचण्या</span>
          </div>
          <p class="text-xs text-slate-600 leading-relaxed">चाचणी पूर्ण करताच येथे <strong>सोडवलेले प्रश्न</strong>, <strong>प्राप्त गुण</strong> आणि <strong>टक्केवारी</strong> यांचे घटकनिहाय विश्लेषण दिसेल.</p>
        `;
        return;
      }

      const grouped = {};
      overall.results.forEach((r) => {
        const key = r.unitLabel || `${r.cls} • ${r.subj}`;
        if (!grouped[key]) grouped[key] = { label: key, solved: 0, obtained: 0, total: 0 };
        grouped[key].solved += getAttemptedFromRecord(r);
        grouped[key].obtained += Number(r.obtained || 0);
        grouped[key].total += Number(r.total || 0);
      });

      const rowsHtml = Object.values(grouped).map((g) => {
        const gPct = g.total > 0 ? Number(((g.obtained / g.total) * 100).toFixed(1)) : 0;
        const gPerf = getPerformanceMeta(gPct, true);
        return `
          <tr class="hover:bg-slate-50">
            <td class="py-2 px-3 font-bold text-slate-800">${escapeHtml(g.label)}</td>
            <td class="py-2 px-2 text-center font-bold text-blue-900 tabular-nums">${g.solved}</td>
            <td class="py-2 px-2 text-center font-black text-emerald-700 tabular-nums">${g.obtained}/${g.total}</td>
            <td class="py-2 px-2 text-center font-black ${gPerf.textClass} tabular-nums">${gPct}%</td>
          </tr>
        `;
      }).join("");

      const oPerf = getPerformanceMeta(overall.pct, true);
      panelEl.innerHTML = `
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div class="text-xs sm:text-sm font-black text-blue-950">एकत्रित विषय विश्लेषण (${escapeHtml(selectedSubject)})</div>
          <span class="px-2.5 py-0.5 rounded-full text-[11px] font-extrabold border ${oPerf.badgeClass} tabular-nums">
            सोडवलेले: ${overall.solved} • गुण: ${overall.obtained}/${overall.totalPossible} • ${overall.pct}%
          </span>
        </div>
        <div class="overflow-x-auto rounded-xl border border-slate-200 bg-white">
          <table class="w-full text-left border-collapse text-[11px] sm:text-xs">
            <thead>
              <tr class="bg-blue-950 text-amber-300 font-extrabold">
                <th class="py-2 px-3">घटक / विषय</th>
                <th class="py-2 px-2 text-center">सोडवलेले</th>
                <th class="py-2 px-2 text-center">प्राप्त गुण</th>
                <th class="py-2 px-2 text-center">टक्केवारी</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200">${rowsHtml}</tbody>
          </table>
        </div>
      `;
    }

    // =========================================================================
    // 8. PAGE 4: EXAM ENGINE
    // =========================================================================
    function startTimer() {
      stopTimer();
      timerSeconds = 0;
      document.getElementById("timer-display").textContent = "00:00";
      timerInterval = setInterval(() => {
        timerSeconds++;
        document.getElementById("timer-display").textContent = formatTime(timerSeconds);
      }, 1000);
    }

    function stopTimer() {
      if (timerInterval) { clearInterval(timerInterval); timerInterval = null; }
    }

    function getAnsweredCount() {
      return userAnswers.filter((a) => a !== null).length;
    }

    function startActiveExam() {
      activeQuestions = getQuestionsForSelection(selectedClass, selectedSubject);
      if (!activeQuestions.length) { showToast("या घटकात प्रश्न उपलब्ध नाहीत.", true); return; }
      currentIndex = 0;
      userAnswers = new Array(activeQuestions.length).fill(null);
      startTimer();
      renderQuestion();
      showScreen("exam");
    }

    function renderQuestion() {
      const qObj = activeQuestions[currentIndex];
      const total = activeQuestions.length;
      document.getElementById("question-counter").textContent = `प्रश्न ${qObj.id} / ${total}`;
      document.getElementById("section-badge").textContent = qObj.section;
      document.getElementById("section-badge-mobile").textContent = qObj.section;
      document.getElementById("q-number-label").textContent = `प्र. ${qObj.id}`;
      document.getElementById("answered-count-inline").textContent = getAnsweredCount();
      document.getElementById("total-count-inline").textContent = total;
      document.getElementById("progress-bar").style.width = `${((currentIndex + 1) / total) * 100}%`;

      // Render optional passage / poem / dialogue / advertisement / context box above question
      const passageBox = document.getElementById("question-passage-container");
      const passageTitleEl = document.getElementById("question-passage-title");
      const passageTextEl = document.getElementById("question-passage-text");
      const pText = qObj.passageText || qObj.passage || qObj.contextText || "";
      if (passageBox && passageTitleEl && passageTextEl) {
        if (pText) {
          passageTitleEl.textContent = qObj.passageTitle || qObj.contextTitle || "सूचना / उतारा";
          passageTextEl.textContent = pText;
          passageBox.classList.remove("hidden");
        } else {
          passageTextEl.textContent = "";
          passageBox.classList.add("hidden");
        }
      }

      document.getElementById("question-text").textContent = qObj.q;

      // Render optional inline SVG diagram
      const svgBox = document.getElementById("question-svg-container");
      if (qObj.svg) {
        svgBox.innerHTML = qObj.svg;
        svgBox.classList.remove("hidden");
      } else {
        svgBox.innerHTML = "";
        svgBox.classList.add("hidden");
      }

      const optionsBox = document.getElementById("options-container");
      optionsBox.innerHTML = "";
      qObj.opts.forEach((optText, idx) => {
        const isSelected = userAnswers[currentIndex] === idx;
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = `w-full text-left p-4 rounded-2xl border-2 transition-all flex items-center gap-3.5 cursor-pointer ${
          isSelected ? "border-blue-900 bg-amber-50 shadow-sm" : "border-slate-200 bg-white hover:border-blue-400 hover:bg-slate-50"
        }`;
        btn.innerHTML = `
          <span class="w-9 h-9 rounded-xl flex items-center justify-center font-black text-sm shrink-0 transition ${isSelected ? "bg-blue-900 text-amber-300" : "bg-slate-100 text-slate-700"}">${idx + 1}</span>
          <span class="text-sm sm:text-base font-medium ${isSelected ? "text-blue-950 font-bold" : "text-slate-800"} leading-snug">${escapeHtml(optText)}</span>
        `;
        btn.addEventListener("click", () => { userAnswers[currentIndex] = idx; renderQuestion(); });
        optionsBox.appendChild(btn);
      });

      document.getElementById("prev-btn").disabled = currentIndex === 0;
      document.getElementById("next-btn").disabled = currentIndex === total - 1;
    }

    function renderNavigator() {
      const answered = getAnsweredCount();
      const total = activeQuestions.length;
      document.getElementById("nav-modal-title").textContent = `प्रश्न नकाशा (${total} प्रश्न)`;
      document.getElementById("nav-answered-count").textContent = answered;
      document.getElementById("nav-unanswered-count").textContent = total - answered;

      const container = document.getElementById("nav-grid-container");
      container.innerHTML = "";
      const grid = document.createElement("div");
      grid.className = "grid grid-cols-5 sm:grid-cols-8 gap-2";
      activeQuestions.forEach((qObj, idx) => {
        const b = document.createElement("button");
        b.type = "button";
        b.textContent = qObj.id;
        b.className = `h-10 rounded-xl font-bold text-sm transition cursor-pointer flex items-center justify-center ${
          idx === currentIndex ? "border-2 border-blue-900 bg-amber-100 text-blue-950 ring-2 ring-amber-300"
          : userAnswers[idx] !== null ? "bg-emerald-500 hover:bg-emerald-600 text-white"
          : "bg-slate-100 hover:bg-slate-200 text-slate-700"
        }`;
        b.addEventListener("click", () => {
          currentIndex = idx;
          renderQuestion();
          document.getElementById("nav-modal").classList.add("hidden");
        });
        grid.appendChild(b);
      });
      container.appendChild(grid);
    }

    function openSubmitConfirmation() {
      const answered = getAnsweredCount();
      const unanswered = activeQuestions.length - answered;
      document.getElementById("confirm-answered").textContent = answered;
      document.getElementById("confirm-unanswered").textContent = unanswered;
      document.getElementById("confirm-message").textContent = unanswered > 0
        ? `तुमचे ${unanswered} प्रश्न अजून बाकी आहेत. तरीही चाचणी सबमिट करायची का?`
        : `तुम्ही सर्व ${activeQuestions.length} प्रश्न सोडवले आहेत! निकाल पाहण्यासाठी सबमिट करा.`;
      document.getElementById("confirm-modal").classList.remove("hidden");
    }

    // =========================================================================
    // 9. PAGE 5: RESULT SCREEN
    // =========================================================================
    function finishExam() {
      stopTimer();
      document.getElementById("confirm-modal").classList.add("hidden");

      const total = activeQuestions.length;
      const marksPerQ = activeQuestions[0] && activeQuestions[0].marks ? activeQuestions[0].marks : 1;
      let correct = 0, wrong = 0, unanswered = 0;
      const secMap = {}, unitMap = {}, typeMap = {};

      activeQuestions.forEach((qObj, idx) => {
        const ans = userAnswers[idx];
        const secKey = qObj.section || `${selectedClass} • ${selectedSubject}`;
        const unitKey = qObj.unit || secKey;
        const typeKey = qObj.qType || "MCQ";

        if (!secMap[secKey]) secMap[secKey] = { name: secKey, total: 0, correct: 0, wrong: 0, unanswered: 0 };
        if (!unitMap[unitKey]) unitMap[unitKey] = { name: unitKey, total: 0, correct: 0, wrong: 0, unanswered: 0 };
        if (!typeMap[typeKey]) typeMap[typeKey] = { name: typeKey, total: 0, correct: 0 };

        secMap[secKey].total++; unitMap[unitKey].total++; typeMap[typeKey].total++;
        if (ans === null) { unanswered++; secMap[secKey].unanswered++; unitMap[unitKey].unanswered++; }
        else if (ans === qObj.ans) { correct++; secMap[secKey].correct++; unitMap[unitKey].correct++; typeMap[typeKey].correct++; }
        else { wrong++; secMap[secKey].wrong++; unitMap[unitKey].wrong++; }
      });

      const obtainedMarks = correct * marksPerQ;
      const totalMaxMarks = total * marksPerQ;
      const toRows = (map) => Object.values(map).map((r) => ({ ...r, pct: r.total > 0 ? Number(((r.correct / r.total) * 100).toFixed(1)) : 0 }));
      const subjectBreakdown = toRows(secMap);
      const unitBreakdown = toRows(unitMap);
      const qtypeBreakdown = Object.values(typeMap);
      const pct = total > 0 ? Number(((correct / total) * 100).toFixed(1)) : 0;

      const stu = currentStudent || { id: "guest", name: "विद्यार्थी", school: "" };
      const unitLabel = selectedClass === "इयत्ता 4 थी" && selectedSubject === "भाषा" ? selectedMarathiUnit
        : selectedClass === "इयत्ता 4 थी" && selectedSubject === "गणित" ? selectedMathUnit
        : selectedClass === "इयत्ता 4 थी" && selectedSubject === "इतिहास" ? selectedHistoryUnit
        : selectedClass === "इयत्ता 4 थी" && selectedSubject === "परिसर अभ्यास" ? selectedEvsUnit
        : (selectedClass === "इयत्ता 4 थी" && (selectedSubject === "शिष्यवृत्ती पेपर एक" || selectedSubject === "शिष्यवृत्ती पेपर दोन"))
          ? ((SCHOLARSHIP_PAPER_SETS[selectedSubject] || []).find((s) => s.id === selectedScholarshipSetId[selectedSubject])?.title || `${selectedClass} • ${selectedSubject}`)
        : `${selectedClass} • ${selectedSubject}`;

      const record = {
        id: "RES-" + Date.now(), studentId: stu.id, studentName: stu.name, school: stu.school || "",
        cls: selectedClass, subj: selectedSubject, combo: `${selectedClass} • ${selectedSubject}`, unitLabel,
        attempted: correct + wrong, correct, wrong, unanswered,
        qTypeFilter: selectedClass === "इयत्ता 4 थी" && selectedSubject === "भाषा" ? selectedMarathiQType
          : selectedClass === "इयत्ता 4 थी" && selectedSubject === "इतिहास" ? selectedHistoryQType
          : selectedClass === "इयत्ता 4 थी" && selectedSubject === "परिसर अभ्यास" ? selectedEvsQType : "ALL",
        obtained: obtainedMarks, total: totalMaxMarks, pct, timeSeconds: timerSeconds, timeStr: formatTime(timerSeconds),
        dateStr: formatDisplayDate(getTodayISO()), monthKey: getCurrentMonthKey(),
        subjectBreakdown, unitBreakdown, qtypeBreakdown
      };

      const results = getResults();
      results.unshift(record);
      saveResults(results);

      document.getElementById("result-paper-subtitle").textContent = `SCHOLAR HUB • ${selectedClass} • ${selectedSubject}`;
      document.getElementById("result-student-info").textContent = `${stu.name} (ID: ${stu.id})${stu.school ? " | " + stu.school : ""}`;
      document.getElementById("score-obtained").textContent = obtainedMarks;
      document.getElementById("score-total-max").textContent = totalMaxMarks;
      document.getElementById("score-percentage").textContent = `${pct}%`;
      document.getElementById("result-time").textContent = record.timeStr;
      document.getElementById("stat-correct").textContent = correct;
      document.getElementById("stat-wrong").textContent = wrong;
      document.getElementById("stat-unanswered").textContent = unanswered;

      const badge = document.getElementById("grade-badge");
      const perf = getPerformanceMeta(pct, true);
      badge.className = `px-5 py-3.5 rounded-2xl text-center font-bold text-sm sm:text-base max-w-xs border ${perf.badgeClass}`;
      badge.textContent = perf.label;

      document.getElementById("subject-result-cards").innerHTML = subjectBreakdown.map((r) => `
        <div class="bg-blue-50/70 border border-blue-200 rounded-2xl p-4 space-y-2">
          <div class="flex items-center justify-between gap-2">
            <span class="text-xs sm:text-sm font-extrabold text-blue-950">${escapeHtml(r.name)}</span>
            <span class="px-2 py-0.5 rounded-lg bg-blue-900 text-amber-300 text-xs font-black">${r.pct}%</span>
          </div>
          <div class="w-full h-2.5 bg-blue-100 rounded-full overflow-hidden">
            <div class="h-full bg-gradient-to-r from-blue-700 to-amber-500" style="width:${r.pct}%;"></div>
          </div>
          <div class="text-xs font-bold text-slate-600">गुण: ${r.correct}/${r.total} (बरोबर: ${r.correct} • चूक: ${r.wrong})</div>
        </div>
      `).join("");

      const buildRow = (r) => `
        <tr class="hover:bg-slate-50">
          <td class="py-3 px-4 font-bold text-slate-900">${escapeHtml(r.name)}</td>
          <td class="py-3 px-3 text-center">${r.total}</td>
          <td class="py-3 px-3 text-center text-blue-900 font-black">${r.correct}</td>
          <td class="py-3 px-3 text-center text-emerald-700">${r.correct}</td>
          <td class="py-3 px-3 text-center text-rose-600">${r.wrong}</td>
          <td class="py-3 px-3 text-center font-black">${r.pct}%</td>
        </tr>
      `;
      document.getElementById("subject-marksheet-tbody").innerHTML = subjectBreakdown.map(buildRow).join("");
      document.getElementById("unit-marksheet-tbody").innerHTML = unitBreakdown.map(buildRow).join("");

      document.getElementById("qtype-result-badges").innerHTML = qtypeBreakdown.map((t) => `
        <div class="bg-indigo-50 border border-indigo-200 rounded-2xl p-3 flex items-center justify-between text-xs font-bold">
          <span class="text-indigo-950">${escapeHtml(t.name)}</span>
          <span class="px-2.5 py-1 rounded-lg bg-white text-indigo-800 border border-indigo-200 font-black">${t.correct}/${t.total}</span>
        </div>
      `).join("");

      const revFilter = document.getElementById("review-subject-filter");
      revFilter.innerHTML = `<option value="ALL">सर्व घटक</option>` + unitBreakdown.map((u) => `<option value="${escapeHtml(u.name)}">${escapeHtml(u.name)}</option>`).join("");
      currentReviewSubject = "ALL";
      currentReviewFilter = (wrong + unanswered > 0) ? "wrong" : "all";
      updateReviewTabsUI();
      renderReviewList();
      showScreen("result");
    }

    function updateReviewTabsUI() {
      const tabW = document.getElementById("tab-wrong");
      const tabA = document.getElementById("tab-all");
      if (currentReviewFilter === "wrong") {
        tabW.className = "px-3.5 py-1.5 rounded-lg text-xs font-extrabold bg-white text-blue-900 shadow-sm cursor-pointer";
        tabA.className = "px-3.5 py-1.5 rounded-lg text-xs font-extrabold text-slate-600 cursor-pointer";
      } else {
        tabA.className = "px-3.5 py-1.5 rounded-lg text-xs font-extrabold bg-white text-blue-900 shadow-sm cursor-pointer";
        tabW.className = "px-3.5 py-1.5 rounded-lg text-xs font-extrabold text-slate-600 cursor-pointer";
      }
    }

    function renderReviewList() {
      const container = document.getElementById("review-container");
      const items = activeQuestions
        .map((qObj, idx) => ({ qObj, userAns: userAnswers[idx], isCorrect: userAnswers[idx] === qObj.ans }))
        .filter(({ qObj, isCorrect }) => {
          if (currentReviewFilter === "wrong" && isCorrect) return false;
          if (currentReviewSubject !== "ALL" && (qObj.unit || qObj.section) !== currentReviewSubject) return false;
          return true;
        });

      if (items.length === 0) {
        container.innerHTML = `<div class="text-center py-8 px-4 bg-emerald-50 rounded-2xl border border-emerald-200"><div class="text-3xl mb-1">🎉</div><h3 class="text-base font-extrabold text-emerald-800">उत्कृष्ट! एकही प्रश्न चुकलेला नाही!</h3></div>`;
        return;
      }

      container.innerHTML = items.map(({ qObj, userAns, isCorrect }) => {
        const isUnans = userAns === null;
        const badge = isCorrect ? `<span class="px-2.5 py-1 rounded-lg bg-emerald-100 text-emerald-800 text-xs font-bold">बरोबर (+1)</span>`
          : isUnans ? `<span class="px-2.5 py-1 rounded-lg bg-amber-100 text-amber-800 text-xs font-bold">न सोडवलेला (0)</span>`
          : `<span class="px-2.5 py-1 rounded-lg bg-rose-100 text-rose-800 text-xs font-bold">चुकलेला (0)</span>`;
        const userText = isUnans ? `<span class="font-bold text-rose-700">निवडले नाही</span>` : `<span class="font-bold ${isCorrect ? "text-emerald-700" : "text-rose-700"}">(${userAns + 1}) ${escapeHtml(qObj.opts[userAns])}</span>`;
        return `
          <div class="rounded-2xl border p-4 sm:p-5 space-y-3 print-break-avoid ${isCorrect ? "border-emerald-200 bg-emerald-50/30" : isUnans ? "border-amber-200 bg-amber-50/30" : "border-rose-200 bg-rose-50/30"}">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <span class="px-2.5 py-1 rounded-lg bg-slate-900 text-amber-300 text-xs font-bold">प्र. ${qObj.id}</span>
              ${badge}
            </div>
            <p class="text-sm sm:text-base font-bold text-slate-900 leading-relaxed">${escapeHtml(qObj.q)}</p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-xs sm:text-sm">
              <div class="p-3 rounded-xl border ${isCorrect ? "bg-emerald-50 border-emerald-200" : "bg-rose-50 border-rose-200"}"><div class="text-[11px] font-bold text-slate-500 mb-0.5">तुमचे उत्तर:</div>${userText}</div>
              <div class="p-3 rounded-xl border bg-emerald-50 border-emerald-200"><div class="text-[11px] font-bold text-slate-500 mb-0.5">अचूक उत्तर:</div><span class="font-bold text-emerald-700">(${qObj.ans + 1}) ${escapeHtml(qObj.opts[qObj.ans])}</span></div>
            </div>
            <div class="p-3 rounded-xl bg-white border border-slate-200 text-xs text-slate-700"><span class="font-bold text-blue-900">स्पष्टीकरण:</span> ${escapeHtml(qObj.exp)}</div>
          </div>
        `;
      }).join("");
    }

    // =========================================================================
    // 10. LEADERBOARD & ADMIN PANEL
    // =========================================================================
    function getAvailableMonths(results) {
      const set = new Set([getCurrentMonthKey()]);
      results.forEach((r) => { if (r.monthKey) set.add(r.monthKey); });
      return Array.from(set).sort((a, b) => b.localeCompare(a));
    }

    function populateMonthSelect(selectEl, results) {
      const prev = selectEl.value;
      const months = getAvailableMonths(results);
      selectEl.innerHTML = months.map((m) => `<option value="${m}">${formatMonthLabel(m)}</option>`).join("") + `<option value="ALL">सर्व महिने एकत्रित</option>`;
      selectEl.value = prev && (months.includes(prev) || prev === "ALL") ? prev : months[0];
    }

    function getRankedToppers(monthKey, subjectCombo) {
      return getResults()
        .filter((r) => (monthKey === "ALL" || r.monthKey === monthKey) && (subjectCombo === "ALL" || r.combo === subjectCombo))
        .sort((a, b) => b.pct !== a.pct ? b.pct - a.pct : b.obtained !== a.obtained ? b.obtained - a.obtained : (a.timeSeconds || 99999) - (b.timeSeconds || 99999));
    }

    function getRankBadge(idx) {
      if (idx === 0) return `<span class="inline-flex items-center px-2.5 py-1 rounded-full bg-amber-300 text-slate-950 font-black text-xs">🥇 #1</span>`;
      if (idx === 1) return `<span class="inline-flex items-center px-2.5 py-1 rounded-full bg-slate-300 text-slate-900 font-black text-xs">🥈 #2</span>`;
      if (idx === 2) return `<span class="inline-flex items-center px-2.5 py-1 rounded-full bg-orange-200 text-orange-950 font-black text-xs">🥉 #3</span>`;
      return `<span class="font-extrabold text-slate-700">#${idx + 1}</span>`;
    }

    function renderStudentTopperModal() {
      const monthSel = document.getElementById("stu-topper-month-select");
      const subjSel = document.getElementById("stu-topper-subject-select");
      if (monthSel.options.length === 0) populateMonthSelect(monthSel, getResults());
      const ranked = getRankedToppers(monthSel.value, subjSel.value);
      const tbody = document.getElementById("stu-toppers-tbody");
      if (!ranked.length) {
        tbody.innerHTML = `<tr><td colspan="6" class="py-8 text-center text-slate-500 font-bold">निकाल उपलब्ध नाहीत.</td></tr>`;
        return;
      }
      tbody.innerHTML = ranked.map((r, i) => `
        <tr class="hover:bg-amber-50/40">
          <td class="py-3 px-4 text-center">${getRankBadge(i)}</td>
          <td class="py-3 px-4"><div class="font-extrabold text-slate-900">${escapeHtml(r.studentName)}</div><div class="text-[11px] text-slate-500">${escapeHtml(r.school || "ID: " + r.studentId)}</div></td>
          <td class="py-3 px-3 text-xs">${escapeHtml(r.combo)}</td>
          <td class="py-3 px-3 text-center font-black text-blue-900">${r.obtained}/${r.total}</td>
          <td class="py-3 px-3 text-center font-black text-emerald-700">${r.pct}%</td>
          <td class="py-3 px-3 text-center text-xs text-slate-600">${escapeHtml(r.timeStr || "-")}</td>
        </tr>
      `).join("");
    }

    function switchAdminTab(tab) {
      const tabs = { results: ["admin-tab-results", "admin-section-results"], toppers: ["admin-tab-toppers", "admin-section-toppers"], students: ["admin-tab-students", "admin-section-students"] };
      Object.keys(tabs).forEach((k) => {
        const [btnId, secId] = tabs[k];
        document.getElementById(btnId).className = `py-3 px-4 rounded-xl font-extrabold text-xs sm:text-sm transition cursor-pointer ${k === tab ? "bg-blue-950 text-amber-300 shadow" : "text-slate-700 hover:bg-slate-100"}`;
        document.getElementById(secId).classList.toggle("hidden", k !== tab);
      });
    }

    function renderAdminPanel() {
      const results = getResults();
      const students = getStudents();
      document.getElementById("admin-results-count").textContent = results.length;
      document.getElementById("admin-students-count").textContent = students.length;
      document.getElementById("admin-stat-total").textContent = results.length;
      document.getElementById("admin-stat-avg").textContent = `${results.length ? (results.reduce((s, r) => s + Number(r.pct || 0), 0) / results.length).toFixed(1) : "0"}%`;
      document.getElementById("admin-stat-top").textContent = `${results.length ? Math.max(...results.map((r) => Number(r.pct || 0))).toFixed(1) : "0"}%`;
      renderAdminResultsTable();
      populateMonthSelect(document.getElementById("admin-topper-month-select"), results);
      renderAdminToppersTable();
      renderAdminStudentsTable();
    }

    function renderAdminResultsTable() {
      const q = document.getElementById("admin-search-results").value.trim().toLowerCase();
      const list = getResults().filter((r) => !q || `${r.studentName} ${r.studentId} ${r.combo} ${r.unitLabel}`.toLowerCase().includes(q));
      const tbody = document.getElementById("admin-results-tbody");
      if (!list.length) { tbody.innerHTML = `<tr><td colspan="6" class="py-8 text-center text-slate-500">कोणतेही निकाल आढळले नाहीत.</td></tr>`; return; }
      tbody.innerHTML = list.map((r) => `
        <tr class="hover:bg-slate-50">
          <td class="py-3 px-4"><div class="font-extrabold text-slate-900">${escapeHtml(r.studentName)}</div><div class="text-[11px] text-indigo-700">ID: ${escapeHtml(r.studentId)}</div></td>
          <td class="py-3 px-3 text-xs font-bold">${escapeHtml(r.combo)}</td>
          <td class="py-3 px-3 text-xs text-slate-600">${escapeHtml(r.unitLabel || "-")}</td>
          <td class="py-3 px-3 text-center font-black text-blue-900">${r.obtained}/${r.total}</td>
          <td class="py-3 px-3 text-center font-black text-emerald-700">${r.pct}%</td>
          <td class="py-3 px-3 text-xs text-slate-600"><div>${escapeHtml(r.timeStr || "-")}</div><div>${escapeHtml(r.dateStr || "-")}</div></td>
        </tr>
      `).join("");
    }

    function renderAdminToppersTable() {
      const m = document.getElementById("admin-topper-month-select").value || getCurrentMonthKey();
      const s = document.getElementById("admin-topper-subject-select").value || "ALL";
      const ranked = getRankedToppers(m, s);
      const tbody = document.getElementById("admin-toppers-tbody");
      if (!ranked.length) { tbody.innerHTML = `<tr><td colspan="7" class="py-8 text-center text-slate-500">निकाल उपलब्ध नाहीत.</td></tr>`; return; }
      tbody.innerHTML = ranked.map((r, i) => `
        <tr class="hover:bg-amber-50/50">
          <td class="py-3 px-4 text-center">${getRankBadge(i)}</td>
          <td class="py-3 px-4"><div class="font-extrabold text-slate-900">${escapeHtml(r.studentName)}</div><div class="text-[11px] text-slate-500">${escapeHtml(r.school || "ID: " + r.studentId)}</div></td>
          <td class="py-3 px-3 text-xs font-bold">${escapeHtml(r.combo)}</td>
          <td class="py-3 px-3 text-xs text-slate-600">${escapeHtml(r.unitLabel || "-")}</td>
          <td class="py-3 px-3 text-center font-black text-blue-900">${r.obtained}/${r.total}</td>
          <td class="py-3 px-3 text-center font-black text-emerald-700">${r.pct}%</td>
          <td class="py-3 px-3 text-center text-xs text-slate-600">${escapeHtml(r.timeStr || "-")}</td>
        </tr>
      `).join("");
    }

    function renderAdminStudentsTable() {
      const students = getStudents();
      const todayISO = getTodayISO();
      const tbody = document.getElementById("admin-students-tbody");
      tbody.innerHTML = students.map((s) => {
        const expISO = s.expiryDate || addOneYearISO(s.issueDate || todayISO);
        const expired = todayISO > expISO;
        const lockHtml = s.isDemo ? `<span class="px-2.5 py-1 rounded-lg bg-sky-100 text-sky-800 text-[11px] font-bold">डेमो खाते</span>`
          : s.boundDeviceId ? `<span class="px-2.5 py-1 rounded-lg bg-amber-100 text-amber-900 text-[11px] font-bold">🔒 लॉक</span>`
          : `<span class="px-2.5 py-1 rounded-lg bg-emerald-100 text-emerald-800 text-[11px] font-bold">उपलब्ध (अनलॉक)</span>`;
        return `
          <tr class="hover:bg-slate-50">
            <td class="py-3 px-4"><div class="font-extrabold text-slate-900">${escapeHtml(s.name)}</div><div class="text-[11px] text-slate-500">${escapeHtml(s.school || "-")}</div></td>
            <td class="py-3 px-3 text-xs"><div>ID: <span class="font-black text-blue-900">${escapeHtml(s.id)}</span></div><div>PW: <span class="font-bold text-slate-700">${escapeHtml(s.password)}</span></div></td>
            <td class="py-3 px-3 text-xs"><div>${formatDisplayDate(s.issueDate)} ते ${formatDisplayDate(expISO)}</div><div class="${expired ? "text-rose-600 font-bold" : "text-emerald-700 font-bold"}">${expired ? "मुदत संपली" : "सक्रिय (1 वर्ष)"}</div></td>
            <td class="py-3 px-3">${lockHtml}</td>
            <td class="py-3 px-3 text-right space-x-1 whitespace-nowrap">
              ${s.boundDeviceId ? `<button type="button" data-unlock-id="${escapeHtml(s.id)}" class="btn-unlock-stu px-2.5 py-1.5 rounded-lg bg-indigo-100 hover:bg-indigo-200 text-indigo-800 text-xs font-bold cursor-pointer">अनलॉक</button>` : ""}
              ${!s.isDemo ? `<button type="button" data-delete-id="${escapeHtml(s.id)}" data-delete-name="${escapeHtml(s.name)}" class="btn-delete-stu px-2.5 py-1.5 rounded-lg bg-rose-100 hover:bg-rose-200 text-rose-700 text-xs font-bold cursor-pointer">हटवा</button>` : ""}
            </td>
          </tr>
        `;
      }).join("");

      tbody.querySelectorAll(".btn-unlock-stu").forEach((btn) => {
        btn.addEventListener("click", () => {
          const id = btn.getAttribute("data-unlock-id");
          const list = getStudents();
          const target = list.find((x) => x.id === id);
          if (target) { target.boundDeviceId = null; saveStudents(list); renderAdminStudentsTable(); showToast(`${target.name} चे डिव्हाइस लॉक रीसेट झाले.`); }
        });
      });

      tbody.querySelectorAll(".btn-delete-stu").forEach((btn) => {
        btn.addEventListener("click", () => {
          pendingDeleteStudentId = btn.getAttribute("data-delete-id");
          document.getElementById("delete-modal-text").textContent = `विद्यार्थी "${btn.getAttribute("data-delete-name")}" (ID: ${pendingDeleteStudentId}) कायमचे हटवायचे का?`;
          document.getElementById("delete-modal").classList.remove("hidden");
        });
      });
    }

    function downloadCSV(filename, headers, rows) {
      try {
        const esc = (v) => `"${String(v == null ? "" : v).replace(/"/g, '""')}"`;
        const csvContent = "\uFEFF" + [headers.map(esc).join(","), ...rows.map((r) => r.map(esc).join(","))].join("\r\n");
        const blob = new Blob([csvContent], { type: "text/csv;charset=utf-8;" });
        const url = URL.createObjectURL(blob);
        const link = document.createElement("a");
        link.href = url; link.download = filename;
        document.body.appendChild(link); link.click(); document.body.removeChild(link);
        setTimeout(() => URL.revokeObjectURL(url), 1000);
        showToast(`${filename} डाउनलोड सुरू झाले!`);
      } catch (e) { showToast("CSV डाउनलोड करताना त्रुटी आली.", true); }
    }

    // =========================================================================
    // 11. EVENT BINDINGS & INIT
    // =========================================================================
    function bindEvents() {
      document.getElementById("toast-close-btn").addEventListener("click", () => document.getElementById("toast-banner").classList.add("hidden"));
      document.getElementById("firstpage-tab-student").addEventListener("click", () => switchFirstPageTab("student"));
      document.getElementById("firstpage-tab-admin").addEventListener("click", () => switchFirstPageTab("admin"));
      document.getElementById("student-login-btn").addEventListener("click", performStudentLogin);
      document.getElementById("admin-login-submit-btn").addEventListener("click", performAdminLogin);
      document.getElementById("copy-admin-phone-btn").addEventListener("click", copyAdminPhone);

      document.getElementById("toggle-student-pw-btn").addEventListener("click", () => {
        const inp = document.getElementById("login-student-password"); inp.type = inp.type === "password" ? "text" : "password";
      });
      document.getElementById("toggle-admin-pw-btn").addEventListener("click", () => {
        const inp = document.getElementById("admin-password-input"); inp.type = inp.type === "password" ? "text" : "password";
      });

      ["login-student-id", "login-student-password"].forEach((id) => document.getElementById(id).addEventListener("keydown", (e) => { if (e.key === "Enter") performStudentLogin(); }));
      ["admin-password-input", "admin-pin-input"].forEach((id) => document.getElementById(id).addEventListener("keydown", (e) => { if (e.key === "Enter") performAdminLogin(); }));

      ["dashboard-back-btn", "subject-page-back-btn", "exam-back-btn", "result-back-btn", "admin-back-btn"].forEach((id) => document.getElementById(id).addEventListener("click", handleBackNavigation));

      document.getElementById("dashboard-logout-btn").addEventListener("click", () => { currentStudent = null; document.getElementById("login-student-password").value = ""; showScreen("start"); });
      document.getElementById("admin-logout-btn").addEventListener("click", () => showScreen("start"));

      document.querySelectorAll(".class-tab-btn").forEach((btn) => btn.addEventListener("click", () => { selectedClass = btn.getAttribute("data-class"); updateDashboardUI(); }));
      document.querySelectorAll(".subject-tab-btn").forEach((btn) => btn.addEventListener("click", () => { selectedSubject = btn.getAttribute("data-subject"); updateDashboardUI(); }));

      document.getElementById("dashboard-next-btn").addEventListener("click", () => {
        if ((selectedClass === "इयत्ता 1 ली" || selectedClass === "इयत्ता 2 री") && (selectedSubject === "परिसर अभ्यास" || selectedSubject === "इतिहास")) {
          selectedSubject = "भाषा"; updateDashboardUI();
        }
        renderSubjectDetailPage();
        showScreen("subject");
      });

      document.getElementById("unit-select").addEventListener("change", (e) => {
        if (selectedSubject === "भाषा") selectedMarathiUnit = e.target.value;
        else if (selectedSubject === "गणित") selectedMathUnit = e.target.value;
        else if (selectedSubject === "इतिहास") selectedHistoryUnit = e.target.value;
        else if (selectedSubject === "परिसर अभ्यास") selectedEvsUnit = e.target.value;
        updateSubjectCountsPreview();
      });
      document.getElementById("qtype-select").addEventListener("change", (e) => {
        if (selectedSubject === "भाषा") selectedMarathiQType = e.target.value;
        else if (selectedSubject === "इतिहास") selectedHistoryQType = e.target.value;
        else if (selectedSubject === "परिसर अभ्यास") selectedEvsQType = e.target.value;
        updateSubjectCountsPreview();
      });
      document.getElementById("start-subject-test-btn").addEventListener("click", startActiveExam);

      document.getElementById("prev-btn").addEventListener("click", () => { if (currentIndex > 0) { currentIndex--; renderQuestion(); window.scrollTo({ top: 0, behavior: "smooth" }); } });
      document.getElementById("next-btn").addEventListener("click", () => { if (currentIndex < activeQuestions.length - 1) { currentIndex++; renderQuestion(); window.scrollTo({ top: 0, behavior: "smooth" }); } });
      document.getElementById("open-nav-btn").addEventListener("click", () => { renderNavigator(); document.getElementById("nav-modal").classList.remove("hidden"); });
      document.getElementById("close-nav-btn").addEventListener("click", () => document.getElementById("nav-modal").classList.add("hidden"));
      document.getElementById("nav-modal").addEventListener("click", (e) => { if (e.target.id === "nav-modal") e.target.classList.add("hidden"); });
      document.getElementById("submit-exam-btn").addEventListener("click", openSubmitConfirmation);
      document.getElementById("cancel-submit-btn").addEventListener("click", () => document.getElementById("confirm-modal").classList.add("hidden"));
      document.getElementById("confirm-submit-btn").addEventListener("click", finishExam);

      document.getElementById("retake-btn").addEventListener("click", startActiveExam);
      document.getElementById("result-dashboard-btn").addEventListener("click", () => { updateDashboardUI(); showScreen("dashboard"); });
      document.getElementById("print-btn").addEventListener("click", () => window.print());
      document.getElementById("review-subject-filter").addEventListener("change", (e) => { currentReviewSubject = e.target.value; renderReviewList(); });
      document.getElementById("tab-wrong").addEventListener("click", () => { currentReviewFilter = "wrong"; updateReviewTabsUI(); renderReviewList(); });
      document.getElementById("tab-all").addEventListener("click", () => { currentReviewFilter = "all"; updateReviewTabsUI(); renderReviewList(); });

      const openToppers = () => {
        populateMonthSelect(document.getElementById("stu-topper-month-select"), getResults());
        renderStudentTopperModal();
        document.getElementById("student-topper-modal").classList.remove("hidden");
      };
      document.getElementById("open-student-topper-btn").addEventListener("click", openToppers);
      document.getElementById("result-topper-btn").addEventListener("click", openToppers);
      document.getElementById("close-student-topper-btn").addEventListener("click", () => document.getElementById("student-topper-modal").classList.add("hidden"));
      document.getElementById("stu-topper-month-select").addEventListener("change", renderStudentTopperModal);
      document.getElementById("stu-topper-subject-select").addEventListener("change", renderStudentTopperModal);

      document.getElementById("admin-tab-results").addEventListener("click", () => switchAdminTab("results"));
      document.getElementById("admin-tab-toppers").addEventListener("click", () => { renderAdminToppersTable(); switchAdminTab("toppers"); });
      document.getElementById("admin-tab-students").addEventListener("click", () => switchAdminTab("students"));
      document.getElementById("admin-search-results").addEventListener("input", renderAdminResultsTable);
      document.getElementById("admin-topper-month-select").addEventListener("change", renderAdminToppersTable);
      document.getElementById("admin-topper-subject-select").addEventListener("change", renderAdminToppersTable);

      document.getElementById("export-csv-btn").addEventListener("click", () => {
        const rows = getResults().map((r) => [r.studentName, r.studentId, r.school, r.combo, r.unitLabel, r.obtained, r.total, `${r.pct}%`, r.timeStr, r.dateStr]);
        downloadCSV("scholar_hub_results.csv", ["नाव", "ID", "शाळा", "इयत्ता व विषय", "घटक", "मिळालेले गुण", "एकूण प्रश्न", "टक्केवारी", "वेळ", "दिनांक"], rows);
      });
      document.getElementById("export-toppers-csv-btn").addEventListener("click", () => {
        const m = document.getElementById("admin-topper-month-select").value;
        const s = document.getElementById("admin-topper-subject-select").value;
        const rows = getRankedToppers(m, s).map((r, i) => [i + 1, r.studentName, r.school, r.combo, r.unitLabel, `${r.obtained}/${r.total}`, `${r.pct}%`, r.timeStr, r.dateStr]);
        downloadCSV(`scholar_hub_toppers_${m}.csv`, ["क्रमांक", "नाव", "शाळा", "इयत्ता व विषय", "घटक", "गुण", "टक्केवारी", "वेळ", "दिनांक"], rows);
      });

      document.getElementById("auto-generate-id-btn").addEventListener("click", () => {
        document.getElementById("new-stu-id").value = `sh${Math.floor(1000 + Math.random() * 9000)}`;
        document.getElementById("new-stu-pw").value = String(Math.floor(1000 + Math.random() * 9000));
      });
      document.getElementById("create-student-account-btn").addEventListener("click", () => {
        const name = document.getElementById("new-stu-name").value.trim();
        const school = document.getElementById("new-stu-school").value.trim();
        const id = document.getElementById("new-stu-id").value.trim();
        const password = document.getElementById("new-stu-pw").value.trim();
        const issueDate = document.getElementById("new-stu-issue-date").value || getTodayISO();
        if (!name || !id || !password) { showToast("कृपया विद्यार्थ्याचे नाव, ID आणि पासवर्ड भरा!", true); return; }
        const students = getStudents();
        if (students.some((s) => s.id.toLowerCase() === id.toLowerCase())) { showToast("हा विद्यार्थी ID आधीच अस्तित्वात आहे.", true); return; }
        students.unshift({ id, password, name, school, issueDate, expiryDate: addOneYearISO(issueDate), boundDeviceId: null, isDemo: false });
        saveStudents(students);
        document.getElementById("new-stu-name").value = ""; document.getElementById("new-stu-school").value = "";
        document.getElementById("new-stu-id").value = ""; document.getElementById("new-stu-pw").value = "";
        renderAdminStudentsTable();
        document.getElementById("admin-students-count").textContent = students.length;
        showToast(`विद्यार्थी ID "${id}" तयार झाला!`);
      });

      document.getElementById("cancel-delete-btn").addEventListener("click", () => { pendingDeleteStudentId = null; document.getElementById("delete-modal").classList.add("hidden"); });
      document.getElementById("confirm-delete-btn").addEventListener("click", () => {
        if (pendingDeleteStudentId) {
          const list = getStudents().filter((s) => s.id !== pendingDeleteStudentId);
          saveStudents(list); pendingDeleteStudentId = null;
          renderAdminStudentsTable();
          document.getElementById("admin-students-count").textContent = list.length;
          showToast("विद्यार्थी आयडी हटवला.");
        }
        document.getElementById("delete-modal").classList.add("hidden");
      });

      document.getElementById("open-change-creds-btn").addEventListener("click", () => {
        document.getElementById("new-admin-pw").value = ""; document.getElementById("new-admin-pin").value = "";
        document.getElementById("change-creds-modal").classList.remove("hidden");
      });
      const closeCreds = () => document.getElementById("change-creds-modal").classList.add("hidden");
      document.getElementById("close-change-creds-btn").addEventListener("click", closeCreds);
      document.getElementById("cancel-change-creds-btn").addEventListener("click", closeCreds);
      document.getElementById("save-change-creds-btn").addEventListener("click", () => {
        const pw = document.getElementById("new-admin-pw").value.trim();
        const pin = document.getElementById("new-admin-pin").value.trim();
        if (pw.length < 4 || !/^\d{4}$/.test(pin)) { showToast("किमान 4 अक्षरांचा पासवर्ड व 4 अंकी पिन टाका.", true); return; }
        saveAdminCreds({ password: pw, pin, isDefault: false });
        closeCreds();
        showToast("एडमिन पासवर्ड आणि पिन यशस्वीरित्या बदलले!");
      });
    }

    function initApp() {
      renderScholarLogo("logo-slot-start", "s1", "w-40 h-40 sm:w-48 sm:h-48");
      renderScholarLogo("logo-slot-dashboard", "s2", "w-36 h-36 sm:w-44 sm:h-44");
      document.getElementById("new-stu-issue-date").value = getTodayISO();
      getStudents();
      getResults();
      updateDashboardUI();
      bindEvents();
      try { window.history.replaceState({ screen: "start" }, "", "#start"); } catch (e) {}
    }

    if (document.readyState === "loading") {
      document.addEventListener("DOMContentLoaded", initApp);
    } else {
      initApp();
    }
  </script>
</body>
</html>
