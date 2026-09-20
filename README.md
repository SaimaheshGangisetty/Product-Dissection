# 🍽️ Zomato SQL Database Project

## 📌 Project Overview

This project is a **SQL database design for Zomato**, a food discovery, ordering, and delivery platform.

The project models the major activities of a food-delivery platform, including:

* 👤 User management
* 🏪 Restaurant management
* 🍴 Dish and menu management
* 🛵 Food orders
* ⭐ Restaurant reviews and ratings
* 💳 Payments
* ❤️ Favourite restaurants and dishes

The database is designed to represent how users interact with restaurants, place orders, make payments, write reviews, and save their favourite restaurants or dishes.

---

## 🎯 Project Objective

The main objective of this project is to design a **relational database schema** that represents the core operations of a food-delivery and restaurant-discovery platform.

The database helps manage:

* User information and delivery addresses
* Restaurant details and cuisines
* Restaurant menu items
* Customer orders
* Reviews and ratings
* Payment transactions
* Favourite restaurants and dishes

---

## 🏗️ Database Entities

The database consists of the following major entities:

### 1. Users

Stores customer account and registration information.

**Attributes:**

* `UserID` – Primary Key
* `Username`
* `Email`
* `Full_Name`
* `Phone_Number`
* `Registration_Date`
* `Address`

---

### 2. Restaurants

Stores information about restaurants available on the platform.

**Attributes:**

* `RestaurantID` – Primary Key
* `Name`
* `Location`
* `Cuisine_Type`
* `Average_Cost`
* `Opening_Hours`
* `Contact_Info`

---

### 3. Dishes

Stores menu items offered by restaurants.

**Attributes:**

* `DishID` – Primary Key
* `RestaurantID` – Foreign Key
* `Dish_Name`
* `Description`
* `Price`
* `Availability`

---

### 4. Orders

Stores food delivery or takeaway orders placed by users.

**Attributes:**

* `OrderID` – Primary Key
* `UserID` – Foreign Key
* `RestaurantID` – Foreign Key
* `Order_Date`
* `Status`
* `Total_Amount`

Possible order statuses include:

* Pending
* Preparing
* Delivered
* Cancelled

---

### 5. Reviews

Stores customer feedback and restaurant ratings.

**Attributes:**

* `ReviewID` – Primary Key
* `UserID` – Foreign Key
* `RestaurantID` – Foreign Key
* `Rating`
* `Comment`
* `Review_Date`

The rating is based on a **1–5 scale**.

---

### 6. Payments

Stores payment transaction information associated with orders.

**Attributes:**

* `PaymentID` – Primary Key
* `OrderID` – Foreign Key
* `Payment_Method`
* `Payment_Date`
* `Amount`
* `Payment_Status`

Supported payment methods represented in the project include:

* UPI
* Card
* Wallet
* COD

Payment statuses include:

* Success
* Failed
* Pending

---

### 7. Favourites

Tracks restaurants or dishes that users have marked as favourites.

**Attributes:**

* `FavouriteID` – Primary Key
* `UserID` – Foreign Key
* `RestaurantID` – Foreign Key, Nullable
* `DishID` – Foreign Key, Nullable
* `Marked_Date`

A favourite record can refer to either a restaurant or a dish.

---

## 🔗 Database Relationships

The main relationships in the database are:

```text
Users
  │
  ├── Places ────────────> Orders
  │                          │
  │                          └──> Payments
  │
  ├── Writes ─────────────> Reviews ─────> Restaurants
  │
  └── Marks Favourite ───> Restaurants / Dishes

Restaurants
  │
  └── Offers ─────────────> Dishes

Orders
  │
  └── Contains ──────────> Dishes
                         (via OrderItems)
```

### Relationship Summary

| Relationship          | Description                                               |
| --------------------- | --------------------------------------------------------- |
| Users → Orders        | A user can place multiple orders                          |
| Users → Reviews       | A user can write multiple reviews                         |
| Users → Favourites    | A user can favourite multiple restaurants or dishes       |
| Restaurants → Dishes  | A restaurant can offer multiple dishes                    |
| Restaurants → Reviews | A restaurant can receive multiple reviews                 |
| Orders → Dishes       | An order can contain multiple dishes through `OrderItems` |
| Orders → Payments     | Each order is linked to one payment                       |

The relationships and cardinalities are based on the ER/data model described in the project document.

---

## 🗂️ Database Schema

The overall database can be represented as:

```text
Users
 ├── UserID (PK)
 ├── Username
 ├── Email
 ├── Full_Name
 ├── Phone_Number
 ├── Registration_Date
 └── Address

Restaurants
 ├── RestaurantID (PK)
 ├── Name
 ├── Location
 ├── Cuisine_Type
 ├── Average_Cost
 ├── Opening_Hours
 └── Contact_Info

Dishes
 ├── DishID (PK)
 ├── RestaurantID (FK)
 ├── Dish_Name
 ├── Description
 ├── Price
 └── Availability

Orders
 ├── OrderID (PK)
 ├── UserID (FK)
 ├── RestaurantID (FK)
 ├── Order_Date
 ├── Status
 └── Total_Amount

Reviews
 ├── ReviewID (PK)
 ├── UserID (FK)
 ├── RestaurantID (FK)
 ├── Rating
 ├── Comment
 └── Review_Date

Payments
 ├── PaymentID (PK)
 ├── OrderID (FK)
 ├── Payment_Method
 ├── Payment_Date
 ├── Amount
 └── Payment_Status

Favourites
 ├── FavouriteID (PK)
 ├── UserID (FK)
 ├── RestaurantID (FK)
 ├── DishID (FK)
 └── Marked_Date
```

The project document identifies Users, Restaurants, Dishes, Orders, Reviews, Payments, and Favourites as the primary entities of the schema.

---

## 💡 Real-World Problems Addressed

The database is based on real-world problems addressed by Zomato, such as:

### 🔎 Restaurant Discovery

Users can discover restaurants using information such as cuisine, ratings, cost, and location.

### 🛵 Food Delivery

Users can place food orders and receive them without visiting the restaurant.

### ⭐ Trust & Transparency

Reviews and ratings allow users to make more informed restaurant choices.

### 🏪 Restaurant Visibility

Restaurants can reach a wider customer base through the platform.

### 💳 Digital Payments

Payment information can be stored and associated with individual orders.

These use cases are described in the original project document.

---

## 🧩 Key SQL Concepts Covered

This project can be used to demonstrate practical SQL and relational database concepts such as:

* Database design
* Tables
* Primary Keys
* Foreign Keys
* Relationships
* One-to-Many relationships
* Many-to-Many relationships
* Nullable foreign keys
* Data integrity
* Joins
* Aggregations
* Filtering and sorting
* Transaction-related data

---

## 📊 Possible SQL Analysis

Once the database is populated with data, it can be used to answer business questions such as:

* Which restaurants have the highest number of reviews?
* What is the average rating of each restaurant?
* Which dishes are offered by a particular restaurant?
* What orders were placed by a particular user?
* What is the total amount spent by each user?
* Which payment methods are being used?
* Which restaurants have the most favourite marks?
* Which dishes are marked as favourites?
* What is the order status distribution?
* Which restaurants offer dishes at a particular price range?

---

## 🛠️ Technologies

**Database:** SQL / Relational Database

**Core Concepts:**

* DDL
* DML
* Primary Keys
* Foreign Keys
* Constraints
* Joins
* Aggregate Functions
* Subqueries
* Data Analysis

---

## 📁 Suggested Project Structure

```text
Zomato-SQL-Project/
│
├── README.md
├── schema.sql
├── insert_data.sql
├── queries.sql
└── ER_Diagram.png
```

---

## 📌 Conclusion

This project demonstrates how a real-world food delivery and restaurant discovery platform can be represented using a relational database.

By connecting **users, restaurants, dishes, orders, reviews, payments, and favourites**, the database provides a structured way to manage customer interactions, restaurant information, ordering, feedback, and payment transactions.

The project provides a practical foundation for learning and applying SQL database design concepts to a real-world use case.
