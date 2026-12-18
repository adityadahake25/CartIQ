# CartIQ – E-Commerce Product Discovery Platform

CartIQ is a modern e-commerce product discovery platform built using React.js, Node.js, Express.js, and MongoDB. It provides an intuitive shopping interface where users can explore products across multiple categories, view product details, and discover different product offerings.

The project currently focuses on building an attractive, responsive product browsing experience with MongoDB integration and REST API-based product retrieval. Additional e-commerce functionalities are planned for future development.

## Features

- **Modern Homepage:** Clean and visually appealing shopping interface.
- **Product Catalogue:** Browse a collection of products with images, brands, pricing, ratings, and discounts.
- **Category-Based Browsing:** Explore products across 10 different categories.
- **Product Details:** View detailed product descriptions, pricing, stock availability, delivery information, and return policies.
- **MongoDB Integration:** Product information is stored and retrieved from MongoDB.
- **REST APIs:** Express.js backend provides endpoints for retrieving all products, category-specific products, and individual product details.
- **Responsive UI:** Layouts designed to adapt to different screen sizes.
- **Reusable Components:** Organized React components for maintainable frontend development.

## Technology Stack

**Frontend**
- React.js
- JavaScript
- HTML5
- CSS3
- Vite
- React Router

**Backend**
- Node.js
- Express.js
- MongoDB
- Mongoose
- REST APIs

## Product Categories

CartIQ currently includes products from the following categories:

1. Grocery
2. Electronics
3. Clothing & Apparel
4. Beauty & Personal Care
5. Baby & Kids
6. Books & Media
7. Home & Kitchen
8. Office & Stationery
9. Pet Supplies
10. Sports & Outdoors

The product catalogue contains 203 predefined product records distributed across these categories.

## Project Structure

```text
CartIQ/
│
├── backend/
│   ├── config/
│   │   └── db.js
│   │
│   ├── init/
│   │   ├── allData/
│   │   │   ├── babyAndKids.js
│   │   │   ├── beautyAndPersonalCare.js
│   │   │   ├── booksAndMedia.js
│   │   │   ├── clothing.js
│   │   │   ├── electronics.js
│   │   │   ├── grocery.js
│   │   │   ├── homeAndKitchen.js
│   │   │   ├── officeAndStationery.js
│   │   │   ├── petSupplies.js
│   │   │   └── sportsAndOutdoors.js
│   │   └── index.js
│   │
│   ├── models/
│   │   └── Product.js
│   │
│   ├── routes/
│   │   └── productRoutes.js
│   │
│   ├── app.js
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── public/
│   │   ├── CategoryADTemplate/
│   │   ├── CategoryImages/
│   │   ├── CategoryList/
│   │   └── FeatureImages/
│   │
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   │   ├── CategoriesSection/
│   │   │   ├── featureSection/
│   │   │   ├── heroSection/
│   │   │   └── navbar/
│   │   │
│   │   ├── pages/
│   │   │   ├── allProducts/
│   │   │   ├── categoryPage/
│   │   │   ├── home/
│   │   │   └── showProduct/
│   │   │
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   │
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

## REST API Endpoints

The Express.js backend currently provides the following product retrieval endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products` | Retrieve all products |
| GET | `/api/products?category=grocery` | Retrieve products by category |
| GET | `/api/products/:id` | Retrieve an individual product |

**Base URL:** `http://localhost:7000`

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB (local installation or MongoDB Atlas account)

### 1. Clone the Repository

```bash
git clone https://github.com/adityadahake25/CartIQ.git
cd CartIQ
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
npm install
```

Create a `.env` file inside the backend directory:

```env
MONGO_URL=your_mongodb_connection_string
PORT=7000
```

Start the backend server:

```bash
npm start
```

The backend will run at:

```text
http://localhost:7000
```

### 3. Initialize the Product Database

The project includes predefined product data for all 10 categories.

The initialization script deletes existing product records before inserting the predefined catalogue.

Run the initialization script from the backend directory:

```bash
node init/index.js
```

**Note:** The current initialization script loads its environment file using `../.env`, whereas the server loads `.env` from its working directory. Make sure the MongoDB connection string is available at the path expected by the initialization script.

### 4. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
npm install
```

Start the development server:

```bash
npm run dev
```

Open the application in your browser:

```text
http://localhost:5173
```

## Current Development Status

CartIQ is currently under active development.

The existing implementation focuses on the frontend shopping experience, product catalogue, category navigation, product detail pages, and MongoDB-backed product retrieval.

Features such as shopping cart management, user authentication, wishlist, checkout, payment integration, and advanced shopping utilities are planned for future development.

## Future Enhancements

- User registration and authentication.
- Shopping cart and quantity management.
- Wishlist functionality.
- Product search and advanced filtering.
- Product sorting.
- Secure checkout and payment integration.
- AI-powered product recommendations.
- Product price tracking.
- Smart product comparison.
- User profiles and order management.

---

*CartIQ – Making product discovery smarter and shopping experiences better.*
