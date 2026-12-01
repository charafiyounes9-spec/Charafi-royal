<!DOCTYPE html>
<html lang="ar" dir="rtl" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="theme-color" content="#08080a" />
  <title>CHARAFI ROYAL 👑</title>

  <!-- Load Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Load Google Fonts: Inter & Cairo for crisp Arabic + luxury Latin numerals/typography -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Cairo', 'Inter', 'system-ui', '-apple-system', 'sans-serif'],
            display: ['Cairo', 'Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            obsidian: '#08080a',
            charcoal: '#111115',
            surface: '#17171d',
            surfaceElevated: '#1f1f27',
            goldLight: '#f5dc9b',
            gold: '#d4af37',
            goldChampagne: '#e5c158',
            goldDark: '#99751b',
          },
          boxShadow: {
            goldGlow: '0 0 24px rgba(212, 175, 55, 0.16)',
            goldStrong: '0 0 32px rgba(229, 193, 88, 0.28)',
            luxuryCard: '0 14px 34px rgba(0, 0, 0, 0.55)',
          },
        },
      },
    };
  </script>

  <style>
    /* Safe-area spacing for iPhone notch, Dynamic Island & home indicator */
    :root {
      --sat: env(safe-area-inset-top, 0px);
      --sab: env(safe-area-inset-bottom, 0px);
      --sal: env(safe-area-inset-left, 0px);
      --sar: env(safe-area-inset-right, 0px);
    }

    * {
      -webkit-tap-highlight-color: transparent;
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      background-color: #08080a;
      color: #f8f5ec;
      font-family: 'Cairo', 'Inter', system-ui, -apple-system, sans-serif;
      overscroll-behavior-y: none;
      overflow-x: hidden;
    }

    /* Subtle luxury ambient backdrop */
    .royal-bg {
      background-color: #08080a;
      background-image:
        radial-gradient(circle at 50% -10%, rgba(212, 175, 55, 0.16), transparent 48%),
        radial-gradient(circle at 88% 22%, rgba(153, 117, 27, 0.08), transparent 40%),
        linear-gradient(180deg, #0b0b0e 0%, #08080a 65%, #050507 100%);
      min-height: 100dvh;
    }

    /* Metallic gold border & sheen */
    .gold-border {
      border: 1px solid rgba(212, 175, 55, 0.28);
    }

    .gold-border-bright {
      border: 1px solid rgba(245, 220, 155, 0.55);
    }

    .gold-gradient-text {
      background: linear-gradient(135deg, #fff0be 0%, #e5c158 38%, #d4af37 68%, #9e781c 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .gold-btn {
      background: linear-gradient(135deg, #ecd078 0%, #d4af37 52%, #a57e1e 100%);
      color: #09090b;
      box-shadow: 0 6px 20px rgba(212, 175, 55, 0.24);
      transition: transform 0.15s ease, box-shadow 0.2s ease, filter 0.2s ease;
    }

    .gold-btn:active {
      transform: scale(0.97);
      filter: brightness(1.06);
    }

    .glass-panel {
      background: rgba(20, 20, 26, 0.86);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
    }

    /* Hide scrollbar for horizontal quick pills while preserving scroll */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Custom subtle scrollbars for desktop preview */
    ::-webkit-scrollbar {
      width: 5px;
      height: 5px;
    }
    ::-webkit-scrollbar-track {
      background: #0d0d10;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(212, 175, 55, 0.35);
      border-radius: 9999px;
    }

    @keyframes pulseGold {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.55; transform: scale(1.15); }
    }

    .live-dot {
      animation: pulseGold 1.8s infinite ease-in-out;
    }
  </style>
</head>

<body class="royal-bg selection:bg-gold/30 selection:text-goldLight">
  <!-- Main Application Shell -->
  <div id="app" class="min-h-dvh flex flex-col max-w-2xl mx-auto relative">

    <!-- Top Executive Header with iOS Safe Area -->
    <header
      class="sticky top-0 z-30 glass-panel border-b border-gold/20 px-4 pb-3"
      style="padding-top: calc(var(--sat) + 12px);"
    >
      <div class="flex items-center justify-between gap-2">
        <!-- Brand Identity -->
        <div class="flex items-center gap-2.5 min-w-0">
          <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-goldLight/25 via-gold/15 to-goldDark/20 gold-border-bright flex items-center justify-center shadow-goldGlow shrink-0">
            <span class="text-xl leading-none" aria-hidden="true">👑</span>
          </div>
          <div class="min-w-0">
            <div class="flex items-center gap-1.5">
              <h1 class="text-base sm:text-lg font-extrabold tracking-wide gold-gradient-text truncate">
                CHARAFI ROYAL
              </h1>
              <span class="text-sm">👑</span>
            </div>
            <p id="header-subtitle" class="text-[11px] text-goldLight/70 truncate">
              جناح الإدارة التنفيذية الفاخر
            </p>
          </div>
        </div>

        <!-- Language Switcher + Quick Status -->
        <div class="flex items-center gap-1.5 shrink-0">
          <label for="lang-select" class="sr-only">Language</label>
          <select
            id="lang-select"
            aria-label="Language Selector"
            class="bg-surfaceElevated text-goldLight text-xs font-bold rounded-xl px-2.5 py-2 gold-border focus:outline-none focus:border-goldLight cursor-pointer"
          >
            <option value="ar">العربية (AR)</option>
            <option value="en">English (EN)</option>
            <option value="fr">Français (FR)</option>
            <option value="es">Español (ES)</option>
          </select>
        </div>
      </div>

      <!-- Horizontal Quick Module Selector Strip (for effortless 1-thumb iPhone switching across all 6 suites) -->
      <nav
        aria-label="Primary Modules"
        class="flex items-center gap-2 mt-3 overflow-x-auto no-scrollbar pb-0.5"
        id="quick-tabs"
      >
        <button data-tab="hours" class="nav-pill shrink-0 flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold transition-all cursor-pointer">
          <span>⏱️</span>
          <span data-i18n="tab_hours">ساعات العمل</span>
        </button>
        <button data-tab="expenses" class="nav-pill shrink-0 flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold transition-all cursor-pointer">
          <span>💸</span>
          <span data-i18n="tab_expenses">المصاريف</span>
        </button>
        <button data-tab="income" class="nav-pill shrink-0 flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold transition-all cursor-pointer">
          <span>💎</span>
          <span data-i18n="tab_income">المداخيل</span>
        </button>
        <button data-tab="notes" class="nav-pill shrink-0 flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold transition-all cursor-pointer">
          <span>📝</span>
          <span data-i18n="tab_notes">الملاحظات</span>
        </button>
        <button data-tab="translate" class="nav-pill shrink-0 flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold transition-all cursor-pointer">
          <span>🌐</span>
          <span data-i18n="tab_translate">الترجمة</span>
        </button>
        <button data-tab="backup" class="nav-pill shrink-0 flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold transition-all cursor-pointer">
          <span>🛡️</span>
          <span data-i18n="tab_backup">النسخ الاحتياطي</span>
        </button>
      </nav>
    </header>

    <!-- Non-intrusive Toast / Message Banner (replaces alert/confirm) -->
    <div id="toast-container" class="fixed top-24 left-1/2 -translate-x-1/2 z-50 w-[92%] max-w-md pointer-events-none flex flex-col gap-2"></div>

    <!-- Main Dynamic Content Area -->
    <main
      id="main-content"
      class="flex-1 px-4 pt-4 space-y-4"
      style="padding-bottom: calc(var(--sab) + 92px);"
    >
      <!-- ========================================================= -->
      <!-- 1. WORKING HOURS SUITE (ساعات العمل)                        -->
      <!-- ========================================================= -->
      <section id="view-hours" class="tab-view space-y-4">
        <!-- Active Shift & Clock Control Card -->
        <div class="rounded-3xl bg-gradient-to-b from-surfaceElevated to-charcoal gold-border-bright p-5 shadow-luxuryCard relative overflow-hidden">
          <div class="flex items-center justify-between gap-2 mb-3">
            <div class="flex items-center gap-2">
              <span id="shift-status-dot" class="w-2.5 h-2.5 rounded-full bg-zinc-500"></span>
              <span id="shift-status-label" class="text-xs font-bold uppercase tracking-wider text-zinc-400" data-i18n="shift_off">
                خارج الوردية
              </span>
            </div>
            <span id="live-clock-display" class="text-xs font-semibold text-goldLight/90 tabular-nums">--:--:--</span>
          </div>

          <!-- Live Shift Timer -->
          <div class="text-center py-3">
            <p class="text-xs text-zinc-400 mb-1" data-i18n="current_shift_duration">مدة الوردية الحالية</p>
            <div id="active-shift-timer" class="text-4xl sm:text-5xl font-extrabold tracking-wider gold-gradient-text tabular-nums">
              00:00:00
            </div>
          </div>

          <!-- Optional Shift Note Input -->
          <div class="mt-3 mb-4">
            <input
              id="shift-note-input"
              type="text"
              class="w-full rounded-2xl bg-obsidian/90 border border-gold/25 px-4 py-3 text-sm text-white placeholder-zinc-500 focus:outline-none focus:border-goldLight"
              data-i18n-placeholder="shift_note_placeholder"
              placeholder="ملاحظة الوردية (اختياري)..."
            />
          </div>

          <!-- Primary Clock In / Clock Out Touch Button -->
          <button
            id="toggle-shift-btn"
            type="button"
            class="w-full py-4 px-5 rounded-2xl font-extrabold text-sm sm:text-base flex items-center justify-center gap-2.5 gold-btn cursor-pointer"
          >
            <span id="toggle-shift-icon" class="text-lg">▶️</span>
            <span id="toggle-shift-text" data-i18n="clock_in">تسجيل الدخول (Clock In)</span>
          </button>
        </div>

        <!-- Daily & Weekly Metrics -->
        <div class="grid grid-cols-2 gap-3">
          <div class="rounded-2xl bg-surface gold-border p-4 shadow-luxuryCard">
            <p class="text-[11px] text-zinc-400 font-semibold" data-i18n="today_hours">ساعات اليوم</p>
            <p id="stat-today-hours" class="text-2xl font-extrabold text-goldLight mt-1 tabular-nums">0.0h</p>
          </div>
          <div class="rounded-2xl bg-surface gold-border p-4 shadow-luxuryCard">
            <p class="text-[11px] text-zinc-400 font-semibold" data-i18n="week_7d_hours">آخر 7 أيام</p>
            <p id="stat-week-hours" class="text-2xl font-extrabold text-gold mt-1 tabular-nums">0.0h</p>
          </div>
        </div>

        <!-- Manual Shift Entry Collapsible / Form -->
        <div class="rounded-2xl bg-surface gold-border p-4 shadow-luxuryCard space-y-3">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-bold text-goldLight flex items-center gap-1.5">
              <span>➕</span>
              <span data-i18n="add_manual_shift">إضافة وردية يدوية</span>
            </h2>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
            <div>
              <label class="block text-[11px] text-zinc-400 mb-1" data-i18n="date_label">التاريخ</label>
              <input id="manual-shift-date" type="date" class="w-full rounded-xl bg-obsidian border border-gold/25 px-3 py-2.5 text-xs text-white focus:outline-none focus:border-goldLight" />
            </div>
            <div>
              <label class="block text-[11px] text-zinc-400 mb-1" data-i18n="hours_count_label">عدد الساعات</label>
              <input id="manual-shift-hours" type="number" step="0.25" min="0.25" max="24" placeholder="8" class="w-full rounded-xl bg-obsidian border border-gold/25 px-3 py-2.5 text-xs text-white focus:outline-none focus:border-goldLight" />
            </div>
            <div>
              <label class="block text-[11px] text-zinc-400 mb-1" data-i18n="description_label">الوصف</label>
              <input id="manual-shift-desc" type="text" placeholder="مهمة تنفيذية" class="w-full rounded-xl bg-obsidian border border-gold/25 px-3 py-2.5 text-xs text-white focus:outline-none focus:border-goldLight" />
            </div>
          </div>
          <button
            id="add-manual-shift-btn"
            type="button"
            class="w-full py-3 rounded-xl bg-surfaceElevated hover:bg-gold/15 text-goldLight border border-gold/40 text-xs font-bold transition cursor-pointer"
            data-i18n="save_shift_btn"
          >
            حفظ الوردية
          </button>
        </div>

        <!-- Shift Log List -->
        <div class="rounded-2xl bg-surface gold-border p-4 shadow-luxuryCard space-y-3">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-bold text-goldLight" data-i18n="shift_history">سجل الورديات</h2>
            <span id="shift-count-badge" class="text-[11px] px-2.5 py-0.5 rounded-full bg-gold/15 text-goldLight font-bold">0</span>
          </div>
          <div id="shifts-list" class="space-y-2.5"></div>
        </div>
      </section>

      <!-- ========================================================= -->
      <!-- 2. EXPENSES SUITE (المصاريف)                                -->
      <!-- ========================================================= -->
      <section id="view-expenses" class="tab-view hidden space-y-4">
        <!-- Total Expenses Summary Banner -->
        <div class="rounded-3xl bg-gradient-to-br from-surfaceElevated via-surface to-obsidian gold-border-bright p-5 shadow-luxuryCard">
          <div class="flex items-center justify-between">
            <span class="text-xs font-semibold text-zinc-400" data-i18n="total_expenses">إجمالي المصاريف</span>
            <span class="text-xs px-2.5 py-1 rounded-full bg-rose-500/15 text-rose-300 border border-rose-500/30 font-bold">💸 OUTFLOW</span>
          </div>
          <div id="total-expenses-display" class="text-3xl sm:text-4xl font-extrabold text-rose-300 mt-2 tabular-nums">
            0.00
          </div>
          <p id="expenses-count-caption" class="text-[11px] text-zinc-400 mt-1">0 عملية مسجلة</p>
        </div>

        <!-- Add Expense Form -->
        <form id="expense-form" class="rounded-2xl bg-surface gold-border p-4 shadow-luxuryCard space-y-3">
          <h2 class="text-sm font-bold text-goldLight flex items-center gap-1.5">
            <span>💳</span>
            <span data-i18n="add_expense">إضافة مصروف جديد</span>
          </h2>

          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label class="block text-[11px] text-zinc-400 mb-1" data-i18n="amount_label">المبلغ</label>
              <input
                id="expense-amount"
                type="number"
                step="0.01"
                min="0.01"
                required
                placeholder="0.00"
                class="w-full rounded-xl bg-obsidian border border-gold/25 px-3.5 py-3 text-sm text-white focus:outline-none focus:border-goldLight"
              />
            </div>
            <div>
              <label class="block text-[11px] text-zinc-400 mb-1" data-i18n="category_label">الفئة</label>
              <select
                id="expense-category"
                class="w-full rounded-xl bg-obsidian border border-gold/25 px-3 py-3 text-sm text-white focus:outline-none focus:border-goldLight"
              >
                <option value="vip_dining" data-i18n="cat_dining">ضيافة ومطاعم</option>
                <option value="travel" data-i18n="cat_travel">سفر وتنقل</option>
                <option value="luxury_goods" data-i18n="cat_luxury">مقتنيات فاخرة</option>
                <option value="operations" data-i18n="cat_ops">تشغيل وأعمال</option>
                <option value="other" data-i18n="cat_other">أخرى</option>
              </select>
            </div>
          </div>

          <div>
            <label class="block text-[11px] text-zinc-400 mb-1" data-i18n="note_label">ملاحظة / تفاصيل</label>
            <input
              id="expense-note"
              type="text"
              data-i18n-placeholder="expense_note_ph"
              placeholder="مثال: حجز فندقي أو وقود..."
              class="w-full rounded-xl bg-obsidian border border-gold/25 px-3.5 py-3 text-sm text-white placeholder-zinc-500 focus:outline-none focus:border-goldLight"
            />
          </div>

          <button type="submit" class="w-full py-3.5 rounded-2xl font-extrabold text-sm gold-btn cursor-pointer" data-i18n="save_expense_btn">
            تسجيل المصروف
          </button>
        </form>

        <!-- Category Breakdown Pills -->
        <div id="expense-category-breakdown" class="grid grid-cols-2 sm:grid-cols-3 gap-2"></div>

        <!-- Expenses List -->
        <div class="rounded-2xl bg-surface gold-border p-4 shadow-luxuryCard space-y-2.5">
          <h3 class="text-sm font-bold text-goldLight" data-i18n="recent_expenses">سجل المصاريف</h3>
          <div id="expenses-list" class="space-y-2.5"></div>
        </div>
      </section>

      <!-- ========================================================= -->
      <!-- 3. INCOME SUITE (المداخيل)                                  -->
      <!-- ========================================================= -->
      <section id="view-income" class="tab-view hidden space-y-4">
        <!-- Income & Net Profit Summary -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div class="rounded-3xl bg-gradient-to-br from-surfaceElevated to-obsidian gold-border-bright p-5 shadow-luxuryCard">
            <span class="text-xs font-semibold text-zinc-400" data-i18n="total_income">إجمالي المداخيل</span>
            <div id="total-income-display" class="text-3xl font-extrabold text-emerald-300 mt-1.5 tabular-nums">
              0.00
            </div>
          </div>
          <div class="rounded-3xl bg-gradient-to-br from-gold/20 via-surface to-obsidian gold-border-bright p-5 shadow-luxuryCard">
            <span class="text-xs font-semibold text-goldLight/80" data-i18n="net_profit">صافي الربح (المداخيل - المصاريف)</span>
            <div id="net-profit-display" class="text-3xl font-extrabold gold-gradient-text mt-1.5 tabular-nums">
              0.00
            </div>
          </div>
        </div>

        <!-- Add Income Form -->
        <form id="income-form" class="rounded-2xl bg-surface gold-border p-4 shadow-luxuryCard space-y-3">
          <h2 class="text-sm font-bold text-goldLight flex items-center gap-1.5">
            <span>👑</span>
            <span data-i18n="add_income">إضافة مدخول جديد</span>
          </h2>

          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label class="block text-[11px] text-zinc-400 mb-1" data-i18n="amount_label">المبلغ</label>
              <input
                id="income-amount"
                type="number"
                step="0.01"
                min="0.01"
                required
                placeholder="0.00"
                class="w-full rounded-xl bg-obsidian border border-gold/25 px-3.5 py-3 text-sm text-white focus:outline-none focus:border-goldLight"
              />
            </div>
            <div>
              <label class="block text-[11px] text-zinc-400 mb-1" data-i18n="source_label">المصدر / الفئة</label>
              <select
                id="income-category"
                class="w-full rounded-xl bg-obsidian border border-gold/25 px-3 py-3 text-sm text-white focus:outline-none focus:border-goldLight"
              >
                <option value="executive_fee" data-i18n="inc_executive">أتعاب تنفيذية</option>
                <option value="investments" data-i18n="inc_investments">عوائد واستثمارات</option>
                <option value="consulting" data-i18n="inc_consulting">استشارات وعقود</option>
                <option value="bonus" data-i18n="inc_bonus">مكافآت خاصة</option>
                <option value="other" data-i18n="cat_other">أخرى</option>
              </select>
            </div>
          </div>

          <div>
            <label class="block text-[11px] text-zinc-400 mb-1" data-i18n="note_label">ملاحظة / تفاصيل</label>
            <input
              id="income-note"
              type="text"
              data-i18n-placeholder="income_note_ph"
              placeholder="مثال: صفقة استشارية أو عائد شهري..."
              class="w-full rounded-xl bg-obsidian border border-gold/25 px-3.5 py-3 text-sm text-white placeholder-zinc-500 focus:outline-none focus:border-goldLight"
            />
          </div>

          <button type="submit" class="w-full py-3.5 rounded-2xl font-extrabold text-sm gold-btn cursor-pointer" data-i18n="save_income_btn">
            تسجيل المدخول
          </button>
        </form>

        <!-- Income List -->
        <div class="rounded-2xl bg-surface gold-border p-4 shadow-luxuryCard space-y-2.5">
          <h3 class="text-sm font-bold text-goldLight" data-i18n="recent_income">سجل المداخيل</h3>
          <div id="income-list" class="space-y-2.5"></div>
        </div>
      </section>

      <!-- ========================================================= -->
      <!-- 4. NOTES SUITE (الملاحظات)                                  -->
      <!-- ========================================================= -->
      <section id="view-notes" class="tab-view hidden space-y-4">
        <!-- Note Composer Card -->
        <form id="note-form" class="rounded-3xl bg-gradient-to-b from-surfaceElevated to-surface gold-border-bright p-4 shadow-luxuryCard space-y-3">
          <div class="flex items-center justify-between">
            <h2 id="note-form-title" class="text-sm font-bold text-goldLight flex items-center gap-1.5">
              <span>✍️</span>
              <span data-i18n="new_note">ملاحظة تنفيذية جديدة</span>
            </h2>
            <button
              id="cancel-edit-note-btn"
              type="button"
              class="hidden text-xs text-zinc-400 hover:text-goldLight underline cursor-pointer"
              data-i18n="cancel_edit"
            >
              إلغاء التعديل
            </button>
          </div>

          <input
            id="note-title"
            type="text"
            data-i18n-placeholder="note_title_ph"
            placeholder="عنوان الملاحظة..."
            class="w-full rounded-xl bg-obsidian border border-gold/25 px-3.5 py-2.5 text-sm font-bold text-white placeholder-zinc-500 focus:outline-none focus:border-goldLight"
          />

          <textarea
            id="note-body"
            rows="3"
            required
            data-i18n-placeholder="note_body_ph"
            placeholder="اكتب ملاحظتك أو قراراتك هنا..."
            class="w-full rounded-xl bg-obsidian border border-gold/25 px-3.5 py-2.5 text-sm text-white placeholder-zinc-500 focus:outline-none focus:border-goldLight resize-none"
          ></textarea>

          <div class="flex items-center justify-between gap-2">
            <label class="inline-flex items-center gap-2 text-xs text-goldLight/90 cursor-pointer select-none">
              <input id="note-pinned" type="checkbox" class="w-4 h-4 accent-amber-400 rounded" />
              <span data-i18n="pin_note">تثبيت في المقدمة 📌</span>
            </label>

            <button type="submit" class="px-5 py-2.5 rounded-xl font-extrabold text-xs gold-btn cursor-pointer" data-i18n="save_note_btn">
              حفظ الملاحظة
            </button>
          </div>
        </form>

        <!-- Search Notes Input -->
        <div class="relative">
          <input
            id="notes-search"
            type="search"
            data-i18n-placeholder="search_notes_ph"
            placeholder="🔍 بحث في الملاحظات..."
            class="w-full rounded-2xl bg-surface gold-border px-4 py-3 text-sm text-white placeholder-zinc-500 focus:outline-none focus:border-goldLight"
          />
        </div>

        <!-- Notes List -->
        <div id="notes-list" class="space-y-3"></div>
      </section>

      <!-- ========================================================= -->
      <!-- 5. TRANSLATION SUITE (الترجمة)                              -->
      <!-- ========================================================= -->
      <section id="view-translate" class="tab-view hidden space-y-4">
        <div class="rounded-3xl bg-gradient-to-b from-surfaceElevated to-surface gold-border-bright p-4 shadow-luxuryCard space-y-3.5">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-bold text-goldLight flex items-center gap-1.5">
              <span>🌐</span>
              <span data-i18n="translator_title">المترجم الفوري الملكي</span>
            </h2>
            <span class="text-[11px] text-gold/80 font-semibold">AR • EN • FR • ES</span>
          </div>

          <!-- Source & Target Language Controls -->
          <div class="grid grid-cols-[1fr_auto_1fr] items-center gap-2">
            <div>
              <label class="block text-[10px] text-zinc-400 mb-1" data-i18n="from_lang">من لغة</label>
              <select id="tr-from" class="w-full rounded-xl bg-obsidian border border-gold/30 px-2.5 py-2.5 text-xs font-bold text-white focus:outline-none focus:border-goldLight">
                <option value="ar">العربية (AR)</option>
                <option value="en">English (EN)</option>
                <option value="fr">Français (FR)</option>
                <option value="es">Español (ES)</option>
              </select>
            </div>

            <button
              id="tr-swap-btn"
              type="button"
              aria-label="Swap languages"
              class="mt-4 w-10 h-10 rounded-xl bg-surfaceElevated gold-border flex items-center justify-center text-goldLight hover:bg-gold/15 active:scale-95 transition cursor-pointer"
            >
              ⇄
            </button>

            <div>
              <label class="block text-[10px] text-zinc-400 mb-1" data-i18n="to_lang">إلى لغة</label>
              <select id="tr-to" class="w-full rounded-xl bg-obsidian border border-gold/30 px-2.5 py-2.5 text-xs font-bold text-white focus:outline-none focus:border-goldLight">
                <option value="en">English (EN)</option>
                <option value="ar">العربية (AR)</option>
                <option value="fr">Français (FR)</option>
                <option value="es">Español (ES)</option>
              </select>
            </div>
          </div>

          <!-- Source Text Area -->
          <div>
            <textarea
              id="tr-input"
              rows="3"
              data-i18n-placeholder="tr_input_ph"
              placeholder="اكتب أو اختر عبارة جاهزة للترجمة..."
              class="w-full rounded-2xl bg-obsidian border border-gold/25 p-3.5 text-sm text-white placeholder-zinc-500 focus:outline-none focus:border-goldLight resize-none"
            ></textarea>
          </div>

          <!-- Translate & Clear Actions -->
          <div class="flex items-center gap-2">
            <button id="tr-run-btn" type="button" class="flex-1 py-3 px-4 rounded-xl font-extrabold text-xs sm:text-sm gold-btn cursor-pointer" data-i18n="translate_now_btn">
              ترجمة فورية
            </button>
            <button id="tr-clear-btn" type="button" class="py-3 px-4 rounded-xl bg-surfaceElevated text-zinc-300 border border-gold/20 text-xs font-bold hover:text-white cursor-pointer" data-i18n="clear_btn">
              مسح
            </button>
          </div>

          <!-- Translated Output Box -->
          <div class="rounded-2xl bg-obsidian/95 border border-gold/40 p-4 space-y-2 shadow-inner">
            <div class="flex items-center justify-between">
              <span class="text-[11px] font-bold text-goldLight/80" data-i18n="translated_result">النتيجة المترجمة</span>
              <button
                id="tr-copy-btn"
                type="button"
                class="inline-flex items-center gap-1 px-3 py-1 rounded-lg bg-gold/15 hover:bg-gold/25 text-goldLight text-[11px] font-bold border border-gold/30 transition cursor-pointer"
              >
                <span>📋</span>
                <span data-i18n="copy_btn">نسخ</span>
              </button>
            </div>
            <div id="tr-output" class="min-h-[56px] text-sm sm:text-base font-semibold text-goldLight leading-relaxed select-all">
              —
            </div>
          </div>
        </div>

        <!-- Executive Quick Phrases -->
        <div class="rounded-2xl bg-surface gold-border p-4 shadow-luxuryCard space-y-2.5">
          <h3 class="text-xs font-bold text-goldLight" data-i18n="quick_phrases">عبارات تنفيذية سريعة</h3>
          <div id="quick-phrases-list" class="flex flex-wrap gap-2"></div>
        </div>
      </section>

      <!-- ========================================================= -->
      <!-- 6. BACKUP & RESTORE SUITE (النسخ الاحتياطي)               -->
      <!-- ========================================================= -->
      <section id="view-backup" class="tab-view hidden space-y-4">
        <!-- Vault Status Card -->
        <div class="rounded-3xl bg-gradient-to-br from-surfaceElevated via-surface to-obsidian gold-border-bright p-5 shadow-luxuryCard space-y-3">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-bold text-goldLight flex items-center gap-1.5">
              <span>🛡️</span>
              <span data-i18n="backup_vault_title">خزنة النسخ الاحتياطي والاستعادة</span>
            </h2>
            <span class="text-[10px] px-2.5 py-1 rounded-full bg-gold/15 text-goldLight border border-gold/30 font-bold" data-i18n="auto_saved_badge">
              حفظ تلقائي نشط
            </span>
          </div>
          <p class="text-xs text-zinc-400 leading-relaxed" data-i18n="backup_desc">
            جميع بياناتك (ساعات العمل، المصاريف، المداخيل، الملاحظات، وإعداداتك) محفوظة محلياً على جهازك. يمكنك تصدير نسخة احتياطية JSON أو استعادتها في أي وقت.
          </p>

          <!-- Data Counts Summary -->
          <div id="backup-stats-grid" class="grid grid-cols-4 gap-2 pt-1 text-center"></div>
        </div>

        <!-- Export & Copy JSON Actions -->
        <div class="rounded-2xl bg-surface gold-border p-4 shadow-luxuryCard space-y-3">
          <h3 class="text-xs font-bold text-goldLight" data-i18n="export_section">تصدير النسخة الاحتياطية</h3>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <button id="export-json-btn" type="button" class="py-3.5 px-4 rounded-xl font-extrabold text-xs sm:text-sm gold-btn flex items-center justify-center gap-2 cursor-pointer">
              <span>⬇️</span>
              <span data-i18n="download_json_btn">تحميل ملف JSON</span>
            </button>
            <button id="copy-json-btn" type="button" class="py-3.5 px-4 rounded-xl bg-surfaceElevated hover:bg-gold/15 text-goldLight border border-gold/40 font-bold text-xs sm:text-sm flex items-center justify-center gap-2 transition cursor-pointer">
              <span>📋</span>
              <span data-i18n="copy_json_btn">نسخ نص JSON</span>
            </button>
          </div>
        </div>

        <!-- Import / Restore JSON -->
        <div class="rounded-2xl bg-surface gold-border p-4 shadow-luxuryCard space-y-3">
          <h3 class="text-xs font-bold text-goldLight" data-i18n="import_section">استعادة نسخة احتياطية</h3>

          <label class="flex items-center justify-center gap-2 w-full py-3 px-4 rounded-xl bg-obsidian border border-dashed border-gold/45 text-xs font-bold text-goldLight hover:bg-gold/10 cursor-pointer transition">
            <span>📂</span>
            <span data-i18n="choose_json_file">اختيار ملف نسخة احتياطية (.json)</span>
            <input id="import-json-file" type="file" accept=".json,application/json" class="hidden" />
          </label>

          <textarea
            id="import-json-textarea"
            rows="4"
            data-i18n-placeholder="paste_json_ph"
            placeholder="أو الصق محتوى JSON هنا لاستعادة البيانات..."
            class="w-full rounded-xl bg-obsidian border border-gold/25 p-3 text-xs font-mono text-zinc-200 placeholder-zinc-500 focus:outline-none focus:border-goldLight"
          ></textarea>

          <div class="flex items-center gap-2">
            <button id="restore-json-btn" type="button" class="flex-1 py-3 rounded-xl font-extrabold text-xs sm:text-sm gold-btn cursor-pointer" data-i18n="restore_now_btn">
              استعادة البيانات الآن
            </button>
            <button id="reset-demo-btn" type="button" class="py-3 px-3.5 rounded-xl bg-rose-950/50 text-rose-300 border border-rose-500/30 text-xs font-bold hover:bg-rose-900/50 transition cursor-pointer" data-i18n="clear_all_btn">
              تصفير
            </button>
          </div>
        </div>
      </section>
    </main>

    <!-- iPhone-Style Bottom Dock Navigation with Safe Area -->
    <footer
      class="fixed bottom-0 inset-x-0 z-30 glass-panel border-t border-gold/25 px-2"
      style="padding-bottom: calc(var(--sab) + 6px); padding-top: 6px;"
    >
      <div class="max-w-2xl mx-auto grid grid-cols-6 gap-1">
        <button data-tab="hours" class="dock-btn flex flex-col items-center justify-center py-1.5 px-1 rounded-xl transition cursor-pointer">
          <span class="text-base leading-none">⏱️</span>
          <span class="text-[10px] font-bold mt-1 truncate w-full text-center" data-i18n="dock_hours">ساعات</span>
        </button>
        <button data-tab="expenses" class="dock-btn flex flex-col items-center justify-center py-1.5 px-1 rounded-xl transition cursor-pointer">
          <span class="text-base leading-none">💸</span>
          <span class="text-[10px] font-bold mt-1 truncate w-full text-center" data-i18n="dock_expenses">مصاريف</span>
        </button>
        <button data-tab="income" class="dock-btn flex flex-col items-center justify-center py-1.5 px-1 rounded-xl transition cursor-pointer">
          <span class="text-base leading-none">💎</span>
          <span class="text-[10px] font-bold mt-1 truncate w-full text-center" data-i18n="dock_income">مداخيل</span>
        </button>
        <button data-tab="notes" class="dock-btn flex flex-col items-center justify-center py-1.5 px-1 rounded-xl transition cursor-pointer">
          <span class="text-base leading-none">📝</span>
          <span class="text-[10px] font-bold mt-1 truncate w-full text-center" data-i18n="dock_notes">ملاحظات</span>
        </button>
        <button data-tab="translate" class="dock-btn flex flex-col items-center justify-center py-1.5 px-1 rounded-xl transition cursor-pointer">
          <span class="text-base leading-none">🌐</span>
          <span class="text-[10px] font-bold mt-1 truncate w-full text-center" data-i18n="dock_translate">ترجمة</span>
        </button>
        <button data-tab="backup" class="dock-btn flex flex-col items-center justify-center py-1.5 px-1 rounded-xl transition cursor-pointer">
          <span class="text-base leading-none">🛡️</span>
          <span class="text-[10px] font-bold mt-1 truncate w-full text-center" data-i18n="dock_backup">نسخ</span>
        </button>
      </div>
    </footer>
  </div>

  <!-- ===================================================================== -->
  <!-- APPLICATION LOGIC, TRANSLATIONS, TRANSLATOR & LOCALSTORAGE PERSISTENCE -->
  <!-- ===================================================================== -->
  <script>
    (function () {
      'use strict';

      const STORAGE_KEY = 'CHARAFI_ROYAL_STATE_V1';

      // Default initial state with helpful royal sample entries so the UI feels alive immediately
      function createDefaultState() {
        const now = Date.now();
        const oneHour = 3600 * 1000;
        return {
          lang: 'ar',
          activeTab: 'hours',
          activeShift: null, // { startTime: number, note: string }
          shifts: [
            {
              id: 'sh-' + (now - 86400000 * 1),
              date: new Date(now - 86400000 * 1).toISOString().slice(0, 10),
              hours: 6.5,
              note: 'متابعة المشاريع الملكية والاجتماعات',
              createdAt: now - 86400000 * 1,
            },
            {
              id: 'sh-' + (now - 86400000 * 2),
              date: new Date(now - 86400000 * 2).toISOString().slice(0, 10),
              hours: 5.0,
              note: 'مراجعة التقارير والميزانية',
              createdAt: now - 86400000 * 2,
            },
          ],
          expenses: [
            {
              id: 'ex-' + (now - oneHour * 6),
              amount: 420,
              category: 'vip_dining',
              note: 'ضيافة عمل فاخرة',
              createdAt: now - oneHour * 6,
            },
            {
              id: 'ex-' + (now - oneHour * 28),
              amount: 280,
              category: 'travel',
              note: 'تنقلات ومواصلات',
              createdAt: now - oneHour * 28,
            },
          ],
          income: [
            {
              id: 'in-' + (now - oneHour * 10),
              amount: 3500,
              category: 'executive_fee',
              note: 'عقد إداري شهري',
              createdAt: now - oneHour * 10,
            },
            {
              id: 'in-' + (now - oneHour * 40),
              amount: 1450,
              category: 'consulting',
              note: 'استشارة خاصة',
              createdAt: now - oneHour * 40,
            },
          ],
          notes: [
            {
              id: 'nt-' + (now - oneHour * 5),
              title: 'أولويات الأسبوع الملكي',
              body: 'مراجعة المصاريف الأسبوعية، تأكيد مواعيد الاجتماعات، وتصدير نسخة احتياطية يوم الجمعة.',
              pinned: true,
              updatedAt: now - oneHour * 5,
            },
          ],
          translator: {
            from: 'ar',
            to: 'en',
            input: 'مرحباً بكم في CHARAFI ROYAL، تجربة الإدارة الفاخرة.',
          },
        };
      }

      // Comprehensive UI Dictionary (Arabic RTL, English LTR, French LTR, Spanish LTR)
      const I18N = {
        ar: {
          dir: 'rtl',
          header_subtitle: 'جناح الإدارة التنفيذية الفاخر',
          tab_hours: 'ساعات العمل',
          tab_expenses: 'المصاريف',
          tab_income: 'المداخيل',
          tab_notes: 'الملاحظات',
          tab_translate: 'الترجمة',
          tab_backup: 'النسخ الاحتياطي',
          dock_hours: 'ساعات',
          dock_expenses: 'مصاريف',
          dock_income: 'مداخيل',
          dock_notes: 'ملاحظات',
          dock_translate: 'ترجمة',
          dock_backup: 'نسخ',
          shift_off: 'خارج الوردية',
          shift_on: 'الوردية نشطة الآن',
          current_shift_duration: 'مدة الوردية الحالية',
          shift_note_placeholder: 'ملاحظة الوردية (اختياري)...',
          clock_in: 'تسجيل الدخول (Clock In)',
          clock_out: 'إنهاء الوردية وحفظها (Clock Out)',
          today_hours: 'ساعات اليوم',
          week_7d_hours: 'آخر 7 أيام',
          add_manual_shift: 'إضافة وردية يدوية',
          date_label: 'التاريخ',
          hours_count_label: 'عدد الساعات',
          description_label: 'الوصف',
          save_shift_btn: 'حفظ الوردية',
          shift_history: 'سجل الورديات',
          no_shifts: 'لا توجد ورديات مسجلة بعد.',
          total_expenses: 'إجمالي المصاريف',
          add_expense: 'إضافة مصروف جديد',
          amount_label: 'المبلغ',
          category_label: 'الفئة',
          source_label: 'المصدر / الفئة',
          note_label: 'ملاحظة / تفاصيل',
          expense_note_ph: 'مثال: ضيافة، سفر، تشغيل...',
          save_expense_btn: 'تسجيل المصروف',
          recent_expenses: 'سجل المصاريف',
          no_expenses: 'لا توجد مصاريف مسجلة.',
          total_income: 'إجمالي المداخيل',
          net_profit: 'صافي الربح (المداخيل - المصاريف)',
          add_income: 'إضافة مدخول جديد',
          income_note_ph: 'مثال: أتعاب، استثمار، عقد...',
          save_income_btn: 'تسجيل المدخول',
          recent_income: 'سجل المداخيل',
          no_income: 'لا توجد مداخيل مسجلة.',
          new_note: 'ملاحظة تنفيذية جديدة',
          edit_note: 'تعديل الملاحظة',
          cancel_edit: 'إلغاء التعديل',
          note_title_ph: 'عنوان الملاحظة...',
          note_body_ph: 'اكتب ملاحظتك أو قراراتك هنا...',
          pin_note: 'تثبيت في المقدمة 📌',
          save_note_btn: 'حفظ الملاحظة',
          update_note_btn: 'تحديث الملاحظة',
          search_notes_ph: '🔍 بحث في الملاحظات...',
          no_notes: 'لا توجد ملاحظات مطابقة.',
          translator_title: 'المترجم الفوري الملكي',
          from_lang: 'من لغة',
          to_lang: 'إلى لغة',
          tr_input_ph: 'اكتب أو اختر عبارة جاهزة للترجمة...',
          translate_now_btn: 'ترجمة فورية',
          clear_btn: 'مسح',
          translated_result: 'النتيجة المترجمة',
          copy_btn: 'نسخ',
          quick_phrases: 'عبارات تنفيذية سريعة',
          backup_vault_title: 'خزنة النسخ الاحتياطي والاستعادة',
          auto_saved_badge: 'حفظ تلقائي نشط',
          backup_desc: 'جميع بياناتك محفوظة تلقائياً في متصفحك. يمكنك تصدير نسخة JSON أو استعادتها في أي وقت.',
          export_section: 'تصدير النسخة الاحتياطية',
          download_json_btn: 'تحميل ملف JSON',
          copy_json_btn: 'نسخ نص JSON',
          import_section: 'استعادة نسخة احتياطية',
          choose_json_file: 'اختيار ملف نسخة احتياطية (.json)',
          paste_json_ph: 'أو الصق محتوى JSON هنا لاستعادة البيانات...',
          restore_now_btn: 'استعادة البيانات الآن',
          clear_all_btn: 'تصفير',
          cat_dining: 'ضيافة ومطاعم',
          cat_travel: 'سفر وتنقل',
          cat_luxury: 'مقتنيات فاخرة',
          cat_ops: 'تشغيل وأعمال',
          cat_other: 'أخرى',
          inc_executive: 'أتعاب تنفيذية',
          inc_investments: 'عوائد واستثمارات',
          inc_consulting: 'استشارات وعقود',
          inc_bonus: 'مكافآت خاصة',
          toast_shift_started: 'تم بدء الوردية بنجاح ⏱️',
          toast_shift_saved: 'تم حفظ ساعات الوردية في السجل ✅',
          toast_invalid_shift: 'يرجى إدخال عدد ساعات صحيح',
          toast_deleted: 'تم الحذف بنجاح',
          toast_expense_added: 'تم تسجيل المصروف 💸',
          toast_income_added: 'تم تسجيل المدخول 💎',
          toast_note_saved: 'تم حفظ الملاحظة 📝',
          toast_copied: 'تم النسخ إلى الحافظة 📋',
          toast_copy_failed: 'تعذر النسخ، يرجى النسخ يدوياً',
          toast_json_exported: 'تم تحميل ملف النسخة الاحتياطية JSON ⬇️',
          toast_json_restored: 'تمت استعادة جميع البيانات بنجاح 🛡️',
          toast_json_invalid: 'صيغة JSON غير صالحة أو ناقصة',
          toast_cleared: 'تم تصفير البيانات وإعادة تهيئة الخزنة',
          ops_suffix: 'عملية مسجلة',
          hours_unit: 'ساعة',
          pinned_badge: 'مثبتة',
        },
        en: {
          dir: 'ltr',
          header_subtitle: 'Luxury Executive Command Suite',
          tab_hours: 'Working Hours',
          tab_expenses: 'Expenses',
          tab_income: 'Income',
          tab_notes: 'Notes',
          tab_translate: 'Translation',
          tab_backup: 'Backup',
          dock_hours: 'Hours',
          dock_expenses: 'Expenses',
          dock_income: 'Income',
          dock_notes: 'Notes',
          dock_translate: 'Translate',
          dock_backup: 'Backup',
          shift_off: 'Off Shift',
          shift_on: 'Shift Active Now',
          current_shift_duration: 'Current Shift Duration',
          shift_note_placeholder: 'Shift note (optional)...',
          clock_in: 'Clock In',
          clock_out: 'Clock Out & Save Shift',
          today_hours: 'Today’s Hours',
          week_7d_hours: 'Last 7 Days',
          add_manual_shift: 'Add Manual Shift',
          date_label: 'Date',
          hours_count_label: 'Hours',
          description_label: 'Description',
          save_shift_btn: 'Save Shift',
          shift_history: 'Shift Log',
          no_shifts: 'No shifts recorded yet.',
          total_expenses: 'Total Expenses',
          add_expense: 'Add New Expense',
          amount_label: 'Amount',
          category_label: 'Category',
          source_label: 'Source / Category',
          note_label: 'Note / Details',
          expense_note_ph: 'e.g., VIP dining, flight, operations...',
          save_expense_btn: 'Record Expense',
          recent_expenses: 'Expense Ledger',
          no_expenses: 'No expenses recorded.',
          total_income: 'Total Income',
          net_profit: 'Net Profit (Income - Expenses)',
          add_income: 'Add New Income',
          income_note_ph: 'e.g., Retainer, dividend, advisory...',
          save_income_btn: 'Record Income',
          recent_income: 'Income Ledger',
          no_income: 'No income recorded.',
          new_note: 'New Executive Note',
          edit_note: 'Edit Note',
          cancel_edit: 'Cancel Edit',
          note_title_ph: 'Note title...',
          note_body_ph: 'Write your executive note or decision...',
          pin_note: 'Pin to top 📌',
          save_note_btn: 'Save Note',
          update_note_btn: 'Update Note',
          search_notes_ph: '🔍 Search notes...',
          no_notes: 'No matching notes found.',
          translator_title: 'Royal Instant Translator',
          from_lang: 'From',
          to_lang: 'To',
          tr_input_ph: 'Type or tap a quick phrase to translate...',
          translate_now_btn: 'Translate Now',
          clear_btn: 'Clear',
          translated_result: 'Translated Output',
          copy_btn: 'Copy',
          quick_phrases: 'Executive Quick Phrases',
          backup_vault_title: 'Backup & Restore Vault',
          auto_saved_badge: 'Auto-Save Active',
          backup_desc: 'All your data is automatically persisted locally in your browser. Export a JSON backup or restore anytime.',
          export_section: 'Export Backup',
          download_json_btn: 'Download JSON',
          copy_json_btn: 'Copy JSON',
          import_section: 'Restore Backup',
          choose_json_file: 'Choose Backup File (.json)',
          paste_json_ph: 'Or paste JSON backup text here to restore...',
          restore_now_btn: 'Restore Data Now',
          clear_all_btn: 'Reset',
          cat_dining: 'VIP Dining',
          cat_travel: 'Travel & Transit',
          cat_luxury: 'Luxury Goods',
          cat_ops: 'Operations',
          cat_other: 'Other',
          inc_executive: 'Executive Fee',
          inc_investments: 'Investments',
          inc_consulting: 'Consulting',
          inc_bonus: 'Special Bonus',
          toast_shift_started: 'Shift started ⏱️',
          toast_shift_saved: 'Shift logged to history ✅',
          toast_invalid_shift: 'Please enter valid hours',
          toast_deleted: 'Entry removed',
          toast_expense_added: 'Expense recorded 💸',
          toast_income_added: 'Income recorded 💎',
          toast_note_saved: 'Note saved 📝',
          toast_copied: 'Copied to clipboard 📋',
          toast_copy_failed: 'Copy failed; please copy manually',
          toast_json_exported: 'JSON backup downloaded ⬇️',
          toast_json_restored: 'Backup restored successfully 🛡️',
          toast_json_invalid: 'Invalid or incomplete JSON format',
          toast_cleared: 'Data reset to clean vault',
          ops_suffix: 'entries recorded',
          hours_unit: 'hrs',
          pinned_badge: 'Pinned',
        },
        fr: {
          dir: 'ltr',
          header_subtitle: 'Suite Exécutive de Prestige',
          tab_hours: 'Heures de Travail',
          tab_expenses: 'Dépenses',
          tab_income: 'Revenus',
          tab_notes: 'Notes',
          tab_translate: 'Traduction',
          tab_backup: 'Sauvegarde',
          dock_hours: 'Heures',
          dock_expenses: 'Dépenses',
          dock_income: 'Revenus',
          dock_notes: 'Notes',
          dock_translate: 'Traduction',
          dock_backup: 'Backup',
          shift_off: 'Hors service',
          shift_on: 'Session active',
          current_shift_duration: 'Durée de la session actuelle',
          shift_note_placeholder: 'Note de session (optionnel)...',
          clock_in: 'Démarrer (Clock In)',
          clock_out: 'Terminer et enregistrer (Clock Out)',
          today_hours: 'Heures aujourd’hui',
          week_7d_hours: '7 derniers jours',
          add_manual_shift: 'Ajouter une session manuelle',
          date_label: 'Date',
          hours_count_label: 'Heures',
          description_label: 'Description',
          save_shift_btn: 'Enregistrer',
          shift_history: 'Historique des sessions',
          no_shifts: 'Aucune session enregistrée.',
          total_expenses: 'Total des dépenses',
          add_expense: 'Ajouter une dépense',
          amount_label: 'Montant',
          category_label: 'Catégorie',
          source_label: 'Source / Catégorie',
          note_label: 'Note / Détails',
          expense_note_ph: 'Ex. : Réception VIP, déplacement...',
          save_expense_btn: 'Ajouter la dépense',
          recent_expenses: 'Journal des dépenses',
          no_expenses: 'Aucune dépense enregistrée.',
          total_income: 'Revenus totaux',
          net_profit: 'Bénéfice net (Revenus - Dépenses)',
          add_income: 'Ajouter un revenu',
          income_note_ph: 'Ex. : Honoraires, dividende, conseil...',
          save_income_btn: 'Ajouter le revenu',
          recent_income: 'Journal des revenus',
          no_income: 'Aucun revenu enregistré.',
          new_note: 'Nouvelle note exécutive',
          edit_note: 'Modifier la note',
          cancel_edit: 'Annuler',
          note_title_ph: 'Titre de la note...',
          note_body_ph: 'Rédigez votre note ici...',
          pin_note: 'Épingler en haut 📌',
          save_note_btn: 'Enregistrer la note',
          update_note_btn: 'Mettre à jour',
          search_notes_ph: '🔍 Rechercher dans les notes...',
          no_notes: 'Aucune note trouvée.',
          translator_title: 'Traducteur Instantané Royal',
          from_lang: 'De',
          to_lang: 'Vers',
          tr_input_ph: 'Écrivez ou choisissez une phrase rapide...',
          translate_now_btn: 'Traduire',
          clear_btn: 'Effacer',
          translated_result: 'Résultat traduit',
          copy_btn: 'Copier',
          quick_phrases: 'Expressions rapides',
          backup_vault_title: 'Coffre de sauvegarde et restauration',
          auto_saved_badge: 'Sauvegarde auto active',
          backup_desc: 'Vos données sont sauvegardées localement. Exportez ou restaurez un fichier JSON à tout moment.',
          export_section: 'Exporter la sauvegarde',
          download_json_btn: 'Télécharger JSON',
          copy_json_btn: 'Copier JSON',
          import_section: 'Restaurer une sauvegarde',
          choose_json_file: 'Choisir un fichier (.json)',
          paste_json_ph: 'Ou collez le contenu JSON ici...',
          restore_now_btn: 'Restaurer maintenant',
          clear_all_btn: 'Réinitialiser',
          cat_dining: 'Réception & Restauration',
          cat_travel: 'Voyage & Transport',
          cat_luxury: 'Articles de luxe',
          cat_ops: 'Opérations',
          cat_other: 'Autre',
          inc_executive: 'Honoraires exécutifs',
          inc_investments: 'Investissements',
          inc_consulting: 'Conseil',
          inc_bonus: 'Prime spéciale',
          toast_shift_started: 'Session démarrée ⏱️',
          toast_shift_saved: 'Session enregistrée ✅',
          toast_invalid_shift: 'Veuillez saisir un nombre d’heures valide',
          toast_deleted: 'Élément supprimé',
          toast_expense_added: 'Dépense enregistrée 💸',
          toast_income_added: 'Revenu enregistré 💎',
          toast_note_saved: 'Note enregistrée 📝',
          toast_copied: 'Copié dans le presse-papiers 📋',
          toast_copy_failed: 'Échec de la copie',
          toast_json_exported: 'Fichier JSON téléchargé ⬇️',
          toast_json_restored: 'Sauvegarde restaurée 🛡️',
          toast_json_invalid: 'Format JSON invalide',
          toast_cleared: 'Données réinitialisées',
          ops_suffix: 'opérations enregistrées',
          hours_unit: 'h',
          pinned_badge: 'Épinglée',
        },
        es: {
          dir: 'ltr',
          header_subtitle: 'Suite Ejecutiva de Lujo',
          tab_hours: 'Horas de Trabajo',
          tab_expenses: 'Gastos',
          tab_income: 'Ingresos',
          tab_notes: 'Notas',
          tab_translate: 'Traducción',
          tab_backup: 'Respaldo',
          dock_hours: 'Horas',
          dock_expenses: 'Gastos',
          dock_income: 'Ingresos',
          dock_notes: 'Notas',
          dock_translate: 'Traducir',
          dock_backup: 'Respaldo',
          shift_off: 'Fuera de turno',
          shift_on: 'Turno activo ahora',
          current_shift_duration: 'Duración del turno actual',
          shift_note_placeholder: 'Nota del turno (opcional)...',
          clock_in: 'Iniciar turno (Clock In)',
          clock_out: 'Finalizar y guardar (Clock Out)',
          today_hours: 'Horas de hoy',
          week_7d_hours: 'Últimos 7 días',
          add_manual_shift: 'Añadir turno manual',
          date_label: 'Fecha',
          hours_count_label: 'Horas',
          description_label: 'Descripción',
          save_shift_btn: 'Guardar turno',
          shift_history: 'Historial de turnos',
          no_shifts: 'No hay turnos registrados.',
          total_expenses: 'Gastos totales',
          add_expense: 'Añadir nuevo gasto',
          amount_label: 'Importe',
          category_label: 'Categoría',
          source_label: 'Origen / Categoría',
          note_label: 'Nota / Detalles',
          expense_note_ph: 'Ej.: Cena VIP, viaje, operaciones...',
          save_expense_btn: 'Registrar gasto',
          recent_expenses: 'Registro de gastos',
          no_expenses: 'No hay gastos registrados.',
          total_income: 'Ingresos totales',
          net_profit: 'Beneficio neto (Ingresos - Gastos)',
          add_income: 'Añadir nuevo ingreso',
          income_note_ph: 'Ej.: Honorarios, inversión, contrato...',
          save_income_btn: 'Registrar ingreso',
          recent_income: 'Registro de ingresos',
          no_income: 'No hay ingresos registrados.',
          new_note: 'Nueva nota ejecutiva',
          edit_note: 'Editar nota',
          cancel_edit: 'Cancelar',
          note_title_ph: 'Título de la nota...',
          note_body_ph: 'Escribe tu nota o decisión aquí...',
          pin_note: 'Fijar arriba 📌',
          save_note_btn: 'Guardar nota',
          update_note_btn: 'Actualizar nota',
          search_notes_ph: '🔍 Buscar en notas...',
          no_notes: 'No se encontraron notas.',
          translator_title: 'Traductor Instantáneo Real',
          from_lang: 'De',
          to_lang: 'Hacia',
          tr_input_ph: 'Escribe o elige una frase rápida para traducir...',
          translate_now_btn: 'Traducir ahora',
          clear_btn: 'Limpiar',
          translated_result: 'Resultado traducido',
          copy_btn: 'Copiar',
          quick_phrases: 'Frases rápidas ejecutivas',
          backup_vault_title: 'Bóveda de respaldo y restauración',
          auto_saved_badge: 'Autoguardado activo',
          backup_desc: 'Tus datos se guardan automáticamente en tu dispositivo. Exporta o restaura un archivo JSON cuando quieras.',
          export_section: 'Exportar respaldo',
          download_json_btn: 'Descargar JSON',
          copy_json_btn: 'Copiar JSON',
          import_section: 'Restaurar respaldo',
          choose_json_file: 'Elegir archivo (.json)',
          paste_json_ph: 'O pega aquí el contenido JSON para restaurar...',
          restore_now_btn: 'Restaurar datos ahora',
          clear_all_btn: 'Reiniciar',
          cat_dining: 'Hostelería VIP',
          cat_travel: 'Viajes y traslados',
          cat_luxury: 'Artículos de lujo',
          cat_ops: 'Operaciones',
          cat_other: 'Otros',
          inc_executive: 'Honorarios ejecutivos',
          inc_investments: 'Inversiones',
          inc_consulting: 'Consultoría',
          inc_bonus: 'Bonificación especial',
          toast_shift_started: 'Turno iniciado ⏱️',
          toast_shift_saved: 'Turno guardado en el historial ✅',
          toast_invalid_shift: 'Introduce un número de horas válido',
          toast_deleted: 'Elemento eliminado',
          toast_expense_added: 'Gasto registrado 💸',
          toast_income_added: 'Ingreso registrado 💎',
          toast_note_saved: 'Nota guardada 📝',
          toast_copied: 'Copiado al portapapeles 📋',
          toast_copy_failed: 'No se pudo copiar',
          toast_json_exported: 'Archivo JSON descargado ⬇️',
          toast_json_restored: 'Respaldo restaurado 🛡️',
          toast_json_invalid: 'Formato JSON no válido',
          toast_cleared: 'Datos reiniciados',
          ops_suffix: 'operaciones registradas',
          hours_unit: 'h',
          pinned_badge: 'Fijada',
        },
      };

      // Built-in phrase & vocabulary map for instant offline translation across AR / EN / FR / ES
      const PHRASE_BANK = [
        {
          ar: 'مرحباً بكم في CHARAFI ROYAL، تجربة الإدارة الفاخرة.',
          en: 'Welcome to CHARAFI ROYAL, the luxury management experience.',
          fr: 'Bienvenue chez CHARAFI ROYAL, l’expérience de gestion de prestige.',
          es: 'Bienvenido a CHARAFI ROYAL, la experiencia de gestión de lujo.',
        },
        {
          ar: 'تم تأكيد الموعد التنفيذي بنجاح.',
          en: 'The executive appointment has been confirmed.',
          fr: 'Le rendez-vous exécutif a été confirmé.',
          es: 'La cita ejecutiva ha sido confirmada.',
        },
        {
          ar: 'يرجى إرسال التقرير المالي اليومي.',
          en: 'Please send today’s financial report.',
          fr: 'Veuillez envoyer le rapport financier du jour.',
          es: 'Por favor, envíe el informe financiero de hoy.',
        },
        {
          ar: 'الاجتماع يبدأ في تمام الساعة العاشرة صباحاً.',
          en: 'The meeting starts at 10:00 AM sharp.',
          fr: 'La réunion commence à 10h00 précises.',
          es: 'La reunión comienza a las 10:00 en punto.',
        },
        {
          ar: 'شكراً لتعاونكم الراقي واحترافيتكم العالية.',
          en: 'Thank you for your refined cooperation and high professionalism.',
          fr: 'Merci pour votre précieuse collaboration et votre grand professionnalisme.',
          es: 'Gracias por su distinguida colaboración y alta profesionalidad.',
        },
        {
          ar: 'نحن بانتظار وصول الضيف الكريم.',
          en: 'We are awaiting the arrival of our esteemed guest.',
          fr: 'Nous attendons l’arrivée de notre invité d’honneur.',
          es: 'Estamos esperando la llegada de nuestro distinguido invitado.',
        },
      ];

      // Word dictionary for multi-word / single-word fallback translation
      const WORD_DICT = {
        ar: {
          'مرحبا': { en: 'Hello', fr: 'Bonjour', es: 'Hola' },
          'مرحباً': { en: 'Welcome', fr: 'Bienvenue', es: 'Bienvenido' },
          'شكرا': { en: 'Thank you', fr: 'Merci', es: 'Gracias' },
          'شكراً': { en: 'Thank you', fr: 'Merci', es: 'Gracias' },
          'نعم': { en: 'Yes', fr: 'Oui', es: 'Sí' },
          'لا': { en: 'No', fr: 'Non', es: 'No' },
          'اليوم': { en: 'Today', fr: 'Aujourd’hui', es: 'Hoy' },
          'غدا': { en: 'Tomorrow', fr: 'Demain', es: 'Mañana' },
          'غداً': { en: 'Tomorrow', fr: 'Demain', es: 'Mañana' },
          'اجتماع': { en: 'Meeting', fr: 'Réunion', es: 'Reunión' },
          'تقرير': { en: 'Report', fr: 'Rapport', es: 'Informe' },
          'مصاريف': { en: 'Expenses', fr: 'Dépenses', es: 'Gastos' },
          'مداخيل': { en: 'Income', fr: 'Revenus', es: 'Ingresos' },
          'ربح': { en: 'Profit', fr: 'Bénéfice', es: 'Beneficio' },
          'ساعات': { en: 'Hours', fr: 'Heures', es: 'Horas' },
          'عمل': { en: 'Work', fr: 'Travail', es: 'Trabajo' },
          'ملاحظة': { en: 'Note', fr: 'Note', es: 'Nota' },
          'ملكي': { en: 'Royal', fr: 'Royal', es: 'Real' },
          'فاخر': { en: 'Luxury', fr: 'Luxe', es: 'Lujo' },
        },
        en: {
          'hello': { ar: 'مرحباً', fr: 'Bonjour', es: 'Hola' },
          'welcome': { ar: 'أهلاً بك', fr: 'Bienvenue', es: 'Bienvenido' },
          'thank': { ar: 'شكراً', fr: 'Merci', es: 'Gracias' },
          'thanks': { ar: 'شكراً لك', fr: 'Merci', es: 'Gracias' },
          'yes': { ar: 'نعم', fr: 'Oui', es: 'Sí' },
          'no': { ar: 'لا', fr: 'Non', es: 'No' },
          'today': { ar: 'اليوم', fr: 'Aujourd’hui', es: 'Hoy' },
          'tomorrow': { ar: 'غداً', fr: 'Demain', es: 'Mañana' },
          'meeting': { ar: 'اجتماع', fr: 'Réunion', es: 'Reunión' },
          'report': { ar: 'تقرير', fr: 'Rapport', es: 'Informe' },
          'expenses': { ar: 'المصاريف', fr: 'Dépenses', es: 'Gastos' },
          'income': { ar: 'المداخيل', fr: 'Revenus', es: 'Ingresos' },
          'profit': { ar: 'الربح', fr: 'Bénéfice', es: 'Beneficio' },
          'hours': { ar: 'الساعات', fr: 'Heures', es: 'Horas' },
          'work': { ar: 'العمل', fr: 'Travail', es: 'Trabajo' },
          'note': { ar: 'ملاحظة', fr: 'Note', es: 'Nota' },
          'royal': { ar: 'ملكي', fr: 'Royal', es: 'Real' },
          'luxury': { ar: 'فاخر', fr: 'Luxe', es: 'Lujo' },
        },
        fr: {
          'bonjour': { ar: 'مرحباً', en: 'Hello', es: 'Hola' },
          'bienvenue': { ar: 'أهلاً وسهلاً', en: 'Welcome', es: 'Bienvenido' },
          'merci': { ar: 'شكراً', en: 'Thank you', es: 'Gracias' },
          'oui': { ar: 'نعم', en: 'Yes', es: 'Sí' },
          'non': { ar: 'لا', en: 'No', es: 'No' },
          'aujourd’hui': { ar: 'اليوم', en: 'Today', es: 'Hoy' },
          'demain': { ar: 'غداً', en: 'Tomorrow', es: 'Mañana' },
          'réunion': { ar: 'اجتماع', en: 'Meeting', es: 'Reunión' },
          'rapport': { ar: 'تقرير', en: 'Report', es: 'Informe' },
          'dépenses': { ar: 'المصاريف', en: 'Expenses', es: 'Gastos' },
          'revenus': { ar: 'المداخيل', en: 'Income', es: 'Ingresos' },
          'bénéfice': { ar: 'الربح', en: 'Profit', es: 'Beneficio' },
          'heures': { ar: 'الساعات', en: 'Hours', es: 'Horas' },
          'travail': { ar: 'العمل', en: 'Work', es: 'Trabajo' },
          'note': { ar: 'ملاحظة', en: 'Note', es: 'Nota' },
          'royal': { ar: 'ملكي', en: 'Royal', es: 'Real' },
          'luxe': { ar: 'فاخر', en: 'Luxury', es: 'Lujo' },
        },
        es: {
          'hola': { ar: 'مرحباً', en: 'Hello', fr: 'Bonjour' },
          'bienvenido': { ar: 'أهلاً بك', en: 'Welcome', fr: 'Bienvenue' },
          'gracias': { ar: 'شكراً', en: 'Thank you', fr: 'Merci' },
          'sí': { ar: 'نعم', en: 'Yes', fr: 'Oui' },
          'no': { ar: 'لا', en: 'No', fr: 'Non' },
          'hoy': { ar: 'اليوم', en: 'Today', fr: 'Hoy' },
          'mañana': { ar: 'غداً', en: 'Tomorrow', fr: 'Demain' },
          'reunión': { ar: 'اجتماع', en: 'Meeting', fr: 'Réunion' },
          'informe': { ar: 'تقرير', en: 'Report', fr: 'Rapport' },
          'gastos': { ar: 'المصاريف', en: 'Expenses', fr: 'Dépenses' },
          'ingresos': { ar: 'المداخيل', en: 'Income', fr: 'Revenus' },
          'beneficio': { ar: 'الربح', en: 'Profit', es: 'Bénéficio' },
          'horas': { ar: 'الساعات', en: 'Hours', fr: 'Heures' },
          'trabajo': { ar: 'العمل', en: 'Work', fr: 'Travail' },
          'nota': { ar: 'ملاحظة', en: 'Note', fr: 'Nota' },
          'real': { ar: 'ملكي', en: 'Royal', fr: 'Real' },
          'lujo': { ar: 'فاخر', en: 'Luxury', fr: 'Lujo' },
        },
      };

      // Load state safely from localStorage
      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return createDefaultState();
          const parsed = JSON.parse(raw);
          const def = createDefaultState();
          return {
            ...def,
            ...parsed,
            translator: {
              ...def.translator,
              ...(parsed.translator || {}),
            },
          };
        } catch (err) {
          console.error('Failed to load state from localStorage:', err);
          return createDefaultState();
        }
      }

      let state = loadState();
      let editingNoteId = null;

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (err) {
          console.error('Failed to save state:', err);
        }
      }

      // Helper: current translation dictionary
      function dict() {
        return I18N[state.lang] || I18N.ar;
      }

      function t(key) {
        return dict()[key] || I18N.ar[key] || key;
      }

      // Toast notification system (never uses alert())
      function showToast(message, type = 'gold') {
        const container = document.getElementById('toast-container');
        if (!container) return;

        const el = document.createElement('div');
        const borderClass =
          type === 'error'
            ? 'border-rose-500/60 text-rose-200 bg-rose-950/90'
            : 'border-goldLight/60 text-goldLight bg-surfaceElevated/95';

        el.className = `pointer-events-auto rounded-2xl border ${borderClass} px-4 py-3 text-xs font-bold shadow-goldStrong backdrop-blur-md transition-all duration-200 flex items-center justify-between gap-2`;
        el.textContent = message;
        container.appendChild(el);

        setTimeout(() => {
          el.style.opacity = '0';
          el.style.transform = 'translateY(-8px)';
          setTimeout(() => el.remove(), 220);
        }, 2600);
      }

      // Escape HTML for safe rendering
      function escapeHtml(str) {
        return String(str || '')
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;')
          .replace(/'/g, '&#39;');
      }

      // Format number cleanly
      function formatMoney(num) {
        const val = Number(num || 0);
        return val.toLocaleString(state.lang === 'ar' ? 'ar-MA' : 'en-US', {
          minimumFractionDigits: 2,
          maximumFractionDigits: 2,
        });
      }

      function formatDurationHMS(ms) {
        const totalSec = Math.max(0, Math.floor(ms / 1000));
        const h = String(Math.floor(totalSec / 3600)).padStart(2, '0');
        const m = String(Math.floor((totalSec % 3600) / 60)).padStart(2, '0');
        const s = String(totalSec % 60).padStart(2, '0');
        return `${h}:${m}:${s}`;
      }

      // Apply RTL/LTR & localized labels
      function applyLocalization() {
        const d = dict();
        document.documentElement.lang = state.lang;
        document.documentElement.dir = d.dir;

        const langSelect = document.getElementById('lang-select');
        if (langSelect) langSelect.value = state.lang;

        document.querySelectorAll('[data-i18n]').forEach((el) => {
          const key = el.getAttribute('data-i18n');
          if (key === 'save_note_btn' && editingNoteId) {
            el.textContent = t('update_note_btn');
          } else if (key === 'new_note' && editingNoteId) {
            el.textContent = t('edit_note');
          } else if (d[key]) {
            el.textContent = d[key];
          }
        });

        document.querySelectorAll('[data-i18n-placeholder]').forEach((el) => {
          const key = el.getAttribute('data-i18n-placeholder');
          if (d[key]) el.setAttribute('placeholder', d[key]);
        });

        const subtitle = document.getElementById('header-subtitle');
        if (subtitle) subtitle.textContent = d.header_subtitle;
      }

      // Switch active tab across both top strip and bottom iPhone dock
      function setActiveTab(tabName) {
        state.activeTab = tabName;
        saveState();

        document.querySelectorAll('.tab-view').forEach((sec) => {
          sec.classList.toggle('hidden', sec.id !== `view-${tabName}`);
        });

        document.querySelectorAll('.nav-pill').forEach((btn) => {
          const active = btn.getAttribute('data-tab') === tabName;
          btn.className = active
            ? 'nav-pill shrink-0 flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-extrabold gold-btn cursor-pointer'
            : 'nav-pill shrink-0 flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold bg-surface text-zinc-300 border border-gold/20 hover:border-gold/50 transition cursor-pointer';
        });

        document.querySelectorAll('.dock-btn').forEach((btn) => {
          const active = btn.getAttribute('data-tab') === tabName;
          btn.className = active
            ? 'dock-btn flex flex-col items-center justify-center py-1.5 px-1 rounded-xl bg-gold/15 text-goldLight border border-gold/40 shadow-goldGlow transition cursor-pointer'
            : 'dock-btn flex flex-col items-center justify-center py-1.5 px-1 rounded-xl text-zinc-400 hover:text-goldLight transition cursor-pointer';
        });

        renderAll();
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }

      // =====================================================================
      // 1. WORKING HOURS RENDER & ACTIONS
      // =====================================================================
      function updateShiftTimerUI() {
        const timerEl = document.getElementById('active-shift-timer');
        const dotEl = document.getElementById('shift-status-dot');
        const statusEl = document.getElementById('shift-status-label');
        const btnTextEl = document.getElementById('toggle-shift-text');
        const btnIconEl = document.getElementById('toggle-shift-icon');
        const noteInput = document.getElementById('shift-note-input');
        const liveClock = document.getElementById('live-clock-display');

        const now = Date.now();
        if (liveClock) {
          liveClock.textContent = new Date(now).toLocaleTimeString(state.lang === 'ar' ? 'ar-MA' : 'en-US', {
            hour: '2-digit',
            minute: '2-digit',
            second: '2-digit',
          });
        }

        if (state.activeShift) {
          const elapsed = now - state.activeShift.startTime;
          if (timerEl) timerEl.textContent = formatDurationHMS(elapsed);
          if (dotEl) dotEl.className = 'w-2.5 h-2.5 rounded-full bg-emerald-400 live-dot';
          if (statusEl) {
            statusEl.textContent = t('shift_on');
            statusEl.className = 'text-xs font-extrabold uppercase tracking-wider text-emerald-300';
          }
          if (btnTextEl) btnTextEl.textContent = t('clock_out');
          if (btnIconEl) btnIconEl.textContent = '⏹️';
        } else {
          if (timerEl) timerEl.textContent = '00:00:00';
          if (dotEl) dotEl.className = 'w-2.5 h-2.5 rounded-full bg-zinc-500';
          if (statusEl) {
            statusEl.textContent = t('shift_off');
            statusEl.className = 'text-xs font-bold uppercase tracking-wider text-zinc-400';
          }
          if (btnTextEl) btnTextEl.textContent = t('clock_in');
          if (btnIconEl) btnIconEl.textContent = '▶️';
          if (noteInput && noteInput.dataset.synced !== '1') {
            noteInput.dataset.synced = '1';
          }
        }
      }

      function renderHours() {
        updateShiftTimerUI();

        const todayStr = new Date().toISOString().slice(0, 10);
        const sevenDaysAgo = Date.now() - 7 * 86400000;

        let todayHours = 0;
        let weekHours = 0;

        state.shifts.forEach((sh) => {
          const h = Number(sh.hours || 0);
          if (sh.date === todayStr) todayHours += h;
          const ts = sh.createdAt || new Date(sh.date).getTime();
          if (ts >= sevenDaysAgo) weekHours += h;
        });

        const unit = t('hours_unit');
        const todayEl = document.getElementById('stat-today-hours');
        const weekEl = document.getElementById('stat-week-hours');
        const badgeEl = document.getElementById('shift-count-badge');
        const listEl = document.getElementById('shifts-list');

        if (todayEl) todayEl.textContent = `${todayHours.toFixed(1)} ${unit}`;
        if (weekEl) weekEl.textContent = `${weekHours.toFixed(1)} ${unit}`;
        if (badgeEl) badgeEl.textContent = String(state.shifts.length);

        // Default manual date to today if empty
        const dateInput = document.getElementById('manual-shift-date');
        if (dateInput && !dateInput.value) {
          dateInput.value = todayStr;
        }

        if (!listEl) return;
        if (state.shifts.length === 0) {
          listEl.innerHTML = `<p class="text-xs text-zinc-500 text-center py-4">${escapeHtml(t('no_shifts'))}</p>`;
          return;
        }

        const sorted = [...state.shifts].sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
        listEl.innerHTML = sorted
          .map(
            (sh) => `
          <div class="flex items-center justify-between gap-3 rounded-2xl bg-obsidian/85 border border-gold/15 px-3.5 py-3">
            <div class="min-w-0">
              <div class="flex items-center gap-2">
                <span class="text-xs font-extrabold text-goldLight tabular-nums">${Number(sh.hours).toFixed(2)} ${escapeHtml(unit)}</span>
                <span class="text-[11px] text-zinc-400 tabular-nums">${escapeHtml(sh.date)}</span>
              </div>
              <p class="text-xs text-zinc-300 truncate mt-0.5">${escapeHtml(sh.note || t('description_label'))}</p>
            </div>
            <button
              type="button"
              data-delete-shift="${escapeHtml(sh.id)}"
              aria-label="Delete shift"
              class="shrink-0 w-9 h-9 rounded-xl bg-rose-950/40 text-rose-300 border border-rose-500/25 flex items-center justify-center text-xs hover:bg-rose-900/50 cursor-pointer"
            >
              🗑️
            </button>
          </div>`
          )
          .join('');
      }

      // =====================================================================
      // 2. EXPENSES RENDER & ACTIONS
      // =====================================================================
      function categoryLabel(cat) {
        const map = {
          vip_dining: 'cat_dining',
          travel: 'cat_travel',
          luxury_goods: 'cat_luxury',
          operations: 'cat_ops',
          executive_fee: 'inc_executive',
          investments: 'inc_investments',
          consulting: 'inc_consulting',
          bonus: 'inc_bonus',
          other: 'cat_other',
        };
        return t(map[cat] || 'cat_other');
      }

      function renderExpenses() {
        const total = state.expenses.reduce((acc, item) => acc + Number(item.amount || 0), 0);
        const totalEl = document.getElementById('total-expenses-display');
        const capEl = document.getElementById('expenses-count-caption');
        const breakdownEl = document.getElementById('expense-category-breakdown');
        const listEl = document.getElementById('expenses-list');

        if (totalEl) totalEl.textContent = formatMoney(total);
        if (capEl) capEl.textContent = `${state.expenses.length} ${t('ops_suffix')}`;

        // Category totals
        const cats = ['vip_dining', 'travel', 'luxury_goods', 'operations', 'other'];
        if (breakdownEl) {
          breakdownEl.innerHTML = cats
            .map((c) => {
              const sum = state.expenses
                .filter((e) => e.category === c)
                .reduce((a, b) => a + Number(b.amount || 0), 0);
              return `
              <div class="rounded-2xl bg-surfaceElevated/90 border border-gold/15 px-3 py-2.5">
                <p class="text-[10px] text-zinc-400 truncate">${escapeHtml(categoryLabel(c))}</p>
                <p class="text-xs font-extrabold text-goldLight mt-0.5 tabular-nums">${formatMoney(sum)}</p>
              </div>`;
            })
            .join('');
        }

        if (!listEl) return;
        if (state.expenses.length === 0) {
          listEl.innerHTML = `<p class="text-xs text-zinc-500 text-center py-4">${escapeHtml(t('no_expenses'))}</p>`;
          return;
        }

        const sorted = [...state.expenses].sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
        listEl.innerHTML = sorted
          .map((ex) => {
            const dateStr = new Date(ex.createdAt || Date.now()).toLocaleDateString(
              state.lang === 'ar' ? 'ar-MA' : 'en-US',
              { month: 'short', day: 'numeric' }
            );
            return `
            <div class="flex items-center justify-between gap-3 rounded-2xl bg-obsidian/85 border border-gold/15 px-3.5 py-3">
              <div class="min-w-0">
                <div class="flex items-center gap-2">
                  <span class="text-xs font-extrabold text-rose-300 tabular-nums">-${formatMoney(ex.amount)}</span>
                  <span class="text-[10px] px-2 py-0.5 rounded-full bg-gold/10 text-goldLight font-semibold">${escapeHtml(categoryLabel(ex.category))}</span>
                  <span class="text-[10px] text-zinc-500">${escapeHtml(dateStr)}</span>
                </div>
                <p class="text-xs text-zinc-300 truncate mt-0.5">${escapeHtml(ex.note || categoryLabel(ex.category))}</p>
              </div>
              <button
                type="button"
                data-delete-expense="${escapeHtml(ex.id)}"
                aria-label="Delete expense"
                class="shrink-0 w-9 h-9 rounded-xl bg-rose-950/40 text-rose-300 border border-rose-500/25 flex items-center justify-center text-xs hover:bg-rose-900/50 cursor-pointer"
              >
                🗑️
              </button>
            </div>`;
          })
          .join('');
      }

      // =====================================================================
      // 3. INCOME & NET PROFIT RENDER & ACTIONS
      // =====================================================================
      function renderIncome() {
        const totalIncome = state.income.reduce((acc, item) => acc + Number(item.amount || 0), 0);
        const totalExpenses = state.expenses.reduce((acc, item) => acc + Number(item.amount || 0), 0);
        const netProfit = totalIncome - totalExpenses;

        const incEl = document.getElementById('total-income-display');
        const netEl = document.getElementById('net-profit-display');
        const listEl = document.getElementById('income-list');

        if (incEl) incEl.textContent = formatMoney(totalIncome);
        if (netEl) {
          netEl.textContent = `${netProfit >= 0 ? '+' : ''}${formatMoney(netProfit)}`;
        }

        if (!listEl) return;
        if (state.income.length === 0) {
          listEl.innerHTML = `<p class="text-xs text-zinc-500 text-center py-4">${escapeHtml(t('no_income'))}</p>`;
          return;
        }

        const sorted = [...state.income].sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
        listEl.innerHTML = sorted
          .map((inc) => {
            const dateStr = new Date(inc.createdAt || Date.now()).toLocaleDateString(
              state.lang === 'ar' ? 'ar-MA' : 'en-US',
              { month: 'short', day: 'numeric' }
            );
            return `
            <div class="flex items-center justify-between gap-3 rounded-2xl bg-obsidian/85 border border-gold/15 px-3.5 py-3">
              <div class="min-w-0">
                <div class="flex items-center gap-2">
                  <span class="text-xs font-extrabold text-emerald-300 tabular-nums">+${formatMoney(inc.amount)}</span>
                  <span class="text-[10px] px-2 py-0.5 rounded-full bg-gold/10 text-goldLight font-semibold">${escapeHtml(categoryLabel(inc.category))}</span>
                  <span class="text-[10px] text-zinc-500">${escapeHtml(dateStr)}</span>
                </div>
                <p class="text-xs text-zinc-300 truncate mt-0.5">${escapeHtml(inc.note || categoryLabel(inc.category))}</p>
              </div>
              <button
                type="button"
                data-delete-income="${escapeHtml(inc.id)}"
                aria-label="Delete income"
                class="shrink-0 w-9 h-9 rounded-xl bg-rose-950/40 text-rose-300 border border-rose-500/25 flex items-center justify-center text-xs hover:bg-rose-900/50 cursor-pointer"
              >
                🗑️
              </button>
            </div>`;
          })
          .join('');
      }

      // =====================================================================
      // 4. NOTES RENDER & ACTIONS
      // =====================================================================
      function renderNotes() {
        const searchInput = document.getElementById('notes-search');
        const query = (searchInput ? searchInput.value : '').trim().toLowerCase();
        const listEl = document.getElementById('notes-list');
        if (!listEl) return;

        const filtered = state.notes
          .filter((n) => {
            if (!query) return true;
            return (
              String(n.title || '').toLowerCase().includes(query) ||
              String(n.body || '').toLowerCase().includes(query)
            );
          })
          .sort((a, b) => {
            if (Boolean(b.pinned) !== Boolean(a.pinned)) {
              return b.pinned ? 1 : -1;
            }
            return (b.updatedAt || 0) - (a.updatedAt || 0);
          });

        if (filtered.length === 0) {
          listEl.innerHTML = `<div class="rounded-2xl bg-surface gold-border p-6 text-center text-xs text-zinc-500">${escapeHtml(t('no_notes'))}</div>`;
          return;
        }

        listEl.innerHTML = filtered
          .map((n) => {
            const stamp = new Date(n.updatedAt || Date.now()).toLocaleString(
              state.lang === 'ar' ? 'ar-MA' : 'en-US',
              { month: 'short', day: 'numeric', hour: '2-digit', minute: '2-digit' }
            );
            return `
            <article class="rounded-2xl bg-surface ${n.pinned ? 'gold-border-bright shadow-goldGlow' : 'gold-border'} p-4 space-y-2">
              <div class="flex items-start justify-between gap-2">
                <div class="min-w-0">
                  <div class="flex items-center gap-2 flex-wrap">
                    ${n.pinned ? `<span class="text-[10px] px-2 py-0.5 rounded-full bg-gold/20 text-goldLight font-extrabold">📌 ${escapeHtml(t('pinned_badge'))}</span>` : ''}
                    <h3 class="text-sm font-extrabold text-white break-words">${escapeHtml(n.title || t('note_title_ph'))}</h3>
                  </div>
                  <p class="text-[10px] text-zinc-500 mt-0.5">${escapeHtml(stamp)}</p>
                </div>
                <div class="flex items-center gap-1.5 shrink-0">
                  <button
                    type="button"
                    data-pin-note="${escapeHtml(n.id)}"
                    aria-label="Pin note"
                    class="w-8 h-8 rounded-xl bg-surfaceElevated border border-gold/20 text-xs flex items-center justify-center hover:border-goldLight cursor-pointer"
                  >
                    📌
                  </button>
                  <button
                    type="button"
                    data-edit-note="${escapeHtml(n.id)}"
                    aria-label="Edit note"
                    class="w-8 h-8 rounded-xl bg-surfaceElevated border border-gold/20 text-xs flex items-center justify-center hover:border-goldLight cursor-pointer"
                  >
                    ✏️
                  </button>
                  <button
                    type="button"
                    data-delete-note="${escapeHtml(n.id)}"
                    aria-label="Delete note"
                    class="w-8 h-8 rounded-xl bg-rose-950/40 border border-rose-500/25 text-rose-300 text-xs flex items-center justify-center hover:bg-rose-900/50 cursor-pointer"
                  >
                    🗑️
                  </button>
                </div>
              </div>
              <p class="text-xs sm:text-sm text-zinc-200 whitespace-pre-line leading-relaxed">${escapeHtml(n.body)}</p>
            </article>`;
          })
          .join('');
      }

      // =====================================================================
      // 5. TRANSLATOR ENGINE & QUICK PHRASES
      // =====================================================================
      function translateText(rawText, fromLang, toLang) {
        const text = String(rawText || '').trim();
        if (!text) return '—';
        if (fromLang === toLang) return text;

        // 1. Exact or substring match against executive phrase bank
        const normalized = text.toLowerCase();
        for (const phrase of PHRASE_BANK) {
          if (phrase[fromLang] && phrase[fromLang].toLowerCase() === normalized) {
            return phrase[toLang] || text;
          }
        }

        // 2. Token-by-token dictionary lookup with clean fallback
        const sourceDict = WORD_DICT[fromLang] || {};
        const tokens = text.split(/(\s+|[.,!?;:،]+)/);
        const translatedTokens = tokens.map((tok) => {
          const clean = tok.toLowerCase().trim();
          if (!clean) return tok;
          const entry = sourceDict[clean];
          if (entry && entry[toLang]) {
            return entry[toLang];
          }
          return tok;
        });

        const candidate = translatedTokens.join('').trim();
        return candidate || text;
      }

      function renderTranslator() {
        const fromSel = document.getElementById('tr-from');
        const toSel = document.getElementById('tr-to');
        const inputEl = document.getElementById('tr-input');
        const outputEl = document.getElementById('tr-output');
        const phrasesEl = document.getElementById('quick-phrases-list');

        if (fromSel) fromSel.value = state.translator.from || 'ar';
        if (toSel) toSel.value = state.translator.to || 'en';
        if (inputEl && document.activeElement !== inputEl) {
          inputEl.value = state.translator.input || '';
        }

        if (outputEl) {
          outputEl.textContent = translateText(
            state.translator.input || '',
            state.translator.from || 'ar',
            state.translator.to || 'en'
          );
          outputEl.dir = (I18N[state.translator.to] || I18N.en).dir;
        }

        if (phrasesEl) {
          const activeFrom = state.translator.from || 'ar';
          phrasesEl.innerHTML = PHRASE_BANK.map((p, idx) => {
            const label = p[activeFrom] || p.ar;
            return `
              <button
                type="button"
                data-quick-phrase="${idx}"
                class="text-start text-xs px-3 py-2 rounded-xl bg-obsidian hover:bg-gold/15 text-zinc-200 hover:text-goldLight border border-gold/20 transition cursor-pointer max-w-full truncate"
              >
                ${escapeHtml(label)}
              </button>`;
          }).join('');
        }
      }

      // =====================================================================
      // 6. BACKUP & RESTORE RENDER & ACTIONS
      // =====================================================================
      function renderBackup() {
        const statsEl = document.getElementById('backup-stats-grid');
        if (!statsEl) return;

        const items = [
          { icon: '⏱️', label: t('dock_hours'), count: state.shifts.length },
          { icon: '💸', label: t('dock_expenses'), count: state.expenses.length },
          { icon: '💎', label: t('dock_income'), count: state.income.length },
          { icon: '📝', label: t('dock_notes'), count: state.notes.length },
        ];

        statsEl.innerHTML = items
          .map(
            (it) => `
          <div class="rounded-2xl bg-obsidian/90 border border-gold/20 p-2.5">
            <div class="text-sm">${it.icon}</div>
            <div class="text-base font-extrabold text-goldLight tabular-nums">${it.count}</div>
            <div class="text-[10px] text-zinc-400 truncate">${escapeHtml(it.label)}</div>
          </div>`
          )
          .join('');
      }

      function buildBackupJsonString() {
        return JSON.stringify(
          {
            app: 'CHARAFI ROYAL',
            version: 1,
            exportedAt: new Date().toISOString(),
            data: {
              shifts: state.shifts,
              expenses: state.expenses,
              income: state.income,
              notes: state.notes,
              lang: state.lang,
            },
          },
          null,
          2
        );
      }

      function copyToClipboard(text) {
        try {
          if (navigator.clipboard && navigator.clipboard.writeText) {
            navigator.clipboard.writeText(text).then(
              () => showToast(t('toast_copied')),
              () => fallbackCopy(text)
            );
          } else {
            fallbackCopy(text);
          }
        } catch (err) {
          fallbackCopy(text);
        }
      }

      function fallbackCopy(text) {
        try {
          const ta = document.createElement('textarea');
          ta.value = text;
          ta.style.position = 'fixed';
          ta.style.opacity = '0';
          document.body.appendChild(ta);
          ta.focus();
          ta.select();
          const ok = document.execCommand('copy');
          document.body.removeChild(ta);
          showToast(ok ? t('toast_copied') : t('toast_copy_failed'), ok ? 'gold' : 'error');
        } catch (e) {
          showToast(t('toast_copy_failed'), 'error');
        }
      }

      function restoreFromJsonText(rawJson) {
        try {
          const parsed = JSON.parse(rawJson);
          const payload = parsed && parsed.data && typeof parsed.data === 'object' ? parsed.data : parsed;

          if (
            !payload ||
            !Array.isArray(payload.shifts) ||
            !Array.isArray(payload.expenses) ||
            !Array.isArray(payload.income) ||
            !Array.isArray(payload.notes)
          ) {
            showToast(t('toast_json_invalid'), 'error');
            return;
          }

          state.shifts = payload.shifts;
          state.expenses = payload.expenses;
          state.income = payload.income;
          state.notes = payload.notes;
          if (payload.lang && I18N[payload.lang]) {
            state.lang = payload.lang;
          }

          saveState();
          applyLocalization();
          renderAll();
          showToast(t('toast_json_restored'));
        } catch (err) {
          console.error('JSON Restore error:', err);
          showToast(t('toast_json_invalid'), 'error');
        }
      }

      function renderAll() {
        renderHours();
        renderExpenses();
        renderIncome();
        renderNotes();
        renderTranslator();
        renderBackup();
      }

      // =====================================================================
      // EVENT LISTENERS BINDING
      // =====================================================================
      function bindEvents() {
        // Language selector
        const langSelect = document.getElementById('lang-select');
        if (langSelect) {
          langSelect.addEventListener('change', (e) => {
            state.lang = e.target.value;
            saveState();
            applyLocalization();
            renderAll();
          });
        }

        // Tab buttons (both top bar and bottom iPhone dock)
        document.querySelectorAll('[data-tab]').forEach((btn) => {
          btn.addEventListener('click', () => {
            const targetTab = btn.getAttribute('data-tab');
            if (targetTab) setActiveTab(targetTab);
          });
        });

        // Clock In / Clock Out toggle
        const toggleShiftBtn = document.getElementById('toggle-shift-btn');
        if (toggleShiftBtn) {
          toggleShiftBtn.addEventListener('click', () => {
            const noteInput = document.getElementById('shift-note-input');
            const noteVal = noteInput ? noteInput.value.trim() : '';

            if (!state.activeShift) {
              state.activeShift = {
                startTime: Date.now(),
                note: noteVal,
              };
              saveState();
              updateShiftTimerUI();
              showToast(t('toast_shift_started'));
            } else {
              const elapsedMs = Math.max(0, Date.now() - state.activeShift.startTime);
              const hoursWorked = Math.max(0.01, Number((elapsedMs / 3600000).toFixed(2)));
              const finalNote = noteVal || state.activeShift.note || '';

              state.shifts.push({
                id: 'sh-' + Date.now(),
                date: new Date().toISOString().slice(0, 10),
                hours: hoursWorked,
                note: finalNote,
                createdAt: Date.now(),
              });
              state.activeShift = null;
              if (noteInput) noteInput.value = '';
              saveState();
              renderHours();
              renderBackup();
              showToast(t('toast_shift_saved'));
            }
          });
        }

        // Add manual shift
        const addManualShiftBtn = document.getElementById('add-manual-shift-btn');
        if (addManualShiftBtn) {
          addManualShiftBtn.addEventListener('click', () => {
            const dateEl = document.getElementById('manual-shift-date');
            const hoursEl = document.getElementById('manual-shift-hours');
            const descEl = document.getElementById('manual-shift-desc');

            const hoursVal = parseFloat(hoursEl ? hoursEl.value : '0');
            if (!hoursVal || hoursVal <= 0 || hoursVal > 24) {
              showToast(t('toast_invalid_shift'), 'error');
              return;
            }

            const dateVal = (dateEl && dateEl.value) || new Date().toISOString().slice(0, 10);
            const descVal = descEl ? descEl.value.trim() : '';

            state.shifts.push({
              id: 'sh-' + Date.now(),
              date: dateVal,
              hours: Number(hoursVal.toFixed(2)),
              note: descVal,
              createdAt: new Date(dateVal).getTime() || Date.now(),
            });

            if (hoursEl) hoursEl.value = '';
            if (descEl) descEl.value = '';

            saveState();
            renderHours();
            renderBackup();
            showToast(t('toast_shift_saved'));
          });
        }

        // Delete shift delegation
        document.getElementById('shifts-list')?.addEventListener('click', (e) => {
          const btn = e.target.closest('[data-delete-shift]');
          if (!btn) return;
          const id = btn.getAttribute('data-delete-shift');
          state.shifts = state.shifts.filter((s) => s.id !== id);
          saveState();
          renderHours();
          renderBackup();
          showToast(t('toast_deleted'));
        });

        // Expense form submit
        document.getElementById('expense-form')?.addEventListener('submit', (e) => {
          e.preventDefault();
          const amountEl = document.getElementById('expense-amount');
          const catEl = document.getElementById('expense-category');
          const noteEl = document.getElementById('expense-note');

          const amount = parseFloat(amountEl ? amountEl.value : '0');
          if (!amount || amount <= 0) return;

          state.expenses.push({
            id: 'ex-' + Date.now(),
            amount: Number(amount.toFixed(2)),
            category: catEl ? catEl.value : 'other',
            note: noteEl ? noteEl.value.trim() : '',
            createdAt: Date.now(),
          });

          if (amountEl) amountEl.value = '';
          if (noteEl) noteEl.value = '';

          saveState();
          renderExpenses();
          renderIncome(); // updates net profit
          renderBackup();
          showToast(t('toast_expense_added'));
        });

        // Delete expense delegation
        document.getElementById('expenses-list')?.addEventListener('click', (e) => {
          const btn = e.target.closest('[data-delete-expense]');
          if (!btn) return;
          const id = btn.getAttribute('data-delete-expense');
          state.expenses = state.expenses.filter((x) => x.id !== id);
          saveState();
          renderExpenses();
          renderIncome();
          renderBackup();
          showToast(t('toast_deleted'));
        });

        // Income form submit
        document.getElementById('income-form')?.addEventListener('submit', (e) => {
          e.preventDefault();
          const amountEl = document.getElementById('income-amount');
          const catEl = document.getElementById('income-category');
          const noteEl = document.getElementById('income-note');

          const amount = parseFloat(amountEl ? amountEl.value : '0');
          if (!amount || amount <= 0) return;

          state.income.push({
            id: 'in-' + Date.now(),
            amount: Number(amount.toFixed(2)),
            category: catEl ? catEl.value : 'other',
            note: noteEl ? noteEl.value.trim() : '',
            createdAt: Date.now(),
          });

          if (amountEl) amountEl.value = '';
          if (noteEl) noteEl.value = '';

          saveState();
          renderIncome();
          renderBackup();
          showToast(t('toast_income_added'));
        });

        // Delete income delegation
        document.getElementById('income-list')?.addEventListener('click', (e) => {
          const btn = e.target.closest('[data-delete-income]');
          if (!btn) return;
          const id = btn.getAttribute('data-delete-income');
          state.income = state.income.filter((x) => x.id !== id);
          saveState();
          renderIncome();
          renderBackup();
          showToast(t('toast_deleted'));
        });

        // Note form submit (create or edit)
        const resetNoteForm = () => {
          editingNoteId = null;
          const titleEl = document.getElementById('note-title');
          const bodyEl = document.getElementById('note-body');
          const pinEl = document.getElementById('note-pinned');
          const cancelBtn = document.getElementById('cancel-edit-note-btn');
          if (titleEl) titleEl.value = '';
          if (bodyEl) bodyEl.value = '';
          if (pinEl) pinEl.checked = false;
          if (cancelBtn) cancelBtn.classList.add('hidden');
          applyLocalization();
        };

        document.getElementById('cancel-edit-note-btn')?.addEventListener('click', resetNoteForm);

        document.getElementById('note-form')?.addEventListener('submit', (e) => {
          e.preventDefault();
          const titleEl = document.getElementById('note-title');
          const bodyEl = document.getElementById('note-body');
          const pinEl = document.getElementById('note-pinned');

          const title = titleEl ? titleEl.value.trim() : '';
          const body = bodyEl ? bodyEl.value.trim() : '';
          const pinned = Boolean(pinEl && pinEl.checked);
          if (!body) return;

          if (editingNoteId) {
            state.notes = state.notes.map((n) =>
              n.id === editingNoteId ? { ...n, title, body, pinned, updatedAt: Date.now() } : n
            );
          } else {
            state.notes.push({
              id: 'nt-' + Date.now(),
              title,
              body,
              pinned,
              updatedAt: Date.now(),
            });
          }

          resetNoteForm();
          saveState();
          renderNotes();
          renderBackup();
          showToast(t('toast_note_saved'));
        });

        // Search notes
        document.getElementById('notes-search')?.addEventListener('input', renderNotes);

        // Notes list actions (pin, edit, delete)
        document.getElementById('notes-list')?.addEventListener('click', (e) => {
          const pinBtn = e.target.closest('[data-pin-note]');
          if (pinBtn) {
            const id = pinBtn.getAttribute('data-pin-note');
            state.notes = state.notes.map((n) => (n.id === id ? { ...n, pinned: !n.pinned } : n));
            saveState();
            renderNotes();
            return;
          }

          const editBtn = e.target.closest('[data-edit-note]');
          if (editBtn) {
            const id = editBtn.getAttribute('data-edit-note');
            const found = state.notes.find((n) => n.id === id);
            if (!found) return;
            editingNoteId = found.id;
            const titleEl = document.getElementById('note-title');
            const bodyEl = document.getElementById('note-body');
            const pinEl = document.getElementById('note-pinned');
            const cancelBtn = document.getElementById('cancel-edit-note-btn');
            if (titleEl) titleEl.value = found.title || '';
            if (bodyEl) bodyEl.value = found.body || '';
            if (pinEl) pinEl.checked = Boolean(found.pinned);
            if (cancelBtn) cancelBtn.classList.remove('hidden');
            applyLocalization();
            window.scrollTo({ top: 0, behavior: 'smooth' });
            return;
          }

          const delBtn = e.target.closest('[data-delete-note]');
          if (delBtn) {
            const id = delBtn.getAttribute('data-delete-note');
            if (editingNoteId === id) resetNoteForm();
            state.notes = state.notes.filter((n) => n.id !== id);
            saveState();
            renderNotes();
            renderBackup();
            showToast(t('toast_deleted'));
          }
        });

        // Translator controls
        const trFrom = document.getElementById('tr-from');
        const trTo = document.getElementById('tr-to');
        const trInput = document.getElementById('tr-input');

        trFrom?.addEventListener('change', (e) => {
          state.translator.from = e.target.value;
          saveState();
          renderTranslator();
        });

        trTo?.addEventListener('change', (e) => {
          state.translator.to = e.target.value;
          saveState();
          renderTranslator();
        });

        trInput?.addEventListener('input', (e) => {
          state.translator.input = e.target.value;
          saveState();
          renderTranslator();
        });

        document.getElementById('tr-swap-btn')?.addEventListener('click', () => {
          const prevFrom = state.translator.from;
          state.translator.from = state.translator.to;
          state.translator.to = prevFrom;
          saveState();
          renderTranslator();
        });

        document.getElementById('tr-run-btn')?.addEventListener('click', () => {
          renderTranslator();
        });

        document.getElementById('tr-clear-btn')?.addEventListener('click', () => {
          state.translator.input = '';
          if (trInput) trInput.value = '';
          saveState();
          renderTranslator();
        });

        document.getElementById('tr-copy-btn')?.addEventListener('click', () => {
          const outEl = document.getElementById('tr-output');
          const txt = outEl ? outEl.textContent.trim() : '';
          if (txt && txt !== '—') copyToClipboard(txt);
        });

        document.getElementById('quick-phrases-list')?.addEventListener('click', (e) => {
          const btn = e.target.closest('[data-quick-phrase]');
          if (!btn) return;
          const idx = parseInt(btn.getAttribute('data-quick-phrase'), 10);
          const phrase = PHRASE_BANK[idx];
          if (!phrase) return;
          const text = phrase[state.translator.from] || phrase.ar;
          state.translator.input = text;
          if (trInput) trInput.value = text;
          saveState();
          renderTranslator();
        });

        // Backup & Restore controls
        document.getElementById('export-json-btn')?.addEventListener('click', () => {
          try {
            const jsonStr = buildBackupJsonString();
            const blob = new Blob([jsonStr], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            const stamp = new Date().toISOString().slice(0, 10);
            a.href = url;
            a.download = `CHARAFI-ROYAL-BACKUP-${stamp}.json`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            showToast(t('toast_json_exported'));
          } catch (err) {
            showToast(t('toast_json_invalid'), 'error');
          }
        });

        document.getElementById('copy-json-btn')?.addEventListener('click', () => {
          copyToClipboard(buildBackupJsonString());
        });

        document.getElementById('import-json-file')?.addEventListener('change', (e) => {
          const file = e.target.files && e.target.files[0];
          if (!file) return;
          const reader = new FileReader();
          reader.onload = (ev) => {
            const content = String(ev.target.result || '');
            const ta = document.getElementById('import-json-textarea');
            if (ta) ta.value = content;
            restoreFromJsonText(content);
          };
          reader.readAsText(file);
          e.target.value = '';
        });

        document.getElementById('restore-json-btn')?.addEventListener('click', () => {
          const ta = document.getElementById('import-json-textarea');
          const raw = ta ? ta.value.trim() : '';
          restoreFromJsonText(raw);
        });

        document.getElementById('reset-demo-btn')?.addEventListener('click', () => {
          state.shifts = [];
          state.expenses = [];
          state.income = [];
          state.notes = [];
          state.activeShift = null;
          saveState();
          renderAll();
          showToast(t('toast_cleared'));
        });
      }

      // Initialize app on load
      document.addEventListener('DOMContentLoaded', () => {
        applyLocalization();
        setActiveTab(state.activeTab || 'hours');
        bindEvents();

        // Live 1-second tick for shift duration & clock
        setInterval(updateShiftTimerUI, 1000);
      });
    })();
  </script>
</body>
</html>
