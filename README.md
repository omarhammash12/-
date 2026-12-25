
<!DOCTYPE html>
<html lang="ar" dir="rtl" class="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>WASL | وَصْل — مراسلة فورية</title>

  <!-- Fonts: Cairo (Arabic) & Inter (English) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <!-- FontAwesome 6 Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            wasl: {
              dark: '#064E3B',
              primary: '#075E54',
              secondary: '#128C7E',
              accent: '#25D366',
              light: '#DCF8C6',
              teal: '#00A884',
              bgLight: '#EFEAE2',
              bgDark: '#0B141A',
              panelDark: '#111B21',
              surfaceDark: '#202C33',
              bubbleOutDark: '#005C4B',
              bubbleInDark: '#202C33',
            }
          },
          fontFamily: {
            arabic: ['Cairo', 'sans-serif'],
            english: ['Inter', 'sans-serif'],
          }
        }
      }
    };
  </script>

  <style>
    html[dir="rtl"] body { font-family: 'Cairo', sans-serif; }
    html[dir="ltr"] body { font-family: 'Inter', sans-serif; }

    /* Subtle WhatsApp-inspired chat background pattern */
    .chat-bg-light {
      background-color: #EFEAE2;
      background-image: radial-gradient(rgba(7, 94, 84, 0.06) 1px, transparent 1px);
      background-size: 20px 20px;
    }
    .chat-bg-dark {
      background-color: #0B141A;
      background-image: radial-gradient(rgba(255, 255, 255, 0.04) 1px, transparent 1px);
      background-size: 22px 22px;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: rgba(134, 150, 160, 0.35); border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: rgba(134, 150, 160, 0.55); }

    /* Message highlight animation for reply jump */
    @keyframes msgHighlight {
      0% { background-color: rgba(37, 211, 102, 0.35); }
      100% { background-color: transparent; }
    }
    .msg-highlight {
      animation: msgHighlight 1.4s ease-out;
      border-radius: 12px;
    }

    /* Smooth typing dots */
    @keyframes typingBounce {
      0%, 60%, 100% { transform: translateY(0); opacity: 0.4; }
      30% { transform: translateY(-4px); opacity: 1; }
    }
    .typing-dot { animation: typingBounce 1.3s infinite ease-in-out; }
    .typing-dot:nth-child(2) { animation-delay: 0.15s; }
    .typing-dot:nth-child(3) { animation-delay: 0.3s; }

    /* Safe mobile viewport height */
    .h-app { height: 100dvh; }
  </style>
</head>
<body class="bg-slate-100 dark:bg-wasl-bgDark text-slate-900 dark:text-slate-100 overflow-hidden select-none sm:select-auto">

  <!-- OFFLINE BANNER -->
  <div id="offlineBanner" class="hidden fixed top-0 inset-x-0 z-50 bg-amber-600 text-white text-xs sm:text-sm font-medium py-2 px-4 flex items-center justify-center gap-2 shadow-lg">
    <i class="fa-solid fa-wifi"></i>
    <span data-i18n="offlineBanner">أنت غير متصل بالإنترنت. ستظهر الرسائل عند عودة الاتصال.</span>
  </div>

  <!-- TOAST NOTIFICATION -->
  <div id="toastContainer" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-[100] flex flex-col gap-2 pointer-events-none w-11/12 max-w-sm"></div>

  <!-- FULLSCREEN LOADING OVERLAY (Auth Boot) -->
  <div id="bootLoader" class="fixed inset-0 z-50 flex flex-col items-center justify-center bg-white dark:bg-wasl-panelDark transition-opacity duration-300">
    <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-wasl-primary to-wasl-dark flex items-center justify-center shadow-xl mb-4 animate-pulse">
      <svg class="w-9 h-9 text-white" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"></path>
        <path d="M9.5 11.5l1.8 1.8 3.7-3.7"></path>
      </svg>
    </div>
    <h1 class="text-xl font-bold tracking-tight text-wasl-primary dark:text-wasl-accent">WASL | وَصْل</h1>
    <p class="text-xs text-slate-500 dark:text-slate-400 mt-1" data-i18n="loadingApp">جاري الاتصال بـ Firebase...</p>
  </div>

  <!-- AUTH SCREEN (LOGIN / SIGNUP) -->
  <div id="authScreen" class="hidden min-h-screen w-full flex flex-col bg-slate-50 dark:bg-wasl-bgDark relative overflow-y-auto">
    <!-- Top Emerald Header Strip -->
    <div class="h-44 sm:h-52 w-full bg-gradient-to-l from-wasl-dark via-wasl-primary to-wasl-secondary shrink-0 flex items-start justify-between p-4 sm:px-8 sm:pt-6">
      <div class="flex items-center gap-3 text-white">
        <div class="w-10 h-10 rounded-xl bg-white/15 backdrop-blur flex items-center justify-center border border-white/20">
          <svg class="w-6 h-6 text-white" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"></path>
            <path d="M9.5 11.5l1.8 1.8 3.7-3.7"></path>
          </svg>
        </div>
        <div>
          <h1 class="text-lg sm:text-xl font-bold tracking-tight leading-none">WASL | وَصْل</h1>
          <p class="text-[11px] text-emerald-100 mt-0.5" data-i18n="brandTagline">مراسلة فورية آمنة وسريعة</p>
        </div>
      </div>
      <div class="flex items-center gap-2">
        <button id="authLangBtn" class="px-3 py-1.5 rounded-lg bg-white/15 hover:bg-white/25 text-white text-xs font-semibold transition border border-white/15">
          EN
        </button>
        <button id="authThemeBtn" class="w-9 h-9 rounded-lg bg-white/15 hover:bg-white/25 text-white flex items-center justify-center transition border border-white/15" title="Theme">
          <i class="fa-solid fa-moon"></i>
        </button>
      </div>
    </div>

    <!-- Auth Card -->
    <div class="w-full max-w-md mx-auto -mt-24 sm:-mt-28 px-4 pb-10">
      <div class="bg-white dark:bg-wasl-panelDark rounded-2xl shadow-2xl border border-slate-200/80 dark:border-slate-700/60 overflow-hidden">
        <!-- Tabs -->
        <div class="grid grid-cols-2 border-b border-slate-200 dark:border-slate-700">
          <button id="tabLogin" class="py-3.5 text-sm font-bold border-b-2 border-wasl-primary text-wasl-primary dark:text-wasl-accent dark:border-wasl-accent transition" data-i18n="login">تسجيل الدخول</button>
          <button id="tabSignup" class="py-3.5 text-sm font-semibold border-b-2 border-transparent text-slate-500 dark:text-slate-400 hover:text-slate-700 dark:hover:text-slate-200 transition" data-i18n="signup">إنشاء حساب</button>
        </div>

        <div class="p-6">
          <div id="authError" class="hidden mb-4 p-3 rounded-xl bg-red-50 dark:bg-red-950/50 border border-red-200 dark:border-red-800/70 text-red-700 dark:text-red-300 text-xs leading-relaxed"></div>

          <form id="authForm" class="space-y-4">
            <div id="nameFieldWrap" class="hidden">
              <label class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1.5" data-i18n="fullName">الاسم الكامل</label>
              <div class="relative">
                <i class="fa-regular fa-user absolute top-1/2 -translate-y-1/2 start-3.5 text-slate-400 text-sm"></i>
                <input id="authName" type="text" placeholder="أحمد محمد" class="w-full ps-10 pe-3 py-2.5 rounded-xl bg-slate-50 dark:bg-wasl-surfaceDark border border-slate-200 dark:border-slate-600 focus:border-wasl-primary dark:focus:border-wasl-accent focus:outline-none text-sm transition" />
              </div>
            </div>

            <div>
              <label class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1.5" data-i18n="email">البريد الإلكتروني</label>
              <div class="relative">
                <i class="fa-regular fa-envelope absolute top-1/2 -translate-y-1/2 start-3.5 text-slate-400 text-sm"></i>
                <input id="authEmail" type="email" required placeholder="name@example.com" class="w-full ps-10 pe-3 py-2.5 rounded-xl bg-slate-50 dark:bg-wasl-surfaceDark border border-slate-200 dark:border-slate-600 focus:border-wasl-primary dark:focus:border-wasl-accent focus:outline-none text-sm transition" />
              </div>
            </div>

            <div>
              <label class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1.5" data-i18n="password">كلمة المرور</label>
              <div class="relative">
                <i class="fa-solid fa-lock absolute top-1/2 -translate-y-1/2 start-3.5 text-slate-400 text-sm"></i>
                <input id="authPassword" type="password" required minlength="6" placeholder="••••••••" class="w-full ps-10 pe-3 py-2.5 rounded-xl bg-slate-50 dark:bg-wasl-surfaceDark border border-slate-200 dark:border-slate-600 focus:border-wasl-primary dark:focus:border-wasl-accent focus:outline-none text-sm transition" />
              </div>
            </div>

            <button id="authSubmitBtn" type="submit" class="w-full py-2.5 rounded-xl bg-gradient-to-l from-wasl-dark to-wasl-primary hover:opacity-95 text-white font-bold text-sm shadow-lg shadow-emerald-900/20 flex items-center justify-center gap-2 transition">
              <span id="authSubmitText" data-i18n="loginBtn">دخول إلى وَصْل</span>
              <i id="authSubmitSpinner" class="hidden fa-solid fa-circle-notch fa-spin"></i>
            </button>
          </form>

          <div class="my-5 flex items-center gap-3">
            <div class="h-px flex-1 bg-slate-200 dark:bg-slate-700"></div>
            <span class="text-xs text-slate-400" data-i18n="or">أو</span>
            <div class="h-px flex-1 bg-slate-200 dark:bg-slate-700"></div>
          </div>

          <button id="googleSignInBtn" type="button" class="w-full py-2.5 rounded-xl bg-white dark:bg-wasl-surfaceDark hover:bg-slate-50 dark:hover:bg-slate-700 border border-slate-200 dark:border-slate-600 text-slate-700 dark:text-slate-100 font-semibold text-sm flex items-center justify-center gap-2.5 transition">
            <svg class="w-4 h-4" viewBox="0 0 24 24">
              <path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/>
              <path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/>
              <path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/>
              <path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/>
            </svg>
            <span data-i18n="googleSignIn">المتابعة باستخدام Google</span>
          </button>

          <p class="text-[11px] text-center text-slate-400 mt-5 leading-relaxed" data-i18n="authFooterNote">
            نسخة MVP متصلة مباشرة بـ Firebase (twasl-842bb). لا توجد بيانات وهمية.
          </p>
        </div>
      </div>
    </div>
  </div>

  <!-- MAIN APPLICATION -->
  <div id="mainApp" class="hidden h-app w-full flex overflow-hidden bg-white dark:bg-wasl-panelDark">

    <!-- LEFT/START SIDEBAR: CHATS LIST -->
    <aside id="sidebarPanel" class="w-full md:w-[360px] lg:w-[400px] shrink-0 h-full flex flex-col border-e border-slate-200 dark:border-slate-700/80 bg-white dark:bg-wasl-panelDark z-20">
      <!-- Sidebar Header -->
      <header class="h-16 px-4 bg-wasl-primary dark:bg-wasl-surfaceDark text-white flex items-center justify-between shrink-0">
        <div class="flex items-center gap-3 min-w-0">
          <button id="openProfileBtn" class="relative shrink-0 group" title="Profile">
            <img id="myAvatarImg" src="" onerror="this.src='https://placehold.co/80x80/075E54/FFFFFF?text=W'" class="w-10 h-10 rounded-full object-cover border-2 border-white/30 group-hover:border-wasl-accent transition" alt="Me" />
            <span class="absolute bottom-0 end-0 w-3 h-3 rounded-full bg-wasl-accent border-2 border-wasl-primary dark:border-wasl-surfaceDark"></span>
          </button>
          <div class="min-w-0">
            <div class="flex items-center gap-1.5">
              <span class="font-bold text-sm truncate">WASL | وَصْل</span>
            </div>
            <p id="myDisplayNameHeader" class="text-[11px] text-emerald-100 dark:text-slate-300 truncate"></p>
          </div>
        </div>
        <div class="flex items-center gap-1">
          <button id="newChatBtn" class="w-9 h-9 rounded-full hover:bg-white/15 flex items-center justify-center transition" title="محادثة جديدة">
            <i class="fa-solid fa-comment-medical text-sm"></i>
          </button>
          <button id="toggleLangBtn" class="px-2 h-9 rounded-full hover:bg-white/15 text-xs font-bold transition" title="Language">EN</button>
          <button id="toggleThemeBtn" class="w-9 h-9 rounded-full hover:bg-white/15 flex items-center justify-center transition" title="Dark/Light">
            <i class="fa-solid fa-moon text-sm"></i>
          </button>
          <button id="openSettingsBtn" class="w-9 h-9 rounded-full hover:bg-white/15 flex items-center justify-center transition" title="Settings & Security">
            <i class="fa-solid fa-shield-halved text-sm"></i>
          </button>
          <button id="logoutBtn" class="w-9 h-9 rounded-full hover:bg-red-500/30 flex items-center justify-center transition" title="تسجيل الخروج">
            <i class="fa-solid fa-right-from-bracket text-sm"></i>
          </button>
        </div>
      </header>

      <!-- Sidebar Search & Filter Tabs -->
      <div class="p-3 border-b border-slate-100 dark:border-slate-800 space-y-2.5 shrink-0">
        <div class="relative">
          <i class="fa-solid fa-magnifying-glass absolute top-1/2 -translate-y-1/2 start-3.5 text-slate-400 text-xs"></i>
          <input id="chatListSearch" type="text" data-i18n-placeholder="searchChatsPlaceholder" placeholder="ابحث في المحادثات..." class="w-full ps-9 pe-3 py-2 rounded-xl bg-slate-100 dark:bg-wasl-surfaceDark text-sm focus:outline-none focus:ring-2 focus:ring-wasl-primary/40 dark:focus:ring-wasl-accent/40 transition" />
        </div>
        <div class="flex items-center gap-2 text-xs font-semibold">
          <button id="filterAllBtn" class="px-3 py-1 rounded-full bg-wasl-primary text-white transition" data-i18n="filterAll">الكل</button>
          <button id="filterUnreadBtn" class="px-3 py-1 rounded-full bg-slate-100 dark:bg-wasl-surfaceDark text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700 transition" data-i18n="filterUnread">غير مقروءة</button>
          <button id="filterArchivedBtn" class="px-3 py-1 rounded-full bg-slate-100 dark:bg-wasl-surfaceDark text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700 transition flex items-center gap-1">
            <i class="fa-solid fa-box-archive text-[10px]"></i>
            <span data-i18n="filterArchived">المؤرشفة</span>
          </button>
        </div>
      </div>

      <!-- Conversations List -->
      <div id="chatListContainer" class="flex-1 overflow-y-auto divide-y divide-slate-100 dark:divide-slate-800/70">
        <div class="p-8 text-center text-slate-400 text-sm">
          <i class="fa-solid fa-circle-notch fa-spin text-wasl-primary mb-2 text-lg"></i>
          <p data-i18n="loadingChats">جاري تحميل المحادثات...</p>
        </div>
      </div>
    </aside>

    <!-- RIGHT/END PANEL: ACTIVE CHAT -->
    <main id="chatPanel" class="hidden md:flex flex-1 h-full flex-col relative min-w-0">

      <!-- EMPTY STATE (No chat selected) -->
      <div id="emptyChatState" class="flex-1 flex flex-col items-center justify-center p-6 text-center chat-bg-light dark:chat-bg-dark">
        <div class="w-24 h-24 rounded-3xl bg-gradient-to-br from-wasl-primary to-wasl-dark flex items-center justify-center shadow-2xl mb-6">
          <svg class="w-12 h-12 text-white" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"></path>
            <path d="M9.5 11.5l1.8 1.8 3.7-3.7"></path>
          </svg>
        </div>
        <h2 class="text-2xl font-bold text-slate-800 dark:text-slate-100 mb-2">WASL | وَصْل</h2>
        <p class="text-sm text-slate-500 dark:text-slate-400 max-w-md leading-relaxed mb-6" data-i18n="emptyChatDesc">
          اختر محادثة من القائمة الجانبية أو ابدأ محادثة جديدة بالبحث عن المستخدمين المسجلين عبر البريد الإلكتروني أو الاسم.
        </p>
        <button id="emptyNewChatBtn" class="px-5 py-2.5 rounded-xl bg-wasl-primary hover:bg-wasl-dark text-white text-sm font-bold shadow-lg flex items-center gap-2 transition">
          <i class="fa-solid fa-plus"></i>
          <span data-i18n="startNewChat">بدء محادثة جديدة</span>
        </button>
        <div class="mt-8 flex items-center gap-2 text-xs text-slate-400">
          <i class="fa-solid fa-lock"></i>
          <span data-i18n="mvpSecurityBadge">نسخة MVP • محمية بـ Firebase Auth & Firestore</span>
        </div>
      </div>

      <!-- ACTIVE CHAT VIEW -->
      <div id="activeChatView" class="hidden flex-1 flex flex-col h-full min-h-0">
        <!-- Chat Header -->
        <header class="h-16 px-3 sm:px-4 bg-white dark:bg-wasl-surfaceDark border-b border-slate-200 dark:border-slate-700/80 flex items-center justify-between shrink-0 z-10">
          <div class="flex items-center gap-2.5 min-w-0">
            <button id="mobileBackBtn" class="md:hidden w-9 h-9 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center justify-center shrink-0">
              <i class="fa-solid fa-arrow-right rtl:rotate-0 ltr:rotate-180"></i>
            </button>
            <div class="relative shrink-0">
              <img id="peerAvatarImg" src="" onerror="this.src='https://placehold.co/80x80/128C7E/FFFFFF?text=U'" class="w-10 h-10 rounded-full object-cover" alt="Peer" />
              <span id="peerOnlineDot" class="hidden absolute bottom-0 end-0 w-3 h-3 rounded-full bg-wasl-accent border-2 border-white dark:border-wasl-surfaceDark"></span>
            </div>
            <div class="min-w-0">
              <h3 id="peerNameHeader" class="font-bold text-sm text-slate-900 dark:text-white truncate"></h3>
              <p id="peerStatusText" class="text-[11px] text-slate-500 dark:text-slate-400 truncate"></p>
            </div>
          </div>

          <div class="flex items-center gap-1 shrink-0">
            <button id="toggleMsgSearchBtn" class="w-9 h-9 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300 flex items-center justify-center transition" title="بحث داخل المحادثة">
              <i class="fa-solid fa-magnifying-glass text-sm"></i>
            </button>
            <button id="pinChatBtn" class="w-9 h-9 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300 flex items-center justify-center transition" title="تثبيت المحادثة">
              <i class="fa-solid fa-thumbtack text-sm"></i>
            </button>
            <button id="archiveChatBtn" class="w-9 h-9 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300 flex items-center justify-center transition" title="أرشفة المحادثة">
              <i class="fa-solid fa-box-archive text-sm"></i>
            </button>
          </div>
        </header>

        <!-- In-chat Message Search Bar -->
        <div id="inChatSearchBar" class="hidden px-4 py-2 bg-slate-50 dark:bg-wasl-panelDark border-b border-slate-200 dark:border-slate-700 flex items-center gap-2 shrink-0">
          <i class="fa-solid fa-magnifying-glass text-slate-400 text-xs"></i>
          <input id="inChatSearchInput" type="text" data-i18n-placeholder="searchInChatPlaceholder" placeholder="ابحث داخل هذه المحادثة..." class="flex-1 bg-transparent text-sm focus:outline-none" />
          <button id="closeInChatSearchBtn" class="text-slate-400 hover:text-slate-600 dark:hover:text-slate-200 px-2">
            <i class="fa-solid fa-xmark"></i>
          </button>
        </div>

        <!-- Messages Feed -->
        <div id="messagesContainer" class="flex-1 overflow-y-auto px-3 sm:px-6 py-4 space-y-2 chat-bg-light dark:chat-bg-dark relative">
          <!-- Messages render here dynamically -->
        </div>

        <!-- Typing Indicator Bar -->
        <div id="typingIndicatorBar" class="hidden px-5 py-1.5 bg-transparent chat-bg-light dark:chat-bg-dark shrink-0">
          <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-2xl bg-white dark:bg-wasl-bubbleInDark shadow-sm text-xs text-wasl-primary dark:text-wasl-accent font-medium">
            <span data-i18n="typingNow">يكتب الآن</span>
            <span class="flex gap-1">
              <span class="w-1.5 h-1.5 rounded-full bg-wasl-primary dark:bg-wasl-accent typing-dot"></span>
              <span class="w-1.5 h-1.5 rounded-full bg-wasl-primary dark:bg-wasl-accent typing-dot"></span>
              <span class="w-1.5 h-1.5 rounded-full bg-wasl-primary dark:bg-wasl-accent typing-dot"></span>
            </span>
          </div>
        </div>

        <!-- Reply / Edit Preview Bar -->
        <div id="composerContextBar" class="hidden px-4 py-2 bg-slate-100 dark:bg-wasl-surfaceDark border-t border-slate-200 dark:border-slate-700 flex items-center justify-between gap-3 shrink-0">
          <div class="flex items-center gap-2.5 min-w-0 border-s-4 border-wasl-primary dark:border-wasl-accent ps-2.5">
            <div class="min-w-0">
              <p id="contextBarTitle" class="text-xs font-bold text-wasl-primary dark:text-wasl-accent truncate"></p>
              <p id="contextBarText" class="text-xs text-slate-600 dark:text-slate-300 truncate"></p>
            </div>
          </div>
          <button id="cancelContextBtn" class="w-7 h-7 rounded-full hover:bg-slate-200 dark:hover:bg-slate-700 flex items-center justify-center text-slate-500 shrink-0">
            <i class="fa-solid fa-xmark text-sm"></i>
          </button>
        </div>

        <!-- Upload Progress Bar -->
        <div id="uploadProgressWrap" class="hidden h-1 w-full bg-slate-200 dark:bg-slate-700 shrink-0 overflow-hidden">
          <div id="uploadProgressBar" class="h-full bg-wasl-accent w-0 transition-all duration-150"></div>
        </div>

        <!-- Composer Input Area -->
        <footer class="p-2.5 sm:px-4 sm:py-3 bg-slate-100 dark:bg-wasl-surfaceDark border-t border-slate-200 dark:border-slate-700/80 flex items-end gap-2 relative shrink-0">
          <!-- Emoji Picker Popover -->
          <div id="emojiPicker" class="hidden absolute bottom-16 start-3 w-72 sm:w-80 p-3 rounded-2xl bg-white dark:bg-wasl-panelDark shadow-2xl border border-slate-200 dark:border-slate-700 z-30">
            <div class="grid grid-cols-8 gap-1 text-xl max-h-48 overflow-y-auto" id="emojiGrid"></div>
          </div>

          <button id="emojiBtn" type="button" class="w-10 h-10 rounded-full hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300 flex items-center justify-center shrink-0 transition" title="Emoji">
            <i class="fa-regular fa-face-smile text-lg"></i>
          </button>

          <label for="imageFileInput" class="w-10 h-10 rounded-full hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300 flex items-center justify-center shrink-0 cursor-pointer transition" title="إرسال صورة">
            <i class="fa-regular fa-image text-lg"></i>
            <input id="imageFileInput" type="file" accept="image/*" class="hidden" />
          </label>

          <div class="flex-1 bg-white dark:bg-wasl-panelDark rounded-2xl px-4 py-2 border border-slate-200/80 dark:border-slate-600/60 focus-within:border-wasl-primary dark:focus-within:border-wasl-accent transition">
            <textarea id="messageInput" rows="1" data-i18n-placeholder="typeMessagePlaceholder" placeholder="اكتب رسالة..." class="w-full bg-transparent text-sm resize-none max-h-28 focus:outline-none leading-relaxed"></textarea>
          </div>

          <button id="sendMessageBtn" type="button" class="w-10 h-10 rounded-full bg-wasl-primary hover:bg-wasl-dark text-white flex items-center justify-center shrink-0 shadow-md transition">
            <i class="fa-solid fa-paper-plane text-sm rtl:-scale-x-100"></i>
          </button>
        </footer>
      </div>
    </main>
  </div>

  <!-- MODAL: NEW CHAT / SEARCH USERS -->
  <div id="newChatModal" class="hidden fixed inset-0 z-50 bg-black/50 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white dark:bg-wasl-panelDark w-full max-w-md rounded-2xl shadow-2xl border border-slate-200 dark:border-slate-700 overflow-hidden flex flex-col max-h-[80vh]">
      <div class="px-5 py-4 bg-wasl-primary text-white flex items-center justify-between">
        <h3 class="font-bold text-sm" data-i18n="newChatModalTitle">بدء محادثة جديدة</h3>
        <button data-close="newChatModal" class="w-8 h-8 rounded-full hover:bg-white/20 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div class="p-4 border-b border-slate-100 dark:border-slate-800">
        <div class="relative">
          <i class="fa-solid fa-magnifying-glass absolute top-1/2 -translate-y-1/2 start-3.5 text-slate-400 text-xs"></i>
          <input id="userSearchInput" type="text" data-i18n-placeholder="searchUsersPlaceholder" placeholder="ابحث بالاسم أو البريد الإلكتروني..." class="w-full ps-9 pe-3 py-2.5 rounded-xl bg-slate-100 dark:bg-wasl-surfaceDark text-sm focus:outline-none focus:ring-2 focus:ring-wasl-primary/40" />
        </div>
      </div>
      <div id="userSearchResults" class="flex-1 overflow-y-auto divide-y divide-slate-100 dark:divide-slate-800 p-2 min-h-[160px]">
        <p class="text-center text-xs text-slate-400 py-8" data-i18n="searchUsersHint">جاري جلب المستخدمين المسجلين...</p>
      </div>
    </div>
  </div>

  <!-- MODAL: PROFILE EDITOR -->
  <div id="profileModal" class="hidden fixed inset-0 z-50 bg-black/50 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white dark:bg-wasl-panelDark w-full max-w-md rounded-2xl shadow-2xl border border-slate-200 dark:border-slate-700 overflow-hidden">
      <div class="px-5 py-4 bg-wasl-primary text-white flex items-center justify-between">
        <h3 class="font-bold text-sm" data-i18n="profileModalTitle">الملف الشخصي</h3>
        <button data-close="profileModal" class="w-8 h-8 rounded-full hover:bg-white/20 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <form id="profileForm" class="p-6 space-y-5">
        <div class="flex flex-col items-center">
          <div class="relative group">
            <img id="profilePreviewImg" src="" onerror="this.src='https://placehold.co/160x160/075E54/FFFFFF?text=W'" class="w-24 h-24 rounded-full object-cover border-4 border-wasl-primary/20 shadow-lg" alt="Avatar" />
            <label for="avatarFileInput" class="absolute bottom-0 end-0 w-9 h-9 rounded-full bg-wasl-primary hover:bg-wasl-dark text-white flex items-center justify-center cursor-pointer shadow-lg border-2 border-white dark:border-wasl-panelDark transition">
              <i class="fa-solid fa-camera text-xs"></i>
              <input id="avatarFileInput" type="file" accept="image/*" class="hidden" />
            </label>
          </div>
          <p id="profileEmailText" class="text-xs text-slate-400 mt-2.5"></p>
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1.5" data-i18n="fullName">الاسم الكامل</label>
          <input id="profileNameInput" type="text" required class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-wasl-surfaceDark border border-slate-200 dark:border-slate-600 focus:border-wasl-primary focus:outline-none text-sm" />
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1.5" data-i18n="bioLabel">الوصف الشخصي (Bio)</label>
          <textarea id="profileBioInput" rows="2" maxlength="120" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-wasl-surfaceDark border border-slate-200 dark:border-slate-600 focus:border-wasl-primary focus:outline-none text-sm resize-none"></textarea>
        </div>

        <button id="saveProfileBtn" type="submit" class="w-full py-2.5 rounded-xl bg-wasl-primary hover:bg-wasl-dark text-white font-bold text-sm shadow-lg flex items-center justify-center gap-2 transition">
          <span data-i18n="saveChanges">حفظ التغييرات</span>
          <i id="saveProfileSpinner" class="hidden fa-solid fa-circle-notch fa-spin"></i>
        </button>
      </form>
    </div>
  </div>

  <!-- MODAL: SETTINGS & SECURITY INFO -->
  <div id="settingsModal" class="hidden fixed inset-0 z-50 bg-black/50 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white dark:bg-wasl-panelDark w-full max-w-md rounded-2xl shadow-2xl border border-slate-200 dark:border-slate-700 overflow-hidden">
      <div class="px-5 py-4 bg-wasl-primary text-white flex items-center justify-between">
        <h3 class="font-bold text-sm flex items-center gap-2">
          <i class="fa-solid fa-shield-halved"></i>
          <span data-i18n="settingsTitle">الإعدادات والأمان</span>
        </h3>
        <button data-close="settingsModal" class="w-8 h-8 rounded-full hover:bg-white/20 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div class="p-5 space-y-4 text-sm leading-relaxed">
        <div class="p-3.5 rounded-xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800/60">
          <h4 class="font-bold text-wasl-primary dark:text-wasl-accent text-xs mb-1" data-i18n="mvpScopeTitle">نطاق النسخة الحالية (MVP)</h4>
          <p class="text-xs text-slate-600 dark:text-slate-300" data-i18n="mvpScopeBody">
            تعمل هذه النسخة فعلياً على Firebase (Auth + Cloud Firestore + Storage) وتشمل: إنشاء الحسابات، تعديل الملف الشخصي، البحث عن المستخدمين، المحادثات الفورية، الصور، الرد، التعديل، الحذف، التثبيت، الأرشفة، ومؤشر الكتابة.
          </p>
        </div>

        <div class="p-3.5 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800/60">
          <h4 class="font-bold text-amber-700 dark:text-amber-400 text-xs mb-1" data-i18n="roadmapTitle">مراحل التطوير القادمة (غير مفعّلة بعد)</h4>
          <ul class="text-xs text-slate-600 dark:text-slate-300 list-disc ps-4 space-y-1" data-i18n-html="roadmapList">
            <li>التشفير من طرف إلى طرف (E2EE) — لا ندّعي وجوده حالياً.</li>
            <li>المجموعات والصلاحيات (Groups).</li>
            <li>الحالات لمدة 24 ساعة (Stories).</li>
            <li>إشعارات الدفع (Firebase Cloud Messaging).</li>
            <li>مكالمات الصوت والفيديو (WebRTC).</li>
          </ul>
        </div>

        <div class="text-[11px] text-slate-400 flex items-center justify-between pt-2 border-t border-slate-100 dark:border-slate-800">
          <span>Project ID: <strong class="text-slate-600 dark:text-slate-300">twasl-842bb</strong></span>
          <span>WASL v1.0 MVP</span>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL: IMAGE LIGHTBOX -->
  <div id="lightboxModal" class="hidden fixed inset-0 z-[60] bg-black/90 flex items-center justify-center p-4" onclick="this.classList.add('hidden')">
    <button class="absolute top-4 end-4 w-10 h-10 rounded-full bg-white/15 hover:bg-white/25 text-white flex items-center justify-center">
      <i class="fa-solid fa-xmark text-lg"></i>
    </button>
    <img id="lightboxImg" src="" class="max-w-full max-h-[90vh] rounded-xl shadow-2xl object-contain" alt="Preview" onclick="event.stopPropagation()" />
  </div>

  <!-- FIREBASE + APPLICATION LOGIC -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
    import {
      getAuth, onAuthStateChanged, signInWithEmailAndPassword,
      createUserWithEmailAndPassword, signInWithPopup, GoogleAuthProvider,
      signOut, updateProfile
    } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";
    import {
      getFirestore, doc, setDoc, getDoc, getDocs, addDoc, updateDoc,
      collection, query, where, orderBy, onSnapshot, serverTimestamp,
      arrayUnion, arrayRemove, increment
    } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";
    import {
      getStorage, ref, uploadBytesResumable, getDownloadURL
    } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-storage.js";

    // =========================================================================
    // 1. FIREBASE INITIALIZATION
    // =========================================================================
    const firebaseConfig = {
      apiKey: "AIzaSyDl9I_tYFZ6o4Hy3rkAlWe4Nsh33xepXQ0",
      authDomain: "twasl-842bb.firebaseapp.com",
      projectId: "twasl-842bb",
      storageBucket: "twasl-842bb.firebasestorage.app",
      messagingSenderId: "699522138309",
      appId: "1:699522138309:web:241a124cef6c7eec7030ac",
      measurementId: "G-CCD6ZLP2YX"
    };

    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);
    const db = getFirestore(app);
    const storage = getStorage(app);
    const googleProvider = new GoogleAuthProvider();

    // =========================================================================
    // 2. INTERNATIONALIZATION (AR RTL / EN LTR)
    // =========================================================================
    const i18n = {
      ar: {
        offlineBanner: "أنت غير متصل بالإنترنت. ستظهر الرسائل عند عودة الاتصال.",
        loadingApp: "جاري الاتصال بـ Firebase...",
        brandTagline: "مراسلة فورية آمنة وسريعة",
        login: "تسجيل الدخول",
        signup: "إنشاء حساب",
        fullName: "الاسم الكامل",
        email: "البريد الإلكتروني",
        password: "كلمة المرور",
        loginBtn: "دخول إلى وَصْل",
        signupBtn: "إنشاء حساب جديد",
        or: "أو",
        googleSignIn: "المتابعة باستخدام Google",
        authFooterNote: "نسخة MVP متصلة مباشرة بـ Firebase (twasl-842bb). لا توجد بيانات وهمية.",
        searchChatsPlaceholder: "ابحث في المحادثات...",
        filterAll: "الكل",
        filterUnread: "غير مقروءة",
        filterArchived: "المؤرشفة",
        loadingChats: "جاري تحميل المحادثات...",
        noChatsYet: "لا توجد محادثات بعد. اضغط على أيقونة المحادثة الجديدة لبدء التواصل!",
        emptyChatDesc: "اختر محادثة من القائمة الجانبية أو ابدأ محادثة جديدة بالبحث عن المستخدمين المسجلين عبر البريد الإلكتروني أو الاسم.",
        startNewChat: "بدء محادثة جديدة",
        mvpSecurityBadge: "نسخة MVP • محمية بـ Firebase Auth & Firestore",
        searchInChatPlaceholder: "ابحث داخل هذه المحادثة...",
        typingNow: "يكتب الآن",
        typeMessagePlaceholder: "اكتب رسالة...",
        newChatModalTitle: "بدء محادثة جديدة",
        searchUsersPlaceholder: "ابحث بالاسم أو البريد الإلكتروني...",
        searchUsersHint: "جاري جلب المستخدمين المسجلين...",
        noUsersFound: "لم يتم العثور على مستخدمين مطابقين.",
        profileModalTitle: "الملف الشخصي",
        bioLabel: "الوصف الشخصي (Bio)",
        saveChanges: "حفظ التغييرات",
        settingsTitle: "الإعدادات والأمان",
        mvpScopeTitle: "نطاق النسخة الحالية (MVP)",
        mvpScopeBody: "تعمل هذه النسخة فعلياً على Firebase (Auth + Cloud Firestore + Storage) وتشمل: إنشاء الحسابات، تعديل الملف الشخصي، البحث عن المستخدمين، المحادثات الفورية، الصور، الرد، التعديل، الحذف، التثبيت، الأرشفة، ومؤشر الكتابة.",
        roadmapTitle: "مراحل التطوير القادمة (غير مفعّلة بعد)",
        roadmapList: "<li>التشفير من طرف إلى طرف (E2EE) — لا ندّعي وجوده حالياً.</li><li>المجموعات والصلاحيات (Groups).</li><li>الحالات لمدة 24 ساعة (Stories).</li><li>إشعارات الدفع (Firebase Cloud Messaging).</li><li>مكالمات الصوت والفيديو (WebRTC).</li>",
        online: "متصل الآن",
        lastSeen: "آخر ظهور",
        today: "اليوم",
        yesterday: "أمس",
        edited: "تم التعديل",
        deletedMessage: "تم حذف هذه الرسالة",
        photoMessage: "📷 صورة",
        replyingTo: "الرد على",
        editingMessage: "تعديل الرسالة",
        profileSaved: "تم تحديث الملف الشخصي بنجاح",
        chatPinned: "تم تثبيت المحادثة",
        chatUnpinned: "تم إلغاء تثبيت المحادثة",
        chatArchived: "تمت أرشفة المحادثة",
        chatUnarchived: "تم إلغاء أرشفة المحادثة",
      },
      en: {
        offlineBanner: "You are offline. Messages will sync when back online.",
        loadingApp: "Connecting to Firebase...",
        brandTagline: "Fast & Secure Instant Messaging",
        login: "Sign In",
        signup: "Create Account",
        fullName: "Full Name",
        email: "Email Address",
        password: "Password",
        loginBtn: "Sign In to WASL",
        signupBtn: "Create Account",
        or: "OR",
        googleSignIn: "Continue with Google",
        authFooterNote: "MVP connected live to Firebase (twasl-842bb). No mock data.",
        searchChatsPlaceholder: "Search chats...",
        filterAll: "All",
        filterUnread: "Unread",
        filterArchived: "Archived",
        loadingChats: "Loading conversations...",
        noChatsYet: "No conversations yet. Click the new chat icon to start messaging!",
        emptyChatDesc: "Select a conversation from the sidebar or start a new chat by searching registered users by name or email.",
        startNewChat: "Start New Chat",
        mvpSecurityBadge: "MVP Edition • Secured by Firebase Auth & Firestore",
        searchInChatPlaceholder: "Search messages in this chat...",
        typingNow: "typing",
        typeMessagePlaceholder: "Type a message...",
        newChatModalTitle: "Start New Chat",
        searchUsersPlaceholder: "Search by name or email...",
        searchUsersHint: "Fetching registered users...",
        noUsersFound: "No matching users found.",
        profileModalTitle: "My Profile",
        bioLabel: "Bio",
        saveChanges: "Save Changes",
        settingsTitle: "Settings & Security",
        mvpScopeTitle: "Current MVP Scope",
        mvpScopeBody: "This app runs live on Firebase (Auth + Cloud Firestore + Storage) with account auth, profile editing, user search, real-time 1-on-1 chats, image uploads, reply, edit, soft delete, pin, archive, and typing indicators.",
        roadmapTitle: "Upcoming Phases (Not yet implemented)",
        roadmapList: "<li>End-to-End Encryption (E2EE) — not claimed active yet.</li><li>Groups & Admin Roles.</li><li>24-hour Stories.</li><li>Push Notifications (Firebase Cloud Messaging).</li><li>Voice & Video Calls (WebRTC).</li>",
        online: "Online",
        lastSeen: "Last seen",
        today: "Today",
        yesterday: "Yesterday",
        edited: "edited",
        deletedMessage: "This message was deleted",
        photoMessage: "📷 Photo",
        replyingTo: "Replying to",
        editingMessage: "Editing message",
        profileSaved: "Profile updated successfully",
        chatPinned: "Chat pinned",
        chatUnpinned: "Chat unpinned",
        chatArchived: "Chat archived",
        chatUnarchived: "Chat unarchived",
      }
    };

    let currentLang = localStorage.getItem('wasl_lang') || 'ar';
    let currentTheme = localStorage.getItem('wasl_theme') || 'light';

    function t(key) { return (i18n[currentLang] && i18n[currentLang][key]) || key; }

    function applyLanguage(lang) {
      currentLang = lang;
      localStorage.setItem('wasl_lang', lang);
      document.documentElement.lang = lang;
      document.documentElement.dir = lang === 'ar' ? 'rtl' : 'ltr';
      document.querySelectorAll('[data-i18n]').forEach(el => {
        el.textContent = t(el.getAttribute('data-i18n'));
      });
      document.querySelectorAll('[data-i18n-placeholder]').forEach(el => {
        el.placeholder = t(el.getAttribute('data-i18n-placeholder'));
      });
      document.querySelectorAll('[data-i18n-html]').forEach(el => {
        el.innerHTML = t(el.getAttribute('data-i18n-html'));
      });
      const toggleLabel = lang === 'ar' ? 'EN' : 'عربي';
      document.getElementById('toggleLangBtn').textContent = toggleLabel;
      document.getElementById('authLangBtn').textContent = toggleLabel;
      document.getElementById('authSubmitText').textContent = authMode === 'login' ? t('loginBtn') : t('signupBtn');
      renderChatList();
    }

    function applyTheme(theme) {
      currentTheme = theme;
      localStorage.setItem('wasl_theme', theme);
      document.documentElement.classList.toggle('dark', theme === 'dark');
      const iconClass = theme === 'dark' ? 'fa-solid fa-sun' : 'fa-solid fa-moon';
      document.querySelector('#toggleThemeBtn i').className = iconClass + ' text-sm';
      document.querySelector('#authThemeBtn i').className = iconClass;
    }

    // =========================================================================
    // 3. APP STATE
    // =========================================================================
    let authMode = 'login'; // 'login' | 'signup'
    let currentUser = null;
    let currentUserProfile = null;
    let chatsData = [];
    let userCache = new Map();
    let activeChatId = null;
    let activePeer = null;
    let activeChatUnsub = null;
    let activeChatDocUnsub = null;
    let chatsListUnsub = null;
    let peerDocUnsub = null;
    let activeMessages = [];
    let chatFilter = 'all'; // 'all' | 'unread' | 'archived'
    let composerMode = null; // { type: 'reply'|'edit', msg }
    let typingTimeout = null;
    let selectedAvatarFile = null;

    // =========================================================================
    // 4. UI HELPERS
    // =========================================================================
    function showToast(msg, type = 'info') {
      const wrap = document.getElementById('toastContainer');
      const colors = {
        info: 'bg-slate-800 text-white',
        success: 'bg-emerald-700 text-white',
        error: 'bg-red-600 text-white'
      };
      const el = document.createElement('div');
      el.className = `${colors[type] || colors.info} px-4 py-2.5 rounded-xl shadow-xl text-xs font-semibold text-center pointer-events-auto transition-all duration-300`;
      el.textContent = msg;
      wrap.appendChild(el);
      setTimeout(() => { el.style.opacity = '0'; setTimeout(() => el.remove(), 300); }, 3000);
    }

    function formatTime(ts) {
      if (!ts) return '';
      const d = ts.toDate ? ts.toDate() : new Date(ts);
      return d.toLocaleTimeString(currentLang === 'ar' ? 'ar-EG' : 'en-US', { hour: '2-digit', minute: '2-digit' });
    }

    function formatDateDivider(ts) {
      if (!ts) return '';
      const d = ts.toDate ? ts.toDate() : new Date(ts);
      const now = new Date();
      const today = new Date(now.getFullYear(), now.getMonth(), now.getDate());
      const msgDay = new Date(d.getFullYear(), d.getMonth(), d.getDate());
      const diff = (today - msgDay) / (1000 * 60 * 60 * 24);
      if (diff === 0) return t('today');
      if (diff === 1) return t('yesterday');
      return d.toLocaleDateString(currentLang === 'ar' ? 'ar-EG' : 'en-US', { day: 'numeric', month: 'short', year: 'numeric' });
    }

    function friendlyFirebaseError(err) {
      const code = err?.code || '';
      const isAr = currentLang === 'ar';
      if (code === 'auth/invalid-credential' || code === 'auth/wrong-password' || code === 'auth/user-not-found')
        return isAr ? 'البريد الإلكتروني أو كلمة المرور غير صحيحة.' : 'Invalid email or password.';
      if (code === 'auth/email-already-in-use')
        return isAr ? 'هذا البريد الإلكتروني مستخدم بالفعل.' : 'This email is already registered.';
      if (code === 'auth/weak-password')
        return isAr ? 'كلمة المرور يجب أن تكون 6 أحرف على الأقل.' : 'Password must be at least 6 characters.';
      if (code === 'auth/operation-not-allowed')
        return isAr ? 'طريقة التسجيل غير مفعّلة في Firebase Console (Authentication → Sign-in method).' : 'Sign-in method not enabled in Firebase Console.';
      if (code === 'auth/popup-closed-by-user')
        return isAr ? 'تم إغلاق نافذة تسجيل الدخول بـ Google.' : 'Google sign-in popup was closed.';
      if (code === 'permission-denied')
        return isAr ? 'تم رفض الوصول من قواعد Firestore Security Rules. تأكد من تفعيل Firestore وضبط القواعد.' : 'Permission denied by Firestore Security Rules.';
      return err?.message || (isAr ? 'حدث خطأ غير متوقع.' : 'An unexpected error occurred.');
    }

    function escapeHTML(str = '') {
      return str.replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]));
    }

    function avatarFallback(name = 'W') {
      const initial = (name || 'W').trim().charAt(0).toUpperCase();
      return `https://placehold.co/96x96/075E54/FFFFFF?text=${encodeURIComponent(initial)}`;
    }

    // Offline banner listener
    function updateOnlineUI() {
      document.getElementById('offlineBanner').classList.toggle('hidden', navigator.onLine);
    }
    window.addEventListener('online', updateOnlineUI);
    window.addEventListener('offline', updateOnlineUI);
    updateOnlineUI();

    // =========================================================================
    // 5. AUTHENTICATION & USER PROFILE
    // =========================================================================
    function setAuthMode(mode) {
      authMode = mode;
      const isLogin = mode === 'login';
      document.getElementById('nameFieldWrap').classList.toggle('hidden', isLogin);
      document.getElementById('authName').required = !isLogin;
      document.getElementById('authSubmitText').textContent = isLogin ? t('loginBtn') : t('signupBtn');
      document.getElementById('tabLogin').className = isLogin
        ? 'py-3.5 text-sm font-bold border-b-2 border-wasl-primary text-wasl-primary dark:text-wasl-accent dark:border-wasl-accent transition'
        : 'py-3.5 text-sm font-semibold border-b-2 border-transparent text-slate-500 dark:text-slate-400 hover:text-slate-700 transition';
      document.getElementById('tabSignup').className = !isLogin
        ? 'py-3.5 text-sm font-bold border-b-2 border-wasl-primary text-wasl-primary dark:text-wasl-accent dark:border-wasl-accent transition'
        : 'py-3.5 text-sm font-semibold border-b-2 border-transparent text-slate-500 dark:text-slate-400 hover:text-slate-700 transition';
      document.getElementById('authError').classList.add('hidden');
    }

    document.getElementById('tabLogin').addEventListener('click', () => setAuthMode('login'));
    document.getElementById('tabSignup').addEventListener('click', () => setAuthMode('signup'));

    document.getElementById('authForm').addEventListener('submit', async (e) => {
      e.preventDefault();
      const errBox = document.getElementById('authError');
      const spinner = document.getElementById('authSubmitSpinner');
      const btn = document.getElementById('authSubmitBtn');
      errBox.classList.add('hidden');
      spinner.classList.remove('hidden');
      btn.disabled = true;

      const email = document.getElementById('authEmail').value.trim();
      const password = document.getElementById('authPassword').value;
      const name = document.getElementById('authName').value.trim();

      try {
        if (authMode === 'signup') {
          const cred = await createUserWithEmailAndPassword(auth, email, password);
          await updateProfile(cred.user, { displayName: name || email.split('@')[0] });
          await ensureUserDoc(cred.user, name || email.split('@')[0]);
        } else {
          await signInWithEmailAndPassword(auth, email, password);
        }
      } catch (err) {
        errBox.textContent = friendlyFirebaseError(err);
        errBox.classList.remove('hidden');
      } finally {
        spinner.classList.add('hidden');
        btn.disabled = false;
      }
    });

    document.getElementById('googleSignInBtn').addEventListener('click', async () => {
      const errBox = document.getElementById('authError');
      errBox.classList.add('hidden');
      try {
        const cred = await signInWithPopup(auth, googleProvider);
        await ensureUserDoc(cred.user);
      } catch (err) {
        errBox.textContent = friendlyFirebaseError(err);
        errBox.classList.remove('hidden');
      }
    });

    async function ensureUserDoc(user, customName = null) {
      const refDoc = doc(db, 'users', user.uid);
      const snap = await getDoc(refDoc);
      if (!snap.exists()) {
        const profile = {
          uid: user.uid,
          displayName: customName || user.displayName || user.email.split('@')[0],
          email: user.email,
          photoURL: user.photoURL || '',
          bio: currentLang === 'ar' ? 'أستخدم تطبيق وَصْل' : 'Hey there! I am using WASL.',
          online: true,
          lastSeen: serverTimestamp(),
          createdAt: serverTimestamp()
        };
        await setDoc(refDoc, profile);
        currentUserProfile = profile;
      } else {
        await updateDoc(refDoc, { online: true, lastSeen: serverTimestamp() });
        currentUserProfile = snap.data();
      }
      userCache.set(user.uid, currentUserProfile);
      syncMyHeaderUI();
    }

    function syncMyHeaderUI() {
      if (!currentUserProfile) return;
      document.getElementById('myDisplayNameHeader').textContent = currentUserProfile.displayName || '';
      const img = document.getElementById('myAvatarImg');
      img.src = currentUserProfile.photoURL || avatarFallback(currentUserProfile.displayName);
      document.getElementById('profilePreviewImg').src = currentUserProfile.photoURL || avatarFallback(currentUserProfile.displayName);
      document.getElementById('profileNameInput').value = currentUserProfile.displayName || '';
      document.getElementById('profileBioInput').value = currentUserProfile.bio || '';
      document.getElementById('profileEmailText').textContent = currentUserProfile.email || '';
    }

    async function fetchUserProfile(uid) {
      if (userCache.has(uid)) return userCache.get(uid);
      try {
        const snap = await getDoc(doc(db, 'users', uid));
        if (snap.exists()) {
          userCache.set(uid, snap.data());
          return snap.data();
        }
      } catch (e) { console.error(e); }
      return { uid, displayName: 'User', photoURL: '', online: false };
    }

    document.getElementById('logoutBtn').addEventListener('click', async () => {
      if (currentUser) {
        try {
          await updateDoc(doc(db, 'users', currentUser.uid), { online: false, lastSeen: serverTimestamp() });
        } catch (e) {}
      }
      cleanupListeners();
      await signOut(auth);
    });

    window.addEventListener('beforeunload', () => {
      if (currentUser) {
        updateDoc(doc(db, 'users', currentUser.uid), { online: false, lastSeen: serverTimestamp() }).catch(() => {});
      }
    });

    // Profile Edit Modal
    document.getElementById('openProfileBtn').addEventListener('click', () => {
      selectedAvatarFile = null;
      syncMyHeaderUI();
      document.getElementById('profileModal').classList.remove('hidden');
    });

    document.getElementById('avatarFileInput').addEventListener('change', (e) => {
      const file = e.target.files?.[0];
      if (!file) return;
      selectedAvatarFile = file;
      const reader = new FileReader();
      reader.onload = ev => { document.getElementById('profilePreviewImg').src = ev.target.result; };
      reader.readAsDataURL(file);
    });

    document.getElementById('profileForm').addEventListener('submit', async (e) => {
      e.preventDefault();
      if (!currentUser) return;
      const spinner = document.getElementById('saveProfileSpinner');
      const btn = document.getElementById('saveProfileBtn');
      spinner.classList.remove('hidden');
      btn.disabled = true;

      try {
        let photoURL = currentUserProfile?.photoURL || '';
        if (selectedAvatarFile) {
          const storageRef = ref(storage, `avatars/${currentUser.uid}`);
          const task = await uploadBytesResumable(storageRef, selectedAvatarFile);
          photoURL = await getDownloadURL(task.ref);
        }
        const displayName = document.getElementById('profileNameInput').value.trim();
        const bio = document.getElementById('profileBioInput').value.trim();

        await updateDoc(doc(db, 'users', currentUser.uid), { displayName, bio, photoURL });
        await updateProfile(currentUser, { displayName, photoURL });

        currentUserProfile = { ...currentUserProfile, displayName, bio, photoURL };
        userCache.set(currentUser.uid, currentUserProfile);
        syncMyHeaderUI();
        document.getElementById('profileModal').classList.add('hidden');
        showToast(t('profileSaved'), 'success');
      } catch (err) {
        showToast(friendlyFirebaseError(err), 'error');
      } finally {
        spinner.classList.add('hidden');
        btn.disabled = false;
      }
    });

    // =========================================================================
    // 6. AUTH STATE OBSERVER
    // =========================================================================
    function cleanupListeners() {
      if (chatsListUnsub) { chatsListUnsub(); chatsListUnsub = null; }
      if (activeChatUnsub) { activeChatUnsub(); activeChatUnsub = null; }
      if (activeChatDocUnsub) { activeChatDocUnsub(); activeChatDocUnsub = null; }
      if (peerDocUnsub) { peerDocUnsub(); peerDocUnsub = null; }
    }

    onAuthStateChanged(auth, async (user) => {
      const boot = document.getElementById('bootLoader');
      if (user) {
        currentUser = user;
        try {
          await ensureUserDoc(user);
        } catch (err) {
          showToast(friendlyFirebaseError(err), 'error');
        }
        document.getElementById('authScreen').classList.add('hidden');
        document.getElementById('mainApp').classList.remove('hidden');
        subscribeToChats();
      } else {
        currentUser = null;
        currentUserProfile = null;
        activeChatId = null;
        chatsData = [];
        document.getElementById('mainApp').classList.add('hidden');
        document.getElementById('authScreen').classList.remove('hidden');
      }
      boot.classList.add('opacity-0', 'pointer-events-none');
      setTimeout(() => boot.classList.add('hidden'), 300);
    });

    // =========================================================================
    // 7. CHATS LIST & USER SEARCH
    // =========================================================================
    function subscribeToChats() {
      if (chatsListUnsub) chatsListUnsub();
      const q = query(
        collection(db, 'chats'),
        where('participants', 'array-contains', currentUser.uid)
      );
      chatsListUnsub = onSnapshot(q, async (snapshot) => {
        const list = [];
        for (const docSnap of snapshot.docs) {
          const data = { id: docSnap.id, ...docSnap.data() };
          const peerUid = (data.participants || []).find(uid => uid !== currentUser.uid);
          if (peerUid) data.peer = await fetchUserProfile(peerUid);
          list.push(data);
        }
        // Sort: pinned first, then latest message
        list.sort((a, b) => {
          const aPin = (a.pinnedBy || []).includes(currentUser.uid) ? 1 : 0;
          const bPin = (b.pinnedBy || []).includes(currentUser.uid) ? 1 : 0;
          if (aPin !== bPin) return bPin - aPin;
          const aTime = a.lastMessageAt?.toMillis?.() || a.createdAt?.toMillis?.() || 0;
          const bTime = b.lastMessageAt?.toMillis?.() || b.createdAt?.toMillis?.() || 0;
          return bTime - aTime;
        });
        chatsData = list;
        renderChatList();
      }, (err) => {
        document.getElementById('chatListContainer').innerHTML = `
          <div class="p-6 text-center text-xs text-red-500 leading-relaxed">
            <i class="fa-solid fa-triangle-exclamation text-lg mb-2"></i>
            <p>${escapeHTML(friendlyFirebaseError(err))}</p>
          </div>`;
      });
    }

    function renderChatList() {
      const container = document.getElementById('chatListContainer');
      const search = document.getElementById('chatListSearch').value.trim().toLowerCase();

      const filtered = chatsData.filter(chat => {
        const isArchived = (chat.archivedBy || []).includes(currentUser?.uid);
        const unreadCount = chat.unreadCount?.[currentUser?.uid] || 0;
        if (chatFilter === 'archived' && !isArchived) return false;
        if (chatFilter === 'all' && isArchived) return false;
        if (chatFilter === 'unread' && (isArchived || unreadCount === 0)) return false;
        if (search) {
          const name = (chat.peer?.displayName || '').toLowerCase();
          const last = (chat.lastMessage || '').toLowerCase();
          return name.includes(search) || last.includes(search);
        }
        return true;
      });

      if (!filtered.length) {
        container.innerHTML = `<div class="p-8 text-center text-xs text-slate-400 leading-relaxed">${t('noChatsYet')}</div>`;
        return;
      }

      container.innerHTML = filtered.map(chat => {
        const peer = chat.peer || { displayName: 'User', photoURL: '' };
        const isActive = chat.id === activeChatId;
        const isPinned = (chat.pinnedBy || []).includes(currentUser?.uid);
        const unread = chat.unreadCount?.[currentUser?.uid] || 0;
        const timeStr = formatTime(chat.lastMessageAt || chat.createdAt);
        const isTyping = peer.uid && chat.typing?.[peer.uid];

        return `
          <button data-chat-id="${chat.id}" class="w-full px-3.5 py-3 flex items-center gap-3 text-start transition ${isActive ? 'bg-emerald-50 dark:bg-wasl-surfaceDark' : 'hover:bg-slate-50 dark:hover:bg-wasl-surfaceDark/50'}">
            <div class="relative shrink-0">
              <img src="${peer.photoURL || avatarFallback(peer.displayName)}" onerror="this.src='${avatarFallback(peer.displayName)}'" class="w-12 h-12 rounded-full object-cover" alt="" />
              ${peer.online ? '<span class="absolute bottom-0 end-0 w-3 h-3 rounded-full bg-wasl-accent border-2 border-white dark:border-wasl-panelDark"></span>' : ''}
            </div>
            <div class="flex-1 min-w-0">
              <div class="flex items-center justify-between gap-2">
                <h4 class="font-bold text-sm text-slate-900 dark:text-slate-100 truncate">${escapeHTML(peer.displayName)}</h4>
                <span class="text-[11px] shrink-0 ${unread ? 'text-wasl-accent font-bold' : 'text-slate-400'}">${timeStr}</span>
              </div>
              <div class="flex items-center justify-between gap-2 mt-0.5">
                <p class="text-xs truncate ${isTyping ? 'text-wasl-primary dark:text-wasl-accent font-semibold' : 'text-slate-500 dark:text-slate-400'}">
                  ${isTyping ? t('typingNow') + '...' : escapeHTML(chat.lastMessage || '')}
                </p>
                <div class="flex items-center gap-1.5 shrink-0">
                  ${isPinned ? '<i class="fa-solid fa-thumbtack text-[10px] text-slate-400 rotate-45"></i>' : ''}
                  ${unread > 0 ? `<span class="min-w-[20px] h-5 px-1.5 rounded-full bg-wasl-accent text-white text-[10px] font-bold flex items-center justify-center">${unread}</span>` : ''}
                </div>
              </div>
            </div>
          </button>`;
      }).join('');

      container.querySelectorAll('[data-chat-id]').forEach(btn => {
        btn.addEventListener('click', () => openChat(btn.getAttribute('data-chat-id')));
      });
    }

    document.getElementById('chatListSearch').addEventListener('input', renderChatList);
    ['All', 'Unread', 'Archived'].forEach(f => {
      document.getElementById(`filter${f}Btn`).addEventListener('click', () => {
        chatFilter = f.toLowerCase();
        ['All', 'Unread', 'Archived'].forEach(k => {
          const el = document.getElementById(`filter${k}Btn`);
          const active = k.toLowerCase() === chatFilter;
          el.className = active
            ? 'px-3 py-1 rounded-full bg-wasl-primary text-white transition flex items-center gap-1'
            : 'px-3 py-1 rounded-full bg-slate-100 dark:bg-wasl-surfaceDark text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700 transition flex items-center gap-1';
        });
        renderChatList();
      });
    });

    // New Chat User Search
    async function openNewChatModal() {
      document.getElementById('newChatModal').classList.remove('hidden');
      document.getElementById('userSearchInput').value = '';
      await loadAllUsers('');
    }
    document.getElementById('newChatBtn').addEventListener('click', openNewChatModal);
    document.getElementById('emptyNewChatBtn').addEventListener('click', openNewChatModal);

    async function loadAllUsers(filterText) {
      const container = document.getElementById('userSearchResults');
      try {
        const snap = await getDocs(collection(db, 'users'));
        const users = [];
        const q = filterText.toLowerCase();
        snap.forEach(d => {
          const u = d.data();
          if (u.uid === currentUser.uid) return;
          userCache.set(u.uid, u);
          if (!q || (u.displayName || '').toLowerCase().includes(q) || (u.email || '').toLowerCase().includes(q)) {
            users.push(u);
          }
        });
        if (!users.length) {
          container.innerHTML = `<p class="text-center text-xs text-slate-400 py-8">${t('noUsersFound')}</p>`;
          return;
        }
        container.innerHTML = users.map(u => `
          <button data-peer-uid="${u.uid}" class="w-full p-2.5 rounded-xl flex items-center gap-3 hover:bg-slate-100 dark:hover:bg-wasl-surfaceDark transition text-start">
            <img src="${u.photoURL || avatarFallback(u.displayName)}" onerror="this.src='${avatarFallback(u.displayName)}'" class="w-10 h-10 rounded-full object-cover shrink-0" alt="" />
            <div class="min-w-0 flex-1">
              <p class="font-bold text-sm truncate">${escapeHTML(u.displayName)}</p>
              <p class="text-xs text-slate-400 truncate">${escapeHTML(u.email)}</p>
            </div>
            <i class="fa-solid fa-paper-plane text-xs text-wasl-primary dark:text-wasl-accent"></i>
          </button>`).join('');
        container.querySelectorAll('[data-peer-uid]').forEach(btn => {
          btn.addEventListener('click', () => startOrOpenChat(btn.getAttribute('data-peer-uid')));
        });
      } catch (err) {
        container.innerHTML = `<p class="text-center text-xs text-red-500 p-4">${escapeHTML(friendlyFirebaseError(err))}</p>`;
      }
    }

    document.getElementById('userSearchInput').addEventListener('input', (e) => loadAllUsers(e.target.value.trim()));

    async function startOrOpenChat(peerUid) {
      const chatId = [currentUser.uid, peerUid].sort().join('_');
      const chatRef = doc(db, 'chats', chatId);
      const snap = await getDoc(chatRef);
      if (!snap.exists()) {
        await setDoc(chatRef, {
          participants: [currentUser.uid, peerUid],
          lastMessage: '',
          lastMessageAt: serverTimestamp(),
          createdAt: serverTimestamp(),
          pinnedBy: [],
          archivedBy: [],
          typing: {},
          unreadCount: { [currentUser.uid]: 0, [peerUid]: 0 }
        });
      }
      document.getElementById('newChatModal').classList.add('hidden');
      openChat(chatId);
    }

    // =========================================================================
    // 8. ACTIVE CHAT, REAL-TIME MESSAGES, TYPING, REPLY, EDIT, DELETE
    // =========================================================================
    async function openChat(chatId) {
      activeChatId = chatId;
      clearComposerContext();
      renderChatList();

      // Switch mobile view
      document.getElementById('sidebarPanel').classList.add('hidden', 'md:flex');
      document.getElementById('chatPanel').classList.remove('hidden');
      document.getElementById('chatPanel').classList.add('flex');
      document.getElementById('emptyChatState').classList.add('hidden');
      document.getElementById('activeChatView').classList.remove('hidden');

      const chat = chatsData.find(c => c.id === chatId);
      const peerUid = chatId.split('_').find(id => id !== currentUser.uid);
      activePeer = chat?.peer || await fetchUserProfile(peerUid);

      document.getElementById('peerNameHeader').textContent = activePeer.displayName || 'User';
      document.getElementById('peerAvatarImg').src = activePeer.photoURL || avatarFallback(activePeer.displayName);

      // Reset my unread count
      updateDoc(doc(db, 'chats', chatId), { [`unreadCount.${currentUser.uid}`]: 0 }).catch(() => {});

      // Subscribe to peer presence
      if (peerDocUnsub) peerDocUnsub();
      peerDocUnsub = onSnapshot(doc(db, 'users', peerUid), (snap) => {
        if (!snap.exists()) return;
        activePeer = snap.data();
        userCache.set(peerUid, activePeer);
        document.getElementById('peerOnlineDot').classList.toggle('hidden', !activePeer.online);
        document.getElementById('peerStatusText').textContent = activePeer.online
          ? t('online')
          : `${t('lastSeen')} ${formatTime(activePeer.lastSeen)}`;
      });

      // Subscribe to chat doc (typing, pin, archive)
      if (activeChatDocUnsub) activeChatDocUnsub();
      activeChatDocUnsub = onSnapshot(doc(db, 'chats', chatId), (snap) => {
        if (!snap.exists()) return;
        const d = snap.data();
        const peerTyping = !!d.typing?.[peerUid];
        document.getElementById('typingIndicatorBar').classList.toggle('hidden', !peerTyping);
        const isPinned = (d.pinnedBy || []).includes(currentUser.uid);
        const isArchived = (d.archivedBy || []).includes(currentUser.uid);
        document.getElementById('pinChatBtn').classList.toggle('text-wasl-primary', isPinned);
        document.getElementById('archiveChatBtn').classList.toggle('text-wasl-primary', isArchived);
      });

      // Subscribe to messages
      if (activeChatUnsub) activeChatUnsub();
      const msgsQuery = query(collection(db, 'chats', chatId, 'messages'), orderBy('createdAt', 'asc'));
      activeChatUnsub = onSnapshot(msgsQuery, (snapshot) => {
        activeMessages = snapshot.docs.map(d => ({ id: d.id, ...d.data() }));
        renderMessages();
        // Mark incoming messages as read
        snapshot.docs.forEach(d => {
          const m = d.data();
          if (m.senderId !== currentUser.uid && !m.read) {
            updateDoc(doc(db, 'chats', chatId, 'messages', d.id), { read: true }).catch(() => {});
          }
        });
      });
    }

    document.getElementById('mobileBackBtn').addEventListener('click', () => {
      document.getElementById('chatPanel').classList.add('hidden');
      document.getElementById('sidebarPanel').classList.remove('hidden');
      activeChatId = null;
      renderChatList();
    });

    function renderMessages() {
      const container = document.getElementById('messagesContainer');
      const filterText = document.getElementById('inChatSearchInput').value.trim().toLowerCase();
      let lastDateLabel = '';
      let html = '';

      activeMessages.forEach(msg => {
        if (filterText && !(msg.text || '').toLowerCase().includes(filterText)) return;
        const dateLabel = formatDateDivider(msg.createdAt);
        if (dateLabel && dateLabel !== lastDateLabel) {
          lastDateLabel = dateLabel;
          html += `<div class="flex justify-center my-3"><span class="px-3 py-1 rounded-lg bg-white/90 dark:bg-wasl-surfaceDark text-[11px] font-semibold text-slate-500 dark:text-slate-300 shadow-sm">${dateLabel}</span></div>`;
        }

        const isMine = msg.senderId === currentUser.uid;
        const bubbleBg = isMine
          ? 'bg-wasl-light dark:bg-wasl-bubbleOutDark text-slate-900 dark:text-slate-100 rounded-2xl rounded-ee-sm'
          : 'bg-white dark:bg-wasl-bubbleInDark text-slate-900 dark:text-slate-100 rounded-2xl rounded-es-sm';

        const replyHtml = msg.replyTo ? `
          <div data-jump-id="${msg.replyTo.id}" class="mb-1.5 p-2 rounded-lg bg-black/5 dark:bg-white/10 border-s-4 border-wasl-primary dark:border-wasl-accent cursor-pointer text-[11px]">
            <p class="font-bold text-wasl-primary dark:text-wasl-accent truncate">${escapeHTML(msg.replyTo.senderName)}</p>
            <p class="text-slate-600 dark:text-slate-300 truncate">${escapeHTML(msg.replyTo.text || t('photoMessage'))}</p>
          </div>` : '';

        const imageHtml = (!msg.deleted && msg.imageURL) ? `
          <img src="${msg.imageURL}" data-lightbox="${msg.imageURL}" class="rounded-xl max-w-[260px] sm:max-w-[300px] max-h-72 object-cover mb-1.5 cursor-pointer hover:opacity-95 transition" alt="Photo" />` : '';

        const textHtml = msg.deleted
          ? `<p class="italic text-xs text-slate-500 dark:text-slate-400 flex items-center gap-1.5"><i class="fa-solid fa-ban text-[10px]"></i> ${t('deletedMessage')}</p>`
          : (msg.text ? `<p class="text-sm whitespace-pre-wrap break-words leading-relaxed">${escapeHTML(msg.text)}</p>` : '');

        const statusIcon = isMine ? (
          msg.read
            ? '<i class="fa-solid fa-check-double text-[11px] text-sky-500"></i>'
            : '<i class="fa-solid fa-check text-[11px] text-slate-400"></i>'
        ) : '';

        const actionsHtml = !msg.deleted ? `
          <div class="opacity-0 group-hover:opacity-100 transition flex items-center gap-1 px-1 self-center">
            <button data-action="reply" data-msg-id="${msg.id}" class="w-6 h-6 rounded-full bg-white/80 dark:bg-wasl-surfaceDark hover:bg-white text-slate-600 dark:text-slate-300 shadow text-[10px]" title="Reply"><i class="fa-solid fa-reply"></i></button>
            ${isMine && msg.text ? `<button data-action="edit" data-msg-id="${msg.id}" class="w-6 h-6 rounded-full bg-white/80 dark:bg-wasl-surfaceDark hover:bg-white text-slate-600 dark:text-slate-300 shadow text-[10px]" title="Edit"><i class="fa-solid fa-pen"></i></button>` : ''}
            ${isMine ? `<button data-action="delete" data-msg-id="${msg.id}" class="w-6 h-6 rounded-full bg-white/80 dark:bg-wasl-surfaceDark hover:bg-red-50 text-red-500 shadow text-[10px]" title="Delete"><i class="fa-solid fa-trash"></i></button>` : ''}
          </div>` : '';

        html += `
          <div id="msg-${msg.id}" class="flex ${isMine ? 'justify-end' : 'justify-start'} group">
            ${isMine ? actionsHtml : ''}
            <div class="max-w-[82%] sm:max-w-[68%] px-3 py-2 shadow-sm ${bubbleBg}">
              ${replyHtml}
              ${imageHtml}
              ${textHtml}
              <div class="flex items-center justify-end gap-1.5 mt-1 text-[10px] text-slate-500 dark:text-slate-400">
                ${msg.edited && !msg.deleted ? `<span>${t('edited')}</span>` : ''}
                <span>${formatTime(msg.createdAt)}</span>
                ${statusIcon}
              </div>
            </div>
            ${!isMine ? actionsHtml : ''}
          </div>`;
      });

      container.innerHTML = html;
      container.scrollTop = container.scrollHeight;

      // Bind actions
      container.querySelectorAll('[data-lightbox]').forEach(img => {
        img.addEventListener('click', () => {
          document.getElementById('lightboxImg').src = img.getAttribute('data-lightbox');
          document.getElementById('lightboxModal').classList.remove('hidden');
        });
      });
      container.querySelectorAll('[data-jump-id]').forEach(el => {
        el.addEventListener('click', () => {
          const target = document.getElementById('msg-' + el.getAttribute('data-jump-id'));
          if (target) {
            target.scrollIntoView({ behavior: 'smooth', block: 'center' });
            target.classList.add('msg-highlight');
            setTimeout(() => target.classList.remove('msg-highlight'), 1400);
          }
        });
      });
      container.querySelectorAll('[data-action]').forEach(btn => {
        btn.addEventListener('click', () => handleMessageAction(btn.getAttribute('data-action'), btn.getAttribute('data-msg-id')));
      });
    }

    async function handleMessageAction(action, msgId) {
      const msg = activeMessages.find(m => m.id === msgId);
      if (!msg) return;
      if (action === 'reply') {
        composerMode = { type: 'reply', msg };
        const name = msg.senderId === currentUser.uid ? currentUserProfile.displayName : activePeer.displayName;
        document.getElementById('contextBarTitle').textContent = `${t('replyingTo')} ${name}`;
        document.getElementById('contextBarText').textContent = msg.text || t('photoMessage');
        document.getElementById('composerContextBar').classList.remove('hidden');
        document.getElementById('messageInput').focus();
      } else if (action === 'edit') {
        composerMode = { type: 'edit', msg };
        document.getElementById('contextBarTitle').textContent = t('editingMessage');
        document.getElementById('contextBarText').textContent = msg.text;
        document.getElementById('messageInput').value = msg.text;
        document.getElementById('composerContextBar').classList.remove('hidden');
        document.getElementById('messageInput').focus();
      } else if (action === 'delete') {
        try {
          await updateDoc(doc(db, 'chats', activeChatId, 'messages', msgId), {
            deleted: true, text: '', imageURL: ''
          });
        } catch (err) { showToast(friendlyFirebaseError(err), 'error'); }
      }
    }

    function clearComposerContext() {
      composerMode = null;
      document.getElementById('composerContextBar').classList.add('hidden');
    }
    document.getElementById('cancelContextBtn').addEventListener('click', () => {
      if (composerMode?.type === 'edit') document.getElementById('messageInput').value = '';
      clearComposerContext();
    });

    async function sendTextMessage() {
      const input = document.getElementById('messageInput');
      const text = input.value.trim();
      if (!text || !activeChatId) return;

      input.value = '';
      input.style.height = 'auto';
      setTyping(false);

      try {
        if (composerMode?.type === 'edit') {
          await updateDoc(doc(db, 'chats', activeChatId, 'messages', composerMode.msg.id), {
            text, edited: true
          });
          clearComposerContext();
          return;
        }

        const peerUid = activeChatId.split('_').find(id => id !== currentUser.uid);
        const msgData = {
          senderId: currentUser.uid,
          text,
          imageURL: '',
          read: false,
          edited: false,
          deleted: false,
          createdAt: serverTimestamp()
        };
        if (composerMode?.type === 'reply') {
          msgData.replyTo = {
            id: composerMode.msg.id,
            senderName: composerMode.msg.senderId === currentUser.uid ? currentUserProfile.displayName : activePeer.displayName,
            text: composerMode.msg.text || t('photoMessage')
          };
          clearComposerContext();
        }
        await addDoc(collection(db, 'chats', activeChatId, 'messages'), msgData);
        await updateDoc(doc(db, 'chats', activeChatId), {
          lastMessage: text,
          lastMessageAt: serverTimestamp(),
          [`unreadCount.${peerUid}`]: increment(1)
        });
      } catch (err) {
        showToast(friendlyFirebaseError(err), 'error');
      }
    }

    document.getElementById('sendMessageBtn').addEventListener('click', sendTextMessage);
    document.getElementById('messageInput').addEventListener('keydown', (e) => {
      if (e.key === 'Enter' && !e.shiftKey) {
        e.preventDefault();
        sendTextMessage();
      }
    });

    // Typing indicator
    function setTyping(isTyping) {
      if (!activeChatId || !currentUser) return;
      updateDoc(doc(db, 'chats', activeChatId), { [`typing.${currentUser.uid}`]: isTyping }).catch(() => {});
    }
    document.getElementById('messageInput').addEventListener('input', (e) => {
      e.target.style.height = 'auto';
      e.target.style.height = Math.min(e.target.scrollHeight, 112) + 'px';
      setTyping(true);
      clearTimeout(typingTimeout);
      typingTimeout = setTimeout(() => setTyping(false), 1800);
    });

    // Image Upload & Send
    document.getElementById('imageFileInput').addEventListener('change', (e) => {
      const file = e.target.files?.[0];
      if (!file || !activeChatId) return;
      e.target.value = '';

      const progressWrap = document.getElementById('uploadProgressWrap');
      const progressBar = document.getElementById('uploadProgressBar');
      progressWrap.classList.remove('hidden');

      const storageRef = ref(storage, `chat_images/${activeChatId}/${Date.now()}_${file.name}`);
      const uploadTask = uploadBytesResumable(storageRef, file);

      uploadTask.on('state_changed',
        (snap) => {
          const pct = Math.round((snap.bytesTransferred / snap.totalBytes) * 100);
          progressBar.style.width = pct + '%';
        },
        (err) => {
          progressWrap.classList.add('hidden');
          progressBar.style.width = '0%';
          showToast(friendlyFirebaseError(err), 'error');
        },
        async () => {
          const url = await getDownloadURL(uploadTask.snapshot.ref);
          const peerUid = activeChatId.split('_').find(id => id !== currentUser.uid);
          await addDoc(collection(db, 'chats', activeChatId, 'messages'), {
            senderId: currentUser.uid,
            text: '',
            imageURL: url,
            read: false,
            edited: false,
            deleted: false,
            createdAt: serverTimestamp()
          });
          await updateDoc(doc(db, 'chats', activeChatId), {
            lastMessage: t('photoMessage'),
            lastMessageAt: serverTimestamp(),
            [`unreadCount.${peerUid}`]: increment(1)
          });
          progressWrap.classList.add('hidden');
          progressBar.style.width = '0%';
        }
      );
    });

    // Pin & Archive
    document.getElementById('pinChatBtn').addEventListener('click', async () => {
      if (!activeChatId) return;
      const chat = chatsData.find(c => c.id === activeChatId);
      const isPinned = (chat?.pinnedBy || []).includes(currentUser.uid);
      await updateDoc(doc(db, 'chats', activeChatId), {
        pinnedBy: isPinned ? arrayRemove(currentUser.uid) : arrayUnion(currentUser.uid)
      });
      showToast(isPinned ? t('chatUnpinned') : t('chatPinned'));
    });

    document.getElementById('archiveChatBtn').addEventListener('click', async () => {
      if (!activeChatId) return;
      const chat = chatsData.find(c => c.id === activeChatId);
      const isArchived = (chat?.archivedBy || []).includes(currentUser.uid);
      await updateDoc(doc(db, 'chats', activeChatId), {
        archivedBy: isArchived ? arrayRemove(currentUser.uid) : arrayUnion(currentUser.uid)
      });
      showToast(isArchived ? t('chatUnarchived') : t('chatArchived'));
    });

    // In-chat Search
    document.getElementById('toggleMsgSearchBtn').addEventListener('click', () => {
      document.getElementById('inChatSearchBar').classList.toggle('hidden');
      document.getElementById('inChatSearchInput').focus();
    });
    document.getElementById('closeInChatSearchBtn').addEventListener('click', () => {
      document.getElementById('inChatSearchInput').value = '';
      document.getElementById('inChatSearchBar').classList.add('hidden');
      renderMessages();
    });
    document.getElementById('inChatSearchInput').addEventListener('input', renderMessages);

    // =========================================================================
    // 9. EMOJI PICKER & MODALS & THEME/LANG TOGGLES
    // =========================================================================
    const emojis = ['😀','😁','😂','🤣','😊','😍','🥰','😘','😎','🤩','🤔','😢','😭','😡','👍','👎','🙏','👏','🎉','❤️','💚','🔥','✨','💯','👌','🤝','🌟','🚀','📷','🎵','✅','⭐'];
    const emojiGrid = document.getElementById('emojiGrid');
    emojiGrid.innerHTML = emojis.map(e => `<button type="button" class="p-1.5 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-700 transition">${e}</button>`).join('');
    emojiGrid.querySelectorAll('button').forEach(btn => {
      btn.addEventListener('click', () => {
        const input = document.getElementById('messageInput');
        input.value += btn.textContent;
        input.focus();
      });
    });
    document.getElementById('emojiBtn').addEventListener('click', () => {
      document.getElementById('emojiPicker').classList.toggle('hidden');
    });
    document.addEventListener('click', (e) => {
      if (!e.target.closest('#emojiPicker') && !e.target.closest('#emojiBtn')) {
        document.getElementById('emojiPicker').classList.add('hidden');
      }
    });

    document.getElementById('openSettingsBtn').addEventListener('click', () => {
      document.getElementById('settingsModal').classList.remove('hidden');
    });
    document.querySelectorAll('[data-close]').forEach(btn => {
      btn.addEventListener('click', () => {
        document.getElementById(btn.getAttribute('data-close')).classList.add('hidden');
      });
    });

    const toggleLang = () => applyLanguage(currentLang === 'ar' ? 'en' : 'ar');
    const toggleTheme = () => applyTheme(currentTheme === 'dark' ? 'light' : 'dark');
    document.getElementById('toggleLangBtn').addEventListener('click', toggleLang);
    document.getElementById('authLangBtn').addEventListener('click', toggleLang);
    document.getElementById('toggleThemeBtn').addEventListener('click', toggleTheme);
    document.getElementById('authThemeBtn').addEventListener('click', toggleTheme);

    // Boot preferences
    applyTheme(currentTheme);
    applyLanguage(currentLang);
  </script>
</body>
</html>
