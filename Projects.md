# No CC (`NO-CC`)

## 1. What Problem Does It Solve?
YouTube turns captions/subtitles on automatically in many situations (videos, Shorts, reels, hover previews on the home feed), and YouTube's built-in CC toggle often doesn't persist reliably across sessions, tabs, or Shorts.
**No CC** (~8 KB) automatically disables YouTube captions/subtitles, replaces YouTube's default CC button with a persistent **No CC** button, and remembers your preference across tabs, reloads, and sessions—with zero tracking or external requests.

---

## 2. How the Extension Is Structured
In [manifest.json](file:///home/siakshit/Startups/NO-CC/manifest.json):
- **`popup.html` + `popup.js`**: The small UI when you click the extension icon in the toolbar. Lets you toggle No CC ON/OFF and saves the state to `chrome.storage`.
- **`content.js`**: Injected directly into `*://*.youtube.com/*` at `document_end`. It runs in the context of the YouTube page's DOM, detects video players/caption elements, turns off captions, and injects/replaces the CC button.
- **`background.js`**: Runs as a **Service Worker** (in Manifest V3). Handles background events, lifecycle, alarms, or messaging between the popup and content scripts.

---

## 3. What Is `manifest.json`?
`manifest.json` is the **entry-point configuration file** for any browser extension. The browser reads it first to know:
- **Identity:** `name`, `short_name`, `version` (`2.2.0`), `description`, `icons`.
- **UI:** `action.default_popup` (`popup.html`).
- **Background:** `background.service_worker` (`background.js`).
- **Permissions:** What browser APIs the extension is allowed to use (`scripting`, `storage`, `alarms`).
- **Host Permissions:** Which websites it can access (`*://*.youtube.com/*`).
- **Content Scripts:** Which JS files to inject into matching URLs and when (`run_at: "document_end"`).

---

## 4. Manifest V2 vs. Manifest V3 (In Depth)
You used **Manifest V3** for Chrome & Edge (`chrome/`, `edge/`) and **Manifest V2 + Gecko** for Firefox (`firefox/`).

| Feature | Manifest V2 (MV2) | Manifest V3 (MV3) |
| :--- | :--- | :--- |
| **Background execution** | **Persistent Background Page** (a hidden HTML/JS page that stays alive in memory). | **Service Worker** (`background.js`) — event-driven, wakes up on events and terminates when idle to save RAM/battery. |
| **Permissions** | `permissions` mixed both API permissions and URLs. | Separated into **`permissions`** (APIs like `storage`, `scripting`, `alarms`) and **`host_permissions`** (`*://*.youtube.com/*`). |
| **Toolbar button** | `browser_action` or `page_action`. | Unified under **`action`**. |
| **Code execution / Security** | Allowed `eval()` and remotely hosted code in some cases. | **Strict CSP**: No remote code execution, no `eval()`. All JS must be bundled inside the extension package. |
| **Script injection** | `chrome.tabs.executeScript()` | `chrome.scripting.executeScript()` (requires `"scripting"` permission). |

**Why Firefox still uses MV2 in your repo:**
Firefox supports MV3, but MV2 + Gecko metadata (`browser_specific_settings`) is still widely supported on Firefox Add-ons and avoids MV3 service-worker quirks in older Firefox builds.

---

## 5. What Is `MutationObserver` (and Why You Used It)?
### The Problem with YouTube
YouTube is a **Single Page Application (SPA)**. When you click a new video, scroll Shorts, or hover over a thumbnail on the home page:
- The browser **does not** do a full page reload.
- Instead, YouTube's JavaScript dynamically adds/removes/updates DOM elements (like `<video>`, `.ytp-subtitles-button`, caption containers).
- A normal `window.onload` or one-time script would only run once and miss all future videos.

### What `MutationObserver` Does
`MutationObserver` is a native browser Web API that **watches a target DOM node** (e.g., `document.body` or the player container) and fires a callback whenever:
- Child elements are added or removed (`childList: true`)
- Descendants change (`subtree: true`)
- Attributes change (`attributes: true`)

### Why Not `setInterval` (Polling)?
- **`setInterval` (polling)** runs blindly every X milliseconds even when nothing is happening, wasting CPU and battery.
- **`MutationObserver`** is **event-driven**—it only runs when the DOM actually changes.

### Why Debounce + Throttle?
YouTube's DOM mutates **hundreds of times per second** during page loads, comments scrolling, or player animations.
- **Debouncing:** Waits until DOM mutations settle for a short window (e.g., 100–200ms) before running the caption-check logic.
- **Throttling:** Ensures the handler runs at most once every X ms during continuous mutations.
- **Result:** Zero noticeable performance hit on YouTube.

---

## 6. Quick Interview Q&A (Ready-to-Speak)
1. **Why did you need `"storage"` permission?**
   > To persist the user's ON/OFF preference across tabs, browser restarts, and page reloads using `chrome.storage`.
2. **Why `"run_at": "document_end"`?**
   > It runs right after the DOM is parsed (before all images/subresources finish loading), so `content.js` can attach the `MutationObserver` early without blocking initial HTML parsing.
3. **What's the biggest difference between MV2 and MV3?**
   > MV3 replaces persistent background pages with event-driven Service Workers, splits `host_permissions` from API `permissions`, and bans remotely hosted code for security.


# Si4k Search (`search.si4k.online`)

## 1. What Problem Does It Solve?
**Kiwix** lets you host offline **ZIM archives** (Wikipedia, wikiHow, iFixit, Stack Overflow, ArchWiki, etc.), but large offline collections have hundreds of separate ZIM files. Normally, a user has to search **one ZIM at a time**.
**Si4k Search** is a unified, offline-first search engine that searches **across all relevant ZIM sources simultaneously**, ranks and interleaves the results, and streams them to the browser in real time—with zero cloud dependencies.

---

## 2. Tech Stack ([package.json](file:///home/siakshit/Startups/search.si4k.online/package.json))
- **Frontend:** React 18, TypeScript, Vite, Lucide icons, inline SVGs, system font stack (zero external CDNs/fonts so it works 100% offline).
- **Backend:** Node.js, Express, TypeScript (`tsx` in dev, `tsc` for prod build), `cheerio` (HTML parsing/scraping Kiwix responses).
- **Deployment:** Docker, Docker Compose (runs Si4k Search + Kiwix Server), or standalone Node.js / `systemd` daemon.

---

## 3. Core Architecture & Concepts (Know These Cold)

### A. What is a ZIM file & Kiwix?
- **ZIM (Zeno IMproved):** A highly compressed, open-source archive format used to store entire websites (like Wikipedia or Stack Overflow) for offline use.
- **Kiwix:** The server/reader that serves ZIM files over HTTP. Si4k Search sits in front of Kiwix as a smart orchestrator.

### B. Two-Wave Priority Search Model
Instead of searching every ZIM blindly in random order:
1. **Query / Intent Classification:** Inspects the user's query (plus `@` ZIM mentions or `#` category tags like `#linux`, `#programming`).
2. **Wave 1 (Priority Sources):** Searches high-relevance ZIMs first (e.g., ArchWiki for Linux queries, Stack Overflow for coding queries).
3. **Wave 2 (Remaining Sources):** Continues searching the remaining eligible ZIMs until the full library is traversed or the user cancels.
*Key principle:* **Priority determines search order, never search scope**—it never drops results early.

### C. Progressive SSE (Server-Sent Events) Streaming
- **What is SSE?** A standard HTTP protocol (`text/event-stream`) where the server keeps a single HTTP connection open and pushes updates to the client in real time (one-way: server → client, simpler than WebSockets).
- **Why SSE here?** Searching dozens of ZIMs takes time. Instead of making the user wait for *all* ZIMs to finish, Si4k streams result batches over SSE as each ZIM source completes, updating the UI live.

### D. Multi-ZIM Result Mixing & Ranking
- When multiple ZIMs return results, the **Result Mixer** interleaves and re-ranks articles using:
  - Keyword frequency
  - Category match (`categoryLogic.ts`)
  - Source priority

### E. LRU Search Cache
- **LRU (Least Recently Used) Cache:** Stores recent search results in memory up to `SEARCH_CACHE_MAX_ENTRIES` with a TTL (`SEARCH_CACHE_TTL_SECONDS`).
- **Important detail:** Only **complete** search sessions enter the cache—never partial/cancelled ones—so cached results are always accurate.

### F. Concurrency Valve & `AbortSignal`
Designed for modest home servers (e.g., older Intel i5):
- **Queue-backed concurrency limits:** `SEARCH_MAX_CONCURRENT=2` (max simultaneous searches) and `SEARCH_MAX_ZIM_WORKERS=4` (max parallel ZIM queries).
- **`AbortSignal` propagation:** If the user closes the tab or starts a new search, `AbortSignal` immediately cancels in-flight worker HTTP fetches to Kiwix so the server doesn't waste CPU.

---

## 4. Quick Interview Q&A
1. **Why SSE instead of WebSockets?**
   > Search results only flow one way (server to client) per query. SSE works over standard HTTP, reconnects automatically, and has much lower overhead than WebSockets.
2. **How do you prevent a slow ZIM or user spam from crashing the server?**
   > Queue-backed concurrency limits (`SEARCH_MAX_CONCURRENT`, `SEARCH_MAX_ZIM_WORKERS`), per-request timeouts (`SEARCH_REQUEST_TIMEOUT_MS=10000`), and `AbortSignal` cancellation when clients disconnect.
3. **Why `cheerio`?**
   > Kiwix returns HTML/XML search responses; `cheerio` parses them fast on the server using a jQuery-like API without spinning up a headless browser.
Ran command: List Data_Analyst_App directory (`ls -la /home/siakshit/Startups/Data_Analyst_App/`)
Viewed requirements.txt:1-20
Viewed README.md:1-100

Here are your in-depth **Self Notes** for the **AI-Based Exploratory Data Analysis (EDA) Engine** (`/home/siakshit/Startups/Data_Analyst_App/`).

---

# AI-Based EDA Engine (`Data_Analyst_App`)

## 1. What Problem Does It Solve?
Normally, if you want an LLM to analyze a large CSV, Excel file, or database, you can't just paste 100,000 rows into the prompt—it hits token limits, costs a lot, and the LLM will hallucinate math/aggregations.
**Data_Analyst_App** lets users ask **natural language questions** about their data (files or live databases) and get **deterministic, accurate analytics and charts (`@plot`)** via both a **Flask Web UI** ([app.py](file:///home/siakshit/Startups/Data_Analyst_App/app.py)) and a **Rich CLI** ([geminidb.py](file:///home/siakshit/Startups/Data_Analyst_App/geminidb.py)).

---

## 2. Tech Stack ([requirements.txt](file:///home/siakshit/Startups/Data_Analyst_App/requirements.txt))
- **Backend / Web:** Python, Flask, `flask-cors`, `python-dotenv`
- **Data & ML:** `pandas`, `numpy`, `pyarrow` (Parquet/Feather), `openpyxl`/`xlrd` (Excel), `h5py` (HDF5)
- **Visualization:** `matplotlib`, `seaborn`, `plotly`, `kaleido`
- **Databases:** `sqlalchemy`, `psycopg2-binary` (PostgreSQL), `pymysql` (MySQL), `sqlite3`, `pymongo` (MongoDB) via [database_connector.py](file:///home/siakshit/Startups/Data_Analyst_App/database_connector.py)
- **AI / LLM:** Gemini 2.0 Flash / Groq API
- **CLI:** `rich` (formatted console tables & colored output)

---

## 3. Core Architecture & Concepts (Know These Cold)

### A. How You Cut LLM Token Consumption by 95%+
Instead of sending the entire dataset to the LLM:
1. **Extract metadata only:** Send only the **dataset schema** (column names + data types) and the **top-5 sample rows** (`df.head(5)`).
2. **Code generation, not data processing:** The LLM generates **Python/Pandas code** (or SQL/query logic) to answer the user's question.
3. **Deterministic server-side execution:** Your backend runs that generated Pandas code locally against the full DataFrame in memory.
- **Result:** Token usage stays constant (tiny) regardless of whether the file has 500 rows or 500,000 rows, and all math/aggregations are 100% deterministic (no LLM arithmetic hallucinations).

### B. Safety Checks on LLM-Generated Code
Running LLM-generated Python (`exec` / `eval`) on a server is dangerous if unchecked (e.g., `os.system("rm -rf /")` or reading `.env`).
- **Built-in safety checks** validate/block unsafe imports, file-system writes, shell commands, or network calls before executing the generated Pandas code.

### C. Multi-Format & Database Support
- **Files:** `.csv`, `.xlsx`/`.xls`, `.json`, `.parquet`, `.tsv`, `.feather`, `.pkl`, `.h5`/`.hdf5`
- **Databases:** MySQL, PostgreSQL, SQLite (via SQLAlchemy) and MongoDB (via PyMongo), with saved connection configs.

### D. Visualization (`@plot`)
- Users can prefix or trigger chart generation with `@plot`, and the backend generates plots using `matplotlib` / `seaborn` / `plotly` (`kaleido` for static image export) and renders them in the web UI.

---

## 4. Quick Interview Q&A
1. **Why not just use an LLM directly on the CSV?**
   > Context-window limits, high token cost, and LLMs are bad at exact arithmetic/aggregations. Sending only schema + 5 sample rows and executing generated Pandas code server-side solves all three.
2. **What's the biggest security risk with this architecture?**
   > Arbitrary code execution from LLM-generated Python. You mitigate it with static safety checks/AST or keyword filtering to block dangerous modules (`os`, `subprocess`, `sys`, file writes) before execution.
3. **Why SQLAlchemy?**
   > It gives a unified interface across PostgreSQL, MySQL, and SQLite so you don't have to rewrite connection/query logic for each SQL dialect.


---

# Si4k AI (`si4k.online/ai`)

## 1. What Problem Does It Solve?
Standard portfolio chatbots just return plain text walls. **Si4k AI** is a production, portfolio-grounded **RAG (Retrieval-Augmented Generation) assistant** and **4-mode Generative UI suite** built into `si4k.online`. Instead of only outputting raw text, it deterministically parses structured Markdown into interactive UI components—**P0–P3 priority checklists**, **time-blocked schedules**, and **focus workflows**—while maintaining zero-downtime inference via an automated **Groq-to-Gemini failover router**.

---

## 2. Tech Stack (`/home/siakshit/Startups/si4k.me/`)
- **Framework & Language:** Next.js (App Router), React, TypeScript
- **Styling & UI:** Tailwind CSS, Shadcn UI / Radix UI primitives, Framer Motion, Lucide Icons
- **Backend / API:** Next.js Route Handlers (`app/api/chat`), MongoDB (`mongoose`), JWT (`jsonwebtoken`) & `bcryptjs`
- **AI & LLM Engineering:** Groq API (primary, low-latency), Google Gemini API (failover), RAG (portfolio-grounded context), Deterministic Markdown-to-UI Parser

---

## 3. Core Architecture & Concepts (Know These Cold)

### A. Fault-Tolerant Groq-to-Gemini Failover Router
- **Primary (`Groq API`):** Used first for ultra-low-latency inference.
- **Fallback (`Gemini API`):** If Groq hits rate limits (HTTP 429 / quota exhaustion) or fails, the router automatically reroutes the request to Gemini API without dropping the user's session.
- **Result:** Zero-downtime inference even under free-tier or burst rate limits.

### B. Portfolio-Grounded RAG (Retrieval-Augmented Generation)
- Instead of letting the LLM hallucinate about your skills, projects, or experience, the prompt is grounded with retrieved context from your portfolio data (projects, tech stack, experience).
- Keeps answers accurate, concise, and verifiable.

### C. Deterministic Markdown-to-UI Parsing (4-Mode Generative UI)
- Rather than relying on brittle, unpredictable JSON tool-calling for every UI widget, the model outputs structured Markdown conventions that a **deterministic parser** converts into interactive React components:
  - **P0–P3 Priority Checklists** (interactive task items)
  - **Time-Blocked Schedules** (structured daily/session blocks)
  - **Focus Workflows** (step-by-step execution modes)
  - **Standard Conversational / Portfolio Q&A**

---

## 4. Quick Interview Q&A
1. **Why use Groq first and Gemini as fallback?**
   > Groq provides extremely fast token generation (low latency) for real-time chat UX, while Gemini acts as a reliable fallback when Groq hits rate/quota limits—giving both speed and high availability.
2. **Why deterministic Markdown-to-UI parsing instead of raw `eval` or arbitrary HTML?**
   > It's safe (no XSS or arbitrary code execution), predictable, and degrades gracefully—even if a section is partially streamed, valid Markdown still renders cleanly.
3. **How do you prevent the AI from hallucinating about your resume/projects?**
   > By grounding the system prompt with retrieved portfolio context (RAG) and instructing the model to only cite verified project/experience details.