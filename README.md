<div align="center">

<img src="assets/hero.svg" alt="Terminal intro: Akshat Verma, a curious CS student who loves building things" width="100%"/>

<br/>

<a href="#-the-lab"><img src="https://img.shields.io/badge/%E2%96%B6%20the%20lab-0A1631?style=for-the-badge&logoColor=D1FF05&labelColor=0A1631" alt="The lab"/></a>
<a href="#-loadout"><img src="https://img.shields.io/badge/%E2%96%B6%20loadout-0A1631?style=for-the-badge" alt="Loadout"/></a>
<a href="#-choose-your-path"><img src="https://img.shields.io/badge/%E2%96%B6%20choose%20your%20path-0A1631?style=for-the-badge" alt="Choose your path"/></a>
<a href="#-telemetry"><img src="https://img.shields.io/badge/%E2%96%B6%20telemetry-0A1631?style=for-the-badge" alt="Telemetry"/></a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=akshat-2337&label=YOU%20ARE%20VISITOR%20NO.&color=F8FAFC&style=for-the-badge&abbreviated=false" alt="Visitor counter"/>

</div>

<br/>

## ⚡ Boot log

```diff
+ loaded: curiosity.exe (always running)
+ loaded: "how does that work?" -> "let me build one"
+ loaded: shipped > perfect (but always tested)
+ loaded: learn by building, break things, rebuild better
- rejected: tutorials that never become projects
- rejected: "I will build it someday"
```

<br/>

## 🧪 The Lab

<div align="center">

<a href="https://github.com/akshat-2337/ledgerx"><img src="assets/cards/ledgerx.svg" width="49%" alt="LedgerX: local-first personal finance tracker"/></a>
<a href="https://pixelbase-phi.vercel.app"><img src="assets/cards/pixelbase.svg" width="49%" alt="PixelBase: EXIF analytics for photographers"/></a>
<a href="https://github.com/akshat-2337/rag-assistant"><img src="assets/cards/rag-assistant.svg" width="49%" alt="RAG Assistant: chat with your PDFs offline"/></a>
<a href="https://github.com/akshat-2337/TSLA-vs-GME-stock-analysis-dashboard"><img src="assets/cards/tsla-vs-gme.svg" width="49%" alt="TSLA vs GME stock analysis dashboard"/></a>
<a href="https://vrmclicks-portfolio.vercel.app"><img src="assets/cards/vrm-clicks.svg" width="49%" alt="VRM Clicks photography portfolio"/></a>

<sub>🟢 <b>Live now:</b> <a href="https://pixelbase-phi.vercel.app">PixelBase</a> · <a href="https://vrmclicks-portfolio.vercel.app">VRM Clicks</a> &nbsp;|&nbsp; click any card to open it</sub>

</div>

<details>
<summary><b>🔬 Open the lab notes</b> <sub>(what's actually inside each build)</sub></summary>

<br/>

| Build | Highlights | Stack |
| :-- | :-- | :-- |
| 💸 [**LedgerX**](https://github.com/akshat-2337/ledgerx) | Balance and monthly category cards · IndexedDB with multi-tab sync · CSV + Excel export · INR/USD · light/dark · automated test suite | React · TypeScript · IndexedDB · exceljs |
| 📷 [**PixelBase**](https://github.com/akshat-2337/PixelBase) | EXIF parsed in a web worker · JPEG, HEIC, TIFF, CR2, CR3, NEF, ARW, DNG · custom Canon CR3 parser · histograms + filters · CSV/JSON export · 5,000+ file stress test | React 18 · TypeScript · Vite · Zustand · Recharts · exifr · Tailwind · Vitest · Playwright |
| 🧠 [**RAG Assistant**](https://github.com/akshat-2337/rag-assistant) | PDFs chunked and indexed once · answers limited to retrieved context · file + page citations · temperature 0 · runs from the CLI | Python · LangChain · MiniLM embeddings · ChromaDB · Ollama (llama3.2) · uv |
| 📉 [**TSLA vs GME**](https://github.com/akshat-2337/TSLA-vs-GME-stock-analysis-dashboard) | Historical price and revenue data · side-by-side trend visualisation | Python · yfinance · pandas · matplotlib |
| 🎞️ [**VRM Clicks**](https://github.com/akshat-2337/vrm.clicks-portfolio) | Image-first photography portfolio · static and fast | HTML · CSS · Vercel |

</details>

<br/>

## 🎒 Loadout

<div align="center">

<img src="https://skillicons.dev/icons?i=react,ts,vite,tailwind,html,css,python,vercel&theme=dark&perline=8" alt="React, TypeScript, Vite, Tailwind, HTML, CSS, Python, Vercel"/>

</div>

```yaml
akshat:
  frontend:  [React, TypeScript, Vite, Tailwind CSS, HTML, CSS]
  state:     [Zustand, IndexedDB]
  data:      [Python, pandas, yfinance, matplotlib, Recharts]
  ai:        [LangChain, ChromaDB, Ollama, HuggingFace embeddings]
  testing:   [Vitest, Playwright]
  shipping:  [Vercel, uv]
```

<br/>

## 🧭 Choose your path

<details>
<summary><b>🧑‍💼 I'm a recruiter. Give me the 20-second version.</b></summary>

<br/>

- **Who:** Computer science student building real, deployed products
- **Front end:** React + TypeScript apps with state management, charts, web workers and offline storage
- **Data and AI:** Python data analysis and a fully local retrieval-augmented generation pipeline
- **Quality:** Projects ship with automated tests (Vitest, Playwright) and live deployments on Vercel
- **Proof:** Try [PixelBase](https://pixelbase-phi.vercel.app) in your browser right now

</details>

<details>
<summary><b>🧑‍💻 I'm a developer. Show me how something works.</b></summary>

<br/>

**RAG Assistant:** how a question becomes a cited answer, without touching the internet

```mermaid
flowchart LR
  A[📄 PDFs] --> B[✂️ Split<br/>1000 / 200 overlap]
  B --> C[🧬 MiniLM<br/>embeddings]
  C --> D[(ChromaDB)]
  Q[❓ Your question] --> D
  D -->|relevant chunks| E[🦙 llama3.2<br/>via Ollama]
  E --> F[✅ Answer + file/page citation]
  classDef green fill:#5C7000,stroke:#D1FF05,color:#fff
  classDef navy fill:#1D3557,stroke:#F8FAFC,color:#fff
  class A,B,C,D green
  class Q,E,F navy
```

**PixelBase:** how 5,000 photos get analysed without freezing the tab

```mermaid
flowchart LR
  P[🖼️ Photos] --> W[⚙️ Web Worker<br/>exifr + CR3 parser]
  W --> S[🗂️ Zustand store]
  S --> UI[📊 Recharts dashboards]
  S <--> I[(IndexedDB)]
  classDef green fill:#5C7000,stroke:#D1FF05,color:#fff
  classDef navy fill:#1D3557,stroke:#F8FAFC,color:#fff
  class P,W green
  class S,UI,I navy
```

</details>

<details>
<summary><b>🕹️ I'm just here to click things.</b></summary>

<br/>

```
>>> ACHIEVEMENT UNLOCKED: "Curious Explorer" 🏆
>>> You opened the button nobody opens.
>>> Reward: +10 XP
>>> Next quest: star a repo you liked ⭐
```

</details>

<br/>

## 📡 Telemetry

<div align="center">

<img src="https://streak-stats.demolab.com?user=akshat-2337&background=0A1631&border=D1FF05&stroke=1F3466&ring=F8FAFC&fire=F8FAFC&currStreakNum=F1F5F9&sideNums=F1F5F9&currStreakLabel=D1FF05&sideLabels=94A3B8&dates=64748B&border_radius=16" alt="GitHub streak" width="49%"/>

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=akshat-2337&bg_color=0A1631&color=94A3B8&line=D1FF05&point=F8FAFC&area=true&area_color=D1FF05&title_color=F1F5F9&hide_border=true&radius=16" alt="Contribution activity graph" width="100%"/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/akshat-2337/akshat-2337/output/snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/akshat-2337/akshat-2337/output/snake-light.svg"/>
  <img alt="Contribution snake eating my commit graph" src="https://raw.githubusercontent.com/akshat-2337/akshat-2337/output/snake-dark.svg" width="100%"/>
</picture>

</div>

<br/>

<div align="center">

<a href="https://github.com/akshat-2337"><img src="https://img.shields.io/badge/follow-akshat--2337-0A1631?style=for-the-badge&logo=github&logoColor=D1FF05" alt="Follow on GitHub"/></a>
<a href="https://github.com/akshat-2337?tab=repositories"><img src="https://img.shields.io/badge/%E2%AD%90%20star%20a%20repo-F8FAFC?style=for-the-badge&labelColor=0A1631" alt="Star a repo"/></a>

<img src="assets/footer.svg" alt="End of transmission" width="100%"/>

</div>
