# [Project Title]

## Team Members

- Abdulmumeen Ibrahim Adebayo
- Abdulrasheed Ibrahim

---

## 🚀 Live Demo

- **Live Application:** [Link to your deployed Vercel/Netlify/Render URL]
- **Backend API:** [Link to your live backend API endpoint URL, if separate]
- **Recorded Demo:** https://www.loom.com/share/ebf27213b860471982500b34532482d0.

---

## 🎯 The Problem

### Problem Statement

The challenge in modern digital banking is the slow, reactive nature of measuring customer satisfaction. Traditional methods, such as manually calculating CSAT and NPS scores, mean that insights arrive long after the customer's experience has passed. This puts companies in a position where they are always looking in the rearview mirror, unable to respond to customer feedback in real-time.

This project addresses this core problem by building an intelligent, real-time system that provides a "live pulse" of the customer experience, enabling immediate, data-driven action.

> **Example:** Online service companies often launch new features and updates without a clear, real-time mechanism for user feedback. This leaves them guessing about user sentiment and unable to respond directly to customer issues, resulting in a disconnected and inefficient feedback loop

### ✨ Our Solution

ARAT Feedback is an integrated feedback platform that provides a real-time listening channel. By collecting instant user reactions and using an AI engine to analyze sentiment, ARAT Feedback gives product teams a direct view into how new features are being received. It then goes one step further by providing a powerful reply system that allows administrators to send direct email replies to users from the dashboard, creating a proactive, closed-loop feedback system.

## 🛠️ Tech Stack

_List the major technologies, frameworks, and platforms you used to build your project._

- **Frontend:** Next.js (App Router), Tailwind CSS, shadcn/ui, Recharts
- **Backend:** Express.js, Node.js, Socket.IO, `bcryptjs`, `jsonwebtoken`
- **Database:** MySQL
- **Deployment:** Verce, Render
- **AI/APIs:** EmailJS (for email replies), AI-Simulated Engine (for sentiment and replies)

---

## ⚙️ How to Set Up and Run Locally (Optional)

### ⚙️ How to Set Up and Run Locally

Follow these steps to get the project running on your local machine.

#### 1. Backend Setup

1.  Navigate to your backend project directory.
2.  Install the required dependencies:
    ```bash
    npm install express socket.io mysql2 dotenv bcryptjs jsonwebtoken
    ```
3.  Set up your MySQL database by running the following SQL queries in your MySQL client:

    ```sql
    -- Create the users table
    CREATE TABLE `users` (
      `id` int NOT NULL AUTO_INCREMENT,
      `username` varchar(255) NOT NULL UNIQUE,
      `email` varchar(255) NOT NULL UNIQUE,
      `password` varchar(255) NOT NULL,
      `country` varchar(255) NULL,
      `role` varchar(50) NOT NULL DEFAULT 'user',
      `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
      PRIMARY KEY (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

    -- Create the feedback table
    CREATE TABLE `feedback` (
      `id` int NOT NULL AUTO_INCREMENT,
      `customer_id` int NOT NULL,
      `feedback_text` text NOT NULL,
      `rating` int DEFAULT NULL,
      `sentiment` varchar(50) DEFAULT NULL,
      `timestamp` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
      PRIMARY KEY (`id`),
      FOREIGN KEY (`customer_id`) REFERENCES `users` (`id`) ON DELETE CASCADE
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
    ```

4.  Create a `.env` file in the backend root directory and add your database credentials and JWT secret:
    ```
    DB_HOST=localhost
    DB_USER=your_mysql_username
    DB_PASSWORD=your_mysql_password
    DB_DATABASE=your_database_name
    PORT=3000
    JWT_SECRET=a_long_and_complex_secret_key_for_jwt
    ```
5.  Start the backend server:
    ```bash
    npm start
    ```

#### 2. Frontend Setup

1.  Navigate to your Next.js project directory.
2.  Install dependencies:
    ```bash
    npm install emailjs-com socket.io-client shadcn-ui recharts lucide-react sonner
    ```
3.  Set up the shadcn/ui components needed for the project:
    ```bash
    npx shadcn-ui@latest add card button progress badge dialog dropdown-menu input label textarea
    ```
4.  Create a `.env.local` file in the frontend root directory for any environment variables (e.g., your EmailJS credentials).
    ```
    NEXT_PUBLIC_EMAILJS_PUBLIC_KEY=YOUR_PUBLIC_KEY
    ```
5.  Start the frontend development server:
    ```bash
    npm run dev
    ```
