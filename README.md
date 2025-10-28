# 🧑‍💼 Job Portal

A **full-stack Job Portal application** built using the **MERN stack** and **Next.js**, designed to connect job seekers with employers in an efficient, user-friendly, and centralized way.

---

## 🚀 Features

### 🔹 For All Users
- **User Authentication:** Secure login, logout, and password reset functionality.  
- **Profile Management:** Update personal details and preferences easily.  

### 🔹 For Job Seekers
- **Browse & Search Jobs:** Access a centralized database of job opportunities.  
- **Application Management:** Apply to jobs, track application statuses, and withdraw applications.  
- **View Employer Profiles:** Learn more about companies before applying.  

### 🔹 For Employers
- **Post Job Listings:** Add new opportunities to the portal.  
- **Application Management:** View, accept, or reject job applications.  
- **Set Deadlines:** Define deadlines for each job posting.  
- **Profile Viewing:** Access job seekers’ profiles to find the best match.  
- **Remove Job Listings:** Delete outdated or filled job postings.  

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|-------------|
| **Frontend** | Next.js, React, Tailwind CSS |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB |
| **State Management** | Context API / Redux |
| **Authentication** | JWT / NextAuth |
| **Styling** | Tailwind CSS |

---

## ⚙️ Installation & Setup

### 🧾 Prerequisites
- [Node.js](https://nodejs.org/) (v16+)
- [MongoDB](https://www.mongodb.com/)

### 🪜 Steps

```bash
# Clone the repository
git clone https://github.com/<your-username>/job-portal.git

# Navigate into the project directory
cd job-portal

# Install dependencies
npm install

# Create an .env file and add your environment variables
# Example:
# MONGODB_URI=your_mongodb_connection_string
# JWT_SECRET=your_secret_key

# Run the development server
npm run dev

.
├── components/         # Reusable UI components
├── middleware/         # Middleware functions
├── models/             # MongoDB models (User, Job, etc.)
├── pages/              # Next.js pages (API routes and frontend)
├── public/             # Static files
├── Services/           # API call handlers
├── Store/              # State management (Context/Redux)
├── styles/             # Global styles
├── Utils/              # Utility functions
├── DB/                 # Database connection setup
├── .env                # Environment variables
├── next.config.js      # Next.js configuration
├── tailwind.config.js  # Tailwind CSS configuration
└── package.json
```

🧑‍💻 Usage
👔 Employers
Post, manage, and review job applications with an intuitive dashboard.

💼 Job Seekers
Explore job listings, apply, and manage applications seamlessly.
🧩 Future Enhancements
🔔 Real-time notifications for job updates
🧭 Admin dashboard for system-wide management
🤖 AI-based job recommendations

📬 Contact

For queries or suggestions, reach out at:
📧 rawatrohan82@gmail.com
