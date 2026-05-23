# 🏙️ City Services Management and Monitoring System

> AI-powered smart governance platform for transparent complaint management, issue monitoring, and efficient city service administration.

![React](https://img.shields.io/badge/Frontend-React.js-61DAFB)
![Node.js](https://img.shields.io/badge/Backend-Node.js-339933)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248)
![License](https://img.shields.io/badge/License-MIT-green)

---

# 📌 Overview

The **City Services Management and Monitoring System** is an AI-assisted web platform designed to improve communication between citizens and government departments.

The system provides a centralized platform where citizens can:
- Report civic issues
- Track complaint progress
- Receive real-time updates
- Verify issue resolution
- Submit ratings and feedback

Government departments can:
- Manage assigned complaints
- Prioritize urgent issues
- Monitor department performance
- Improve accountability and transparency

The platform focuses on solving real-world urban governance problems using intelligent complaint handling, analytics, and role-based workflows.

---

# 🚀 Features

## 👥 Role-Based Access System

### 👤 Citizen Portal
- Register/Login
- Report civic issues
- Upload complaint images
- Track complaint status
- Verify issue resolution
- Submit ratings & feedback
- Use AI chatbot assistance

### 🏢 Department Officer Portal
- View assigned complaints
- Update complaint progress
- Mark issues resolved
- Access citizen feedback
- Monitor department performance

### 🛠️ Admin Portal
- Manage departments
- Monitor analytics
- Track zonal ratings
- Evaluate city-wide performance

---

# 💬 AI Chatbot Assistance

Integrated chatbot helps citizens:
- Identify the correct department
- Draft complaint descriptions
- Get city service guidance
- Access platform-related help

### Example Queries
- “Which department handles road damage?”
- “Help me write a complaint for garbage issue.”
- “How can I track my complaint?”

---

# 📊 Transparency & Analytics

The system ensures transparency through:
- Real-time complaint tracking
- Complaint lifecycle monitoring
- Citizen verification system
- Departmental ratings
- Zone-wise analytics
- Performance evaluation dashboards

Ratings are aggregated at:
- Department Level
- Zone Level
- Overall City Rating

---

# 🏗️ System Architecture

## Frontend
- React.js
- HTML
- CSS
- JavaScript

## Backend
- Node.js
- Express.js

## Database
- MongoDB

## Authentication
- JWT Authentication

## Additional Services
- Cloudinary (Image Upload)
- AI/ML Prioritization Module
- Chatbot Module

---

# 🧩 Major Modules

## 1. Authentication Module
Secure login and registration system for:
- Citizens
- Department Officers
- Admins

---

## 2. Complaint Management Module
Handles:
- Complaint registration
- Complaint tracking
- Status updates
- Resolution workflows

---

## 3. Feedback & Rating Module
Collects:
- Citizen feedback
- Department ratings
- Zone-wise ratings

---

## 4. AI Prioritization Module
Ranks complaints using:
- Issue attributes
- User interactions
- Severity analysis

---

## 5. Analytics Module
Generates:
- Department performance reports
- Zone analytics
- Complaint trends
- Service quality insights

---

## 6. Chatbot Assistance Module
Provides automated support and guidance.

---

# 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, HTML, CSS, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Authentication | JWT |
| Storage | Cloudinary |
| Version Control | Git, GitHub |
| IDE | VS Code |
| API Testing | Postman |

---

# 📂 Database Collections

The project uses MongoDB collections including:

- `users`
- `profiles`
- `issues`
- `ratings`
- `subscribers`
- `otps`

These collections manage:
- User authentication
- Complaint data
- Feedback
- Notifications
- Analytics

---

# 🔄 Complaint Workflow

```text
Citizen Login/Register
        ↓
Submit Complaint
        ↓
Generate Complaint ID
        ↓
Assign Department
        ↓
AI Priority Evaluation
        ↓
Department Officer Action
        ↓
Status Updates
        ↓
Complaint Resolution
        ↓
Citizen Verification
        ↓
Feedback & Ratings
        ↓
Analytics & Performance Evaluation
```

---

# 📸 Core Functionalities

## Complaint Registration
Citizens can report:
- Garbage issues
- Road damage
- Water leakage
- Streetlight failures
- Public safety concerns
- Drainage problems
- Fire incidents
- Healthcare issues

---

## Complaint Tracking
Complaint statuses include:
- Submitted
- Under Review
- Assigned
- In Progress
- Resolved
- Closed

---

## Feedback System
Citizens can rate:
- Resolution quality
- Response speed
- Department behavior
- Overall satisfaction

---

# 🎯 Objectives

- Centralized complaint management
- Transparent governance
- Faster issue resolution
- Data-driven monitoring
- Citizen engagement
- AI-assisted prioritization
- Department accountability
- Smart city governance

---

# 🌍 Real-World Impact

The system improves:
- Urban governance transparency
- Government-citizen communication
- Department accountability
- Service efficiency
- Public satisfaction
- Data-driven civic management

The platform is scalable and can be adapted for:
- Smart cities
- Municipal corporations
- Universities
- Smart campuses
- Housing societies
- Industrial zones

---

# 🔮 Future Scope

Planned future enhancements include:
- 📍 GPS-based Geotagging
- 📱 Dedicated Mobile Application
- 🤖 Advanced Deep Learning Models
- 📈 Predictive Analytics
- 🌆 Multi-City Deployment
- 🎮 Gamification & Reward System

---

# 🧪 Testing

The project includes:
- Unit Testing
- Integration Testing

Tested modules:
- Authentication
- Complaint registration
- Status tracking
- Feedback system
- Analytics
- Chatbot module

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/your-username/city-services-management-system.git
```

---

## Install Frontend Dependencies

```bash
cd client
npm install
```

---

## Install Backend Dependencies

```bash
cd server
npm install
```

---

## Setup Environment Variables

Create a `.env` file inside the server folder:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection
JWT_SECRET=your_secret_key
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

---

## Run Frontend

```bash
npm start
```

---

## Run Backend

```bash
npm run dev
```

---

# 👨‍💻 Team Members

- Mohd Furkan Siddiqui
- Kunal Gore
- Lakhan Patidar

### Guided By
**Prof. Lucky Saxena**

---

# 📄 License

This project is licensed under the MIT License.

---

# ⭐ Conclusion

The **City Services Management and Monitoring System** demonstrates how AI-assisted prioritization, transparent workflows, analytics, and citizen participation can significantly improve urban governance and civic issue management.

The project provides a scalable foundation for smarter, more transparent, and citizen-centric city administration systems.