# 🍽️ Restaurant Management System

A Full-Stack Restaurant Management System built using **Spring Boot**, **Angular**, **MySQL**, and **NG-ZORRO**.

This application allows **Admins to manage categories and products**, and **Users to browse food items and reserve tables online**.

---

# 🚀 Features

---

## 🔐 Authentication & Authorization

* User Registration
* User Login
* Admin Login
* JWT Token-based authentication
* Role-based access control (ADMIN / USER)
* Protected APIs using Spring Security

---

# 👨‍💼 Admin Features

## 📂 Category Management

* Add new category with image
* View all categories
* Search category by name
* Update category
* Delete category
* Image preview before upload

## 🍕 Product Management

* Add product under specific category
* Upload product image
* View products by category
* Update product details
* Delete product
* Price & description management
* Base64 image rendering in Angular

---

# 👤 User Features

## 🍽️ Browse Food Items

* View all food categories
* Click category to see products
* View product details (name, image, price, description)
* Clean card-based UI layout
* Responsive design

### 🔄 Working Flow

1. User logs in.
2. Angular fetches all categories from backend.
3. User selects a category.
4. Angular calls:

   ```
   GET /api/user/products/{categoryId}
   ```
5. Backend returns product list.
6. Images are converted to Base64.
7. Products displayed as cards.

---

## 🪑 Table Reservation System

### ✨ Features

* Reserve a table online
* Select date & time
* Enter number of guests
* Add special request
* View reservation status
* Admin can view all reservations

---

### 🔄 Reservation Working Flow

### 1️⃣ User Side

1. User fills reservation form.
2. Angular sends request:

```
POST /api/user/reservation
```

3. Backend:

   * Validates user
   * Saves reservation in database
   * Links reservation to logged-in user
4. Confirmation message shown.

---

### 2️⃣ Admin Side

* Admin views all reservations.
* Can see:

  * User name
  * Reservation date
  * Time
  * Number of guests
  * Special request
  * Admin can approve or disapprove request.

---

# ⚙️ How the Application Works

---

## 🧠 Complete System Flow

```
User/Admin Login
        ↓
JWT Token Generated
        ↓
Token Stored in LocalStorage
        ↓
Angular sends Bearer Token in Header
        ↓
Spring Security validates token
        ↓
Role-based access granted
        ↓
Database operations performed
        ↓
Response returned to Angular
        ↓
UI updates dynamically
```

---

# 🗄️ Database Structure

## Users Table

* id
* email
* password
* role

## Categories Table

* id
* name
* image

## Products Table

* id
* name
* price
* description
* image
* category_id (Foreign Key)

## Reservations Table

* id
* reservation_date
* reservation_time
* guests
* special_request
* user_id (Foreign Key)

---

# 🔐 Security Implementation

* Spring Security
* JWT Authentication Filter
* Stateless session management
* Role-based route protection
* CORS configured for Angular frontend

---

# 🎨 Frontend UI Features

* NG-ZORRO components
* Responsive grid layout
* Card-based product display
* Image preview before upload
* Loading spinner during API calls
* Form validations
* Clean modern design

---

# 🛠️ Tech Stack

## Backend

* Java
* Spring Boot
* Spring Data JPA (Hibernate)
* Spring Security
* MySQL
* Maven

## Frontend

* Angular (Standalone Components)
* NG-ZORRO
* TypeScript
* HTML5 + CSS3

---

# 📌 Future Improvements

* Online payment integration
* Order management system
* Cart system
* Email confirmation for reservation
* Admin dashboard analytics
* Docker deployment
* Cloud image storage (AWS / Cloudinary)

---

# 🙋‍♀️ Author

**Shraddha Patange**

⭐ If you like this project, please give it a star on GitHub!
