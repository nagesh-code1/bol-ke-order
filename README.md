# Bol Ke Order

**Voice-first ordering for India's kirana shops.** A customer sends a voice note in Hindi, Hinglish, Kannada,
Tamil or English, or taps items from photos. The shop owner gets a priced order slip from their own rate list,
approves it with one tap, and the customer hears a reply in their own language. Udhaar (credit) goes into a
digital khata automatically.

Built for the Scaler × Wispr Flow hackathon "India Runs on Voice" (Small business track).

🌐 **Live demo:** https://bol-ke-order-9vwk.onrender.com
- 🏪 Shop dashboard: https://bol-ke-order-9vwk.onrender.com/
- 📱 Customer app: https://bol-ke-order-9vwk.onrender.com/order (tap the mic, upload a recording, or tap items)
- 🌐 Landing page: https://bol-ke-order-9vwk.onrender.com/welcome

> Free hosting: if nobody has used it for a while, the first page load can take about a minute to wake up.
> Open the customer app and the shop dashboard side by side to see an order go from voice to approval.

📄 **Showcase:** [features, expected vs achieved results, measured numbers and bugs fixed](docs/Bol_Ke_Order_Features_Expected_vs_Achieved.pdf) (PDF, 6 pages).

## What it does

**Orders from every channel land in one dashboard**, each labelled with where it came from:
📱 app voice · 📁 uploaded recording · 🏪 shop-recorded (counter or phone call) · 👆 photo taps · ⌨️ typed.

| For the customer (`/order`) | For the shop owner (`/`) |
|---|---|
| Tap the mic and speak the order, with a language picker | Order slips with items, prices, total, delivery time and credit |
| **Upload an existing voice recording** (e.g. a WhatsApp voice note) | **Take an order at the counter or on a call**: speak it, or upload a recording |
| Or tap items from a photo grid with − / + and a cart | Answer questions, approve swaps, or **Add & use** an unlisted item |
| Answer the shop's question by tapping a photo ("Fortune or Saffola?") | Accept & reply: a voice reply in the customer's language |
| "Same as my usual list" | Packing checklist (saved), Packed → Delivered |
| **My khata**: balance and recent entries | **Digital khata**: balances, **record payments**, full history per customer |
| Hears the shop's reply | Stock & prices, 📷 item photos, 🔊 spoken daily summary (Hindi, Kannada, English) |

Recordings are only processed when the user uploads them; nothing listens to or records calls in the background.

### Live demo notes

The public demo runs on Render's free plan with demo customers and a demo rate list. It sleeps when idle, so
the first visit can take about a minute to wake up. Each visitor can make a limited number of AI/voice requests
per hour, and the demo data resets whenever the server restarts.

### Planned

- An AI phone line customers can call (needs a paid business phone number)
- WhatsApp Business connection, login for multiple shops, udhaar payment reminders

Plus a landing page at `/welcome`. Both apps install on a phone as a home-screen app (PWA).

## Rules the code enforces

- The AI only reads the customer's words. **Prices, items and money always come from the shop's rate list.**
- Vague words ("woh wala tel") use the customer's last order, or become a question. Nothing is guessed.
- Nothing reaches the customer until the owner taps **Ask customer** or **Accept & reply**.
- Orders with open questions, or with no items, can't be accepted. Accepting twice never charges credit twice.
- A customer can only pick from the options the shop offered, and only on their own order.

## Run it

```bash
pip install -r requirements.txt
export NVIDIA_API_KEY=...   # free: https://build.nvidia.com
export GROQ_API_KEY=...     # free: https://console.groq.com
python server.py            # http://127.0.0.1:8790
```

- Shop dashboard: http://127.0.0.1:8790/
- Customer page: http://127.0.0.1:8790/order
- Landing page: http://127.0.0.1:8790/welcome

**One free Groq key is enough:** it runs both speech-to-text and order reading (`openai/gpt-oss-120b`).
With an NVIDIA key too, NVIDIA Nemotron reads orders first and Groq is the backup.
On Windows PowerShell use `$env:GROQ_API_KEY="..."`. Without a Groq key, speech falls back to offline
faster-whisper (`small` model, which must already be downloaded). The microphone and the phone install
need HTTPS (or localhost).

## How it works

| Step | Module | Notes |
|---|---|---|
| Audio → text | `bko/ears.py` | Groq whisper-large-v3 first, offline faster-whisper as backup |
| Text → order lines | `bko/brain.py` | NVIDIA Nemotron; handles self-corrections and number words in 4 languages |
| Lines → priced slip | `bko/slip.py`, `bko/catalog.py` | Rate-list prices only; history, questions, swaps; tap-to-order without AI |
| Storage | `bko/store.py` | SQLite: orders, customers, khata ledger, packing ticks |
| Replies | `bko/mouth.py` | Owner-approved text + Edge TTS voice; spoken daily summary |
| Web + phone app | `server.py`, `static/` | FastAPI, `{ok, data, error}` responses, PWA manifests + service worker |

## Tests

```bash
python -m pytest tests -q     # 103 tests
```

Tests use their own copy of the shop data (`tests/fixtures/`), so editing the live rate list can't break them.
`scripts/make_samples.py` makes synthetic sample voice notes and `scripts/make_icons.py` draws the app icons.

## Status (27 Nov 2026)

Working and tested in the browser: voice and tap ordering, questions with photo choices, owner approval,
voice replies, khata, stock and photos, the spoken summary, and the phone-installable app.
Not built yet: WhatsApp connection, login for multiple shops, HTTPS hosting, and a pilot with real shops.
Most voice tests so far used computer-generated voices. Prices in `data/rate_list.json` are demo values.
