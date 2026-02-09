# Facility Booking System API

Backend API for the **Facility Booking System**, built using **Node.js** and **Express.js**. This API handles authentication, user management based on roles (Admin, Officer, User), facility inventory management, as well as borrowing processes and borrowing history records.

---

## 📌 Main Features

- 🔐 Login Authentication
- 👤 Role Management (Admin, Officer, User)
- 🏢 Facility Inventory Management
- 📝 Facility Borrowing & Borrowing History
- 📂 File Upload (optional)
- 🧪 JSON-based Mock Database

---

## 🛠️ Technologies Used

- **Node.js**
- **Express.js**
- **bcrypt** (password hashing)
- **Multer** (file upload handling)
- **JSON** (mock database)

---

## 📁 Project Structure

```
Facility_Booking_System_API/
├── app.js
├── package.json
├── controller/
│   ├── login.controller.js
│   ├── inventory.controller.js
│   ├── officer_and_user.controller.js
│   ├── admin/
│   │   └── admin.controller.js
│   ├── officers/
│   │   └── officer.controller.js
│   └── users/
│       └── user.controller.js
├── middleware/
│   ├── auth.js
│   └── upload.js
├── data/
│   ├── admin_list.json
│   ├── officer_list.json
│   ├── user_list.json
│   ├── inventory_list.json
│   └── borrowing_list.json
├── example_database/
│   ├── initialization_dbs_example.js
│   ├── admin_dbs_example.js
│   ├── officer_dbs_example.js
│   ├── user_dbs_example.js
│   └── inventory_example_dbs.js
├── test.js
└── test.json
```

---

## 🚀 How to Run the Project

### 1️⃣ Clone the Repository

```bash
git clone <repository-url>
cd Facility_Booking_System_API
```

### 2️⃣ Install Dependencies

```bash
npm install
```

### 3️⃣ Run the Server

```bash
node app.js
```

The server will run at:

```
http://localhost:3000
```

_(The port may vary depending on the configuration in app.js)_

---

## 🔑 Authentication

This API uses an **auth middleware** to protect certain endpoints.

- Login is handled via `login.controller.js`
- After successful login, users are verified based on their roles

---

## 👥 User Roles

### Admin

- Manage user data
- Manage facility inventory
- Monitor the system

### Officer

- Validate facility borrowing requests
- View borrowing lists and history

### User

- Submit facility borrowing requests
- View borrowing status

---

## 📦 Mock Database

This project uses **JSON files** as a temporary database:

- `admin_list.json`
- `officer_list.json`
- `user_list.json`
- `inventory_list.json`
- `borrowing_list.json`

The `example_database` folder is provided as a reference for initial data setup.

---

## 🧪 Testing

The `test.js` and `test.json` files are used for manual endpoint testing or data simulation.

---

## ⚠️ Notes

- This project still uses a **mock database** and is not yet connected to a real database (MongoDB/MySQL).
- Suitable for:
  - Academic assignments
  - System prototyping
  - REST API learning purposes

---

## 📄 License

This project is created for educational and internal development purposes.
