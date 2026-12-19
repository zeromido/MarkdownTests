Run this Windows `cmd` one-liner to create the directory and empty files:

```cmd
mkdir wealthpilot\icons wealthpilot\js && type nul > wealthpilot\index.html && type nul > wealthpilot\styles.css && type nul > wealthpilot\manifest.json && type nul > wealthpilot\sw.js && type nul > wealthpilot\icons\icon.svg && type nul > wealthpilot\js\config.js && type nul > wealthpilot\js\storage.js && type nul > wealthpilot\js\cairo-time.js && type nul > wealthpilot\js\csv.js && type nul > wealthpilot\js\portfolio.js && type nul > wealthpilot\js\fx-api.js && type nul > wealthpilot\js\ui.js && type nul > wealthpilot\js\app.js
```

### `wealthpilot/icons/icon.svg`
```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512">
  <rect width="512" height="512" rx="112" fill="#059669"/>
  <path d="M116 152h58l44 152 38-114 38 114 44-152h58l-74 216h-52l-34-100-34 100h-52z" fill="#ffffff"/>
</svg>
```

### `wealthpilot/manifest.json`
```json
{
  "name": "WealthPilot — Cashew Portfolio & Gold Copilot",
  "short_name": "WealthPilot",
  "description": "Offline-first portfolio tracker, Cashew CSV importer, and Core + Dip Gold copilot.",
  "start_url": "./index.html",
  "scope": "./",
  "display": "standalone",
  "background_color": "#020617",
  "theme_color": "#0f172a",
  "icons": [
    {
      "src": "./icons/icon.svg",
      "sizes": "any",
      "type": "image/svg+xml",
      "purpose": "any maskable"
    }
  ]
}
```

### `wealthpilot/sw.js`
```js
const CACHE_NAME = 'wealthpilot-shell-v1';
const APP_SHELL = [
  './',
  './index.html',
  './styles.css',
  './manifest.json',
  './icons/icon.svg',
  './js/config.js',
  './js/storage.js',
  './js/cairo-time.js',
  './js/csv.js',
  './js/portfolio.js',
  './js/fx-api.js',
  './js/ui.js',
  './js/app.js'
];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => cache.addAll(APP_SHELL))
  );
  self.skipWaiting();
});

self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((keys) =>
      Promise.all(
        keys
          .filter((key) => key.startsWith('wealthpilot-shell-') && key !== CACHE_NAME)
          .map((key) => caches.delete(key))
      )
    )
  );
  self.clients.claim();
});

self.addEventListener('fetch', (event) => {
  const { request } = event;
  if (request.method !== 'GET') return;

  const url = new URL(request.url);
  if (url.origin !== self.location.origin) {
    // External FX API calls use network only; app falls back to cached FX in localStorage
    return;
  }

  event.respondWith(
    caches.match(request).then((cached) => {
      if (cached) return cached;
      return fetch(request)
        .then((response) => {
          if (response && response.status === 200 && response.type === 'basic') {
            const copy = response.clone();
            caches.open(CACHE_NAME).then((cache) => cache.put(request, copy));
          }
          return response;
        })
        .catch(() => {
          if (request.mode === 'navigate') {
            return caches.match('./index.html');
          }
          return new Response('Offline', { status: 503, statusText: 'Offline' });
        });
    })
  );
});
```

### `wealthpilot/index.html`
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>WealthPilot — Cashew Portfolio &amp; Gold Copilot</title>
  <meta name="theme-color" content="#0f172a" id="meta-theme-color" />
  <link rel="manifest" href="./manifest.json" />
  <link rel="icon" type="image/svg+xml" href="./icons/icon.svg" />

  <!-- Apply saved theme from single localStorage key before first paint -->
  <script>
    (function () {
      try {
        var raw = localStorage.getItem('wealthpilot_v1');
        var theme = 'dark';
        if (raw) {
          var parsed = JSON.parse(raw);
          if (parsed && (parsed.theme === 'light' || parsed.theme === 'dark')) {
            theme = parsed.theme;
          }
        } else {
          var legacyTheme = localStorage.getItem('wealthpilot_theme_v1');
          if (legacyTheme === 'light' || legacyTheme === 'dark') {
            theme = legacyTheme;
          }
        }
        document.documentElement.classList.toggle('dark', theme === 'dark');
        var meta = document.getElementById('meta-theme-color');
        if (meta) meta.setAttribute('content', theme === 'dark' ? '#0f172a' : '#f8fafc');
      } catch (e) {}
    })();
  </script>

  <link rel="stylesheet" href="./styles.css" />
</head>
<body>

  <!-- Top App Header -->
  <header class="app-header">
    <div class="header-inner">
      <!-- Brand -->
      <div class="brand-wrap">
        <div class="brand-logo" aria-hidden="true">W</div>
        <div>
          <h1 class="brand-title">WealthPilot</h1>
          <div class="clock-row">
            <p class="clock-text" id="cairo-clock-header">Cairo Time: Loading...</p>
            <button type="button" id="dst-toggle-btn" class="dst-btn" title="Override Cairo DST if Chrome 109 does not detect Egypt summer time">
              DST: Auto
            </button>
          </div>
        </div>
      </div>

      <!-- Desktop Navigation Tabs -->
      <nav class="desktop-nav" id="desktop-nav" aria-label="Primary Navigation">
        <button type="button" data-tab="dashboard" class="nav-btn active">Dashboard</button>
        <button type="button" data-tab="gold" class="nav-btn">Core + Dip Gold</button>
        <button type="button" data-tab="logs" class="nav-btn">Logs &amp; Trends</button>
        <button type="button" data-tab="rules" class="nav-btn">Rule Card</button>
      </nav>

      <!-- Header Actions: Theme Toggle -->
      <div class="header-actions">
        <button type="button" id="theme-toggle" aria-label="Toggle Dark Mode" class="icon-btn">
          <svg id="icon-sun" class="svg-icon sun-icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <circle cx="12" cy="12" r="4"></circle>
            <path d="M12 2v2m0 16v2M4.93 4.93l1.41 1.41m11.32 11.32l1.41 1.41M2 12h2m16 0h2M6.34 17.66l-1.41 1.41M19.07 4.93l-1.41 1.41"></path>
          </svg>
          <svg id="icon-moon" class="svg-icon moon-icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"></path>
          </svg>
        </button>
      </div>
    </div>
  </header>

  <!-- Toast Notification Banner -->
  <div id="toast-container" class="toast-container" aria-live="polite"></div>

  <!-- Main Content Container -->
  <main class="main-container">

    <!-- ========================================================= -->
    <!-- TAB 1: DASHBOARD & BALANCES                               -->
    <!-- ========================================================= -->
    <section id="tab-dashboard" class="tab-panel animate-fade">

      <!-- 1st of the Month Auto-Reminder Banner for nsave Price Alert -->
      <div id="nsave-monthly-reminder" class="banner-amber hidden">
        <div class="banner-left">
          <div class="banner-icon amber-bg">
            <svg class="svg-icon-lg" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9" />
            </svg>
          </div>
          <div>
            <h3 class="banner-title-amber">Monthly nsave Price Alert Reset Due</h3>
            <p class="banner-desc-amber">
              It is a new month. Verify your 30-day USD/EGP average rate below (from Google Finance or the live FX API) to update your nsave rally alerts.
            </p>
          </div>
        </div>
        <button type="button" id="jump-to-nsave-btn" class="btn btn-amber shrink-0">Update Alert</button>
      </div>

      <!-- Cashew CSV Import Bar -->
      <div id="csv-dropzone" class="csv-dropzone">
        <input type="file" id="cashew-csv-input" accept=".csv,text/csv" class="hidden" />
        <div class="csv-dropzone-row">
          <div class="csv-dropzone-left">
            <div class="banner-icon emerald-bg">
              <svg class="svg-icon-lg" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12" />
              </svg>
            </div>
            <div>
              <h2 class="section-title">Import Cashew CSV Export</h2>
              <p class="muted-text">
                In Cashew: <strong>More -&gt; Settings -&gt; Import &amp; Export -&gt; Export CSV</strong>. Sums exported transactions by account (ensure full history &amp; opening balances are included).
              </p>
            </div>
          </div>
          <div class="csv-actions shrink-0">
            <button type="button" id="open-mapper-btn" class="btn btn-secondary hidden">Account Map</button>
            <button type="button" id="trigger-csv-btn" class="btn btn-emerald">Select CSV</button>
          </div>
        </div>
        <div id="csv-last-imported" class="csv-summary-bar hidden">
          <span id="csv-summary-text"></span>
          <button type="button" id="edit-mapping-inline" class="link-btn">Edit Mapping</button>
        </div>
      </div>

      <!-- Account Mapping Panel -->
      <div id="csv-mapping-panel" class="card mapping-card hidden">
        <div class="card-header">
          <div>
            <h3 class="mapping-title">Map Cashew Accounts to WealthPilot Buckets</h3>
            <p class="muted-text">Saved automatically so future CSV exports update your numbers in 1 tap.</p>
          </div>
          <button type="button" id="close-mapper-btn" class="close-btn" aria-label="Close mapping panel">
            <svg class="svg-icon" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>
        <div id="csv-mapping-rows" class="mapping-rows"></div>
        <div class="mapping-footer">
          <button type="button" id="apply-mapping-btn" class="btn btn-emerald">Save &amp; Apply Balances</button>
        </div>
      </div>

      <!-- Top Summary KPIs + Allocation Chart -->
      <div class="grid-12">
        <!-- Net Worth & Allocation Donut Card -->
        <div class="card col-span-5 flex-col-between">
          <div>
            <div class="card-header">
              <span class="kpi-label">Total Net Worth</span>
              <span class="pill pill-emerald">100% Halal Mix</span>
            </div>
            <div class="kpi-value-row">
              <span id="kpi-total-usd" class="kpi-usd">$0.00</span>
              <span id="kpi-total-egp" class="kpi-egp">0 EGP</span>
            </div>
          </div>

          <!-- SVG Donut Chart + Legend -->
          <div class="donut-wrap">
            <div class="donut-svg-box">
              <svg viewBox="0 0 36 36" class="donut-svg">
                <circle cx="18" cy="18" r="14" fill="none" class="donut-track" stroke-width="4.5"></circle>
                <circle id="donut-usd" cx="18" cy="18" r="14" fill="none" stroke="#10b981" stroke-width="4.5" stroke-dasharray="0 100" stroke-linecap="butt"></circle>
                <circle id="donut-egp" cx="18" cy="18" r="14" fill="none" stroke="#3b82f6" stroke-width="4.5" stroke-dasharray="0 100" stroke-dashoffset="0"></circle>
                <circle id="donut-gold" cx="18" cy="18" r="14" fill="none" stroke="#f59e0b" stroke-width="4.5" stroke-dasharray="0 100" stroke-dashoffset="0"></circle>
              </svg>
              <div class="donut-center">
                <span class="donut-center-label">Target</span>
                <span class="donut-center-val">70 / 20 / 10</span>
              </div>
            </div>

            <div class="donut-legend">
              <div class="legend-row">
                <span class="legend-name"><span class="dot dot-emerald"></span>USD Core</span>
                <span id="legend-usd-pct" class="legend-val">0%</span>
              </div>
              <div class="legend-row">
                <span class="legend-name"><span class="dot dot-blue"></span>EGP Buffer</span>
                <span id="legend-egp-pct" class="legend-val">0%</span>
              </div>
              <div class="legend-row">
                <span class="legend-name"><span class="dot dot-amber"></span>Gold Hedge</span>
                <span id="legend-gold-pct" class="legend-val">0%</span>
              </div>
            </div>
          </div>

          <button type="button" id="quick-save-snapshot-btn" class="btn btn-dark btn-full">
            <svg class="svg-icon text-emerald" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M8 7H5a2 2 0 00-2 2v9a2 2 0 002 2h14a2 2 0 002-2V9a2 2 0 00-2-2h-3m-1 4l-3 3m0 0l-3-3m3 3V4" />
            </svg>
            Save Snapshot to Monthly Logs
          </button>
        </div>

        <!-- Allocation Comparison Bars -->
        <div class="card col-span-7 flex-col-between gap-4">
          <div class="card-header">
            <h3 class="section-title">Allocation vs. Target Guardrails</h3>
            <span id="egp-months-badge" class="badge badge-blue">EGP: 0.0 mos</span>
          </div>

          <!-- USD Bar -->
          <div class="bar-group">
            <div class="bar-labels">
              <div>
                <span class="bar-title">USD Core Savings (incl. Dip Jar)</span>
                <span class="bar-target">Target: 65%-75%</span>
              </div>
              <div class="bar-numbers">
                <span id="bar-usd-val" class="bar-subval">$0</span>
                <span id="bar-usd-pct" class="bar-pct text-emerald">0.0%</span>
              </div>
            </div>
            <div class="progress-track">
              <div class="progress-band band-emerald" style="left: 65%; width: 10%;" title="Target Range: 65% - 75%"></div>
              <div id="bar-usd-fill" class="progress-fill fill-emerald" style="width: 0%;"></div>
            </div>
          </div>

          <!-- EGP Bar -->
          <div class="bar-group">
            <div class="bar-labels">
              <div>
                <span class="bar-title">EGP Living Buffer</span>
                <span class="bar-target">Target: 15%-25% (1-3 mos bills)</span>
              </div>
              <div class="bar-numbers">
                <span id="bar-egp-val" class="bar-subval">$0</span>
                <span id="bar-egp-pct" class="bar-pct text-blue">0.0%</span>
              </div>
            </div>
            <div class="progress-track">
              <div class="progress-band band-blue" style="left: 15%; width: 10%;" title="Target Range: 15% - 25%"></div>
              <div id="bar-egp-fill" class="progress-fill fill-blue" style="width: 0%;"></div>
            </div>
          </div>

          <!-- Gold Bar -->
          <div class="bar-group">
            <div class="bar-labels">
              <div>
                <span class="bar-title">Gold Inflation Hedge</span>
                <span class="bar-target">Target: 10% (Trim &gt;=13%)</span>
              </div>
              <div class="bar-numbers">
                <span id="bar-gold-val" class="bar-subval">$0</span>
                <span id="bar-gold-pct" class="bar-pct text-amber">0.0%</span>
              </div>
            </div>
            <div class="progress-track">
              <div class="progress-band band-amber" style="left: 8%; width: 4%;" title="Safe Band: 8% - 12%"></div>
              <div id="bar-gold-fill" class="progress-fill fill-amber" style="width: 0%;"></div>
            </div>
          </div>

          <p class="tiny-note">
            Shaded bands show your safe target ranges. Remember: anchor EGP to <strong>1-3 months of living expenses</strong> as total wealth grows.
          </p>
        </div>
      </div>

      <!-- Smart Action Tips Engine -->
      <div class="card space-y-md">
        <div class="card-header wrap-gap">
          <div class="flex-row-center">
            <span class="pulse-dot"></span>
            <h3 class="section-title">Smart Action Tips (Live Rules &amp; Cairo Clock)</h3>
          </div>
          <span id="market-status-pill" class="pill pill-neutral">Checking market hours...</span>
        </div>
        <div id="smart-tips-list" class="grid-2-md"></div>
      </div>

      <!-- Manual / Quick Override Input Panel -->
      <div class="card space-y-md">
        <div class="card-header wrap-gap">
          <div>
            <h3 class="section-title">Cashew Balances &amp; Parameters</h3>
            <p class="muted-text">Auto-filled by CSV import or type directly to simulate moves.</p>
          </div>
          <button type="button" id="load-sample-btn" class="btn btn-secondary shrink-0">Load Example</button>
        </div>

        <div class="grid-3-inputs">
          <div class="field">
            <label for="input-usd-core">1. USD Core Savings ($)</label>
            <input type="number" min="0" step="0.01" id="input-usd-core" placeholder="e.g. 2100" class="input ring-emerald" />
          </div>
          <div class="field">
            <label for="input-egp-buffer">2. EGP Living Buffer (EGP)</label>
            <input type="number" min="0" step="1" id="input-egp-buffer" placeholder="e.g. 32400" class="input ring-blue" />
          </div>
          <div class="field">
            <label for="input-dip-jar">3. Gold Dip Jar ($)</label>
            <input type="number" min="0" step="0.01" id="input-dip-jar" placeholder="e.g. 60" class="input ring-emerald" />
          </div>
          <div class="field">
            <label for="input-gold-egp">4. Thndr Gold &amp; Bullion (EGP)</label>
            <input type="number" min="0" step="1" id="input-gold-egp" placeholder="e.g. 16200" class="input ring-amber" />
          </div>
          <div class="field">
            <label for="input-fx-rate">USD / EGP Exchange Rate</label>
            <input type="number" min="0.01" step="0.01" id="input-fx-rate" placeholder="54.00" class="input ring-emerald" />
          </div>
          <div class="field">
            <label for="input-monthly-egp">Monthly EGP Expenses (1-Mo Baseline)</label>
            <input type="number" min="1" step="100" id="input-monthly-egp" placeholder="25000" class="input ring-blue" />
          </div>
        </div>
      </div>

      <!-- Automated Monthly nsave Price Alert Card -->
      <div id="nsave-alert-card" class="card space-y-md">
        <div class="card-header wrap-gap">
          <div>
            <div class="flex-row-center">
              <h3 class="section-title">nsave Monthly Rally Alert</h3>
              <span id="nsave-status-badge" class="pill pill-amber">Update Due</span>
            </div>
            <p class="muted-text mt-1">
              Once a month (on the 1st), enter your 30-day average USD/EGP spot rate (from Google Finance or the live API below) to calculate spread-adjusted nsave alerts.
            </p>
          </div>
          <span id="nsave-last-updated-label" class="tiny-note shrink-0">Last updated: Never</span>
        </div>

        <div class="fx-bar">
          <span id="live-fx-status" class="fx-status">Live FX API: Checking cache...</span>
          <div class="fx-btn-group shrink-0">
            <button type="button" id="apply-live-fx-btn" class="btn btn-emerald btn-xs hidden">Apply to Inputs</button>
            <button type="button" id="fetch-live-fx-btn" class="btn btn-blue btn-xs">
              <svg class="svg-icon-sm" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
              </svg>
              Refresh Live Rates
            </button>
          </div>
        </div>

        <div class="grid-2-sm">
          <div class="field">
            <label for="input-google-30d-avg">30-Day Avg Spot Rate (USD/EGP)</label>
            <input type="number" min="0.01" step="0.01" id="input-google-30d-avg" placeholder="53.95" class="input ring-blue" />
          </div>
          <div class="field">
            <label for="input-nsave-spread">nsave Spread Adjustment (%)</label>
            <input type="number" min="0" step="0.1" id="input-nsave-spread" placeholder="1.0" class="input ring-blue" />
          </div>
        </div>

        <div class="grid-3-cards">
          <div class="metric-box neutral-box">
            <span class="metric-label">Baseline nsave Rate</span>
            <div id="nsave-baseline-val" class="metric-val">53.41 EGP</div>
            <p class="metric-note">30d Avg * (1 - spread%)</p>
          </div>
          <div class="metric-box emerald-box">
            <span class="metric-label text-emerald">Good Rally Alert (+0.35)</span>
            <div id="nsave-good-rally-val" class="metric-val text-emerald">53.76 EGP</div>
            <p class="metric-note">Convert upcoming month's bills early (&gt;=$107 = $0 fee).</p>
          </div>
          <div class="metric-box amber-box">
            <span class="metric-label text-amber">Strong Spike Alert (+0.65)</span>
            <div id="nsave-strong-spike-val" class="metric-val text-amber">54.06 EGP</div>
            <p class="metric-note">Convert 1-2 mos expenses early (cap at 3-mo EGP buffer).</p>
          </div>
        </div>

        <div class="actions-end">
          <button type="button" id="copy-nsave-alerts-btn" class="btn btn-secondary">Copy Alert Targets</button>
          <button type="button" id="mark-nsave-updated-btn" class="btn btn-emerald">Mark Updated for This Month</button>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- TAB 2: CORE + DIP GOLD CALCULATOR                         -->
    <!-- ========================================================= -->
    <section id="tab-gold" class="tab-panel hidden animate-fade">
      <div id="thndr-window-card" class="thndr-banner emerald-banner">
        <div>
          <h3 id="thndr-window-title" class="section-title">Checking Thndr Gold Window...</h3>
          <p id="thndr-window-desc" class="muted-text">Loading Cairo execution cut-offs (Sun-Thu).</p>
        </div>
        <span id="thndr-next-cutoff" class="cutoff-pill shrink-0">Next Cut-off: --</span>
      </div>

      <div class="card space-y-lg">
        <div class="card-header wrap-gap">
          <div>
            <h3 class="section-title">Core + Dip Gold Calculator</h3>
            <p class="muted-text">Measure local EGP/g pullback from the 30-60 day high (1.5% buy fee, 0% sell fee). Note: sharp EGP strengthening can mimic a gold dip.</p>
          </div>
          <span id="gold-tier-badge" class="pill pill-neutral">Hold Jar (&lt; 3% Drop)</span>
        </div>

        <div class="grid-4-inputs">
          <div class="field">
            <label for="gold-high-price">30-60 Day High (EGP/g)</label>
            <input type="number" min="1" step="1" id="gold-high-price" placeholder="4250" class="input ring-amber" />
          </div>
          <div class="field">
            <label for="gold-curr-price">Current Gold Price (EGP/g)</label>
            <input type="number" min="1" step="1" id="gold-curr-price" placeholder="4080" class="input ring-amber" />
          </div>
          <div class="field">
            <label for="gold-dip-jar-sync">Available Dip Jar ($)</label>
            <input type="number" min="0" step="0.01" id="gold-dip-jar-sync" placeholder="60" class="input ring-emerald" />
          </div>
          <div class="field">
            <label for="gold-days-since-dip">Days Since Last 3%+ Dip</label>
            <input type="number" min="0" step="1" id="gold-days-since-dip" placeholder="22" class="input ring-blue" />
          </div>
        </div>

        <div class="grid-12 align-center">
          <div class="col-span-3 metric-box neutral-box text-center">
            <span class="metric-label">Pullback From High</span>
            <div id="gold-dip-pct" class="pullback-val text-amber">0.00%</div>
          </div>

          <div class="col-span-9 tier-grid">
            <div id="tier-card-0" class="tier-card">
              <div class="tier-range">Under 3%</div>
              <div class="tier-action">Hold</div>
              <div class="tier-sub">Keep Core only</div>
            </div>
            <div id="tier-card-1" class="tier-card">
              <div class="tier-range">3% - 4.9%</div>
              <div class="tier-action">Deploy 25%</div>
              <div class="tier-sub">Tier 1 Dip</div>
            </div>
            <div id="tier-card-2" class="tier-card">
              <div class="tier-range">5% - 8.9%</div>
              <div class="tier-action">Deploy 35%</div>
              <div class="tier-sub">Tier 2 Dip</div>
            </div>
            <div id="tier-card-3" class="tier-card">
              <div class="tier-range">9%+</div>
              <div class="tier-action">Deploy 40%</div>
              <div class="tier-sub">Tier 3 Deep Dip</div>
            </div>
          </div>
        </div>

        <div class="metric-box neutral-box space-y-md">
          <div>
            <h4 id="gold-action-title" class="section-subtitle">Hold Dip Jar</h4>
            <p id="gold-action-desc" class="muted-text mt-1">Enter your 30-60 day high and current price to calculate your exact Dip Jar order.</p>
          </div>
          <div id="gold-order-metrics" class="order-metrics hidden">
            <div>
              <span class="metric-label">Order Size (USD)</span>
              <div id="gold-deploy-usd" class="order-val text-emerald">$0.00</div>
            </div>
            <div>
              <span class="metric-label">Order Size (EGP)</span>
              <div id="gold-deploy-egp" class="order-val text-blue">0 EGP</div>
            </div>
            <div>
              <span class="metric-label">Net Gold (After 1.5% Fee)</span>
              <div id="gold-net-usd" class="order-val text-amber">$0.00</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- TAB 3: HISTORY & MONTHLY LOGS                             -->
    <!-- ========================================================= -->
    <section id="tab-logs" class="tab-panel hidden animate-fade">
      <div class="card card-header wrap-gap">
        <div>
          <h3 class="section-title">Net Worth History &amp; Monthly Logs</h3>
          <p class="muted-text">Stored locally in your browser. Export JSON regularly for long-term safekeeping.</p>
        </div>
        <div class="actions-wrap">
          <button type="button" id="logs-save-btn" class="btn btn-emerald">+ Save Current Snapshot</button>
          <button type="button" id="export-json-btn" class="btn btn-secondary">Export JSON</button>
          <label class="btn btn-secondary file-btn">
            Import JSON
            <input type="file" id="import-json-input" accept=".json,application/json" class="hidden" />
          </label>
        </div>
      </div>

      <div class="card">
        <div class="card-header mb-3">
          <h4 class="kpi-label">Total Net Worth Trend (USD)</h4>
          <span id="logs-growth-badge" class="growth-badge"></span>
        </div>
        <div id="logs-chart-container" class="chart-container">
          <p class="tiny-note">Save at least 2 snapshots to see your Net Worth growth curve.</p>
        </div>
      </div>

      <div class="card table-card">
        <div class="table-scroll">
          <table class="logs-table">
            <thead>
              <tr>
                <th>Date</th>
                <th>Net Worth (USD)</th>
                <th>Net Worth (EGP)</th>
                <th>USD / EGP / Gold %</th>
                <th>FX Rate</th>
                <th class="text-right">Action</th>
              </tr>
            </thead>
            <tbody id="logs-table-body"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- TAB 4: RULE CARD                                          -->
    <!-- ========================================================= -->
    <section id="tab-rules" class="tab-panel hidden animate-fade">
      <div class="hero-rule-card">
        <span class="pill pill-emerald">100% Sharia-Compliant Playbook</span>
        <h2 class="hero-rule-title">Personal Finance &amp; Gold Rule Card</h2>
        <p class="hero-rule-sub">Read before moving cash, converting currency, or deploying your Dip Jar.</p>
      </div>

      <div class="grid-2-md">
        <div class="card space-y-sm">
          <h3 class="section-subtitle text-emerald">1. Target Portfolio Allocation</h3>
          <ul class="rule-list">
            <li><strong>65%-75% USD Core Savings:</strong> Primary wealth shield; keep in 100% Sharia-compliant USD options or liquid USD reserve.</li>
            <li><strong>15%-25% EGP Living Buffer:</strong> Strictly capped at <strong>1-3 months of living costs</strong> so idle EGP never bloats as wealth grows.</li>
            <li><strong>10% Gold Hedge (5+ yr horizon):</strong> Safe band 8%-12%. If gold surges to <strong>13%-15%+</strong>, trim excess slice at 0% sell fee back to USD.</li>
          </ul>
        </div>

        <div class="card space-y-sm">
          <h3 class="section-subtitle text-amber">2. Core + Dip Gold Strategy ($4/day)</h3>
          <ul class="rule-list">
            <li><strong>Daily Core ($3/day):</strong> Automated daily buy (~$90/mo) to capture average price effortlessly (1.5% buy fee, 0% sell fee).</li>
            <li><strong>Dip Jar ($1/day, ~$30/mo):</strong> Batch into ~$15-$30+ buys measured from 30-60d high: <strong>3%-4.9%</strong> (25%), <strong>5%-8.9%</strong> (35%), <strong>9%+</strong> (40%). Deploy once per tier; pause buys if Gold exceeds 12% of portfolio.</li>
            <li><strong>60-90 Day Catch-Up:</strong> If gold rallies 60-90 days without a 3% dip, roll 50% of idle Dip Jar into regular Core buys.</li>
          </ul>
        </div>

        <div class="card space-y-sm">
          <h3 class="section-subtitle text-blue">3. USD &lt;-&gt; EGP Currency Rules</h3>
          <ul class="rule-list">
            <li><strong>$107 Minimum Floor:</strong> Never convert less than <strong>$107</strong> per transfer ($0 fee at &gt;=$107 vs. $1 flat fee below $107).</li>
            <li><strong>10-14 Day Flexible Window:</strong> Convert 1-2 months of bills early if USD spikes +1.5%-3%; otherwise convert when EGP drops to 1 week of bills.</li>
            <li><strong>EGP -&gt; USD Netting:</strong> Spend local EGP income on local bills first; convert true monthly surplus immediately in &gt;=$107 batches.</li>
            <li><strong>Monthly nsave Price Alert Rule:</strong> Once a month (on the 1st), check your 30-day USD/EGP spot average (e.g. Google Finance or live FX API), subtract 1% to adjust for nsave, and add +0.35 to +0.65 EGP on top of that baseline to set your monthly rally alert.</li>
          </ul>
        </div>

        <div class="card space-y-sm">
          <h3 class="section-subtitle text-purple">4. Cairo Hours &amp; Thndr Cut-Offs (EET/EEST)</h3>
          <ul class="rule-list">
            <li><strong>USD &lt;-&gt; EGP Exchanges:</strong> Sun-Thu, <strong>10:30 AM - 2:00 PM Cairo time</strong> (tightest Egyptian bank spreads; finish before Thu 2:00 PM).</li>
            <li><strong>Thndr Gold Cut-Offs (Sun-Thu):</strong> Executes at 10:00 AM, 1:00 PM, 3:00 PM (cut-offs 15m prior: <strong>9:45 AM, 12:45 PM, 2:45 PM</strong>).</li>
            <li><strong>Global Gold Dip Check:</strong> Mon-Fri, <strong>3:30 PM - 6:30 PM Cairo time</strong> (London-NY overlap; shifts slightly during DST transition weeks). Note: Fri evening dips execute Sun 10:00 AM.</li>
          </ul>
        </div>
      </div>
    </section>

  </main>

  <!-- Mobile Bottom Navigation Bar -->
  <nav class="mobile-nav" aria-label="Mobile Navigation">
    <button type="button" data-tab="dashboard" class="mobile-nav-btn active">
      <svg class="svg-icon-lg" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6" />
      </svg>
      <span>Dashboard</span>
    </button>

    <button type="button" data-tab="gold" class="mobile-nav-btn">
      <svg class="svg-icon-lg" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
      </svg>
      <span>Gold Dip</span>
    </button>

    <button type="button" data-tab="logs" class="mobile-nav-btn">
      <svg class="svg-icon-lg" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M7 12l3-3 3 3 4-4M8 21l4-4 4 4M3 4h18M4 4h16v12a1 1 0 01-1 1H5a1 1 0 01-1-1V4z" />
      </svg>
      <span>Logs</span>
    </button>

    <button type="button" data-tab="rules" class="mobile-nav-btn">
      <svg class="svg-icon-lg" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
      </svg>
      <span>Rule Card</span>
    </button>
  </nav>

  <script type="module" src="./js/app.js"></script>
</body>
</html>
```

### `wealthpilot/styles.css`
```css
:root {
  --bg-page: #f8fafc;
  --bg-card: #ffffff;
  --bg-subtle: #f1f5f9;
  --bg-header: rgba(255, 255, 255, 0.94);
  --border-color: #e2e8f0;
  --border-input: #cbd5e1;
  --text-main: #0f172a;
  --text-muted: #64748b;
  --text-subtle: #475569;
  --emerald: #059669;
  --emerald-bright: #10b981;
  --blue: #2563eb;
  --blue-bright: #3b82f6;
  --amber: #d97706;
  --amber-bright: #f59e0b;
  --rose: #e11d48;
  --purple: #9333ea;
}

html.dark {
  --bg-page: #020617;
  --bg-card: #0f172a;
  --bg-subtle: #1e293b;
  --bg-header: rgba(15, 23, 42, 0.94);
  --border-color: #1e293b;
  --border-input: #334155;
  --text-main: #f1f5f9;
  --text-muted: #94a3b8;
  --text-subtle: #cbd5e1;
  --emerald: #34d399;
  --blue: #60a5fa;
  --amber: #fbbf24;
  --rose: #fb7185;
  --purple: #c084fc;
}

*, *::before, *::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
  background-color: var(--bg-page);
  color: var(--text-main);
  min-height: 100vh;
  padding-bottom: 5.5rem;
  transition: background-color 0.2s ease, color 0.2s ease;
  -webkit-tap-highlight-color: transparent;
}

h1, h2, h3, h4, p, ul {
  margin: 0;
}

button, input, select {
  font: inherit;
  color: inherit;
}

button {
  cursor: pointer;
}

.hidden {
  display: none !important;
}

.shrink-0 {
  flex-shrink: 0;
}

.mt-1 {
  margin-top: 0.25rem;
}

.mb-3 {
  margin-bottom: 0.75rem;
}

.text-right {
  text-align: right;
}

.text-center {
  text-align: center;
}

.text-emerald { color: var(--emerald); }
.text-blue { color: var(--blue); }
.text-amber { color: var(--amber); }
.text-rose { color: var(--rose); }
.text-purple { color: var(--purple); }

.svg-icon {
  width: 1rem;
  height: 1rem;
  display: inline-block;
  vertical-align: middle;
}

.svg-icon-sm {
  width: 0.85rem;
  height: 0.85rem;
  display: inline-block;
  vertical-align: middle;
}

.svg-icon-lg {
  width: 1.25rem;
  height: 1.25rem;
  display: inline-block;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(4px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fade {
  animation: fadeIn 0.2s ease-out forwards;
}

/* Header */
.app-header {
  position: sticky;
  top: 0;
  z-index: 30;
  background-color: var(--bg-header);
  border-bottom: 1px solid var(--border-color);
  backdrop-filter: blur(8px);
}

.header-inner {
  max-width: 64rem;
  margin: 0 auto;
  padding: 0.75rem 1rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
}

.brand-wrap {
  display: flex;
  align-items: center;
  gap: 0.65rem;
}

.brand-logo {
  width: 2.25rem;
  height: 2.25rem;
  border-radius: 0.75rem;
  background: linear-gradient(135deg, #10b981, #0d9488);
  color: #ffffff;
  font-weight: 800;
  font-size: 1.05rem;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 10px rgba(16, 185, 129, 0.22);
}

.brand-title {
  font-size: 1.05rem;
  font-weight: 700;
  line-height: 1.2;
}

.clock-row {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  flex-wrap: wrap;
}

.clock-text {
  font-size: 0.7rem;
  color: var(--text-muted);
  line-height: 1.2;
}

.dst-btn {
  padding: 0.1rem 0.4rem;
  border-radius: 0.4rem;
  border: 1px solid var(--border-color);
  background-color: var(--bg-subtle);
  color: var(--text-subtle);
  font-size: 0.65rem;
  font-weight: 600;
}

.dst-btn:hover {
  border-color: var(--emerald-bright);
}

.desktop-nav {
  display: none;
  align-items: center;
  gap: 0.25rem;
  background-color: var(--bg-subtle);
  padding: 0.25rem;
  border-radius: 0.75rem;
}

.nav-btn {
  border: 0;
  background: transparent;
  padding: 0.4rem 0.85rem;
  border-radius: 0.55rem;
  font-size: 0.85rem;
  font-weight: 500;
  color: var(--text-subtle);
  transition: all 0.15s ease;
}

.nav-btn:hover {
  color: var(--text-main);
}

.nav-btn.active {
  background-color: var(--bg-card);
  color: var(--emerald);
  font-weight: 600;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.12);
}

.icon-btn {
  padding: 0.6rem;
  border-radius: 0.75rem;
  border: 1px solid var(--border-color);
  background-color: var(--bg-subtle);
  color: var(--text-subtle);
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.icon-btn:hover {
  opacity: 0.9;
}

.sun-icon { display: none; }
.moon-icon { display: block; }
html.dark .sun-icon { display: block; }
html.dark .moon-icon { display: none; }

/* Main & Panels */
.main-container {
  max-width: 64rem;
  margin: 0 auto;
  padding: 1.25rem 1rem 0;
}

.tab-panel {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

/* Cards & Typography */
.card {
  background-color: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: 1rem;
  padding: 1.25rem;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.04);
}

.card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
}

.wrap-gap {
  flex-wrap: wrap;
}

.flex-col-between {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.flex-row-center {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.gap-4 { gap: 1rem; }
.space-y-sm > * + * { margin-top: 0.6rem; }
.space-y-md > * + * { margin-top: 0.9rem; }
.space-y-lg > * + * { margin-top: 1.2rem; }

.section-title {
  font-size: 0.95rem;
  font-weight: 700;
}

.section-subtitle {
  font-size: 0.875rem;
  font-weight: 700;
}

.muted-text {
  font-size: 0.75rem;
  color: var(--text-muted);
  line-height: 1.45;
}

.tiny-note {
  font-size: 0.7rem;
  color: var(--text-muted);
  line-height: 1.4;
}

/* Buttons & Pills */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.4rem;
  border: 0;
  border-radius: 0.75rem;
  padding: 0.55rem 0.95rem;
  font-size: 0.78rem;
  font-weight: 600;
  transition: opacity 0.15s ease, background-color 0.15s ease;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-xs {
  padding: 0.35rem 0.7rem;
  border-radius: 0.5rem;
  font-size: 0.7rem;
}

.btn-full {
  width: 100%;
  padding: 0.65rem 1rem;
}

.btn-emerald {
  background-color: #059669;
  color: #ffffff;
}
.btn-emerald:hover:not(:disabled) { background-color: #10b981; }

.btn-blue {
  background-color: #2563eb;
  color: #ffffff;
}
.btn-blue:hover:not(:disabled) { background-color: #3b82f6; }

.btn-amber {
  background-color: #f59e0b;
  color: #ffffff;
}
.btn-amber:hover:not(:disabled) { background-color: #d97706; }

.btn-rose {
  background-color: #e11d48;
  color: #ffffff;
}
.btn-rose:hover:not(:disabled) { background-color: #f43f5e; }

.btn-secondary {
  background-color: var(--bg-subtle);
  color: var(--text-main);
}
.btn-secondary:hover:not(:disabled) { opacity: 0.85; }

.btn-dark {
  background-color: #0f172a;
  color: #ffffff;
}
html.dark .btn-dark {
  background-color: #1e293b;
}
.btn-dark:hover:not(:disabled) { opacity: 0.9; }

.pill, .badge {
  display: inline-flex;
  align-items: center;
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
  font-size: 0.7rem;
  font-weight: 600;
}

.badge {
  border-radius: 0.5rem;
  padding: 0.25rem 0.65rem;
}

.pill-emerald { background: rgba(16, 185, 129, 0.14); color: var(--emerald); }
.pill-amber { background: rgba(245, 158, 11, 0.16); color: var(--amber); }
.pill-rose { background: rgba(244, 63, 94, 0.16); color: var(--rose); }
.pill-blue, .badge-blue { background: rgba(59, 130, 246, 0.14); color: var(--blue); }
.badge-rose { background: rgba(244, 63, 94, 0.16); color: var(--rose); }
.badge-amber { background: rgba(245, 158, 11, 0.16); color: var(--amber); }
.pill-neutral { background: var(--bg-subtle); color: var(--text-subtle); }

/* Banners & CSV Dropzone */
.banner-amber {
  border-radius: 1rem;
  border: 1px solid rgba(245, 158, 11, 0.4);
  background: rgba(245, 158, 11, 0.1);
  padding: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.banner-left {
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
}

.banner-icon {
  width: 2.35rem;
  height: 2.35rem;
  border-radius: 0.75rem;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.amber-bg { background: rgba(245, 158, 11, 0.2); color: var(--amber); }
.emerald-bg { background: rgba(16, 185, 129, 0.15); color: var(--emerald); }

.banner-title-amber { font-size: 0.875rem; font-weight: 700; color: var(--amber); }
.banner-desc-amber { font-size: 0.75rem; color: var(--text-subtle); margin-top: 0.2rem; }

.csv-dropzone {
  border-radius: 1rem;
  border: 2px dashed rgba(16, 185, 129, 0.42);
  background: rgba(16, 185, 129, 0.05);
  padding: 1.1rem;
  cursor: pointer;
  transition: border-color 0.15s ease, background-color 0.15s ease;
}

.csv-dropzone:hover, .csv-dropzone.drag-active {
  border-color: #10b981;
  background: rgba(16, 185, 129, 0.12);
}

.csv-dropzone-row {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.csv-dropzone-left {
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
}

.csv-actions {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.csv-summary-bar {
  margin-top: 0.75rem;
  padding-top: 0.6rem;
  border-top: 1px solid rgba(16, 185, 129, 0.22);
  font-size: 0.75rem;
  color: var(--emerald);
  display: flex;
  align-items: center;
  justify-content: space-between;
  cursor: default;
}

.link-btn {
  border: 0;
  background: transparent;
  color: inherit;
  text-decoration: underline;
  font-weight: 600;
  margin-left: 0.5rem;
}

/* Mapping Panel */
.mapping-card {
  border-color: rgba(245, 158, 11, 0.45);
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.mapping-title {
  font-size: 0.875rem;
  font-weight: 700;
  color: var(--amber);
}

.close-btn {
  border: 0;
  background: transparent;
  color: var(--text-muted);
  padding: 0.35rem;
  border-radius: 0.5rem;
}
.close-btn:hover { color: var(--text-main); }

.mapping-rows {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
  max-height: 16rem;
  overflow-y: auto;
}

.mapping-row {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  padding: 0.65rem;
  border-radius: 0.75rem;
  background-color: var(--bg-subtle);
  border: 1px solid var(--border-color);
}

.mapping-acc-name {
  font-size: 0.78rem;
  font-weight: 700;
}

.mapping-select {
  padding: 0.4rem 0.65rem;
  border-radius: 0.55rem;
  background-color: var(--bg-card);
  border: 1px solid var(--border-input);
  font-size: 0.75rem;
  font-weight: 600;
}

.mapping-footer {
  display: flex;
  justify-content: flex-end;
}

/* Grids */
.grid-12 {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.25rem;
}

.align-center {
  align-items: center;
}

.grid-2-md, .grid-2-sm, .grid-3-cards, .grid-3-inputs, .grid-4-inputs, .tier-grid, .order-metrics {
  display: grid;
  grid-template-columns: 1fr;
  gap: 0.85rem;
}

.tier-grid {
  grid-template-columns: repeat(2, 1fr);
  gap: 0.65rem;
}

/* KPI & Donut */
.kpi-label {
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--text-muted);
}

.kpi-value-row {
  margin-top: 0.45rem;
  display: flex;
  align-items: baseline;
  gap: 0.65rem;
  flex-wrap: wrap;
}

.kpi-usd {
  font-size: 2rem;
  font-weight: 800;
  letter-spacing: -0.02em;
}

.kpi-egp {
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--text-muted);
}

.donut-wrap {
  margin: 1.25rem 0;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1.25rem;
}

.donut-svg-box {
  position: relative;
  width: 9rem;
  height: 9rem;
  flex-shrink: 0;
}

.donut-svg {
  width: 100%;
  height: 100%;
  transform: rotate(-90deg);
}

.donut-track {
  stroke: var(--bg-subtle);
}

.donut-center {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.donut-center-label {
  font-size: 0.625rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--text-muted);
  font-weight: 600;
}

.donut-center-val {
  font-size: 0.75rem;
  font-weight: 700;
}

.donut-legend {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.65rem;
  font-size: 0.78rem;
}

.legend-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.legend-name {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-weight: 500;
}

.legend-val {
  font-weight: 700;
}

.dot {
  width: 0.65rem;
  height: 0.65rem;
  border-radius: 50%;
  display: inline-block;
}
.dot-emerald { background-color: #10b981; }
.dot-blue { background-color: #3b82f6; }
.dot-amber { background-color: #f59e0b; }

/* Progress Bars */
.bar-group {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}

.bar-labels {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  font-size: 0.75rem;
  gap: 0.5rem;
}

.bar-title { font-weight: 700; }
.bar-target { color: var(--text-muted); margin-left: 0.35rem; }
.bar-numbers { text-align: right; }
.bar-subval { color: var(--text-muted); margin-right: 0.4rem; }
.bar-pct { font-weight: 700; }

.progress-track {
  position: relative;
  height: 0.85rem;
  width: 100%;
  border-radius: 999px;
  background-color: var(--bg-subtle);
  overflow: hidden;
}

.progress-band {
  position: absolute;
  top: 0;
  bottom: 0;
}
.band-emerald { background: rgba(16, 185, 129, 0.2); border-left: 1px solid rgba(16, 185, 129, 0.55); border-right: 1px solid rgba(16, 185, 129, 0.55); }
.band-blue { background: rgba(59, 130, 246, 0.2); border-left: 1px solid rgba(59, 130, 246, 0.55); border-right: 1px solid rgba(59, 130, 246, 0.55); }
.band-amber { background: rgba(245, 158, 11, 0.2); border-left: 1px solid rgba(245, 158, 11, 0.55); border-right: 1px solid rgba(245, 158, 11, 0.55); }

.progress-fill {
  height: 100%;
  border-radius: 999px;
  transition: width 0.3s ease;
}
.fill-emerald { background-color: #10b981; }
.fill-blue { background-color: #3b82f6; }
.fill-amber { background-color: #f59e0b; }

/* Tips */
@keyframes pulseDot {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.4; }
}

.pulse-dot {
  width: 0.6rem;
  height: 0.6rem;
  border-radius: 50%;
  background-color: #10b981;
  animation: pulseDot 1.8s infinite;
}

.tip-card {
  padding: 0.9rem;
  border-radius: 0.75rem;
  border: 1px solid var(--border-color);
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.tip-good { border-color: rgba(16, 185, 129, 0.32); background: rgba(16, 185, 129, 0.06); }
.tip-warn { border-color: rgba(244, 63, 94, 0.32); background: rgba(244, 63, 94, 0.06); }
.tip-amber { border-color: rgba(245, 158, 11, 0.32); background: rgba(245, 158, 11, 0.06); }
.tip-info { border-color: rgba(59, 130, 246, 0.32); background: rgba(59, 130, 246, 0.06); }

.tip-title { font-size: 0.78rem; font-weight: 700; }
.tip-body { font-size: 0.75rem; color: var(--text-subtle); line-height: 1.5; }

/* Inputs */
.field {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.field label {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--text-subtle);
}

.input {
  width: 100%;
  padding: 0.6rem 0.85rem;
  border-radius: 0.75rem;
  background-color: var(--bg-subtle);
  border: 1px solid var(--border-input);
  font-size: 0.875rem;
  font-weight: 600;
}

.input:focus {
  outline: none;
  box-shadow: 0 0 0 2px #10b981;
}
.ring-blue:focus { box-shadow: 0 0 0 2px #3b82f6; }
.ring-amber:focus { box-shadow: 0 0 0 2px #f59e0b; }

/* nsave & FX bar */
.fx-bar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  padding: 0.55rem 0.75rem;
  border-radius: 0.75rem;
  background-color: var(--bg-subtle);
  border: 1px solid var(--border-color);
  font-size: 0.75rem;
}

.fx-status { font-weight: 600; color: var(--text-subtle); }
.fx-btn-group { display: flex; align-items: center; gap: 0.5rem; }

.metric-box {
  padding: 0.9rem;
  border-radius: 0.75rem;
  border: 1px solid var(--border-color);
}
.neutral-box { background-color: var(--bg-subtle); }
.emerald-box { background: rgba(16, 185, 129, 0.06); border-color: rgba(16, 185, 129, 0.3); }
.amber-box { background: rgba(245, 158, 11, 0.06); border-color: rgba(245, 158, 11, 0.3); }

.metric-label {
  font-size: 0.65rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: var(--text-muted);
}

.metric-val {
  font-size: 1.25rem;
  font-weight: 800;
  margin-top: 0.2rem;
}

.metric-note {
  font-size: 0.7rem;
  color: var(--text-muted);
  margin-top: 0.25rem;
}

.actions-end {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 0.5rem;
}

.actions-wrap {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

/* Gold Tab */
.thndr-banner {
  border-radius: 1rem;
  padding: 1.1rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}
.emerald-banner { border: 1px solid rgba(16, 185, 129, 0.35); background: rgba(16, 185, 129, 0.1); }
.amber-banner { border: 1px solid rgba(245, 158, 11, 0.35); background: rgba(245, 158, 11, 0.1); }

.cutoff-pill {
  padding: 0.4rem 0.75rem;
  border-radius: 0.75rem;
  background-color: var(--bg-card);
  font-size: 0.75rem;
  font-weight: 700;
  align-self: flex-start;
}

.pullback-val {
  font-size: 1.85rem;
  font-weight: 800;
  margin-top: 0.25rem;
}

.tier-card {
  padding: 0.65rem;
  border-radius: 0.75rem;
  border: 1px solid var(--border-color);
  background-color: var(--bg-subtle);
  text-align: center;
}

.tier-card.tier-active {
  border: 2px solid #f59e0b;
  background: rgba(245, 158, 11, 0.12);
}

.tier-range { font-size: 0.65rem; font-weight: 700; text-transform: uppercase; color: var(--text-muted); }
.tier-action { font-size: 0.875rem; font-weight: 800; margin-top: 0.15rem; }
.tier-sub { font-size: 0.65rem; color: var(--text-muted); }

.order-metrics {
  padding-top: 0.65rem;
  border-top: 1px solid var(--border-color);
}
.order-val { font-size: 1rem; font-weight: 800; }

/* Logs Tab */
.growth-badge { font-size: 0.75rem; font-weight: 700; }

.chart-container {
  width: 100%;
  height: 12rem;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: var(--bg-subtle);
  border-radius: 0.75rem;
  padding: 0.75rem;
}

.chart-svg { width: 100%; height: 100%; overflow: visible; }
.chart-label { fill: var(--text-subtle); }
.chart-axis { fill: var(--text-muted); }
.chart-point-stroke { stroke: var(--bg-card); }

.table-card {
  padding: 0;
  overflow: hidden;
}

.table-scroll {
  overflow-x: auto;
}

.logs-table {
  width: 100%;
  border-collapse: collapse;
  text-align: left;
  font-size: 0.75rem;
}

.logs-table th {
  padding: 0.75rem 1rem;
  font-size: 0.7rem;
  font-weight: 600;
  text-transform: uppercase;
  color: var(--text-muted);
  background-color: var(--bg-subtle);
  border-bottom: 1px solid var(--border-color);
}

.logs-table td {
  padding: 0.75rem 1rem;
  border-bottom: 1px solid var(--border-color);
}

.logs-table tbody tr:hover {
  background-color: var(--bg-subtle);
}

.del-log-btn {
  border: 0;
  background: transparent;
  color: var(--rose);
  font-weight: 600;
}
.del-log-btn:hover { text-decoration: underline; }

/* Rule Card Tab */
.hero-rule-card {
  border-radius: 1rem;
  background: linear-gradient(135deg, #0f172a, #1e293b);
  color: #ffffff;
  padding: 1.4rem;
  border: 1px solid #334155;
}

.hero-rule-title { font-size: 1.2rem; font-weight: 800; margin-top: 0.5rem; }
.hero-rule-sub { font-size: 0.78rem; color: #cbd5e1; margin-top: 0.25rem; }

.rule-list {
  padding-left: 1.15rem;
  font-size: 0.78rem;
  color: var(--text-subtle);
  line-height: 1.55;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

/* Toasts */
.toast-container {
  position: fixed;
  top: 4.25rem;
  left: 50%;
  transform: translateX(-50%);
  z-index: 50;
  width: 92%;
  max-width: 28rem;
  pointer-events: none;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.toast {
  pointer-events: auto;
  padding: 0.75rem 1rem;
  border-radius: 0.75rem;
  border: 1px solid;
  font-size: 0.75rem;
  font-weight: 600;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  color: #ffffff;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.25);
}

.toast-success { background-color: #059669; border-color: #10b981; }
.toast-warn { background-color: #d97706; border-color: #f59e0b; }
.toast-error { background-color: #e11d48; border-color: #f43f5e; }

.toast-close {
  border: 0;
  background: transparent;
  color: #ffffff;
  padding: 0.1rem;
  display: inline-flex;
}

/* Mobile Bottom Nav */
.mobile-nav {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 30;
  background-color: var(--bg-header);
  border-top: 1px solid var(--border-color);
  padding: 0.35rem 0.5rem;
  display: flex;
  align-items: center;
  justify-content: space-around;
}

.mobile-nav-btn {
  border: 0;
  background: transparent;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.15rem;
  padding: 0.25rem 0.75rem;
  border-radius: 0.75rem;
  color: var(--text-muted);
  font-size: 0.65rem;
  font-weight: 500;
}

.mobile-nav-btn.active {
  color: var(--emerald);
  font-weight: 600;
}

/* Responsive Breakpoints */
@media (min-width: 640px) {
  .banner-amber, .csv-dropzone-row, .thndr-banner, .mapping-row {
    flex-direction: row;
    align-items: center;
    justify-content: space-between;
  }
  .cutoff-pill { align-self: center; }
  .grid-2-sm { grid-template-columns: repeat(2, 1fr); }
  .grid-3-cards, .order-metrics { grid-template-columns: repeat(3, 1fr); }
  .grid-3-inputs, .grid-4-inputs { grid-template-columns: repeat(2, 1fr); }
  .tier-grid { grid-template-columns: repeat(4, 1fr); }
}

@media (min-width: 768px) {
  body { padding-bottom: 2.5rem; }
  .desktop-nav { display: flex; }
  .mobile-nav { display: none; }
  .grid-2-md { grid-template-columns: repeat(2, 1fr); }
  .grid-12 { grid-template-columns: repeat(12, 1fr); }
  .col-span-3 { grid-column: span 3; }
  .col-span-9 { grid-column: span 9; }
}

@media (min-width: 1024px) {
  .col-span-5 { grid-column: span 5; }
  .col-span-7 { grid-column: span 7; }
  .grid-3-inputs { grid-template-columns: repeat(3, 1fr); }
  .grid-4-inputs { grid-template-columns: repeat(4, 1fr); }
}
```

### `wealthpilot/js/config.js`
```js
export const STORAGE_KEY = 'wealthpilot_v1';

export const LEGACY_KEYS = {
  STATE: 'wealthpilot_state_v1',
  MAPPING: 'wealthpilot_csv_mapping_v1',
  CSV_TOTALS: 'wealthpilot_csv_totals_v1',
  LOGS: 'wealthpilot_logs_v1',
  FX_CACHE: 'wealthpilot_fx_cache_v1',
  THEME: 'wealthpilot_theme_v1'
};

export const DEFAULT_STATE = {
  usdCore: 2100,
  egpBuffer: 32400,
  dipJar: 60,
  goldEgp: 16200,
  fxRate: 54.00,
  monthlyEgp: 25000,
  goldHigh: 4250,
  goldCurr: 4080,
  daysSinceDip: 22,
  lastCsvSummary: '',
  google30dAvg: 53.95,
  nsaveSpreadPct: 1.0,
  nsaveLastUpdatedMonth: '',
  nsaveBaseline: 53.41,
  nsaveGoodRally: 53.76,
  nsaveStrongSpike: 54.06,
  cairoDstOverride: 'auto' // 'auto' | 'eest' | 'eet'
};

export const DEFAULT_FX_CACHE = {
  cacheDateUtc: '',
  spotRate: null,
  avg30d: null,
  daysCount: 0,
  updatedAt: ''
};

export const VALID_BUCKETS = new Set(['usdCore', 'egpBuffer', 'dipJar', 'goldEgp', 'ignore']);
export const VALID_DST_MODES = new Set(['auto', 'eest', 'eet']);

export const GOLD_BUY_FEE = 0.015;
export const NSAVE_GOOD_RALLY_OFFSET = 0.35;
export const NSAVE_STRONG_SPIKE_OFFSET = 0.65;
```

### `wealthpilot/js/storage.js`
```js
import {
  STORAGE_KEY,
  LEGACY_KEYS,
  DEFAULT_STATE,
  DEFAULT_FX_CACHE,
  VALID_BUCKETS,
  VALID_DST_MODES
} from './config.js';

export function isPlainObject(val) {
  return val !== null && typeof val === 'object' && !Array.isArray(val);
}

function parseJsonSafe(raw) {
  if (!raw) return null;
  try {
    return JSON.parse(raw);
  } catch (e) {
    return null;
  }
}

function createEmptyStore() {
  return {
    theme: 'dark',
    state: { ...DEFAULT_STATE },
    mapping: {},
    csvTotals: {},
    logs: [],
    fxCache: { ...DEFAULT_FX_CACHE }
  };
}

function migrateLegacyKeys() {
  const legacyState = parseJsonSafe(localStorage.getItem(LEGACY_KEYS.STATE));
  const legacyMap = parseJsonSafe(localStorage.getItem(LEGACY_KEYS.MAPPING));
  const legacyTotals = parseJsonSafe(localStorage.getItem(LEGACY_KEYS.CSV_TOTALS));
  const legacyLogs = parseJsonSafe(localStorage.getItem(LEGACY_KEYS.LOGS));
  const legacyFx = parseJsonSafe(localStorage.getItem(LEGACY_KEYS.FX_CACHE));
  const legacyTheme = localStorage.getItem(LEGACY_KEYS.THEME);

  const hasAnyLegacy = Boolean(
    legacyState || legacyMap || legacyTotals || legacyLogs || legacyFx || legacyTheme
  );
  if (!hasAnyLegacy) return null;

  const migrated = createEmptyStore();
  if (legacyTheme === 'light' || legacyTheme === 'dark') migrated.theme = legacyTheme;
  if (isPlainObject(legacyState)) migrated.state = { ...DEFAULT_STATE, ...legacyState };
  if (isPlainObject(legacyMap)) migrated.mapping = legacyMap;
  if (isPlainObject(legacyTotals)) migrated.csvTotals = legacyTotals;
  if (Array.isArray(legacyLogs)) migrated.logs = legacyLogs;
  if (isPlainObject(legacyFx)) migrated.fxCache = { ...DEFAULT_FX_CACHE, ...legacyFx };

  Object.values(LEGACY_KEYS).forEach((k) => localStorage.removeItem(k));
  return migrated;
}

export function loadStore() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) {
      const migrated = migrateLegacyKeys();
      if (migrated) {
        saveStore(migrated);
        return migrated;
      }
      return createEmptyStore();
    }

    const parsed = JSON.parse(raw);
    if (!isPlainObject(parsed)) return createEmptyStore();

    return {
      theme: parsed.theme === 'light' ? 'light' : 'dark',
      state: isPlainObject(parsed.state) ? { ...DEFAULT_STATE, ...parsed.state } : { ...DEFAULT_STATE },
      mapping: isPlainObject(parsed.mapping) ? { ...parsed.mapping } : {},
      csvTotals: isPlainObject(parsed.csvTotals) ? { ...parsed.csvTotals } : {},
      logs: Array.isArray(parsed.logs) ? [...parsed.logs] : [],
      fxCache: isPlainObject(parsed.fxCache) ? { ...DEFAULT_FX_CACHE, ...parsed.fxCache } : { ...DEFAULT_FX_CACHE }
    };
  } catch (e) {
    return createEmptyStore();
  }
}

export function saveStore(store) {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(store));
  } catch (e) {
    console.warn('Unable to save store to localStorage', e);
  }
}

export function sanitizeBackupData(parsed, currentStore) {
  if (!isPlainObject(parsed)) {
    throw new Error('Backup root must be a JSON object');
  }

  const nextStore = {
    theme: parsed.theme === 'light' || parsed.theme === 'dark' ? parsed.theme : currentStore.theme,
    state: { ...currentStore.state },
    mapping: { ...currentStore.mapping },
    csvTotals: {},
    logs: [...currentStore.logs],
    fxCache: { ...currentStore.fxCache }
  };

  if (isPlainObject(parsed.state)) {
    const nextState = { ...DEFAULT_STATE };
    const numericKeys = [
      'usdCore', 'egpBuffer', 'dipJar', 'goldEgp', 'fxRate', 'monthlyEgp',
      'goldHigh', 'goldCurr', 'daysSinceDip', 'google30dAvg', 'nsaveSpreadPct',
      'nsaveBaseline', 'nsaveGoodRally', 'nsaveStrongSpike'
    ];
    numericKeys.forEach((k) => {
      if (parsed.state[k] !== undefined) {
        const num = Number(parsed.state[k]);
        if (Number.isFinite(num) && num >= 0) nextState[k] = num;
      }
    });
    if (typeof parsed.state.lastCsvSummary === 'string') {
      nextState.lastCsvSummary = parsed.state.lastCsvSummary;
    }
    if (typeof parsed.state.nsaveLastUpdatedMonth === 'string') {
      nextState.nsaveLastUpdatedMonth = parsed.state.nsaveLastUpdatedMonth;
    }
    if (VALID_DST_MODES.has(parsed.state.cairoDstOverride)) {
      nextState.cairoDstOverride = parsed.state.cairoDstOverride;
    }
    nextStore.state = nextState;
  }

  if (isPlainObject(parsed.mapping)) {
    const nextMap = {};
    Object.entries(parsed.mapping).forEach(([acc, bucket]) => {
      if (typeof acc === 'string' && VALID_BUCKETS.has(bucket)) {
        nextMap[acc] = bucket;
      }
    });
    nextStore.mapping = nextMap;
  }

  if (Array.isArray(parsed.logs)) {
    nextStore.logs = parsed.logs
      .filter((item) => isPlainObject(item) && typeof item.date === 'string' && Number.isFinite(Number(item.totalUsd)))
      .map((item, idx) => ({
        id: Number(item.id) || (Date.now() + idx),
        date: item.date.slice(0, 10),
        totalUsd: Number(item.totalUsd) || 0,
        totalEgp: Number(item.totalEgp) || 0,
        usdPct: Number(item.usdPct) || 0,
        egpPct: Number(item.egpPct) || 0,
        goldPct: Number(item.goldPct) || 0,
        fxRate: Number(item.fxRate) || 0
      }));
  }

  return nextStore;
}
```

### `wealthpilot/js/cairo-time.js`
```js
const WEEKDAYS = ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'];

function pad2(num) {
  return String(num).padStart(2, '0');
}

function formatDisplayClock(weekday, hour24, minute) {
  const period = hour24 >= 12 ? 'PM' : 'AM';
  const hour12 = hour24 % 12 === 0 ? 12 : hour24 % 12;
  return `${weekday}, ${pad2(hour12)}:${pad2(minute)} ${period}`;
}

export function getCairoDateParts(dstMode = 'auto', date = new Date()) {
  if (dstMode === 'eest' || dstMode === 'eet') {
    const offsetHours = dstMode === 'eest' ? 3 : 2;
    const shifted = new Date(date.getTime() + offsetHours * 3600000);
    const year = String(shifted.getUTCFullYear());
    const month = pad2(shifted.getUTCMonth() + 1);
    const day = pad2(shifted.getUTCDate());
    const hour = shifted.getUTCHours();
    const minute = shifted.getUTCMinutes();
    const weekdayStr = WEEKDAYS[shifted.getUTCDay()];
    const tzAbbr = offsetHours === 3 ? 'EEST' : 'EET';

    return {
      year,
      month,
      day,
      yyyymm: `${year}-${month}`,
      yyyymmdd: `${year}-${month}-${day}`,
      hour,
      minute,
      weekdayStr,
      tzAbbr,
      displayTime: formatDisplayClock(weekdayStr, hour, minute)
    };
  }

  const parts = new Intl.DateTimeFormat('en-CA', {
    timeZone: 'Africa/Cairo',
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit',
    hourCycle: 'h23'
  }).formatToParts(date);

  const map = {};
  parts.forEach((p) => { map[p.type] = p.value; });

  const yearNum = parseInt(map.year, 10);
  const monthNum = parseInt(map.month, 10);
  const dayNum = parseInt(map.day, 10);
  const hour = parseInt(map.hour, 10) % 24;
  const minute = parseInt(map.minute, 10);

  const cairoAsUtc = Date.UTC(yearNum, monthNum - 1, dayNum, hour, minute);
  const realUtc = Date.UTC(
    date.getUTCFullYear(),
    date.getUTCMonth(),
    date.getUTCDate(),
    date.getUTCHours(),
    date.getUTCMinutes()
  );
  const offsetHours = Math.round((cairoAsUtc - realUtc) / 3600000);
  const tzAbbr = offsetHours === 3 ? 'EEST' : 'EET';

  const weekdayStr = new Intl.DateTimeFormat('en-US', {
    timeZone: 'Africa/Cairo',
    weekday: 'short'
  }).format(date);

  return {
    year: map.year,
    month: map.month,
    day: map.day,
    yyyymm: `${map.year}-${map.month}`,
    yyyymmdd: `${map.year}-${map.month}-${map.day}`,
    hour,
    minute,
    weekdayStr,
    tzAbbr,
    displayTime: formatDisplayClock(weekdayStr, hour, minute)
  };
}

export function getCairoTimeInfo(dstMode = 'auto', date = new Date()) {
  const parts = getCairoDateParts(dstMode, date);
  const tz = parts.tzAbbr;
  const totalMins = parts.hour * 60 + parts.minute;

  const isEgWorkday = ['Sun', 'Mon', 'Tue', 'Wed', 'Thu'].includes(parts.weekdayStr);
  const isGlobalWorkday = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri'].includes(parts.weekdayStr);

  // Egyptian bank FX hours: Sun-Thu 10:30 AM (630m) - 2:00 PM (840m)
  const isEgBankOpen = isEgWorkday && totalMins >= 630 && totalMins <= 840;
  // London-NY gold overlap: Mon-Fri 3:30 PM (930m) - 6:30 PM (1110m)
  const isGoldPeakOverlap = isGlobalWorkday && totalMins >= 930 && totalMins <= 1110;

  let thndrStatus = 'weekend';
  let nextCutoffLabel = `Sunday 9:45 AM ${tz}`;
  let thndrMessage = 'Egyptian market weekend. Orders placed now queue for Sunday 10:00 AM execution.';

  if (isEgWorkday) {
    if (totalMins < 585) {
      thndrStatus = 'open';
      nextCutoffLabel = `Today 9:45 AM ${tz}`;
      thndrMessage = `Before 1st cut-off (9:45 AM ${tz}). Order executes today at 10:00 AM.`;
    } else if (totalMins < 765) {
      thndrStatus = 'open';
      nextCutoffLabel = `Today 12:45 PM ${tz}`;
      thndrMessage = `Before 2nd cut-off (12:45 PM ${tz}). Order executes today at 1:00 PM.`;
    } else if (totalMins < 885) {
      thndrStatus = 'open';
      nextCutoffLabel = `Today 2:45 PM ${tz}`;
      thndrMessage = `Before final cut-off (2:45 PM ${tz}). Order executes today at 3:00 PM.`;
    } else if (parts.weekdayStr === 'Thu') {
      thndrStatus = 'weekend';
      nextCutoffLabel = `Sunday 9:45 AM ${tz}`;
      thndrMessage = `Past Thursday 2:45 PM ${tz} cut-off. Orders wait until Sunday 10:00 AM execution.`;
    } else {
      thndrStatus = 'open';
      nextCutoffLabel = `Tomorrow 9:45 AM ${tz}`;
      thndrMessage = `After today's 2:45 PM ${tz} cut-off. Order queues for tomorrow's 10:00 AM execution.`;
    }
  }

  return {
    ...parts,
    totalMins,
    isEgWorkday,
    isGlobalWorkday,
    isEgBankOpen,
    isGoldPeakOverlap,
    thndrStatus,
    nextCutoffLabel,
    thndrMessage
  };
}

export function getNextDstMode(currentMode) {
  if (currentMode === 'auto') return 'eest';
  if (currentMode === 'eest') return 'eet';
  return 'auto';
}
```

### `wealthpilot/js/csv.js`
```js
export function parseCSVText(text) {
  const cleanText = text.replace(/^\uFEFF/, '');
  const rows = [];
  let currentRow = [];
  let currentVal = '';
  let insideQuotes = false;

  for (let i = 0; i < cleanText.length; i++) {
    const char = cleanText[i];
    const nextChar = cleanText[i + 1];

    if (char === '"') {
      if (insideQuotes && nextChar === '"') {
        currentVal += '"';
        i++;
      } else {
        insideQuotes = !insideQuotes;
      }
    } else if (char === ',' && !insideQuotes) {
      currentRow.push(currentVal.trim());
      currentVal = '';
    } else if ((char === '\n' || char === '\r') && !insideQuotes) {
      if (char === '\r' && nextChar === '\n') i++;
      currentRow.push(currentVal.trim());
      if (currentRow.some((cell) => cell !== '')) rows.push(currentRow);
      currentRow = [];
      currentVal = '';
    } else {
      currentVal += char;
    }
  }

  if (currentVal !== '' || currentRow.length > 0) {
    currentRow.push(currentVal.trim());
    if (currentRow.some((cell) => cell !== '')) rows.push(currentRow);
  }
  return rows;
}

export function autoGuessBucket(accountName) {
  const lower = accountName.toLowerCase();
  if (lower.includes('dip')) return 'dipJar';
  if (lower.includes('gold') || lower.includes('thndr') || lower.includes('bullion')) return 'goldEgp';
  if (lower.includes('usd') || lower.includes('dollar') || lower.includes('core') || lower.includes('saving')) return 'usdCore';
  if (lower.includes('egp') || lower.includes('living') || lower.includes('buffer') || lower.includes('cash')) return 'egpBuffer';
  return null;
}

export function analyzeCashewCSV(csvContent, fileName, existingMapping) {
  const rows = parseCSVText(csvContent);
  if (rows.length < 2) {
    return { error: 'CSV file appears empty or invalid.' };
  }

  const headers = rows[0].map((h) => h.toLowerCase().trim());

  let accountIdx = headers.findIndex((h) => h === 'account' || h === 'wallet');
  if (accountIdx === -1) {
    accountIdx = headers.findIndex((h) => h.includes('account') || h.includes('wallet'));
  }

  let amountIdx = headers.findIndex((h) => h === 'amount' || h === 'value');
  if (amountIdx === -1) {
    amountIdx = headers.findIndex((h) => h.includes('amount') || h.includes('value'));
  }

  const currencyIdx = headers.findIndex((h) => h === 'currency' || h.includes('currency'));

  if (accountIdx === -1 || amountIdx === -1) {
    return { error: 'Could not find "Account" and "Amount" columns in CSV.' };
  }

  const totalsByAccount = {};
  const currenciesByAccount = {};

  for (let i = 1; i < rows.length; i++) {
    const row = rows[i];
    const accName = row[accountIdx];
    if (!accName) continue;

    const rawAmt = (row[amountIdx] || '0').replace(/[^0-9.-]/g, '');
    const amt = parseFloat(rawAmt);
    if (!Number.isNaN(amt)) {
      totalsByAccount[accName] = (totalsByAccount[accName] || 0) + amt;
    }

    if (currencyIdx !== -1 && row[currencyIdx]) {
      if (!currenciesByAccount[accName]) currenciesByAccount[accName] = new Set();
      currenciesByAccount[accName].add(row[currencyIdx].trim().toUpperCase());
    }
  }

  const accountNames = Object.keys(totalsByAccount);
  if (accountNames.length === 0) {
    return { error: 'No valid account transactions found in CSV.' };
  }

  const nextMapping = { ...existingMapping };
  let needsManualMapping = false;

  accountNames.forEach((acc) => {
    if (!nextMapping[acc]) {
      const guessed = autoGuessBucket(acc);
      if (guessed) {
        nextMapping[acc] = guessed;
      } else {
        nextMapping[acc] = 'ignore';
        needsManualMapping = true;
      }
    }
  });

  const hasMixedCurrencies = Object.values(currenciesByAccount).some((set) => set.size > 1);
  const summaryStr = `Loaded ${rows.length - 1} rows across ${accountNames.length} Cashew accounts (${fileName})` +
    (hasMixedCurrencies ? ' — Warning: mixed currencies detected within an account.' : '');

  return {
    totalsByAccount,
    nextMapping,
    needsManualMapping,
    hasMixedCurrencies,
    summaryStr
  };
}

export function computeMappedBuckets(csvTotals, mapping) {
  const sums = { usdCore: 0, egpBuffer: 0, dipJar: 0, goldEgp: 0 };
  Object.entries(csvTotals).forEach(([acc, val]) => {
    const bucket = mapping[acc];
    if (bucket && Object.prototype.hasOwnProperty.call(sums, bucket)) {
      sums[bucket] += val;
    }
  });

  return {
    usdCore: Math.max(0, Number(sums.usdCore.toFixed(2))),
    egpBuffer: Math.max(0, Number(sums.egpBuffer.toFixed(2))),
    dipJar: Math.max(0, Number(sums.dipJar.toFixed(2))),
    goldEgp: Math.max(0, Number(sums.goldEgp.toFixed(2)))
  };
}
```

### `wealthpilot/js/portfolio.js`
```js
import {
  GOLD_BUY_FEE,
  NSAVE_GOOD_RALLY_OFFSET,
  NSAVE_STRONG_SPIKE_OFFSET
} from './config.js';

export function formatUSD(val) {
  return '$' + Number(val || 0).toLocaleString('en-US', {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
  });
}

export function getPortfolioMetrics(state) {
  const fx = Math.max(0.01, Number(state.fxRate) || 54.0);
  const usdCore = Math.max(0, Number(state.usdCore) || 0);
  const dipJar = Math.max(0, Number(state.dipJar) || 0);
  const egpBuffer = Math.max(0, Number(state.egpBuffer) || 0);
  const goldEgp = Math.max(0, Number(state.goldEgp) || 0);
  const monthlyEgp = Math.max(1, Number(state.monthlyEgp) || 25000);

  const usdTotalBucket = usdCore + dipJar;
  const egpInUsd = egpBuffer / fx;
  const goldInUsd = goldEgp / fx;

  const totalPortfolioUsd = usdTotalBucket + egpInUsd + goldInUsd;
  const totalPortfolioEgp = totalPortfolioUsd * fx;

  const usdPct = totalPortfolioUsd > 0 ? (usdTotalBucket / totalPortfolioUsd) * 100 : 0;
  const egpPct = totalPortfolioUsd > 0 ? (egpInUsd / totalPortfolioUsd) * 100 : 0;
  const goldPct = totalPortfolioUsd > 0 ? (goldInUsd / totalPortfolioUsd) * 100 : 0;
  const egpMonthsCovered = egpBuffer / monthlyEgp;

  return {
    fx,
    usdCore,
    dipJar,
    egpBuffer,
    goldEgp,
    monthlyEgp,
    usdTotalBucket,
    egpInUsd,
    goldInUsd,
    totalPortfolioUsd,
    totalPortfolioEgp,
    usdPct,
    egpPct,
    goldPct,
    egpMonthsCovered
  };
}

export function computeNsaveTargets(google30dAvg, nsaveSpreadPct) {
  const avg = Math.max(0, Number(google30dAvg) || 0);
  const spreadPct = Math.max(0, Number(nsaveSpreadPct) || 0);
  const baseline = avg * (1 - spreadPct / 100);
  const goodRally = baseline + NSAVE_GOOD_RALLY_OFFSET;
  const strongSpike = baseline + NSAVE_STRONG_SPIKE_OFFSET;

  return {
    nsaveBaseline: Number(baseline.toFixed(2)),
    nsaveGoodRally: Number(goodRally.toFixed(2)),
    nsaveStrongSpike: Number(strongSpike.toFixed(2))
  };
}

export function buildSmartTips(metrics, state, fxCache, cairo) {
  const tips = [];

  // 1. EGP Buffer Check
  if (metrics.egpMonthsCovered < 1.0) {
    const deficitEgp = Math.max(0, metrics.monthlyEgp - metrics.egpBuffer);
    const deficitUsd = deficitEgp / metrics.fx;
    const recommendedUsd = Math.max(107, Math.ceil(deficitUsd));
    const feeNote = deficitUsd < 107
      ? `Exact shortfall is ${formatUSD(deficitUsd)}, so batch up to <strong>$107.00</strong> for a <strong>$0 transfer fee</strong> (avoiding the $1 fee).`
      : `Transfer <strong>${formatUSD(recommendedUsd)}</strong> (&gt;=$107 = <strong>$0 fee</strong>) to restore your 1-month EGP floor.`;
    const timingNote = cairo.isEgBankOpen
      ? `<span class="text-emerald"><strong>Egyptian banks are open right now</strong></span> — good window for tight spreads.`
      : `Wait for <strong>Sun-Thu 10:30 AM - 2:00 PM ${cairo.tzAbbr}</strong> for tightest bank FX spreads.`;

    tips.push({
      tone: 'warn',
      title: `Top Up EGP Buffer (${metrics.egpMonthsCovered.toFixed(2)} mos left)`,
      body: `${feeNote} ${timingNote}`
    });
  } else if (metrics.egpMonthsCovered > 3.0) {
    const excessEgp = metrics.egpBuffer - (metrics.monthlyEgp * 3);
    const excessUsd = excessEgp / metrics.fx;
    tips.push({
      tone: 'amber',
      title: `EGP Buffer Exceeds 3-Month Cap (${metrics.egpMonthsCovered.toFixed(1)} mos)`,
      body: `You hold <strong>${Math.round(excessEgp).toLocaleString()} EGP</strong> (~${formatUSD(excessUsd)}) above your 3-month ceiling. Pause USD-&gt;EGP transfers or convert surplus EGP back to USD in &gt;=$107 batches.`
    });
  } else {
    tips.push({
      tone: 'good',
      title: `EGP Living Buffer Healthy (${metrics.egpMonthsCovered.toFixed(2)} mos)`,
      body: `Right inside your 1-3 month ceiling (${Math.round(metrics.egpBuffer).toLocaleString()} EGP). Only convert &gt;=$107 USD if USD spikes +1.5%-3% within 10-14 days of bills.`
    });
  }

  // 2. Gold Allocation Check
  if (metrics.goldPct >= 13.0 && metrics.totalPortfolioUsd > 0) {
    const targetGoldUsd = metrics.totalPortfolioUsd * 0.10;
    const currentGoldUsd = metrics.goldEgp / metrics.fx;
    const trimUsd = Math.max(0, currentGoldUsd - targetGoldUsd);
    const trimEgp = trimUsd * metrics.fx;
    tips.push({
      tone: 'amber',
      title: `Gold Trim Triggered (${metrics.goldPct.toFixed(1)}% vs 10% Cap)`,
      body: `Sell <strong>${Math.round(trimEgp).toLocaleString()} EGP</strong> (~${formatUSD(trimUsd)}) at <strong>0% sell fee</strong> to lock gains back into USD/Dip Jar. Next Thndr cut-off: <strong>${cairo.nextCutoffLabel}</strong>.`
    });
  } else if (metrics.goldPct > 12.0 && metrics.totalPortfolioUsd > 0) {
    tips.push({
      tone: 'amber',
      title: `Gold Above 12% Safe Band (${metrics.goldPct.toFixed(1)}%)`,
      body: `Approaching the 13% trim trigger. Pause Dip Jar deployments until Gold cools back inside 8%-12% or hits &gt;=13% for a trim.`
    });
  } else if (metrics.goldPct < 8.0 && metrics.totalPortfolioUsd > 0) {
    const targetGoldUsd = metrics.totalPortfolioUsd * 0.10;
    const currentGoldUsd = metrics.goldEgp / metrics.fx;
    const roomUsd = Math.max(0, targetGoldUsd - currentGoldUsd);
    tips.push({
      tone: 'info',
      title: `Gold Underweight (${metrics.goldPct.toFixed(1)}% of 10% Target)`,
      body: `You have <strong>${formatUSD(roomUsd)}</strong> (${Math.round(roomUsd * metrics.fx).toLocaleString()} EGP) of room under your 10% cap. Keep your $3/day Core buy running smoothly.`
    });
  } else if (metrics.totalPortfolioUsd > 0) {
    tips.push({
      tone: 'good',
      title: `Gold Allocation On Target (${metrics.goldPct.toFixed(1)}%)`,
      body: `Comfortably inside your 8%-12% safe band. Let your $3/day Core buy run and hold your $${metrics.dipJar.toFixed(0)} Dip Jar for a 3%+ pullback.`
    });
  }

  // 3. USD Core Floor
  if (metrics.usdPct < 65.0 && metrics.totalPortfolioUsd > 0) {
    tips.push({
      tone: 'warn',
      title: `USD Core Below 65% Floor (${metrics.usdPct.toFixed(1)}%)`,
      body: `Direct incoming USD income straight to Core Savings and pause non-essential EGP transfers until USD share returns to 65%-75%.`
    });
  }

  // 4. 60-Day Dip Catch-Up
  if (Number(state.daysSinceDip) >= 60 && metrics.dipJar >= 15 && metrics.goldPct < 12.0) {
    const halfJar = metrics.dipJar * 0.5;
    tips.push({
      tone: 'info',
      title: `60-Day Dip Catch-Up Rule Active (${state.daysSinceDip} days)`,
      body: `No 3%+ dip in ${state.daysSinceDip} days. Roll 50% of your Dip Jar (<strong>${formatUSD(halfJar)}</strong> / ${Math.round(halfJar * metrics.fx).toLocaleString()} EGP) into regular Core gold buys.`
    });
  }

  // 5. nsave Rally Alert
  const hasLiveSpot = typeof fxCache.spotRate === 'number' && fxCache.spotRate > 0;
  const spotForAlert = hasLiveSpot ? fxCache.spotRate : metrics.fx;
  const rateSourceLabel = hasLiveSpot ? 'Live API spot' : 'Entered FX rate';

  if (state.nsaveStrongSpike > 0 && spotForAlert >= state.nsaveStrongSpike) {
    tips.push({
      tone: 'amber',
      title: `nsave Strong Spike Alert Hit (${spotForAlert.toFixed(2)} &gt;= ${state.nsaveStrongSpike.toFixed(2)} EGP)`,
      body: `${rateSourceLabel} reached your +0.65 spike target. Consider converting 1-2 months of upcoming EGP bills early (&gt;=$107 = $0 fee), capped at your 3-month EGP buffer.`
    });
  } else if (state.nsaveGoodRally > 0 && spotForAlert >= state.nsaveGoodRally) {
    tips.push({
      tone: 'good',
      title: `nsave Good Rally Alert Hit (${spotForAlert.toFixed(2)} &gt;= ${state.nsaveGoodRally.toFixed(2)} EGP)`,
      body: `${rateSourceLabel} reached your +0.35 rally target. Good window to convert next month's EGP bills early (&gt;=$107 = $0 fee) if within your 3-month buffer cap.`
    });
  }

  return tips;
}

export function evaluateGoldDip(state, metrics) {
  const high = Number(state.goldHigh) || 0;
  const curr = Number(state.goldCurr) || 0;
  const jarUsd = Math.max(0, Number(state.dipJar) || 0);
  const fx = metrics.fx;
  const daysSince = Math.max(0, Number(state.daysSinceDip) || 0);

  if (high <= 0 || curr <= 0) {
    return {
      status: 'awaiting',
      dipDisplay: '0.00%',
      badgeText: 'Awaiting Prices',
      badgeTone: 'neutral',
      activeTierIdx: null,
      title: 'Hold Dip Jar',
      desc: 'Enter your 30-60 day high and current price to calculate your Dip Jar order.',
      order: null
    };
  }

  if (curr > high) {
    const abovePct = ((curr - high) / high) * 100;
    return {
      status: 'new_high',
      dipDisplay: `+${abovePct.toFixed(2)}%`,
      badgeText: 'New High — Update 30-60d High',
      badgeTone: 'blue',
      activeTierIdx: 0,
      title: 'Current Price Exceeds Saved 30-60 Day High',
      desc: `Current price (${curr} EGP/g) is ${abovePct.toFixed(2)}% above your entered high (${high} EGP/g). Update the 30-60 Day High field to ${curr} EGP/g and hold your Dip Jar.`,
      order: null
    };
  }

  const dropPct = Math.max(0, ((high - curr) / high) * 100);
  let deployFraction = 0;
  let activeTierIdx = 0;
  let tierLabel = 'Hold Jar (< 3% Drop)';

  if (dropPct >= 9.0) {
    deployFraction = 0.40;
    activeTierIdx = 3;
    tierLabel = 'Tier 3: 9%+ Deep Dip (40%)';
  } else if (dropPct >= 5.0) {
    deployFraction = 0.35;
    activeTierIdx = 2;
    tierLabel = 'Tier 2: 5%-8.9% Dip (35%)';
  } else if (dropPct >= 3.0) {
    deployFraction = 0.25;
    activeTierIdx = 1;
    tierLabel = 'Tier 1: 3%-4.9% Dip (25%)';
  }

  if (metrics.totalPortfolioUsd > 0 && metrics.goldPct >= 12.0) {
    const isTrim = metrics.goldPct >= 13.0;
    return {
      status: 'capped',
      dipDisplay: `-${dropPct.toFixed(2)}%`,
      badgeText: `Gold Cap Reached (${metrics.goldPct.toFixed(1)}%)`,
      badgeTone: 'rose',
      activeTierIdx,
      title: isTrim
        ? `Pause Dip Jar — Gold Trim Zone (${metrics.goldPct.toFixed(1)}% vs 10% Target)`
        : `Pause Dip Jar — Gold Above 12% Band (${metrics.goldPct.toFixed(1)}%)`,
      desc: isTrim
        ? `Your Gold allocation is ${metrics.goldPct.toFixed(1)}% (above the 13% trim trigger). Do not buy this dip — check Dashboard tips for your trim amount.`
        : `Your Gold allocation is ${metrics.goldPct.toFixed(1)}% (above the 8%-12% safe band). Hold your Dip Jar in USD until Gold drops back inside 8%-12%.`,
      order: null
    };
  }

  if (deployFraction > 0) {
    const deployUsd = jarUsd * deployFraction;
    const deployEgp = deployUsd * fx;
    const netGoldUsd = deployUsd * (1 - GOLD_BUY_FEE);

    return {
      status: 'deploy',
      dipDisplay: `-${dropPct.toFixed(2)}%`,
      badgeText: tierLabel,
      badgeTone: 'amber',
      activeTierIdx,
      title: `Action: Deploy ${(deployFraction * 100).toFixed(0)}% of Dip Jar (${formatUSD(deployUsd)})`,
      desc: deployUsd < 15
        ? `Note: Calculated slice is ${formatUSD(deployUsd)}. Per your batching rule (~$15-$30+ orders), deploy $15 minimum or wait for more jar accumulation. Deploy once per dip tier.`
        : `Place a ${Math.round(deployEgp).toLocaleString()} EGP buy order on Thndr Gold before the next cut-off. After the 1.5% buy fee, you net ${formatUSD(netGoldUsd)} in gold. Deploy once per dip tier.`,
      order: { deployUsd, deployEgp, netGoldUsd }
    };
  }

  if (daysSince >= 60 && jarUsd > 0) {
    const catchupUsd = jarUsd * 0.5;
    const catchupEgp = catchupUsd * fx;
    return {
      status: 'catchup',
      dipDisplay: `-${dropPct.toFixed(2)}%`,
      badgeText: tierLabel,
      badgeTone: 'neutral',
      activeTierIdx: 0,
      title: '60-Day Rally Catch-Up Rule Triggered',
      desc: `Gold has not dipped 3%+ in ${daysSince} days. Roll 50% of your idle Dip Jar (${formatUSD(catchupUsd)} / ${Math.round(catchupEgp).toLocaleString()} EGP) into regular Core gold buys.`,
      order: {
        deployUsd: catchupUsd,
        deployEgp: catchupEgp,
        netGoldUsd: catchupUsd * (1 - GOLD_BUY_FEE)
      }
    };
  }

  return {
    status: 'hold',
    dipDisplay: `-${dropPct.toFixed(2)}%`,
    badgeText: tierLabel,
    badgeTone: 'neutral',
    activeTierIdx: 0,
    title: 'Hold Dip Jar — Keep Automated $3/Day Core Running',
    desc: `Pullback is only ${dropPct.toFixed(2)}% (needs 3.0%+ to trigger Tier 1). Keep accumulating $1/day into your Dip Jar.`,
    order: null
  };
}
```

### `wealthpilot/js/fx-api.js`
```js
async function fetchWithTimeout(url, timeoutMs = 6000) {
  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), timeoutMs);
  try {
    const res = await fetch(url, { signal: controller.signal });
    if (!res.ok) return null;
    return await res.json();
  } catch (e) {
    return null;
  } finally {
    clearTimeout(timer);
  }
}

async function fetchUsdEgpForDate(dateTag) {
  const primaryUrl = `https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@${dateTag}/v1/currencies/usd.json`;
  const primaryData = await fetchWithTimeout(primaryUrl, 6000);
  if (primaryData && primaryData.usd && typeof primaryData.usd.egp === 'number' && Number.isFinite(primaryData.usd.egp)) {
    return primaryData.usd.egp;
  }

  const mirrorUrl = `https://${dateTag}.currency-api.pages.dev/v1/currencies/usd.json`;
  const mirrorData = await fetchWithTimeout(mirrorUrl, 6000);
  if (mirrorData && mirrorData.usd && typeof mirrorData.usd.egp === 'number' && Number.isFinite(mirrorData.usd.egp)) {
    return mirrorData.usd.egp;
  }
  return null;
}

export async function fetchLiveFxWithCache(currentCache, forceRefresh = false) {
  const todayUtc = new Date().toISOString().slice(0, 10);

  if (!forceRefresh && currentCache.cacheDateUtc === todayUtc && typeof currentCache.spotRate === 'number') {
    return { updated: false, fromCache: true, fxCache: currentCache };
  }

  if (typeof navigator !== 'undefined' && navigator.onLine === false) {
    return { updated: false, offline: true, fxCache: currentCache };
  }

  const now = new Date();
  const baseUtc = Date.UTC(now.getUTCFullYear(), now.getUTCMonth(), now.getUTCDate());
  const historyPromises = [];
  for (let i = 0; i < 30; i++) {
    const dateStr = new Date(baseUtc - i * 86400000).toISOString().slice(0, 10);
    historyPromises.push(fetchUsdEgpForDate(dateStr));
  }

  const [spotRate, historyResults] = await Promise.all([
    fetchUsdEgpForDate('latest'),
    Promise.all(historyPromises)
  ]);

  const validDays = historyResults.filter((v) => typeof v === 'number' && Number.isFinite(v));
  const avg30d = validDays.length > 0
    ? validDays.reduce((a, b) => a + b, 0) / validDays.length
    : null;

  if (spotRate !== null || avg30d !== null) {
    const nextCache = {
      cacheDateUtc: todayUtc,
      spotRate: spotRate !== null ? Number(spotRate.toFixed(2)) : (validDays[0] ? Number(validDays[0].toFixed(2)) : null),
      avg30d: avg30d !== null ? Number(avg30d.toFixed(2)) : null,
      daysCount: validDays.length,
      updatedAt: new Date().toLocaleTimeString('en-US', { hour: '2-digit', minute: '2-digit' })
    };
    return { updated: true, fromCache: false, fxCache: nextCache };
  }

  return { updated: false, fromCache: false, fxCache: currentCache };
}
```

### `wealthpilot/js/ui.js`
```js
import { formatUSD } from './portfolio.js';

export function escapeHTML(str) {
  return String(str).replace(/[&<>"']/g, (m) => ({
    '&': '&amp;',
    '<': '&lt;',
    '>': '&gt;',
    '"': '&quot;',
    "'": '&#39;'
  }[m]));
}

export function showToast(message, type = 'success') {
  const container = document.getElementById('toast-container');
  const toast = document.createElement('div');
  const toneClass = type === 'error' ? 'toast-error' : type === 'warn' ? 'toast-warn' : 'toast-success';
  toast.className = `toast animate-fade ${toneClass}`;

  const msgSpan = document.createElement('span');
  msgSpan.textContent = message;

  const closeBtn = document.createElement('button');
  closeBtn.type = 'button';
  closeBtn.className = 'toast-close';
  closeBtn.setAttribute('aria-label', 'Dismiss notification');
  closeBtn.innerHTML = '<svg class="svg-icon-sm" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>';
  closeBtn.onclick = () => toast.remove();

  toast.appendChild(msgSpan);
  toast.appendChild(closeBtn);
  container.appendChild(toast);
  setTimeout(() => {
    if (toast.parentNode) toast.remove();
  }, 4500);
}

export function applyThemeUI(theme) {
  const isDark = theme === 'dark';
  document.documentElement.classList.toggle('dark', isDark);
  const meta = document.getElementById('meta-theme-color');
  if (meta) meta.setAttribute('content', isDark ? '#0f172a' : '#f8fafc');
}

export function switchTabUI(tabName) {
  document.querySelectorAll('.tab-panel').forEach((panel) => {
    panel.classList.toggle('hidden', panel.id !== `tab-${tabName}`);
  });
  document.querySelectorAll('.nav-btn').forEach((btn) => {
    btn.classList.toggle('active', btn.getAttribute('data-tab') === tabName);
  });
  document.querySelectorAll('.mobile-nav-btn').forEach((btn) => {
    btn.classList.toggle('active', btn.getAttribute('data-tab') === tabName);
  });
}

export function syncInputsFromState(state) {
  document.getElementById('input-usd-core').value = state.usdCore;
  document.getElementById('input-egp-buffer').value = state.egpBuffer;
  document.getElementById('input-dip-jar').value = state.dipJar;
  document.getElementById('input-gold-egp').value = state.goldEgp;
  document.getElementById('input-fx-rate').value = state.fxRate;
  document.getElementById('input-monthly-egp').value = state.monthlyEgp;

  document.getElementById('gold-high-price').value = state.goldHigh;
  document.getElementById('gold-curr-price').value = state.goldCurr;
  document.getElementById('gold-dip-jar-sync').value = state.dipJar;
  document.getElementById('gold-days-since-dip').value = state.daysSinceDip;

  document.getElementById('input-google-30d-avg').value = state.google30dAvg;
  document.getElementById('input-nsave-spread').value = state.nsaveSpreadPct;
}

export function renderCairoClockUI(cairoInfo, dstMode) {
  document.getElementById('cairo-clock-header').textContent = `Cairo: ${cairoInfo.displayTime} ${cairoInfo.tzAbbr}`;

  const dstBtn = document.getElementById('dst-toggle-btn');
  if (dstMode === 'eest') {
    dstBtn.textContent = 'DST: Manual EEST (+3)';
  } else if (dstMode === 'eet') {
    dstBtn.textContent = 'DST: Manual EET (+2)';
  } else {
    dstBtn.textContent = `DST: Auto (${cairoInfo.tzAbbr})`;
  }

  const pill = document.getElementById('market-status-pill');
  if (cairoInfo.isEgBankOpen) {
    pill.textContent = 'EG Banks Open (Tight FX Spreads)';
    pill.className = 'pill pill-emerald';
  } else if (cairoInfo.isGoldPeakOverlap) {
    pill.textContent = 'London-NY Gold Peak Window';
    pill.className = 'pill pill-amber';
  } else {
    pill.textContent = 'Off-Peak / After Bank Hours';
    pill.className = 'pill pill-neutral';
  }

  const thndrCard = document.getElementById('thndr-window-card');
  const thndrTitle = document.getElementById('thndr-window-title');
  const thndrDesc = document.getElementById('thndr-window-desc');
  const thndrCutoff = document.getElementById('thndr-next-cutoff');

  thndrCutoff.textContent = `Next Cut-off: ${cairoInfo.nextCutoffLabel}`;
  thndrDesc.textContent = cairoInfo.thndrMessage;

  if (cairoInfo.thndrStatus === 'open') {
    thndrCard.className = 'thndr-banner emerald-banner';
    thndrTitle.textContent = 'Thndr Gold Window Active (Sun-Thu)';
  } else {
    thndrCard.className = 'thndr-banner amber-banner';
    thndrTitle.textContent = 'Weekend Queue Mode (Next Execution: Sunday 10:00 AM)';
  }
}

export function renderPortfolioUI(metrics, state) {
  document.getElementById('kpi-total-usd').textContent = formatUSD(metrics.totalPortfolioUsd);
  document.getElementById('kpi-total-egp').textContent = `${Math.round(metrics.totalPortfolioEgp).toLocaleString()} EGP`;

  const circ = 2 * Math.PI * 14;
  const usdLen = (metrics.usdPct / 100) * circ;
  const egpLen = (metrics.egpPct / 100) * circ;
  const goldLen = (metrics.goldPct / 100) * circ;

  const donutUsd = document.getElementById('donut-usd');
  const donutEgp = document.getElementById('donut-egp');
  const donutGold = document.getElementById('donut-gold');

  donutUsd.setAttribute('stroke-dasharray', `${usdLen} ${circ}`);
  donutUsd.setAttribute('stroke-dashoffset', '0');

  donutEgp.setAttribute('stroke-dasharray', `${egpLen} ${circ}`);
  donutEgp.setAttribute('stroke-dashoffset', `${-usdLen}`);

  donutGold.setAttribute('stroke-dasharray', `${goldLen} ${circ}`);
  donutGold.setAttribute('stroke-dashoffset', `${-(usdLen + egpLen)}`);

  document.getElementById('legend-usd-pct').textContent = `${metrics.usdPct.toFixed(1)}%`;
  document.getElementById('legend-egp-pct').textContent = `${metrics.egpPct.toFixed(1)}%`;
  document.getElementById('legend-gold-pct').textContent = `${metrics.goldPct.toFixed(1)}%`;

  document.getElementById('bar-usd-val').textContent = formatUSD(metrics.usdTotalBucket);
  document.getElementById('bar-usd-pct').textContent = `${metrics.usdPct.toFixed(1)}%`;
  document.getElementById('bar-usd-fill').style.width = `${Math.min(100, metrics.usdPct)}%`;

  document.getElementById('bar-egp-val').textContent = `${formatUSD(metrics.egpInUsd)} (${Math.round(metrics.egpBuffer).toLocaleString()} EGP)`;
  document.getElementById('bar-egp-pct').textContent = `${metrics.egpPct.toFixed(1)}%`;
  document.getElementById('bar-egp-fill').style.width = `${Math.min(100, metrics.egpPct)}%`;

  document.getElementById('bar-gold-val').textContent = `${formatUSD(metrics.goldInUsd)} (${Math.round(metrics.goldEgp).toLocaleString()} EGP)`;
  document.getElementById('bar-gold-pct').textContent = `${metrics.goldPct.toFixed(1)}%`;
  document.getElementById('bar-gold-fill').style.width = `${Math.min(100, metrics.goldPct)}%`;

  const egpBadge = document.getElementById('egp-months-badge');
  egpBadge.textContent = `EGP Buffer: ${metrics.egpMonthsCovered.toFixed(2)} mos`;
  if (metrics.egpMonthsCovered < 1) {
    egpBadge.className = 'badge badge-rose';
  } else if (metrics.egpMonthsCovered > 3) {
    egpBadge.className = 'badge badge-amber';
  } else {
    egpBadge.className = 'badge badge-blue';
  }

  const csvBanner = document.getElementById('csv-last-imported');
  if (state.lastCsvSummary) {
    csvBanner.classList.remove('hidden');
    document.getElementById('csv-summary-text').textContent = state.lastCsvSummary;
  } else {
    csvBanner.classList.add('hidden');
    document.getElementById('csv-summary-text').textContent = '';
  }
}

export function renderSmartTipsUI(tips) {
  const container = document.getElementById('smart-tips-list');
  container.innerHTML = '';

  const cardClassMap = {
    good: 'tip-card tip-good',
    warn: 'tip-card tip-warn',
    amber: 'tip-card tip-amber',
    info: 'tip-card tip-info'
  };
  const titleClassMap = {
    good: 'tip-title text-emerald',
    warn: 'tip-title text-rose',
    amber: 'tip-title text-amber',
    info: 'tip-title text-blue'
  };

  tips.forEach((tip) => {
    const card = document.createElement('div');
    card.className = cardClassMap[tip.tone] || cardClassMap.info;
    card.innerHTML = `
      <h4 class="${titleClassMap[tip.tone] || titleClassMap.info}">${tip.title}</h4>
      <p class="tip-body">${tip.body}</p>
    `;
    container.appendChild(card);
  });
}

export function renderGoldDipUI(dipResult) {
  document.getElementById('gold-dip-pct').textContent = dipResult.dipDisplay;

  const badgeEl = document.getElementById('gold-tier-badge');
  badgeEl.textContent = dipResult.badgeText;
  const toneMap = {
    neutral: 'pill pill-neutral',
    blue: 'pill pill-blue',
    rose: 'pill pill-rose',
    amber: 'pill pill-amber'
  };
  badgeEl.className = toneMap[dipResult.badgeTone] || 'pill pill-neutral';

  [0, 1, 2, 3].forEach((idx) => {
    const card = document.getElementById(`tier-card-${idx}`);
    card.classList.toggle('tier-active', dipResult.activeTierIdx === idx);
  });

  document.getElementById('gold-action-title').textContent = dipResult.title;
  document.getElementById('gold-action-desc').textContent = dipResult.desc;

  const metricsEl = document.getElementById('gold-order-metrics');
  if (dipResult.order) {
    document.getElementById('gold-deploy-usd').textContent = formatUSD(dipResult.order.deployUsd);
    document.getElementById('gold-deploy-egp').textContent = `${Math.round(dipResult.order.deployEgp).toLocaleString()} EGP`;
    document.getElementById('gold-net-usd').textContent = formatUSD(dipResult.order.netGoldUsd);
    metricsEl.classList.remove('hidden');
  } else {
    metricsEl.classList.add('hidden');
  }
}

export function renderNsaveUI(state, currentCairoMonth) {
  document.getElementById('nsave-baseline-val').textContent = `${Number(state.nsaveBaseline).toFixed(2)} EGP`;
  document.getElementById('nsave-good-rally-val').textContent = `${Number(state.nsaveGoodRally).toFixed(2)} EGP`;
  document.getElementById('nsave-strong-spike-val').textContent = `${Number(state.nsaveStrongSpike).toFixed(2)} EGP`;

  const isUpToDate = state.nsaveLastUpdatedMonth === currentCairoMonth;
  const reminderBanner = document.getElementById('nsave-monthly-reminder');
  const statusBadge = document.getElementById('nsave-status-badge');
  const lastUpdatedLabel = document.getElementById('nsave-last-updated-label');

  if (isUpToDate) {
    reminderBanner.classList.add('hidden');
    statusBadge.textContent = `Updated (${currentCairoMonth})`;
    statusBadge.className = 'pill pill-emerald';
    lastUpdatedLabel.textContent = `Last updated: ${state.nsaveLastUpdatedMonth}`;
  } else {
    reminderBanner.classList.remove('hidden');
    statusBadge.textContent = 'Update Due';
    statusBadge.className = 'pill pill-amber';
    lastUpdatedLabel.textContent = state.nsaveLastUpdatedMonth
      ? `Last updated: ${state.nsaveLastUpdatedMonth}`
      : 'Last updated: Never';
  }
}

export function renderLiveFxStatusUI(fxCache, fromCache = false) {
  const statusEl = document.getElementById('live-fx-status');
  const applyBtn = document.getElementById('apply-live-fx-btn');
  if (!statusEl || !applyBtn) return;

  if (typeof fxCache.spotRate === 'number' || typeof fxCache.avg30d === 'number') {
    const spotStr = typeof fxCache.spotRate === 'number' ? `${fxCache.spotRate.toFixed(2)} EGP` : 'N/A';
    const avgStr = typeof fxCache.avg30d === 'number'
      ? `${fxCache.avg30d.toFixed(2)} EGP (${fxCache.daysCount}/30d)`
      : 'N/A';
    const tag = fromCache ? `Cached ${fxCache.cacheDateUtc}` : `Updated ${fxCache.updatedAt}`;
    statusEl.textContent = `Live API Spot: ${spotStr} | 30d Avg: ${avgStr} (${tag})`;
    statusEl.className = 'fx-status text-emerald';
    applyBtn.classList.remove('hidden');
  } else {
    statusEl.textContent = 'Offline / FX API unavailable — using your entered rates.';
    statusEl.className = 'fx-status text-amber';
    applyBtn.classList.add('hidden');
  }
}

export function renderMappingPanelUI(csvTotals, mapping) {
  const panel = document.getElementById('csv-mapping-panel');
  const rowsContainer = document.getElementById('csv-mapping-rows');
  rowsContainer.innerHTML = '';

  const hasTotals = Object.keys(csvTotals).length > 0;
  const accounts = hasTotals ? Object.keys(csvTotals) : Object.keys(mapping);

  if (accounts.length === 0) {
    showToast('Upload a Cashew CSV file first to map accounts.', 'warn');
    return;
  }

  accounts.forEach((acc) => {
    const sum = csvTotals[acc] !== undefined ? csvTotals[acc].toFixed(2) : 'No cached CSV total';
    const currentTarget = mapping[acc] || 'ignore';

    const rowDiv = document.createElement('div');
    rowDiv.className = 'mapping-row';
    rowDiv.innerHTML = `
      <div>
        <div class="mapping-acc-name">${escapeHTML(acc)}</div>
        <div class="tiny-note">Summed Balance: <strong>${escapeHTML(sum)}</strong></div>
      </div>
      <select data-account="${escapeHTML(acc)}" class="mapping-select">
        <option value="usdCore" ${currentTarget === 'usdCore' ? 'selected' : ''}>1. USD Core Savings ($)</option>
        <option value="egpBuffer" ${currentTarget === 'egpBuffer' ? 'selected' : ''}>2. EGP Living Buffer (EGP)</option>
        <option value="dipJar" ${currentTarget === 'dipJar' ? 'selected' : ''}>3. Gold Dip Jar ($)</option>
        <option value="goldEgp" ${currentTarget === 'goldEgp' ? 'selected' : ''}>4. Thndr Gold &amp; Bullion (EGP)</option>
        <option value="ignore" ${currentTarget === 'ignore' ? 'selected' : ''}>Ignore Account</option>
      </select>
    `;
    rowsContainer.appendChild(rowDiv);
  });

  document.getElementById('apply-mapping-btn').textContent = hasTotals
    ? 'Save & Apply Balances'
    : 'Save Mapping (Import CSV to Apply)';
  panel.classList.remove('hidden');
}

export function renderLogsUI(logs, onDeleteLog) {
  const tbody = document.getElementById('logs-table-body');
  const chartContainer = document.getElementById('logs-chart-container');
  const growthBadge = document.getElementById('logs-growth-badge');

  tbody.innerHTML = '';

  if (logs.length === 0) {
    tbody.innerHTML = '<tr><td colspan="6" class="text-center muted-text" style="padding:1.5rem;">No snapshots saved yet. Click "+ Save Current Snapshot" to start your log.</td></tr>';
    chartContainer.innerHTML = '<p class="tiny-note">Save at least 2 snapshots to see your Net Worth growth curve.</p>';
    growthBadge.textContent = '';
    return;
  }

  [...logs].reverse().forEach((log) => {
    const logId = Number(log.id) || 0;
    const totalUsd = Number(log.totalUsd) || 0;
    const totalEgp = Number(log.totalEgp) || 0;
    const usdPct = Number(log.usdPct) || 0;
    const egpPct = Number(log.egpPct) || 0;
    const goldPct = Number(log.goldPct) || 0;
    const fxRate = Number(log.fxRate) || 0;

    const tr = document.createElement('tr');
    tr.innerHTML = `
      <td><strong>${escapeHTML(log.date || '')}</strong></td>
      <td class="text-emerald"><strong>${escapeHTML(formatUSD(totalUsd))}</strong></td>
      <td>${escapeHTML(Math.round(totalEgp).toLocaleString())} EGP</td>
      <td>
        <span class="text-emerald"><strong>${usdPct.toFixed(1)}%</strong></span> /
        <span class="text-blue"><strong>${egpPct.toFixed(1)}%</strong></span> /
        <span class="text-amber"><strong>${goldPct.toFixed(1)}%</strong></span>
      </td>
      <td class="muted-text">${fxRate.toFixed(2)}</td>
      <td class="text-right">
        <button type="button" data-del-id="${escapeHTML(logId)}" class="del-log-btn">Delete</button>
      </td>
    `;
    tbody.appendChild(tr);
  });

  tbody.querySelectorAll('.del-log-btn').forEach((btn) => {
    btn.addEventListener('click', () => onDeleteLog(Number(btn.getAttribute('data-del-id'))));
  });

  if (logs.length >= 2) {
    const first = Number(logs[0].totalUsd) || 0;
    const last = Number(logs[logs.length - 1].totalUsd) || 0;
    const diff = last - first;
    const pctChange = first > 0 ? ((diff / first) * 100).toFixed(1) : '0.0';
    growthBadge.textContent = `${diff >= 0 ? '+' : ''}${formatUSD(diff)} (${diff >= 0 ? '+' : ''}${pctChange}%)`;
    growthBadge.className = `growth-badge ${diff >= 0 ? 'text-emerald' : 'text-rose'}`;

    const width = 600;
    const height = 160;
    const padX = 36;
    const padY = 24;

    const values = logs.map((l) => Number(l.totalUsd) || 0);
    const rawMin = Math.min(...values);
    const rawMax = Math.max(...values);
    let minVal;
    let maxVal;

    if (rawMax === rawMin) {
      const pad = Math.max(0.5, rawMax * 0.05);
      minVal = rawMin - pad;
      maxVal = rawMax + pad;
    } else {
      const pad = (rawMax - rawMin) * 0.15;
      minVal = rawMin - pad;
      maxVal = rawMax + pad;
    }
    const span = Math.max(1e-6, maxVal - minVal);

    const points = logs.map((log, idx) => {
      const val = Number(log.totalUsd) || 0;
      const x = padX + (idx / (logs.length - 1)) * (width - padX * 2);
      const y = height - padY - ((val - minVal) / span) * (height - padY * 2);
      return { x, y, label: String(log.date || ''), val };
    });

    const polylinePoints = points.map((p) => `${p.x.toFixed(1)},${p.y.toFixed(1)}`).join(' ');
    const areaPoints = `${points[0].x.toFixed(1)},${height - padY} ${polylinePoints} ${points[points.length - 1].x.toFixed(1)},${height - padY}`;

    const labelStep = Math.max(1, Math.ceil(points.length / 8));
    const circlesSvg = points.map((p, idx) => {
      const showLabel = idx % labelStep === 0 || idx === points.length - 1;
      const labels = showLabel
        ? `<text x="${p.x.toFixed(1)}" y="${(p.y - 9).toFixed(1)}" text-anchor="middle" class="chart-label" font-size="10" font-weight="600">$${Math.round(p.val).toLocaleString()}</text>
           <text x="${p.x.toFixed(1)}" y="${height - 5}" text-anchor="middle" class="chart-axis" font-size="9">${escapeHTML(p.label.slice(2, 7))}</text>`
        : '';
      return `
        <circle cx="${p.x.toFixed(1)}" cy="${p.y.toFixed(1)}" r="4" fill="#10b981" class="chart-point-stroke" stroke-width="1.5">
          <title>${escapeHTML(p.label)}: ${escapeHTML(formatUSD(p.val))}</title>
        </circle>
        ${labels}
      `;
    }).join('');

    chartContainer.innerHTML = `
      <svg viewBox="0 0 ${width} ${height}" class="chart-svg">
        <defs>
          <linearGradient id="nwGrad" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0%" stop-color="#10b981" stop-opacity="0.35" />
            <stop offset="100%" stop-color="#10b981" stop-opacity="0.0" />
          </linearGradient>
        </defs>
        <polygon points="${areaPoints}" fill="url(#nwGrad)" />
        <polyline fill="none" stroke="#10b981" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" points="${polylinePoints}" />
        ${circlesSvg}
      </svg>
    `;
  } else {
    growthBadge.textContent = '1 snapshot recorded';
    growthBadge.className = 'growth-badge text-emerald';
    chartContainer.innerHTML = '<p class="tiny-note">Save 1 more snapshot next month to unlock your Net Worth growth chart.</p>';
  }
}

export async function copyTextToClipboard(text) {
  if (navigator.clipboard && typeof navigator.clipboard.writeText === 'function') {
    try {
      await navigator.clipboard.writeText(text);
      showToast('nsave alert targets copied to clipboard!');
      return;
    } catch (e) {
      // Fallback below
    }
  }

  const ta = document.createElement('textarea');
  ta.value = text;
  ta.style.position = 'fixed';
  ta.style.left = '-9999px';
  document.body.appendChild(ta);
  ta.select();
  try {
    const ok = document.execCommand('copy');
    showToast(ok ? 'nsave alert targets copied to clipboard!' : 'Unable to copy automatically.', ok ? 'success' : 'error');
  } catch (e) {
    showToast('Unable to copy automatically.', 'error');
  } finally {
    document.body.removeChild(ta);
  }
}
```

### `wealthpilot/js/app.js`
```js
import { DEFAULT_STATE } from './config.js';
import { loadStore, saveStore, sanitizeBackupData } from './storage.js';
import { getCairoDateParts, getCairoTimeInfo, getNextDstMode } from './cairo-time.js';
import { analyzeCashewCSV, computeMappedBuckets } from './csv.js';
import {
  formatUSD,
  getPortfolioMetrics,
  computeNsaveTargets,
  buildSmartTips,
  evaluateGoldDip
} from './portfolio.js';
import { fetchLiveFxWithCache } from './fx-api.js';
import {
  showToast,
  applyThemeUI,
  switchTabUI,
  syncInputsFromState,
  renderCairoClockUI,
  renderPortfolioUI,
  renderSmartTipsUI,
  renderGoldDipUI,
  renderNsaveUI,
  renderLiveFxStatusUI,
  renderMappingPanelUI,
  renderLogsUI,
  copyTextToClipboard
} from './ui.js';

let store = loadStore();
let lastCairoWindowKey = '';

function persist() {
  saveStore(store);
}

function sortLogs() {
  store.logs.sort((a, b) => {
    const cmp = String(a.date).localeCompare(String(b.date));
    return cmp !== 0 ? cmp : (Number(a.id) || 0) - (Number(b.id) || 0);
  });
}

function recalculateAll() {
  const cairo = getCairoTimeInfo(store.state.cairoDstOverride);
  renderCairoClockUI(cairo, store.state.cairoDstOverride);

  const metrics = getPortfolioMetrics(store.state);
  renderPortfolioUI(metrics, store.state);

  const tips = buildSmartTips(metrics, store.state, store.fxCache, cairo);
  renderSmartTipsUI(tips);

  const dipResult = evaluateGoldDip(store.state, metrics);
  renderGoldDipUI(dipResult);

  return `${cairo.tzAbbr}-${cairo.isEgBankOpen}-${cairo.isGoldPeakOverlap}-${cairo.nextCutoffLabel}`;
}

function recalculateNsave(shouldPersist = false) {
  const targets = computeNsaveTargets(store.state.google30dAvg, store.state.nsaveSpreadPct);
  Object.assign(store.state, targets);
  if (shouldPersist) persist();

  const currentMonth = getCairoDateParts(store.state.cairoDstOverride).yyyymm;
  renderNsaveUI(store.state, currentMonth);
}

function handleCsvUpload(csvContent, fileName) {
  const result = analyzeCashewCSV(csvContent, fileName, store.mapping);
  if (result.error) {
    showToast(result.error, 'error');
    return;
  }

  store.csvTotals = result.totalsByAccount;
  store.mapping = result.nextMapping;
  store.state.lastCsvSummary = result.summaryStr;
  persist();

  document.getElementById('open-mapper-btn').classList.remove('hidden');

  if (result.hasMixedCurrencies) {
    showToast('Warning: one or more accounts contain multiple currencies in the CSV.', 'warn');
  }

  if (result.needsManualMapping) {
    renderMappingPanelUI(store.csvTotals, store.mapping);
    showToast('CSV parsed. Please confirm which accounts map to your 4 buckets.', 'warn');
  } else {
    Object.assign(store.state, computeMappedBuckets(store.csvTotals, store.mapping));
    persist();
    syncInputsFromState(store.state);
    recalculateAll();
    showToast('Cashew CSV balances imported and recalculated!');
  }
}

function handleSaveSnapshot() {
  const metrics = getPortfolioMetrics(store.state);
  if (metrics.totalPortfolioUsd <= 0) {
    showToast('Enter or import balances before saving a snapshot.', 'warn');
    return;
  }

  const todayStr = getCairoDateParts(store.state.cairoDstOverride).yyyymmdd;
  const entry = {
    id: Date.now(),
    date: todayStr,
    totalUsd: Number(metrics.totalPortfolioUsd.toFixed(2)),
    totalEgp: Math.round(metrics.totalPortfolioEgp),
    usdPct: Number(metrics.usdPct.toFixed(1)),
    egpPct: Number(metrics.egpPct.toFixed(1)),
    goldPct: Number(metrics.goldPct.toFixed(1)),
    fxRate: metrics.fx
  };

  const existingIdx = store.logs.findIndex((item) => item.date === todayStr);
  const isUpdate = existingIdx !== -1;
  if (isUpdate) {
    entry.id = store.logs[existingIdx].id;
    store.logs[existingIdx] = entry;
  } else {
    store.logs.push(entry);
  }

  sortLogs();
  persist();
  renderLogsUI(store.logs, handleDeleteLog);
  showToast(`${isUpdate ? 'Updated' : 'Saved'} snapshot for ${todayStr} (${formatUSD(metrics.totalPortfolioUsd)})!`);
}

function handleDeleteLog(id) {
  store.logs = store.logs.filter((item) => Number(item.id) !== Number(id));
  persist();
  renderLogsUI(store.logs, handleDeleteLog);
  showToast('Log entry deleted.');
}

async function runFxFetch(forceRefresh = false) {
  const statusEl = document.getElementById('live-fx-status');
  const btn = document.getElementById('fetch-live-fx-btn');

  if (forceRefresh && statusEl) {
    statusEl.textContent = 'Fetching live USD/EGP & 30-day average...';
    statusEl.className = 'fx-status';
  }
  if (btn) btn.disabled = true;

  try {
    const res = await fetchLiveFxWithCache(store.fxCache, forceRefresh);
    if (res.updated) {
      store.fxCache = res.fxCache;
      persist();
      renderLiveFxStatusUI(store.fxCache, false);
      recalculateAll();
      if (forceRefresh) {
        showToast('Live USD/EGP rate fetched (click "Apply to Inputs" to overwrite yours).');
      }
    } else if (res.fromCache) {
      renderLiveFxStatusUI(store.fxCache, true);
    } else {
      renderLiveFxStatusUI(store.fxCache, false);
      if (forceRefresh) {
        showToast(res.offline ? 'Offline: using cached/entered FX rates.' : 'Could not reach FX API. Using your saved rates.', 'warn');
      }
    }
  } finally {
    if (btn) btn.disabled = false;
  }
}

function registerServiceWorker() {
  if ('serviceWorker' in navigator) {
    navigator.serviceWorker.register('./sw.js').catch((err) => {
      console.warn('Service worker registration failed:', err);
    });
  }
}

function bindEvents() {
  // Theme switcher
  document.getElementById('theme-toggle').addEventListener('click', () => {
    store.theme = store.theme === 'dark' ? 'light' : 'dark';
    persist();
    applyThemeUI(store.theme);
  });

  // DST override switcher
  document.getElementById('dst-toggle-btn').addEventListener('click', () => {
    store.state.cairoDstOverride = getNextDstMode(store.state.cairoDstOverride);
    persist();
    recalculateNsave(false);
    lastCairoWindowKey = recalculateAll();
  });

  // Navigation tabs
  document.querySelectorAll('[data-tab]').forEach((btn) => {
    btn.addEventListener('click', () => switchTabUI(btn.getAttribute('data-tab')));
  });

  // Numeric state inputs
  const inputMap = {
    'input-usd-core': 'usdCore',
    'input-egp-buffer': 'egpBuffer',
    'input-dip-jar': 'dipJar',
    'input-gold-egp': 'goldEgp',
    'input-fx-rate': 'fxRate',
    'input-monthly-egp': 'monthlyEgp',
    'gold-high-price': 'goldHigh',
    'gold-curr-price': 'goldCurr',
    'gold-dip-jar-sync': 'dipJar',
    'gold-days-since-dip': 'daysSinceDip',
    'input-google-30d-avg': 'google30dAvg',
    'input-nsave-spread': 'nsaveSpreadPct'
  };

  Object.entries(inputMap).forEach(([elId, stateKey]) => {
    const el = document.getElementById(elId);
    if (!el) return;

    el.addEventListener('input', (e) => {
      const rawStr = e.target.value.trim();
      const parsed = rawStr === '' ? 0 : parseFloat(rawStr);
      if (rawStr !== '' && Number.isNaN(parsed)) return;

      store.state[stateKey] = Math.max(0, parsed);

      if (stateKey === 'dipJar') {
        const otherId = elId === 'input-dip-jar' ? 'gold-dip-jar-sync' : 'input-dip-jar';
        document.getElementById(otherId).value = rawStr === '' ? '' : store.state.dipJar;
      }

      if (stateKey === 'google30dAvg' || stateKey === 'nsaveSpreadPct') {
        recalculateNsave(true);
      } else {
        persist();
      }
      recalculateAll();
    });

    el.addEventListener('blur', () => {
      if (stateKey === 'fxRate' && store.state.fxRate <= 0) store.state.fxRate = DEFAULT_STATE.fxRate;
      if (stateKey === 'monthlyEgp' && store.state.monthlyEgp <= 0) store.state.monthlyEgp = DEFAULT_STATE.monthlyEgp;
      el.value = store.state[stateKey];
      if (stateKey === 'dipJar') {
        document.getElementById('input-dip-jar').value = store.state.dipJar;
        document.getElementById('gold-dip-jar-sync').value = store.state.dipJar;
      }
      persist();
      recalculateAll();
    });
  });

  // FX & nsave actions
  document.getElementById('fetch-live-fx-btn').addEventListener('click', () => runFxFetch(true));

  document.getElementById('apply-live-fx-btn').addEventListener('click', () => {
    let applied = false;
    if (typeof store.fxCache.spotRate === 'number' && store.fxCache.spotRate > 0) {
      store.state.fxRate = store.fxCache.spotRate;
      applied = true;
    }
    if (typeof store.fxCache.avg30d === 'number' && store.fxCache.avg30d > 0) {
      store.state.google30dAvg = store.fxCache.avg30d;
      applied = true;
    }
    if (!applied) {
      showToast('No live FX rates cached to apply.', 'warn');
      return;
    }
    syncInputsFromState(store.state);
    recalculateNsave(true);
    recalculateAll();
    showToast('Live API spot rate and 30-day average applied to inputs!');
  });

  document.getElementById('jump-to-nsave-btn').addEventListener('click', () => {
    switchTabUI('dashboard');
    document.getElementById('nsave-alert-card').scrollIntoView({ behavior: 'smooth', block: 'center' });
    document.getElementById('input-google-30d-avg').focus();
  });

  document.getElementById('copy-nsave-alerts-btn').addEventListener('click', () => {
    const currentMonth = getCairoDateParts(store.state.cairoDstOverride).yyyymm;
    const text = `nsave Monthly Alerts (${currentMonth})\nBaseline: ${store.state.nsaveBaseline.toFixed(2)} EGP (30d avg ${Number(store.state.google30dAvg).toFixed(2)} - ${store.state.nsaveSpreadPct}%)\nGood Rally (+0.35): ${store.state.nsaveGoodRally.toFixed(2)} EGP\nStrong Spike (+0.65): ${store.state.nsaveStrongSpike.toFixed(2)} EGP`;
    copyTextToClipboard(text);
  });

  document.getElementById('mark-nsave-updated-btn').addEventListener('click', () => {
    store.state.nsaveLastUpdatedMonth = getCairoDateParts(store.state.cairoDstOverride).yyyymm;
    recalculateNsave(true);
    showToast(`nsave alerts saved and marked updated for ${store.state.nsaveLastUpdatedMonth}!`);
  });

  // Load sample reset with 2-step confirmation
  const loadSampleBtn = document.getElementById('load-sample-btn');
  let sampleConfirmTimer = null;
  loadSampleBtn.addEventListener('click', () => {
    if (loadSampleBtn.dataset.confirm !== '1') {
      loadSampleBtn.dataset.confirm = '1';
      loadSampleBtn.textContent = 'Confirm Reset?';
      loadSampleBtn.className = 'btn btn-rose shrink-0';
      sampleConfirmTimer = setTimeout(() => {
        delete loadSampleBtn.dataset.confirm;
        loadSampleBtn.textContent = 'Load Example';
        loadSampleBtn.className = 'btn btn-secondary shrink-0';
      }, 4000);
      return;
    }

    clearTimeout(sampleConfirmTimer);
    delete loadSampleBtn.dataset.confirm;
    loadSampleBtn.textContent = 'Load Example';
    loadSampleBtn.className = 'btn btn-secondary shrink-0';

    const dstKeep = store.state.cairoDstOverride;
    store.state = { ...DEFAULT_STATE, cairoDstOverride: dstKeep };
    persist();
    syncInputsFromState(store.state);
    recalculateNsave(true);
    recalculateAll();
    showToast('Loaded sample portfolio numbers.');
  });

  // CSV file selection & drag-and-drop
  const csvInput = document.getElementById('cashew-csv-input');
  const dropzone = document.getElementById('csv-dropzone');
  document.getElementById('trigger-csv-btn').addEventListener('click', (e) => {
    e.stopPropagation();
    csvInput.click();
  });
  document.getElementById('csv-last-imported').addEventListener('click', (e) => e.stopPropagation());
  dropzone.addEventListener('click', () => csvInput.click());

  csvInput.addEventListener('change', (e) => {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = (ev) => handleCsvUpload(ev.target.result, file.name);
    reader.readAsText(file, 'UTF-8');
    csvInput.value = '';
  });

  dropzone.addEventListener('dragover', (e) => {
    e.preventDefault();
    dropzone.classList.add('drag-active');
  });
  dropzone.addEventListener('dragleave', () => {
    dropzone.classList.remove('drag-active');
  });
  dropzone.addEventListener('drop', (e) => {
    e.preventDefault();
    dropzone.classList.remove('drag-active');
    const file = e.dataTransfer.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = (ev) => handleCsvUpload(ev.target.result, file.name);
    reader.readAsText(file, 'UTF-8');
  });

  // Mapping controls
  document.getElementById('open-mapper-btn').addEventListener('click', (e) => {
    e.stopPropagation();
    renderMappingPanelUI(store.csvTotals, store.mapping);
  });
  document.getElementById('edit-mapping-inline').addEventListener('click', (e) => {
    e.stopPropagation();
    renderMappingPanelUI(store.csvTotals, store.mapping);
  });
  document.getElementById('close-mapper-btn').addEventListener('click', () => {
    document.getElementById('csv-mapping-panel').classList.add('hidden');
  });
  document.getElementById('apply-mapping-btn').addEventListener('click', () => {
    document.querySelectorAll('.mapping-select').forEach((sel) => {
      store.mapping[sel.getAttribute('data-account')] = sel.value;
    });
    const hasTotals = Object.keys(store.csvTotals).length > 0;
    if (hasTotals) {
      Object.assign(store.state, computeMappedBuckets(store.csvTotals, store.mapping));
    }
    persist();
    if (hasTotals) {
      syncInputsFromState(store.state);
      recalculateAll();
    }
    document.getElementById('csv-mapping-panel').classList.add('hidden');
    showToast(hasTotals
      ? 'Account mapping saved and balances updated!'
      : 'Account mapping saved! Import a Cashew CSV to apply balances.');
  });

  // Snapshot & JSON backup
  document.getElementById('quick-save-snapshot-btn').addEventListener('click', handleSaveSnapshot);
  document.getElementById('logs-save-btn').addEventListener('click', handleSaveSnapshot);

  document.getElementById('export-json-btn').addEventListener('click', () => {
    const backup = {
      exportedAt: new Date().toISOString(),
      theme: store.theme,
      state: store.state,
      mapping: store.mapping,
      logs: store.logs
    };
    const blob = new Blob([JSON.stringify(backup, null, 2)], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `wealthpilot-backup-${getCairoDateParts(store.state.cairoDstOverride).yyyymmdd}.json`;
    a.click();
    setTimeout(() => URL.revokeObjectURL(url), 1000);
    showToast('JSON backup downloaded.');
  });

  document.getElementById('import-json-input').addEventListener('change', (e) => {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = (ev) => {
      try {
        const parsed = JSON.parse(ev.target.result);
        store = sanitizeBackupData(parsed, store);
        sortLogs();
        persist();
        applyThemeUI(store.theme);
        document.getElementById('open-mapper-btn').classList.toggle('hidden', Object.keys(store.mapping).length === 0);
        syncInputsFromState(store.state);
        recalculateNsave(false);
        lastCairoWindowKey = recalculateAll();
        renderLogsUI(store.logs, handleDeleteLog);
        showToast('Backup restored successfully!');
      } catch (err) {
        showToast('Invalid JSON backup file.', 'error');
      }
    };
    reader.readAsText(file);
    e.target.value = '';
  });
}

window.addEventListener('DOMContentLoaded', () => {
  applyThemeUI(store.theme);
  if (Object.keys(store.mapping).length > 0) {
    document.getElementById('open-mapper-btn').classList.remove('hidden');
  }

  sortLogs();
  syncInputsFromState(store.state);
  recalculateNsave(false);
  lastCairoWindowKey = recalculateAll();
  renderLogsUI(store.logs, handleDeleteLog);
  renderLiveFxStatusUI(store.fxCache, Boolean(store.fxCache.cacheDateUtc));

  bindEvents();
  registerServiceWorker();
  runFxFetch(false);

  function refreshClockAndMarketState() {
    const cairo = getCairoTimeInfo(store.state.cairoDstOverride);
    renderCairoClockUI(cairo, store.state.cairoDstOverride);
    const nextKey = `${cairo.tzAbbr}-${cairo.isEgBankOpen}-${cairo.isGoldPeakOverlap}-${cairo.nextCutoffLabel}`;
    if (nextKey !== lastCairoWindowKey) {
      lastCairoWindowKey = nextKey;
      recalculateNsave(false);
      recalculateAll();
    }
  }

  setInterval(() => {
    if (!document.hidden) refreshClockAndMarketState();
  }, 30000);

  document.addEventListener('visibilitychange', () => {
    if (!document.hidden) refreshClockAndMarketState();
  });
});
```

Notes for PNG icon conversion (Chrome 109 install prompt):
- Convert `wealthpilot/icons/icon.svg` to `wealthpilot/icons/icon-192.png` (`192x192`) and `wealthpilot/icons/icon-512.png` (`512x512`).
- Add those two PNG entries to `manifest.json` (`icons`) and `sw.js` (`APP_SHELL`) when ready.
