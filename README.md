# 📦 CoreInventory – Real-Time Inventory Management System

CoreInventory is a **web-based Inventory Management System (IMS)** built using **React, FastAPI, and Flask**.
It helps track products, manage stock operations, generate receipts, and monitor inventory activity in real time.

---

# 🚀 Features

* 🔐 **User Authentication**

  * Signup and Login system
  * Token-based authentication

* 📊 **Inventory Dashboard**

  * Overview of products
  * Low stock monitoring
  * Activity insights

* 📦 **Product Management**

  * Add and view products
  * Monitor stock levels

* 🧾 **Receipt Generation**

  * Receive stock from vendors
  * Automatic **PDF receipt download**

* 🔄 **Stock Operations**

  * Receipts
  * Deliveries
  * Transfers
  * Adjustments

* 📜 **Move History**

  * Complete log of inventory movement

* 👤 **User Profile**

  * Displays logged-in user information
  * Logout functionality

---

# 🛠️ Tech Stack

### Frontend

* React.js
* Axios
* TailwindCSS

### Backend

* FastAPI (Authentication service)
* Flask (Inventory service)

### Libraries

* jsPDF
* Flask-CORS

---

# 📂 Project Structure

```
coreinventory
│
├── backend
│   ├── auth
│   │   └── main.py
│   │
│   └── inventory
│       ├── app.py
│       └── dashboard.html
│
├── frontend
│   ├── src
│   ├── public
│   ├── package.json
│   └── package-lock.json
│
├── backend/requirements.txt
└── README.md
```

---

# ⚙️ Installation

Clone the repository:

```
git clone https://github.com/yourusername/coreinventory.git
```

Navigate into the project:

```
cd coreinventory
```

---

# 📦 Install Backend Dependencies

```
pip install -r backend/requirements.txt
```

---

# ▶️ Running the Project

Open **three terminals** and run the following commands.

### 1️⃣ Start Authentication Server

```
cd backend/auth
uvicorn main:app --host 127.0.0.1 --port 8001
```

---

### 2️⃣ Start Inventory Server

```
cd backend/inventory
python app.py
```

---

### 3️⃣ Start Frontend

```
cd frontend
npm install
npm start
```

---

# 🌐 Access the Application

Open your browser:

```
http://localhost:3000
```

Login or create an account to access the dashboard.

---

# 📸 Screens

Main components include:

* Login Page
* Signup Page
* Inventory Dashboard
* Product Management
* Receipt Generation
* Movement History
* User Profile

---

# 👨‍💻 Author

**Tanishq Kapse**

Computer Science Engineering Student
Interested in **AI, Machine Learning, and Full-Stack Development**

---

# ⭐ Future Improvements

* Excel export for inventory
* Role-based user permissions
* Cloud deployment
* Advanced analytics dashboard

---

# 📄 License

This project is built for **educational and academic purposes**.
