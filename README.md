# 📞 Auto Dialer — Smart Contact & Call Manager

A modern, fast, single-page web app for auto-dialing contacts from CSV and Excel spreadsheets with real-time cross-device sync between your laptop and mobile phone.

Live Demo: [https://auto-dialer-two.vercel.app](https://auto-dialer-two.vercel.app)

---

## ✨ Key Features

- **📂 Multi-Format Import:** Upload contacts via CSV (`.csv`) or Excel (`.xlsx`, `.xls`) with smart column auto-detection and data preview.
- **📲 Cross-Device Real-Time Sync:** Upload contact lists on your desktop/laptop and instantly dial on your phone using 6-character session codes or QR code scanning powered by Firebase Firestore.
- **📞 One-Touch Calling & WhatsApp:** Direct `tel:` phone dialing and `wa.me` WhatsApp redirect with intelligent country code formatting.
- **⏩ Rapid Next & Arrow Navigation:** Large, tactile `<` and `>` arrow buttons to browse contacts, and a `Next 📞 ▶` button to dial the next contact instantly.
- **📝 Call Tracking & Notes:** Mark contacts as Called, Skipped, or Pending, save per-contact call notes in real time, and export all results to CSV with one click.
- **🌍 Universal Phone Detection:** Automatic handling of local 10-digit numbers, international numbers, numbers without spaces, and configurable Default Country Code.
- **🔒 No Login Required:** Instant guest sessions with isolated session codes.

---

## 🛠 Tech Stack

- **Frontend:** Vanilla HTML5, CSS3 Glassmorphism UI, Modern ES6 JavaScript
- **Libraries:** [PapaParse](https://www.papaparse.com/) (CSV parsing), [SheetJS / xlsx](https://sheetjs.com/) (Excel parsing)
- **Backend / Realtime Database:** Google Firebase Firestore
- **Deployment:** Vercel

---

## 🚀 Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/hamzahabibbots/auto-dialer.git
   cd auto-dialer
   ```
2. Open `index.html` in any browser or run a local server:
   ```bash
   npx serve .
   ```
3. Or deploy directly to [Vercel](https://vercel.com/):
   ```bash
   vercel deploy --prod
   ```

---

## 📄 License

MIT License
