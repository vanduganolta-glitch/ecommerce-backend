# 🛒 E-commerce Backend API

A robust and scalable **E-commerce Backend API** built with Node.js and Express.js. This project handles core e-commerce functionalities like user management, product catalog, orders, and authentication, designed with clean architecture and RESTful best practices.

---

## 📌 Features

* 🔐 User authentication & authorization (JWT-based)
* 👤 User registration and login system
* 🛍 Product management (CRUD operations)
* 🛒 Cart functionality
* 📦 Order creation and management
* 💳 Payment integration (optional/extendable)
* 📡 RESTful API structure
* 🛠 Error handling & middleware support

---

## 🛠 Tech Stack

* **Node.js**
* **Express.js**
* **MongoDB** (or any database you used)
* **Mongoose**
* **JWT (JSON Web Token)**
* **bcrypt.js**

---

## 📂 Project Structure

```id="ks92hf"
ecommerce-backend/
│── server.js
│── package.json
│── /src
│    ├── config/
│    ├── controllers/
│    ├── models/
│    ├── routes/
│    ├── middleware/
│    └── utils/
│── README.md
```

---

## ⚙️ Installation & Setup

1. Clone the repository

```id="4d7g8p"
git clone https://github.com/VandanaChauhan01/ecommerce-backend.git
```

2. Navigate to project directory

```id="y7h2kl"
cd ecommerce-backend
```

3. Install dependencies

```id="m3j91p"
npm install
```

4. Create `.env` file and add:

```id="9x2kqp"
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

5. Start the server

```id="p1x9zw"
npm start
```

---

## 🔐 Authentication

* Uses **JWT-based authentication**
* Protected routes require a valid token in headers:

```id="q8z1ab"
Authorization: Bearer <your_token>
```

---

## 🔌 API Endpoints

### 👤 Auth Routes

| Method | Endpoint           | Description   |
| ------ | ------------------ | ------------- |
| POST   | /api/auth/register | Register user |
| POST   | /api/auth/login    | Login user    |

---

### 🛍 Product Routes

| Method | Endpoint          | Description        |
| ------ | ----------------- | ------------------ |
| GET    | /api/products     | Get all products   |
| GET    | /api/products/:id | Get single product |
| POST   | /api/products     | Create product     |
| PUT    | /api/products/:id | Update product     |
| DELETE | /api/products/:id | Delete product     |

---

### 🛒 Cart Routes

| Method | Endpoint  | Description    |
| ------ | --------- | -------------- |
| POST   | /api/cart | Add to cart    |
| GET    | /api/cart | Get cart items |

---

### 📦 Order Routes

| Method | Endpoint    | Description     |
| ------ | ----------- | --------------- |
| POST   | /api/orders | Create order    |
| GET    | /api/orders | Get user orders |

---

## 📈 Future Enhancements

* ✅ Payment Gateway Integration (Razorpay/Stripe)
* ✅ Admin dashboard
* ✅ Product search & filtering
* ✅ Image upload (Cloudinary)
* ✅ Order tracking system

---

## 🧪 Testing

You can test APIs using:

* Postman
* Thunder Client (VS Code)

---

## 🤝 Contributing

Contributions are welcome! Fork the repo and submit a pull request.

---

## 📬 Contact

**Vandana Chauhan**
📧 [vanduganolta@gmail.com](mailto:vanduganolta@gmail.com)
🔗 GitHub: https://github.com/VandanaChauhan01

---

## ⭐ Support

If you found this project useful, don’t forget to give it a ⭐ on GitHub!

---
