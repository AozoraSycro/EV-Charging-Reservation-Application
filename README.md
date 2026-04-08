# ⚡ EV Charging Reservation System
> **A robust Java-based desktop application for seamless electric vehicle charging station management and reservations.**
> ระบบแอปพลิเคชันเดสก์ท็อปสำหรับค้นหา จอง และจัดการสถานีชาร์จรถยนต์ไฟฟ้า (EV) อย่างครบวงจร

---

## 📸 System Preview

<p align="center">
  <img src="https://github.com/user-attachments/assets/d39e3175-93bb-4a88-88da-0d5b84e22103" width="700" style="border-radius: 8px; box-shadow: 0px 4px 10px rgba(0,0,0,0.1);">
</p>

---

## ✨ Key Features

- 🔐 **Secure User Authentication:** Robust registration and login system with encrypted credential handling.
- ⚡ **Smart Station Reservation:** Streamlined workflow allowing users to securely book available EV charging slots.
- 🔍 **Intuitive Search & Filter:** Instantly locate specific charging stations using the integrated name-based search engine.
- 📜 **Comprehensive History Tracking:** Maintain and view a detailed log of all past charging sessions and transactions.
- 👤 **Profile Management:** Allows users to easily update and manage their personal account information.
- ✅ **Real-Time Confirmation & Payment:** Secure reservation validation combined with an integrated payment interface mockup.

---

## 🛠️ Tech Stack

This desktop application leverages core Object-Oriented Programming (OOP) principles and native UI components:
- **Core Language:** Java
- **Architecture:** Standard MVC/OOP modular design
- **Deployment Platform:** Desktop Application (Windows / macOS / Linux)

---

## 📁 Architecture & File Structure

```text
EV-Charging-Reservation-App/
│
├── MainApp.java                # Main entry point & application initializer
├── Login.java / Register.java  # User authentication modules
├── MenuUser.java               # Dashboard for standard users
├── MenuAdmin.java              # Administrative control panel
├── Reservation*.java           # Core logic for handling bookings (Manager, Page)
├── ChargingStationInfo.java    # Data models for EV stations
├── StationDatabase.java        # Local data storage/retrieval for station info
├── PaymentPage.java            # Transaction handling UI
├── SearchFromName.java         # Search algorithm implementation
├── NotificationManager.java    # Alert and user notification system
├── ModernTheme.java            # UI/UX global styling configurations
└── AppConstants.java           # Centralized global variables and configs
