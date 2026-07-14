# 🌍 Atmos — Cloud News & Weather Platform

<div align="center">

![Atmos Logo](./src/assets/Atmos_Logo-removebg-preview.png)

**A modern cloud-deployed news aggregation platform with real-time weather insights.**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![React](https://img.shields.io/badge/react-18.x-61dafb.svg)](https://reactjs.org/)
[![Redux](https://img.shields.io/badge/redux-4.x-764abc.svg)](https://redux.js.org/)
[![AWS](https://img.shields.io/badge/cloud-AWS-orange.svg)](https://aws.amazon.com/)
[![Live Demo](https://img.shields.io/badge/demo-live-green)](http://your-s3-link)

</div>

---

# 📌 Overview

**Atmos** is a cloud-deployed full-stack web application that aggregates global news and real-time weather information into a unified modern interface.

The system demonstrates **frontend development, backend API design, and cloud deployment architecture using AWS services**.

The application integrates a **React frontend hosted on AWS S3** and a **Node.js backend API running on AWS EC2**, ensuring secure API key handling and scalable architecture.

This repository represents my **independently maintained version of the project**, originally contributed to **Open Source Chandigarh during Hacktoberfest**, where I served as a project maintainer.

---

# 📸 Screenshots

### Homepage
![Homepage Screenshot](./Screenshots/HomePage.png)

Modern dashboard showing top headlines and weather information.

---

### Category News
![Category Page Screenshot](./Screenshots/Category.png)

Browse articles by category such as business, technology, sports, and more.

---

### Mobile Responsive
![Mobile View](./Screenshots/MobileView.png)

Fully responsive design optimized for mobile devices.

---

# ✨ Features

- 🌍 Multi-country news aggregation  
- 📂 Category-based news filtering  
- 🔍 Keyword search functionality  
- 🌤️ Real-time weather information  
- 📱 Fully responsive UI  
- 🎨 Modern gradient-based UI design  
- 🔐 Secure API proxy architecture  
- ⚡ Fast frontend deployment with AWS S3  

---

# 🌐 Live Demo

The application is deployed using **AWS cloud infrastructure**.

### Frontend (AWS S3)
http://atmos-amzn-bucket.s3-website.ap-south-1.amazonaws.com/


The frontend is deployed as a **static website using AWS S3 hosting**.

---

### Backend API (AWS EC2)

The backend API server runs on **AWS EC2** and securely handles external API requests.

Health check endpoint:
http://13.233.26.193:5000/health

Example API endpoints:

http://13.233.26.193:5000/api/news?country=us

http://13.233.26.193.5000/api/weather?city=London

-------------

# 🏗️ System Architecture

![System Architecture](/architecture/Atmos_ArchitectureDiagram.jpg)


### Architectural Principles

- **Separation of concerns** between frontend and backend  
- **API key security** through backend proxy  
- **Cloud-based deployment architecture**  
- **Scalable static frontend hosting**

---

# 🛠️ Technology Stack

## Frontend

- React  
- Redux  
- React Router  
- Vite  
- CSS  

## Backend

- Node.js  
- Express.js  

## Cloud Infrastructure

- AWS S3 — static website hosting  
- AWS EC2 — backend server  
- PM2 — Node.js process manager  

## External APIs

- NewsAPI  
- OpenWeather API  

---

# 🚀 Quick Start

## Prerequisites

Ensure the following tools are installed:

- Node.js (v14 or later)
- npm or yarn
- Git

---

## Clone Repository

### Architectural Principles

- **Separation of concerns** between frontend and backend  
- **API key security** through backend proxy  
- **Cloud-based deployment architecture**  
- **Scalable static frontend hosting**

---

# 🛠️ Technology Stack

## Frontend

- React  
- Redux  
- React Router  
- Vite  
- CSS  

## Backend

- Node.js  
- Express.js  

## Cloud Infrastructure

- AWS S3 — static website hosting  
- AWS EC2 — backend server  
- PM2 — Node.js process manager  

## External APIs

- NewsAPI  
- OpenWeather API  

---

# 🚀 Quick Start

## Prerequisites

Ensure the following tools are installed:

- Node.js (v14 or later)
- npm or yarn
- Git


---

## Install Dependencies
- npm install 


---

## Environment Configuration

- Create a `.env` file:
- VITE_NEWS_API_KEY=your_news_api_key
- VITE_WEATHER_API_KEY=your_weather_api_key


⚠️ Never commit your `.env` file to GitHub.

---

## Start Development Server
- npm start

- open in browser:
- http://localhost:3000

---

# 📁 Project Structure
![Atmos Architecture](./Screenshots/Architecture.png)

---

# 🚀 Deployment

## AWS S3 (Frontend)

1. Build project
npm run build 


2. Upload `dist` folder to AWS S3 bucket

3. Enable static website hosting

---

## AWS EC2 (Backend)

1. Launch EC2 instance  
2. Install Node.js  
3. Install dependencies  
npm install

4. Run server using PM2
pm2 start server.js


---

# 🔐 Environment Variables
- VITE_NEWS_API_KEY=your_news_api_key
- VITE_WEATHER_API_KEY=your_weather_api_key


---

# 🎯 Usage

### Browsing News

1. Open homepage  
2. Select category or country  
3. Click article cards for full story  

---

### Weather Widget

1. Enter city name  
2. View temperature and conditions  

---

# 🔮 Future Improvements

- Article bookmarking  
- Dark / light theme toggle  
- AI news summarization  
- Push notifications  
- Personalized news feed  
- Multi-language support  
- PWA offline mode  

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create feature branch
git checkout -b feature/new-feature
3. Commit changes
git commit -m "feat: add new feature"
4. Push branch
git push origin feature/new feature


5. Open Pull Request

---

# 📝 License

Distributed under the **MIT License**.


---

# 🙏 Acknowledgments

- NewsAPI for global news data  
- OpenWeather API for weather data  
- React community  
- Open Source Chandigarh  

---

# ⭐ Support

If you like this project, please give it a **⭐ on GitHub**.

---

<div align="center">

Made with ❤️ by **Shivam**

</div>
