# Knowbeforebuy — AI-Powered Chrome Extension for E-Commerce

A Chrome Extension that injects an AI chatbot into Indian e-commerce product pages (Amazon, Flipkart, Nykaa, Myntra), scrapes the product data using headless Chrome on the backend, and answers buyer questions using the Groq LLM API.

---

## How It Works

1. **Content Script** — Injected automatically when you visit a supported e-commerce site. Creates a floating chat button in the corner of the page.
2. **Scraping** — When you open the chat, the backend scrapes the current product URL using headless Selenium, extracts product title, price, rating, and reviews, and caches them.
3. **AI Analysis** — Your question and the scraped product context are sent to the Groq API (LLaMA 3 70B), which returns structured, emoji-formatted answers.
4. **Chat Interface** — Replies are rendered with Markdown parsing — bold text, bullet lists, and comparison tables are all displayed inline.

---

## Architecture

```
Browser
│
├── popup/popup.html + popup.js
│     └── Shows extension status — active/inactive on current tab
│
├── content/content.js + content.css
│     └── Injected into supported pages
│         ├── Floating chat button (fixed, bottom-right)
│         ├── Chat window UI (420×560px, dark theme)
│         ├── DOM scraping (per-platform CSS selectors)
│         └── fetch() calls to localhost:5000
│
└── background/background.js
      └── Service Worker — relays messages between content script
          and backend, caches analyzed content in chrome.storage.local

Backend (Python / Flask)
│
├── app.py          — Flask server with /analyze and /chat routes
├── scraper.py      — Headless Selenium scraper + BeautifulSoup cleaner
└── analyzer.py     — Groq API client (LLaMA 3 70B)
```

---

## Project Structure

```
ChromeExtesnion/
├── backend/
│   ├── app.py          # Flask REST API (port 5000)
│   ├── scraper.py      # Selenium + BeautifulSoup scraper
│   ├── analyzer.py     # Groq LLM integration
│   └── .env            # GROQ_API_KEY goes here (not committed)
│
└── knowbeforebuy-extention/
    ├── manifest.json
    ├── popup/
    │   ├── popup.html
    │   └── popup.js
    ├── content/
    │   ├── content.js
    │   └── content.css
    ├── background/
    │   └── background.js
    └── icons/
        ├── icon16.png
        ├── icon48.png
        └── icon128.png
```

---

## Setup & Installation

### 1. Backend

```bash
cd backend

# Install dependencies
pip install flask flask-cors selenium beautifulsoup4 requests python-dotenv

# Add your Groq API key
echo "GROQ_API_KEY=your_key_here" > .env

# Run the server
python app.py
```

The server runs on `http://localhost:5000`.

> **Requirement:** Google Chrome and ChromeDriver must be installed and on your PATH. On Linux you can also set `CHROME_BIN` in `.env` to point to your Chrome binary.

### 2. Chrome Extension

1. Open Chrome and go to `chrome://extensions`
2. Enable **Developer Mode** (top-right toggle)
3. Click **Load unpacked**
4. Select the `knowbeforebuy-extention/` folder
5. The extension icon appears in your toolbar

---

## API Endpoints

### `POST /analyze`

Scrapes the product page and caches its content.

**Request:**
```json
{ "url": "https://www.amazon.in/dp/..." }
```

**Response:**
```json
{
  "success": true,
  "content": "PRODUCT TITLE: ...\nPRICE: ...\n...",
  "message": "Page analyzed successfully"
}
```

### `POST /chat`

Answers a question about the cached product.

**Request:**
```json
{
  "url": "https://www.amazon.in/dp/...",
  "message": "Is this good for oily skin?"
}
```

**Response:**
```json
{
  "success": true,
  "reply": "✅ Yes, this product is suitable for oily skin because..."
}
```

---

## Supported Sites

| Site | Domain | Platform-specific selectors |
|------|--------|-----------------------------|
| Amazon India | amazon.in | `#productTitle`, `.a-price-whole`, `.a-icon-alt` |
| Flipkart | flipkart.com | `._35KyD6`, `._1_WHN1`, `._2d4LTz` |
| Nykaa | nykaa.com | `.product-title`, `.product-price`, `.rating-value` |
| Myntra | myntra.com | `.pdp-name`, `.pdp-price`, `.index-overallRating` |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Extension | JavaScript (MV3), HTML, CSS |
| Backend | Python 3, Flask, Flask-CORS |
| Scraping | Selenium (headless Chrome), BeautifulSoup4 |
| AI / LLM | Groq API — LLaMA 3 70B (`llama3-70b-8192`) |
| Storage | `chrome.storage.local` (per-URL content cache) |

---

## Known Limitations

- The backend must be running locally at `http://localhost:5000` — the extension does not work without it.
- Groq API key is required and must be kept in `.env` (never commit this).
- Selectors are hardcoded per platform and may break if the site updates its HTML structure.
- The extension only supports Indian domains (e.g. `amazon.in`, not `amazon.com`).
- Padding zeros at end of scraped content are trimmed to 15,000 characters to stay within LLM token limits.

---

## Environment Variables

```
GROQ_API_KEY=your_groq_api_key_here
CHROME_BIN=/path/to/chrome   # optional, for non-standard installs
```

---

## Permissions (manifest.json)

| Permission | Reason |
|-----------|--------|
| `activeTab` | Read the URL of the current tab for domain detection |
| `storage` | Cache analyzed product content per URL |
| `scripting` | Inject content scripts into supported pages |
| `host_permissions` | Required for content script injection and fetch() to localhost |
