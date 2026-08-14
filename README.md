<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Benefit — Крупный ипотечный портал | Официальный сайт</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brand: {
                            light: '#d946ef',
                            DEFAULT: '#7c3aed',
                            dark: '#6d28d9',
                            magenta: '#db2777',
                            deep: '#0f0c22',
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <!-- Google Font: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc;
        }
        .bg-gradient-brand {
            background: linear-gradient(135deg, #db2777 0%, #7c3aed 50%, #6366f1 100%);
        }
        .text-gradient {
            background: linear-gradient(135deg, #db2777 0%, #7c3aed 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .tab-content {
            display: none;
            opacity: 0;
            transition: opacity 0.3s ease-in-out;
        }
        .tab-content.active {
            display: block;
            opacity: 1;
        }
        /* Range custom styling */
        input[type="range"] {
            -webkit-appearance: none;
            appearance: none;
            background: #e2e8f0;
            height: 6px;
            border-radius: 9999px;
        }
        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 22px;
            height: 22px;
            border-radius: 50%;
            background: #7c3aed;
            border: 4px solid #ffffff;
            box-shadow: 0 4px 10px rgba(124, 58, 237, 0.3);
            cursor: pointer;
            transition: transform 0.1s ease;
        }
        input[type="range"]::-webkit-slider-thumb:hover {
            transform: scale(1.15);
        }
    </style>
</head>
<body class="text-slate-800 antialiased min-h-screen flex flex-col bg-slate-50/50">

    <!-- TOP BAR (NOTIFICATION & DIRECT CONTACT) -->
    <div class="bg-brand-deep text-white/80 py-2.5 text-xs border-b border-white/5 hidden sm:block">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex justify-between items-center">
            <div class="flex items-center space-x-4">
                <span class="flex items-center gap-1.5"><span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span></span>
                <span class="text-white/40">|</span>
                <span>100% одобренных ипотек</span>
            </div>
            <div class="flex items-center space-x-6">
                <a href="#faq" onclick="switchTab('tab-reviews')" class="hover:text-white transition-colors">Вопросы и ответы</a>
                <a href="mailto:info@benefit.ru" class="hover:text-white transition-colors">Benefit2@bk.ru</a>
            </div>
        </div>
    </div>

    <!-- MAIN STICKY HEADER -->
    <header class="bg-white/90 backdrop-blur-md border-b border-slate-100 sticky top-0 z-40 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                
                <!-- High-Fidelity Exact Logo #3 -->
                <a href="#" onclick="switchTab('tab-home')" class="flex items-center space-x-3 group">
                    <div class="w-10 h-10 flex-shrink-0">
                        <svg viewBox="0 0 100 100" class="w-full h-full" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <defs>
                                <linearGradient id="logo-exact-grad" x1="0%" y1="0%" x2="100%" y2="100%">
                                    <stop offset="0%" stop-color="#db2777" />
                                    <stop offset="60%" stop-color="#8b5cf6" />
                                    <stop offset="100%" stop-color="#6366f1" />
                                </linearGradient>
                            </defs>
                            <path d="M 28 10 H 48 V 44 C 58 36, 85 42, 85 66 C 85 86, 64 88, 48 88 H 28 Z" fill="url(#logo-exact-grad)" />
                            <path d="M 61 49 L 67 54.2 V 49 H 71 V 57.7 L 77 63 H 72 V 81 H 50 V 63 H 45 Z" fill="#ffffff" />
                            <path d="M 61 64.5 C 62.9 64.5, 64.5 66.1, 64.5 68 C 64.5 69.5, 63.5 70.8, 62.1 71.3 L 63.8 77 H 58.2 L 59.9 71.3 C 58.5 70.8, 57.5 69.5, 57.5 68 C 57.5 66.1, 59.1 64.5, 61 64.5 Z" fill="url(#logo-exact-grad)" />
                        </svg>
                    </div>
                    <span class="text-2xl font-black text-slate-900 tracking-tight group-hover:text-brand transition-colors">benefit</span>
                </a>

                <!-- Navigation Tabs (Simulating Pages) -->
                <nav class="hidden md:flex space-x-1 bg-slate-100 p-1.5 rounded-2xl text-xs font-bold text-slate-600">
                    <button onclick="switchTab('tab-home')" id="nav-tab-home" class="px-4 py-2.5 rounded-xl transition-all hover:text-slate-900">Главная</button>
                    <button onclick="switchTab('tab-programs')" id="nav-tab-programs" class="px-4 py-2.5 rounded-xl transition-all hover:text-slate-900">Программы ипотеки</button>
                    <button onclick="switchTab('tab-calc')" id="nav-tab-calc" class="px-4 py-2.5 rounded-xl transition-all hover:text-slate-900">Умный калькулятор</button>
                    <button onclick="switchTab('tab-about')" id="nav-tab-about" class="px-4 py-2.5 rounded-xl transition-all hover:text-slate-900">О компании</button>
                    <button onclick="switchTab('tab-reviews')" id="nav-tab-reviews" class="px-4 py-2.5 rounded-xl transition-all hover:text-slate-900">Отзывы и FAQ</button>
                </nav>

                <!-- Phone and Fast Action -->
                <div class="hidden lg:flex items-center space-x-6">
                    <a href="tel:+79225222100" class="text-sm font-black text-slate-800 hover:text-brand transition-colors flex items-center gap-2">
                        <div class="w-8 h-8 rounded-full bg-violet-50 flex items-center justify-center text-brand">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.94.725l.548 2.2a1 1 0 01-.321.988l-1.305.98a10.582 10.582 0 004.872 4.872l.98-1.305a1 1 0 01.988-.321l2.2.548a1 1 0 01.725.94V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
                        </div>
                        8 (922) 522-21-00
                    </a>
                    <button onclick="openModal('Быстрая консультация')" class="bg-gradient-brand text-white px-5 py-3 rounded-xl font-bold text-xs hover:opacity-95 shadow-md shadow-purple-500/15 transition-all transform hover:-translate-y-0.5">
                        Подать заявку
                    </button>
                </div>

                <!-- Mobile Menu Icon -->
                <button id="mobile-menu-btn" class="md:hidden text-slate-700 p-2 focus:outline-none">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16m-7 6h7"/></svg>
                </button>
            </div>
        </div>

        <!-- Mobile Navigation Menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-slate-100 px-4 py-5 space-y-2 shadow-xl">
            <button onclick="switchTab('tab-home')" class="w-full text-left px-4 py-3 rounded-xl font-bold text-sm text-slate-700 hover:bg-slate-50">Главная</button>
            <button onclick="switchTab('tab-programs')" class="w-full text-left px-4 py-3 rounded-xl font-bold text-sm text-slate-700 hover:bg-slate-50">Программы ипотеки</button>
            <button onclick="switchTab('tab-calc')" class="w-full text-left px-4 py-3 rounded-xl font-bold text-sm text-slate-700 hover:bg-slate-50">Умный калькулятор</button>
            <button onclick="switchTab('tab-about')" class="w-full text-left px-4 py-3 rounded-xl font-bold text-sm text-slate-700 hover:bg-slate-50">О компании</button>
            <button onclick="switchTab('tab-reviews')" class="w-full text-left px-4 py-3 rounded-xl font-bold text-sm text-slate-700 hover:bg-slate-50">Отзывы и FAQ</button>
            <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
                <a href="tel:+79225222100" class="text-slate-850 font-black flex items-center justify-center gap-2 py-3 bg-slate-50 rounded-xl">
                    8 (922) 522-21-00
                </a>
                <button onclick="openModal('Быстрая консультация')" class="w-full bg-gradient-brand text-white py-3.5 rounded-xl font-bold text-center text-sm shadow-md">
                    Подать заявку
                </button>
            </div>
        </div>
    </header>

    <!-- CONTENT PORTALS (TAB CONTROLLER) -->
    <main class="flex-grow">

        <!-- 1. TAB: HOME (TAB-HOME) -->
        <div id="tab-home" class="tab-content active">
            <!-- Hero main -->
            <section class="py-12 lg:py-24 bg-gradient-to-br from-violet-50/50 via-white to-pink-50/50 relative overflow-hidden">
                <div class="absolute -top-40 -right-40 w-96 h-96 bg-purple-200/20 rounded-full blur-3xl"></div>
                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                        <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
                            <div class="inline-flex items-center gap-2 bg-purple-100/60 border border-purple-200/40 text-purple-700 px-4 py-1.5 rounded-full text-xs font-bold">
                                🚀 Сертифицированный брокер ТОП-20 банков РФ
                            </div>
                            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-black text-slate-900 leading-[1.1] tracking-tight">
                                Получи ипотеку с <span class="text-gradient">benefit</span>
                            </h1>
                            <p class="text-base sm:text-lg text-slate-600 max-w-xl mx-auto lg:mx-0 leading-relaxed">
                                Одобряем сложные случаи с гарантией результата. Берем на себя всю бумажную работу, снижаем ставку банков за счет партнерских привилегий.
                            </p>
                            <!-- Key metrics grid -->
                            <div class="grid grid-cols-3 gap-4 max-w-md mx-auto lg:mx-0 py-4">
                                <div class="border-l-4 border-brand pl-4">
                                    <div class="text-2xl font-black text-slate-900">100%</div>
                                    <div class="text-[10px] uppercase font-bold text-slate-400">Одобрений</div>
                                </div>
                                <div class="border-l-4 border-pink-500 pl-4">
                                    <div class="text-2xl font-black text-slate-900">11 лет</div>
                                    <div class="text-[10px] uppercase font-bold text-slate-400">опыта</div>
                                </div>
                                <div class="border-l-4 border-emerald-500 pl-4">
                                    <div class="text-2xl font-black text-slate-900">20 минут</div>
                                    <div class="text-[10px] uppercase font-bold text-slate-400">На решение</div>
                                </div>
                            </div>
                            <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start pt-2">
                                <button onclick="switchTab('tab-calc')" class="bg-gradient-brand text-white px-8 py-4.5 rounded-2xl font-bold shadow-lg shadow-purple-500/20 hover:scale-[1.02] transition-all">
                                    Ипотечный калькулятор
                                </button>
                                <button onclick="switchTab('tab-programs')" class="bg-white text-slate-700 border border-slate-200 px-8 py-4.5 rounded-2xl font-bold hover:bg-slate-50 shadow-sm transition-all">
                                    Программы и льготы
                                </button>
                            </div>
                        </div>

                        <!-- Mini Interactive Widget -->
                        <div class="lg:col-span-5">
                            <div class="bg-white rounded-3xl p-6 shadow-xl border border-slate-100 relative">
                                <div class="absolute top-4 right-4 flex space-x-1.5">
                                    <span class="w-2.5 h-2.5 rounded-full bg-red-400"></span>
                                    <span class="w-2.5 h-2.5 rounded-full bg-yellow-400"></span>
                                    <span class="w-2.5 h-2.5 rounded-full bg-emerald-400"></span>
                                </div>
                                <h3 class="text-base font-extrabold text-slate-900 mb-4 flex items-center gap-2">
                                    🕵️‍♂️ Быстрый подбор одобрения
                                </h3>
                                <p class="text-xs text-slate-500 mb-6">Ответьте на 3 базовых вопроса, чтобы увидеть лучшие процентные ставки.</p>
                                
                                <div class="space-y-4">
                                    <div>
                                        <label class="text-[10px] font-bold uppercase tracking-wider text-slate-400">Цель кредита</label>
                                        <select id="home-purpose" class="w-full mt-1 bg-slate-50 border border-slate-200 rounded-xl px-3 py-3 text-sm text-slate-800 focus:border-brand outline-none">
                                            <option value="new">Новостройка</option>
                                            <option value="sec">Вторичный рынок</option>
                                            <option value="it">Ипотека для IT (6%)</option>
                                            <option value="fam">Семейная ипотека (6%)</option>
                                            <option value="ref">Рефинансирование</option>
                                        </select>
                                    </div>
                                    <div>
                                        <label class="text-[10px] font-bold uppercase tracking-wider text-slate-400">Ваш доход в месяц</label>
                                        <select id="home-income" class="w-full mt-1 bg-slate-50 border border-slate-200 rounded-xl px-3 py-3 text-sm text-slate-800 focus:border-brand outline-none">
                                            <option value="70">До 100 000 ₽</option>
                                            <option value="150" selected>100 000 – 200 000 ₽</option>
                                            <option value="250">Более 200 000 ₽</option>
                                        </select>
                                    </div>
                                    <button onclick="processQuickSelection()" class="w-full bg-slate-900 text-white font-bold py-3.5 rounded-xl hover:bg-slate-800 transition-colors text-xs tracking-wider">
                                        Подобрать лучшие предложения
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- PARTNERS LOGOS -->
            <section class="py-12 bg-white border-y border-slate-100">
                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
                    <p class="text-xs font-black text-slate-400 uppercase tracking-widest mb-8">Наши партнеры</p>
                    <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-4">
                        <div class="bg-slate-50 px-5 py-4 rounded-xl border border-slate-100 flex items-center justify-center gap-2"><span class="w-2.5 h-2.5 bg-emerald-500 rounded-full"></span><span class="font-bold text-xs text-slate-700">СБЕР БАНК</span></div>
                        <div class="bg-slate-50 px-5 py-4 rounded-xl border border-slate-100 flex items-center justify-center gap-2"><span class="w-2.5 h-2.5 bg-blue-600 rounded-full"></span><span class="font-bold text-xs text-slate-700">ВТБ</span></div>
                        <div class="bg-slate-50 px-5 py-4 rounded-xl border border-slate-100 flex items-center justify-center gap-2"><span class="w-2.5 h-2.5 bg-yellow-400 rounded-full"></span><span class="font-bold text-xs text-slate-700">Т-БАНК</span></div>
                        <div class="bg-slate-50 px-5 py-4 rounded-xl border border-slate-100 flex items-center justify-center gap-2"><span class="w-2.5 h-2.5 bg-red-600 rounded-full"></span><span class="font-bold text-xs text-slate-700">АЛЬФА БАНК</span></div>
                        <div class="bg-slate-50 px-5 py-4 rounded-xl border border-slate-100 flex items-center justify-center gap-2"><span class="w-2.5 h-2.5 bg-cyan-500 rounded-full"></span><span class="font-bold text-xs text-slate-700">РОССЕЛЬХОЗ БАНК</span></div>
                        <div class="bg-slate-50 px-5 py-4 rounded-xl border border-slate-100 flex items-center justify-center gap-2"><span class="w-2.5 h-2.5 bg-orange-500 rounded-full"></span><span class="font-bold text-xs text-slate-700">ПСБ</span></div>
                    </div>
                </div>
            </section>

            <!-- CONVERSION CONSTRUCTOR STEPS -->
            <section class="py-16">
                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="text-center max-w-2xl mx-auto mb-12">
                        <h2 class="text-3xl font-black text-slate-900">4 простых шага к новому жилью</h2>
                        <p class="text-slate-500 mt-2 text-sm">Мы упростили процедуру оформления до максимума</p>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
                        <div class="bg-white p-6 rounded-2xl border border-slate-100 relative">
                            <span class="text-4xl font-black text-slate-200 absolute top-4 right-4">01</span>
                            <h4 class="text-lg font-bold text-slate-800 mt-4 mb-2">Расчет</h4>
                            <p class="text-xs text-slate-500 leading-relaxed">Вы рассчитываете примерные условия в онлайн-калькуляторе.</p>
                        </div>
                        <div class="bg-white p-6 rounded-2xl border border-slate-100 relative">
                            <span class="text-4xl font-black text-slate-200 absolute top-4 right-4">02</span>
                            <h4 class="text-lg font-bold text-slate-800 mt-4 mb-2">Заявка</h4>
                            <p class="text-xs text-slate-500 leading-relaxed">Оставляете одну общую заявку на нашем сайте.</p>
                        </div>
                        <div class="bg-white p-6 rounded-2xl border border-slate-100 relative">
                            <span class="text-4xl font-black text-slate-200 absolute top-4 right-4">03</span>
                            <h4 class="text-lg font-bold text-slate-800 mt-4 mb-2">Одобрение</h4>
                            <p class="text-xs text-slate-500 leading-relaxed">Получаете решения от 20+ банков-партнеров в течение получаса.</p>
                        </div>
                        <div class="bg-white p-6 rounded-2xl border border-slate-100 relative">
                            <span class="text-4xl font-black text-slate-200 absolute top-4 right-4">04</span>
                            <h4 class="text-lg font-bold text-slate-800 mt-4 mb-2">Сделка</h4>
                            <p class="text-xs text-slate-500 leading-relaxed">Наш брокер полностью сопровождает вас на подписании в банке.</p>
                        </div>
                    </div>
                </div>
            </section>
        </div>

        <!-- 2. TAB: PROGRAMS CATALOG (TAB-PROGRAMS) -->
        <div id="tab-programs" class="tab-content">
            <section class="py-12 md:py-16">
                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="text-center max-w-3xl mx-auto mb-12">
                        <h2 class="text-3xl font-black text-slate-900">Каталог ипотечных программ 2026</h2>
                        <p class="text-slate-500 mt-2 text-sm">Выберите оптимальную программу. Нажмите «Рассчитать», чтобы загрузить её параметры в наш умный калькулятор.</p>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                        
                        <!-- Program 1 -->
                        <div class="bg-white rounded-3xl border border-slate-100 overflow-hidden shadow-sm flex flex-col justify-between">
                            <div class="p-6 space-y-4">
                                <div class="flex justify-between items-start">
                                    <span class="bg-purple-100 text-purple-700 px-3 py-1 rounded-full text-[10px] font-black uppercase">Самая популярная</span>
                                    <span class="text-2xl font-black text-brand">6.0%</span>
                                </div>
                                <h3 class="text-xl font-bold text-slate-900">Семейная ипотека</h3>
                                <p class="text-xs text-slate-500 leading-relaxed">Для семей с детьми до 6 лет включительно или двумя несовершеннолетними детьми.</p>
                                <ul class="space-y-2 text-xs text-slate-600 bg-slate-50 p-4 rounded-xl">
                                    <li class="flex justify-between"><span>Сумма кредита:</span><strong>до 12 млн ₽</strong></li>
                                    <li class="flex justify-between"><span>Первый взнос:</span><strong>от 20.1%</strong></li>
                                    <li class="flex justify-between"><span>Срок кредита:</span><strong>до 30 лет</strong></li>
                                </ul>
                            </div>
                            <div class="p-6 border-t border-slate-50 bg-slate-50/50">
                                <button onclick="presetCalc(15000000, 3000000, 25, 6.0)" class="w-full bg-gradient-brand text-white py-3 rounded-xl font-bold text-xs">
                                    Рассчитать эту программу
                                </button>
                            </div>
                        </div>

                        <!-- Program 2 -->
                        <div class="bg-white rounded-3xl border border-slate-100 overflow-hidden shadow-sm flex flex-col justify-between">
                            <div class="p-6 space-y-4">
                                <div class="flex justify-between items-start">
                                    <span class="bg-blue-100 text-blue-700 px-3 py-1 rounded-full text-[10px] font-black uppercase">Высокотехнологичная</span>
                                    <span class="text-2xl font-black text-blue-600">6.0%</span>
                                </div>
                                <h3 class="text-xl font-bold text-slate-900">Ипотека для IT-специалистов</h3>
                                <p class="text-xs text-slate-500 leading-relaxed">Для сотрудников аккредитованных IT-компаний, соответствующих возрастным лимитам.</p>
                                <ul class="space-y-2 text-xs text-slate-600 bg-slate-50 p-4 rounded-xl">
                                    <li class="flex justify-between"><span>Сумма кредита:</span><strong>до 9 млн ₽</strong></li>
                                    <li class="flex justify-between"><span>Первый взнос:</span><strong>от 20.1%</strong></li>
                                    <li class="flex justify-between"><span>Срок кредита:</span><strong>до 30 лет</strong></li>
                                </ul>
                            </div>
                            <div class="p-6 border-t border-slate-50 bg-slate-50/50">
                                <button onclick="presetCalc(9000000, 1850000, 20, 6.0)" class="w-full bg-gradient-brand text-white py-3 rounded-xl font-bold text-xs">
                                    Рассчитать эту программу
                                </button>
                            </div>
                        </div>

                        <!-- Program 3 -->
                        <div class="bg-white rounded-3xl border border-slate-100 overflow-hidden shadow-sm flex flex-col justify-between">
                            <div class="p-6 space-y-4">
                                <div class="flex justify-between items-start">
                                    <span class="bg-pink-100 text-pink-700 px-3 py-1 rounded-full text-[10px] font-black uppercase">Стандарт</span>
                                    <span class="text-2xl font-black text-pink-600">16.5%</span>
                                </div>
                                <h3 class="text-xl font-bold text-slate-900">Новостройка (без субсидий)</h3>
                                <p class="text-xs text-slate-500 leading-relaxed">Квартиры напрямую у девелопера в строящихся или уже сданных жилых комплексах.</p>
                                <ul class="space-y-2 text-xs text-slate-600 bg-slate-50 p-4 rounded-xl">
                                    <li class="flex justify-between"><span>Сумма кредита:</span><strong>до 50 млн ₽</strong></li>
                                    <li class="flex justify-between"><span>Первый взнос:</span><strong>от 15%</strong></li>
                                    <li class="flex justify-between"><span>Срок кредита:</span><strong>до 30 лет</strong></li>
                                </ul>
                            </div>
                            <div class="p-6 border-t border-slate-50 bg-slate-50/50">
                                <button onclick="presetCalc(12000000, 2400000, 15, 16.5)" class="w-full bg-gradient-brand text-white py-3 rounded-xl font-bold text-xs">
                                    Рассчитать эту программу
                                </button>
                            </div>
                        </div>

                        <!-- Program 4 -->
                        <div class="bg-white rounded-3xl border border-slate-100 overflow-hidden shadow-sm flex flex-col justify-between">
                            <div class="p-6 space-y-4">
                                <div class="flex justify-between items-start">
                                    <span class="bg-amber-100 text-amber-700 px-3 py-1 rounded-full text-[10px] font-black uppercase">Быстрая сделка</span>
                                    <span class="text-2xl font-black text-amber-600">17.2%</span>
                                </div>
                                <h3 class="text-xl font-bold text-slate-900">Вторичный рынок</h3>
                                <p class="text-xs text-slate-500 leading-relaxed">Приобретение недвижимости у физических лиц с возможностью выкупа старой ставки.</p>
                                <ul class="space-y-2 text-xs text-slate-600 bg-slate-50 p-4 rounded-xl">
                                    <li class="flex justify-between"><span>Сумма кредита:</span><strong>до 100 млн ₽</strong></li>
                                    <li class="flex justify-between"><span>Первый взнос:</span><strong>от 15%</strong></li>
                                    <li class="flex justify-between"><span>Срок кредита:</span><strong>до 30 лет</strong></li>
                                </ul>
                            </div>
                            <div class="p-6 border-t border-slate-50 bg-slate-50/50">
                                <button onclick="presetCalc(10000000, 2000000, 20, 17.2)" class="w-full bg-gradient-brand text-white py-3 rounded-xl font-bold text-xs">
                                    Рассчитать эту программу
                                </button>
                            </div>
                        </div>

                        <!-- Program 5 -->
                        <div class="bg-white rounded-3xl border border-slate-100 overflow-hidden shadow-sm flex flex-col justify-between">
                            <div class="p-6 space-y-4">
                                <div class="flex justify-between items-start">
                                    <span class="bg-emerald-100 text-emerald-700 px-3 py-1 rounded-full text-[10px] font-black uppercase">Снижение платежа</span>
                                    <span class="text-2xl font-black text-emerald-600">12.9%</span>
                                </div>
                                <h3 class="text-xl font-bold text-slate-900">Рефинансирование</h3>
                                <p class="text-xs text-slate-500 leading-relaxed">Перевод действующей ипотеки из стороннего банка на лучших условиях.</p>
                                <ul class="space-y-2 text-xs text-slate-600 bg-slate-50 p-4 rounded-xl">
                                    <li class="flex justify-between"><span>Сумма остатка:</span><strong>до 60 млн ₽</strong></li>
                                    <li class="flex justify-between"><span>Первый взнос:</span><strong>0% (не требуется)</strong></li>
                                    <li class="flex justify-between"><span>Срок кредита:</span><strong>до 30 лет</strong></li>
                                </ul>
                            </div>
                            <div class="p-6 border-t border-slate-50 bg-slate-50/50">
                                <button onclick="presetCalc(8000000, 0, 15, 12.5)" class="w-full bg-gradient-brand text-white py-3 rounded-xl font-bold text-xs">
                                    Рассчитать эту программу
                                </button>
                            </div>
                        </div>

                        <!-- Program 6 -->
                        <div class="bg-white rounded-3xl border border-slate-100 overflow-hidden shadow-sm flex flex-col justify-between">
                            <div class="p-6 space-y-4">
                                <div class="flex justify-between items-start">
                                    <span class="bg-teal-100 text-teal-700 px-3 py-1 rounded-full text-[10px] font-black uppercase"></span>
                                    <span class="text-2xl font-black text-teal-600">16.9%</span>
                                </div>
                                <h3 class="text-xl font-bold text-slate-900">Военная ипотека</h3>
                                <p class="text-xs text-slate-500 leading-relaxed">Строительство частного жилого дома силами сертифицированного подрядчика.</p>
                                <ul class="space-y-2 text-xs text-slate-600 bg-slate-50 p-4 rounded-xl">
                                    <li class="flex justify-between"><span>Сумма кредита:</span><strong>до 6 млн ₽</strong></li>
                                    <li class="flex justify-between"><span>Первый взнос:</span><strong>от 20.1%</strong></li>
                                    <li class="flex justify-between"><span>Срок кредита:</span><strong>до 30 лет</strong></li>
                                </ul>
                            </div>
                            <div class="p-6 border-t border-slate-50 bg-slate-50/50">
                                <button onclick="presetCalc(6000000, 1300000, 20, 8.0)" class="w-full bg-gradient-brand text-white py-3 rounded-xl font-bold text-xs">
                                    Рассчитать эту программу
                                </button>
                            </div>
                        </div>

                    </div>
                </div>
            </section>
        </div>

        <!-- 3. TAB: ADVANCED CALCULATOR (TAB-CALC) -->
        <div id="tab-calc" class="tab-content">
            <section class="py-12 md:py-16">
                <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="bg-white rounded-3xl shadow-xl border border-slate-100 p-6 sm:p-10">
                        <div class="text-center mb-10">
                            <h2 class="text-3xl font-black text-slate-900">Профессиональный калькулятор</h2>
                            <p class="text-xs text-slate-500 mt-2">Точный математический расчет ежемесячного платежа с учетом реальной ставки</p>
                        </div>

                        <!-- VERTICAL CONTROLS -->
                        <div class="space-y-8">
                            
                            <!-- Prop cost -->
                            <div class="space-y-2">
                                <div class="flex justify-between items-center">
                                    <span class="text-sm font-bold text-slate-500">Стоимость приобретаемой недвижимости</span>
                                    <div class="flex items-center">
                                        <input type="text" id="calc-prop" class="text-right text-lg font-black text-slate-900 focus:outline-none w-36" value="15 000 000">
                                        <span class="ml-1 text-lg font-black text-slate-900">₽</span>
                                    </div>
                                </div>
                                <input type="range" id="calc-prop-range" min="1000000" max="60000000" step="100000" value="15000000" class="w-full">
                                <div class="flex justify-between text-[10px] text-slate-400 font-semibold"><span>1 000 000 ₽</span><span>60 000 000 ₽</span></div>
                            </div>

                            <!-- Downpayment -->
                            <div class="space-y-2">
                                <div class="flex justify-between items-center">
                                    <span class="text-sm font-bold text-slate-500">Первоначальный взнос (минимум 10%)</span>
                                    <div class="flex items-center">
                                        <input type="text" id="calc-down" class="text-right text-lg font-black text-slate-900 focus:outline-none w-36" value="3 000 000">
                                        <span class="ml-1 text-lg font-black text-slate-900">₽</span>
                                    </div>
                                </div>
                                <input type="range" id="calc-down-range" min="100000" max="30000000" step="50000" value="3000000" class="w-full">
                                <div class="flex justify-between text-[10px] text-slate-400 font-semibold"><span id="calc-down-min-txt">10%</span><span>50%</span></div>
                            </div>

                            <!-- Term -->
                            <div class="space-y-2">
                                <div class="flex justify-between items-center">
                                    <span class="text-sm font-bold text-slate-500">Срок ипотечного кредитования</span>
                                    <div class="flex items-center">
                                        <input type="text" id="calc-term" class="text-right text-lg font-black text-slate-900 focus:outline-none w-12" value="20">
                                        <span class="ml-1 text-lg font-black text-slate-900">лет</span>
                                    </div>
                                </div>
                                <input type="range" id="calc-term-range" min="1" max="30" step="1" value="20" class="w-full">
                                <div class="flex justify-between text-[10px] text-slate-400 font-semibold"><span>1 год</span><span>30 лет</span></div>
                            </div>

                            <!-- Rate -->
                            <div class="space-y-2">
                                <div class="flex justify-between items-center">
                                    <span class="text-sm font-bold text-slate-500">Годовая процентная ставка</span>
                                    <div class="flex items-center">
                                        <input type="text" id="calc-rate" class="text-right text-lg font-black text-slate-900 focus:outline-none w-16" value="9.5">
                                        <span class="ml-1 text-lg font-black text-slate-900">%</span>
                                    </div>
                                </div>
                                <input type="range" id="calc-rate-range" min="1" max="25" step="0.1" value="9.5" class="w-full">
                                <div class="flex justify-between text-[10px] text-slate-400 font-semibold"><span>1.0%</span><span>25.0%</span></div>
                            </div>

                            <!-- Comprehensive Result Block -->
                            <div class="bg-slate-900 text-white rounded-2xl p-6 sm:p-8 relative overflow-hidden shadow-inner">
                                <div class="absolute -right-16 -top-16 w-44 h-44 bg-brand/20 rounded-full blur-2xl"></div>
                                <div class="relative z-10 grid grid-cols-1 sm:grid-cols-2 gap-6 items-center">
                                    <div class="text-center sm:text-left space-y-1">
                                        <span class="text-[10px] uppercase font-bold tracking-widest text-slate-400">Ваш ежемесячный платеж</span>
                                        <h3 class="text-3xl sm:text-4xl font-black text-transparent bg-clip-text bg-gradient-to-r from-pink-500 via-purple-400 to-indigo-400" id="main-result">89 540 ₽</h3>
                                    </div>
                                    <div class="space-y-2 text-xs border-t sm:border-t-0 sm:border-l border-white/10 pt-4 sm:pt-0 sm:pl-6 text-slate-300">
                                        <div class="flex justify-between"><span>Необходимый доход:</span><strong class="text-white" id="calc-req-income">149 230 ₽</strong></div>
                                        <div class="flex justify-between"><span>Сумма кредита:</span><strong class="text-white" id="calc-total-loan">12 000 000 ₽</strong></div>
                                        <div class="flex justify-between"><span>Общая переплата:</span><strong class="text-white" id="calc-total-overpayment">9 489 600 ₽</strong></div>
                                    </div>
                                </div>
                            </div>

                            <!-- Submit action -->
                            <button onclick="openModal('Полная заявка по расчету')" class="w-full bg-gradient-brand text-white py-5 rounded-2xl font-bold shadow-lg shadow-purple-500/10 hover:opacity-95 transition-opacity">
                                Отправить расчет на одобрение в 20 банков
                            </button>

                        </div>
                    </div>
                </div>
            </section>
        </div>

        <!-- 4. TAB: ABOUT COMPANY (TAB-ABOUT) -->
        <div id="tab-about" class="tab-content">
            <section class="py-12 md:py-16">
                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center mb-16">
                        <div class="space-y-6">
                            <span class="text-xs bg-purple-100 text-purple-700 font-bold px-3 py-1 rounded-full uppercase">Кто мы такие</span>
                            <h2 class="text-3xl sm:text-4xl font-black text-slate-900 leading-tight">Мы — команда профессионалов по интеграции выгодной ипотеки</h2>
                            <p class="text-slate-600 text-sm leading-relaxed">
                                Benefit — это современная финтех-компания, работающая как единый шлюз одобрения ипотеки. Мы разработали программный продукт, который мгновенно анализирует кредитный рейтинг заемщика и отправляет подготовленный пакет документов сразу по защищенным API-каналам во все крупнейшие коммерческие банки.
                            </p>
                            <div class="grid grid-cols-2 gap-4">
                                <div class="bg-white p-4 rounded-xl border border-slate-100">
                                    <div class="text-2xl font-black text-brand">11+ лет</div>
                                    <p class="text-[10px] text-slate-400">Успешного опыта на рынке</p>
                                </div>
                                <div class="bg-white p-4 rounded-xl border border-slate-100">
                                    <div class="text-2xl font-black text-pink-600">4.3 млрд ₽</div>
                                    <p class="text-[10px] text-slate-400">Суммарно выданных ипотек</p>
                                </div>
                            </div>
                        </div>
                        <div class="relative rounded-3xl overflow-hidden shadow-xl min-h-[350px]">
                            <img src="https://images.unsplash.com/photo-1600880292203-757bb62b4baf?auto=format&fit=crop&w=1200&q=80" alt="Team meeting" class="absolute inset-0 w-full h-full object-cover">
                        </div>
                    </div>

                    <!-- TEAM MEMBERS -->
                    <div class="text-center max-w-2xl mx-auto mb-12">
                        <h3 class="text-2xl font-black text-slate-900">
                        </div>
                    </div>
                </div>
            </section>
        </div>

        <!-- 5. TAB: REVIEWS & FAQ (TAB-REVIEWS) -->
        <div id="tab-reviews" class="tab-content">
            <section class="py-12 md:py-16">
                <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-16">
                    
                    <!-- REVIEWS SECTION -->
                    <div>
                        <div class="text-center max-w-2xl mx-auto mb-10">
                            <h2 class="text-3xl font-black text-slate-900">Отзывы клиентов</h2>
                            <p class="text-slate-500 text-xs mt-1">Их истории успеха с приобретением недвижимости благодаря нашему сервису</p>
                        </div>

                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                            <!-- Review 1 -->
                            <div class="bg-white p-6 rounded-2xl border border-slate-100 space-y-4">
                                <div class="flex items-center space-x-3">
                                    <div class="w-10 h-10 rounded-full bg-slate-200 overflow-hidden">
                                        <img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=150&h=150&q=80" alt="Avatar" class="w-full h-full object-cover">
                                    </div>
                                    <div>
                                        <h4 class="font-bold text-sm text-slate-900">Ольга Смирнова</h4>
                                        <p class="text-[10px] text-slate-400">Одобрена семейная ипотека</p>
                                    </div>
                                </div>
                                <p class="text-xs text-slate-600 leading-relaxed">
                                    «Огромное спасибо Benefit за помощь! Нам отказали два банка из-за неофициального заработка мужа. Брокеры подготовили документы и получили одобрение под 6% всего за один рабочий день. Фантастика!»
                                </p>
                            </div>

                            <!-- Review 2 -->
                            <div class="bg-white p-6 rounded-2xl border border-slate-100 space-y-4">
                                <div class="flex items-center space-x-3">
                                    <div class="w-10 h-10 rounded-full bg-slate-200 overflow-hidden">
                                        <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&w=150&h=150&q=80" alt="Avatar" class="w-full h-full object-cover">
                                    </div>
                                    <div>
                                        <h4 class="font-bold text-sm text-slate-900">Игорь Кузнецов</h4>
                                        <p class="text-[10px] text-slate-400">Одобрена IT-ипотека</p>
                                    </div>
                                </div>
                                <p class="text-xs text-slate-600 leading-relaxed">
                                    «Прекрасный сервис! Быстро рассчитал ежемесячный платеж в калькуляторе на сайте, оставил заявку. Со мной связалась Елена, ответила на все каверзные вопросы. Одобрили самую низкую ставку. Рекомендую!»
                                </p>
                            </div>
                        </div>
                    </div>

                    <!-- FAQ ACCORDION -->
                    <div>
                        <div class="text-center max-w-2xl mx-auto mb-10">
                            <h2 class="text-3xl font-black text-slate-900">Часто задаваемые вопросы</h2>
                            <p class="text-slate-500 text-xs mt-1">Ответы на самые важные вопросы заемщиков</p>
                        </div>

                        <div class="space-y-4">
                            <!-- Accordion 1 -->
                            <div class="bg-white rounded-2xl border border-slate-100 overflow-hidden">
                                <button onclick="toggleAccordion('faq-1')" class="w-full px-6 py-5 flex justify-between items-center text-left text-sm font-bold text-slate-800 hover:bg-slate-50">
                                    <span>Какие документы необходимы для подачи общей заявки?</span>
                                    <svg id="faq-icon-faq-1" class="w-5 h-5 text-slate-400 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                                </button>
                                <div id="faq-1" class="hidden px-6 pb-5 text-xs text-slate-500 leading-relaxed border-t border-slate-50 pt-4">
                                    Для первичной подачи достаточно паспорта гражданина РФ и СНИЛС. Дополнительные документы (справки по форме банка, трудовая книжка) могут потребоваться в сложных случаях, но наши брокеры помогут собрать их в электронном формате без очередей.
                                </div>
                            </div>

                            <!-- Accordion 2 -->
                            <div class="bg-white rounded-2xl border border-slate-100 overflow-hidden">
                                <button onclick="toggleAccordion('faq-2')" class="w-full px-6 py-5 flex justify-between items-center text-left text-sm font-bold text-slate-800 hover:bg-slate-50">
                                    <span>Сколько стоят услуги компании Benefit?</span>
                                    <svg id="faq-icon-faq-2" class="w-5 h-5 text-slate-400 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                                </button>
                                <div id="faq-2" class="hidden px-6 pb-5 text-xs text-slate-500 leading-relaxed border-t border-slate-50 pt-4">
                                    В большинстве случаев наши услуги полностью **бесплатны для клиентов**, стоимость рассчитывается индивидуально и фиксируется в договоре.
                                </div>
                            </div>

                            <!-- Accordion 3 -->
                            <div class="bg-white rounded-2xl border border-slate-100 overflow-hidden">
                                <button onclick="toggleAccordion('faq-3')" class="w-full px-6 py-5 flex justify-between items-center text-left text-sm font-bold text-slate-800 hover:bg-slate-50">
                                    <span>Как вы снижаете ставку, заявленную самим банком?</span>
                                    <svg id="faq-icon-faq-3" class="w-5 h-5 text-slate-400 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                                </button>
                                <div id="faq-3" class="hidden px-6 pb-5 text-xs text-slate-500 leading-relaxed border-t border-slate-50 pt-4">
                                    Как крупный агрегатор, компания Benefit имеет преференции (скидки) от банков. При подаче через нашу систему банки снижают стандартную ставку на 0.3% - 1.1% годовых, что экономит сотни тысяч рублей на весь период кредитования.
                                </div>
                            </div>
                        </div>
                    </div>

                </div>
            </section>
        </div>

    </main>

    <!-- FOOTER -->
    <footer class="bg-brand-deep text-slate-400 py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-12 border-b border-white/5 pb-12">
                
                <!-- Logo widget -->
                <div class="space-y-4">
                    <a href="#" onclick="switchTab('tab-home')" class="flex items-center space-x-3">
                        <div class="w-10 h-10 flex-shrink-0">
                            <!-- SVG Logo Duplicate -->
                            <svg viewBox="0 0 100 100" class="w-full h-full" fill="none" xmlns="http://www.w3.org/2000/svg">
                                <path d="M 28 10 H 48 V 44 C 58 36, 85 42, 85 66 C 85 86, 64 88, 48 88 H 28 Z" fill="url(#logo-exact-grad)" />
                                <path d="M 61 49 L 67 54.2 V 49 H 71 V 57.7 L 77 63 H 72 V 81 H 50 V 63 H 45 Z" fill="#ffffff" />
                                <path d="M 61 64.5 C 62.9 64.5, 64.5 66.1, 64.5 68 C 64.5 69.5, 63.5 70.8, 62.1 71.3 L 63.8 77 H 58.2 L 59.9 71.3 C 58.5 70.8, 57.5 69.5, 57.5 68 C 57.5 66.1, 59.1 64.5, 61 64.5 Z" fill="url(#logo-exact-grad)" />
                            </svg>
                        </div>
                        <span class="text-2xl font-black text-white">benefit</span>
                    </a>
                    <p class="text-xs text-slate-500 leading-relaxed">
                        Умные финансовые шлюзы одобрения ипотеки. Официальный партнер 20+ банков России.
                    </p>
                </div>

                <!-- Nav block 1 -->
                <div class="space-y-4">
                    <h4 class="text-xs font-bold text-white uppercase tracking-wider">Портал</h4>
                    <ul class="space-y-2.5 text-xs">
                        <li><button onclick="switchTab('tab-home')" class="hover:text-white transition-colors">Главная страница</button></li>
                        <li><button onclick="switchTab('tab-programs')" class="hover:text-white transition-colors">Ипотечные программы</button></li>
                        <li><button onclick="switchTab('tab-calc')" class="hover:text-white transition-colors">Калькулятор платежей</button></li>
                        <li><button onclick="switchTab('tab-about')" class="hover:text-white transition-colors">Команда и офис</button></li>
                    </ul>
                </div>

                <!-- Nav block 2 -->
                <div class="space-y-4">
                    <h4 class="text-xs font-bold text-white uppercase tracking-wider">Контакты поддержки</h4>
                    <ul class="space-y-2 text-xs">
                        <li class="flex items-center gap-2">
                            <svg class="w-4 h-4 text-brand" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.94.725l.548 2.2a1 1 0 01-.321.988l-1.305.98a10.582 10.582 0 004.872 4.872l.98-1.305a1 1 0 01.988-.321l2.2.548a1 1 0 01.725.94V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
                            <a href="tel:+79225222100" class="hover:text-white transition-colors font-bold text-slate-300">8 (922) 522-21-00</a>
                        </li>
                        <li class="flex items-center gap-2">
                            <svg class="w-4 h-4 text-brand" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg>
                            <a href="mailto:info@benefit.ru" class="hover:text-white transition-colors">Benefit2@bk.ru</a>
                        </li>
                    </ul>
                </div>

                <!-- Location -->
                <div class="space-y-4">
                    <h4 class="text-xs font-bold text-white uppercase tracking-wider">Головной офис</h4>
                    <p class="text-xs text-slate-500 leading-normal">
                        г. Москва, Пресненская наб., 12, ММДЦ «Москва-Сити», Башня «Федерация», 45 этаж, офис 4520
                    </p>
                </div>

            </div>

            <!-- Footer sub -->
            <div class="pt-8 flex flex-col sm:flex-row justify-between items-center text-[10px] text-slate-600 gap-4">
                <p>© Benefit. Все права защищены законом.</p>
                <div class="flex space-x-6">
                    <a href="#" class="hover:text-slate-400">Политика безопасности персональных данных</a>
                    <a href="#" class="hover:text-slate-400">Публичная оферта</a>
                </div>
            </div>
        </div>
    </footer>

    <!-- DYNAMIC LEAD CAPTURE MODAL -->
    <div id="modal" class="fixed inset-0 bg-slate-950/80 backdrop-blur-sm z-50 flex items-center justify-center opacity-0 pointer-events-none transition-all duration-300">
        <div class="bg-white rounded-3xl p-8 max-w-md w-full mx-4 shadow-2xl border border-slate-100 transform scale-95 transition-all duration-300 relative" id="modal-content">
            <button onclick="closeModal()" class="absolute top-5 right-5 text-slate-400 hover:text-slate-600">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>

            <!-- Lead Form -->
            <div id="modal-form-content">
                <h3 class="text-2xl font-black text-slate-900 mb-2" id="modal-title">Подать заявку</h3>
                <p class="text-xs text-slate-500 mb-6">Заполните поля для мгновенной отправки предварительного скоринга.</p>
                
                <form onsubmit="handleFormSubmit(event)" class="space-y-4">
                    <div>
                        <label class="text-[10px] font-bold uppercase tracking-wider text-slate-400">Ваше имя</label>
                        <input type="text" required placeholder="Константин" class="w-full mt-1 bg-slate-50 border border-slate-200 focus:border-brand focus:ring-1 focus:ring-brand rounded-xl px-4 py-3 text-sm text-slate-800 outline-none transition-all">
                    </div>

                    <div>
                        <label class="text-[10px] font-bold uppercase tracking-wider text-slate-400">Телефон обратной связи</label>
                        <input type="tel" required placeholder="+7 (922) 522-21-00" value="+7" class="w-full mt-1 bg-slate-50 border border-slate-200 focus:border-brand focus:ring-1 focus:ring-brand rounded-xl px-4 py-3 text-sm text-slate-800 outline-none transition-all">
                    </div>

                    <button type="submit" class="w-full bg-gradient-brand text-white font-bold py-4 rounded-xl hover:opacity-95 shadow-md mt-4 text-xs tracking-wider">
                        Начать процесс одобрения
                    </button>
                    <p class="text-[9px] text-center text-slate-400 leading-normal">Отправляя заявку, вы соглашаетесь с регламентом обработки персональной информации.</p>
                </form>
            </div>

            <!-- Success screen -->
            <div id="modal-success-content" class="hidden text-center py-8 space-y-4">
                <div class="w-16 h-16 bg-emerald-50 text-emerald-600 rounded-full flex items-center justify-center mx-auto shadow-sm">
                    <svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
                </div>
                <h3 class="text-2xl font-black text-slate-900">Отправлено успешно</h3>
                <p class="text-xs text-slate-500 max-w-xs mx-auto leading-relaxed">Данные скоринга отправлены в банковские процессинговые центры. Мы позвоним вам на протяжении 10 минут с первыми готовыми лимитами одобрения.</p>
                <button onclick="closeModal()" class="bg-slate-100 text-slate-700 px-6 py-2.5 rounded-xl font-bold text-xs hover:bg-slate-200 transition-colors mt-4">
                    Отлично, спасибо
                </button>
            </div>
        </div>
    </div>

    <!-- MAIN PORTAL SCRIPTS -->
    <script>
        // Tab router (SPA Mechanism)
        const tabs = ['tab-home', 'tab-programs', 'tab-calc', 'tab-about', 'tab-reviews'];
        
        function switchTab(targetTabId) {
            tabs.forEach(tabId => {
                const el = document.getElementById(tabId);
                const btn = document.getElementById(`nav-${tabId}`);
                
                if (tabId === targetTabId) {
                    el.classList.add('active');
                    if (btn) {
                        btn.classList.add('bg-white', 'text-slate-900', 'shadow-sm');
                        btn.classList.remove('text-slate-600');
                    }
                } else {
                    el.classList.remove('active');
                    if (btn) {
                        btn.classList.remove('bg-white', 'text-slate-900', 'shadow-sm');
                        btn.classList.add('text-slate-600');
                    }
                }
            });
            // Auto scroll to top of viewport
            window.scrollTo({ top: 0, behavior: 'smooth' });
            // Close mobile navigation menu if open
            document.getElementById('mobile-menu').classList.add('hidden');
        }

        // Program catalog presets loading into Calculator dynamically
        function presetCalc(prop, down, term, rate) {
            document.getElementById('calc-prop-range').value = prop;
            document.getElementById('calc-prop').value = formatNumber(prop);

            document.getElementById('calc-down-range').value = down;
            document.getElementById('calc-down').value = formatNumber(down);

            document.getElementById('calc-term-range').value = term;
            document.getElementById('calc-term').value = term;

            document.getElementById('calc-rate-range').value = rate;
            document.getElementById('calc-rate').value = rate;

            // Run math recalculations & navigate to calculator tab
            calculateMainMortgage();
            switchTab('tab-calc');
        }

        // Quick Selector logic from Home Page
        function processQuickSelection() {
            const purpose = document.getElementById('home-purpose').value;
            if (purpose === 'it') {
                presetCalc(12000000, 2500000, 20, 6.0);
            } else if (purpose === 'fam') {
                presetCalc(15000000, 3100000, 25, 6.0);
            } else if (purpose === 'sec') {
                presetCalc(10000000, 2000000, 20, 17.2);
            } else if (purpose === 'ref') {
                presetCalc(8000000, 0, 15, 12.5);
            } else {
                presetCalc(12000000, 2400000, 15, 16.5);
            }
        }
    </script>

    <!-- CALCULATOR BACKEND MATHEMATICS -->
    <script>
        const calcProp = document.getElementById('calc-prop');
        const calcPropRange = document.getElementById('calc-prop-range');

        const calcDown = document.getElementById('calc-down');
        const calcDownRange = document.getElementById('calc-down-range');
        const calcDownMinTxt = document.getElementById('calc-down-min-txt');

        const calcTerm = document.getElementById('calc-term');
        const calcTermRange = document.getElementById('calc-term-range');

        const calcRate = document.getElementById('calc-rate');
        const calcRateRange = document.getElementById('calc-rate-range');

        // Output tags
        const mainResultText = document.getElementById('main-result');
        const calcReqIncome = document.getElementById('calc-req-income');
        const calcTotalLoan = document.getElementById('calc-total-loan');
        const calcTotalOverpayment = document.getElementById('calc-total-overpayment');

        function formatNumber(num) {
            return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, " ");
        }

        function cleanNumber(str) {
            return parseInt(str.toString().replace(/\s/g, '')) || 0;
        }

        function calculateMainMortgage() {
            let propVal = cleanNumber(calcProp.value);
            
            // Re-adjust boundaries for first down payment (Min 10% - Max 50%)
            const minDown = Math.round(propVal * 0.1);
            const maxDown = Math.round(propVal * 0.5);

            calcDownRange.min = minDown;
            calcDownRange.max = maxDown;
            calcDownMinTxt.innerText = `10% (${formatNumber(minDown)} ₽)`;

            let downVal = cleanNumber(calcDown.value);

            if (downVal < minDown) {
                downVal = minDown;
                calcDown.value = formatNumber(downVal);
                calcDownRange.value = downVal;
            } else if (downVal > maxDown) {
                downVal = maxDown;
                calcDown.value = formatNumber(downVal);
                calcDownRange.value = downVal;
            }

            const termYears = parseFloat(calcTerm.value) || 0;
            const rateVal = parseFloat(calcRate.value) || 0;

            const loanAmount = Math.max(0, propVal - downVal);
            calcTotalLoan.innerText = `${formatNumber(loanAmount)} ₽`;

            // Annuity Math Formula
            let monthlyPayment = 0;
            let totalOverpayment = 0;
            let requiredIncome = 0;

            if (loanAmount > 0 && termYears > 0) {
                const monthlyRate = (rateVal / 12) / 100;
                const totalMonths = termYears * 12;

                if (monthlyRate === 0) {
                    monthlyPayment = Math.round(loanAmount / totalMonths);
                } else {
                    monthlyPayment = Math.round(
                        loanAmount * (monthlyRate * Math.pow(1 + monthlyRate, totalMonths)) / 
                        (Math.pow(1 + monthlyRate, totalMonths) - 1)
                    );
                }

                totalOverpayment = Math.max(0, (monthlyPayment * totalMonths) - loanAmount);
                // Safe standard credit risk requirement limit (payment should not exceed 60% of personal income)
                requiredIncome = Math.round(monthlyPayment / 0.6);
            }

            mainResultText.innerText = `${formatNumber(monthlyPayment)} ₽`;
            calcReqIncome.innerText = `${formatNumber(requiredIncome)} ₽`;
            calcTotalOverpayment.innerText = `${formatNumber(totalOverpayment)} ₽`;
        }

        // Event hooks
        function bindSync(slider, inputField, recalculate) {
            slider.addEventListener('input', (e) => {
                inputField.value = formatNumber(e.target.value);
                recalculate();
            });

            inputField.addEventListener('blur', () => {
                let value = cleanNumber(inputField.value);
                if (value < slider.min) value = slider.min;
                if (value > slider.max) value = slider.max;
                slider.value = value;
                inputField.value = formatNumber(value);
                recalculate();
            });

            inputField.addEventListener('keydown', (e) => {
                if (e.key === 'Enter') {
                    inputField.blur();
                }
            });
        }

        // Initialize sync patterns
        bindSync(calcPropRange, calcProp, calculateMainMortgage);
        bindSync(calcTermRange, calcTerm, calculateMainMortgage);
        
        // Custom sync downpayment to prevent input lockups
        calcDownRange.addEventListener('input', (e) => {
            calcDown.value = formatNumber(e.target.value);
            calculateMainMortgage();
        });
        calcDown.addEventListener('blur', () => {
            let val = cleanNumber(calcDown.value);
            const min = parseInt(calcDownRange.min);
            const max = parseInt(calcDownRange.max);
            if (val < min) val = min;
            if (val > max) val = max;
            calcDownRange.value = val;
            calcDown.value = formatNumber(val);
            calculateMainMortgage();
        });
        calcDown.addEventListener('keydown', (e) => { if (e.key === 'Enter') calcDown.blur(); });

        // Rate Sync custom
        calcRateRange.addEventListener('input', (e) => {
            calcRate.value = e.target.value;
            calculateMainMortgage();
        });
        calcRate.addEventListener('blur', () => {
            let val = parseFloat(calcRate.value) || 1;
            if (val < calcRateRange.min) val = calcRateRange.min;
            if (val > calcRateRange.max) val = calcRateRange.max;
            calcRateRange.value = val;
            calcRate.value = val;
            calculateMainMortgage();
        });
        calcRate.addEventListener('keydown', (e) => { if (e.key === 'Enter') calcRate.blur(); });

        // Init calculations
        calculateMainMortgage();
    </script>

    <!-- INTERFACE UX SCRIPT -->
    <script>
        // Responsive Menu Toggle
        const menuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');

        menuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Modal triggers
        const modal = document.getElementById('modal');
        const modalContent = document.getElementById('modal-content');
        const modalTitle = document.getElementById('modal-title');
        const formContent = document.getElementById('modal-form-content');
        const successContent = document.getElementById('modal-success-content');

        function openModal(titleText = 'Подать заявку') {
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

        function handleFormSubmit(event) {
            event.preventDefault();
            formContent.classList.add('hidden');
            successContent.classList.remove('hidden');
        }

        modal.addEventListener('click', (e) => {
            if (e.target === modal) {
                closeModal();
            }
        });

        // Accordion engine
        function toggleAccordion(id) {
            const el = document.getElementById(id);
            const icon = document.getElementById(`faq-icon-${id}`);
            if (el.classList.contains('hidden')) {
                el.classList.remove('hidden');
                icon.classList.add('rotate-180');
            } else {
                el.classList.add('hidden');
                icon.classList.remove('rotate-180');
            }
        }

        // Force select Home navigation highlight upon boot-up
        switchTab('tab-home');
    </script>

<style>
.benefit-contact-links{display:flex;flex-wrap:wrap;gap:10px;margin-top:16px}
.benefit-contact-links a{display:inline-flex;align-items:center;justify-content:center;padding:11px 16px;border-radius:12px;font-size:12px;font-weight:800;text-decoration:none;transition:.2s}
.benefit-contact-links a:hover{transform:translateY(-1px);opacity:.9}
.benefit-telegram{background:#229ed9;color:#fff}.benefit-max{background:#111827;color:#fff}
</style>
<script>
(function(){
 const TELEGRAM='https://t.me/benefithelp';
 const MAX_URL='https://max.ru/89508145097';
 const MAX_TEXT='MAX: 8 (950) 814-50-97';
 function addLinks(){
   const cols=document.querySelectorAll('footer .grid > div');
   const box=cols.length>=3?cols[2]:document.querySelector('footer');
   if(box&&!document.getElementById('benefit-contact-links')){
     const links=document.createElement('div');links.id='benefit-contact-links';links.className='benefit-contact-links';
     links.innerHTML='<a class="benefit-telegram" href="'+TELEGRAM+'" target="_blank" rel="noopener">✈ Telegram @benefithelp</a><a class="benefit-max" href="'+MAX_URL+'" target="_blank" rel="noopener">💬 Открыть MAX</a>';
     box.appendChild(links);
   }
   const top=document.querySelector('body > div:first-child .flex.justify-between > div:last-child');
   if(top&&!top.querySelector('.benefit-max-top')){
     const a=document.createElement('a');a.className='benefit-max-top hover:text-white transition-colors';a.href=MAX_URL;a.target='_blank';a.rel='noopener';a.textContent=MAX_TEXT;top.appendChild(a);
   }
 }
 function formHandler(event){
   event.preventDefault();
   const form=event.target, inputs=form.querySelectorAll('input');
   const client=inputs[0]?.value.trim()||'не указано';
   const phone=inputs[1]?.value.trim()||'не указан';
   const purpose=document.getElementById('home-purpose');
   const ownership=document.getElementById('home-income');
   const result=document.getElementById('main-result');
   const msg=['Новая заявка Benefit — коммерческое кредитование','', 'Компания / ФИО: '+client,'Телефон: '+phone,'Тип недвижимости: '+(purpose?.value||'не указан'),'Форма собственности: '+(ownership?.value||'не указана'),'Расчёт: '+(result?.textContent.trim()||'не рассчитан'),'','Связь в MAX: '+MAX_TEXT].join('\n');
   window.open(TELEGRAM+'?text='+encodeURIComponent(msg),'_blank','noopener');
   document.getElementById('modal-form-content')?.classList.add('hidden');
   document.getElementById('modal-success-content')?.classList.remove('hidden');
 }
 window.addEventListener('DOMContentLoaded',()=>{addLinks();document.querySelectorAll('#modal form').forEach(f=>f.onsubmit=formHandler);});
 window.handleFormSubmit=formHandler;
})();
</script>
</body>
</html>
