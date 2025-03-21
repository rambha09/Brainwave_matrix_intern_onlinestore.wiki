Welcome to the Brainwave_matrix_intern_onlinestore wiki!
CREATE DATABASE Online_store;
use Online_store;

# Customer Table

CREATE TABLE Customers (
   customer_ID INT PRIMARY KEY AUTO_INCREMENT,
   FirstName VARCHAR(50) NOT NULL,
   LastName VARCHAR(50) NOT NULL,
   Email VARCHAR(100) UNIQUE NOT NULL,
   Phone Varchar (20),
   Address VARCHAR (255),
   City VARCHAR (50),
   Countory VARCHAR (50),
   Postalcode  VARCHAR (20),
   RegistrationDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );

#PRODUCT Table 
CREATE TABLE products  (
productID INT PRIMARY KEY AUTO_INCREMENT,
ProductName VARCHAR (100) NOT NULL,
Description TEXT,
price Decimal (10,2) NOT NULL,
stockQuantity INT NOT NULL,
Manufacturer VARCHAR (100),
LastUpdated  TIMESTAMP DEFAULT CURRENT_TIMESTAMP  ON UPDATE CURRENT_TIMESTAMP
);

# Orders Table
CREATE TABLE Orders (
OrderID INT PRIMARY KEY AUTO_INCREMENT,
CustomerID INT,
OrderDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
TotalAmount Decimal (10,2) NOT NULL,
Status ENUM ('pending', 'processing ','shipped', 'Delivered','Cancelled') default 'pending',
shippingAddress VARCHAR (255),
FOREIGN KEY ( customerID ) REFERENCES Customers(customerID)
);

# order Details Table (to handle multiple products per order)
CREATE TABLE OrderDetails (
OderDetailID INT PRIMARY KEY AUTO_INCREMENT,
OrderID INT,
ProductID INT,
Quantity INT NOT NULL,
Unitprice Decimal (10,2) NOT NULL,
Subtotal Decimal (10,2) NOT NULL,
FOREIGN KEY (ORDER_ID) REFERENCES orders (orderID),
FOREIGN KEY (Product_id) REFERENCES products (productID)
);

 # Payment Table 
 CREATE TABLE payments (
 PaymentID INT PRIMARY KEY AUTO_INCREMENT,
 orderID INT,
 paymentDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
 paymentMethod ENUM ('Credit card','paymal','Bank transfer', 'cash on delivery') NOT NULL,
 Amount Decimal (10,2) NOT NULL,
 Status ENUM ('completed', 'pending','failed') DEFAULT 'Pending',
 FOREIGN KEY (orderId) REFERENCES orders (orderID)
 );
 
 #sample data insertion 
 # customers
 INSERT INTO customers (FirstName, LastName,Email,Phone,Address,city,country,postalcode) values
 ('roma','choubey','roma.choubey@gmail.com','123-456-7890','123 main st','bihar','india','10001'),
 ('priya','pandey','priya.pandey@gmail.com','987-654-3210','456 Elm st','bhopal','90001');
 
 #products
 INSERT INTO products (ProductName, Description , price, stockQuantity,category,manufacturer) VALUES
 ('Wireless Headphones', 'Noise -cancelling Bluetooth headphones',199.99,50,'Electronics','TechBrand'),
 ('laptop','15-inch Ultrabook with 55d',999.99,20,'Computers','computer0');
 
 
 #Sample Queries
 
 #....1 .place a new order
 INSERT INTO Orders (customerID,TotalAmount,Status, ShippingAddress) VALUES
 (1,449.98,'pending','123 main st', 'bihar india' '10001');
 
 
 INSERT INTO Orderdetails(customerid, totalamount, status, shippingaddress) VALUES
 ((Select last_insert_ID()),1,1,199.99,199.99),
 ((select last_insert_ID()),3,1,249,249,99);
 
 
 # 2 Retrieve all orders for a specific customer
 SELECT
 o.OrderID,
 o.OrderDate,
 o.TotalAmount,
 o.Status,
 p.ProductName,
 od.Quantity
 FROM
 Orders o
 join
 OrderDetails od on o. orderid-od.orderid
 join
 products p On od.productid-p.productID
 where
 o.customerid =1;
 
 # 3 find products with low stack
 select
 productid,
 productname,
 stockquantity
 from
 products
 WHERE
 stockQuantity <30 
 order by 
 stockQuantity asc;
 
 
 # 4 calculate total sales by category
 select
 p.category,
 sum(o.d.subtotal) As Totalsales,
 count(DISTINCT o.orderid) As numberoforders
 from
 orders o
 join 
 orderdetails od On o.orderid-od.orderid
 join
 products p on od.productid-p.productid
 Group by
 p.category
 order by 
 totalsales desc;
 
 
# 5 find customer who have made multiple orders 

select
c.customerid,
c.firstname,
c.lastname,
count(o.orderid) as totalorders
from
customers c
join
orders o on c.customerid-o.customerid
group by
c.customerid,c.firstname , c.lastname
having
totalorders > 1
ORDER BY 
Totalorders DESC;