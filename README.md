<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>$HASI Terminal | Crypto Market Tracker</title>
    <style>
        :root {
            --bg: #0a0c12;
            --panel: #11151f;
            --panel-2: #161c29;
            --line: #232a3a;
            --text: #e7e9ee;
            --muted: #8891a3;
            --gold: #d4af37;
            --green: #2bd576;
            --red: #ef5757;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: var(--bg);
            color: var(--text);
            font-family: 'Inter', 'Segoe UI', Tahoma, sans-serif;
            overflow-x: hidden;
        }

        .mono {
            font-family: 'JetBrains Mono', 'Courier New', monospace;
        }

        /* Header */
        header {
            background-color: var(--panel);
            border-bottom: 1px solid var(--line);
            padding: 14px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }

        .logo {
            font-size: 20px;
            font-weight: 700;
            color: var(--text);
            letter-spacing: 0.5px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo .mark {
            color: var(--gold);
            font-family: 'JetBrains Mono', monospace;
        }

        .status-pill {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 12px;
            color: var(--muted);
            font-family: 'JetBrains Mono', monospace;
        }

        .status-dot {
            width: 7px;
            height: 7px;
            border-radius: 50%;
            background-color: var(--green);
            box-shadow: 0 0 6px var(--green);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.4; }
        }

        /* Tabs */
        .tabs-container {
            display: flex;
            gap: 4px;
            background-color: var(--panel);
            padding: 0 5%;
            border-bottom: 1px solid var(--line);
            position: fixed;
            width: 100%;
            top: 53px;
            z-index: 999;
            overflow-x: auto;
        }

        .tab-btn {
            background: transparent;
            border: none;
            border-bottom: 2px solid transparent;
            color: var(--muted);
            font-size: 14px;
            font-weight: 600;
            padding: 14px 20px;
            cursor: pointer;
            white-space: nowrap;
            transition: color 0.15s ease, border-color 0.15s ease;
            font-family: inherit;
        }

        .tab-btn:hover {
            color: var(--text);
        }

        .tab-btn.active {
            color: var(--gold);
            border-bottom-color: var(--gold);
        }

        /* Main */
        .main-content {
            margin-top: 110px;
            padding: 24px 5% 60px;
            min-height: 80vh;
            max-width: 1400px;
            margin-inline: auto;
        }

        .crypto-panel {
            display: none;
        }

        .crypto-panel.active {
            display: block;
        }

        .panel-meta {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 14px;
            flex-wrap: wrap;
            gap: 10px;
        }

        .panel-title {
            font-size: 15px;
            font-weight: 700;
            color: var(--text);
        }

        .panel-sub {
            font-size: 12px;
            color: var(--muted);
            font-family: 'JetBrains Mono', monospace;
        }

        .source-tag {
            font-size: 11px;
            color: var(--muted);
            font-family: 'JetBrains Mono', monospace;
            border: 1px solid var(--line);
            padding: 4px 10px;
            border-radius: 4px;
        }

        /* Table */
        .table-wrap {
            background-color: var(--panel);
            border: 1px solid var(--line);
            border-radius: 10px;
            overflow: hidden;
        }

        .crypto-table {
            width: 100%;
            border-collapse: collapse;
        }

        .crypto-table th {
            background-color: var(--panel-2);
            color: var(--muted);
            text-align: right;
            padding: 12px 15px;
            font-size: 11px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            border-bottom: 1px solid var(--line);
        }

        .crypto-table td {
            padding: 13px 15px;
            border-bottom: 1px solid var(--line);
            font-size: 14px;
        }

        .crypto-table tbody tr:last-child td {
            border-bottom: none;
        }

        .crypto-table tbody tr:hover {
            background-color: var(--panel-2);
        }

        .coin-info {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .coin-icon {
            width: 26px;
            height: 26px;
            border-radius: 50%;
            object-fit: cover;
            background-color: var(--panel-2);
        }

        .coin-name {
            font-weight: 600;
            color: var(--text);
        }

        .coin-ticker {
            color: var(--muted);
            font-size: 12px;
            font-family: 'JetBrains Mono', monospace;
        }

        .price-up { color: var(--green); }
        .price-down { color: var(--red); }
        .price { font-family: 'JetBrains Mono', monospace; }

        /* Loading / error / empty */
        .state-row td {
            text-align: center;
            color: var(--muted);
            padding: 40px 15px;
            font-family: 'JetBrains Mono', monospace;
            font-size: 13px;
        }

        /* Coming soon panel */
        .coming-soon {
            background-color: var(--panel);
            border: 1px solid var(--line);
            border-radius: 10px;
            padding: 50px 30px;
            text-align: center;
        }

        .coming-soon .badge {
            display: inline-block;
            font-family: 'JetBrains Mono', monospace;
            font-size: 11px;
            letter-spacing: 1px;
            color: var(--gold);
            border: 1px solid var(--gold);
            border-radius: 999px;
            padding: 5px 14px;
            margin-bottom: 18px;
        }

        .coming-soon h2 {
            font-size: 24px;
            color: var(--text);
            margin-bottom: 10px;
        }

        .coming-soon p {
            color: var(--muted);
            font-size: 14px;
            max-width: 480px;
            margin: 0 auto 6px;
            line-height: 1.7;
        }

        .coming-soon .ca {
            margin-top: 20px;
            font-family: 'JetBrains Mono', monospace;
            font-size: 12px;
            color: var(--muted);
            background-color: var(--panel-2);
            border: 1px solid var(--line);
            border-radius: 6px;
            padding: 10px 14px;
            display: inline-block;
            word-break: break-all;
        }

        /* Disclaimer */
        .disclaimer {
            margin-top: 20px;
            font-size: 12px;
            color: var(--muted);
            line-height: 1.8;
            border-top: 1px solid var(--line);
            padding-top: 16px;
        }

        footer {
            background-color: var(--panel);
            padding: 22px 5%;
            text-align: center;
            color: var(--muted);
            font-size: 12px;
            border-top: 1px solid var(--line);
        }

        @media (max-width: 640px) {
            .crypto-table th:nth-child(4),
            .crypto-table td:nth-child(4) {
                display: none;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="logo"><span class="mark">$HASI</span> Terminal</div>
        <div class="status-pill">
            <span class="status-dot"></span>
            <span id="status-text">جارِ الاتصال بـ CoinGecko...</span>
        </div>
    </header>

    <div class="tabs-container">
        <button class="tab-btn active" onclick="switchTab('top', this)">أكبر العملات</button>
        <button class="tab-btn" onclick="switchTab('trending', this)">الأكثر تداولاً</button>
        <button class="tab-btn" onclick="switchTab('hasi', this)">$HASI</button>
    </div>

    <main class="main-content">

        <div id="top" class="crypto-panel active">
            <div class="panel-meta">
                <div>
                    <div class="panel-title">أكبر 50 عملة حسب القيمة السوقية</div>
                    <div class="panel-sub" id="top-updated">—</div>
                </div>
                <span class="source-tag">المصدر: CoinGecko API</span>
            </div>
            <div class="table-wrap">
                <table class="crypto-table">
                    <thead>
                        <tr>
                            <th>العملة</th>
                            <th>السعر</th>
                            <th>تغير 24 ساعة</th>
                            <th>القيمة السوقية</th>
                        </tr>
                    </thead>
                    <tbody id="top-list">
                        <tr class="state-row"><td colspan="4">جارِ تحميل البيانات...</td></tr>
                    </tbody>
                </table>
            </div>
        </div>

        <div id="trending" class="crypto-panel">
            <div class="panel-meta">
                <div>
                    <div class="panel-title">العملات الأكثر بحثاً حالياً</div>
                    <div class="panel-sub" id="trending-updated">—</div>
                </div>
                <span class="source-tag">المصدر: CoinGecko API</span>
            </div>
            <div class="table-wrap">
                <table class="crypto-table">
                    <thead>
                        <tr>
                            <th>العملة</th>
                            <th>السعر</th>
                            <th>تغير 24 ساعة</th>
                            <th>الترتيب السوقي</th>
                        </tr>
                    </thead>
                    <tbody id="trending-list">
                        <tr class="state-row"><td colspan="4">جارِ تحميل البيانات...</td></tr>
                    </tbody>
                </table>
            </div>
        </div>

        <div id="hasi" class="crypto-panel">
            <div class="coming-soon">
                <span class="badge">قريباً · COMING SOON</span>
                <h2>$HASI</h2>
                <p>
                    سعر $HASI الحي وبيانات السيولة قيد الإعداد وسيتم ربطها قريباً ببيانات حقيقية
                    من السلسلة (on-chain) بدلاً من أي أرقام تجريبية.
                </p>
                <p>
                    حتى ذلك الحين، يمكنك متابعة العملة مباشرة عبر الرابط أدناه.
                </p>
                <div class="ca">
                    العقد: 5VVJXDHASpPBTExoN7reuN5x45KDwURLdWJMoF6Npump
                </div>
                <div style="margin-top: 22px;">
                    <a href="https://pump.fun/5VVJXDHASpPBTExoN7reuN5x45KDwURLdWJMoF6Npump" target="_blank"
                       style="color:#0a0c12; background-color: var(--gold); padding: 10px 22px; border-radius: 6px; font-weight:700; text-decoration:none; font-size:13px;">
                       عرض على pump.fun
                    </a>
                </div>
            </div>
        </div>

    </main>

    <footer>
        <p>جميع الأسعار مأخوذة من CoinGecko API العام وقد تتأخر بضع دقائق عن السوق الفعلي.</p>
        <div class="disclaimer">
            هذا الموقع لأغراض المتابعة والمعلومات فقط، وليس نصيحة استثمارية أو مالية.
            الأصول الرقمية شديدة التقلب وتنطوي على مخاطر عالية، بما في ذلك احتمال خسارة كامل رأس المال المستثمر.
            قم دائماً بإجراء بحثك الخاص (DYOR) قبل اتخاذ أي قرار.
        </div>
        <p style="margin-top:10px;">&copy; 2026 $HASI Terminal</p>
    </footer>

    <script>
        function switchTab(tabId, btn) {
            document.querySelectorAll('.crypto-panel').forEach(panel => panel.classList.remove('active'));
            document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
            document.getElementById(tabId).classList.add('active');
            btn.classList.add('active');
        }

        function formatPrice(p) {
            if (p === null || p === undefined) return '—';
            if (p >= 1) return '$' + p.toLocaleString('en-US', { maximumFractionDigits: 2 });
            return '$' + p.toLocaleString('en-US', { maximumFractionDigits: 6 });
        }

        function formatMarketCap(mc) {
            if (!mc) return '—';
            if (mc >= 1e9) return '$' + (mc / 1e9).toFixed(2) + 'B';
            if (mc >= 1e6) return '$' + (mc / 1e6).toFixed(2) + 'M';
            return '$' + mc.toLocaleString('en-US');
        }

        function changeCell(change) {
            if (change === null || change === undefined) return '<span>—</span>';
            const cls = change >= 0 ? 'price-up' : 'price-down';
            const sign = change >= 0 ? '+' : '';
            return `<span class="${cls} mono">${sign}${change.toFixed(2)}%</span>`;
        }

        function setStatus(text, ok) {
            const el = document.getElementById('status-text');
            el.textContent = text;
            document.querySelector('.status-dot').style.backgroundColor = ok ? 'var(--green)' : 'var(--red)';
        }

        async function loadTopCoins() {
            try {
                const res = await fetch('https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&order=market_cap_desc&per_page=50&page=1&sparkline=false');
                if (!res.ok) throw new Error('HTTP ' + res.status);
                const data = await res.json();

                let html = '';
                data.forEach(coin => {
                    html += `<tr>
                        <td><div class="coin-info">
                            <img class="coin-icon" src="${coin.image}" alt="${coin.symbol}" loading="lazy">
                            <div>
                                <div class="coin-name">${coin.name}</div>
                                <div class="coin-ticker">${coin.symbol.toUpperCase()}</div>
                            </div>
                        </div></td>
                        <td class="price">${formatPrice(coin.current_price)}</td>
                        <td>${changeCell(coin.price_change_percentage_24h)}</td>
                        <td class="mono">${formatMarketCap(coin.market_cap)}</td>
                    </tr>`;
                });
                document.getElementById('top-list').innerHTML = html;
                document.getElementById('top-updated').textContent = 'آخر تحديث: ' + new Date().toLocaleTimeString('ar-EG');
                setStatus('متصل · بيانات حية من CoinGecko', true);
            } catch (err) {
                document.getElementById('top-list').innerHTML =
                    '<tr class="state-row"><td colspan="4">تعذّر تحميل البيانات حالياً. حاول مرة أخرى لاحقاً.</td></tr>';
                setStatus('تعذّر الاتصال بـ CoinGecko', false);
            }
        }

        async function loadTrending() {
            try {
                const res = await fetch('https://api.coingecko.com/api/v3/search/trending');
                if (!res.ok) throw new Error('HTTP ' + res.status);
                const data = await res.json();
                const coins = data.coins || [];

                if (coins.length === 0) {
                    document.getElementById('trending-list').innerHTML =
                        '<tr class="state-row"><td colspan="4">لا توجد بيانات متاحة حالياً.</td></tr>';
                    return;
                }

                let html = '';
                coins.forEach(item => {
                    const c = item.item;
                    const price = c.data && c.data.price ? c.data.price : null;
                    const change = c.data && c.data.price_change_percentage_24h && c.data.price_change_percentage_24h.usd
                        ? c.data.price_change_percentage_24h.usd : null;
                    html += `<tr>
                        <td><div class="coin-info">
                            <img class="coin-icon" src="${c.small}" alt="${c.symbol}" loading="lazy">
                            <div>
                                <div class="coin-name">${c.name}</div>
                                <div class="coin-ticker">${c.symbol.toUpperCase()}</div>
                            </div>
                        </div></td>
                        <td class="price">${price ? formatPrice(price) : '—'}</td>
                        <td>${changeCell(change)}</td>
                        <td class="mono">#${c.market_cap_rank || '—'}</td>
                    </tr>`;
                });
                document.getElementById('trending-list').innerHTML = html;
                document.getElementById('trending-updated').textContent = 'آخر تحديث: ' + new Date().toLocaleTimeString('ar-EG');
            } catch (err) {
                document.getElementById('trending-list').innerHTML =
                    '<tr class="state-row"><td colspan="4">تعذّر تحميل البيانات حالياً. حاول مرة أخرى لاحقاً.</td></tr>';
            }
        }

        function loadAll() {
            loadTopCoins();
            loadTrending();
        }

        loadAll();
        // CoinGecko free tier: refresh every 60s to respect rate limits
        setInterval(loadAll, 60000);
    </script>
</body>
</html>
