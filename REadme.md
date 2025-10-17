# 🏷️ Inventory Management API  

This API manages essential components of an inventory system — **Products**, **Orders**, and **Suppliers**.  
It supports CRUD operations to help users track stock levels, supplier information, and customer orders efficiently.

---

## ⚙️ Base URL  
```
http://localhost:3000/api
```

---

## 📦 1. Products  

### **POST /products**  
Create a new product.

**Request Body:**
```json
{
    "name": "Smart Light Bulb",
    "description": "WiFi-enabled LED bulb with energy monitoring",
    "price": 499.99,
    "stock": 120,
    "supplierId": "68f1b28987b7b1d38e63dc2f"
}
```

**Sample Response:**
```json
{
    "success": true,
    "message": "Product created successfully",
    "data": {
        "_id": "68f1b28987b7b1d38e63dc55",
        "name": "Smart Light Bulb",
        "price": 499.99,
        "stock": 120,
        "supplierId": "68f1b28987b7b1d38e63dc2f",
        "createdAt": "2025-10-17T03:10:00.000Z"
    }
}
```

---

### **GET /products**  
Retrieve all products.

**Sample Request:**
```
GET http://localhost:3000/api/products
```

**Sample Response:**
```json
{
    "success": true,
    "data": [
        {
            "_id": "68f1b28987b7b1d38e63dc55",
            "name": "Smart Light Bulb",
            "price": 499.99,
            "stock": 120
        },
        {
            "_id": "68f1b28987b7b1d38e63dc56",
            "name": "Smart Plug",
            "price": 299.99,
            "stock": 75
        }
    ]
}
```

---

### **DELETE /products/:id**  
Delete a product by ID.

**Sample Request:**
```
DELETE http://localhost:3000/apiproducts/68f1b28987b7b1d38e63dc55
```

**Sample Response:**
```json
{
    "success": true,
    "message": "Product deleted successfully"
}
```

---

## 📋 2. Orders  

### **POST /orders**  
Create a new order.

**Request Body:**
```json
{
    "customerName": "Alice Carter",
    "productId": "68f1b28987b7b1d38e63dc56",
    "quantity": 2,
    "totalPrice": 999.98,
    "status": "pending"
}
```

**Sample Response:**
```json
{
    "success": true,
    "message": "Order placed successfully",
    "data": {
        "_id": "68f1b28987b7b1d38e63dc70",
        "customerName": "Alice Carter",
        "status": "pending",
        "createdAt": "2025-10-17T03:15:00.000Z"
    }
}
```

---

### **GET /orders**  
Retrieve all orders.

**Sample Response:**
```json
{
    "success": true,
    "data": [
        {
            "_id": "68f1b28987b7b1d38e63dc70",
            "customerName": "Alice Carter",
            "status": "pending",
            "totalPrice": 999.98
        }
    ]
}
```

---

### **DELETE /orders/:id**  
Cancel or remove an order by ID.

**Sample Request:**
```
DELETE http://localhost:3000/api/orders/68f1b28987b7b1d38e63dc70
```

**Sample Response:**
```json
{
    "success": true,
    "message": "Order deleted successfully"
}
```

---

## 🏢 3. Suppliers  

### **POST /suppliers**  
Add a new supplier.

**Request Body:**
```json
{
    "name": "Tech Supplies Inc.",
    "contact": "John Smith",
    "email": "john@techsupplies.com",
    "phone": "+1-555-0123",
    "address": {
        "street": "123 Tech Street",
        "city": "San Francisco",
        "state": "CA",
        "zipCode": "94105",
        "country": "USA"
    },
    "status": "active"
}
```

**Sample Response:**
```json
{
    "success": true,
    "message": "Supplier added successfully",
    "data": {
        "_id": "68f1b28987b7b1d38e63dc2f",
        "name": "Tech Supplies Inc.",
        "status": "active",
        "createdAt": "2025-10-17T03:05:45.130Z"
    }
}
```

---

### **GET /suppliers**  
Retrieve all suppliers.

**Sample Response:**
```json
{
    "success": true,
    "data": [
        {
            "_id": "68f1b28987b7b1d38e63dc2f",
            "name": "Tech Supplies Inc.",
            "contact": "John Smith",
            "status": "active"
        },
        {
            "_id": "68f1b28987b7b1d38e63dc30",
            "name": "Global Electronics Ltd.",
            "contact": "Sarah Johnson",
            "status": "active"
        }
    ]
}
```

---

### **DELETE /suppliers/:id**  
Delete a supplier by ID.

**Sample Request:**
```
DELETE http://localhost:3000/api/suppliers/68f1b28987b7b1d38e63dc2f
```

**Sample Response:**
```json
{
    "success": true,
    "message": "Supplier deleted successfully"
}
```

---

## 🚀 Running the API  

You can test all endpoints in **Postman**:
1. Set the request method (POST / GET / DELETE).  
2. Use the correct endpoint (e.g., `/products`, `/orders`, `/suppliers`).  
3. Choose **Body → raw → JSON** for POST requests.  
4. Send the request and review the JSON response.

---

## 🧰 Tech Stack  
- **Node.js / Express.js** — API framework  
- **MongoDB / Mongoose** — Database and schema management  
- **Postman** — API testing tool  

---
