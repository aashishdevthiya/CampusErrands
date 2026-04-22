# CampusErrands

**CampusErrands** is a community-driven marketplace designed specifically for the **IIT Patna** campus. It allows students to outsource daily tasks (like library pick-ups or meal deliveries) to their peers in exchange for a specified bounty.

The project features a full authentication system, a live task board, and a mobile-ready interface wrapped in a native shell using Capacitor.

---

## ✨ Features

- **User Authentication**: Secure signup and login using `bcrypt` for password hashing and `express-session` for session management.
- **Task Marketplace**: A live board where students can post errands with a title, description, and bounty.
- **Claim & Complete Workflow**:
  - Students can claim available tasks.
  - Requesters can see the contact details of the tasker once a task is claimed.
  - Taskers can mark tasks as completed once finished.
- **Personal Dashboard**: A dedicated "My Tasks" view to track errands you've created versus errands you've accepted.
- **Responsive "Cyber-Dark" UI**: A custom-styled dark theme optimized for mobile viewing via a Capacitor shell.

---

## 🛠️ Tech Stack

- **Backend**: Node.js & Express.
- **Database**: MongoDB with Mongoose ODM.
- **Templating**: EJS (Embedded JavaScript).
- **Authentication**: Bcrypt & Express-Session.
- **Mobile Support**: Capacitor (Android/iOS integration).

---

## 📂 Project Structure

```text
.
├── models/
│   ├── Task.js         # Task schema (Title, Bounty, Status, Refs)
│   └── User.js         # User schema (Username, Email, Phone)
├── views/              # EJS Templates
│   ├── partials/       # Common Header/Footer
│   ├── index.ejs       # Main Task Board
│   ├── login.ejs       # Auth - Login
│   ├── signup.ejs      # Auth - Signup
│   ├── mytasks.ejs     # User Dashboard
│   └── new.ejs         # Create Task Form
├── app.js              # Server entry point & Routes
├── package.json        # Dependencies & Scripts
└── capacitor.config.json # Capacitor mobile configuration
