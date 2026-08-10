<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Benefit — Ваш дом начинается здесь | Ипотечный брокер</title>
    <!-- Tailwind CSS for modern responsive styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brand: {
                            light: '#a855f7',
                            DEFAULT: '#7c3aed',
                            dark: '#5b21b6',
                            purple: '#4c1d95',
                            accent: '#ec4899',
                        }
                    }
                }
            }
        }
    </script>
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #fafafa;
        }
        .bg-gradient-brand {
            background: linear-gradient(135deg, #d946ef 0%, #8b5cf6 50%, #6366f1 100%);
        }
        .bg-gradient-header {
            background: linear-gradient(135deg, #ec4899 0%, #8b5cf6 100%);
        }
        /* Custom input range styling to match violet theme */
        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 18px;
            height: 18px;
            border-radius: 50%;
            background: #8b5cf6;
            cursor: pointer;
            border: 2px solid #ffffff;
            box-shadow: 0 0 5px rgba(139, 92, 246, 0.5);
            transition: background 0.15s ease-in-out;
        }
        input[type="range"]::-webkit-slider-thumb:hover {
            background: #7c3aed;
        }
        input[type="range"]::-moz-range-thumb {
            width: 18px;
            height: 18px;
            border-radius: 50%;
            background: #8b5cf6;
            cursor: pointer;
            border: 2px solid #ffffff;
            box-shadow: 0 0 5px rgba(139, 92, 246, 0.5);
            transition: background 0.15s ease-in-out;
        }
        input[type="range"]::-moz-range-thumb:hover {
            background: #7c3aed;
        }
    </style>
</head>
<body class="text-slate-800 antialiased min-h-screen flex flex-col">

    <!-- HEADER -->
    <header class="bg-white border-b border-slate-100 sticky top-0 z-50 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <!-- Logo Benefit (Logo #3 design) -->
                <a href="#" class="flex items-center space-x-3 group">
                    <div class="w-10 h-10 flex-shrink-0">
                        <!-- Custom SVG for Logo #3 (Letter B with House and Keyhole) -->
                        <svg viewBox="0 0 100 110" class="w-full h-full" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <defs>
                                <linearGradient id="logo-grad" x1="0%" y1="0%" x2="100%" y2="100%">
                                    <stop offset="0%" stop-color="#ec4899" />
                                    <stop offset="100%" stop-color="#6366f1" />
                                </linearGradient>
                            </defs>
                            <!-- The 'b' shape -->
                            <path d="M25 10 C 25 10, 42 10, 42 10 L 42 45 C 50 35, 75 35, 82 52 C 89 68, 87 85, 76 96 C 65 107, 42 107, 42 107 L 25 107 Z" fill="url(#logo-grad)" />
                            <!-- House Shape (Cutout/White) -->
                            <path d="M42 55 L 58 68 L 58 87 L 42 87 L 26 87 L 26 68 Z" fill="#ffffff" />
                            <polygon points="42,48 62,64 58,64 58,87 26,87 26,64 22,64" fill="#ffffff" />
                            <!-- Keyhole shape -->
                            <circle cx="42" cy="68" r="4" fill="url(#logo-grad)" />
                            <polygon points="40,68 44,68 46,78 38,78" fill="url(#logo-grad)" />
                        </svg>
                    </div>
                    <span class="text-2xl font-black text-slate-800 tracking-tight group-hover:text-brand transition-colors">benefit</span>
                </a>

                <!-- Desktop Navigation -->
                <nav class="hidden md:flex space-x-8 text-sm font-medium text-slate-600">
                    <a href="#about" class="hover:text-brand transition-colors">О компании</a>
                    <a href="#services" class="hover:text-brand transition-colors">Услуги</a>
                    <a href="#partners" class="hover:text-brand transition-colors">Партнеры</a>
                    <a href="#calculator" class="hover:text-brand transition-colors">Калькулятор</a>
                    <a href="#contacts" class="hover:text-brand transition-colors">Контакты</a>
                </nav>

                <!-- Phone and Action Button -->
                <div class="hidden lg:flex items-center space-x-6">
                    <a href="tel:+79225222100" class="text-base font-semibold text-slate-700 hover:text-brand transition-colors flex items-center gap-2">
                        <svg class="w-4 h-4 text-brand" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.94.725l.548 2.2a1 1 0 01-.321.988l-1.305.98a10.582 10.582 0 004.872 4.872l.98-1.305a1 1 0 01.988-.321l2.2.548a1 1 0 01.725.94V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
                        8 (922) 522-21-00
                    </a>
                    <button onclick="openModal('Получить помощь')" class="bg-gradient-brand text-white px-5 py-2.5 rounded-xl font-semibold text-sm hover:opacity-90 shadow-sm transition-all transform hover:-translate-y-0.5">
                        Получить помощь
                    </button>
                </div>

                <!-- Mobile Menu Button -->
                <button id="mobile-menu-btn" class="md:hidden text-slate-600 focus:outline-none">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"/></svg>
                </button>
            </div>
        </div>

        <!-- Mobile Navigation Menu (Hidden by default) -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-slate-100 px-4 py-4 space-y-3">
            <a href="#about" class="block text-slate-600 hover:text-brand font-medium">О компании</a>
            <a href="#services" class="block text-slate-600 hover:text-brand font-medium">Услуги</a>
            <a href="#partners" class="block text-slate-600 hover:text-brand font-medium">Партнеры</a>
            <a href="#calculator" class="block text-slate-600 hover:text-brand font-medium">Калькулятор</a>
            <a href="#contacts" class="block text-slate-600 hover:text-brand font-medium">Контакты</a>
            <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
                <a href="tel:+79225222100" class="text-slate-700 font-semibold flex items-center gap-2">
                    <svg class="w-4 h-4 text-brand" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.94.725l.548 2.2a1 1 0 01-.321.988l-1.305.98a10.582 10.582 0 004.872 4.872l.98-1.305a1 1 0 01.988-.321l2.2.548a1 1 0 01.725.94V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
                    8 (922) 522-21-00
                </a>
                <button onclick="openModal('Получить помощь')" class="w-full bg-gradient-brand text-white py-3 rounded-xl font-semibold text-center">
                    Получить помощь
                </button>
            </div>
        </div>
    </header>

    <!-- HERO SECTION WITH INTEGRATED CALCULATOR -->
    <main class="flex-grow">
        <section id="calculator" class="relative overflow-hidden bg-gradient-to-br from-purple-50 via-white to-pink-50 py-12 md:py-20 lg:py-24">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
                    
                    <!-- Hero Info Text (Left Side) -->
                    <div class="lg:col-span-6 space-y-6 text-center lg:text-left">
                        <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-900 leading-tight">
                            Ваш дом <br class="hidden sm:inline">
                            <span class="text-transparent bg-clip-text bg-gradient-to-r from-fuchsia-600 to-violet-600">начинается здесь</span>
                        </h1>
                        <p class="text-lg text-slate-600 max-w-lg mx-auto lg:mx-0">
                            Помогаем получить ипотеку на выгодных условиях с экспертной поддержкой на каждом этапе сделки.
                        </p>
                        <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start pt-2">
                            <a href="#calculator" class="bg-gradient-brand text-white text-center px-8 py-4 rounded-2xl font-bold hover:opacity-95 shadow-md transition-all">
                                Рассчитать ипотеку
                            </a>
                            <button onclick="openModal('Получить консультацию')" class="bg-white text-slate-700 border border-slate-200 px-8 py-4 rounded-2xl font-bold hover:bg-slate-50 shadow-sm transition-all">
                                Получить консультацию
                            </button>
                        </div>
                    </div>

                    <!-- Interactive Vertical Calculator Card (Right Side) -->
                    <div class="lg:col-span-6">
                        <div class="bg-white rounded-3xl p-6 sm:p-8 shadow-xl border border-slate-100 max-w-lg mx-auto">
                            <h3 class="text-xl font-bold text-slate-900 mb-6 flex items-center gap-2">
                                <span class="p-1.5 bg-violet-100 rounded-lg text-brand">
                                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 7h6m0 10v-3m-3 3h.01M9 17h.01M9 14h.01M12 14h.01M15 11h.01M12 11h.01M9 11h.01M7 21h10a2 2 0 002-2V5a2 2 0 00-2-2H7a2 2 0 00-2 2v14a2 2 0 002 2z"/></svg>
                                </span>
                                Калькулятор ипотеки
                            </h3>

                            <div class="space-y-6">
                                <!-- Parameter 1: Property Value -->
                                <div class="space-y-2">
                                    <div class="flex justify-between items-center">
                                        <label class="text-sm font-semibold text-slate-500">Стоимость жилья</label>
                                        <div class="relative">
                                            <input type="text" id="val-property-text" class="text-right font-bold text-slate-900 focus:outline-none w-32" value="15 000 000">
                                            <span class="font-bold text-slate-900">₽</span>
                                        </div>
                                    </div>
                                    <input type="range" id="val-property" min="1000000" max="50000000" step="100000" value="15000000" class="w-full h-1 bg-slate-100 rounded-lg appearance-none cursor-pointer accent-brand">
                                    <div class="flex justify-between text-xs text-slate-400">
                                        <span>1 млн</span>
                                        <span>50 млн</span>
                                    </div>
                                </div>

                                <!-- Parameter 2: Down Payment -->
                                <div class="space-y-2">
                                    <div class="flex justify-between items-center">
                                        <label class="text-sm font-semibold text-slate-500">Первоначальный взнос</label>
                                        <div class="relative">
                                            <input type="text" id="val-downpayment-text" class="text-right font-bold text-slate-900 focus:outline-none w-32" value="3 000 000">
                                            <span class="font-bold text-slate-900">₽</span>
                                        </div>
                                    </div>
                                    <input type="range" id="val-downpayment" min="100000" max="25000000" step="50000" value="3000000" class="w-full h-1 bg-slate-100 rounded-lg appearance-none cursor-pointer accent-brand">
                                    <div class="flex justify-between text-xs text-slate-400">
                                        <span id="min-downpayment-label">10% (1.5 млн)</span>
                                        <span>50%</span>
                                    </div>
                                </div>

                                <!-- Parameter 3: Term -->
                                <div class="space-y-2">
                                    <div class="flex justify-between items-center">
                                        <label class="text-sm font-semibold text-slate-500">Срок кредита</label>
                                        <div class="relative">
                                            <input type="text" id="val-term-text" class="text-right font-bold text-slate-900 focus:outline-none w-16" value="20">
                                            <span class="font-bold text-slate-900">лет</span>
                                        </div>
                                    </div>
                                    <input type="range" id="val-term" min="1" max="30" step="1" value="20" class="w-full h-1 bg-slate-100 rounded-lg appearance-none cursor-pointer accent-brand">
                                    <div class="flex justify-between text-xs text-slate-400">
                                        <span>1 год</span>
                                        <span>30 лет</span>
                                    </div>
                                </div>

                                <!-- Parameter 4: Rate -->
                                <div class="space-y-2">
                                    <div class="flex justify-between items-center">
                                        <label class="text-sm font-semibold text-slate-500">Процентная ставка</label>
                                        <div class="relative">
                                            <input type="text" id="val-rate-text" class="text-right font-bold text-slate-900 focus:outline-none w-16" value="12.5">
                                            <span class="font-bold text-slate-900">%</span>
                                        </div>
                                    </div>
                                    <input type="range" id="val-rate" min="1" max="25" step="0.1" value="12.5" class="w-full h-1 bg-slate-100 rounded-lg appearance-none cursor-pointer accent-brand">
                                    <div class="flex justify-between text-xs text-slate-400">
                                        <span>1%</span>
                                        <span>25%</span>
                                    </div>
                                </div>

                                <!-- Result Panel -->
                                <div class="bg-gradient-brand text-white p-6 rounded-2xl space-y-3 mt-6 shadow-md relative overflow-hidden">
                                    <!-- Background decorative circles -->
                                    <div class="absolute -right-10 -bottom-10 w-32 h-32 bg-white opacity-10 rounded-full"></div>
                                    
                                    <div class="text-center">
                                        <p class="text-xs uppercase tracking-wider text-pink-100 font-semibold">Ежемесячный платеж</p>
                                        <p class="text-3xl sm:text-4xl font-extrabold mt-1" id="monthly-payment">132 078 ₽</p>
                                    </div>
                                    <div class="pt-2 border-t border-white/20 flex justify-between text-xs text-pink-100">
                                        <span>Сумма кредита: <strong id="loan-amount-text">12 000 000 ₽</strong></span>
                                        <span>Ставка: <strong id="summary-rate-text">12.5%</strong></span>
                                    </div>
                                </div>

                                <button onclick="openModal('Получить расчет')" class="w-full bg-slate-900 text-white font-bold py-4 rounded-2xl hover:bg-slate-800 transition-colors shadow-lg">
                                    Получить точный расчет банков
                                </button>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- ADVANTAGES SECTION -->
        <section id="services" class="py-16 bg-white border-y border-slate-100">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                    
                    <!-- Card 1 -->
                    <div class="bg-slate-50 p-6 rounded-2xl hover:shadow-md transition-shadow border border-slate-100">
                        <div class="w-12 h-12 bg-violet-100 text-brand rounded-xl flex items-center justify-center mb-4">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg>
                        </div>
                        <h4 class="text-lg font-bold text-slate-800 mb-1">Одобрение быстрее</h4>
                        <p class="text-sm text-slate-500">Сопровождаем сделку на всех этапах до получения ключей.</p>
                    </div>

                    <!-- Card 2 -->
                    <div class="bg-slate-50 p-6 rounded-2xl hover:shadow-md transition-shadow border border-slate-100">
                        <div class="w-12 h-12 bg-pink-100 text-pink-600 rounded-xl flex items-center justify-center mb-4">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                        </div>
                        <h4 class="text-lg font-bold text-slate-800 mb-1">Выгодные условия</h4>
                        <p class="text-sm text-slate-500">Подберем лучшие программы от ведущих банков России.</p>
                    </div>

                    <!-- Card 3 -->
                    <div class="bg-slate-50 p-6 rounded-2xl hover:shadow-md transition-shadow border border-slate-100">
                        <div class="w-12 h-12 bg-blue-100 text-blue-600 rounded-xl flex items-center justify-center mb-4">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M14.828 14.828a4 4 0 01-5.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                        </div>
                        <h4 class="text-lg font-bold text-slate-800 mb-1">Надежная поддержка</h4>
                        <p class="text-sm text-slate-500">Юридическая помощь, страхование и аудит документов.</p>
                    </div>

                    <!-- Card 4 -->
                    <div class="bg-slate-50 p-6 rounded-2xl hover:shadow-md transition-shadow border border-slate-100">
                        <div class="w-12 h-12 bg-emerald-100 text-emerald-600 rounded-xl flex items-center justify-center mb-4">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 7a2 2 0 012 2m4 0a6 6 0 01-7.743 5.743L11 17H9v2H7v2H4a1 1 0 01-1-1v-2.586a1 1 0 01.293-.707l5.964-5.964A6 6 0 1121 9z"/></svg>
                        </div>
                        <h4 class="text-lg font-bold text-slate-800 mb-1">Ваш дом без хлопот</h4>
                        <p class="text-sm text-slate-500">Берем на себя сложные процессы и согласование планировок.</p>
                    </div>

                </div>
            </div>
        </section>

        <!-- PARTNERS SECTION -->
        <section id="partners" class="py-16 bg-slate-50">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
                <h3 class="text-xl font-bold text-slate-500 mb-10 uppercase tracking-widest">Наши партнеры</h3>
                <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-6 items-center justify-center">
                    
                    <!-- Partner 1 -->
                    <div class="bg-white px-6 py-4 rounded-xl shadow-sm border border-slate-100 hover:scale-105 transition-transform flex items-center justify-center gap-2">
                        <span class="w-3 h-3 bg-emerald-500 rounded-full"></span>
                        <span class="font-bold text-slate-700 tracking-tight text-sm">СБЕР БАНК</span>
                    </div>

                    <!-- Partner 2 -->
                    <div class="bg-white px-6 py-4 rounded-xl shadow-sm border border-slate-100 hover:scale-105 transition-transform flex items-center justify-center gap-2">
                        <span class="w-3 h-3 bg-blue-600 rounded-full"></span>
                        <span class="font-bold text-slate-700 tracking-tight text-sm">ВТБ</span>
                    </div>

                    <!-- Partner 3 -->
                    <div class="bg-white px-6 py-4 rounded-xl shadow-sm border border-slate-100 hover:scale-105 transition-transform flex items-center justify-center gap-2">
                        <span class="w-3 h-3 bg-yellow-400 rounded-full"></span>
                        <span class="font-bold text-slate-700 tracking-tight text-sm">Т-БАНК</span>
                    </div>

                    <!-- Partner 4 -->
                    <div class="bg-white px-6 py-4 rounded-xl shadow-sm border border-slate-100 hover:scale-105 transition-transform flex items-center justify-center gap-2">
                        <span class="w-3 h-3 bg-red-500 rounded-full"></span>
                        <span class="font-bold text-slate-700 tracking-tight text-sm">Альфа Банк</span>
                    </div>

                    <!-- Partner 5 -->
                    <div class="bg-white px-6 py-4 rounded-xl shadow-sm border border-slate-100 hover:scale-105 transition-transform flex items-center justify-center gap-2">
                        <span class="w-3 h-3 bg-cyan-500 rounded-full"></span>
                        <span class="font-bold text-slate-700 tracking-tight text-sm">открытие</span>
                    </div>

                    <!-- Partner 6 -->
                    <div class="bg-white px-6 py-4 rounded-xl shadow-sm border border-slate-100 hover:scale-105 transition-transform flex items-center justify-center gap-2">
                        <span class="w-3 h-3 bg-orange-600 rounded-full"></span>
                        <span class="font-bold text-slate-700 tracking-tight text-sm">ПСБ</span>
                    </div>

                </div>
            </div>
        </section>
    </main>

    <!-- FOOTER -->
    <footer id="contacts" class="bg-slate-900 text-slate-400 py-12 md:py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 mb-12">
                
                <!-- Logo & About -->
                <div class="space-y-4">
                    <a href="#" class="flex items-center space-x-3 group">
                        <div class="w-10 h-10 flex-shrink-0">
                            <!-- Custom SVG Logo -->
                            <svg viewBox="0 0 100 110" class="w-full h-full" fill="none" xmlns="http://www.w3.org/2000/svg">
                                <path d="M25 10 C 25 10, 42 10, 42 10 L 42 45 C 50 35, 75 35, 82 52 C 89 68, 87 85, 76 96 C 65 107, 42 107, 42 107 L 25 107 Z" fill="url(#logo-grad)" />
                                <path d="M42 55 L 58 68 L 58 87 L 42 87 L 26 87 L 26 68 Z" fill="#ffffff" />
                                <polygon points="42,48 62,64 58,64 58,87 26,87 26,64 22,64" fill="#ffffff" />
                                <circle cx="42" cy="68" r="4" fill="url(#logo-grad)" />
                                <polygon points="40,68 44,68 46,78 38,78" fill="url(#logo-grad)" />
                            </svg>
                        </div>
                        <span class="text-2xl font-black text-white tracking-tight">benefit</span>
                    </a>
                    <p class="text-sm text-slate-500">
                        Помогаем воплотить мечту о доме в реальность. Экспертный сервис, прозрачные условия и надежные партнеры.
                    </p>
                    <div class="flex space-x-3 text-slate-500">
                        <!-- Social Icons -->
                        <a href="#" class="hover:text-white transition-colors">
                            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 17.93c-3.95-.49-7-3.85-7-7.93 0-.62.08-1.21.21-1.79L9 15v1c0 1.1.9 2 2 2v1.93zm6.9-2.53c-.26-.81-1-1.4-1.9-1.4h-1v-3c0-.55-.45-1-1-1h-6v-2h2c.55 0 1-.45 1-1V7h2c1.1 0 2-.9 2-2v-.41c2.93 1.19 5 4.06 5 7.41 0 2.08-.8 3.97-2.1 5.4z"/></svg>
                        </a>
                        <a href="#" class="hover:text-white transition-colors">
                            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.779-1.75-1.75s.784-1.75 1.75-1.75 1.75.779 1.75 1.75-.784 1.75-1.75 1.75zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z"/></svg>
                        </a>
                        <a href="#" class="hover:text-white transition-colors">
                            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M22 12c0-5.52-4.48-10-10-10S2 6.48 2 12c0 4.84 3.44 8.87 8 9.8V15H8v-3h2V9.5C10 7.57 11.57 6 13.5 6H16v3h-2c-.55 0-1 .45-1 1v2h3v3h-3v6.95c4.56-.93 8-4.96 8-9.75z"/></svg>
                        </a>
                    </div>
                </div>

                <!-- Navigation Links -->
                <div class="space-y-4">
                    <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Навигация</h4>
                    <ul class="space-y-2 text-sm">
                        <li><a href="#about" class="hover:text-white transition-colors">О компании</a></li>
                        <li><a href="#services" class="hover:text-white transition-colors">Услуги</a></li>
                        <li><a href="#partners" class="hover:text-white transition-colors">Партнеры</a></li>
                        <li><a href="#calculator" class="hover:text-white transition-colors">Калькулятор</a></li>
                    </ul>
                </div>

                <!-- Services -->
                <div class="space-y-4">
                    <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Услуги</h4>
                    <ul class="space-y-2 text-sm">
                        <li><a href="#" class="hover:text-white transition-colors">Ипотечное кредитование</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">Сопровождение сделки</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">Юридическая поддержка</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">Консультация</a></li>
                    </ul>
                </div>

                <!-- Contacts -->
                <div class="space-y-4">
                    <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Контакты</h4>
                    <ul class="space-y-3 text-sm">
                        <li class="flex items-center gap-3">
                            <svg class="w-5 h-5 text-brand flex-shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.94.725l.548 2.2a1 1 0 01-.321.988l-1.305.98a10.582 10.582 0 004.872 4.872l.98-1.305a1 1 0 01.988-.321l2.2.548a1 1 0 01.725.94V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
                            <a href="tel:+79225222100" class="hover:text-white transition-colors">8 (922) 522-21-00</a>
                        </li>
                        <li class="flex items-center gap-3">
                            <svg class="w-5 h-5 text-brand flex-shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg>
                            <a href="mailto:info@benefit.ru" class="hover:text-white transition-colors">info@benefit.ru</a>
                        </li>
                        <li class="flex items-start gap-3">
                            <svg class="w-5 h-5 text-brand flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                            <span>г. Москва, ул. Примерная, 12</span>
                        </li>
                    </ul>
                </div>

            </div>

            <!-- Copyright and Policies -->
            <div class="pt-8 border-t border-slate-800 text-xs text-slate-600 flex flex-col md:flex-row justify-between items-center gap-4">
                <p>© 2026 Benefit. Все права защищены.</p>
                <div class="flex space-x-6">
                    <a href="#" class="hover:text-slate-400">Политика конфиденциальности</a>
                    <a href="#" class="hover:text-slate-400">Пользовательское соглашение</a>
                </div>
            </div>
        </div>
    </footer>

    <!-- INTERACTIVE LEAD CAPTURE MODAL -->
    <div id="modal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center opacity-0 pointer-events-none transition-opacity duration-300">
        <div class="bg-white rounded-3xl p-8 max-w-md w-full mx-4 shadow-2xl border border-slate-100 transform scale-95 transition-transform duration-300 relative" id="modal-content">
            <!-- Close btn -->
            <button onclick="closeModal()" class="absolute top-5 right-5 text-slate-400 hover:text-slate-600">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>

            <!-- Form -->
            <div id="modal-form-content">
                <h3 class="text-2xl font-bold text-slate-900 mb-2" id="modal-title">Оставить заявку</h3>
                <p class="text-sm text-slate-500 mb-6">Заполните форму, и наш эксперт свяжется с вами в течение 10 минут.</p>
                
                <form onsubmit="handleFormSubmit(event)" class="space-y-4">
                    <div class="space-y-1">
                        <label class="text-xs font-bold uppercase tracking-wider text-slate-400">Ваше имя</label>
                        <input type="text" required placeholder="Константин" class="w-full bg-slate-50 border border-slate-200 focus:border-brand focus:ring-1 focus:ring-brand rounded-2xl px-4 py-3.5 text-slate-800 placeholder-slate-400 outline-none transition-all">
                    </div>

                    <div class="space-y-1">
                        <label class="text-xs font-bold uppercase tracking-wider text-slate-400">Номер телефона</label>
                        <input type="tel" required placeholder="+7 (___) ___-__-__" value="+7" class="w-full bg-slate-50 border border-slate-200 focus:border-brand focus:ring-1 focus:ring-brand rounded-2xl px-4 py-3.5 text-slate-800 placeholder-slate-400 outline-none transition-all">
                    </div>

                    <button type="submit" class="w-full bg-gradient-brand text-white font-bold py-4 rounded-2xl hover:opacity-95 shadow-md mt-4">
                        Отправить данные
                    </button>
                    <p class="text-[10px] text-center text-slate-400 mt-3">Нажимая кнопку, вы соглашаетесь на обработку персональных данных.</p>
                </form>
            </div>

            <!-- Success message (Initially hidden) -->
            <div id="modal-success-content" class="hidden text-center py-8 space-y-4">
                <div class="w-16 h-16 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center mx-auto shadow-md">
                    <svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
                </div>
                <h3 class="text-2xl font-bold text-slate-900">Заявка принята!</h3>
                <p class="text-slate-500 max-w-sm mx-auto">Спасибо за обращение! Менеджер Benefit свяжется с вами по указанному телефону в ближайшее время.</p>
                <button onclick="closeModal()" class="bg-slate-100 text-slate-700 px-6 py-2.5 rounded-xl font-bold hover:bg-slate-200 transition-colors mt-4">
                    Закрыть окно
                </button>
            </div>
        </div>
    </div>

    <!-- CALCULATOR JAVASCRIPT LOGIC -->
    <script>
        // DOM Elements
        const propSlider = document.getElementById('val-property');
        const propText = document.getElementById('val-property-text');
        
        const downSlider = document.getElementById('val-downpayment');
        const downText = document.getElementById('val-downpayment-text');
        const minDownLabel = document.getElementById('min-downpayment-label');
        
        const termSlider = document.getElementById('val-term');
        const termText = document.getElementById('val-term-text');
        
        const rateSlider = document.getElementById('val-rate');
        const rateText = document.getElementById('val-rate-text');
        
        const monthlyPaymentText = document.getElementById('monthly-payment');
        const loanAmountText = document.getElementById('loan-amount-text');
        const summaryRateText = document.getElementById('summary-rate-text');

        // Helper functions
        function formatNumber(num) {
            return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, " ");
        }

        function cleanNumber(str) {
            return parseInt(str.replace(/\s/g, '')) || 0;
        }

        // Logic to dynamically recalculate mortgage parameters
        function updateCalculator() {
            let propertyValue = cleanNumber(propText.value);
            
            // Min down payment is always 10% of property value
            const minDown = Math.round(propertyValue * 0.1);
            // Max down payment is 90% of property value
            const maxDown = Math.round(propertyValue * 0.9);
            
            // Update downpayment slider range
            downSlider.min = minDown;
            downSlider.max = maxDown;
            minDownLabel.innerText = `10% (${formatNumber(minDown)} ₽)`;

            let downpayment = cleanNumber(downText.value);

            // Validation for downpayment values
            if (downpayment < minDown) {
                downpayment = minDown;
                downText.value = formatNumber(downpayment);
                downSlider.value = downpayment;
            } else if (downpayment > maxDown) {
                downpayment = maxDown;
                downText.value = formatNumber(downpayment);
                downSlider.value = downpayment;
            }

            const termYears = parseFloat(termText.value) || 0;
            const annualRate = parseFloat(rateText.value) || 0;

            const loanAmount = Math.max(0, propertyValue - downpayment);
            loanAmountText.innerText = `${formatNumber(loanAmount)} ₽`;
            summaryRateText.innerText = `${annualRate}%`;

            // Annuity Mortgage Calculation Formula
            let monthlyPayment = 0;
            if (loanAmount > 0 && termYears > 0) {
                const monthlyRate = (annualRate / 12) / 100;
                const totalMonths = termYears * 12;

                if (monthlyRate === 0) {
                    monthlyPayment = Math.round(loanAmount / totalMonths);
                } else {
                    monthlyPayment = Math.round(
                        loanAmount * (monthlyRate * Math.pow(1 + monthlyRate, totalMonths)) / 
                        (Math.pow(1 + monthlyRate, totalMonths) - 1)
                    );
                }
            }

            monthlyPaymentText.innerText = `${formatNumber(monthlyPayment)} ₽`;
        }

        // Sync Sliders with Inputs
        function setupSync(slider, textInput, callback) {
            slider.addEventListener('input', (e) => {
                textInput.value = formatNumber(e.target.value);
                callback();
            });

            textInput.addEventListener('blur', () => {
                let val = cleanNumber(textInput.value);
                if (val < slider.min) val = slider.min;
                if (val > slider.max) val = slider.max;
                slider.value = val;
                textInput.value = formatNumber(val);
                callback();
            });

            textInput.addEventListener('keydown', (e) => {
                if (e.key === 'Enter') {
                    textInput.blur();
                }
            });
        }

        // Setup synchronization for all inputs
        setupSync(propSlider, propText, updateCalculator);
        
        // Custom downpayment sync to prevent input lockups
        downSlider.addEventListener('input', (e) => {
            downText.value = formatNumber(e.target.value);
            updateCalculator();
        });
        downText.addEventListener('blur', () => {
            let val = cleanNumber(downText.value);
            const min = parseInt(downSlider.min);
            const max = parseInt(downSlider.max);
            if (val < min) val = min;
            if (val > max) val = max;
            downSlider.value = val;
            downText.value = formatNumber(val);
            updateCalculator();
        });
        downText.addEventListener('keydown', (e) => { if (e.key === 'Enter') downText.blur(); });

        // Term sync
        termSlider.addEventListener('input', (e) => {
            termText.value = e.target.value;
            updateCalculator();
        });
        termText.addEventListener('blur', () => {
            let val = parseInt(termText.value) || 1;
            if (val < termSlider.min) val = termSlider.min;
            if (val > termSlider.max) val = termSlider.max;
            termSlider.value = val;
            termText.value = val;
            updateCalculator();
        });

        // Rate sync
        rateSlider.addEventListener('input', (e) => {
            rateText.value = e.target.value;
            updateCalculator();
        });
        rateText.addEventListener('blur', () => {
            let val = parseFloat(rateText.value) || 1;
            if (val < rateSlider.min) val = rateSlider.min;
            if (val > rateSlider.max) val = rateSlider.max;
            rateSlider.value = val;
            rateText.value = val;
            updateCalculator();
        });

        // Init calculations
        updateCalculator();
    </script>

    <!-- UI INTERACTIVE SCRIPT (MODAL AND MOBILE MENU) -->
    <script>
        // Mobile Menu toggle
        const menuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');

        menuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Close mobile menu when links clicked
        mobileMenu.querySelectorAll('a').forEach(link => {
            link.addEventListener('click', () => {
                mobileMenu.classList.add('hidden');
            });
        });

        // Lead Capture Modal controls
        const modal = document.getElementById('modal');
        const modalContent = document.getElementById('modal-content');
        const modalTitle = document.getElementById('modal-title');
        const formContent = document.getElementById('modal-form-content');
        const successContent = document.getElementById('modal-success-content');

        function openModal(titleText = 'Оставить заявку') {
            modalTitle.innerText = titleText;
            formContent.classList.remove('hidden');
            successContent.classList.add('hidden');
            
            modal.classList.remove('pointer-events-none', 'opacity-0');
            modalContent.classList.remove('scale-95');
            modalContent.classList.add('scale-100');
        }

        function closeModal() {
            modal.classList.add('pointer-events-none', 'opacity-0');
            modalContent.classList.remove('scale-100');
            modalContent.classList.add('scale-95');
        }

        // Form Submit handler
        function handleFormSubmit(event) {
            event.preventDefault();
            // Simulate form submission to backend
            formContent.classList.add('hidden');
            successContent.classList.remove('hidden');
        }

        // Close modal when background clicked
        modal.addEventListener('click', (e) => {
            if (e.target === modal) {
                closeModal();
            }
        });
    </script>
</body>
</html>
