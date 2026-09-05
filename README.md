🚑 Emergency Medical ID System

A web-based Emergency Medical ID System that enables users to create and manage digital medical profiles and share essential health information through a QR code.

The system is designed to help emergency responders, hospitals, and authorized individuals quickly access important medical information during critical situations.

📌 Project Overview

In emergency situations, immediate access to accurate medical information can save lives. This project provides a secure and user-friendly platform where users can store essential medical details and generate a QR code linked to their profile.

When the QR code is scanned, authorized users can view important information such as:

* Blood group
* Allergies
* Medical conditions
* Medications
* Emergency contacts
* Other critical health information

---

✨ Features

* 👤 User Registration and Login
* 🔐 Firebase Authentication
* 🔑 Google Sign-In
* 🏥 Emergency Medical Profile Creation
* 📱 QR Code Generation
* 🔎 QR Code-Based Profile Access
* ☁️ Firebase Firestore Database
* 🖥️ Responsive Dashboard
* 🎨 Modern User Interface
* 📋 Profile Update and Management

---

🛠️ Technologies Used

| Technology              | Purpose               |
| ----------------------- | --------------------- |
| React                   | Frontend Development  |
| TypeScript              | Type-Safe Programming |
| Vite                    | Build Tool            |
| Firebase Authentication | User Authentication   |
| Firestore               | Database              |
| QR Code Generator       | Medical ID Sharing    |
| Tailwind CSS            | Styling               |
| HTML                    | Structure             |
| CSS                     | Styling               |
| JavaScript              | Functionality         |

---

🏗️ Application Flow

```text
User Registration/Login
          │
          ▼
Create Medical Profile
          │
          ▼
Generate QR Code
          │
          ▼
Scan QR Code
          │
          ▼
View Emergency Medical Information
```

📂 Project Structure

```text
Emergency-Medical-System/
│
├── .gitignore
├── package.json
├── vite.config.ts
├── tailwind.config.ts
├── tsconfig.json
│
├── public/
│
├── src/
    ├── components/
    ├── pages/
    ├── context/
    ├── hooks/
    ├── utils/
    └── lib/

🚀 Installation and Setup

Install Dependencies

```bash
npm install
```

Run Application

```bash
npm run dev
```

Build Project

```bash
npm run build
```

---

🔥 Firebase Setup

Create a Firebase project and enable:

* Firebase Authentication
* Google Authentication
* Firestore Database

Create a `.env` file:

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

🔐 Security Considerations

* Do not upload real patient information.
* Use sample/demo data.
* Configure Firebase security rules properly.
* Keep sensitive credentials secure.

---

📚 Learning Outcomes

Through this project, I gained experience in:

* React Development
* TypeScript
* Firebase Authentication
* Firestore Integration
* QR Code Generation
* Responsive UI Design
* Modern Web Development
* Git and GitHub

---

🔮 Future Enhancements

* Emergency Contact Notifications
* Hospital Integration
* Mobile Application
* Medical Document Upload
* AI-Based Health Assistance

---

👩‍💻 Developer

Divyasri Bommanaboina

B.Tech – Information Technology

Interested in Java Full Stack Development, Web Development, and Software Engineering.

---

