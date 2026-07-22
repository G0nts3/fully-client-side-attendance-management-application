<div align="center">

# 🎓 GUILD SA Attendance Register

### A beautifully crafted, offline-first attendance management application built with Vanilla JavaScript.

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
  <img src="https://img.shields.io/badge/Offline-Ready-success?style=for-the-badge">
  <img src="https://img.shields.io/badge/No_Frameworks-100%25_Vanilla-blue?style=for-the-badge">
</p>

---

*A modern attendance system designed around thoughtful UX, accessibility, and clean engineering principles.*

</div>

---

# 📖 Overview

The **GUILD SA Attendance Register** is a premium browser-based attendance management application built entirely with **HTML, CSS, and Vanilla JavaScript**.

Unlike traditional attendance systems that rely on heavy frameworks or external databases, this project runs completely inside the browser while providing a polished, professional user experience inspired by airport arrival boards.

Every interaction—from checking in attendees to updating attendance statistics—is instant, responsive, and stored locally using the browser's Local Storage API.

The project was built for the **GUILD SA Buildathon Qualification Challenge**, demonstrating that excellent software engineering is about architecture and design—not framework size.

---

# ✨ Features

## 📋 Attendance Management

- Add attendees
- Edit attendee information
- Delete attendees
- Reset entire register
- Duplicate student number protection
- Automatic validation

---

## ✅ Attendance Tracking

- One-click Check In
- One-click Check Out
- Live attendance percentage
- Present vs Not Checked In tracking
- Timestamp recording

---

## 🔍 Search & Filtering

- Search by name
- Search by student number
- Filter:
  - All
  - Present
  - Not Checked In

---

## 💾 Offline Persistence

Everything is stored locally.

No:

- Database
- Backend
- API
- Internet connection

The application uses:

```
localStorage
```

to persist:

- attendees
- attendance status
- theme preference

---

## 🎨 Premium User Experience

The interface was intentionally designed to feel like a real-world attendance desk.

Inspired by:

- Airport split-flap boards
- Physical ledgers
- Instrument panels
- Mechanical counters

Includes:

✅ Split-flap statistic animations

✅ Dark mode

✅ Light mode

✅ Toast notifications

✅ Confirmation dialogs

✅ Inline editing

✅ Responsive design

✅ Keyboard accessibility

---

# 🏗 Architecture

The application follows a clean separation of concerns.

```
Application

├── Store
│     Local Storage Persistence
│
├── Register
│     Business Logic
│
├── FlapBoard
│     Statistics Animation Engine
│
└── UI
      Rendering + Events
```

Each module has a single responsibility.

---

# 🧠 Engineering Principles

This project emphasizes:

- Separation of Concerns
- Single Responsibility Principle
- Encapsulation
- Accessibility
- Progressive Enhancement
- Maintainability
- Offline-first Design
- Domain-driven Architecture

---

# 📂 Project Structure

```
Attendance Register

index.html

│
├── HTML
│     UI Structure
│
├── CSS
│     Design System
│
├── JavaScript
│
│     Store
│
│     Register
│
│     UI
│
│     FlapBoard
│
└── Local Storage
```

---

# ⚙ Technologies

| Technology | Purpose |
|------------|---------|
| HTML5 | Structure |
| CSS3 | Design System |
| Vanilla JavaScript | Application Logic |
| Local Storage API | Data Persistence |
| CSS Animations | Split-Flap Effects |

---

# 🚀 Getting Started

Clone the repository

```bash
git clone https://github.com/yourusername/attendance-register.git
```

Open the project

```bash
cd attendance-register
```

Run

Simply open

```
index.html
```

inside your browser.

No installation.

No dependencies.

No build step.

No package manager.

---

# 📸 Screenshots

```
📷 Add screenshots here
```

Suggested screenshots:

- Dashboard
- Split-Flap Board
- Dark Theme
- Light Theme
- Search
- Check In
- Mobile View

---

# 🔥 Highlights

✔ Zero dependencies

✔ Framework free

✔ Offline first

✔ Fully responsive

✔ Accessible

✔ Beautiful animations

✔ Local persistence

✔ Clean architecture

✔ Production-quality code

---

# 💡 Future Improvements

- CSV Export
- QR Code Check-In
- Cloud Sync
- Multi-event Support
- Authentication
- Attendance History
- Admin Dashboard
- Analytics
- PWA Support
- Real Database Integration

---

# ♿ Accessibility

The project includes:

- Semantic HTML
- ARIA Labels
- Keyboard Navigation
- Screen Reader Support
- High Contrast Theme
- Reduced Motion Support

---

# 📈 Performance

- ⚡ Instant startup
- ⚡ No network requests
- ⚡ Zero dependencies
- ⚡ Lightweight
- ⚡ Minimal memory usage

---

# 🛡 Data Storage

All attendance information is stored securely inside the browser using:

```
localStorage
```

No information is transmitted to any server.

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository

2. Create a feature branch

```bash
git checkout -b feature/amazing-feature
```

3. Commit

```bash
git commit -m "Add amazing feature"
```

4. Push

```bash
git push origin feature/amazing-feature
```

5. Open a Pull Request

---

# 📜 License

This project is released under the MIT License.

---

# 👨‍💻 Author

**Gontse Makola**

Software Engineering Student

GitHub

```
https://github.com/G0nts3
```

Portfolio

```
https://g0nts3.github.io/Portfolio/
```

---

<div align="center">

### Built with clean architecture, thoughtful UX, and Vanilla JavaScript.

⭐ If you enjoyed this project, consider giving it a star!

</div>
