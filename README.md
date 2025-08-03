# 🏥 HealthBook – Healthcare Appointment Booking Platform

A responsive, full-stack healthcare appointment booking application that enables patients to view doctors, check availability, and schedule appointments with ease.



## 📌 Project Objective

This platform was built as part of a technical assignment for a Frontend-Focused Full Stack Developer role. The core goal was to create an intuitive, responsive booking interface using **React** and **TypeScript**, with backend support and clean UI.

---

## 🛠️ Tech Stack

### 🔹 Frontend

- **React.js**
- **TypeScript**
- **Tailwind CSS** – for utility-first responsive UI
- **CRACO** – to extend CRA config for Tailwind
- **React Hooks** – for functional component logic
- **React Context API** – for global state management
- **Formik + Yup** – for form validation

### 🔹 Backend

- **Node.js + Express.js** – RESTful API endpoints
- **MongoDB** – to persist doctor and appointment data
- **Mongoose** – MongoDB object modeling

---

## 📄 Project Structure

Health-Book-MAIN/
│
├── backend/
│ ├── server.py (Backend logic with Express or FastAPI depending on config)
│ └── requirements.txt (if using Python)
│
├── frontend/
│ ├── public/
│ ├── src/
│ │ ├── components/
│ │ ├── pages/
│ │ ├── App.tsx
│ │ └── ...
│ ├── index.html
│ └── tailwind.config.js
│
├── tests/
│ └── test_result.md (contains unit or manual testing results)
│
└── README.md (this file)

yaml
Copy
Edit

---

## ✅ Features Implemented

- ✅ **Landing Page** – Displays list of doctors with search and availability status
- ✅ **Doctor Profile Page** – Shows profile info and availability
- ✅ **Booking Form** – Patient fills out name, email, preferred time
- ✅ **Form Validation** – Using Formik and Yup
- ✅ **MongoDB Integration** – Persist appointments and doctor data
- ✅ **Responsive UI** – Works across mobile, tablet, and desktop

---

## 💡 Improvements with More Time

- Integrate **authentication** for doctors/patients
- Add **calendar view** for appointment slots
- Deploy the full-stack app on **Render/Railway/Vercel**
- Implement **email confirmation** on booking
- Add **pagination and filtering** for doctors
- Include **real-time availability** updates

---

## ⚠️ Challenges Faced

| Challenge | Solution |
|----------|----------|
| Combining Tailwind with CRA | Used CRACO to override default Webpack settings |
| Form handling & validation | Integrated Formik with Yup for scalable validation |
| Connecting to MongoDB | Used Mongoose with proper schema design for doctors & appointments |

---

## 📤 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/Hanveshi/Health-Book-MAIN.git
cd Health-Book-MAIN

2. Frontend Setup
```bash
cd frontend
yarn install
yarn start

3. Backend Setup
```bash
cd backend
npm install
npm run dev

4. MongoDB
Make sure MongoDB is running locally or via Atlas.
Update .env with your connection string.

🙌 Acknowledgments
Thanks to the assignment team for the opportunity to demonstrate my skills. This project reflects both my frontend expertise and backend integration capability.

👤 Author
BOOMIKA_PENTAKOTA
