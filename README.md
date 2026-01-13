# medicine_reminder

A new Flutter project.
# 💊 Medicine Reminder App (Flutter)

A Flutter-based mobile application that helps users manage their daily medicines by scheduling reminders and receiving timely notifications.

This project was developed as part of a coding assignment to demonstrate clean code structure, proper state management, local storage usage, and background notification handling.

---

## ✨ Features

- 📋 Display a list of medicines with **Name, Dose, and Time**
- ⏰ Schedule medicine reminders using a **Time Picker**
- 🔔 Receive notifications at the scheduled time (even when the app is in the background)
- ➕ Add medicines with proper input validation
- 🗑 Delete medicines easily
- 📦 Store data locally (no backend required)
- 🎨 Clean and user-friendly UI using **Teal** as the primary color and **Orange** for buttons and accents

---

## 🧠 Tech Stack

- **Flutter**
- **Dart**
- **Provider** – State management
- **Flutter Local Notifications** – Alarm & notification handling
- **Local Storage** (SQLite / local persistence)
- **Material UI**

---

## 🏗️ Project Structure

lib/
├── controller/ # Business logic & state management
├── models/ # Data models
├── services/ # Notification & storage services
├── utils/ # App constants (colors, helpers)
├── view/ # UI screens
└── main.dart # App entry point


This structure ensures a clear **separation of UI and logic**, making the code easy to read, understand, and maintain.

---

## 🔔 Notification Logic

- Notifications are scheduled at the selected medicine time
- Notifications trigger even when the app is running in the background
- Reminder content is generated dynamically using the medicine name and dose

**Example Notification:**

💊 Medicine Reminder
It’s time to take your medicine: Paracetamol
Dose: 1 Tablet


---

## 🎨 Design Guidelines Followed

- Primary Color: **Teal**
- Accent Color: **Orange**
- Simple, clean, and healthcare-friendly UI
- Minimal distractions to improve usability and clarity

---

## 🚀 How to Run the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/kdevkar37-dev/medicine-reminder-flutter.git
2.Navigate to the project directory:
cd medicine-reminder-flutter
3.Install dependencies:
flutter pub get
4.Run the application:
flutter run


👤 Author

Kudeep Rahul Devkar


