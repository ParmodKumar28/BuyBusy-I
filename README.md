# Busy Buy (Context API Version)

An online store built with React, the Context API and Firebase. Shoppers can search and filter products, manage a cart, place orders and see their past orders.

This is the first version of the project. The newer one, [BuyBusy-II](https://github.com/ParmodKumar28/BuyBusy-II), uses Redux Toolkit and adds Razorpay payments.

![Busy Buy home page](docs/screenshots/home.png)

## Features

- Sign up, log in and log out with Firebase Authentication
- Search products by name
- Filter by price and category
- Add to cart, change quantity and remove items
- Place an order in one click
- Order history for every user

## Screenshots

*Product names and pictures shown here are sample data.*

**Price and category filters**

![Filtered products](docs/screenshots/filter.png)

**Cart**

![Cart with total price](docs/screenshots/cart.png)

**Order history**

![Orders page](docs/screenshots/orders.png)

**Sign in**

![Sign in page](docs/screenshots/login.png)

## Tech Stack

| Part | Technology |
| --- | --- |
| Frontend | React 18, React Router |
| State | Context API |
| Login and database | Firebase Authentication, Cloud Firestore |
| Product data | [Fake Store API](https://fakestoreapi.com) |
| Styling | CSS Modules |

## Getting Started

You need [Node.js](https://nodejs.org) and a [Firebase](https://console.firebase.google.com) project with Email/Password sign-in and Firestore turned on.

```bash
git clone https://github.com/ParmodKumar28/BuyBusy-I.git
cd BuyBusy-I
npm install
```

Create a `.env` file in the main folder with your Firebase settings:

```env
REACT_APP_FIREBASE_API_KEY=your_api_key
REACT_APP_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=your_project_id
REACT_APP_FIREBASE_STORAGE_BUCKET=your_storage_bucket
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
REACT_APP_FIREBASE_APP_ID=your_app_id
```

Start the app:

```bash
npm start
```

Open `http://localhost:3000` in your browser.

## Firestore Collections

| Collection | What it stores |
| --- | --- |
| `users` | Name and email of each user |
| `cart` | Items in each user's cart |
| `orders` | Orders placed by each user |

## Project Structure

```
src/
├── Components/   # Navbar, product card, filters, cart item
├── Context/      # User, product, cart and order state
├── Database/     # Firebase setup
├── Pages/        # Products, cart, orders, sign in, sign up
└── App.js        # Routes
```

## Author

**Parmod Kumar** – [@ParmodKumar28](https://github.com/ParmodKumar28)
