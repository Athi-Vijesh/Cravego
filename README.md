# 🍔 CraveGo – Food Order Management System

## 📌 Project Description

CraveGo is a console-based Food Order Management System developed using Java. It allows users to place food orders, view existing orders, add food items, update order status, and cancel orders.

The project uses Object Serialization to store order details permanently in a file.

## 🚀 Features

- **Place New Order** – Create a new food order with customer details.
- **View Orders** – Display all available orders.
- **Add Food Items** – Add additional food items to existing orders.
- **Update Order Status** – Update the status of an order.
- **Cancel Order** – Cancel an eligible order.
- **Automatic Total Calculation** – Calculate the total price based on quantity and food price.
- **File Handling** – Save and retrieve order details using file storage.
- **Duplicate Order Validation** – Prevent duplicate order IDs.

## 🛠️ Technologies Used

- Java
- Object-Oriented Programming (OOP)
- Java Collections (ArrayList)
- File Handling
- Object Serialization

## 📂 Project Structure

```text
CraveGo/
│
├── Main.java
├── Order.java
├── OrderItem.java
├── OrderService.java
└── FileRepository.java
```

## 🍕 Food Menu

| Food Item | Price |
|---|---:|
| Pizza | ₹150 |
| Burger | ₹100 |
| Sandwich | ₹80 |
| Fried Rice | ₹120 |
| Pasta | ₹140 |
| Biryani | ₹180 |
| Noodles | ₹110 |
| Dosa | ₹60 |
| Shawarma | ₹130 |
| Ice Cream | ₹70 |

## ⚙️ How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/your-username/CraveGo.git
```

**Step 2:** Navigate to the project folder.

```bash
cd CraveGo
```

**Step 3:** Compile the Java files.

```bash
javac *.java
```

**Step 4:** Run the application.

```bash
java Main
```

## 💾 Data Storage

Order information is stored in a file named `cravego.dat` using Java Object Serialization.

This allows previously saved orders to be loaded when the application starts again.

## 🎯 Learning Outcomes

- Understanding Java OOP concepts.
- Implementing CRUD operations.
- Working with ArrayList collections.
- Performing file handling and serialization.
- Implementing real-world food ordering logic.

## 👨‍💻 Author

**Your Name**

GitHub: [Your GitHub Profile](https://github.com/your-username)

---

⭐ If you like this project, consider giving it a star!
