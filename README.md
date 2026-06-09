<div align="center">

# 🚌 BOTAD-ct (Botad Bus Tracker)

**A Real-Time Public Transit Tracking & Smart Management System for Botad, Gujarat**

[![GitHub Release](https://img.shields.io/github/v/release/meetbhai78/botad-bus-tracker?style=for-the-badge&color=blue&logo=github)](https://github.com/meetbhai78/botad-bus-tracker/releases/latest)
[![Status](https://img.shields.io/badge/Status-Production_Ready-success?style=for-the-badge&logo=opslevel)](https://github.com/meetberani/BOTAD-ct)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Web-orange?style=for-the-badge&logo=android)](https://github.com/meetberani/BOTAD-ct)
[![Tech Stack](https://img.shields.io/badge/Stack-MERN%20%2B%20Flutter%20%2B%20Python-cyan?style=for-the-badge)](https://github.com/meetberani/BOTAD-ct)

---

### 📲 Download the Latest Apps
Get the production-ready Android applications directly from the latest release:

👉 **[Download Passenger & Driver APKs](https://github.com/meetbhai78/botad-bus-tracker/releases/latest)**

*Note: Please enable "Install from Unknown Sources" in your Android settings to install the APKs.*

</div>

---

## 🌍 Real-World Production Impact
**BOTAD-ct** is not a simple classroom project; it is a full-fledged, real-world utility designed for the municipal transit environment of Botad, Gujarat. It solves the daily commuter challenge by bridging the gap between drivers, transit administrators, and passengers.

*   **For Commuters**: Real-time transit map views, live bus schedules, and automated ETA calculation eliminate waiting times.
*   **For Drivers**: One-tap background GPS tracking keeps the control center updated without manual intervention.
*   **For Admins**: A central control board to design complex transit routes, manage driver shifts, track bus health, and control schedules.

---

## 🧠 System Architecture & Workflow

The platform leverages a microservices-inspired architecture to keep data updates fast, reactive, and memory-efficient:

```mermaid
graph TD
    A[Flutter Driver App] -->|GPS updates every 3s via Socket.io| B(Node.js Express Server)
    B -->|Persist state & history| C[(MongoDB Atlas)]
    B -->|Broadcast real-time updates| D[React Admin Web Console]
    B -->|Broadcast real-time updates| E[Flutter Passenger App]
    B -->|Request ETA predictions| F[Python FastAPI ETA Engine]
    F -->|Machine Learning ETAs| B
```

---

## 💻 Tech Stack & Ecosystem

| Layer | Technologies Used | Description |
| :--- | :--- | :--- |
| **Mobile Apps** | **Flutter**, **Dart**, **Leaflet Maps**, **MapTiler** | Dual-app architecture (Passenger Client & Driver tracker) |
| **Web Console** | **React.js**, **Vite**, **Tailwind CSS**, **Google Maps API** | High-performance dashboard for transit management |
| **Backend API** | **Node.js**, **Express.js**, **Socket.io** | REST APIs and WebSockets for instantaneous real-time sync |
| **Database** | **MongoDB Atlas** | Highly scalable cloud database for timetables, logs, and users |
| **AI ETA Engine** | **Python**, **FastAPI**, **Machine Learning** | Calculates dynamic ETAs based on traffic patterns and historic data |

---

## 🚀 Key Features

### 👨‍👩‍👧‍👦 Passenger Application (Flutter)
*   **Live Tracker Map**: View real-time positions of active buses on a responsive map powered by MapTiler and Leaflet.
*   **Intelligent Route Search**: Search routes by specifying origin and destination stops.
*   **Smart Timetable**: Interactive schedules showing departure/arrival times for any bus stop.
*   **QR-Based Ticket Booking**: Mock ticketing system that generates secure QR tickets for quick verification.
*   **Update Notifications**: Keep users notified with server-pushed app updates.

### 👤 Driver Tracker Application (Flutter)
*   **Seamless GPS Streaming**: Periodically captures high-precision coordinates and relays them to the backend every 3 seconds.
*   **Background Activity Support**: Stays active and broadcasts coordinates even when the screen is locked.
*   **Simplified Login**: One-step driver login to assign drivers instantly to scheduled routes.

### 👑 Web Administration Dashboard (React + Vite)
*   **Interactive Route Maker**: Drag-and-drop stop builder to easily lay out new routes and schedules on a Google Map canvas.
*   **Live Fleet Control**: View active vehicles, driver statuses, and incoming passenger statistics.
*   **Timetable Compiler**: Define schedules, shift rotations, and assign vehicles to drivers.

### 🔮 AI ETA Service (Python + FastAPI)
*   **Dynamic ETA Engine**: Predicts arrivals using OSRM mapping distance coupled with customized traffic coefficient models.

---

## 🔒 Security & Best Practices
Security and privacy are engineered directly into the repository structure:
*   **Zero Credential Exposure**: All sensitive database URIs, Socket credentials, Google Maps API Keys, and MapTiler tokens are isolated strictly inside `.env` configurations.
*   **Git Protection**: The `.gitignore` is pre-configured to ensure no development environments, runtime keys, or configuration blocks are ever committed to GitHub.

---

## 🛠️ Installation & Setup

### 1. Backend Service
```bash
cd backend
cp .env.example .env
# Open .env and add your MONGODB_URI & JWT_SECRET
npm install
npm run seed     # Populate database with default Botad routes and stops
npm run dev      # Server starts on http://localhost:5000
```

### 2. React Admin Web
```bash
cd frontend
cp .env.example .env
# Edit .env and supply your VITE_GOOGLE_MAPS_KEY and backend endpoint
npm install
npm run dev      # Web app launches on http://localhost:3000
```

### 3. AI ETA Microservice (Optional)
```bash
cd ai-eta
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### 4. Mobile Apps (Flutter)
Ensure you have the Flutter SDK installed on your workstation.
```bash
cd passenger-app  # or cd driver-app
flutter pub get
# Launch the client on a connected emulator or device
flutter run --dart-define=API_BASE_URL=http://YOUR_LAN_IP:5000 --dart-define=MAPTILER_KEY=your_key_here
```

---

<div align="center">

**Developed with precision for Botad Transit by Meet Berani**

</div>
