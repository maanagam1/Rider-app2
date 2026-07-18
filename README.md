# 🚕 Cab Trip Tracker (PRO)

A simple, premium-looking single-page web app to track daily cab/taxi trips (Uber, Rapido, Ola, InDrive, or Personal), calculate gross earnings, CNG expenses, zone/state tax, and net profit — with WhatsApp sharing and PDF export.

## ✨ Features

- Add, edit, and delete daily trips
- Track fare, CNG cost, and state/zone tax per trip
- Auto-calculated daily summary: Gross Earning, Total CNG, Total Zone Tax, Net Profit
- Filter summary by date
- Share daily summary directly on WhatsApp
- Export daily summary as a PDF
- Data saved locally in the browser (LocalStorage) — no backend/server needed
- Clean, mobile-first UI built with Tailwind CSS and Font Awesome icons
- 📲 **Installable as a PWA** — add it to your home screen / desktop like a native app, with offline support

## 🚀 Getting Started

No installation or build step required — it's a single static HTML file.

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/cab-trip-tracker.git
   cd cab-trip-tracker
   ```
2. Open `index.html` directly in your browser, or serve it locally:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

## 🛠️ Tech Stack

- HTML5 / CSS3 / Vanilla JavaScript
- [Tailwind CSS](https://tailwindcss.com/) (via CDN)
- [Font Awesome](https://fontawesome.com/) (via CDN)
- [html2pdf.js](https://ekoopmans.github.io/html2pdf.js/) for PDF generation
- Browser `localStorage` for data persistence

## 📂 Project Structure

```
cab-trip-tracker/
├── index.html       # Main app (UI + logic)
├── manifest.json    # PWA manifest (name, icons, theme)
├── sw.js            # Service worker (offline caching)
├── icon-192.png     # App icon (192x192)
├── icon-512.png     # App icon (512x512)
├── README.md        # Project documentation
├── LICENSE          # MIT License
└── .gitignore
```

## 📲 Installing as an App

Once deployed (e.g. via GitHub Pages) over **HTTPS**, the app becomes installable:

- **Android (Chrome):** Tap the ⋮ menu → "Add to Home screen" / "Install app"
- **Desktop (Chrome/Edge):** Click the install icon (⊕) in the address bar
- **iOS (Safari):** Tap Share → "Add to Home Screen"

> Note: Install prompts only work over HTTPS (GitHub Pages provides this automatically) — it will **not** work when opening `index.html` directly from local disk.

## 📸 How It Works

1. Add a new ride with date, platform, fare, CNG cost, and applicable zone tax.
2. The summary card auto-updates with Gross Earning, CNG, Zone Tax, and Net Profit for the selected date.
3. Use the **Share** button to send a formatted summary via WhatsApp.
4. Use the **PDF** button to download a printable summary report.

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.
