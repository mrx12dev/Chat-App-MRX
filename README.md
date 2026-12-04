<div align="center">

# 💬 MRX ChatApp

**Real-Time Full-Stack Web Messaging Application Built with PHP, MySQL & AJAX**

[![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)

</div>

---

### 📖 Overview

**MRX ChatApp** is a real-time one-on-one web messaging application powered by **PHP**, **MySQL**, and asynchronous **JavaScript (AJAX)**. Designed with a fixed `100vh` viewport layout, scrollable message threads, live user status indicators, and a high-contrast dark/light mode toggle, it delivers smooth instant messaging without full-page reloads.

---

### ✨ Features

- **⚡ Real-Time AJAX Messaging:** Sends and fetches chat messages asynchronously via background polling for instant conversation updates.
- **🔐 User Authentication & Profiles:** Complete registration, login, session management, and custom profile avatar uploads.
- **🟢 Live Online/Offline Status & Search:** Real-time active status indicators alongside instant user search filtering.
- **🌓 Adaptive Dark & Light Mode:** Built-in theme toggle with neumorphic box shadows, green-yellow/acid-lime accents, and a responsive `100vh` scrollable chat container.
- **🛡️ Prepared SQL Queries & Session Security:** Structured PHP backend endpoints handling authentication, user lists, and message persistence.

---

### 📊 Languages Used

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

---

### 🛠️ Tech Stack & Tools

| Category | Technologies |
| :--- | :--- |
| **Backend & Server** | ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white) Apache (XAMPP) |
| **Frontend & UI** | ![JavaScript](https://img.shields.io/badge/JavaScript_(AJAX)-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) Font Awesome |
| **Database** | ![MySQL](https://img.shields.io/badge/MySQL-005C84?style=flat-square&logo=mysql&logoColor=white) phpMyAdmin |

---

### 🚀 Getting Started

#### Prerequisites
- **XAMPP** (or any local Apache + PHP + MySQL stack)

#### Installation & Local Setup

1. **Clone the repository into your web server root (`htdocs`):**
   ```bash
   cd C:\xampp\htdocs
   git clone [https://github.com/mrx12dev/Realtime-Chat-App-MRX.git](https://github.com/mrx12dev/Realtime-Chat-App-MRX.git)
   ```

2. **Set up the MySQL database:**
   - Start **Apache** and **MySQL** in the XAMPP Control Panel.
   - Open `http://localhost/phpmyadmin`, create a new database (e.g., `chatapp`), and import the included `.sql` schema file.

3. **Configure database connection:**
   - Open `php/config.php` and verify the local database credentials match your MySQL setup (`localhost`, `root`, `""`, `chatapp`).

4. **Run the application:**
   - Open `http://localhost/Realtime-Chat-App-MRX/` in your browser, register two test accounts, and start messaging.

---

### 👤 Author

**Mohamed Kammou (MRX)**
- **GitHub:** [@mrx12dev](https://github.com/mrx12dev)
- **LinkedIn:** [Mohamed Kammou](https://www.linkedin.com/in/mohamedkammou/)
- **Email:** [mrxmk700@gmail.com](mailto:mrxmk700@gmail.com)
