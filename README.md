
# 📺 Live TV Streaming Application

A production-ready **Live TV Streaming Application** that delivers real-time television channels with low latency, secure access, and a smooth, modern user experience. Built with scalability, performance, and clean architecture in mind.

![5](https://github.com/user-attachments/assets/05990150-638f-440f-921e-544e59c93731)
![4](https://github.com/user-attachments/assets/61211d82-ccdf-472c-a429-dcc2b928dd97)
![3](https://github.com/user-attachments/assets/7d92b6a6-0f9f-48a8-92a5-cdb2c8897535)
![2](https://github.com/user-attachments/assets/4ddfb1d8-998c-4633-a661-028e821236ae)
![1](https://github.com/user-attachments/assets/d3c720d9-eb57-42be-b5ee-24faaaff38e8)



---

## 🚀 Overview

This project demonstrates an end-to-end **live TV streaming platform**, covering:

- Real-time video streaming
- Secure authentication & authorization
- Channel and stream management
- Scalable backend services
- Responsive, premium UI

It can be used as:
- An OTT-style live TV platform
- An enterprise/internal streaming system
- A reference architecture for live streaming projects

---

## ✨ Features

- 📡 **Live TV Streaming** (HLS-based)
- 🔐 **JWT Authentication**
- 👥 **Role-Based Access Control** (Admin / User)
- 📂 **Channel Management**
- ⚡ **Low-Latency Streaming**
- 🔄 **Auto Stream Reconnect**
- 📱 **Responsive UI**
- 🛠️ **Centralized Error Handling**
- 📊 **Basic Stream Analytics**
- 🧩 **Modular & Scalable Architecture**

---

## 🧱 Tech Stack

### Frontend
- Flutter / React (based on implementation)
- Adaptive UI for mobile & web
- Video player (HLS compatible)

### Backend
- Node.js (Express) / Spring Boot
- RESTful APIs
- JWT-based authentication
- Role-based authorization

### Streaming
- HLS (HTTP Live Streaming)
- RTMP (stream ingest)
- FFmpeg for stream conversion

### Database
- PostgreSQL / MongoDB
- User data
- Channel & stream metadata

### DevOps & Deployment
- Docker & Docker Compose
- Nginx (Reverse Proxy)
- Cloud-ready (AWS / GCP / Azure)

---

## 🗂️ Project Structure

```bash
live-tv-streaming/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── screens/
│   │   ├── services/
│   │   └── utils/
│   └── package.json
│
├── backend/
│   ├── controllers/
│   ├── services/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   └── app.js
│
├── streaming/
│   ├── rtmp/
│   ├── hls/
│   └── ffmpeg/
│
├── docker/
│   ├── docker-compose.yml
│   └── nginx.conf
│
├── docs/
└── README.md
```

## ⚙️ Installation & Setup

### Prerequisites
- Node.js / Java (depending on backend)
- FFmpeg
- Docker (optional)
- PostgreSQL or MongoDB

---

### Backend Setup

```bash
cd backend
npm install
npm run dev
````

or (Spring Boot)

```bash
mvn clean install
mvn spring-boot:run
```

---

### Frontend Setup

```bash
cd frontend
npm install
npm start
```

or (Flutter)

```bash
flutter pub get
flutter run
```

---

### Streaming Server Setup

Example RTMP to HLS using FFmpeg:

```bash
ffmpeg -re -i input.mp4 \
-c:v libx264 -c:a aac \
-f flv rtmp://localhost/live/channel1
```

HLS output will be generated automatically for frontend playback.

---

## 🔐 Authentication Flow

1. User/Admin logs in
2. Backend validates credentials
3. JWT token issued
4. Token sent with each API request
5. Middleware validates token & role

---

## 📡 Streaming Flow

```
Source Video
   ↓
RTMP Ingest
   ↓
FFmpeg
   ↓
HLS (.m3u8)
   ↓
Frontend Player
```

---

## 🧪 Testing

* API testing using Postman
* Stream stability testing
* Concurrent viewer testing
* UI playback validation

---

## 🛡️ Security

* JWT authentication
* Secure API endpoints
* Environment-based secrets
* CORS & rate limiting
* Role-based authorization

---

## 📊 Performance & Scalability

* Supports multiple concurrent viewers
* Horizontally scalable backend
* CDN-friendly HLS streams
* Optimized API response times

---

## 📈 Future Enhancements

* 📺 Electronic Program Guide (EPG)
* ⭐ Watch History & Favorites
* 💬 Live Chat during streams
* 📊 Advanced Analytics Dashboard
* 💳 Subscription & Payments
* 🎥 DVR / Catch-up TV
* 🧠 AI-based content recommendations

---

## 🤝 Contribution Guidelines

1. Fork the repository
2. Create a new feature branch
3. Commit your changes
4. Push the branch
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Author

**Suman Kumar** <br>
**Role:** Full Stack Developer <br>
**Expertise:** Streaming Systems, Backend APIs, Scalable Architectures <br>

📧 Email: [sk3505357@gmail.com] <br>
🌐 GitHub: [https://github.com/GAUTAMJBITS] <br>
🔗 LinkedIn: [https://www.linkedin.com/in/suman-kumar-8698ab249/] <br>

---

## ⭐ Support

If you like this project, please ⭐ the repository.
It helps others discover the project and motivates further development.


