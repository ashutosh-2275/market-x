# MERN Stack Doctor Appointment Booking App

A **full-featured Doctor Appointment Booking Application** built using the **MERN stack** (MongoDB, Express, React, Node.js). This system provides role-based dashboards for **Users (Patients)**, **Doctors**, and **Admins** with a clean and responsive UI built using **Ant Design**. It integrates **Redux Toolkit** for state management, **JWT authentication**, and supports real-time **notifications**.

---

## 🚀 Features

### 🔑 Authentication & Security
- JWT-based authentication (Login, Signup, Logout)
- Password hashing with bcrypt
- Role-based access control (User, Doctor, Admin)
- Secure session management with token validation

### 👨‍⚕️ User (Patient) Features
- Register and login securely
- Search and view doctors by specialization
- Book and manage appointments
- Receive real-time appointment notifications
- View appointment history

### 🩺 Doctor Features
- Apply for a doctor account (approval by admin required)
- Manage profile (specialization, timings, availability)
- Accept or reject appointment requests
- View upcoming and past appointments
- Get notified of new bookings

### 🛠 Admin Features
- Manage users (approve, block, delete accounts)
- Approve/reject doctor applications
- Manage doctors and appointments
- Notifications for critical actions
- Admin dashboard with user/doctor statistics

### 🎨 UI & UX
- Responsive design with **Ant Design (AntD)**
- Modern layouts and components
- Clear role-based navigation
- Notifications and alerts for all actions

---

## 🛠 Tech Stack

| Layer        | Technologies |
|--------------|--------------|
| Frontend     | React.js, Redux Toolkit, Ant Design |
| Backend      | Node.js, Express.js |
| Database     | MongoDB (Mongoose ORM) |
| Authentication | JWT, bcrypt.js |
| State Management | Redux Toolkit |
| Notifications | Custom notification system with AntD |

---

## 📂 Project Structure

```
doctor-appointment-app/
├── backend/          # Node.js + Express server
│   ├── models/       # Mongoose models
│   ├── routes/       # API routes
│   ├── controllers/  # Business logic
│   ├── middlewares/  # Auth & role validation
│   └── server.js     # App entry point
│
├── frontend/         # React + Redux client
│   ├── src/
│   │   ├── components/  # Reusable UI components
│   │   ├── pages/       # Pages (User, Doctor, Admin)
│   │   ├── redux/       # Redux Toolkit slices
│   │   ├── utils/       # Helper functions
│   │   └── App.js
│   └── public/
│
└── README.md
```

---

## ⚙️ Setup & Installation

### Prerequisites
- Node.js (v16+ recommended)
- MongoDB instance (local or cloud)
- Git

### Steps

```bash
# Clone the repository
git clone https://github.com/your-username/doctor-appointment-app.git
cd doctor-appointment-app

# Backend setup
cd backend
npm install
cp .env.example .env   # Update MongoDB URI, JWT secret, etc.
npm run dev            # Start backend on http://localhost:5000

# Frontend setup
cd ../frontend
npm install
npm start              # Start frontend on http://localhost:3000
```

---

## 📡 API Endpoints

### Auth
- `POST /api/user/register` — Register a new user
- `POST /api/user/login` — User login
- `GET /api/user/profile` — Get logged-in user profile

### Doctor
- `POST /api/doctor/apply` — Apply for a doctor account
- `GET /api/doctor/appointments` — Fetch doctor appointments
- `PUT /api/doctor/update` — Update doctor profile

### Admin
- `GET /api/admin/users` — Get all users
- `GET /api/admin/doctors` — Get all doctors
- `PUT /api/admin/approve-doctor/:id` — Approve doctor
- `DELETE /api/admin/delete-user/:id` — Delete a user

---

## 📸 Screenshots

_Add screenshots of:_
- Login / Signup page
- User dashboard (appointments & booking)
- Doctor dashboard (appointments & profile)
- Admin dashboard (manage users & doctors)

---

## 🤝 Contributing

Contributions are welcome!  
Please fork this repo, create a feature branch, and submit a pull request.  

---

## 📜 License

This project is licensed under the MIT License.

---

## 📧 Contact

For questions or suggestions, contact:  
**Your Name** — [your-email@example.com]  
GitHub: [your-username](https://github.com/your-username)