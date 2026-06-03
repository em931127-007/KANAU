# KANAU
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>卡那屋 | KanaU Cafe - 官方網站</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Noto+Serif+TC:wght@400;700&family=Noto+Sans+TC:wght@300;400;500&display=swap');
        
        :root {
            --brand-brown: #5d4037;
            --brand-cream: #fdfcf0;
            --brand-gold: #c8a165;
            --brand-soft: #e9e3d4;
        }

        body {
            font-family: 'Noto Sans TC', sans-serif;
            background-color: var(--brand-cream);
            color: var(--brand-brown);
            scroll-behavior: smooth;
        }

        h1, h2, h3, h4, .serif {
            font-family: 'Noto Serif TC', serif;
        }

        .page {
            display: none;
            opacity: 0;
            transition: opacity 0.4s ease-in-out;
        }

        .page.active {
            display: block;
            opacity: 1;
        }

        .nav-link {
            position: relative;
            padding-bottom: 2px;
            cursor: pointer;
        }
        .nav-link::after {
            content: '';
            position: absolute;
            width: 0;
            height: 1px;
            bottom: 0;
            left: 0;
            background-color: var(--brand-gold);
            transition: width 0.3s;
        }
        .nav-link:hover::after, .nav-active::after {
            width: 100%;
        }

        .category-tab.active {
            background-color: var(--brand-brown);
            color: white;
        }

        .glass-card {
            background: rgba(255, 255, 255, 0.6);
            backdrop-filter: blur(5px);
            border: 1px solid rgba(255, 255, 255, 0.3);
        }
    </style>
</head>
<body>

    <!-- 全域功能 Top Bar -->
    <div class="bg-stone-800 text-stone-300 text-[10px] py-2 px-6">
        <div class="max-w-7xl mx-auto flex justify-between items-center">
            <div class="flex space-x-4">
                <span class="flex items-center"><span class="w-2 h-2 bg-green-500 rounded-full mr-2"></span> 營業中：排隊約 15 分鐘</span>
                <span class="hidden md:inline border-l border-stone-600 pl-4">最新消息 : 美式肉桂捲上市</span>
            </div>
            <div class="flex space-x-4 items-center uppercase tracking-tighter">
                
        
                <button class="hover:text-white">交通資訊</button>
                <button class="hover:text-white">會員登入</button>
            </div>
        </div>
    </div>

    <!-- 主導覽列 -->
    <nav class="sticky top-0 w-full z-50 bg-white/95 border-b border-stone-100 shadow-sm">
        <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
            <div class="text-2xl font-bold tracking-widest serif cursor-pointer" onclick="navigateTo('home')">
                卡那屋 <span class="text-xs font-light tracking-tighter">KANAU</span>
            </div>
            
            <!-- 電腦版選單 -->
            <div class="hidden lg:flex space-x-8 text-sm font-medium">
                <span onclick="navigateTo('menu')" class="nav-link" id="nav-menu">菜單</span>
                <span onclick="navigateTo('about')" class="nav-link" id="nav-about">關於我們</span>
                <span onclick="navigateTo('vibe')" class="nav-link" id="nav-vibe">空間氛圍</span>
                <span onclick="navigateTo('info')" class="nav-link" id="nav-info">資訊</span>
                <span onclick="navigateTo('shop')" class="nav-link" id="nav-shop">選物/商品</span>
                <span onclick="navigateTo('delivery')" class="nav-link" id="nav-delivery">宅配訂購</span>
            </div>

            <button class="lg:hidden" onclick="toggleMobileMenu()">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7" /></svg>
            </button>
        </div>
        <!-- 手機選單 -->
        <div id="mobile-menu" class="hidden lg:hidden bg-white border-t p-6 flex flex-col space-y-4 text-center">
            <span onclick="navigateTo('menu')">菜單</span>
            <span onclick="navigateTo('about')">關於我們</span>
            <span onclick="navigateTo('vibe')">空間氛圍</span>
            <span onclick="navigateTo('info')">資訊</span>
            <span onclick="navigateTo('shop')">選物/商品</span>
            <span onclick="navigateTo('delivery')">宅配訂購</span>
        </div>
    </nav>

    <main>
        <!-- 首頁 -->
        <section id="page-home" class="page active">
            <div class="relative h-[80vh] flex items-center justify-center overflow-hidden">
                <img src="https://images.unsplash.com/photo-1501339847302-ac426a4a7cbb?auto=format&fit=crop&w=1920&q=80" class="absolute inset-0 w-full h-full object-cover">
                <div class="absolute inset-0 bg-black/30"></div>
                <div class="relative text-center text-white space-y-6 px-6">
                    <h2 class="text-xl tracking-[0.4em] font-light">KANA U — 讓人放鬆休息的角落</h2>
                    <h1 class="text-5xl md:text-8xl serif font-bold">卡那屋</h1>
                    <button onclick="navigateTo('menu')" class="mt-8 px-12 py-4 border border-white hover:bg-white hover:text-black transition duration-500">進入網站</button>
                </div>
            </div>
        </section>

        <!-- 1. 菜單頁 -->
        <section id="page-menu" class="page pt-20 pb-20 px-6">
            <div class="max-w-5xl mx-auto">
                <h2 class="text-3xl serif text-center mb-12">品味菜單</h2>
                <div class="flex justify-center space-x-4 mb-12">
                    <button class="category-tab active px-6 py-2 rounded-full border border-stone-200" onclick="filterMenu('all')">全部</button>
                    <button class="category-tab px-6 py-2 rounded-full border border-stone-200" onclick="filterMenu('drink')">飲品</button>
                    <button class="category-tab px-6 py-2 rounded-full border border-stone-200" onclick="filterMenu('main')">主食</button>
                    <button class="category-tab px-6 py-2 rounded-full border border-stone-200" onclick="filterMenu('dessert')">甜點</button>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                    <div class="p-4 border-b border-stone-200 flex justify-between">
                        <div>
                            <h4 class="font-bold">Americano/美式</h4>   
                        </div>
                        <span class="serif">$180</span>
                    </div>
                    <div class="p-4 border-b border-stone-200 flex justify-between">
                        <div>
                            <h4 class="font-bold">Sicily lemon coffee/西西里</h4>
                        </div>
                        <span class="serif">$180</span>
                    </div>
                    <div class="p-4 border-b border-stone-200 flex justify-between">
                        <div>
                            <h4 class="font-bold">青蔥櫻桃鴨三明治</h4>
                            <p class="text-xs text-stone-400 italic">嚴選櫻桃鴨 / 季節時蔬</p>
                        </div>
                        <span class="serif">$180</span>
                    </div>
                    <div class="p-4 border-b border-stone-200 flex justify-between">
                        <div>
                            <h4 class="font-bold">今日限量：草莓挪威蛋糕</h4>
                            <p class="text-xs text-stone-400 italic">杏仁蛋白酥 / 卡士達鮮奶油</p>
        
                        </div>
                        <span class="serif">$220</span>
                    </div>
                    <div class="p-4 border-b border-stone-200 flex justify-between">
                        <div>
                            <h4 class="font-bold">客製配方豆手沖</h4>
                            <p class="text-xs text-stone-400 italic">可根據心情調整烘焙度</p>
                        </div>
                        <span class="serif">$200</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- 2. 關於我們 -->
        <section id="page-about" class="page pt-20 pb-20 px-6">
            <div class="max-w-6xl mx-auto space-y-24">
                <div class="flex flex-col md:flex-row gap-12 items-center">
                    <div class="md:w-1/2">
                        <img src="https://images.unsplash.com/photo-1554118811-1e0d58224f24?auto=format&fit=crop&w=800&q=80" class="rounded-2xl shadow-lg">
                    </div>
                    <div class="md:w-1/2 space-y-6">
                        <h2 class="text-4xl serif">品牌故事</h2>
                        <p class="text-stone-600 leading-relaxed">「卡那屋 (KanaU)」象徵願望成真。我們希望在每一杯咖啡的氤氳中，為您搭建一個實現小小日常美好的空間。</p>
                        <h4 class="text-xl font-bold serif">主理人 — Ken</h4>
                        <p class="text-stone-600">曾任職於室內設計業，將空間的嚴謹與咖啡的溫柔結合，打造了這間溫暖的卡那屋。</p>
                    </div>
                </div>
                
                <div>
                    <h3 class="text-3xl serif text-center mb-12">貓咪成員</h3>
                    <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
                        <div class="text-center group">
                            <div class="aspect-square bg-stone-200 rounded-full mb-4 overflow-hidden"><img src="https://images.unsplash.com/photo-1514888286974-6c03e2ca1dba?auto=format&fit=crop&w=300&q=80" class="w-full h-full object-cover"></div>
                            <h4 class="font-bold">店長：小墨</h4>
                            <p class="text-xs text-stone-400 italic">負責監督咖啡烘焙</p>
                        </div>
                        <div class="text-center">
                            <div class="aspect-square bg-stone-200 rounded-full mb-4 overflow-hidden"><img src="https://images.unsplash.com/photo-1573865526739-10659fef78a1?auto=format&fit=crop&w=300&q=80" class="w-full h-full object-cover"></div>
                            <h4 class="font-bold">招待：拿鐵</h4>
                            <p class="text-xs text-stone-400 italic">喜歡在午後日光下伸懶腰</p>
                        </div>
                        <!-- ... 更多成員 -->
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. 空間氛圍 -->
        <section id="page-vibe" class="page pt-20 pb-20 px-6">
            <div class="max-w-7xl mx-auto">
                <div class="text-center mb-16">
                    <h2 class="text-4xl serif mb-4">空間氛圍</h2>
                    <p class="text-stone-500">光影、木質與花藝的對話</p>
                </div>
                <div class="grid grid-cols-2 md:grid-cols-4 gap-4 mb-20">
                    <div class="h-64 bg-stone-100"><a href="https://ibb.co/4RVtRQVK"><img src="https://i.ibb.co/fdxFdcxq/fxn-2026-04-13-174451-E1-AD75-DBDC07.jpg" alt="fxn-2026-04-13-174451-E1-AD75-DBDC07" class="w-full h-full object-cover rounded"></div>
                    <div class="h-64 bg-stone-100"><a href="https://ibb.co/Rk1KTZTm"><img src="https://i.ibb.co/tTS6pkpt/fxn-2026-04-13-1843264-B381-F0407-EB.jpg" alt="fxn-2026-04-13-1843264-B381-F0407-EB" class="w-full h-full object-cover rounded"></div>
                    <div class="h-64 bg-stone-100"><img src="https://images.unsplash.com/photo-1493857671297-66f1aba6d7d4?auto=format&fit=crop&w=500&q=80" class="w-full h-full object-cover rounded"></div>
                    <div class="h-64 bg-stone-100"><img src="https://images.unsplash.com/photo-1521017432531-fbd92d768814?auto=format&fit=crop&w=500&q=80" class="w-full h-full object-cover rounded"></div>
                </div>
                <div class="bg-white p-12 rounded-3xl text-center space-y-6 shadow-sm">
                    <h3 class="text-2xl serif">每日一花 — Daily Flower</h3>
                    <p class="italic text-stone-400">今日花語：鬱金香 — 永恆的愛與祝福</p>
                </div>
            </div>
        </section>

        <!-- 4. 資訊頁 -->
        <section id="page-info" class="page pt-20 pb-20 px-6">
            <div class="max-w-4xl mx-auto space-y-16">
                <div class="grid md:grid-cols-2 gap-12">
                    <div class="space-y-6">
                        <h2 class="text-3xl serif">店址資訊</h2>
                        <div class="space-y-2">
                            <p class="font-bold">卡那屋咖啡 | 勤美店</p>
                            <p class="text-stone-500">台中市西區民生路 123 巷 8 號</p>
                        </div>
                        <div class="space-y-2">
                            <p class="font-bold">交通 / 停車</p>
                            <p class="text-stone-500 text-sm">鄰近勤美誠品，步行 5 分鐘即可到達。建議可將車輛停放於公益路地下停車場。</p>
                        </div>
                        <button class="bg-stone-800 text-white px-8 py-3 text-sm">查看 Google 地圖</button>
                    </div>
                    <div class="space-y-6">
                        <h2 class="text-3xl serif">QA 常見問題</h2>
                        <div class="space-y-4">
                            <details class="group border-b border-stone-200 pb-2 cursor-pointer">
                                <summary class="font-medium list-none flex justify-between items-center">可以帶寵物嗎？ <span class="group-open:rotate-180 transition">+</span></summary>
                                <p class="text-sm text-stone-500 mt-2">我們是寵物友善空間！但為考量現場貓咪成員，請務必將寵物繫繩或放置於推車中。</p>
                            </details>
                            <details class="group border-b border-stone-200 pb-2 cursor-pointer">
                                <summary class="font-medium list-none flex justify-between items-center">有提供插座嗎？ <span class="group-open:rotate-180 transition">+</span></summary>
                                <p class="text-sm text-stone-500 mt-2">部分吧台座位有提供插座，歡迎有工作需求的朋友使用。</p>
                            </details>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 5. 選物/商品 -->
        <section id="page-shop" class="page pt-20 pb-20 px-6">
            <div class="max-w-6xl mx-auto">
                <h2 class="text-4xl serif text-center mb-16">選物商品</h2>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <div class="group cursor-pointer">
                        <div class="aspect-[4/5] bg-stone-100 overflow-hidden mb-4 rounded-lg">
                            <img src="https://images.unsplash.com/photo-1544634076-a196a1f44042?auto=format&fit=crop&w=400&q=80" class="w-full h-full object-cover group-hover:scale-105 transition duration-500">
                        </div>
                        <h4 class="font-bold">品牌手作陶杯</h4>
                        <p class="text-sm text-stone-400 mb-2">手感的溫潤，裝載每一天的咖啡</p>
                        <span class="serif">$880</span>
                    </div>
                    <div class="group cursor-pointer">
                        <div class="aspect-[4/5] bg-stone-100 overflow-hidden mb-4 rounded-lg">
                            <img src="https://images.unsplash.com/photo-1559056199-641a0ac8b55e?auto=format&fit=crop&w=400&q=80" class="w-full h-full object-cover group-hover:scale-105 transition duration-500">
                        </div>
                        <h4 class="font-bold">卡那屋配方豆 (227g)</h4>
                        <p class="text-sm text-stone-400 mb-2">中淺焙 / 品牌經典風味</p>
                        <span class="serif">$450</span>
                    </div>
                    <div class="group cursor-pointer">
                        <div class="aspect-[4/5] bg-stone-100 overflow-hidden mb-4 rounded-lg">
                            <img src="https://images.unsplash.com/photo-1582234372722-50d7ccc30e51?auto=format&fit=crop&w=400&q=80" class="w-full h-full object-cover group-hover:scale-105 transition duration-500">
                        </div>
                        <h4 class="font-bold">日系極簡濾杯組</h4>
                        <p class="text-sm text-stone-400 mb-2">專業設計，萃取更穩定</p>
                        <span class="serif">$1,200</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- 6. 宅配訂購 -->
        <section id="page-delivery" class="page pt-20 pb-20 px-6">
            <div class="max-w-4xl mx-auto">
                <div class="bg-stone-800 text-white p-12 rounded-3xl flex flex-col md:flex-row items-center gap-12 mb-16">
                    <div class="md:w-1/2">
                        <h2 class="text-4xl serif mb-4">冷凍巴斯克</h2>
                        <p class="text-stone-300 mb-6">卡那屋人氣 No.1！將店內的溫柔冷凍封存，讓您在家也能享用如同店內的醇厚與綿密。</p>
                        <ul class="text-xs space-y-2 mb-8 opacity-70">
                            <li>• 訂購流程：官網下單 → 簡訊確認 → 5-7日低溫配送</li>
                            <li>• 配送說明：黑貓宅急便低溫配送 (運費 $160)</li>
                        </ul>
                        <button class="bg-white text-stone-900 px-8 py-3 font-bold rounded">立即點我訂購</button>
                    </div>
                    <div class="md:w-1/2">
                        <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&w=600&q=80" class="rounded-xl shadow-2xl rotate-3">
                    </div>
                </div>
                
                <div class="text-center">
                    <h3 class="text-2xl serif mb-8">訂單查詢</h3>
                    <div class="flex max-w-sm mx-auto">
                        <input type="text" placeholder="輸入手機號碼查詢訂單" class="flex-1 border p-3 rounded-l focus:outline-none">
                        <button class="bg-stone-200 px-6 rounded-r">查詢</button>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- 頁尾 -->
    <footer class="bg-white border-t border-stone-100 py-16 px-6">
        <div class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-4 gap-12">
            <div>
                <h4 class="text-xl font-bold serif mb-6">卡那屋 KANAU</h4>
                <p class="text-xs text-stone-400 leading-relaxed">我們致力於創造一個能夠「實現願望」的空間，透過咖啡與甜點，溫暖每一位觀察者的心靈。</p>
            </div>
            <div>
                <h5 class="font-bold text-sm mb-6 uppercase tracking-widest">探索</h5>
                <ul class="text-xs space-y-3 text-stone-500">
                    <li class="cursor-pointer hover:text-stone-800" onclick="navigateTo('menu')">精選菜單</li>
                    <li class="cursor-pointer hover:text-stone-800" onclick="navigateTo('shop')">品牌選物</li>
                    <li class="cursor-pointer hover:text-stone-800" onclick="navigateTo('delivery')">冷凍宅配</li>
                </ul>
            </div>
            <div>
                <h5 class="font-bold text-sm mb-6 uppercase tracking-widest">追蹤我們</h5>
                <div class="flex space-x-4">
                    <span class="w-8 h-8 bg-stone-100 rounded-full"></span>
                    <span class="w-8 h-8 bg-stone-100 rounded-full"></span>
                    <span class="w-8 h-8 bg-stone-100 rounded-full"></span>
                </div>
            </div>
            <div>
                <h5 class="font-bold text-sm mb-6 uppercase tracking-widest">訂閱電子報</h5>
                <div class="flex">
                    <input type="email" placeholder="Email" class="bg-stone-50 border-none p-2 text-xs w-full focus:ring-0">
                    <button class="bg-stone-200 p-2 text-xs">JOIN</button>
                </div>
            </div>
        </div>
        <div class="text-center mt-16 text-[10px] text-stone-400 uppercase tracking-widest">
            &copy; 2026 KANAU CAFE STUDIO. ALL RIGHTS RESERVED.
        </div>
    </footer>

    <script>
        function navigateTo(pageId) {
            const pages = document.querySelectorAll('.page');
            pages.forEach(page => page.classList.remove('active'));
            document.getElementById('page-' + pageId).classList.add('active');

            const navLinks = document.querySelectorAll('.nav-link');
            navLinks.forEach(link => link.classList.remove('nav-active'));
            const activeLink = document.getElementById('nav-' + pageId);
            if(activeLink) activeLink.classList.add('nav-active');

            toggleMobileMenu(true);
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function toggleMobileMenu(forceClose = false) {
            const menu = document.getElementById('mobile-menu');
            if(forceClose) menu.classList.add('hidden');
            else menu.classList.toggle('hidden');
        }

        function filterMenu(category) {
            const tabs = document.querySelectorAll('.category-tab');
            tabs.forEach(tab => tab.classList.remove('active'));
            event.target.classList.add('active');
            // 此處可加入實際的過濾邏輯
        }

        // 初始化
        window.onload = () => {
            // 如果 URL 有 hash 可以自動導航
            navigateTo('home');
        };
    </script>
</body>
</html>
