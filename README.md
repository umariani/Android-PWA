Android-PWA version of Stock Analysis Ring program
On your Android phone, 
Open Chrome 
And go to "https://umariani.github.io/Android-PWA
Chrome shows "Add to Home Screen" banner
Tap it -> it installs like a native app

========================
How to install on your Android phone
Option A — GitHub Pages (free, easiest):

Unzip the folder, create a free GitHub account
New repo → upload the 5 files → Settings → Pages → "Deploy from main"
On your Android phone, open Chrome and go to https://yourusername.github.io/your-repo-name
Chrome shows "Add to Home Screen" banner → tap it → it installs like a native app

Option B — Any web host (Netlify, Vercel, your own server): drag-and-drop the folder and visit the URL in Chrome.

==========================
What the app does (mirrors your Ring version exactly)

Get Quotes — fetches monthly OHLC from Yahoo Finance (v8/finance/chart) for all 250 symbols, fills gaps, normalises lengths
Run Analysis — runs the full pipeline: CalcPerformance → SortPerformance → GenerateRank → BuyRank → CalcGain 
→ MonthlyGain → Compounding → SummaryTotal
Chart tab — blue Portfolio line, red QQQ, green moving average; KPI cards show TOT×, QQQ×, Ratio
Top 10 tab — current holdings table (Month Open → Now → Chg $ → Chg %) + rolling history grid
Log tab — verbose text log matching your Ring "Analysis Log" panel
Params bar — Range (1y/2y/5y), Top N (5/10/15), Perf Months (3–12), symbol list (Mega-250 / Tech-50 / Mini-20)

One known limitation: Yahoo Finance blocks direct browser fetches 
due to CORS on some networks/regions. 
If "Get Quotes" returns no data, you'd need a small proxy server 
(a free Cloudflare Worker script can handle this — let me know and I'll write one).
