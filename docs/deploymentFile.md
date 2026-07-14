# Deployment Guide

## Frontend Deployment

1. Build React application

npm run build

2. Upload dist folder to AWS S3 bucket.

3. Enable static website hosting.

## Backend Deployment

1. Launch EC2 instance

2. Install Node.js

3. Install dependencies

npm install

4. Run backend using PM2

pm2 start server.js