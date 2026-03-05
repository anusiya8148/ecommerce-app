
# 🛒 Flask E-Commerce Store

A modern **full-stack E-Commerce web application** built using **Flask, SQLite, HTML, CSS, and JavaScript**.  
This project provides a complete shopping experience with **product browsing, cart system, user authentication, and admin dashboard**.

---

# 🚀 Features

## 👤 User Features
- 🔍 Search products by name, description, or category
- 📂 Filter products by category
- 🛒 Add products to cart
- 📦 Place orders
- 📋 View order history
- 🔐 User registration and login

## 🛠 Admin Features
- ➕ Add new products
- ✏ Edit existing products
- 🗑 Delete products
- 🔎 Filter products by category or search
- 📊 View product sales
- 📦 Manage orders

---

# 🧱 Tech Stack

### Backend
- Python
- Flask
- SQLite

### Frontend
- HTML
- CSS
- JavaScript

### Database
- SQLite

---

# 📂 Project Structure

```
project/
│
├── app.py
├── ecommerce.db
├── README.md
```

---

# 🗄 Database Tables

## Users
| Column | Description |
|------|-------------|
| id | User ID |
| email | User email |
| password | Hashed password |
| role | user / admin |

## Products
| Column | Description |
|------|-------------|
| id | Product ID |
| name | Product name |
| price | Product price |
| image | Product image URL |
| description | Product description |
| category | Product category |
| sales | Number of sales |

## Orders
| Column | Description |
|------|-------------|
| id | Order ID |
| user_id | User who placed order |
| items | Purchased product IDs |
| total | Order total |
| customer_name | Customer name |
| customer_address | Shipping address |
| status | Order status |

---

# ⚙ Installation

### 1. Clone the repository

```
https://github.com/anusiya8148/ecommerce-app.git

```

### 2. Navigate to the project folder

```
cd flask-ecommerce-store
```

### 3. Install Flask

```
pip install flask
```

### 4. Run the application

```
python app.py
```

### 5. Open in browser

```
http://127.0.0.1:5000
```

---

# 🛍 Sample Products Included

- Premium Cotton Shirt
- Wireless Headphones
- Running Shoes
- Leather Wallet
- Graphic T-Shirt

---

# 🔐 Authentication

Users can register as:

- Customer
- Admin

Admin users get access to the **Admin Dashboard** where they can manage products.

---

# 📦 API Endpoints

## Products

```
GET    /api/products
GET    /api/products/<id>
POST   /api/products
PUT    /api/products/<id>
DELETE /api/products/<id>
```

## Authentication

```
POST /api/register
POST /api/login
```

## Orders

```
GET  /api/orders
POST /api/orders
```

---

# 🎯 Future Improvements

- Product stock management
- Payment gateway integration
- Image upload system
- Order status updates
- Product ratings and reviews

---

# 👩‍💻 Author

**Anusiya R**

second-Year Student | Full Stack Learning Project

---

# 📜 License

This project is created for **educational purposes**.
