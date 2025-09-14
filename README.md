# eCommerce Web Application

A full-featured eCommerce web application built with JSP, Servlets, and MySQL, providing a complete online shopping experience with user authentication, product management, and secure checkout functionality.

## Description

This eCommerce web application is designed to provide a seamless online shopping experience for customers while offering essential business functionality for managing products and orders. Built using traditional Java web technologies, the application follows the MVC (Model-View-Controller) architecture pattern with JSP for views, Servlets for controllers, and MySQL for data persistence.

The application serves as a complete solution for small to medium-sized online retail businesses, featuring responsive design, secure user authentication, and intuitive shopping cart management. The system is optimized for performance and scalability while maintaining clean, maintainable code structure.

## Features

### Core Features
- **User Authentication System**
  - User registration with validation
  - Secure login/logout functionality
  - Session management
  - Password encryption

- **Product Management**
  - Dynamic product listing with pagination
  - Detailed product pages with images and descriptions
  - Product categories and filtering
  - Product search functionality

- **Shopping Cart System**
  - Add/remove products from cart
  - Update product quantities
  - Real-time price calculation
  - Persistent cart sessions

- **Checkout Process**
  - Order summary and review
  - Customer billing information
  - Order confirmation and tracking
  - Email notifications

- **User Dashboard**
  - Order history
  - Profile management
  - Address book management

### Additional Features
- Responsive design for mobile and desktop
- Input validation and error handling
- SQL injection prevention
- Cross-browser compatibility

## Tech Stack

### Backend Technologies
- **Java EE**: Core application framework
- **JSP (JavaServer Pages)**: Dynamic web page generation
- **Servlets**: HTTP request handling and business logic
- **JDBC**: Database connectivity and operations
- **MySQL**: Relational database management

### Frontend Technologies
- **HTML5**: Semantic markup and structure
- **CSS3**: Styling and responsive design
- **Bootstrap 4/5**: UI components and grid system
- **JavaScript**: Client-side interactivity and validation

### Development & Deployment
- **Apache Tomcat**: Servlet container and web server
- **Maven**: Dependency management and build automation
- **Git**: Version control system

## Installation & Setup

### Prerequisites
- Java Development Kit (JDK) 8 or higher
- Apache Tomcat 9.x or higher
- MySQL 8.0 or higher
- IDE (Eclipse, IntelliJ IDEA, or NetBeans)
- Maven 3.6 or higher

### Step-by-Step Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/yourusername/ecommerce-webapp.git
   cd ecommerce-webapp
   ```

2. **Database Configuration**
   - Install and start MySQL server
   - Create a new database named `ecommerce_db`
   - Import the provided SQL schema (see Database Setup section)

3. **Configure Database Connection**
   - Navigate to `src/main/java/com/ecommerce/util/DatabaseUtil.java`
   - Update database credentials:
   ```java
   private static final String URL = "jdbc:mysql://localhost:3306/ecommerce_db";
   private static final String USERNAME = "your_username";
   private static final String PASSWORD = "your_password";
   ```

4. **Build the Project**
   ```bash
   mvn clean compile
   mvn package
   ```

5. **Deploy to Tomcat**
   - Copy the generated WAR file from `target/` directory to Tomcat's `webapps/` folder
   - Or configure your IDE to deploy directly to Tomcat

6. **Start the Application**
   - Start Tomcat server
   - Access the application at `http://localhost:8080/ecommerce-webapp`

## Database Setup

### Create Database Schema

Execute the following SQL scripts in your MySQL database:

```sql
-- Create Database
CREATE DATABASE IF NOT EXISTS ecommerce_db;
USE ecommerce_db;

-- Users Table
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    phone VARCHAR(15),
    address TEXT,
    city VARCHAR(50),
    state VARCHAR(50),
    zip_code VARCHAR(10),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Categories Table
CREATE TABLE categories (
    category_id INT PRIMARY KEY AUTO_INCREMENT,
    category_name VARCHAR(100) NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Products Table
CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(200) NOT NULL,
    description TEXT,
    price DECIMAL(10,2) NOT NULL,
    stock_quantity INT DEFAULT 0,
    category_id INT,
    image_url VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);

-- Orders Table
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    total_amount DECIMAL(10,2) NOT NULL,
    order_status ENUM('Pending', 'Processing', 'Shipped', 'Delivered', 'Cancelled') DEFAULT 'Pending',
    shipping_address TEXT,
    billing_address TEXT,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

-- Order Items Table
CREATE TABLE order_items (
    item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    total_price DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);

-- Shopping Cart Table (for persistent cart)
CREATE TABLE shopping_cart (
    cart_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT DEFAULT 1,
    added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    UNIQUE KEY unique_user_product (user_id, product_id)
);
```

### Sample Data

```sql
-- Insert Sample Categories
INSERT INTO categories (category_name, description) VALUES
('Electronics', 'Electronic devices and gadgets'),
('Clothing', 'Fashion and apparel'),
('Books', 'Books and educational materials'),
('Home & Garden', 'Home improvement and garden supplies');

-- Insert Sample Products
INSERT INTO products (product_name, description, price, stock_quantity, category_id, image_url) VALUES
('Smartphone X1', 'Latest smartphone with advanced features', 699.99, 50, 1, '/images/smartphone-x1.jpg'),
('Cotton T-Shirt', 'Comfortable cotton t-shirt in various colors', 29.99, 100, 2, '/images/cotton-tshirt.jpg'),
('Programming Guide', 'Complete guide to modern programming', 49.99, 25, 3, '/images/programming-guide.jpg'),
('Garden Tool Set', 'Essential tools for gardening enthusiasts', 89.99, 30, 4, '/images/garden-tools.jpg');
```

## Usage

### Getting Started

1. **User Registration**
   - Navigate to `/register.jsp`
   - Fill in personal details and create account
   - Receive confirmation email (if configured)

2. **User Login**
   - Access `/login.jsp`
   - Enter email and password
   - Redirected to dashboard or previous page

3. **Browse Products**
   - Visit home page to see featured products
   - Use category navigation for specific product types
   - Utilize search functionality for quick product discovery

4. **Add to Cart**
   - Click "Add to Cart" on product pages
   - View cart contents in dropdown or dedicated cart page
   - Update quantities or remove items as needed

5. **Checkout Process**
   - Review cart contents and total amount
   - Provide shipping and billing information
   - Confirm order and receive order number

6. **Order Management**
   - View order history in user dashboard
   - Track order status and delivery updates

## Screenshots

*Note: Add screenshots of the following pages when available*

- Homepage with product grid
- User registration and login pages
- Product detail page with add to cart functionality
- Shopping cart page with item management
- Checkout process flow
- User dashboard and order history
- Mobile responsive views

## Folder Structure

```
ecommerce-webapp/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── ecommerce/
│   │   │           ├── controller/          # Servlet controllers
│   │   │           │   ├── AuthController.java
│   │   │           │   ├── ProductController.java
│   │   │           │   ├── CartController.java
│   │   │           │   └── OrderController.java
│   │   │           ├── model/               # Data models/entities
│   │   │           │   ├── User.java
│   │   │           │   ├── Product.java
│   │   │           │   ├── Order.java
│   │   │           │   └── CartItem.java
│   │   │           ├── dao/                 # Data Access Objects
│   │   │           │   ├── UserDAO.java
│   │   │           │   ├── ProductDAO.java
│   │   │           │   └── OrderDAO.java
│   │   │           ├── service/             # Business logic services
│   │   │           │   ├── UserService.java
│   │   │           │   ├── ProductService.java
│   │   │           │   └── OrderService.java
│   │   │           └── util/                # Utility classes
│   │   │               ├── DatabaseUtil.java
│   │   │               ├── PasswordUtil.java
│   │   │               └── ValidationUtil.java
│   │   └── resources/
│   │       └── database.properties          # Database configuration
│   └── test/                                # Unit tests
├── webapp/
│   ├── WEB-INF/
│   │   ├── web.xml                          # Web application configuration
│   │   └── lib/                             # JAR dependencies
│   ├── css/
│   │   ├── bootstrap.min.css
│   │   └── custom.css                       # Custom stylesheets
│   ├── js/
│   │   ├── bootstrap.min.js
│   │   └── main.js                          # Custom JavaScript
│   ├── images/                              # Product and UI images
│   ├── jsp/                                 # JSP view pages
│   │   ├── common/
│   │   │   ├── header.jsp
│   │   │   └── footer.jsp
│   │   ├── auth/
│   │   │   ├── login.jsp
│   │   │   └── register.jsp
│   │   ├── product/
│   │   │   ├── list.jsp
│   │   │   └── detail.jsp
│   │   ├── cart/
│   │   │   └── cart.jsp
│   │   └── order/
│   │       ├── checkout.jsp
│   │       └── confirmation.jsp
│   └── index.jsp                            # Homepage
├── pom.xml                                  # Maven configuration
├── README.md
└── .gitignore
```

## Future Enhancements

### Planned Features
- **Payment Gateway Integration**
  - PayPal, Stripe, and credit card processing
  - Secure payment handling and PCI compliance
  - Multiple currency support

- **Admin Panel**
  - Product management interface
  - Order management and fulfillment
  - User management and analytics
  - Inventory tracking and alerts

- **Advanced Search & Filtering**
  - Elasticsearch integration for better search
  - Advanced filtering by price, brand, rating
  - Search suggestions and autocomplete

- **User Experience Improvements**
  - Product reviews and ratings system
  - Wishlist functionality
  - Product recommendations
  - Email notifications for order updates

- **Performance & Scalability**
  - Redis caching implementation
  - CDN integration for static assets
  - Database optimization and indexing
  - Load balancing configuration

- **Mobile Application**
  - Native mobile app development
  - Push notifications
  - Offline browsing capabilities

- **Analytics & Reporting**
  - Sales analytics dashboard
  - Customer behavior tracking
  - Inventory reports
  - Revenue analytics

### Technical Improvements
- Migration to Spring Boot framework
- RESTful API development
- Microservices architecture
- Docker containerization
- CI/CD pipeline setup

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

### MIT License

```
Copyright (c) 2025  Chandrakanta Jena

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## Support

For support and questions, please contact:
- GitHub Issues: [Create an issue](https://github.com/yourusername/ecommerce-webapp/issues)
- Documentation: [Wiki](https://github.com/yourusername/ecommerce-webapp/wiki)

---

**Made with ❤️ by Chandrakanta Jena
