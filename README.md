# ThunderBoltt E-Commerce Project

ThunderBoltt is a multi-app e-commerce project for smartwatch products. It includes a customer-facing shop, an admin dashboard, and a Node.js backend connected to MongoDB Atlas.

## Project Overview

The project is split into three parts:

- `frontend` - Customer shop built with React and Create React App
- `admin` - Admin dashboard built with React and Vite
- `backend` - Express API connected to MongoDB Atlas and Stripe

## Features

### Customer Shop

- Browse products from MongoDB
- View product categories
- Add and remove items from cart
- User login and signup
- Checkout with Stripe
- View order history and profile
- Light and dark theme support

### Admin Dashboard

- View all products
- Add new products with image upload
- Update existing products
- Delete products
- View users and orders
- See dashboard statistics and charts

### Backend API

- Product CRUD endpoints
- User authentication endpoints
- Cart and order endpoints
- Image upload support
- Stripe checkout session support

## Tech Stack

- React
- React Router
- Node.js
- Express
- MongoDB Atlas
- Mongoose
- Stripe
- Multer
- Vite for the admin app

## Folder Structure

```text
ThunderBoltt/
├── backend/
├── frontend/
├── admin/
├── STARTUP_GUIDE.md
├── MONGODB_INTEGRATION.md
├── INTEGRATION_SUMMARY.md
└── QUICK_START.md
```

## Setup

### 1. Install dependencies

From each folder, install packages if needed:

```bash
cd backend
npm install

cd ../frontend
npm install

cd ../admin
npm install
```

### 2. Configure backend environment

The backend uses `backend/.env` for configuration.

Important values:

- `PORT=4000`
- `MONGO_URI=<MongoDB Atlas connection string>`
- `STRIPE_SECRET_KEY=<your Stripe secret key>`
- `JWT_SECRET=<your JWT secret>`

## Run the Project

Open three terminals and start each app separately.

### Backend

```bash
cd backend
npm start
```

Backend runs on `http://localhost:4000`.

### Frontend

```bash
cd frontend
npm start
```

Frontend runs on `http://localhost:3000`.

### Admin

```bash
cd admin
npm run dev
```

Admin runs on `http://localhost:5174`.

## API Endpoints

### Products

- `GET /allproducts`
- `GET /newcollections`
- `GET /smartwatchs`
- `POST /addproduct`
- `POST /updateproduct`
- `POST /removeproduct`
- `POST /upload`

### Users

- `POST /signup`
- `POST /login`
- `GET /getUsers`
- `POST /removeuser`
- `POST /updateuser`

### Cart

- `POST /addtocart`
- `POST /removefromcart`
- `POST /clearcart`
- `POST /getcart`

### Orders

- `POST /addtoorder`
- `GET /allorders`
- `GET /myorders`
- `POST /updateorderstatus`

### Address and Payment

- `POST /saveaddress`
- `GET /getaddress`
- `POST /create-checkout-session`

## MongoDB Data Flow

The app no longer relies on static product arrays for live data. Product data is fetched from MongoDB through the backend API.

- Frontend shop loads products from `/allproducts`
- Popular products load from `/smartwatchs`
- New collections load from `/newcollections`
- Admin dashboard manages the same live MongoDB data

## Static Data Status

These old static files are deprecated and no longer used for live product data:

- `frontend/src/Components/Assets/all_product.js`
- `frontend/src/Components/Assets/new_collections.js`
- `frontend/src/Components/Assets/data.js`
- `admin/src/Components/Assets/all_product.js`
- `admin/src/assets/all_product.js`

## Useful Commands

### Backend

```bash
npm start
npm run fix:categories
npm run upload:assets
```

### Frontend

```bash
npm start
npm run build
npm run test
```

### Admin

```bash
npm run dev
npm run build
npm run preview
```

## Notes

- Product images are stored in `backend/upload/images`
- The backend enables CORS for the frontend and admin apps
- JWT tokens are used for authentication
- Do not commit `backend/.env`

## Status

The project is configured to run with MongoDB Atlas and live product data.
