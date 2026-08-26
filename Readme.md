# 🎫 QueuePro — Smart College Queue System

QueuePro is a sleek, front-end-only web app that eliminates college queue chaos with a modern, AI-flavored queue management experience. Students can book slots, track live tokens, and manage documents, while admins get a full control panel to run counters, broadcast alerts, and monitor analytics — all in a single responsive dashboard.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![No Backend](https://img.shields.io/badge/Backend-None%20(Client--side)-lightgrey)

---

## ✨ Features

### 👨‍🎓 Student Dashboard
- **Live Queue Tracking** — animated real-time queue visualizer with your position highlighted
- **Slot Booking** — pick a service and time slot in a few clicks
- **My Token** — digital token with QR code, countdown ring, download/print/share (incl. WhatsApp share)
- **Smart Clock** — office-hours progress bar with "best time to visit" suggestions
- **Busy Hours Chart** — Chart.js powered chart of peak traffic times
- **Document Manager** — checklist + drag-and-drop upload area with progress tracking
- **Token History** — searchable/filterable history of past tokens
- **Feedback** — star ratings and tag-based feedback submission
- **Notifications** — badge counter, alerts, and position-based nudges
- **Profile & Settings** — editable profile, theme toggle (dark/light), sound alerts

### 🛡️ Admin Dashboard
- **Live Counter Board** — manage multiple service counters (open/close/advance)
- **Student Queue Management** — search, filter, and track all active tokens
- **Analytics & Heatmap** — activity heatmap plus stats (total tokens, busiest day, daily average, streak)
- **Documents Manager** — configure required documents per service
- **Broadcast Notifications** — send targeted alerts (info/alert/success) with history log
- **System Settings** — toggle AI wait estimation, auto notifications, multi-college mode, maintenance mode, and more

### 🎨 UX Details
- Animated glassmorphism UI with gradient backgrounds and floating particles
- Full keyboard shortcuts (`Ctrl+B` Book, `Ctrl+Q` Queue, `Ctrl+T` Token, `Ctrl+H` History, `?` Shortcuts help)
- Dark/Light theme with persistence via `localStorage`
- Confetti celebration animation on successful booking
- Fully responsive layout with collapsible sidebar for mobile

---

## 🖥️ Tech Stack

| Layer | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 (custom, glassmorphism design system) |
| Logic | Vanilla JavaScript (ES6+) |
| Charts | [Chart.js](https://www.chartjs.org/) |
| QR Codes | [qrcodejs](https://github.com/davidshimjs/qrcodejs) |
| Icons | [Font Awesome 6](https://fontawesome.com/) |
| Fonts | Google Fonts — Syne & DM Sans |
| Persistence | Browser `localStorage` (session, theme) |

No backend, database, or build tools are required — it's a pure client-side application.

---

## 📁 Project Structure

```
.
├── index.html      # App markup — landing page, student & admin dashboards, modals
├── style.css       # All styling — theme system, layout, components, animations
├── script.js       # App logic — state management, navigation, queue/token/admin features
└── README.md
```

---

## 🚀 Getting Started

No installation or build step needed — it's plain HTML/CSS/JS.

### Option 1: Open directly
Simply open `index.html` in your browser.

### Option 2: Run a local server (recommended)
Some browser features (like fetching local fonts/scripts) work more reliably over HTTP:

```bash
# Using Python
python3 -m http.server 8000

# Using Node (http-server)
npx http-server .
```

Then visit `http://localhost:8000` in your browser.

---

## 🕹️ Usage

1. On the landing page, select your **college**, enter your **name**, and choose a **role** — Student or Admin.
2. Optionally check **Remember me** to persist your session.
3. Click **Enter Dashboard** to launch the appropriate interface.
4. Use the sidebar to navigate between sections, or use keyboard shortcuts (press `?` to view them all).

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + B` | Book Slot |
| `Ctrl + Q` | Live Queue |
| `Ctrl + T` | My Token |
| `Ctrl + H` | History |
| `Ctrl + N` | Notifications |
| `Ctrl + P` | Print Token |
| `Esc` | Close Modal |
| `?` | Show Shortcuts |

---

## 🌱 Roadmap Ideas

- Connect to a real backend / database for persistent multi-user data
- Real-time updates via WebSockets instead of simulated queue movement
- Authentication system for students and admins
- Push notifications for queue position alerts

---

## 📄 License

This project is available under the [MIT License](LICENSE). Feel free to use, modify, and distribute it.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](../../issues) if you'd like to contribute.

---

## 👤 Author

Built with ❤️ for smarter college queues.