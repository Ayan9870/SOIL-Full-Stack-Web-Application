# SOIL Full Stack Web Application

---

## Project Overview

A comprehensive e-commerce platform focused on sustainable organic products, featuring an intuitive shopping interface, real-time updates, and a powerful admin dashboard for backend management. The platform enables users to browse eco-friendly product categories, view detailed item information, manage carts, and complete purchases securely. On the administrative side, the dashboard supports product management, order tracking, inventory updates, and user activity monitoring in real time. Built with scalability and user experience in mind, the system combines responsive design, dynamic content rendering, and efficient data handling to deliver a seamless online shopping experience aligned with sustainability goals.

---

## Access to Code 🔒

The source code for this project is **private** and available upon request.  

If you're an **employer** or **recruiter** and would like to review the code, please **request access via email** at **ayanhashmi205@yahoo.com**.

---

## Installation 📦

#### Prerequisites
- Node.js 16+ and npm
- React 18+ or React TypeScript
- MySQL Cloud Database access
- Git and GitHub account
- Express.js and Sequelize ORM (or TypeORM)

#### Clone this repo

```bash
git clone https://github.com/ayan9870/soil-full-stack-web-application.git
cd soil-full-stack-web-application
```

#### Setup Backend (Node.js + Express)
```bash
cd backend
npm install
npm install express sequelize mysql2 bcryptjs jsonwebtoken
npm install cors dotenv helmet express-rate-limit
```

#### Setup Frontend (React)
```bash
cd frontend
npm install
npm install axios react-router-dom
npm install @mui/material @emotion/react @emotion/styled
```

#### Setup Admin Dashboard
```bash
cd admin-dashboard
npm install
npm install @apollo/client graphql
npm install recharts react-chartjs-2 chart.js
```

#### Environment Configuration
Create `.env` files in backend directory:
```env
DB_HOST=rmit.australiaeast.cloudapp.azure.com
DB_NAME=your_database_name
DB_USER=your_username
DB_PASSWORD=your_password
JWT_SECRET=your_jwt_secret
```

#### Database Setup
```bash
cd backend
npm run migrate
npm run seed
```

#### Run Development Servers
```bash
# Backend API
cd backend && npm start

# Frontend React App
cd frontend && npm start

# Admin Dashboard
cd admin-dashboard && npm start
```

---

## Features 📋

### Core User Features
* **User Authentication** - Secure sign-up and sign-in with hashed passwords
* **Profile Management** - Edit personal information with database persistence
* **Product Catalog** - Browse standard and special organic products
* **Shopping Cart** - Add, remove, and update items with real-time totals
* **Product Reviews** - Rate and review products with 5-star system
* **Review Management** - Edit and delete your own reviews
* **User Following** - Follow and unfollow other users
* **Responsive Design** - Professional styling across all devices

### Advanced Shopping Features
* **Dual Product Types** - Standard and special product categories
* **Cart Persistence** - Shopping cart data stored in database
* **Secure Checkout** - Complete purchase workflow with validation
* **Order Management** - Track purchase history and order status
* **Real-time Updates** - Dynamic cart and inventory updates

### Admin Dashboard Features
* **User Management** - Block/unblock users with admin controls
* **Product Management** - Add, edit, and delete products
* **Review Moderation** - Delete inappropriate reviews with notifications
* **Real-time Analytics** - Live metrics with GraphQL subscriptions
* **Visual Metrics** - Charts and graphs for user engagement data
* **Recent Reviews Feed** - Latest 2-3 reviews with real-time updates

### Security & Validation
* **Password Hashing** - Secure bcrypt password storage
* **JWT Authentication** - Token-based session management
* **Input Validation** - Client-side and server-side validation
* **Unique Constraints** - Prevent duplicate email/username registration
* **Rate Limiting** - API protection against abuse

---

## Technology Stack 🔧

### Frontend
* **React** - Component-based UI framework
* **React Router** - Client-side routing and navigation
* **Axios** - HTTP client for API communication
* **Material-UI** - Professional component library
* **CSS3** - Custom styling and responsive design

### Backend
* **Node.js** - JavaScript runtime environment
* **Express.js** - Web application framework
* **Sequelize ORM** - Object-relational mapping for MySQL
* **MySQL** - Cloud database hosted on Azure
* **JWT** - JSON Web Token authentication
* **bcryptjs** - Password hashing and security

### Admin Dashboard
* **React** - Separate admin interface
* **GraphQL** - Query language for API operations
* **Apollo Client** - GraphQL client with caching
* **Chart.js** - Data visualization and metrics
* **GraphQL Subscriptions** - Real-time data updates

### Development Tools
* **GitHub** - Version control and collaboration
* **Jest** - Unit testing framework
* **ESLint** - Code quality and style enforcement
* **Prettier** - Code formatting and consistency

---

## User Interface Design 🎨

### Main Website
* **Homepage** - Featured products and hero section
* **Product Catalog** - Grid layout with filtering and search
* **Product Details** - Individual product pages with reviews
* **Shopping Cart** - Sidebar cart with quantity controls
* **User Profile** - Account management and order history
* **Authentication** - Clean login/register forms

### Admin Dashboard
* **Analytics Overview** - Key metrics and performance indicators
* **User Management** - Table view with block/unblock actions
* **Product Management** - CRUD operations for product catalog
* **Review Moderation** - Review approval and deletion tools
* **Real-time Feed** - Live updates of user activity

### Responsive Design
* **Mobile-First** - Optimized for all screen sizes
* **Professional Styling** - Clean, modern interface design
* **Consistent Branding** - Cohesive color scheme and typography
* **Accessibility** - WCAG compliant design principles

---

## Testing & Quality Assurance 📤

### Unit Testing
* **Shopping Cart Tests** - Add, remove, update functionality
* **Review System Tests** - CRUD operations and validation
* **Authentication Tests** - Login, registration, and security
* **API Endpoint Tests** - Request/response validation

### Code Quality
* **ESLint Configuration** - Consistent coding standards
* **Prettier Integration** - Automated code formatting
* **Documentation** - Comprehensive inline comments
* **Git Workflow** - Feature branches and pull requests

---

## Performance Optimization ⚡

### Frontend Performance
* **Code Splitting** - Lazy loading for optimal bundle size
* **Image Optimization** - Compressed assets from free sources
* **Caching Strategy** - Browser and API response caching
* **Responsive Images** - Adaptive image loading

### Backend Performance
* **Database Indexing** - Optimized query execution
* **Connection Pooling** - Efficient database connections
* **API Response Compression** - Reduced payload sizes
* **GraphQL Optimization** - Efficient data fetching

---

## Deployment & DevOps 🚀

### GitHub Integration
* **Repository Structure** - Organized multi-project setup
* **Branching Strategy** - Feature-based development workflow
* **Commit Standards** - Meaningful commit messages
* **Documentation** - Comprehensive README and comments

### Asset Management
* **Free Resources** - Unsplash images, Google Icons, Flaticon
* **Professional Design** - No lorem ipsum, meaningful content
* **Asset Optimization** - Compressed images and icons
* **CDN Integration** - Fast asset delivery

---

## Author ✨

| <a href="https://github.com/ayan9870" target="_blank">**Muhammad Ayan Hashmi**</a> |
|:--:|
| ![Ayan Hashmi](https://github.com/ayan9870.png?size=100) |
| [`github.com/ayan9870`](https://github.com/ayan9870) |

---

## License
[![License](http://img.shields.io/:license-mit-blue.svg?style=flat-square)](http://badges.mit-license.org)

- **[MIT license](http://opensource.org/licenses/mit-license.php)**
