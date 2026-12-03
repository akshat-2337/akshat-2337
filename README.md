<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0F766E,100:F59E0B&text=Akshat%20Verma&fontColor=ffffff&fontSize=52&fontAlignY=38&desc=Frontend%20%C2%B7%20Data%20%C2%B7%20Applied%20AI&descAlignY=58&descSize=18" alt="Akshat Verma banner" width="100%"/>

<a href="https://github.com/akshat-2337"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&pause=1200&color=14B8A6&center=true&vCenter=true&width=620&lines=Building+local-first+web+apps;Turning+raw+data+into+dashboards;Experimenting+with+private%2C+local+RAG" alt="Typing intro"/></a>

![Profile views](https://komarev.com/ghpvc/?username=akshat-2337&color=0F766E&style=flat-square&label=PROFILE+VIEWS)
![Followers](https://img.shields.io/github/followers/akshat-2337?style=flat-square&color=F59E0B&labelColor=0B1220)

</div>

---

## 👋 About me

I'm a computer science student who likes shipping small, polished products: **privacy-first web apps**, **data dashboards**, and **AI tools that run entirely on your own machine**. I care about clean UI, sensible architecture, and tests that actually run.

- 🧩 Building with **React + TypeScript** on the front end and **Python** for data and AI
- 🔒 Fond of **local-first** design: your data stays in your browser or on your device
- 📈 Exploring **data analysis** and **retrieval-augmented generation**

---

## 🚀 Featured projects

| Project | What it does | Stack |
| :-- | :-- | :-- |
| 💸 [**LedgerX**](https://github.com/akshat-2337/ledgerx) | Local-first personal finance tracker with no login or backend | `React` `TypeScript` `IndexedDB` |
| 📷 [**PixelBase**](https://github.com/akshat-2337/PixelBase) · [live](https://pixelbase-phi.vercel.app) | Browser-only EXIF analytics platform for photographers | `React` `TypeScript` `Vite` `Recharts` |
| 🧠 [**RAG Assistant**](https://github.com/akshat-2337/rag-assistant) | Chat with your PDFs, fully offline, with page-level citations | `Python` `LangChain` `ChromaDB` `Ollama` |
| 📉 [**TSLA vs GME Dashboard**](https://github.com/akshat-2337/TSLA-vs-GME-stock-analysis-dashboard) | Compares Tesla and GameStop stock price and revenue | `Python` `yfinance` `pandas` `matplotlib` |
| 🎞️ [**VRM Clicks Portfolio**](https://github.com/akshat-2337/vrm.clicks-portfolio) · [live](https://vrmclicks-portfolio.vercel.app) | Photography portfolio website, deployed on Vercel | `HTML` `CSS` `Vercel` |

---

### 💸 LedgerX
> A personal finance manager that never leaves your browser.

- Dashboard with balance and monthly category cards (Food, Travel, Miscellaneous)
- Add, edit and delete transactions, persisted in **IndexedDB** with multi-tab sync
- Export to **CSV** and **Excel (.xlsx)**
- Light/dark theme, opening balance, INR/USD currency
- Backed by an automated test suite

**Tech:** `React` · `TypeScript` · `IndexedDB` · `exceljs` · `CSS`

### 📷 PixelBase
> EXIF analytics for photographers. Photos are never uploaded.

- Reads metadata in a **web worker**, so the UI stays responsive on large libraries
- Supports JPEG, HEIC, TIFF, CR2, CR3, NEF, ARW and DNG, including a custom Canon CR3 parser
- Summary cards, histograms and filters (camera, lens, date, focal length)
- Deterministic insights, CSV/JSON export and IndexedDB persistence
- Tested with a 5,000+ file stress import

**Tech:** `React 18` · `TypeScript` · `Vite` · `Zustand` · `Recharts` · `exifr` · `Tailwind CSS` · `Vitest` · `Playwright`

### 🧠 RAG Assistant
> Ask questions about your documents with no cloud and no API keys.

- PDFs are chunked (1000 / 200 overlap), embedded and indexed once into a persistent vector store
- Answers are restricted to retrieved context and **cite file and page**
- Runs fully locally through a CLI, with temperature 0 for grounded output

**Tech:** `Python` · `LangChain` · `HuggingFace all-MiniLM-L6-v2` · `ChromaDB` · `Ollama (llama3.2)` · `uv`

### 📉 TSLA vs GME Dashboard
> A side-by-side look at two famously volatile stocks.

- Pulls historical stock prices and revenue data
- Visualises price trends and revenue for Tesla and GameStop together

**Tech:** `Python` · `yfinance` · `pandas` · `matplotlib` · `Web scraping`

### 🎞️ VRM Clicks Portfolio
> A clean, image-focused portfolio for photography work.

- Static, fast-loading site deployed on **Vercel**
- Built with plain `HTML` and `CSS`

---

## 🛠️ Tech stack

<div align="center">

**Frontend**

![React](https://img.shields.io/badge/React-0B1220?style=for-the-badge&logo=react&logoColor=14B8A6)
![TypeScript](https://img.shields.io/badge/TypeScript-0B1220?style=for-the-badge&logo=typescript&logoColor=14B8A6)
![Vite](https://img.shields.io/badge/Vite-0B1220?style=for-the-badge&logo=vite&logoColor=F59E0B)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0B1220?style=for-the-badge&logo=tailwindcss&logoColor=14B8A6)
![HTML5](https://img.shields.io/badge/HTML5-0B1220?style=for-the-badge&logo=html5&logoColor=F59E0B)
![CSS3](https://img.shields.io/badge/CSS3-0B1220?style=for-the-badge&logo=css3&logoColor=14B8A6)

**Python, Data and AI**

![Python](https://img.shields.io/badge/Python-0B1220?style=for-the-badge&logo=python&logoColor=F59E0B)
![LangChain](https://img.shields.io/badge/LangChain-0B1220?style=for-the-badge&logo=langchain&logoColor=14B8A6)
![Ollama](https://img.shields.io/badge/Ollama-0B1220?style=for-the-badge&logo=ollama&logoColor=F59E0B)
![ChromaDB](https://img.shields.io/badge/ChromaDB-0B1220?style=for-the-badge&logoColor=14B8A6)
![Pandas](https://img.shields.io/badge/pandas-0B1220?style=for-the-badge&logo=pandas&logoColor=14B8A6)

**Testing and Deployment**

![Vitest](https://img.shields.io/badge/Vitest-0B1220?style=for-the-badge&logo=vitest&logoColor=F59E0B)
![Playwright](https://img.shields.io/badge/Playwright-0B1220?style=for-the-badge&logo=playwright&logoColor=14B8A6)
![Vercel](https://img.shields.io/badge/Vercel-0B1220?style=for-the-badge&logo=vercel&logoColor=ffffff)

</div>

---

## 📊 GitHub stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=akshat-2337&show_icons=true&hide_border=true&bg_color=0B1220&title_color=14B8A6&icon_color=F59E0B&text_color=D1D5DB" alt="GitHub stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=akshat-2337&layout=compact&hide_border=true&bg_color=0B1220&title_color=14B8A6&text_color=D1D5DB" alt="Top languages"/>

</div>

---

## 🤝 Let's connect

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-akshat--2337-0B1220?style=for-the-badge&logo=github&logoColor=14B8A6)](https://github.com/akshat-2337)

<img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:F59E0B,100:0F766E&section=footer" alt="footer" width="100%"/>

</div>
