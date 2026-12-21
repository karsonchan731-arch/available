<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>十萬格領土爭霸戰</title>
    <!-- 載入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 載入 Inter 字體 -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        html, body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Noto Sans TC', sans-serif;
            margin: 0;
            padding: 0;
            overflow: hidden;
            background-color: #020617;
            color: #e2e8f0;
            touch-action: none;
            user-select: none;
            -webkit-user-select: none;
        }
        canvas {
            display: block;
            touch-action: none;
        }
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(15, 23, 42, 0.5);
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(56, 189, 248, 0.35);
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(56, 189, 248, 0.6);
        }
        @keyframes shakeError {
            0%, 100% { transform: translateX(0); }
            20%, 60% { transform: translateX(-6px); }
            40%, 80% { transform: translateX(6px); }
        }
        .shake-error {
            animation: shakeError 0.35s ease-in-out;
        }
    </style>
</head>
<body class="h-screen w-screen flex flex-col bg-slate-950 text-slate-100 overflow-hidden">

    <!-- 頂部導覽列 -->
    <header class="h-12 shrink-0 bg-slate-900/95 border-b border-slate-700/70 px-3 flex items-center justify-between gap-2 z-30">
        <div class="flex items-center gap-2 min-w-0">
            <div class="w-7 h-7 rounded-lg bg-gradient-to-br from-sky-400 to-indigo-500 flex items-center justify-center font-extrabold text-slate-950 text-xs shrink-0 shadow">
                100K
            </div>
            <h1 class="text-sm sm:text-base font-extrabold tracking-tight text-white truncate">十萬格領土爭霸戰</h1>
            <span id="conn-badge" class="hidden sm:inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-bold bg-amber-500/20 text-amber-300 border border-amber-400/40 shrink-0">
                <span class="w-1.5 h-1.5 rounded-full bg-amber-400 animate-pulse"></span>連線中
            </span>
        </div>

        <div class="flex items-center gap-2 shrink-0">
            <div id="user-identity" class="hidden items-center gap-1.5 bg-slate-800/80 border border-slate-700/80 rounded-xl px-2.5 py-1">
                <span id="my-nation-dot" class="w-2.5 h-2.5 rounded-sm bg-slate-500 shrink-0"></span>
                <span id="my-username-label" class="text-xs font-bold text-white max-w-[80px] truncate">--</span>
                <span id="my-nation-label" class="hidden md:inline text-[11px] text-slate-400 max-w-[90px] truncate">（無國家）</span>
            </div>
            <button id="logout-btn" class="hidden bg-rose-500/15 hover:bg-rose-500/30 text-rose-300 border border-rose-500/40 rounded-xl px-2.5 py-1 text-xs font-bold transition cursor-pointer">
                登出
            </button>
            <button id="toggle-sidebar-btn" class="lg:hidden bg-sky-500/20 hover:bg-sky-500/35 text-sky-300 border border-sky-400/40 rounded-xl px-2.5 py-1 text-xs font-bold transition cursor-pointer">
                面板
            </button>
        </div>
    </header>

    <!-- 主內容區 -->
    <div class="flex-1 flex relative overflow-hidden">

        <!-- 左側遊戲地圖區 -->
        <main id="map-container" class="flex-1 relative overflow-hidden bg-slate-950 cursor-grab active:cursor-grabbing">
            <canvas id="game-canvas" class="w-full h-full"></canvas>

            <!-- 放置首都提示橫幅 -->
            <div id="capital-banner" class="hidden absolute top-3 left-1/2 -translate-x-1/2 z-20 bg-emerald-500/95 text-slate-950 px-4 py-2 rounded-2xl shadow-xl font-extrabold text-xs sm:text-sm flex items-center gap-3 max-w-[92vw]">
                <span class="truncate">請在地圖上點選一塊「無主地」作為國家首都！</span>
                <button id="cancel-capital-btn" class="bg-slate-950/20 hover:bg-slate-950/35 text-slate-950 px-2.5 py-1 rounded-xl text-xs font-bold shrink-0 cursor-pointer">
                    取消
                </button>
            </div>

            <!-- 左上角縮放控制按鈕 -->
            <div class="absolute top-3 left-3 z-20 flex flex-col gap-1.5">
                <button id="zoom-in-btn" title="放大" class="w-9 h-9 bg-slate-900/90 hover:bg-slate-800 border border-slate-700/80 rounded-xl text-white font-bold text-base shadow-lg cursor-pointer transition">+</button>
                <button id="zoom-out-btn" title="縮小" class="w-9 h-9 bg-slate-900/90 hover:bg-slate-800 border border-slate-700/80 rounded-xl text-white font-bold text-base shadow-lg cursor-pointer transition">−</button>
                <button id="center-capital-btn" title="回到首都" class="w-9 h-9 bg-slate-900/90 hover:bg-slate-800 border border-slate-700/80 rounded-xl text-sky-300 font-bold text-xs shadow-lg cursor-pointer transition">家</button>
            </div>

            <!-- 左下角領土查看與行動卡片（兩段式操作） -->
            <div id="tile-info-card" class="pointer-events-auto absolute bottom-3 left-3 z-20 bg-slate-900/95 backdrop-blur border border-slate-700/80 rounded-2xl p-3 w-64 sm:w-72 shadow-2xl transition-all duration-150">
                <div class="flex items-center justify-between gap-2 mb-1.5">
                    <div class="flex items-center gap-2 min-w-0">
                        <span id="info-color-swatch" class="w-3.5 h-3.5 rounded-sm bg-slate-700 border border-white/20 shrink-0"></span>
                        <span id="info-nation-name" class="text-xs font-extrabold text-white truncate">無主領土</span>
                        <span id="info-relation-badge" class="text-[9px] font-bold px-1.5 py-0.5 rounded-md bg-slate-800 text-slate-300 border border-slate-700 shrink-0">無主</span>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                        <span id="info-coords" class="text-[10px] font-mono text-slate-400">(0, 0)</span>
                        <button id="close-tile-card-btn" type="button" title="取消選取 (Esc)" class="hidden w-5 h-5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 hover:text-white flex items-center justify-center text-xs font-bold leading-none cursor-pointer transition">×</button>
                    </div>
                </div>
                <div class="grid grid-cols-2 gap-1 text-[11px] mb-1.5">
                    <div class="text-slate-400">佔領點數：<span id="info-hp" class="font-bold text-white">0</span></div>
                    <div class="text-slate-400 text-right truncate" id="info-adjacency">--</div>
                </div>
                <div id="info-action-hint" class="text-[10px] font-semibold text-sky-300 truncate">
                    點擊地圖上的領土查看詳情與行動選項
                </div>
                <div id="tile-action-container" class="hidden mt-2.5 pt-2 border-t border-slate-800">
                    <button id="tile-action-btn" type="button" class="w-full py-2 px-3 rounded-xl text-xs font-extrabold transition shadow cursor-pointer flex items-center justify-center gap-1.5">
                        執行行動
                    </button>
                </div>
            </div>

            <!-- 右下角可點擊小地圖 -->
            <div class="absolute bottom-3 right-3 z-20 bg-slate-900/90 border border-slate-700/80 rounded-xl p-1.5 shadow-2xl hidden sm:block">
                <canvas id="minimap-canvas" width="160" height="100" class="rounded-lg cursor-pointer border border-slate-800"></canvas>
                <div class="text-[9px] text-slate-400 text-center mt-0.5 font-mono">點擊小地圖快速跳轉</div>
            </div>
        </main>

        <!-- 右側側邊欄 -->
        <aside id="sidebar" class="fixed lg:static inset-y-0 right-0 top-12 lg:top-0 w-80 max-w-[90vw] bg-slate-900/95 backdrop-blur border-l border-slate-700/70 flex flex-col z-40 transform translate-x-full lg:translate-x-0 transition-transform duration-200 shadow-2xl lg:shadow-none">
            <div class="grid grid-cols-4 gap-1 p-2 border-b border-slate-700/60 shrink-0">
                <button data-tab="nations" class="tab-btn bg-sky-500/20 text-sky-300 border border-sky-400/40 rounded-xl py-2 text-[11px] font-bold transition cursor-pointer">國家排行</button>
                <button data-tab="diplomacy" class="tab-btn text-slate-400 hover:text-white border border-transparent rounded-xl py-2 text-[11px] font-bold transition cursor-pointer">外交</button>
                <button data-tab="comments" class="tab-btn text-slate-400 hover:text-white border border-transparent rounded-xl py-2 text-[11px] font-bold transition cursor-pointer">留言板</button>
                <button data-tab="guide" class="tab-btn text-slate-400 hover:text-white border border-transparent rounded-xl py-2 text-[11px] font-bold transition cursor-pointer">說明</button>
            </div>

            <!-- 國家排行分頁 -->
            <div id="tab-nations" class="tab-content flex-1 flex flex-col overflow-y-auto p-3 gap-3">
                <div class="grid grid-cols-3 gap-1.5 text-center">
                    <div class="bg-slate-950/70 border border-slate-800 rounded-xl py-2 px-1">
                        <div class="text-[10px] text-slate-400">總格數</div>
                        <div class="text-xs font-extrabold text-white">100,000</div>
                    </div>
                    <div class="bg-slate-950/70 border border-slate-800 rounded-xl py-2 px-1">
                        <div class="text-[10px] text-slate-400">已佔領</div>
                        <div id="stat-claimed" class="text-xs font-extrabold text-sky-300">0</div>
                    </div>
                    <div class="bg-slate-950/70 border border-slate-800 rounded-xl py-2 px-1">
                        <div class="text-[10px] text-slate-400">國家數</div>
                        <div id="stat-nations" class="text-xs font-extrabold text-emerald-300">0</div>
                    </div>
                </div>

                <div class="bg-slate-950/70 border border-slate-700/70 rounded-2xl p-3 space-y-2.5">
                    <h2 class="text-xs font-extrabold text-white">建立新國家</h2>
                    <input id="new-nation-name" type="text" maxlength="12" placeholder="輸入國家名稱（1～12 字）" class="w-full bg-slate-900 border border-slate-700 focus:border-sky-400 rounded-xl px-3 py-2 text-xs text-white outline-none transition">
                    <div class="flex items-center justify-between gap-2">
                        <span class="text-[11px] text-slate-400">代表色：</span>
                        <input id="new-nation-color" type="color" value="#38bdf8" class="w-10 h-7 rounded-lg bg-transparent border border-slate-700 cursor-pointer">
                    </div>
                    <button id="create-nation-btn" class="w-full bg-gradient-to-r from-sky-500 to-indigo-500 hover:from-sky-400 hover:to-indigo-400 text-white font-bold text-xs py-2 rounded-xl shadow transition cursor-pointer">
                        建立國家並選擇首都
                    </button>
                </div>

                <div class="space-y-2">
                    <h3 class="text-xs font-bold text-slate-300">國家領土排行榜</h3>
                    <div id="nations-list" class="space-y-2">
                        <div class="text-center text-slate-500 py-4 text-xs border border-dashed border-slate-800 rounded-2xl">
                            目前尚無國家，快來建立第一個帝國！
                        </div>
                    </div>
                </div>
            </div>

            <!-- 外交分頁 -->
            <div id="tab-diplomacy" class="tab-content hidden flex-1 flex flex-col overflow-y-auto p-3 gap-3">
                <div id="diplomacy-no-nation" class="text-center text-slate-400 py-8 text-xs border border-dashed border-slate-700 rounded-2xl">
                    請先建立或加入一個國家，即可參與外交與結盟投票！
                </div>

                <div id="diplomacy-content" class="hidden space-y-3">
                    <div class="grid grid-cols-2 gap-2">
                        <div class="bg-cyan-500/10 border border-cyan-400/30 rounded-2xl p-2.5">
                            <div class="text-[10px] font-bold text-cyan-300 mb-1">盟國 (Allies)</div>
                            <div id="diplomacy-allies-list" class="space-y-1 text-[11px] text-slate-300"><span class="text-slate-500">無</span></div>
                        </div>
                        <div class="bg-rose-500/10 border border-rose-400/30 rounded-2xl p-2.5">
                            <div class="text-[10px] font-bold text-rose-300 mb-1">敵國 (Enemies)</div>
                            <div id="diplomacy-enemies-list" class="space-y-1 text-[11px] text-slate-300"><span class="text-slate-500">無</span></div>
                        </div>
                    </div>

                    <div class="space-y-2">
                        <div class="flex items-center justify-between">
                            <h3 class="text-xs font-bold text-amber-300">雙向結盟投票</h3>
                            <span class="text-[10px] text-slate-400">雙方各過半贊成</span>
                        </div>
                        <div class="bg-slate-950/70 border border-slate-700/60 rounded-xl px-2.5 py-1.5 text-[10px] text-slate-400 leading-relaxed">
                            說明：發起投票且己方過半贊成後，需對方國家亦投票過半贊成，兩國才會正式成為互惠盟國。
                        </div>
                        <div id="alliance-proposals-list" class="space-y-2">
                            <div class="text-center text-slate-500 py-3 text-[11px] border border-dashed border-slate-700/70 rounded-xl">目前沒有進行中的投票</div>
                        </div>
                    </div>

                    <div class="space-y-2">
                        <h3 class="text-xs font-bold text-white">他國外交關係</h3>
                        <div id="diplomacy-others-list" class="space-y-2"></div>
                    </div>
                </div>
            </div>

            <!-- 留言板分頁 -->
            <div id="tab-comments" class="tab-content hidden flex-1 flex flex-col overflow-hidden p-3 gap-2.5">
                <div id="comments-list" class="flex-1 overflow-y-auto space-y-2 pr-1">
                    <div class="text-center text-slate-500 py-8 text-xs">暫無留言，搶先發佈第一則外交宣言吧！</div>
                </div>
                <form id="comment-form" class="shrink-0 space-y-2 pt-2 border-t border-slate-800">
                    <textarea id="comment-input" rows="2" maxlength="150" placeholder="輸入外交訊息或聊天內容（最多 150 字）" class="w-full bg-slate-950 border border-slate-700 focus:border-sky-400 rounded-xl px-3 py-2 text-xs text-white outline-none resize-none transition"></textarea>
                    <div class="flex items-center justify-between gap-2">
                        <span id="comment-cooldown" class="text-[10px] text-slate-400">安全防護：含 XSS 過濾與 5 秒冷卻</span>
                        <button id="comment-submit-btn" type="submit" class="bg-sky-500 hover:bg-sky-400 text-slate-950 font-extrabold text-xs px-4 py-1.5 rounded-xl transition cursor-pointer shrink-0">發送</button>
                    </div>
                </form>
            </div>

            <!-- 說明分頁 -->
            <div id="tab-guide" class="tab-content hidden flex-1 overflow-y-auto p-3 space-y-3 text-xs text-slate-300 leading-relaxed">
                <div class="bg-slate-950/70 border border-slate-800 rounded-2xl p-3 space-y-1.5">
                    <h3 class="font-extrabold text-white">核心玩法（兩段式操作）</h3>
                    <p>• 地圖共 <strong>400 × 250 = 100,000</strong> 格領土，支援滑鼠滾輪／雙指縮放與拖曳平移。</p>
                    <p>• <strong>第一步（查看）：</strong>點擊任意領土，高亮白框並於左下角卡片查看國家名稱、關係徽章、防禦點數與相鄰狀態。</p>
                    <p>• <strong>第二步（行動）：</strong>依卡片出現的按鈕執行<strong>「防禦 / 強化 (+1)」</strong>、<strong>「佔領此地」</strong>或<strong>「攻擊 (-1)」</strong>。</p>
                    <p>• 按 <strong>Esc</strong> 或卡片右上角 <strong>×</strong> 可取消選取。</p>
                </div>
                <div class="bg-slate-950/70 border border-slate-800 rounded-2xl p-3 space-y-1.5">
                    <h3 class="font-extrabold text-emerald-300">相鄰擴張規則</h3>
                    <p>• 放置首都時可直接點選任意「無主地」。</p>
                    <p>• 之後佔領無主地或攻擊他國領土<strong>必須與己方或盟國領土「上下左右」相鄰</strong>。</p>
                    <p>• 滑鼠懸停框顏色提示：<span class="text-emerald-400 font-bold">綠</span>可佔領／強化、<span class="text-cyan-300 font-bold">青藍</span>盟國保護、<span class="text-amber-400 font-bold">金</span>中立可攻、<span class="text-rose-400 font-bold">紅</span>敵國或未相鄰。</p>
                </div>
                <div class="bg-slate-950/70 border border-slate-800 rounded-2xl p-3 space-y-1.5">
                    <h3 class="font-extrabold text-amber-300">外交與雙向結盟投票</h3>
                    <p>• 任何國民皆可於「外交」分頁發起結盟投票或對他國宣戰。</p>
                    <p>• 結盟需<strong>發起國與受邀國雙方各自過半數贊成</strong>才會正式生效。</p>
                    <p>• 盟國之間<strong>不可互相攻擊</strong>，且可<strong>借道盟國領土</strong>向外擴張。</p>
                </div>
                <div class="bg-slate-950/70 border border-slate-800 rounded-2xl p-3 space-y-1.5">
                    <h3 class="font-extrabold text-rose-300">領土歸零滅亡規則</h3>
                    <p>• 當一個國家的所有領土都被奪取（領土數歸零），該國家將<strong>自動從地圖與排行榜中除名</strong>，所有盟敵關係與結盟提案亦會同步清除，並於留言板發佈系統戰報。</p>
                </div>
            </div>
        </aside>
    </div>

    <!-- 帳號密碼登入 / 註冊遮罩 -->
    <div id="auth-modal" class="fixed inset-0 z-50 bg-slate-950/90 backdrop-blur-md flex items-center justify-center p-4">
        <div class="w-full max-w-sm bg-slate-900 border border-slate-700/80 rounded-3xl p-6 shadow-2xl space-y-5">
            <div class="text-center space-y-1.5">
                <div class="w-12 h-12 mx-auto rounded-2xl bg-gradient-to-br from-sky-400 to-indigo-500 flex items-center justify-center font-extrabold text-slate-950 text-lg shadow-lg">100K</div>
                <h2 class="text-xl font-extrabold text-white">十萬格領土爭霸戰</h2>
                <p class="text-xs text-slate-400">輸入帳號密碼以保護您的領土與國家身分</p>
            </div>
            <div class="grid grid-cols-2 gap-1 bg-slate-950 p-1 rounded-2xl border border-slate-800">
                <button id="auth-tab-login" type="button" class="py-2 rounded-xl text-xs font-bold bg-sky-500 text-slate-950 transition cursor-pointer">登入帳號</button>
                <button id="auth-tab-register" type="button" class="py-2 rounded-xl text-xs font-bold text-slate-400 hover:text-white transition cursor-pointer">註冊新帳號</button>
            </div>
            <form id="auth-form" class="space-y-3">
                <div>
                    <label class="block text-[11px] font-bold text-slate-300 mb-1">帳號名稱（2～15 字，支援中英文與數字）</label>
                    <input id="auth-username" type="text" required minlength="2" maxlength="15" autocomplete="username" placeholder="例如：StarLeader 或 星際霸主" class="w-full bg-slate-950 border border-slate-700 focus:border-sky-400 rounded-xl px-3.5 py-2.5 text-sm text-white outline-none transition">
                </div>
                <div>
                    <label class="block text-[11px] font-bold text-slate-300 mb-1">密碼（至少 4 字）</label>
                    <input id="auth-password" type="password" required minlength="4" maxlength="32" autocomplete="current-password" placeholder="請輸入密碼" class="w-full bg-slate-950 border border-slate-700 focus:border-sky-400 rounded-xl px-3.5 py-2.5 text-sm text-white outline-none transition">
                </div>
                <div id="auth-error" class="hidden text-xs font-bold text-rose-400 bg-rose-500/10 border border-rose-500/30 rounded-xl px-3 py-2"></div>
                <div id="auth-status" class="hidden text-xs font-bold text-sky-300 bg-sky-500/10 border border-sky-400/30 rounded-xl px-3 py-2 flex items-center gap-2"></div>
                <button id="auth-submit-btn" type="submit" class="w-full bg-gradient-to-r from-sky-500 to-indigo-500 hover:from-sky-400 hover:to-indigo-400 disabled:opacity-60 disabled:cursor-not-allowed text-white font-extrabold text-sm py-2.5 rounded-xl shadow-lg transition cursor-pointer">
                    登入並進入戰場
                </button>
            </form>
            <button id="guest-demo-btn" type="button" class="w-full py-2 rounded-xl text-xs font-bold bg-slate-800 hover:bg-slate-700 text-sky-300 border border-slate-700 transition cursor-pointer">
                快速以訪客指揮官身分立即體驗
            </button>
            <p class="text-[10px] text-slate-500 text-center leading-relaxed">
                安全說明：密碼採用 SHA-256 + 隨機鹽值（Salt）雜湊驗證，並自動支援本地備援儲存。
            </p>
        </div>
    </div>

    <!-- Toast 通知容器 -->
    <div id="toast-container" class="fixed top-14 left-1/2 -translate-x-1/2 z-[60] flex flex-col items-center gap-2 pointer-events-none w-full max-w-sm px-3"></div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import {
            getFirestore, doc, getDoc, setDoc, updateDoc, deleteDoc, addDoc,
            collection, onSnapshot, serverTimestamp
        } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // ============================================================
        // 1. 地圖與全局常數設定
        // ============================================================
        const MAP_W = 400;
        const MAP_H = 250;
        const TOTAL_TILES = MAP_W * MAP_H;
        const CHUNK_SIZE = 20;
        const NEUTRAL_ABGR = 0xff1e293b;
        const LOCAL_ACCOUNTS_KEY = 'territory_100k_accounts_v1';

        const tileNationIdx = new Uint16Array(TOTAL_TILES);
        const tileHp = new Uint16Array(TOTAL_TILES);

        // 離屏畫布與像素緩衝區 (Uint32Array 加速十萬格渲染)
        const offscreenCanvas = document.createElement('canvas');
        offscreenCanvas.width = MAP_W;
        offscreenCanvas.height = MAP_H;
        const offCtx = offscreenCanvas.getContext('2d');
        const mapImageData = offCtx.createImageData(MAP_W, MAP_H);
        const mapPixels32 = new Uint32Array(mapImageData.data.buffer);
        mapPixels32.fill(NEUTRAL_ABGR);
        offCtx.putImageData(mapImageData, 0, 0);

        // 核心資料容器
        const nationMap = new Map();
        const nationByIdx = [null];
        const proposalsMap = new Map();
        const localUsers = new Map();
        const localComments = [];

        let app = null, db = null, auth = null, currentUser = null, isCloudReady = false;
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'territory-100k-default';

        let authMode = 'login';
        let loggedInUsername = null;
        let myNationId = null;
        let pendingCapitalNation = null;
        let lastClickTime = 0;
        let lastCommentTime = 0;
        let initializedChunksSync = false;
        const recentlyCreatedNations = new Map();

        // 視角、選取、浮動文字與拖曳狀態
        const camera = { x: MAP_W / 2, y: MAP_H / 2, zoom: 8 };
        let hoverTile = null;
        let selectedTile = null;
        let isDragging = false;
        let dragMoved = false;
        let dragStartX = 0, dragStartY = 0;
        let dragCamStartX = 0, dragCamStartY = 0;
        let lastPinchDist = null;
        let dirtyPixels = true;
        const effects = [];

        // 稀疏分塊同步佇列
        const pendingChunkWrites = new Map();
        let flushTimer = null;

        // DOM 參考
        const canvas = document.getElementById('game-canvas');
        const ctx = canvas.getContext('2d');
        const minimapCanvas = document.getElementById('minimap-canvas');
        const minimapCtx = minimapCanvas.getContext('2d');
        const mapContainer = document.getElementById('map-container');
        const tileInfoCard = document.getElementById('tile-info-card');
        const infoColorSwatch = document.getElementById('info-color-swatch');
        const infoNationName = document.getElementById('info-nation-name');
        const infoRelationBadge = document.getElementById('info-relation-badge');
        const infoCoords = document.getElementById('info-coords');
        const infoHp = document.getElementById('info-hp');
        const infoAdjacency = document.getElementById('info-adjacency');
        const infoActionHint = document.getElementById('info-action-hint');
        const tileActionContainer = document.getElementById('tile-action-container');
        const tileActionBtn = document.getElementById('tile-action-btn');
        const closeTileCardBtn = document.getElementById('close-tile-card-btn');

        // ============================================================
        // 2. 工具函式
        // ============================================================
        function escapeHTML(str) {
            return String(str ?? '')
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#39;');
        }

        function hexToAbgr(hex) {
            const clean = String(hex || '#38bdf8').replace('#', '');
            const full = clean.length === 3 ? clean.split('').map(c => c + c).join('') : clean.padEnd(6, '0').slice(0, 6);
            const r = parseInt(full.slice(0, 2), 16) || 56;
            const g = parseInt(full.slice(2, 4), 16) || 189;
            const b = parseInt(full.slice(4, 6), 16) || 248;
            return (255 << 24) | (b << 16) | (g << 8) | r;
        }

        function generateSalt() {
            const arr = new Uint8Array(12);
            if (window.crypto?.getRandomValues) crypto.getRandomValues(arr);
            else for (let i = 0; i < arr.length; i++) arr[i] = Math.floor(Math.random() * 256);
            return Array.from(arr).map(b => b.toString(16).padStart(2, '0')).join('');
        }

        async function hashPassword(password, salt) {
            const input = `${salt}:${password}`;
            try {
                if (window.crypto?.subtle && window.TextEncoder) {
                    const data = new TextEncoder().encode(input);
                    const digest = await crypto.subtle.digest('SHA-256', data);
                    return Array.from(new Uint8Array(digest)).map(b => b.toString(16).padStart(2, '0')).join('');
                }
            } catch (err) {
                console.warn('Web Crypto 不可用，改用備援雜湊:', err);
            }
            let h1 = 0xdeadbeef ^ input.length;
            let h2 = 0x41c6ce57 ^ input.length;
            for (let i = 0; i < input.length; i++) {
                const ch = input.charCodeAt(i);
                h1 = Math.imul(h1 ^ ch, 2654435761);
                h2 = Math.imul(h2 ^ ch, 1597334677);
            }
            h1 = Math.imul(h1 ^ (h1 >>> 16), 2246822507) ^ Math.imul(h2 ^ (h2 >>> 13), 3266489909);
            h2 = Math.imul(h2 ^ (h2 >>> 16), 2246822507) ^ Math.imul(h1 ^ (h1 >>> 13), 3266489909);
            return (h2 >>> 0).toString(16).padStart(8, '0') + (h1 >>> 0).toString(16).padStart(8, '0');
        }

        function withTimeout(promise, ms = 4000) {
            return Promise.race([
                promise,
                new Promise((_, reject) => setTimeout(() => reject(new Error('REQUEST_TIMEOUT')), ms))
            ]);
        }

        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            if (!container) return;
            const colors = {
                info: 'bg-slate-900/95 text-sky-200 border-sky-400/50',
                success: 'bg-emerald-950/95 text-emerald-200 border-emerald-400/60',
                warning: 'bg-amber-950/95 text-amber-200 border-amber-400/60',
                error: 'bg-rose-950/95 text-rose-200 border-rose-400/60'
            };
            const el = document.createElement('div');
            el.className = `px-4 py-2 rounded-2xl border shadow-xl text-xs font-bold text-center transition-all duration-300 ${colors[type] || colors.info}`;
            el.textContent = message;
            container.appendChild(el);
            setTimeout(() => {
                el.style.opacity = '0';
                el.style.transform = 'translateY(-8px)';
                setTimeout(() => el.remove(), 300);
            }, 2800);
        }

        function formatTime(ts) {
            try {
                const ms = typeof ts === 'number' ? ts : (ts?.toMillis ? ts.toMillis() : Date.now());
                const d = new Date(ms);
                return `${String(d.getHours()).padStart(2, '0')}:${String(d.getMinutes()).padStart(2, '0')}`;
            } catch {
                return '';
            }
        }

        function setConnectionBadge(mode) {
            const badge = document.getElementById('conn-badge');
            if (!badge) return;
            if (mode === 'cloud') {
                badge.className = 'hidden sm:inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-bold bg-emerald-500/20 text-emerald-300 border border-emerald-400/40 shrink-0';
                badge.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>雲端連線';
            } else {
                badge.className = 'hidden sm:inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-bold bg-amber-500/20 text-amber-300 border border-amber-400/40 shrink-0';
                badge.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>本地模式';
            }
        }

        // ============================================================
        // 3. 國家索引、像素與統計更新
        // ============================================================
        function getOrCreateNationIdx(nationId) {
            const nat = nationMap.get(nationId);
            if (!nat) return 0;
            if (nat.idx && nat.idx > 0) return nat.idx;
            const idx = nationByIdx.length;
            nationByIdx.push(nat);
            nat.idx = idx;
            return idx;
        }

        function updateTilePixel(tx, ty) {
            const i = ty * MAP_W + tx;
            const nIdx = tileNationIdx[i];
            mapPixels32[i] = (nIdx !== 0 && nationByIdx[nIdx]) ? nationByIdx[nIdx].abgr : NEUTRAL_ABGR;
            dirtyPixels = true;
        }

        function recomputeStatsAndPixels() {
            for (const nat of nationMap.values()) nat.tileCount = 0;
            let claimed = 0;
            for (let i = 0; i < TOTAL_TILES; i++) {
                const nIdx = tileNationIdx[i];
                const nat = nationByIdx[nIdx];
                if (nIdx !== 0 && nat) {
                    mapPixels32[i] = nat.abgr;
                    nat.tileCount++;
                    claimed++;
                } else {
                    mapPixels32[i] = NEUTRAL_ABGR;
                }
            }
            dirtyPixels = true;
            document.getElementById('stat-claimed').textContent = claimed.toLocaleString();
            document.getElementById('stat-nations').textContent = String(nationMap.size);
        }

        function recomputeStatsOnly() {
            for (const nat of nationMap.values()) nat.tileCount = 0;
            let claimed = 0;
            for (let i = 0; i < TOTAL_TILES; i++) {
                const nIdx = tileNationIdx[i];
                const nat = nationByIdx[nIdx];
                if (nIdx !== 0 && nat) {
                    nat.tileCount++;
                    claimed++;
                }
            }
            document.getElementById('stat-claimed').textContent = claimed.toLocaleString();
            document.getElementById('stat-nations').textContent = String(nationMap.size);
        }

        // ============================================================
        // 3.5 領土歸零自動刪除國家（滅亡清理機制）
        // ============================================================
        function pushSystemComment(text) {
            const item = {
                nickname: '系統戰報',
                content: text,
                nationName: '戰況中心',
                nationColor: '#f43f5e',
                isSystem: true,
                createdAtMs: Date.now()
            };
            localComments.unshift(item);
            if (localComments.length > 80) localComments.length = 80;
            renderComments(localComments);
            if (isCloudReady && currentUser && db) {
                addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'territory_comments'), {
                    ...item,
                    createdAt: serverTimestamp(),
                    uid: currentUser.uid
                }).catch(() => {});
            }
        }

        async function checkAndCleanupEmptyNations(options = {}) {
            const { force = false } = options;
            if (!force && !initializedChunksSync) return false;
            if (nationMap.size === 0) return false;

            recomputeStatsOnly();
            const now = Date.now();
            const extinctNations = [];

            for (const [natId, nat] of nationMap.entries()) {
                const graceUntil = recentlyCreatedNations.get(natId) || 0;
                if (graceUntil > now) continue;
                recentlyCreatedNations.delete(natId);

                if ((nat.tileCount || 0) === 0) {
                    extinctNations.push({ id: natId, name: nat.name, idx: nat.idx });
                }
            }

            if (extinctNations.length === 0) return false;

            let myNationDestroyed = false;

            for (const ext of extinctNations) {
                nationMap.delete(ext.id);
                if (ext.idx > 0 && ext.idx < nationByIdx.length) {
                    nationByIdx[ext.idx] = null;
                }

                // 清理其他國家的 allies / enemies
                for (const other of nationMap.values()) {
                    const prevAllies = other.allies || [];
                    const prevEnemies = other.enemies || [];
                    const nextAllies = prevAllies.filter(id => id !== ext.id);
                    const nextEnemies = prevEnemies.filter(id => id !== ext.id);
                    if (nextAllies.length !== prevAllies.length || nextEnemies.length !== prevEnemies.length) {
                        other.allies = nextAllies;
                        other.enemies = nextEnemies;
                        if (isCloudReady && db) {
                            updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'nations', other.id), {
                                allies: nextAllies,
                                enemies: nextEnemies
                            }).catch(() => {});
                        }
                    }
                }

                // 清除與已滅亡國家相關的 alliance_proposals
                const proposalIdsToRemove = [];
                for (const [propId, prop] of proposalsMap.entries()) {
                    if (prop.proposerNationId === ext.id || prop.targetNationId === ext.id) {
                        proposalIdsToRemove.push(propId);
                    }
                }
                for (const propId of proposalIdsToRemove) {
                    proposalsMap.delete(propId);
                    if (isCloudReady && db) {
                        deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', 'alliance_proposals', propId)).catch(() => {});
                    }
                }

                // 刪除雲端 nations 文件
                if (isCloudReady && db) {
                    deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', 'nations', ext.id)).catch(() => {});
                }

                if (myNationId === ext.id) {
                    myNationId = null;
                    myNationDestroyed = true;
                }

                showToast(`帝國「${ext.name}」已失去所有領土並滅亡！`, 'error');
                pushSystemComment(`「${ext.name}」領土歸零，國家已從地圖上除名。`);
            }

            // 修正可能殘留的無效像素索引
            for (let i = 0; i < TOTAL_TILES; i++) {
                const nIdx = tileNationIdx[i];
                if (nIdx !== 0 && !nationByIdx[nIdx]) {
                    tileNationIdx[i] = 0;
                    tileHp[i] = 0;
                    mapPixels32[i] = NEUTRAL_ABGR;
                    dirtyPixels = true;
                }
            }

            if (myNationDestroyed) {
                await saveUserNationToCloud(null);
                updateMyIdentityUI();
                showToast('您所屬的國家已滅亡，請重新建立或加入國家。', 'warning');
            }

            recomputeStatsOnly();
            renderNationsList();
            renderDiplomacyPanel();
            if (selectedTile) updateTileInfoCard(selectedTile);
            return true;
        }

        // ============================================================
        // 4. 外交與相鄰規則
        // ============================================================
        const isAllyNation = (id) => Boolean(myNationId && id && nationMap.get(myNationId)?.allies?.includes(id));
        const isEnemyNation = (id) => Boolean(myNationId && id && nationMap.get(myNationId)?.enemies?.includes(id));

        function getAdjacencyInfo(tx, ty) {
            if (!myNationId) return { ok: false, viaAlly: false };
            const myNat = nationMap.get(myNationId);
            if (!myNat?.idx) return { ok: false, viaAlly: false };
            const allyIdxs = new Set();
            (myNat.allies || []).forEach((aid) => {
                const a = nationMap.get(aid);
                if (a?.idx) allyIdxs.add(a.idx);
            });
            let viaAlly = false;
            for (const [dx, dy] of [[0, -1], [0, 1], [-1, 0], [1, 0]]) {
                const nx = tx + dx, ny = ty + dy;
                if (nx >= 0 && nx < MAP_W && ny >= 0 && ny < MAP_H) {
                    const nIdx = tileNationIdx[ny * MAP_W + nx];
                    if (nIdx === myNat.idx) return { ok: true, viaAlly: false };
                    if (allyIdxs.has(nIdx)) viaAlly = true;
                }
            }
            return { ok: viaAlly, viaAlly };
        }

        function getTileInteractionStatus(tx, ty) {
            if (pendingCapitalNation) return tileNationIdx[ty * MAP_W + tx] === 0 ? 'capital-ok' : 'blocked';
            if (!myNationId) return 'no-nation';
            const i = ty * MAP_W + tx;
            const nIdx = tileNationIdx[i];
            const myNat = nationMap.get(myNationId);
            if (nIdx !== 0 && myNat && nIdx === myNat.idx) return 'own-reinforce';
            if (nIdx !== 0 && nationByIdx[nIdx] && isAllyNation(nationByIdx[nIdx].id)) return 'ally-protected';
            const adj = getAdjacencyInfo(tx, ty);
            if (adj.ok) {
                if (nIdx === 0) return adj.viaAlly ? 'adj-ally-claim' : 'adj-claim';
                return isEnemyNation(nationByIdx[nIdx]?.id) ? 'adj-enemy-attack' : 'adj-attack';
            }
            return 'not-adjacent';
        }

        // ============================================================
        // 5. Canvas 渲染與兩段式領土卡片
        // ============================================================
        function resizeCanvas() {
            const rect = mapContainer.getBoundingClientRect();
            const dpr = Math.min(window.devicePixelRatio || 1, 2);
            canvas.width = Math.max(1, Math.floor(rect.width * dpr));
            canvas.height = Math.max(1, Math.floor(rect.height * dpr));
            ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        }

        function clampCamera() {
            camera.zoom = Math.max(1.5, Math.min(48, camera.zoom));
            camera.x = Math.max(0, Math.min(MAP_W, camera.x));
            camera.y = Math.max(0, Math.min(MAP_H, camera.y));
        }

        function screenToTile(clientX, clientY) {
            const rect = canvas.getBoundingClientRect();
            const offsetX = rect.width / 2 - camera.x * camera.zoom;
            const offsetY = rect.height / 2 - camera.y * camera.zoom;
            const tx = Math.floor((clientX - rect.left - offsetX) / camera.zoom);
            const ty = Math.floor((clientY - rect.top - offsetY) / camera.zoom);
            return (tx >= 0 && tx < MAP_W && ty >= 0 && ty < MAP_H) ? { x: tx, y: ty } : null;
        }

        function spawnEffect(tx, ty, text, color = '#38bdf8') {
            effects.push({ x: tx + 0.5, y: ty + 0.5, text, color, life: 1.0 });
        }

        function updateTileInfoCard(tile) {
            if (!tile) {
                infoColorSwatch.style.backgroundColor = '#1e293b';
                infoNationName.textContent = '無主領土';
                infoRelationBadge.textContent = '無主';
                infoRelationBadge.className = 'text-[9px] font-bold px-1.5 py-0.5 rounded-md bg-slate-800 text-slate-300 border border-slate-700 shrink-0';
                infoCoords.textContent = '(0, 0)';
                infoHp.textContent = '0';
                infoAdjacency.textContent = '--';
                infoAdjacency.className = 'text-slate-400 text-right truncate';
                infoActionHint.textContent = '點擊地圖上的領土查看詳情與行動選項';
                tileActionContainer.classList.add('hidden');
                closeTileCardBtn.classList.add('hidden');
                return;
            }

            const i = tile.y * MAP_W + tile.x;
            const nIdx = tileNationIdx[i];
            const nat = (nIdx !== 0 && nationByIdx[nIdx]) ? nationByIdx[nIdx] : null;
            const status = getTileInteractionStatus(tile.x, tile.y);
            const isSelected = Boolean(selectedTile && selectedTile.x === tile.x && selectedTile.y === tile.y);

            infoCoords.textContent = `(${tile.x}, ${tile.y})`;
            infoHp.textContent = String(tileHp[i]);
            closeTileCardBtn.classList.toggle('hidden', !isSelected);

            if (!nat) {
                infoColorSwatch.style.backgroundColor = '#1e293b';
                infoNationName.textContent = '無主領土';
                infoRelationBadge.textContent = '無主';
                infoRelationBadge.className = 'text-[9px] font-bold px-1.5 py-0.5 rounded-md bg-slate-800 text-slate-300 border border-slate-700 shrink-0';
            } else {
                infoColorSwatch.style.backgroundColor = nat.color || '#38bdf8';
                infoNationName.textContent = nat.name || '未知國家';
                if (nat.id === myNationId) {
                    infoRelationBadge.textContent = '己方';
                    infoRelationBadge.className = 'text-[9px] font-bold px-1.5 py-0.5 rounded-md bg-emerald-500/20 text-emerald-300 border border-emerald-400/40 shrink-0';
                } else if (isAllyNation(nat.id)) {
                    infoRelationBadge.textContent = '盟國';
                    infoRelationBadge.className = 'text-[9px] font-bold px-1.5 py-0.5 rounded-md bg-cyan-500/20 text-cyan-300 border border-cyan-400/40 shrink-0';
                } else if (isEnemyNation(nat.id)) {
                    infoRelationBadge.textContent = '敵國';
                    infoRelationBadge.className = 'text-[9px] font-bold px-1.5 py-0.5 rounded-md bg-rose-500/20 text-rose-300 border border-rose-400/40 shrink-0';
                } else {
                    infoRelationBadge.textContent = '中立';
                    infoRelationBadge.className = 'text-[9px] font-bold px-1.5 py-0.5 rounded-md bg-amber-500/20 text-amber-300 border border-amber-400/40 shrink-0';
                }
            }

            if (status === 'own-reinforce') {
                infoAdjacency.textContent = '己方領土';
                infoAdjacency.className = 'font-bold text-emerald-400 text-right truncate';
                infoActionHint.textContent = isSelected ? '點擊下方按鈕強化防禦點數 (+1)' : '點擊選取此格以強化 (+1)';
            } else if (status === 'ally-protected') {
                infoAdjacency.textContent = '盟國保護';
                infoAdjacency.className = 'font-bold text-cyan-300 text-right truncate';
                infoActionHint.textContent = '盟國領土不可攻擊（可借道擴張）';
            } else if (status === 'adj-claim' || status === 'adj-ally-claim') {
                infoAdjacency.textContent = status === 'adj-ally-claim' ? '盟國相鄰' : '可佔領';
                infoAdjacency.className = 'font-bold text-emerald-400 text-right truncate';
                infoActionHint.textContent = isSelected ? '點擊下方按鈕佔領此地（設為 1 點）' : '點擊選取此格以佔領';
            } else if (status === 'adj-enemy-attack' || status === 'adj-attack') {
                infoAdjacency.textContent = status === 'adj-enemy-attack' ? '敵國可攻' : '可攻佔';
                infoAdjacency.className = 'font-bold text-rose-400 text-right truncate';
                infoActionHint.textContent = isSelected ? '點擊下方按鈕攻擊 (-1)，歸零即可奪取' : '點擊選取此格以發動攻擊';
            } else if (status === 'not-adjacent') {
                infoAdjacency.textContent = '未相鄰';
                infoAdjacency.className = 'font-bold text-rose-400 text-right truncate';
                infoActionHint.textContent = '需與己方或盟國領土上下左右相鄰！';
            } else {
                infoAdjacency.textContent = '--';
                infoAdjacency.className = 'font-bold text-slate-400 text-right truncate';
                infoActionHint.textContent = '請先建立或加入國家';
            }

            if (isSelected && myNationId) {
                tileActionContainer.classList.remove('hidden');
                if (status === 'own-reinforce') {
                    tileActionBtn.disabled = false;
                    tileActionBtn.textContent = '防禦 / 強化 (+1)';
                    tileActionBtn.className = 'w-full py-2 px-3 rounded-xl text-xs font-extrabold transition shadow cursor-pointer flex items-center justify-center gap-1.5 bg-emerald-500 hover:bg-emerald-400 text-slate-950';
                } else if (status === 'adj-claim' || status === 'adj-ally-claim') {
                    tileActionBtn.disabled = false;
                    tileActionBtn.textContent = '佔領此地';
                    tileActionBtn.className = 'w-full py-2 px-3 rounded-xl text-xs font-extrabold transition shadow cursor-pointer flex items-center justify-center gap-1.5 bg-sky-500 hover:bg-sky-400 text-slate-950';
                } else if (status === 'adj-enemy-attack' || status === 'adj-attack') {
                    tileActionBtn.disabled = false;
                    tileActionBtn.textContent = '攻擊 (-1)';
                    tileActionBtn.className = 'w-full py-2 px-3 rounded-xl text-xs font-extrabold transition shadow cursor-pointer flex items-center justify-center gap-1.5 bg-rose-500 hover:bg-rose-400 text-white';
                } else if (status === 'ally-protected') {
                    tileActionBtn.disabled = true;
                    tileActionBtn.textContent = '盟國領土受保護';
                    tileActionBtn.className = 'w-full py-2 px-3 rounded-xl text-xs font-extrabold transition shadow cursor-not-allowed flex items-center justify-center gap-1.5 bg-cyan-950 text-cyan-300 border border-cyan-500/40';
                } else {
                    tileActionBtn.disabled = true;
                    tileActionBtn.textContent = '未相鄰，無法行動';
                    tileActionBtn.className = 'w-full py-2 px-3 rounded-xl text-xs font-extrabold transition shadow cursor-not-allowed flex items-center justify-center gap-1.5 bg-slate-800 text-slate-400 border border-slate-700';
                }
            } else {
                tileActionContainer.classList.add('hidden');
            }
        }

        function renderMinimap() {
            minimapCtx.imageSmoothingEnabled = false;
            minimapCtx.drawImage(offscreenCanvas, 0, 0, minimapCanvas.width, minimapCanvas.height);
            const rect = canvas.getBoundingClientRect();
            const vw = (rect.width / camera.zoom) / MAP_W * minimapCanvas.width;
            const vh = (rect.height / camera.zoom) / MAP_H * minimapCanvas.height;
            const vx = (camera.x / MAP_W) * minimapCanvas.width - vw / 2;
            const vy = (camera.y / MAP_H) * minimapCanvas.height - vh / 2;
            minimapCtx.strokeStyle = '#ffffff';
            minimapCtx.lineWidth = 1.5;
            minimapCtx.strokeRect(vx, vy, Math.max(4, vw), Math.max(4, vh));
        }

        function renderLoop() {
            const rect = canvas.getBoundingClientRect();
            const w = rect.width, h = rect.height;

            if (dirtyPixels) {
                offCtx.putImageData(mapImageData, 0, 0);
                dirtyPixels = false;
            }

            ctx.fillStyle = '#020617';
            ctx.fillRect(0, 0, w, h);

            const offsetX = w / 2 - camera.x * camera.zoom;
            const offsetY = h / 2 - camera.y * camera.zoom;
            ctx.imageSmoothingEnabled = false;
            ctx.drawImage(offscreenCanvas, offsetX, offsetY, MAP_W * camera.zoom, MAP_H * camera.zoom);

            const startX = Math.max(0, Math.floor(-offsetX / camera.zoom));
            const endX = Math.min(MAP_W, Math.ceil((w - offsetX) / camera.zoom));
            const startY = Math.max(0, Math.floor(-offsetY / camera.zoom));
            const endY = Math.min(MAP_H, Math.ceil((h - offsetY) / camera.zoom));

            if (camera.zoom >= 10) {
                ctx.strokeStyle = 'rgba(148, 163, 184, 0.14)';
                ctx.lineWidth = 1;
                ctx.beginPath();
                for (let x = startX; x <= endX; x++) {
                    const px = offsetX + x * camera.zoom;
                    ctx.moveTo(px, offsetY + startY * camera.zoom);
                    ctx.lineTo(px, offsetY + endY * camera.zoom);
                }
                for (let y = startY; y <= endY; y++) {
                    const py = offsetY + y * camera.zoom;
                    ctx.moveTo(offsetX + startX * camera.zoom, py);
                    ctx.lineTo(offsetX + endX * camera.zoom, py);
                }
                ctx.stroke();
            }

            if (camera.zoom >= 18) {
                ctx.font = `bold ${Math.min(14, Math.floor(camera.zoom * 0.42))}px Inter, sans-serif`;
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                for (let y = startY; y < endY; y++) {
                    for (let x = startX; x < endX; x++) {
                        const i = y * MAP_W + x;
                        if (tileNationIdx[i] !== 0 && tileHp[i] > 0) {
                            const cx = offsetX + (x + 0.5) * camera.zoom;
                            const cy = offsetY + (y + 0.5) * camera.zoom;
                            ctx.fillStyle = 'rgba(0,0,0,0.6)';
                            ctx.fillText(String(tileHp[i]), cx + 1, cy + 1);
                            ctx.fillStyle = '#ffffff';
                            ctx.fillText(String(tileHp[i]), cx, cy);
                        }
                    }
                }
            }

            if (hoverTile) {
                const hx = offsetX + hoverTile.x * camera.zoom;
                const hy = offsetY + hoverTile.y * camera.zoom;
                const status = getTileInteractionStatus(hoverTile.x, hoverTile.y);
                let stroke = '#38bdf8';
                if (status === 'capital-ok' || status === 'own-reinforce' || status === 'adj-claim' || status === 'adj-ally-claim') stroke = '#10b981';
                else if (status === 'ally-protected') stroke = '#22d3ee';
                else if (status === 'adj-enemy-attack') stroke = '#ef4444';
                else if (status === 'adj-attack') stroke = '#f59e0b';
                else if (status === 'not-adjacent' || status === 'blocked') stroke = '#f43f5e';
                ctx.strokeStyle = stroke;
                ctx.lineWidth = Math.max(1.5, Math.min(3, camera.zoom * 0.14));
                ctx.strokeRect(hx, hy, camera.zoom, camera.zoom);
            }

            if (selectedTile) {
                const sx = offsetX + selectedTile.x * camera.zoom;
                const sy = offsetY + selectedTile.y * camera.zoom;
                ctx.strokeStyle = '#ffffff';
                ctx.lineWidth = Math.max(2, Math.min(4, camera.zoom * 0.2));
                ctx.strokeRect(sx, sy, camera.zoom, camera.zoom);
            }

            for (let i = effects.length - 1; i >= 0; i--) {
                const e = effects[i];
                const ex = offsetX + e.x * camera.zoom;
                const ey = offsetY + (e.y - (1 - e.life) * 0.9) * camera.zoom;
                ctx.globalAlpha = Math.max(0, e.life);
                ctx.font = 'bold 13px Inter, sans-serif';
                ctx.textAlign = 'center';
                ctx.fillStyle = '#020617';
                ctx.fillText(e.text, ex + 1, ey + 1);
                ctx.fillStyle = e.color;
                ctx.fillText(e.text, ex, ey);
                ctx.globalAlpha = 1;
                e.life -= 0.025;
                if (e.life <= 0) effects.splice(i, 1);
            }

            renderMinimap();
            requestAnimationFrame(renderLoop);
        }

        // ============================================================
        // 6. Firebase 初始化與同步
        // ============================================================
        async function initFirebase() {
            try {
                if (typeof __firebase_config === 'undefined' || !__firebase_config) {
                    initializedChunksSync = true;
                    return setConnectionBadge('local');
                }
                app = initializeApp(JSON.parse(__firebase_config));
                db = getFirestore(app);
                auth = getAuth(app);
                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    await signInWithCustomToken(auth, __initial_auth_token);
                } else {
                    await signInAnonymously(auth);
                }
                currentUser = auth.currentUser;
                isCloudReady = Boolean(currentUser && db);
                setConnectionBadge(isCloudReady ? 'cloud' : 'local');
                if (isCloudReady) {
                    subscribeNations();
                    subscribeChunks();
                    subscribeComments();
                    subscribeAllianceProposals();
                } else {
                    initializedChunksSync = true;
                }
            } catch (err) {
                console.warn('Firebase 初始化失敗，切換本地模式:', err);
                isCloudReady = false;
                initializedChunksSync = true;
                setConnectionBadge('local');
            }
        }

        function queueTileSync(tx, ty, nationId, hp) {
            if (!isCloudReady || !currentUser || !db) return;
            const cx = Math.floor(tx / CHUNK_SIZE);
            const cy = Math.floor(ty / CHUNK_SIZE);
            const chunkKey = `c_${cx}_${cy}`;
            const localKey = `${tx % CHUNK_SIZE}_${ty % CHUNK_SIZE}`;
            if (!pendingChunkWrites.has(chunkKey)) pendingChunkWrites.set(chunkKey, new Map());
            pendingChunkWrites.get(chunkKey).set(localKey, { n: nationId, h: hp });
            if (!flushTimer) flushTimer = setTimeout(flushChunkWrites, 250);
        }

        async function flushChunkWrites() {
            flushTimer = null;
            if (!isCloudReady || !currentUser || !db) return;
            const batch = new Map(pendingChunkWrites);
            pendingChunkWrites.clear();
            for (const [chunkKey, updates] of batch.entries()) {
                try {
                    const chunkRef = doc(db, 'artifacts', appId, 'public', 'data', 'tiles_chunks', chunkKey);
                    const payload = { tiles: {} };
                    for (const [lk, val] of updates.entries()) payload.tiles[lk] = val;
                    await setDoc(chunkRef, payload, { merge: true });
                } catch (err) {
                    console.error('同步領土區塊失敗:', err);
                }
            }
        }

        function subscribeNations() {
            onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'nations'), (snap) => {
                const activeIds = new Set();
                snap.forEach((d) => {
                    activeIds.add(d.id);
                    const data = d.data();
                    const abgr = hexToAbgr(data.color || '#38bdf8');
                    const existing = nationMap.get(d.id);
                    const patch = {
                        name: data.name || '未命名國家',
                        color: data.color || '#38bdf8',
                        abgr,
                        capitalX: data.capitalX ?? 200,
                        capitalY: data.capitalY ?? 125,
                        memberCount: data.memberCount || 1,
                        allies: Array.isArray(data.allies) ? data.allies : [],
                        enemies: Array.isArray(data.enemies) ? data.enemies : []
                    };
                    if (existing) Object.assign(existing, patch);
                    else {
                        const entry = { id: d.id, ...patch, tileCount: 0, idx: 0 };
                        nationMap.set(d.id, entry);
                        entry.idx = getOrCreateNationIdx(d.id);
                    }
                });
                // 同步雲端已刪除的國家
                for (const [natId, nat] of Array.from(nationMap.entries())) {
                    if (!activeIds.has(natId) && (recentlyCreatedNations.get(natId) || 0) < Date.now()) {
                        nationMap.delete(natId);
                        if (nat.idx > 0 && nat.idx < nationByIdx.length) nationByIdx[nat.idx] = null;
                        if (myNationId === natId) {
                            myNationId = null;
                            saveUserNationToCloud(null);
                        }
                    }
                }
                recomputeStatsAndPixels();
                renderNationsList();
                renderDiplomacyPanel();
                updateMyIdentityUI();
                if (selectedTile) updateTileInfoCard(selectedTile);
            }, (err) => console.error('nations snapshot error:', err));
        }

        function subscribeChunks() {
            onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'tiles_chunks'), (snap) => {
                snap.forEach((d) => {
                    const [, cx, cy] = d.id.split('_').map(Number);
                    const tiles = d.data()?.tiles || {};
                    for (const [lk, val] of Object.entries(tiles)) {
                        const [lx, ly] = lk.split('_').map(Number);
                        const tx = cx * CHUNK_SIZE + lx;
                        const ty = cy * CHUNK_SIZE + ly;
                        if (tx >= 0 && tx < MAP_W && ty >= 0 && ty < MAP_H) {
                            const i = ty * MAP_W + tx;
                            tileNationIdx[i] = val.n ? getOrCreateNationIdx(val.n) : 0;
                            tileHp[i] = val.h || 0;
                        }
                    }
                });
                initializedChunksSync = true;
                recomputeStatsAndPixels();
                checkAndCleanupEmptyNations();
                renderNationsList();
                if (selectedTile) updateTileInfoCard(selectedTile);
            }, (err) => console.error('chunks snapshot error:', err));
        }

        function subscribeComments() {
            onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'territory_comments'), (snap) => {
                const list = [];
                snap.forEach(d => list.push(d.data()));
                list.sort((a, b) => (b.createdAtMs || 0) - (a.createdAtMs || 0));
                renderComments(list.slice(0, 80));
            }, (err) => console.error('comments snapshot error:', err));
        }

        function subscribeAllianceProposals() {
            onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'alliance_proposals'), (snap) => {
                proposalsMap.clear();
                snap.forEach(d => proposalsMap.set(d.id, { id: d.id, ...d.data() }));
                renderDiplomacyPanel();
            }, (err) => console.error('proposals snapshot error:', err));
        }

        // ============================================================
        // 7. 帳號密碼登入 / 註冊 / 登出（三層備援）
        // ============================================================
        const authModal = document.getElementById('auth-modal');
        const authForm = document.getElementById('auth-form');
        const authUsernameInput = document.getElementById('auth-username');
        const authPasswordInput = document.getElementById('auth-password');
        const authError = document.getElementById('auth-error');
        const authStatus = document.getElementById('auth-status');
        const authTabLogin = document.getElementById('auth-tab-login');
        const authTabRegister = document.getElementById('auth-tab-register');
        const authSubmitBtn = document.getElementById('auth-submit-btn');

        function readLocalAccountStore() {
            try {
                const raw = window.localStorage.getItem(LOCAL_ACCOUNTS_KEY);
                return raw ? JSON.parse(raw) : {};
            } catch {
                return null;
            }
        }

        function writeLocalAccountRecord(userKey, record) {
            localUsers.set(userKey, record);
            try {
                const store = readLocalAccountStore();
                if (store !== null) {
                    store[userKey] = record;
                    window.localStorage.setItem(LOCAL_ACCOUNTS_KEY, JSON.stringify(store));
                }
            } catch {}
        }

        function getLocalAccountRecord(userKey) {
            if (localUsers.has(userKey)) return localUsers.get(userKey);
            const store = readLocalAccountStore();
            if (store && store[userKey]) {
                localUsers.set(userKey, store[userKey]);
                return store[userKey];
            }
            return null;
        }

        function setAuthMode(mode) {
            authMode = mode;
            authError.classList.add('hidden');
            authStatus.classList.add('hidden');
            if (mode === 'login') {
                authTabLogin.className = 'py-2 rounded-xl text-xs font-bold bg-sky-500 text-slate-950 transition cursor-pointer';
                authTabRegister.className = 'py-2 rounded-xl text-xs font-bold text-slate-400 hover:text-white transition cursor-pointer';
                authSubmitBtn.textContent = '登入並進入戰場';
            } else {
                authTabRegister.className = 'py-2 rounded-xl text-xs font-bold bg-emerald-500 text-slate-950 transition cursor-pointer';
                authTabLogin.className = 'py-2 rounded-xl text-xs font-bold text-slate-400 hover:text-white transition cursor-pointer';
                authSubmitBtn.textContent = '註冊帳號並開始遊戲';
            }
        }

        authTabLogin.addEventListener('click', () => setAuthMode('login'));
        authTabRegister.addEventListener('click', () => setAuthMode('register'));

        function showAuthError(msg) {
            authStatus.classList.add('hidden');
            authError.textContent = msg;
            authError.classList.remove('hidden');
        }

        function showAuthStatus(msg, isSuccess = false) {
            authError.classList.add('hidden');
            if (isSuccess) {
                authStatus.className = 'text-xs font-bold text-emerald-300 bg-emerald-500/15 border border-emerald-400/40 rounded-xl px-3 py-2 flex items-center gap-2';
                authStatus.innerHTML = `<span>✓</span><span>${escapeHTML(msg)}</span>`;
            } else {
                authStatus.className = 'text-xs font-bold text-sky-300 bg-sky-500/10 border border-sky-400/30 rounded-xl px-3 py-2 flex items-center gap-2';
                authStatus.innerHTML = `<span class="w-3 h-3 rounded-full border-2 border-sky-400 border-t-transparent animate-spin shrink-0"></span><span>${escapeHTML(msg)}</span>`;
            }
            authStatus.classList.remove('hidden');
        }

        async function saveUserNationToCloud(nationId) {
            if (!loggedInUsername) return;
            const userKey = loggedInUsername.toLowerCase();
            const localRec = getLocalAccountRecord(userKey);
            if (localRec) writeLocalAccountRecord(userKey, { ...localRec, nationId });
            if (isCloudReady && currentUser && db) {
                try {
                    await withTimeout(updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'game_accounts', userKey), { nationId }), 4000);
                } catch {}
            }
        }

        authForm.addEventListener('submit', async (e) => {
            e.preventDefault();
            authError.classList.add('hidden');
            authStatus.classList.add('hidden');

            const username = authUsernameInput.value.trim();
            const password = authPasswordInput.value;
            if (username.length < 2 || username.length > 15) return showAuthError('帳號長度需為 2～15 個字元（支援中英文與數字）');
            if (password.length < 4) return showAuthError('密碼長度至少需 4 個字元');

            const userKey = username.toLowerCase();
            const defaultText = authMode === 'login' ? '登入並進入戰場' : '註冊帳號並開始遊戲';
            authSubmitBtn.disabled = true;
            authSubmitBtn.textContent = authMode === 'login' ? '正在驗證登入...' : '正在建立帳號...';
            showAuthStatus(authMode === 'login' ? '正在檢查帳號與密碼...' : '正在安全加密密碼並建立帳號...');

            try {
                let record = null;
                let cloudAvailable = isCloudReady && currentUser && db;
                let notice = '';

                if (cloudAvailable) {
                    try {
                        const snap = await withTimeout(getDoc(doc(db, 'artifacts', appId, 'public', 'data', 'game_accounts', userKey)), 4000);
                        if (snap.exists()) record = snap.data();
                    } catch {
                        cloudAvailable = false;
                        notice = '（已自動切換本地模式）';
                    }
                }
                if (!record) record = getLocalAccountRecord(userKey);

                if (authMode === 'register') {
                    if (record) return showAuthError('此帳號已被註冊，請改點「登入帳號」或更換名稱。');
                    const salt = generateSalt();
                    const passwordHash = await hashPassword(password, salt);
                    const newAcc = { username, salt, passwordHash, nationId: null, createdAtMs: Date.now() };
                    if (cloudAvailable) {
                        try {
                            await withTimeout(setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'game_accounts', userKey), { ...newAcc, createdAt: serverTimestamp() }), 4000);
                        } catch {
                            notice = '（已改用本地模式儲存）';
                        }
                    }
                    writeLocalAccountRecord(userKey, newAcc);
                    loggedInUsername = username;
                    myNationId = null;
                    showAuthStatus(`註冊成功！歡迎指揮官 ${username} ${notice}`, true);
                    showToast(`註冊成功！歡迎指揮官 ${username}`, 'success');
                } else {
                    if (!record) return showAuthError('找不到此帳號，請先切換到「註冊新帳號」。');
                    const checkHash = await hashPassword(password, record.salt);
                    if (checkHash !== record.passwordHash) return showAuthError('密碼錯誤，請重新輸入！');
                    writeLocalAccountRecord(userKey, record);
                    loggedInUsername = record.username || username;
                    myNationId = record.nationId || null;
                    showAuthStatus(`登入成功！歡迎回來，${loggedInUsername} ${notice}`, true);
                    showToast(`歡迎回來，${loggedInUsername}！`, 'success');
                }

                await new Promise(r => setTimeout(r, 350));
                authModal.classList.add('hidden');
                authPasswordInput.value = '';
                authStatus.classList.add('hidden');
                updateMyIdentityUI();
                renderNationsList();
                renderDiplomacyPanel();
                centerOnMyCapital();
            } catch (err) {
                showAuthError('驗證過程發生錯誤：' + (err?.message || '請稍後再試'));
            } finally {
                authSubmitBtn.disabled = false;
                authSubmitBtn.textContent = defaultText;
            }
        });

        document.getElementById('guest-demo-btn').addEventListener('click', () => {
            const guestName = `訪客${Math.floor(100 + Math.random() * 900)}`;
            loggedInUsername = guestName;
            myNationId = null;
            authModal.classList.add('hidden');
            updateMyIdentityUI();
            renderNationsList();
            renderDiplomacyPanel();
            showToast(`已以「${guestName}」身分進入戰場！`, 'success');
        });

        document.getElementById('logout-btn').addEventListener('click', () => {
            loggedInUsername = null;
            myNationId = null;
            selectedTile = null;
            pendingCapitalNation = null;
            document.getElementById('capital-banner').classList.add('hidden');
            authModal.classList.remove('hidden');
            updateMyIdentityUI();
            updateTileInfoCard(null);
            renderDiplomacyPanel();
            showToast('已登出帳號。', 'info');
        });

        function updateMyIdentityUI() {
            const box = document.getElementById('user-identity');
            const logoutBtn = document.getElementById('logout-btn');
            const uLabel = document.getElementById('my-username-label');
            const nLabel = document.getElementById('my-nation-label');
            const dot = document.getElementById('my-nation-dot');
            if (!loggedInUsername) {
                box.classList.add('hidden');
                box.classList.remove('flex');
                logoutBtn.classList.add('hidden');
                return;
            }
            box.classList.remove('hidden');
            box.classList.add('flex');
            logoutBtn.classList.remove('hidden');
            uLabel.textContent = loggedInUsername;
            const nat = myNationId ? nationMap.get(myNationId) : null;
            nLabel.textContent = nat ? `（${nat.name}）` : '（無國家）';
            dot.style.backgroundColor = nat ? nat.color : '#64748b';
        }

        function centerOnMyCapital() {
            const nat = myNationId ? nationMap.get(myNationId) : null;
            if (nat && typeof nat.capitalX === 'number') {
                camera.x = nat.capitalX;
                camera.y = nat.capitalY;
                camera.zoom = Math.max(camera.zoom, 16);
                clampCamera();
            }
        }

        // ============================================================
        // 8. 國家建立、加入與兩段式領土行動
        // ============================================================
        document.getElementById('create-nation-btn').addEventListener('click', () => {
            if (!loggedInUsername) return showToast('請先登入帳號！', 'warning');
            const name = document.getElementById('new-nation-name').value.trim();
            if (!name || name.length > 12) return showToast('請輸入 1～12 字的國家名稱！', 'warning');
            pendingCapitalNation = { name, color: document.getElementById('new-nation-color').value || '#38bdf8' };
            selectedTile = null;
            updateTileInfoCard(null);
            document.getElementById('capital-banner').classList.remove('hidden');
            document.getElementById('sidebar').classList.add('translate-x-full');
            showToast('請在地圖上點選無主地作為首都！', 'info');
        });

        document.getElementById('cancel-capital-btn').addEventListener('click', () => {
            pendingCapitalNation = null;
            document.getElementById('capital-banner').classList.add('hidden');
        });

        async function finalizeCreateNation(cx, cy) {
            if (!pendingCapitalNation) return;
            const i = cy * MAP_W + cx;
            if (tileNationIdx[i] !== 0) return showToast('首都必須設在「無主地」上！', 'error');

            const { name, color } = pendingCapitalNation;
            pendingCapitalNation = null;
            document.getElementById('capital-banner').classList.add('hidden');
            document.getElementById('new-nation-name').value = '';

            const newId = `nat_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`;
            const entry = {
                id: newId,
                name,
                color,
                abgr: hexToAbgr(color),
                capitalX: cx,
                capitalY: cy,
                memberCount: 1,
                allies: [],
                enemies: [],
                tileCount: 1,
                idx: 0
            };
            nationMap.set(newId, entry);
            entry.idx = getOrCreateNationIdx(newId);
            recentlyCreatedNations.set(newId, Date.now() + 3000);
            myNationId = newId;

            tileNationIdx[i] = entry.idx;
            tileHp[i] = 1;
            updateTilePixel(cx, cy);
            spawnEffect(cx, cy, '首都！', color);

            if (isCloudReady && currentUser && db) {
                try {
                    await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'nations', newId), {
                        name,
                        color,
                        capitalX: cx,
                        capitalY: cy,
                        memberCount: 1,
                        allies: [],
                        enemies: [],
                        creatorUid: currentUser.uid,
                        createdAt: serverTimestamp()
                    });
                    queueTileSync(cx, cy, newId, 1);
                } catch {}
            }
            await saveUserNationToCloud(newId);
            recomputeStatsOnly();
            renderNationsList();
            renderDiplomacyPanel();
            updateMyIdentityUI();
            selectedTile = { x: cx, y: cy };
            updateTileInfoCard(selectedTile);
            showToast(`國家「${name}」建立成功！`, 'success');
        }

        async function joinNation(nationId) {
            if (!loggedInUsername) return showToast('請先登入帳號！', 'warning');
            const nat = nationMap.get(nationId);
            if (!nat || myNationId === nationId) return;
            myNationId = nationId;
            nat.memberCount = (nat.memberCount || 1) + 1;
            if (isCloudReady && currentUser && db) {
                try {
                    await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'nations', nationId), { memberCount: nat.memberCount });
                } catch {}
            }
            await saveUserNationToCloud(nationId);
            updateMyIdentityUI();
            renderNationsList();
            renderDiplomacyPanel();
            centerOnMyCapital();
            if (selectedTile) updateTileInfoCard(selectedTile);
            showToast(`已加入國家「${nat.name}」！`, 'success');
        }

        async function executeTileAction(tx, ty) {
            const now = Date.now();
            if (now - lastClickTime < 75) return;
            lastClickTime = now;
            if (!loggedInUsername) return showToast('請先登入帳號！', 'warning');
            if (!myNationId || !nationMap.has(myNationId)) return showToast('請先在「國家排行」建立或加入一個國家！', 'warning');

            const myNat = nationMap.get(myNationId);
            const i = ty * MAP_W + tx;
            const nIdx = tileNationIdx[i];
            const ownerNat = (nIdx !== 0 && nationByIdx[nIdx]) ? nationByIdx[nIdx] : null;
            const isOwn = Boolean(ownerNat && ownerNat.id === myNat.id);

            if (ownerNat && !isOwn && isAllyNation(ownerNat.id)) {
                spawnEffect(tx, ty, '盟國保護', '#22d3ee');
                return showToast('盟國領土，無法攻擊！', 'warning');
            }

            if (!isOwn && !getAdjacencyInfo(tx, ty).ok) {
                spawnEffect(tx, ty, '需相鄰', '#f43f5e');
                tileInfoCard.classList.remove('shake-error');
                void tileInfoCard.offsetWidth;
                tileInfoCard.classList.add('shake-error');
                return showToast('必須與己方或盟國領土上下左右相鄰！', 'error');
            }

            if (!ownerNat) {
                tileNationIdx[i] = myNat.idx;
                tileHp[i] = 1;
                updateTilePixel(tx, ty);
                queueTileSync(tx, ty, myNat.id, 1);
                spawnEffect(tx, ty, '佔領！', myNat.color);
            } else if (isOwn) {
                const nextHp = Math.min(9999, tileHp[i] + 1);
                tileHp[i] = nextHp;
                queueTileSync(tx, ty, myNat.id, nextHp);
                spawnEffect(tx, ty, '+1', '#10b981');
            } else {
                const nextHp = tileHp[i] - 1;
                if (nextHp <= 0) {
                    const prevOwnerNat = ownerNat;
                    tileNationIdx[i] = myNat.idx;
                    tileHp[i] = 1;
                    updateTilePixel(tx, ty);
                    spawnEffect(tx, ty, '攻陷！', myNat.color);
                    queueTileSync(tx, ty, myNat.id, 1);
                    recomputeStatsOnly();
                    if (prevOwnerNat && prevOwnerNat.id !== myNat.id) {
                        await checkAndCleanupEmptyNations({ force: true });
                    }
                    renderNationsList();
                } else {
                    tileHp[i] = nextHp;
                    queueTileSync(tx, ty, ownerNat.id, nextHp);
                    spawnEffect(tx, ty, '-1', '#f59e0b');
                }
            }
            recomputeStatsOnly();
            renderNationsList();
            updateTileInfoCard({ x: tx, y: ty });
        }

        tileActionBtn.addEventListener('click', () => {
            if (selectedTile) executeTileAction(selectedTile.x, selectedTile.y);
        });
        closeTileCardBtn.addEventListener('click', () => {
            selectedTile = null;
            updateTileInfoCard(hoverTile);
        });
        window.addEventListener('keydown', (e) => {
            if (e.key === 'Escape' && selectedTile) {
                selectedTile = null;
                updateTileInfoCard(hoverTile);
            }
        });

        function renderNationsList() {
            const container = document.getElementById('nations-list');
            const list = Array.from(nationMap.values()).sort((a, b) => (b.tileCount || 0) - (a.tileCount || 0));
            if (list.length === 0) {
                container.innerHTML = '<div class="text-center text-slate-500 py-4 text-xs border border-dashed border-slate-800 rounded-2xl">目前尚無國家，快來建立第一個帝國！</div>';
                return;
            }
            container.innerHTML = list.map((n, idx) => {
                const isMine = n.id === myNationId;
                return `
                    <div class="bg-slate-950/75 border ${isMine ? 'border-sky-400/50' : 'border-slate-800'} rounded-2xl p-2.5 flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2 min-w-0">
                            <span class="text-[10px] font-mono text-slate-500 w-4 shrink-0">#${idx + 1}</span>
                            <span class="w-3.5 h-3.5 rounded-sm shrink-0 border border-white/20" style="background-color:${escapeHTML(n.color)}"></span>
                            <div class="min-w-0">
                                <div class="text-xs font-bold text-white truncate">${escapeHTML(n.name)}</div>
                                <div class="text-[10px] text-slate-400">${(n.tileCount || 0).toLocaleString()} 格 · ${n.memberCount || 1} 人</div>
                            </div>
                        </div>
                        <button data-join-id="${escapeHTML(n.id)}" class="join-nation-btn shrink-0 px-2.5 py-1 rounded-xl text-[10px] font-bold transition cursor-pointer ${isMine ? 'bg-sky-500/20 text-sky-300 border border-sky-400/40' : 'bg-slate-800 hover:bg-slate-700 text-white border border-slate-600'}">
                            ${isMine ? '目前所屬' : '加入'}
                        </button>
                    </div>
                `;
            }).join('');
            container.querySelectorAll('.join-nation-btn').forEach(btn => {
                btn.addEventListener('click', () => joinNation(btn.getAttribute('data-join-id')));
            });
        }

        // ============================================================
        // 9. 外交系統：盟國 / 敵國 / 雙向結盟投票
        // ============================================================
        async function postSystemMessage(text) {
            const payload = {
                nickname: '系統廣播',
                content: text,
                nationName: '外交中心',
                nationColor: '#38bdf8',
                isSystem: true,
                createdAtMs: Date.now()
            };
            if (isCloudReady && currentUser && db) {
                try {
                    await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'territory_comments'), {
                        ...payload,
                        createdAt: serverTimestamp(),
                        uid: currentUser.uid
                    });
                } catch {}
            } else {
                localComments.unshift(payload);
                renderComments(localComments);
            }
        }

        async function updateNationRelations(nationId, allies, enemies) {
            const nat = nationMap.get(nationId);
            if (!nat) return;
            nat.allies = allies;
            nat.enemies = enemies;
            if (isCloudReady && currentUser && db) {
                try {
                    await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'nations', nationId), { allies, enemies });
                } catch {}
            }
        }

        async function declareEnemy(targetId) {
            const myNat = nationMap.get(myNationId), targetNat = nationMap.get(targetId);
            if (!myNat || !targetNat) return;
            await updateNationRelations(myNationId, (myNat.allies || []).filter(id => id !== targetId), Array.from(new Set([...(myNat.enemies || []), targetId])));
            await updateNationRelations(targetId, (targetNat.allies || []).filter(id => id !== myNationId), targetNat.enemies || []);
            renderDiplomacyPanel();
            if (selectedTile) updateTileInfoCard(selectedTile);
            showToast(`已對「${targetNat.name}」宣戰，設為敵國！`, 'error');
            await postSystemMessage(`⚔️ 【宣戰公告】「${myNat.name}」正式將「${targetNat.name}」列為敵國！`);
        }

        async function endHostility(targetId) {
            const myNat = nationMap.get(myNationId), targetNat = nationMap.get(targetId);
            if (!myNat || !targetNat) return;
            await updateNationRelations(myNationId, myNat.allies || [], (myNat.enemies || []).filter(id => id !== targetId));
            renderDiplomacyPanel();
            if (selectedTile) updateTileInfoCard(selectedTile);
            showToast(`已與「${targetNat.name}」解除敵對，恢復中立。`, 'info');
            await postSystemMessage(`🕊️ 【停戰公告】「${myNat.name}」已解除對「${targetNat.name}」的敵對狀態。`);
        }

        async function breakAlliance(targetId) {
            const myNat = nationMap.get(myNationId), targetNat = nationMap.get(targetId);
            if (!myNat || !targetNat) return;
            await updateNationRelations(myNationId, (myNat.allies || []).filter(id => id !== targetId), myNat.enemies || []);
            await updateNationRelations(targetId, (targetNat.allies || []).filter(id => id !== myNationId), targetNat.enemies || []);
            renderDiplomacyPanel();
            if (selectedTile) updateTileInfoCard(selectedTile);
            showToast(`已與「${targetNat.name}」解除盟約。`, 'warning');
            await postSystemMessage(`💔 【盟約解除】「${myNat.name}」與「${targetNat.name}」解除同盟關係。`);
        }

        async function createAllianceProposal(targetId) {
            const myNat = nationMap.get(myNationId), targetNat = nationMap.get(targetId);
            if (!myNat || !targetNat || !loggedInUsername) return;
            for (const p of proposalsMap.values()) {
                if (p.proposerNationId === myNationId && p.targetNationId === targetId && (p.status === 'voting' || p.status === 'passed')) {
                    return showToast('已存在針對該國的結盟提案或等待對方回覆！', 'warning');
                }
            }
            const propId = `prop_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`;
            const proposal = {
                id: propId,
                proposerNationId: myNationId,
                proposerNationName: myNat.name,
                targetNationId: targetId,
                targetNationName: targetNat.name,
                createdBy: loggedInUsername,
                createdAtMs: Date.now(),
                votes: { [loggedInUsername]: 'yes' },
                status: 'voting'
            };
            proposalsMap.set(propId, proposal);
            if (isCloudReady && currentUser && db) {
                try {
                    await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'alliance_proposals', propId), { ...proposal, createdAt: serverTimestamp() });
                } catch {}
            }
            await postSystemMessage(`🗳️ 【結盟投票】「${myNat.name}」發起了與「${targetNat.name}」的結盟投票！`);
            await evaluateProposalStatus(proposal);
            renderDiplomacyPanel();
        }

        async function castAllianceVote(propId, choice) {
            const proposal = proposalsMap.get(propId);
            if (!proposal || proposal.status !== 'voting' || !loggedInUsername) return;
            proposal.votes = { ...(proposal.votes || {}), [loggedInUsername]: choice };
            if (isCloudReady && currentUser && db) {
                try {
                    await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'alliance_proposals', propId), { votes: proposal.votes });
                } catch {}
            }
            await evaluateProposalStatus(proposal);
            renderDiplomacyPanel();
        }

        async function evaluateProposalStatus(proposal) {
            if (!proposal || proposal.status !== 'voting') return;
            const myNat = nationMap.get(proposal.proposerNationId);
            const total = Math.max(1, myNat?.memberCount || 1);
            const yes = Object.values(proposal.votes || {}).filter(v => v === 'yes').length;
            const no = Object.values(proposal.votes || {}).filter(v => v === 'no').length;
            let next = 'voting';
            if (yes > total / 2 || (total === 1 && yes >= 1)) next = 'passed';
            else if (no >= Math.ceil(total / 2) && total >= 2) next = 'rejected';
            if (next === 'voting') return;
            proposal.status = next;
            if (isCloudReady && currentUser && db) {
                try {
                    await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'alliance_proposals', proposal.id), { status: next });
                } catch {}
            }
            if (next === 'rejected') {
                return postSystemMessage(`❌ 【投票未通過】「${proposal.proposerNationName}」否決了與「${proposal.targetNationName}」的結盟。`);
            }
            const reciprocal = Array.from(proposalsMap.values()).find(
                p => p.proposerNationId === proposal.targetNationId && p.targetNationId === proposal.proposerNationId && (p.status === 'passed' || p.status === 'allied')
            );
            if (reciprocal) {
                proposal.status = 'allied';
                reciprocal.status = 'allied';
                const natA = nationMap.get(proposal.proposerNationId);
                const natB = nationMap.get(proposal.targetNationId);
                if (natA && natB) {
                    await updateNationRelations(natA.id, Array.from(new Set([...(natA.allies || []), natB.id])), (natA.enemies || []).filter(id => id !== natB.id));
                    await updateNationRelations(natB.id, Array.from(new Set([...(natB.allies || []), natA.id])), (natB.enemies || []).filter(id => id !== natA.id));
                }
                if (selectedTile) updateTileInfoCard(selectedTile);
                showToast(`🎉 互惠同盟締結成功！「${proposal.proposerNationName}」與「${proposal.targetNationName}」成為盟國！`, 'success');
                await postSystemMessage(`🤝 【同盟締結】「${proposal.proposerNationName}」與「${proposal.targetNationName}」雙方投票通過，正式成為盟國！`);
            } else {
                showToast(`國內投票通過！等待「${proposal.targetNationName}」投票回應。`, 'success');
                await postSystemMessage(`📨 【結盟邀請】「${proposal.proposerNationName}」已向「${proposal.targetNationName}」發出結盟邀請！`);
            }
        }

        function renderDiplomacyPanel() {
            const noNatDiv = document.getElementById('diplomacy-no-nation');
            const contentDiv = document.getElementById('diplomacy-content');
            if (!myNationId || !nationMap.has(myNationId)) {
                noNatDiv.classList.remove('hidden');
                contentDiv.classList.add('hidden');
                return;
            }
            noNatDiv.classList.add('hidden');
            contentDiv.classList.remove('hidden');

            const myNat = nationMap.get(myNationId);
            const allies = (myNat.allies || []).map(id => nationMap.get(id)).filter(Boolean);
            const enemies = (myNat.enemies || []).map(id => nationMap.get(id)).filter(Boolean);

            document.getElementById('diplomacy-allies-list').innerHTML = allies.length
                ? allies.map(n => `<div class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-sm shrink-0" style="background-color:${escapeHTML(n.color)}"></span><span class="truncate font-bold text-white">${escapeHTML(n.name)}</span></div>`).join('')
                : '<span class="text-slate-500">無</span>';
            document.getElementById('diplomacy-enemies-list').innerHTML = enemies.length
                ? enemies.map(n => `<div class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-sm shrink-0" style="background-color:${escapeHTML(n.color)}"></span><span class="truncate font-bold text-white">${escapeHTML(n.name)}</span></div>`).join('')
                : '<span class="text-slate-500">無</span>';

            const propContainer = document.getElementById('alliance-proposals-list');
            const relevant = Array.from(proposalsMap.values()).filter(
                p => (p.proposerNationId === myNationId && (p.status === 'voting' || p.status === 'passed')) ||
                     (p.targetNationId === myNationId && p.status === 'passed')
            );
            if (!relevant.length) {
                propContainer.innerHTML = '<div class="text-center text-slate-500 py-3 text-[11px] border border-dashed border-slate-700/70 rounded-xl">目前沒有進行中的投票</div>';
            } else {
                propContainer.innerHTML = relevant.map(p => {
                    if (p.targetNationId === myNationId && p.status === 'passed') {
                        return `<div class="bg-cyan-500/10 border border-cyan-400/40 rounded-2xl p-2.5 space-y-2"><div class="text-[11px] font-bold text-cyan-200">收到來自「${escapeHTML(p.proposerNationName)}」的結盟邀請！</div><button data-accept-prop="${escapeHTML(p.proposerNationId)}" class="accept-invite-btn w-full bg-cyan-500/25 hover:bg-cyan-500/40 border border-cyan-400/50 text-cyan-100 text-[11px] font-bold py-1.5 rounded-xl transition cursor-pointer">發起本國結盟投票回應</button></div>`;
                    }
                    const votes = p.votes || {};
                    const yes = Object.values(votes).filter(v => v === 'yes').length;
                    const no = Object.values(votes).filter(v => v === 'no').length;
                    const total = Math.max(1, myNat.memberCount || 1);
                    const pct = Math.min(100, Math.round((yes / total) * 100));
                    const myVote = loggedInUsername ? votes[loggedInUsername] : null;
                    return `<div class="bg-slate-900/90 border border-amber-400/35 rounded-2xl p-2.5 space-y-2">
                        <div class="flex items-center justify-between gap-2"><span class="text-xs font-bold text-white truncate">與「${escapeHTML(p.targetNationName)}」結盟</span><span class="text-[10px] font-bold text-amber-300 shrink-0">${p.status === 'passed' ? '待對方投票' : '投票中'}</span></div>
                        <div class="text-[10px] text-slate-400">贊成 ${yes} / 反對 ${no}（共 ${total} 人）</div>
                        <div class="w-full h-1.5 bg-slate-800 rounded-full overflow-hidden"><div class="h-full bg-emerald-400 transition-all" style="width:${pct}%"></div></div>
                        ${p.status === 'voting' ? `<div class="grid grid-cols-2 gap-1.5"><button data-vote-id="${escapeHTML(p.id)}" data-vote-choice="yes" class="vote-btn text-[11px] font-bold py-1.5 rounded-xl border cursor-pointer ${myVote === 'yes' ? 'bg-emerald-500 text-white border-emerald-300' : 'bg-emerald-500/15 text-emerald-300 border-emerald-500/40'}">贊成</button><button data-vote-id="${escapeHTML(p.id)}" data-vote-choice="no" class="vote-btn text-[11px] font-bold py-1.5 rounded-xl border cursor-pointer ${myVote === 'no' ? 'bg-rose-500 text-white border-rose-300' : 'bg-rose-500/15 text-rose-300 border-rose-500/40'}">反對</button></div>` : ''}
                    </div>`;
                }).join('');
                propContainer.querySelectorAll('.vote-btn').forEach(btn => btn.addEventListener('click', () => castAllianceVote(btn.dataset.voteId, btn.dataset.voteChoice)));
                propContainer.querySelectorAll('.accept-invite-btn').forEach(btn => btn.addEventListener('click', () => createAllianceProposal(btn.dataset.acceptProp)));
            }

            const othersDiv = document.getElementById('diplomacy-others-list');
            const others = Array.from(nationMap.values()).filter(n => n.id !== myNationId);
            othersDiv.innerHTML = others.length ? others.map(n => {
                const ally = isAllyNation(n.id), enemy = isEnemyNation(n.id);
                return `<div class="bg-slate-900/80 border border-slate-700/70 rounded-2xl p-2.5 flex items-center justify-between gap-2">
                    <div class="flex items-center gap-2 min-w-0"><span class="w-3.5 h-3.5 rounded-sm shrink-0" style="background-color:${escapeHTML(n.color)}"></span><span class="text-xs font-bold text-white truncate">${escapeHTML(n.name)}</span></div>
                    <div class="flex items-center gap-1 shrink-0">
                        ${ally ? `<button data-dip-action="break" data-target="${escapeHTML(n.id)}" class="dip-btn text-[10px] font-bold px-2 py-1 rounded-lg bg-amber-500/20 text-amber-300 border border-amber-400/40 cursor-pointer">解除盟約</button>`
                               : enemy ? `<button data-dip-action="peace" data-target="${escapeHTML(n.id)}" class="dip-btn text-[10px] font-bold px-2 py-1 rounded-lg bg-sky-500/20 text-sky-300 border border-sky-400/40 cursor-pointer">解除敵對</button>`
                                       : `<button data-dip-action="ally" data-target="${escapeHTML(n.id)}" class="dip-btn text-[10px] font-bold px-2 py-1 rounded-lg bg-emerald-500/20 text-emerald-300 border border-emerald-400/40 cursor-pointer">結盟投票</button><button data-dip-action="enemy" data-target="${escapeHTML(n.id)}" class="dip-btn text-[10px] font-bold px-2 py-1 rounded-lg bg-rose-500/20 text-rose-300 border border-rose-400/40 cursor-pointer">宣戰</button>`}
                    </div>
                </div>`;
            }).join('') : '<div class="text-center text-slate-500 py-3 text-[11px]">目前沒有其他國家。</div>';
            othersDiv.querySelectorAll('.dip-btn').forEach(btn => btn.addEventListener('click', () => {
                const { dipAction, target } = btn.dataset;
                if (dipAction === 'ally') createAllianceProposal(target);
                else if (dipAction === 'enemy') declareEnemy(target);
                else if (dipAction === 'peace') endHostility(target);
                else if (dipAction === 'break') breakAlliance(target);
            }));
        }

        // ============================================================
        // 10. 即時外交留言板
        // ============================================================
        function renderComments(list) {
            const container = document.getElementById('comments-list');
            if (!list || list.length === 0) {
                container.innerHTML = '<div class="text-center text-slate-500 py-8 text-xs">暫無留言，搶先發佈第一則外交宣言吧！</div>';
                return;
            }
            container.innerHTML = list.map(c => `
                <article class="bg-slate-900/80 border ${c.isSystem ? 'border-sky-400/45 bg-sky-950/40' : 'border-slate-700/60'} rounded-2xl p-2.5 space-y-1">
                    <div class="flex items-center justify-between gap-1.5">
                        <div class="flex items-center gap-1.5 min-w-0">
                            ${c.nationName ? `<span class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded-md text-[10px] font-bold text-white border border-white/15 shrink-0" style="background-color:${escapeHTML(c.nationColor || '#38bdf8')}33"><span class="w-1.5 h-1.5 rounded-full" style="background-color:${escapeHTML(c.nationColor || '#38bdf8')}"></span>${escapeHTML(c.nationName)}</span>` : ''}
                            <span class="text-xs font-bold ${c.isSystem ? 'text-amber-300' : 'text-sky-300'} truncate">${escapeHTML(c.nickname || '匿名玩家')}</span>
                        </div>
                        <span class="text-[10px] text-slate-500 shrink-0">${formatTime(c.createdAt || c.createdAtMs)}</span>
                    </div>
                    <p class="text-xs ${c.isSystem ? 'text-sky-100 font-semibold' : 'text-slate-200'} break-words leading-relaxed">${escapeHTML(c.content || '')}</p>
                </article>
            `).join('');
        }

        document.getElementById('comment-form').addEventListener('submit', async (e) => {
            e.preventDefault();
            if (!loggedInUsername) return showToast('請先登入帳號才能留言！', 'warning');
            const input = document.getElementById('comment-input');
            const content = input.value.trim();
            if (!content) return;
            const now = Date.now();
            if (now - lastCommentTime < 5000) return showToast(`發言太快囉！請等待 ${Math.ceil((5000 - (now - lastCommentTime)) / 1000)} 秒`, 'warning');
            lastCommentTime = now;
            input.value = '';
            const nat = myNationId ? nationMap.get(myNationId) : null;
            const payload = {
                nickname: loggedInUsername,
                content: content.slice(0, 150),
                nationName: nat ? nat.name : '無國籍',
                nationColor: nat ? nat.color : '#64748b',
                isSystem: false,
                createdAtMs: now
            };
            if (isCloudReady && currentUser && db) {
                try {
                    await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'territory_comments'), { ...payload, createdAt: serverTimestamp(), uid: currentUser.uid });
                } catch {}
            } else {
                localComments.unshift(payload);
                renderComments(localComments);
            }
        });

        // ============================================================
        // 11. 介面互動事件（分頁、拖曳平移、雙指縮放、小地圖）
        // ============================================================
        const tabBtns = document.querySelectorAll('.tab-btn');
        const tabContents = document.querySelectorAll('.tab-content');
        tabBtns.forEach(btn => btn.addEventListener('click', () => {
            const target = btn.getAttribute('data-tab');
            tabBtns.forEach(b => b.className = 'tab-btn text-slate-400 hover:text-white border border-transparent rounded-xl py-2 text-[11px] font-bold transition cursor-pointer');
            btn.className = 'tab-btn bg-sky-500/20 text-sky-300 border border-sky-400/40 rounded-xl py-2 text-[11px] font-bold transition cursor-pointer';
            tabContents.forEach(c => c.classList.toggle('hidden', c.id !== `tab-${target}`));
            if (target === 'diplomacy') renderDiplomacyPanel();
        }));

        document.getElementById('toggle-sidebar-btn').addEventListener('click', () => document.getElementById('sidebar').classList.toggle('translate-x-full'));
        document.getElementById('zoom-in-btn').addEventListener('click', () => { camera.zoom *= 1.35; clampCamera(); });
        document.getElementById('zoom-out-btn').addEventListener('click', () => { camera.zoom /= 1.35; clampCamera(); });
        document.getElementById('center-capital-btn').addEventListener('click', () => {
            if (myNationId) centerOnMyCapital();
            else { camera.x = MAP_W / 2; camera.y = MAP_H / 2; clampCamera(); }
        });

        minimapCanvas.addEventListener('click', (e) => {
            const rect = minimapCanvas.getBoundingClientRect();
            camera.x = ((e.clientX - rect.left) / rect.width) * MAP_W;
            camera.y = ((e.clientY - rect.top) / rect.height) * MAP_H;
            clampCamera();
        });

        canvas.addEventListener('mousedown', (e) => {
            if (e.button !== 0) return;
            isDragging = true;
            dragMoved = false;
            dragStartX = e.clientX;
            dragStartY = e.clientY;
            dragCamStartX = camera.x;
            dragCamStartY = camera.y;
        });

        window.addEventListener('mousemove', (e) => {
            if (isDragging) {
                const dx = e.clientX - dragStartX, dy = e.clientY - dragStartY;
                if (Math.hypot(dx, dy) > 5) dragMoved = true;
                camera.x = dragCamStartX - dx / camera.zoom;
                camera.y = dragCamStartY - dy / camera.zoom;
                clampCamera();
            } else {
                const tile = screenToTile(e.clientX, e.clientY);
                if (tile) {
                    hoverTile = tile;
                    if (!selectedTile) updateTileInfoCard(tile);
                }
            }
        });

        window.addEventListener('mouseup', (e) => {
            if (!isDragging) return;
            isDragging = false;
            if (!dragMoved) {
                const tile = screenToTile(e.clientX, e.clientY);
                if (tile) {
                    if (pendingCapitalNation) finalizeCreateNation(tile.x, tile.y);
                    else { selectedTile = tile; updateTileInfoCard(tile); }
                }
            }
        });

        canvas.addEventListener('wheel', (e) => {
            e.preventDefault();
            camera.zoom *= (e.deltaY < 0 ? 1.18 : 0.85);
            clampCamera();
        }, { passive: false });

        canvas.addEventListener('touchstart', (e) => {
            if (e.touches.length === 1) {
                isDragging = true;
                dragMoved = false;
                dragStartX = e.touches[0].clientX;
                dragStartY = e.touches[0].clientY;
                dragCamStartX = camera.x;
                dragCamStartY = camera.y;
            } else if (e.touches.length === 2) {
                isDragging = false;
                lastPinchDist = Math.hypot(
                    e.touches[0].clientX - e.touches[1].clientX,
                    e.touches[0].clientY - e.touches[1].clientY
                );
            }
        }, { passive: true });

        canvas.addEventListener('touchmove', (e) => {
            if (e.touches.length === 1 && isDragging) {
                const dx = e.touches[0].clientX - dragStartX;
                const dy = e.touches[0].clientY - dragStartY;
                if (Math.hypot(dx, dy) > 6) dragMoved = true;
                camera.x = dragCamStartX - dx / camera.zoom;
                camera.y = dragCamStartY - dy / camera.zoom;
                clampCamera();
            } else if (e.touches.length === 2 && lastPinchDist) {
                const dist = Math.hypot(
                    e.touches[0].clientX - e.touches[1].clientX,
                    e.touches[0].clientY - e.touches[1].clientY
                );
                camera.zoom *= dist / lastPinchDist;
                lastPinchDist = dist;
                clampCamera();
            }
        }, { passive: true });

        canvas.addEventListener('touchend', (e) => {
            if (e.touches.length === 0) {
                if (isDragging && !dragMoved && e.changedTouches.length === 1) {
                    const tile = screenToTile(e.changedTouches[0].clientX, e.changedTouches[0].clientY);
                    if (tile) {
                        if (pendingCapitalNation) finalizeCreateNation(tile.x, tile.y);
                        else { selectedTile = tile; updateTileInfoCard(tile); }
                    }
                }
                isDragging = false;
                lastPinchDist = null;
            }
        });

        window.addEventListener('resize', resizeCanvas);

        window.addEventListener('load', () => {
            resizeCanvas();
            clampCamera();
            requestAnimationFrame(renderLoop);
            initFirebase();
        });
    </script>
</body>
</html>
