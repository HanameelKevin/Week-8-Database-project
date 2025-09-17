# Week-8-Database-project
This is an ecommerce database.

-- Create Database
CREATE DATABASE EcommerceDB;
USE EcommerceDB;

-- 1. Customers Table
CREATE TABLE Customers (
    CustomerID INT AUTO_INCREMENT PRIMARY KEY,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50) NOT NULL,
    Email VARCHAR(100) NOT NULL UNIQUE,
    Phone VARCHAR(20),
    Address VARCHAR(255),
    City VARCHAR(50),
    Country VARCHAR(50)
);

-- 2. Categories Table
CREATE TABLE Categories (
    CategoryID INT AUTO_INCREMENT PRIMARY KEY,
    CategoryName VARCHAR(100) NOT NULL UNIQUE
);

-- 3. Products Table
CREATE TABLE Products (
    ProductID INT AUTO_INCREMENT PRIMARY KEY,
    ProductName VARCHAR(100) NOT NULL,
    Price DECIMAL(10,2) NOT NULL,
    Stock INT NOT NULL,
    CategoryID INT,
    FOREIGN KEY (CategoryID) REFERENCES Categories(CategoryID)
);

-- 4. Orders Table
CREATE TABLE Orders (
    OrderID INT AUTO_INCREMENT PRIMARY KEY,
    CustomerID INT NOT NULL,
    OrderDate DATE NOT NULL,
    Status VARCHAR(50) DEFAULT 'Pending',
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);

-- 5. OrderItems Table
CREATE TABLE OrderItems (
    OrderItemID INT AUTO_INCREMENT PRIMARY KEY,
    OrderID INT NOT NULL,
    ProductID INT NOT NULL,
    Quantity INT NOT NULL,
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID),
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID),
    UNIQUE (OrderID, ProductID)
);

-- 6. Payments Table
CREATE TABLE Payments (
    PaymentID INT AUTO_INCREMENT PRIMARY KEY,
    OrderID INT NOT NULL UNIQUE,
    Amount DECIMAL(10,2) NOT NULL,
    PaymentDate DATE NOT NULL,
    Method VARCHAR(50) NOT NULL,
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
);

-- ============================
-- Insert Sample Data
-- ============================

-- Customers
INSERT INTO Customers (FirstName, LastName, Email, Phone, Address, City, Country) VALUES
('Kamau', 'Mwangi', 'kamau@example.com', '0722000001', 'Kenyatta Avenue 12', 'Nairobi', 'Kenya'),
('Achieng', 'Odhiambo', 'achieng@example.com', '0722000002', 'Moi Avenue 34', 'Mombasa', 'Kenya'),
('Otieno', 'Omondi', 'otieno@example.com', '0722000003', 'Kisumu Road 56', 'Kisumu', 'Kenya');

-- Categories
INSERT INTO Categories (CategoryName) VALUES
('Electronics'),
('Clothing'),
('Books');

-- Products
INSERT INTO Products (ProductName, Price, Stock, CategoryID) VALUES
('Smartphone', 25000.00, 50, 1),
('Laptop', 70000.00, 30, 1),
('T-Shirt', 1200.00, 100, 2),
('Novel', 800.00, 200, 3);

-- Orders
INSERT INTO Orders (CustomerID, OrderDate, Status) VALUES
(1, '2025-09-01', 'Shipped'),
(2, '2025-09-05', 'Pending'),
(3, '2025-09-10', 'Processing');

-- OrderItems
INSERT INTO OrderItems (OrderID, ProductID, Quantity) VALUES
(1, 1, 2), -- 2 Smartphones
(1, 4, 1), -- 1 Novel
(2, 2, 1), -- 1 Laptop
(2, 3, 2), -- 2 T-Shirts
(3, 4, 3); -- 3 Novels

-- Payments
INSERT INTO Payments (OrderID, Amount, PaymentDate, Method) VALUES
(1, 50800.00, '2025-09-02', 'M-Pesa'),
(2, 72400.00, '2025-09-06', 'Credit Card'),
(3, 2400.00, '2025-09-11', 'Cash');

-- ============================
-- Test Queries
-- ============================

-- 1. List all customers and their orders
SELECT c.FirstName, c.LastName, o.OrderID, o.OrderDate, o.Status
FROM Customers c
JOIN Orders o ON c.CustomerID = o.CustomerID;

-- 2. Show details of each order with products
SELECT o.OrderID, c.FirstName, c.LastName, p.ProductName, oi.Quantity, p.Price, (oi.Quantity * p.Price) AS Total
FROM Orders o
JOIN Customers c ON o.CustomerID = c.CustomerID
JOIN OrderItems oi ON o.OrderID = oi.OrderID
JOIN Products p ON oi.ProductID = p.ProductID;

-- 3. Show payments made for each order
SELECT o.OrderID, c.FirstName, c.LastName, pmt.Amount, pmt.Method, pmt.PaymentDate
FROM Payments pmt
JOIN Orders o ON pmt.OrderID = o.OrderID
JOIN Customers c ON o.CustomerID = c.CustomerID;

-- 4. Show total spending per customer
SELECT c.FirstName, c.LastName, SUM(pmt.Amount) AS TotalSpent
FROM Customers c
JOIN Orders o ON c.CustomerID = o.CustomerID
JOIN Payments pmt ON o.OrderID = pmt.OrderID
GROUP BY c.CustomerID;

-- 5. Show available products with their categories
SELECT p.ProductName, p.Price, p.Stock, cat.CategoryName
FROM Products p
JOIN Categories cat ON p.CategoryID = cat.CategoryID;

