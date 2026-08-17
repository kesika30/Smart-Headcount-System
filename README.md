# Smart Headcount System

A real-time headcount monitoring system that combines **AI-based people detection and tracking with RFID identification** to monitor occupancy and display live information through a web dashboard.

## Overview

The Smart Headcount System is designed to provide accurate, real-time monitoring of the number of people present in a monitored area.

The system combines **computer vision** and **RFID technology** to improve identification and headcount monitoring. A web-based dashboard displays the collected information in real time.

## Key Features

- AI-based people detection and counting
- Real-time people tracking
- RFID-based identification
- Live headcount monitoring
- Web-based dashboard
- Real-time data visualization
- Automated occupancy monitoring

## Technologies Used

- **Programming:** Python
- **Computer Vision:** YOLOv8, OpenCV
- **Object Tracking:** DeepSORT
- **RFID:** RFID Reader and RFID Tags
- **Backend:** Flask
- **Database:** Firebase Realtime Database
- **Frontend:** HTML, CSS, JavaScript
- **Video Streaming:** Flask MJPEG Stream

## How It Works

1. A camera captures the live video stream.
2. **YOLOv8** detects people in each video frame.
3. **DeepSORT** tracks detected individuals across frames.
4. The system calculates the current headcount.
5. RFID tags are used to identify registered individuals.
6. The collected information is stored in **Firebase Realtime Database**.
7. **Flask** processes the data and provides the web interface.
8. The live video and headcount information are displayed on the web dashboard.

## System Workflow

```text
Camera
   ↓
YOLOv8 Person Detection
   ↓
DeepSORT Person Tracking
   ↓
Headcount Calculation
   ↓
RFID Identification
   ↓
Firebase Realtime Database
   ↓
Flask Backend
   ↓
Live Web Dashboard
