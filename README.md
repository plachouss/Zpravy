# Zpravy
<!DOCTYPE html>
<html lang="cs" class="light">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>Zprávy – Světová a česká média na jednom místě</title>

    <!-- PWA & iOS Standalone Configuration -->
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Zprávy">
    <meta name="application-name" content="Zprávy">
    <meta name="theme-color" content="#F5F5F7" id="theme-color-meta">

    <!-- Custom Inline SVG Favicon & Apple Touch Icon (NYT-style serif 'Z' on #0A0A0A) -->
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Crect width='180' height='180' rx='38' fill='%230A0A0A'/%3E%3Ctext x='90' y='130' font-family='Georgia, serif' font-size='118' font-weight='bold' fill='%23FFFFFF' text-anchor='middle'%3EZ%3C/text%3E%3C/svg%3E">
    <link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Crect width='180' height='180' rx='38' fill='%230A0A0A'/%3E%3Ctext x='90' y='130' font-family='Georgia, serif' font-size='118' font-weight='bold' fill='%23FFFFFF' text-anchor='middle'%3EZ%3C/text%3E%3C/svg%3E">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Google Fonts: Playfair Display & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,600;0,700;0,800;1,500;1,600&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', '-apple-system', 'BlinkMacSystemFont', 'SF Pro Text', 'sans-serif'],
                        serif: ['Playfair Display', 'Georgia', 'Times New Roman', 'serif'],
                    },
                    colors: {
                        iosBg: '#F5F5F7',
                        iosCard: '#FFFFFF',
                        iosBgDark: '#000000',
                        iosCardDark: '#1C1C1E',
                        hairline: 'rgba(60, 60, 67, 0.14)',
                        hairlineDark: 'rgba(235, 235, 245, 0.14)',
                        ink: '#121212',
                        newsRed: '#FA233B'
                    }
                }
            }
        }
    </script>

    <style>
        /* Hide scrollbars cleanly */
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

        /* iOS Dynamic Island & Home Indicator Safe Areas */
        .pt-safe { padding-top: max(0.75rem, env(safe-area-inset-top)); }
        .pb-safe-content { padding-bottom: calc(108px + env(safe-area-inset-bottom)); }
        .pb-safe-modal { padding-bottom: max(2rem, env(safe-area-inset-bottom)); }

        /* Soft ambient gradient backdrop so Liquid Glass layers refract subtle color */
        .ambient-canvas {
            background-color: #F5F5F7;
            background-image:
                radial-gradient(at 8% 4%, rgba(250, 35, 59, 0.065) 0px, transparent 42%),
                radial-gradient(at 92% 10%, rgba(0, 122, 255, 0.07) 0px, transparent 46%),
                radial-gradient(at 50% 60%, rgba(255, 255, 255, 0.7) 0px, transparent 55%),
                radial-gradient(at 15% 95%, rgba(88, 86, 214, 0.055) 0px, transparent 45%);
            background-attachment: fixed;
        }
        .dark .ambient-canvas {
            background-color: #000000;
            background-image:
                radial-gradient(at 10% 6%, rgba(250, 35, 59, 0.13) 0px, transparent 42%),
                radial-gradient(at 90% 12%, rgba(10, 132, 255, 0.14) 0px, transparent 46%),
                radial-gradient(at 20% 90%, rgba(94, 92, 230, 0.12) 0px, transparent 45%);
            background-attachment: fixed;
        }

        /* ===== AUTHENTIC iOS 26 LIQUID GLASS ===== */
        .liquid-glass {
            background: rgba(255, 255, 255, 0.58);
            backdrop-filter: blur(28px) saturate(190%) brightness(1.05);
            -webkit-backdrop-filter: blur(28px) saturate(190%) brightness(1.05);
            border: 1px solid rgba(255, 255, 255, 0.65);
            box-shadow:
                0 8px 32px rgba(0, 0, 0, 0.08),
                inset 0 1px 0.5px rgba(255, 255, 255, 0.85),
                inset 0 -0.5px 0 rgba(0, 0, 0, 0.06);
        }
        .dark .liquid-glass {
            background: rgba(28, 28, 30, 0.62);
            border: 1px solid rgba(255, 255, 255, 0.16);
            box-shadow:
                0 12px 36px rgba(0, 0, 0, 0.55),
                inset 0 1px 0.5px rgba(255, 255, 255, 0.22),
                inset 0 -0.5px 0 rgba(0, 0, 0, 0.35);
        }

        /* Sticky Header glass */
        .liquid-header {
            background: rgba(245, 245, 247, 0.68);
            backdrop-filter: blur(28px) saturate(190%) brightness(1.04);
            -webkit-backdrop-filter: blur(28px) saturate(190%) brightness(1.04);
            border-bottom: 1px solid rgba(60, 60, 67, 0.12);
            box-shadow: inset 0 -0.5px 0 rgba(255, 255, 255, 0.6);
        }
        .dark .liquid-header {
            background: rgba(12, 12, 14, 0.68);
            border-bottom: 1px solid rgba(255, 255, 255, 0.10);
            box-shadow: inset 0 -0.5px 0 rgba(255, 255, 255, 0.06);
        }

        /* Circular & Pill Liquid Glass buttons */
        .glass-pill {
            background: rgba(255, 255, 255, 0.60);
            backdrop-filter: blur(24px) saturate(190%) brightness(1.05);
            -webkit-backdrop-filter: blur(24px) saturate(190%) brightness(1.05);
            border: 1px solid rgba(255, 255, 255, 0.72);
            box-shadow:
                0 4px 16px rgba(0, 0, 0, 0.06),
                inset 0 1px 0.5px rgba(255, 255, 255, 0.90),
                inset 0 -0.5px 0 rgba(0, 0, 0, 0.05);
            transition: transform 0.18s cubic-bezier(0.22, 1, 0.36, 1), background-color 0.2s ease, color 0.2s ease, box-shadow 0.2s ease;
        }
        .dark .glass-pill {
            background: rgba(44, 44, 46, 0.58);
            border: 1px solid rgba(255, 255, 255, 0.16);
            box-shadow:
                0 4px 18px rgba(0, 0, 0, 0.42),
                inset 0 1px 0.5px rgba(255, 255, 255, 0.20),
                inset 0 -0.5px 0 rgba(0, 0, 0, 0.30);
        }

        .glass-pill-active {
            background: rgba(18, 18, 18, 0.92);
            color: #FFFFFF;
            border: 1px solid rgba(255, 255, 255, 0.22);
            box-shadow:
                0 6px 20px rgba(0, 0, 0, 0.20),
                inset 0 1px 0.5px rgba(255, 255, 255, 0.28);
        }
        .dark .glass-pill-active {
            background: rgba(255, 255, 255, 0.94);
            color: #000000;
            border: 1px solid rgba(255, 255, 255, 0.75);
            box-shadow:
                0 6px 20px rgba(255, 255, 255, 0.18),
                inset 0 1px 0.5px rgba(255, 255, 255, 1);
        }

        /* Floating Liquid Glass Bottom Tab Bar Capsule */
        .liquid-tabbar-wrapper {
            position: fixed;
            left: 50%;
            transform: translateX(-50%);
            bottom: calc(14px + env(safe-area-inset-bottom));
            width: calc(100% - 32px);
            max-width: 448px;
            z-index: 40;
            pointer-events: none;
        }
        .liquid-tabbar {
            pointer-events: auto;
            border-radius: 9999px;
            padding: 6px;
        }
        .tab-active-pill {
            background: rgba(255, 255, 255, 0.78);
            box-shadow:
                0 4px 14px rgba(0, 0, 0, 0.08),
                inset 0 1px 0.5px rgba(255, 255, 255, 0.95),
                inset 0 -0.5px 0 rgba(0, 0, 0, 0.04);
            color: #121212;
        }
        .dark .tab-active-pill {
            background: rgba(255, 255, 255, 0.18);
            box-shadow:
                0 4px 16px rgba(0, 0, 0, 0.35),
                inset 0 1px 0.5px rgba(255, 255, 255, 0.28),
                inset 0 -0.5px 0 rgba(0, 0, 0, 0.20);
            color: #FFFFFF;
        }

        /* Classic iOS Toggle Switch */
        .ios-switch {
            position: relative;
            width: 50px;
            height: 30px;
            flex-shrink: 0;
        }
        .ios-switch input {
            opacity: 0;
            width: 0;
            height: 0;
        }
        .ios-slider {
            position: absolute;
            cursor: pointer;
            inset: 0;
            border-radius: 9999px;
            background: rgba(120, 120, 128, 0.28);
            transition: background-color 0.25s cubic-bezier(0.22, 1, 0.36, 1);
            box-shadow: inset 0 1px 2px rgba(0, 0, 0, 0.12);
        }
        .dark .ios-slider {
            background: rgba(120, 120, 128, 0.38);
        }
        .ios-slider::before {
            content: '';
            position: absolute;
            height: 26px;
            width: 26px;
            left: 2px;
            top: 2px;
            border-radius: 50%;
            background: #FFFFFF;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.22), 0 0 1px rgba(0, 0, 0, 0.08);
            transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1);
        }
        .ios-switch input:checked + .ios-slider {
            background: #34C759;
        }
        .ios-switch input:checked + .ios-slider::before {
            transform: translateX(20px);
        }

        /* Long-form NYT Typography inside Reader */
        .article-body p {
            margin-bottom: 1.2rem;
            line-height: 1.72;
            font-size: 16.5px;
        }
        .article-body h3 {
            font-family: 'Playfair Display', Georgia, serif;
            font-size: 1.32rem;
            font-weight: 700;
            margin-top: 1.75rem;
            margin-bottom: 0.7rem;
            line-height: 1.28;
        }
        .article-body blockquote {
            border-left: 3px solid #FA233B;
            padding: 0.2rem 0 0.2rem 1.05rem;
            margin: 1.5rem 0;
            font-family: 'Playfair Display', Georgia, serif;
            font-style: italic;
            font-size: 1.12rem;
            line-height: 1.58;
        }

        /* Smooth fade-up */
        @keyframes fadeUp {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-fade-up { animation: fadeUp 0.3s cubic-bezier(0.22, 1, 0.36, 1) forwards; }
    </style>
</head>
<body class="bg-stone-200 dark:bg-black text-ink dark:text-white font-sans antialiased transition-colors duration-200">

    <!-- Mobile-First App Shell -->
    <div id="app" class="max-w-lg mx-auto min-h-screen flex flex-col relative ambient-canvas shadow-2xl">

        <!-- Sticky Liquid Glass Header -->
        <header class="sticky top-0 z-30 liquid-header pt-safe">
            <div class="px-5 pt-2 pb-2.5">
                <div class="flex items-center justify-between gap-2">
                    <!-- Search Toggle Circular Glass Button -->
                    <button id="search-toggle" aria-label="Vyhledávání" class="w-9 h-9 rounded-full glass-pill flex items-center justify-center text-stone-800 dark:text-stone-100 active:scale-95">
                        <svg class="w-[17px] h-[17px]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z"/>
                        </svg>
                    </button>

                    <!-- NYT Masthead Logo -->
                    <div class="text-center flex-1">
                        <h1 class="font-serif text-[34px] leading-none font-extrabold tracking-tight text-ink dark:text-white">
                            Zprávy
                        </h1>
                    </div>

                    <!-- Dark Mode Toggle Circular Glass Button -->
                    <button id="theme-toggle" aria-label="Přepnout režim" class="w-9 h-9 rounded-full glass-pill flex items-center justify-center text-stone-800 dark:text-stone-100 active:scale-95">
                        <svg class="w-[17px] h-[17px] hidden dark:block" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"/>
                        </svg>
                        <svg class="w-[17px] h-[17px] block dark:hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"/>
                        </svg>
                    </button>
                </div>

                <!-- Date & Subtitle Hairline -->
                <div class="mt-2.5 pt-1.5 border-t border-hairline dark:border-hairlineDark flex flex-wrap items-center justify-between gap-x-2 gap-y-0.5 text-[10px] font-semibold uppercase tracking-[0.07em] text-stone-500 dark:text-stone-400">
                    <span id="current-date">Neděle, 27. prosince 2026</span>
                    <span>Světová a česká média na jednom místě</span>
                </div>
            </div>

            <!-- Collapsible Liquid Glass Search Panel -->
            <div id="search-panel" class="hidden px-5 pb-2.5">
                <div class="relative">
                    <svg class="w-4 h-4 text-stone-500 dark:text-stone-400 absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z"/>
                    </svg>
                    <input
                        id="search-input"
                        type="search"
                        placeholder="Hledat zprávy, témata nebo média..."
                        class="w-full pl-10 pr-4 py-2 rounded-full glass-pill text-sm placeholder-stone-500 dark:placeholder-stone-400 focus:outline-none focus:ring-2 focus:ring-stone-400/50 dark:focus:ring-stone-500/50"
                    >
                </div>
            </div>

            <!-- Horizontally Scrollable Glass Category Pills -->
            <div id="category-bar" class="flex gap-2 overflow-x-auto no-scrollbar px-5 pb-3 pt-0.5">
                <!-- Populated by JS -->
            </div>
        </header>

        <!-- Main Editorial Content -->
        <main class="flex-1 px-5 pt-4 pb-safe-content">
            <!-- Section Header (Saved view) -->
            <div id="view-header" class="hidden flex items-center justify-between mb-4 pb-2 border-b border-hairline dark:border-hairlineDark">
                <h2 id="view-title" class="font-serif text-2xl font-bold tracking-tight"></h2>
                <span id="view-count" class="text-xs font-medium text-stone-500 dark:text-stone-400"></span>
            </div>

            <!-- Feed Container -->
            <div id="news-container"></div>

            <!-- Sources View -->
            <div id="sources-view" class="hidden animate-fade-up">
                <div class="mb-4">
                    <h2 class="font-serif text-[26px] font-bold tracking-tight mb-1">Vaše zdroje</h2>
                    <p class="text-sm text-stone-500 dark:text-stone-400 leading-relaxed">Zapněte nebo vypněte česká a světová média, která chcete sledovat. Změny se okamžitě uloží.</p>
                </div>

                <!-- Add to iPhone Home Screen Card -->
                <div class="mb-5 p-4 rounded-3xl liquid-glass flex items-center gap-4">
                    <div class="w-14 h-14 shrink-0 rounded-[14px] bg-[#0A0A0A] text-white flex items-center justify-center shadow-lg border border-white/15">
                        <span class="font-serif text-[32px] font-bold leading-none">Z</span>
                    </div>
                    <div class="text-xs leading-relaxed text-stone-700 dark:text-stone-300">
                        <div class="font-semibold text-[13px] text-ink dark:text-white mb-0.5">Přidat aplikaci na plochu iPhonu</div>
                        Otevřete v <strong>Safari</strong> → klepněte na <strong>Sdílet</strong> → <strong>Přidat na plochu</strong>.
                    </div>
                </div>

                <!-- Media Toggle List -->
                <div id="sources-list" class="rounded-3xl liquid-glass px-4 divide-y divide-hairline dark:divide-hairlineDark">
                    <!-- Populated by JS -->
                </div>
            </div>

            <!-- Empty State -->
            <div id="empty-state" class="hidden text-center py-20 px-6">
                <p class="font-serif text-xl font-semibold mb-1.5" id="empty-title">Žádné články nenalezeny</p>
                <p class="text-sm text-stone-500 dark:text-stone-400" id="empty-desc">Zkuste změnit filtr kategorií, vyhledávání nebo povolit více zdrojů.</p>
            </div>
        </main>

        <!-- Floating iOS 26 Liquid Glass Capsule Tab Bar (EXACTLY 3 TABS) -->
        <div class="liquid-tabbar-wrapper">
            <nav class="liquid-glass liquid-tabbar">
                <div class="grid grid-cols-3 gap-1 items-center">
                    <button data-tab="feed" class="tab-btn tab-active-pill flex flex-col items-center justify-center gap-0.5 py-2 rounded-full transition-all duration-200 active:scale-95">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M19 20H5a2 2 0 01-2-2V6a2 2 0 012-2h10a2 2 0 012 2v1m2 13a2 2 0 01-2-2V7m2 13a2 2 0 002-2V9a2 2 0 00-2-2h-2m-4-3H9M7 16h6M7 8h6v4H7V8z"/>
                        </svg>
                        <span class="text-[10.5px] font-semibold">Přehled</span>
                    </button>
                    <button data-tab="saved" class="tab-btn relative flex flex-col items-center justify-center gap-0.5 py-2 rounded-full text-stone-500 dark:text-stone-400 transition-all duration-200 active:scale-95">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M5 5a2 2 0 012-2h10a2 2 0 012 2v16l-7-3.5L5 21V5z"/>
                        </svg>
                        <span id="saved-badge" class="hidden absolute top-1 right-6 min-w-[17px] h-[17px] px-1 rounded-full bg-newsRed text-white text-[9.5px] font-bold flex items-center justify-center shadow">0</span>
                        <span class="text-[10.5px] font-semibold">Uložené</span>
                    </button>
                    <button data-tab="sources" class="tab-btn flex flex-col items-center justify-center gap-0.5 py-2 rounded-full text-stone-500 dark:text-stone-400 transition-all duration-200 active:scale-95">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4"/>
                        </svg>
                        <span class="text-[10.5px] font-semibold">Zdroje</span>
                    </button>
                </div>
            </nav>
        </div>

        <!-- Full-Article Reader Modal with Floating Liquid Glass Top Bar -->
        <div id="article-modal" class="fixed inset-0 z-50 hidden">
            <div id="article-backdrop" class="absolute inset-0 bg-black/50 backdrop-blur-sm"></div>
            <div class="absolute inset-x-0 bottom-0 max-w-lg mx-auto bg-iosCard dark:bg-iosCardDark rounded-t-[30px] max-h-[95vh] flex flex-col shadow-2xl overflow-hidden animate-fade-up border-t border-white/25">
                <!-- Floating Liquid Glass Modal Top Bar -->
                <div class="flex items-center justify-between px-4 py-3 liquid-header sticky top-0 z-20">
                    <span id="modal-source-top" class="text-[11px] font-bold uppercase tracking-wider text-stone-600 dark:text-stone-300 truncate pr-2"></span>
                    <div class="flex items-center gap-2 shrink-0">
                        <button id="modal-share-btn" class="w-9 h-9 rounded-full glass-pill flex items-center justify-center text-stone-800 dark:text-stone-100 active:scale-95" aria-label="Sdílet">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"/>
                            </svg>
                        </button>
                        <button id="modal-save-btn" class="w-9 h-9 rounded-full glass-pill flex items-center justify-center text-stone-800 dark:text-stone-100 active:scale-95" aria-label="Uložit článek">
                            <svg id="modal-save-icon" class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M5 5a2 2 0 012-2h10a2 2 0 012 2v16l-7-3.5L5 21V5z"/>
                            </svg>
                        </button>
                        <button id="close-article-modal" class="w-9 h-9 rounded-full glass-pill flex items-center justify-center text-stone-800 dark:text-stone-100 active:scale-95" aria-label="Zavřít">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                            </svg>
                        </button>
                    </div>
                </div>

                <!-- Scrollable Full Article Body -->
                <div class="overflow-y-auto pb-safe-modal">
                    <img id="modal-image" src="" alt="" class="w-full h-60 object-cover bg-stone-200 dark:bg-stone-800">
                    <div class="px-5 pt-5">
                        <div class="flex flex-wrap items-center gap-2 text-xs font-semibold uppercase tracking-wider text-newsRed mb-2.5">
                            <span id="modal-category"></span>
                            <span class="text-stone-300 dark:text-stone-600">•</span>
                            <span id="modal-time" class="text-stone-500 dark:text-stone-400 font-medium normal-case tracking-normal"></span>
                            <span class="text-stone-300 dark:text-stone-600">•</span>
                            <span id="modal-readtime" class="text-stone-500 dark:text-stone-400 font-medium normal-case tracking-normal"></span>
                        </div>

                        <h2 id="modal-title" class="font-serif text-[27px] leading-[1.18] font-bold tracking-tight mb-3 text-ink dark:text-white"></h2>

                        <p id="modal-perex" class="text-[16.5px] leading-relaxed text-stone-600 dark:text-stone-300 mb-3 font-serif italic"></p>

                        <div id="modal-author" class="text-xs font-medium text-stone-500 dark:text-stone-400 mb-4"></div>

                        <!-- AI Translation note for foreign sources -->
                        <div id="modal-foreign-note" class="hidden mb-5 px-3.5 py-2.5 rounded-2xl liquid-glass text-xs leading-relaxed text-stone-700 dark:text-stone-300"></div>

                        <div class="border-t border-hairline dark:border-hairlineDark pt-5">
                            <div id="modal-full-content" class="article-body text-stone-800 dark:text-stone-200"></div>
                        </div>

                        <!-- Bottom Actions -->
                        <div class="mt-6 pt-5 border-t border-hairline dark:border-hairlineDark flex items-center gap-3">
                            <a id="modal-url" href="#" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-3 rounded-full bg-ink dark:bg-white text-white dark:text-ink font-semibold text-sm active:scale-[0.98] transition shadow-md">
                                Původní zdroj
                            </a>
                            <button id="modal-read-btn" class="px-5 py-3 rounded-full glass-pill text-sm font-semibold active:scale-[0.98]">
                                Označit jako přečtené
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Liquid Glass Toast -->
        <div id="toast" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 px-4 py-2 rounded-full liquid-glass text-ink dark:text-white text-xs font-semibold pointer-events-none opacity-0 transition-opacity duration-200 whitespace-nowrap"></div>
    </div>

    <script>
        const CATEGORIES = ['Vše', 'Svět', 'Česko', 'Ekonomika', 'Tech', 'Hry'];

        const CATEGORY_FALLBACK = {
            'Česko': 'https://images.unsplash.com/photo-1519677100203-a0e668c92439?auto=format&fit=crop&w=1000&q=80',
            'Svět': 'https://images.unsplash.com/photo-1451187580459-43490279c0fa?auto=format&fit=crop&w=1000&q=80',
            'Ekonomika': 'https://images.unsplash.com/photo-1611974789855-9c2a0a7236a3?auto=format&fit=crop&w=1000&q=80',
            'Tech': 'https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=1000&q=80',
            'Hry': 'https://images.unsplash.com/photo-1542751371-adc38448a05e?auto=format&fit=crop&w=1000&q=80'
        };

        const SOURCES_LIST = [
            { name: 'The New York Times', region: 'USA · Svět' },
            { name: 'CNN Prima NEWS', region: 'Domácí · Česko' },
            { name: 'Novinky.cz', region: 'Zpravodajství · Česko' },
            { name: 'Seznam Zprávy', region: 'Byznys a Česko' },
            { name: 'Indian - herní magazín', region: 'Videohry · Hry' },
            { name: 'Reuters', region: 'Agentura · Svět / Ekonomika' },
            { name: 'BBC News', region: 'Velká Británie · Tech' }
        ];

        const INITIAL_NEWS = [
            {
                id: 'nyt-1',
                source: 'The New York Times',
                author: 'Redakce The New York Times',
                category: 'Svět',
                time: 'před 14 min',
                readTime: '5 min čtení',
                isForeign: true,
                foreignNote: 'AI překlad a redakční shrnutí z původního článku deníku The New York Times (anglický originál).',
                title: 'Evropa schválila průlomovou dohodu o bateriových úložištích, má stabilizovat ceny elektřiny',
                perex: 'Členské státy Evropské unie se shodly na radikálním zrychlení povolování velkokapacitních bateriových parků. Cílem je efektivněji využívat levnou elektřinu z větru a slunce.',
                image: 'https://images.unsplash.com/photo-1466611653911-95081537e5b7?auto=format&fit=crop&w=1200&q=85',
                url: 'https://www.nytimes.com',
                content: `
                    <p>Evropští ministři energetiky schválili balíček opatření, který odstraňuje hlavní byrokratickou překážku v rozvoji obnovitelných zdrojů. Velkokapacitní bateriová úložiště budou nově posuzována jako projekty převažujícího veřejného zájmu, což zkrátí schvalovací procesy ze tří let na necelých dvanáct měsíců.</p>
                    <p>Dosud se evropské rozvodné sítě potýkaly s paradoxem: během slunečných a větrných dnů vznikaly obrovské přebytky elektřiny, které někdy srážely velkoobchodní ceny do záporných hodnot, zatímco večer po západu slunce musely být spouštěny drahé plynové elektrárny.</p>
                    <h3>Miliardové investice i pro střední Evropu</h3>
                    <p>První vlna zvýhodněného financování z modernizačních fondů zamíří také do střední a východní Evropy, včetně České republiky. Energetické firmy už nyní připravují projekty o celkovém výkonu stovek megawattů v okolí stávajících rozvoden.</p>
                    <blockquote>„Bez ukládání energie zůstává zelená transformace nedokončená. Baterie jsou pojistkou stability sítě i cestou k předvídatelnějším účtům pro domácnosti a průmysl,“ zní ze společného prohlášení ministrů.</blockquote>
                    <p>Analytici předpokládají, že širší nasazení úložišť sníží extrémní výkyvy na energetických burzách během příštích tří až pěti let a posílí odolnost evropské infrastruktury.</p>
                `
            },
            {
                id: 'cnn-prima-1',
                source: 'CNN Prima NEWS',
                author: 'Redakce CNN Prima NEWS',
                category: 'Česko',
                time: 'před 28 min',
                readTime: '4 min čtení',
                isForeign: false,
                title: 'Ceny energií pro české domácnosti se ustálily, dodavatelé lákají na nové fixace',
                perex: 'Po turbulentních letech přichází na energetický trh klidnější období. Odborníci radí, kdy se vyplatí cenu zafixovat a na co si dát ve smlouvách pozor.',
                image: 'https://images.unsplash.com/photo-1473341304170-971dccb5ac1e?auto=format&fit=crop&w=1000&q=85',
                url: 'https://cnn.iprima.cz',
                content: `
                    <p>České domácnosti i menší podniky zažívají po dlouhé době příznivější situaci na trhu s elektřinou a plynem. Velcí dodavatelé začali v posledních týdnech aktualizovat své ceníky a v mnoha případech nabízejí fixace na jeden až dva roky za nejnižší ceny od začátku energetické krize.</p>
                    <p>Podle údajů energetických burz přispěly k poklesu především nadprůměrně naplněné evropské zásobníky plynu a vyšší výroba elektřiny z obnovitelných zdrojů.</p>
                    <h3>Jak vybrat správný tarif bez skrytých poplatků</h3>
                    <p>Odborníci doporučují nesledovat pouze cenu za silovou elektřinu, ale také výši stálého měsíčního poplatku a smluvní podmínky při předčasném ukončení. Kratší jednoletá fixace podle nich dává domácnostem jistotu přes zimu i prostor reagovat na případný další pokles cen.</p>
                    <blockquote>„Zákazník by si měl vždy porovnat celkovou roční cenu podle své reálné spotřeby. Rozdíl mezi nevýhodným produktem a dobře zvolenou fixací může dělat i několik tisíc korun ročně,“ uvedl analytik pro CNN Prima NEWS.</blockquote>
                    <p>Pokud smlouva končí v následujících měsících, vyplatí se začít srovnávat nabídky alespoň osm týdnů před vypršením stávajícího závazku.</p>
                `
            },
            {
                id: 'indian-1',
                source: 'Indian - herní magazín',
                author: 'Redakce Indian',
                category: 'Hry',
                time: 'před 39 min',
                readTime: '5 min čtení',
                isForeign: false,
                title: 'Herní průmysl vstupuje do nové éry: co čekat od nejočekávanějších titulů a příštích konzolí',
                perex: 'Velká studia se vracejí k masivním příběhovým světům, umělá inteligence mění chování postav a vývojáři ladí hry pro budoucí generaci hardwaru.',
                image: 'https://images.unsplash.com/photo-1542751371-adc38448a05e?auto=format&fit=crop&w=1000&q=85',
                url: 'https://indian-tv.cz',
                content: `
                    <p>Svět videoher má před sebou mimořádně nabité období. Největší vydavatelé hlásí návrat ambiciózních singleplayerových projektů, které mají posunout hranice vizuálního zpracování i vyprávění. Hráči se zároveň čím dál častěji ptají, jakým směrem se vydá další generace herních konzolí.</p>
                    <p>Vývojáři se už nesoustředí pouze na vyšší rozlišení nebo počet snímků za sekundu. Hlavním tématem posledních měsíců je přirozenější fyzika prostředí, bleskové načítání obrovských map bez skrytých obrazovek a především chytřejší nehratelné postavy, které přirozeně reagují na rozhodnutí hráče.</p>
                    <h3>Indie scéna jako motor kreativity</h3>
                    <p>Zatímco AAA produkce spoléhají na osvědčené značky a obří rozpočty, nezávislé týmy dál dokazují, že silný nápad dokáže konkurovat i stamilionovým projektům. Menší české i zahraniční hry pravidelně obsazují přední příčky v prodejních žebříčcích.</p>
                    <blockquote>„Hráči jsou dnes náročnější než kdy dřív. Nestačí jim jen hezká grafika — chtějí svět, který žije vlastním životem a respektuje jejich čas,“ zaznělo v redakčním komentáři magazínu Indian.</blockquote>
                    <p>V nadcházejících týdnech se očekává série velkých vývojářských prezentací, které odhalí přesná data vydání dlouho očekávaných pokračování i zcela nových značek.</p>
                `
            },
            {
                id: 'novinky-1',
                source: 'Novinky.cz',
                author: 'Redakce Novinky.cz',
                category: 'Česko',
                time: 'před 52 min',
                readTime: '4 min čtení',
                isForeign: false,
                title: 'Česko urychluje přípravu vysokorychlostních tratí: první úseky uleví přetíženým koridorům',
                perex: 'Správa železnic pokročila s výkupy pozemků a projektovou dokumentací pro páteřní síť rychlovlaků. Z Brna do Prahy se v budoucnu dostaneme za hodinu.',
                image: 'https://images.unsplash.com/photo-1474487548417-781cb71495f3?auto=format&fit=crop&w=1000&q=85',
                url: 'https://www.novinky.cz',
                content: `
                    <p>Příprava českých vysokorychlostních tratí se posunula do další fáze. Na několika klíčových úsecích v Polabí a na jižní Moravě už probíhají podrobné geologické průzkumy i jednání s obcemi o konečné podobě protihlukových opatření a napojení na regionální dopravu.</p>
                    <p>Hlavním cílem projektu je oddělit rychlou osobní dopravu od pomalejších nákladních vlaků. Současné hlavní koridory totiž pracují na hranici své kapacity a každá mimořádná událost způsobuje zpoždění napříč celou sítí.</p>
                    <h3>Nové terminály na okraji měst</h3>
                    <p>Součástí plánů je také výstavba moderních přestupních terminálů, například u dálnic a krajských metropolí. Cestující by zde mohli jednoduše přesednout z auta nebo regionálního vlaku přímo na soupravu jedoucí rychlostí až 320 kilometrů za hodinu.</p>
                    <blockquote>„Vysokorychlostní železnice není jen o rychlosti, ale o tom, aby se celá země lépe propojila s Berlínem a Vídní,“ uvedl zástupce projektového týmu.</blockquote>
                    <p>Stát počítá s tím, že významnou část nákladů pomohou pokrýt evropské dopravní fondy.</p>
                `
            },
            {
                id: 'seznam-1',
                source: 'Seznam Zprávy',
                author: 'Byznys redakce Seznam Zpráv',
                category: 'Ekonomika',
                time: 'před 1 hod',
                readTime: '4 min čtení',
                isForeign: false,
                title: 'Český trh práce se mění: hybridní režim a práce na dálku se stávají novým standardem',
                perex: 'Více než polovina kancelářských profesí v Česku dnes nabízí kombinaci kanceláře a home office. Firmy tak bojují o talenty v době rekordně nízké nezaměstnanosti.',
                image: 'https://images.unsplash.com/photo-1611974789855-9c2a0a7236a3?auto=format&fit=crop&w=1000&q=85',
                url: 'https://www.seznamzpravy.cz',
                content: `
                    <p>Český trh práce prochází tichou, ale zásadní proměnou. Zatímco ještě před několika lety byl home office výsadou technologických firem a mezinárodních korporací, dnes patří flexibilní pracovní režim k nejčastěji poptávaným benefitům napříč celým trhem.</p>
                    <p>Personalisté potvrzují, že uchazeči se při pohovorech stále častěji ptají nejen na mzdu, ale i na možnost pracovat část týdne z domova. Firmy, které trvají na stoprocentní přítomnosti v kanceláři, tak mají znatelně menší počet relevantních odpovědí na inzeráty.</p>
                    <h3>Stabilizace inflace a návrat investic</h3>
                    <p>Současně ekonomové sledují pozvolné oživení domácí poptávky. S inflací stabilizovanou poblíž dvouprocentního cíle se firmy znovu pouštějí do náborů i dlouhodobých projektů v oblasti automatizace a digitalizace.</p>
                    <blockquote>„Flexibilita už není dočasný bonus, ale základní parametr konkurenceschopnosti zaměstnavatele,“ uvádí analýza portálu Seznam Zprávy.</blockquote>
                    <p>Odborníci předpokládají, že hybridní model dvou až tří dnů v kanceláři a zbytku týdne na dálku zůstane v Česku dlouhodobým standardem.</p>
                `
            },
            {
                id: 'reuters-1',
                source: 'Reuters',
                author: 'Ekonomická redakce Reuters',
                category: 'Ekonomika',
                time: 'před 2 hod',
                readTime: '4 min čtení',
                isForeign: true,
                foreignNote: 'AI překlad a redakční shrnutí z původní zprávy agentury Reuters (anglický originál).',
                title: 'Světové akciové trhy posilují díky silné poptávce po čipech nové generace pro datová centra',
                perex: 'Hlavní evropské i americké indexy uzavřely obchodování v zelených číslech poté, co výrobci polovodičů zvýšili svůj výhled na příští čtvrtletí.',
                image: 'https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format&fit=crop&w=1000&q=85',
                url: 'https://www.reuters.com',
                content: `
                    <p>Globální investoři znovu zaměřili pozornost na technologický sektor. Akcie předních výrobců polovodičů a firem dodávajících infrastrukturu pro umělou inteligenci si připsaly výrazné zisky poté, co několik klíčových hráčů oznámilo vyšší objem předobjednávek, než trh očekával.</p>
                    <p>Analytici upozorňují, že současný růst je tažen především snahou firem snížit energetickou náročnost svých výpočetních center pomocí efektivnějších čipů.</p>
                    <h3>Optimismus se přelil i do Evropy</h3>
                    <p>Pozitivní nálada na Wall Street se odrazila také na frankfurtské a londýnské burze, kde posilovaly jak technologické, tak průmyslové tituly napojené na automatizaci výroby.</p>
                    <blockquote>„Poptávka po výpočetním výkonu zůstává strukturálně silná a investice do modernizace datových center nepolevují,“ shrnula situaci agentura Reuters.</blockquote>
                `
            },
            {
                id: 'bbc-1',
                source: 'BBC News',
                author: 'Technologická redakce BBC News',
                category: 'Tech',
                time: 'před 3 hod',
                readTime: '5 min čtení',
                isForeign: true,
                foreignNote: 'AI překlad a redakční shrnutí z původního technologického článku BBC News (anglický originál).',
                title: 'Výrobci smartphonů sází na lokální AI: zpracování zpráv a úkolů přímo v čipu bez cloudu',
                perex: 'Nová generace mobilních procesorů zvládne pokročilé jazykové modely bez nutnosti odesílat data na vzdálené servery. Klíčem je vyšší soukromí a nižší spotřeba.',
                image: 'https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=1000&q=85',
                url: 'https://www.bbc.com/news',
                content: `
                    <p>Technologický průmysl mění strategii. Místo neustálého zvětšování vzdálených datových center se přední výrobci telefonů a procesorů soustředí na to, aby složité úkoly umělé inteligence dokázalo zvládnout samotné zařízení v kapse uživatele.</p>
                    <p>Podle BBC News umožní chystané mobilní čipy provozovat jazykové modely o miliardách parametrů přímo v lokální paměti telefonu. To znamená okamžité odpovědi bez čekání na odezvu sítě a plnou funkčnost i bez připojení k internetu.</p>
                    <h3>Soukromí jako hlavní konkurenční výhoda</h3>
                    <p>Pro běžné uživatele přináší tento posun zásadní benefit: osobní e-maily, zprávy, poznámky ani hlasové nahrávky nemusí opouštět zařízení. Každodenní funkce, jako je automatické shrnutí dlouhého článku nebo vyhledávání ve fotografiích, probíhají pod plnou kontrolou majitele telefonu.</p>
                    <blockquote>„Budoucnost osobní AI není jen v tom, jak chytrý je model, ale také v tom, jak spolehlivě dokáže chránit soukromá data člověka, který ho používá,“ uvedl jeden z analytiků oslovených BBC.</blockquote>
                `
            }
        ];

        // Persistent State
        const state = {
            news: [...INITIAL_NEWS],
            savedIds: new Set(JSON.parse(localStorage.getItem('zpravy_saved_ids') || '[]')),
            readIds: new Set(JSON.parse(localStorage.getItem('zpravy_read_ids') || '[]')),
            disabledSources: new Set(JSON.parse(localStorage.getItem('zpravy_disabled_sources') || '[]')),
            activeCategory: 'Vše',
            activeTab: 'feed',
            searchQuery: '',
            currentModalId: null
        };

        // Toast Helper
        let toastTimer;
        function showToast(msg) {
            const el = document.getElementById('toast');
            el.textContent = msg;
            el.classList.remove('opacity-0');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => el.classList.add('opacity-0'), 1800);
        }

        // Format Czech Date
        function updateDate() {
            const now = new Date();
            const opts = { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' };
            const formatted = now.toLocaleDateString('cs-CZ', opts);
            document.getElementById('current-date').textContent = formatted.charAt(0).toUpperCase() + formatted.slice(1);
        }

        // Render Category Glass Pills
        function renderCategories() {
            const bar = document.getElementById('category-bar');
            bar.innerHTML = CATEGORIES.map(cat => {
                const active = state.activeCategory === cat;
                return `
                    <button
                        data-cat="${cat}"
                        class="cat-btn shrink-0 px-3.5 py-1.5 rounded-full text-[12px] font-semibold tracking-wide active:scale-95 ${
                            active ? 'glass-pill-active' : 'glass-pill text-stone-700 dark:text-stone-200'
                        }"
                    >
                        ${cat}
                    </button>
                `;
            }).join('');

            bar.querySelectorAll('.cat-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    state.activeCategory = btn.dataset.cat;
                    renderCategories();
                    renderView();
                });
            });
        }

        // Render Sources with iOS Toggle Switches
        function renderSources() {
            const list = document.getElementById('sources-list');
            list.innerHTML = SOURCES_LIST.map(src => {
                const enabled = !state.disabledSources.has(src.name);
                return `
                    <div class="flex items-center justify-between py-3.5 gap-3">
                        <div class="min-w-0">
                            <div class="font-serif text-[17px] font-bold leading-snug truncate">${src.name}</div>
                            <div class="text-xs text-stone-500 dark:text-stone-400">${src.region}</div>
                        </div>
                        <label class="ios-switch" aria-label="Přepnout zdroj ${src.name}">
                            <input
                                type="checkbox"
                                data-source="${src.name}"
                                ${enabled ? 'checked' : ''}
                                class="source-check"
                            >
                            <span class="ios-slider"></span>
                        </label>
                    </div>
                `;
            }).join('');

            list.querySelectorAll('.source-check').forEach(input => {
                input.addEventListener('change', e => {
                    const name = e.target.dataset.source;
                    if (e.target.checked) state.disabledSources.delete(name);
                    else state.disabledSources.add(name);
                    localStorage.setItem('zpravy_disabled_sources', JSON.stringify([...state.disabledSources]));
                    showToast(e.target.checked ? `${name} zapnuto` : `${name} vypnuto`);
                });
            });
        }

        // Main View Renderer
        function renderView() {
            const container = document.getElementById('news-container');
            const sourcesView = document.getElementById('sources-view');
            const emptyState = document.getElementById('empty-state');
            const viewHeader = document.getElementById('view-header');
            const categoryBar = document.getElementById('category-bar');
            const searchToggle = document.getElementById('search-toggle');
            const searchPanel = document.getElementById('search-panel');
            const savedBadge = document.getElementById('saved-badge');

            if (state.savedIds.size > 0) {
                savedBadge.textContent = state.savedIds.size;
                savedBadge.classList.remove('hidden');
            } else {
                savedBadge.classList.add('hidden');
            }

            if (state.activeTab === 'sources') {
                container.innerHTML = '';
                emptyState.classList.add('hidden');
                viewHeader.classList.add('hidden');
                categoryBar.classList.add('hidden');
                searchPanel.classList.add('hidden');
                searchToggle.classList.add('opacity-40', 'pointer-events-none');
                sourcesView.classList.remove('hidden');
                renderSources();
                return;
            }

            sourcesView.classList.add('hidden');
            searchToggle.classList.remove('opacity-40', 'pointer-events-none');
            categoryBar.classList.toggle('hidden', state.activeTab !== 'feed');

            const q = state.searchQuery.trim().toLowerCase();
            const filtered = state.news.filter(item => {
                if (state.activeTab === 'saved' && !state.savedIds.has(item.id)) return false;
                if (state.activeTab === 'feed' && state.disabledSources.has(item.source)) return false;
                if (state.activeTab === 'feed' && state.activeCategory !== 'Vše' && item.category !== state.activeCategory) return false;
                if (q) {
                    const hay = `${item.title} ${item.perex || ''} ${item.source} ${item.category} ${item.content || ''}`.toLowerCase();
                    if (!hay.includes(q)) return false;
                }
                return true;
            });

            if (state.activeTab === 'saved') {
                viewHeader.classList.remove('hidden');
                document.getElementById('view-title').textContent = 'Uložené články';
                document.getElementById('view-count').textContent = `${filtered.length} ${filtered.length === 1 ? 'článek' : filtered.length >= 2 && filtered.length <= 4 ? 'články' : 'článků'}`;
            } else {
                viewHeader.classList.add('hidden');
            }

            if (filtered.length === 0) {
                container.innerHTML = '';
                emptyState.classList.remove('hidden');
                document.getElementById('empty-title').textContent = state.activeTab === 'saved' ? 'Zatím žádné uložené články' : 'Žádné články nenalezeny';
                document.getElementById('empty-desc').textContent = state.activeTab === 'saved'
                    ? 'Otevřete libovolnou zprávu a klepněte na ikonu záložky.'
                    : 'Zkuste upravit hledání nebo zapnout více médií v záložce Zdroje.';
                return;
            }

            emptyState.classList.add('hidden');

            const [hero, ...rest] = filtered;
            const isHeroRead = state.readIds.has(hero.id);
            const isHeroSaved = state.savedIds.has(hero.id);

            let html = `
                <!-- Hero Story Card -->
                <article data-id="${hero.id}" class="news-item cursor-pointer pb-5 border-b border-hairline dark:border-hairlineDark animate-fade-up ${isHeroRead ? 'opacity-60' : ''}">
                    <div class="relative rounded-3xl overflow-hidden mb-3.5 bg-stone-200 dark:bg-stone-800 shadow-lg">
                        <img
                            src="${hero.image}"
                            alt="${hero.title}"
                            onerror="this.src='${CATEGORY_FALLBACK[hero.category] || CATEGORY_FALLBACK['Svět']}'"
                            class="w-full h-56 object-cover transition duration-300 hover:scale-[1.02]"
                        >
                        <span class="absolute top-3 left-3 px-2.5 py-1 rounded-full bg-newsRed/95 backdrop-blur text-white text-[10px] font-bold uppercase tracking-wider shadow">
                            ${hero.category}
                        </span>
                    </div>
                    <div class="flex items-center justify-between gap-2 mb-1.5">
                        <div class="text-[11px] font-bold uppercase tracking-wider text-stone-600 dark:text-stone-400">
                            ${hero.source} <span class="font-normal text-stone-400 mx-1">·</span> <span class="font-medium normal-case tracking-normal">${hero.time} · ${hero.readTime}</span>
                        </div>
                        ${isHeroSaved ? `<span class="text-newsRed text-[11px] font-bold">● Uloženo</span>` : ''}
                    </div>
                    <h2 class="font-serif text-[25px] leading-[1.18] font-bold tracking-tight mb-2 text-ink dark:text-white">
                        ${hero.title}
                    </h2>
                    <p class="text-[14.5px] leading-relaxed text-stone-600 dark:text-stone-300">
                        ${hero.perex}
                    </p>
                </article>
            `;

            if (rest.length > 0) {
                html += `<div class="divide-y divide-hairline dark:divide-hairlineDark">`;
                html += rest.map(item => {
                    const isRead = state.readIds.has(item.id);
                    const isSaved = state.savedIds.has(item.id);
                    return `
                        <article data-id="${item.id}" class="news-item cursor-pointer py-4 flex items-start gap-4 active:opacity-70 transition ${isRead ? 'opacity-60' : ''}">
                            <div class="flex-1 min-w-0">
                                <div class="flex items-center gap-1.5 text-[10.5px] font-bold uppercase tracking-wider text-stone-500 dark:text-stone-400 mb-1">
                                    <span class="truncate">${item.source}</span>
                                    <span>·</span>
                                    <span class="font-medium normal-case tracking-normal shrink-0">${item.time}</span>
                                </div>
                                <h3 class="font-serif text-[17.5px] leading-[1.25] font-bold text-ink dark:text-white mb-1.5">
                                    ${item.title}
                                </h3>
                                <div class="flex items-center flex-wrap gap-2 text-[11px] font-medium text-stone-500 dark:text-stone-400">
                                    <span class="text-newsRed font-semibold">${item.category}</span>
                                    <span>· ${item.readTime}</span>
                                    ${isRead ? `<span>• Přečteno</span>` : ''}
                                    ${isSaved ? `<span class="text-ink dark:text-white">• Uloženo</span>` : ''}
                                </div>
                            </div>
                            <div class="w-[92px] h-[92px] shrink-0 rounded-2xl overflow-hidden bg-stone-200 dark:bg-stone-800 shadow-sm">
                                <img
                                    src="${item.image}"
                                    alt="${item.title}"
                                    onerror="this.src='${CATEGORY_FALLBACK[item.category] || CATEGORY_FALLBACK['Svět']}'"
                                    class="w-full h-full object-cover"
                                >
                            </div>
                        </article>
                    `;
                }).join('');
                html += `</div>`;
            }

            container.innerHTML = html;

            container.querySelectorAll('.news-item').forEach(el => {
                el.addEventListener('click', () => openArticleModal(el.dataset.id));
            });
        }

        // Reader Modal
        function openArticleModal(id) {
            const item = state.news.find(n => n.id === id);
            if (!item) return;
            state.currentModalId = id;

            document.getElementById('modal-source-top').textContent = item.source;
            const img = document.getElementById('modal-image');
            img.src = item.image || CATEGORY_FALLBACK[item.category] || CATEGORY_FALLBACK['Svět'];
            img.onerror = () => { img.src = CATEGORY_FALLBACK[item.category] || CATEGORY_FALLBACK['Svět']; };

            document.getElementById('modal-category').textContent = item.category;
            document.getElementById('modal-time').textContent = item.time;
            document.getElementById('modal-readtime').textContent = item.readTime;
            document.getElementById('modal-title').textContent = item.title;
            document.getElementById('modal-perex').textContent = item.perex;
            document.getElementById('modal-author').textContent = item.author || item.source;

            const foreignNoteEl = document.getElementById('modal-foreign-note');
            if (item.isForeign && item.foreignNote) {
                foreignNoteEl.textContent = item.foreignNote;
                foreignNoteEl.classList.remove('hidden');
            } else {
                foreignNoteEl.classList.add('hidden');
            }

            document.getElementById('modal-full-content').innerHTML = item.content;
            document.getElementById('modal-url').href = item.url;

            syncModalButtons();
            document.getElementById('article-modal').classList.remove('hidden');
        }

        function syncModalButtons() {
            const id = state.currentModalId;
            if (!id) return;
            const isSaved = state.savedIds.has(id);
            const isRead = state.readIds.has(id);

            const saveIcon = document.getElementById('modal-save-icon');
            saveIcon.setAttribute('fill', isSaved ? 'currentColor' : 'none');
            document.getElementById('modal-save-btn').classList.toggle('text-newsRed', isSaved);

            const readBtn = document.getElementById('modal-read-btn');
            readBtn.textContent = isRead ? 'Přečteno ✓' : 'Označit jako přečtené';
        }

        function closeArticleModal() {
            document.getElementById('article-modal').classList.add('hidden');
            state.currentModalId = null;
        }

        document.getElementById('close-article-modal').addEventListener('click', closeArticleModal);
        document.getElementById('article-backdrop').addEventListener('click', closeArticleModal);

        // Save toggle in modal
        document.getElementById('modal-save-btn').addEventListener('click', () => {
            const id = state.currentModalId;
            if (!id) return;
            if (state.savedIds.has(id)) {
                state.savedIds.delete(id);
                showToast('Odebráno z uložených');
            } else {
                state.savedIds.add(id);
                showToast('Uloženo na později');
            }
            localStorage.setItem('zpravy_saved_ids', JSON.stringify([...state.savedIds]));
            syncModalButtons();
            renderView();
        });

        // Share button in modal (Web Share API with clipboard fallback)
        document.getElementById('modal-share-btn').addEventListener('click', async () => {
            const item = state.news.find(n => n.id === state.currentModalId);
            if (!item) return;
            if (navigator.share) {
                try {
                    await navigator.share({ title: item.title, text: item.perex, url: item.url });
                } catch (_) {}
            } else {
                const textarea = document.createElement('textarea');
                textarea.value = `${item.title} — ${item.url}`;
                document.body.appendChild(textarea);
                textarea.select();
                document.execCommand('copy');
                document.body.removeChild(textarea);
                showToast('Odkaz zkopírován');
            }
        });

        // Mark as read
        document.getElementById('modal-read-btn').addEventListener('click', () => {
            const id = state.currentModalId;
            if (!id) return;
            if (state.readIds.has(id)) state.readIds.delete(id);
            else state.readIds.add(id);
            localStorage.setItem('zpravy_read_ids', JSON.stringify([...state.readIds]));
            syncModalButtons();
            renderView();
        });

        // Dark mode toggle
        const themeMeta = document.getElementById('theme-color-meta');
        function applyTheme(isDark) {
            document.documentElement.classList.toggle('dark', isDark);
            themeMeta.setAttribute('content', isDark ? '#000000' : '#F5F5F7');
        }
        applyTheme(localStorage.getItem('zpravy_theme') === 'dark');

        document.getElementById('theme-toggle').addEventListener('click', () => {
            const isDark = !document.documentElement.classList.contains('dark');
            applyTheme(isDark);
            localStorage.setItem('zpravy_theme', isDark ? 'dark' : 'light');
        });

        // Search panel toggle & live filtering
        const searchPanel = document.getElementById('search-panel');
        const searchInput = document.getElementById('search-input');
        document.getElementById('search-toggle').addEventListener('click', () => {
            const willOpen = searchPanel.classList.contains('hidden');
            searchPanel.classList.toggle('hidden');
            if (willOpen) {
                searchInput.focus();
            } else {
                searchInput.value = '';
                state.searchQuery = '';
                renderView();
            }
        });
        searchInput.addEventListener('input', e => {
            state.searchQuery = e.target.value;
            renderView();
        });

        // Floating Liquid Glass Tabs (3 tabs)
        document.querySelectorAll('.tab-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                state.activeTab = btn.dataset.tab;
                document.querySelectorAll('.tab-btn').forEach(b => {
                    const active = b.dataset.tab === state.activeTab;
                    b.classList.toggle('tab-active-pill', active);
                    b.classList.toggle('text-stone-500', !active);
                    b.classList.toggle('dark:text-stone-400', !active);
                });
                renderView();
                window.scrollTo({ top: 0, behavior: 'smooth' });
            });
        });

        // Init
        updateDate();
        renderCategories();
        renderView();
    </script>
</body>
</html>
