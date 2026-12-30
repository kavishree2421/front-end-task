# 🛒 ShopEase — E-Commerce Website

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Status](https://img.shields.io/badge/status-active-success.svg)
![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

A modern, responsive, full-stack e-commerce web application that lets customers browse products, manage a cart, place orders, and track purchases — while giving administrators a dashboard to manage inventory, orders, and customers.

> Replace **ShopEase** and any placeholder values (marked with `<...>` or `[...]`) with your own project details.

---

## 📑 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Environment Variables](#-environment-variables)
- [Running the App](#-running-the-app)
- [Project Structure](#-project-structure)
- [API Endpoints](#-api-endpoints)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## ✨ Features

### Customer
- 🔍 Search, filter, and sort products by category, price, and rating
- 🛍️ Product detail pages with image gallery, variants, and reviews
- 🛒 Persistent shopping cart and wishlist
- 🔐 Secure authentication (email/password + OAuth)
- 💳 Checkout with multiple payment methods (Stripe / PayPal / COD)
- 📦 Order history and real-time order tracking
- ⭐ Product ratings and reviews
- 📱 Fully responsive design for mobile, tablet, and desktop

### Admin
- 📊 Dashboard with sales, revenue, and order analytics
- 📦 Product management (create, edit, delete, inventory tracking)
- 🧾 Order management (status updates, refunds)
- 👥 Customer management
- 🏷️ Coupon and discount code management
- 📈 Low-stock and sales reports

### General
- 🌗 Light/dark theme
- 🌐 Internationalization (i18n) ready
- ♿ Accessible UI (WCAG 2.1 AA compliant)
- 🔎 SEO-friendly with meta tags and sitemap

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React, Next.js, Tailwind CSS |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB (Mongoose) / PostgreSQL |
| **Authentication** | JWT, bcrypt, NextAuth |
| **Payments** | Stripe, PayPal |
| **Image Storage** | Cloudinary / AWS S3 |
| **State Management** | Redux Toolkit / Zustand |
| **Testing** | Jest, React Testing Library, Supertest, Cypress |
| **DevOps** | Docker, GitHub Actions, Vercel / Render |

> Adjust this table to match the actual stack used in your project.

---

## 📋 Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) v18 or higher
- [npm](https://www.npmjs.com/) v9 or higher (or `pnpm` / `yarn`)
- [Git](https://git-scm.com/)
- [MongoDB](https://www.mongodb.com/) (local or [MongoDB Atlas](https://www.mongodb.com/atlas)) — or PostgreSQL if used
- A [Stripe](https://stripe.com/) account (for test payments)

---

## 🚀 Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```

2. **Install dependencies**

   ```bash
   # Install backend dependencies
   cd server
   npm install

   # Install frontend dependencies
   cd ../client
   npm install
   ```

3. **Configure environment variables**

   Copy the example files and fill in your values:

   ```bash
   cp server/.env.example server/.env
   cp client/.env.example client/.env.local
   ```

4. **Seed the database (optional)**

   ```bash
   cd server
   npm run seed
   ```

5. **Start the development servers**

   ```bash
   # Terminal 1 — Backend
   cd server
   npm run dev

   # Terminal 2 — Frontend
   cd client
   npm run dev
   ```

6. Open your browser at **http://localhost:3000** (frontend) and **http://localhost:5000** (API).

---

## 🔑 Environment Variables

### Backend (`server/.env`)

```env
NODE_ENV=development
PORT=5000

# Database
MONGO_URI=mongodb://localhost:27017/shopease
# or: DATABASE_URL=postgresql://user:password@localhost:5432/shopease

# Auth
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRES_IN=7d

# Payments
STRIPE_SECRET_KEY=sk_test_xxxxxxxxxxxxxxxx
STRIPE_WEBHOOK_SECRET=whsec_xxxxxxxxxxxxxxxx
PAYPAL_CLIENT_ID=your_paypal_client_id
PAYPAL_CLIENT_SECRET=your_paypal_client_secret

# Media
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Email
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password

# CORS
CLIENT_URL=http://localhost:3000
```

### Frontend (`client/.env.local`)

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_xxxxxxxxxxxxxxxx
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=your_cloud_name
```

> ⚠️ **Never commit your `.env` files.** Only commit `.env.example`.

---

## 🖥 Running the App

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server with hot reload |
| `npm run build` | Build for production |
| `npm start` | Start production server |
| `npm run lint` | Run ESLint |
| `npm test` | Run test suite |
| `npm run seed` | Seed database with sample data |

### Docker

```bash
docker compose up --build
```

The app will be available at `http://localhost:3000`.

---

## 📁 Project Structure

```text
shopease/
├── client/                   # Frontend (Next.js / React)
│   ├── public/               # Static assets
│   ├── src/
│   │   ├── app/              # Pages / routes
│   │   ├── components/       # Reusable UI components
│   │   ├── context/          # Auth, cart, theme providers
│   │   ├── hooks/            # Custom hooks
│   │   ├── lib/              # API client, utilities
│   │   └── styles/           # Global styles
│   └── package.json
├── server/                   # Backend (Express / Node.js)
│   ├── src/
│   │   ├── config/           # DB, env, third-party config
│   │   ├── controllers/      # Route handlers
│   │   ├── middleware/       # Auth, error handling, validation
│   │   ├── models/           # Database schemas
│   │   ├── routes/           # API routes
│   │   ├── services/         # Business logic
│   │   └── utils/            # Helpers
│   ├── tests/                # Backend tests
│   └── package.json
├── docker-compose.yml
├── .gitignore
├── .env.example
└── README.md
```

---

## 🔌 API Endpoints

Base URL: `http://localhost:5000/api`

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/auth/register` | Register a new user |
| `POST` | `/auth/login` | Log in and receive a token |
| `POST` | `/auth/logout` | Log out |
| `GET` | `/auth/me` | Get current user profile |

### Products
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/products` | List products (supports search, filter, pagination) |
| `GET` | `/products/:id` | Get a single product |
| `POST` | `/products` | Create a product *(Admin)* |
| `PUT` | `/products/:id` | Update a product *(Admin)* |
| `DELETE` | `/products/:id` | Delete a product *(Admin)* |

### Cart & Orders
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/cart` | Get the current user's cart |
| `POST` | `/cart` | Add an item to the cart |
| `PATCH` | `/cart/:itemId` | Update item quantity |
| `DELETE` | `/cart/:itemId` | Remove an item from the cart |
| `POST` | `/orders` | Create an order |
| `GET` | `/orders` | List the user's orders |
| `GET` | `/orders/:id` | Get order details |
| `PATCH` | `/orders/:id/status` | Update order status *(Admin)* |

### Payments
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/payments/create-checkout-session` | Create a Stripe checkout session |
| `POST` | `/payments/webhook` | Handle Stripe webhooks |

### Reviews
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/products/:id/reviews` | List reviews for a product |
| `POST` | `/products/:id/reviews` | Add a review |

> All protected routes require the header `Authorization: Bearer <token>`.

---

## 🧪 Testing

```bash
# Run all tests
npm test

# Run backend tests with coverage
cd server && npm run test:coverage

# Run frontend component tests
cd client && npm test

# Run end-to-end tests
npm run test:e2e
```

---

## 🚢 Deployment

### Frontend (Vercel)
1. Push your code to GitHub.
2. Import the repository into [Vercel](https://vercel.com/).
3. Set the root directory to `client`.
4. Add the frontend environment variables.
5. Deploy.

### Backend (Render / Railway / Heroku)
1. Create a new Web Service and connect your repository.
2. Set the root directory to `server`.
3. Build command: `npm install`
4. Start command: `npm start`
5. Add the backend environment variables.

### Database
- Use [MongoDB Atlas](https://www.mongodb.com/atlas) or a managed PostgreSQL provider (Neon, Supabase, RDS).
- Update `MONGO_URI` / `DATABASE_URL` in production.

### Docker
```bash
docker build -t shopease .
docker run -p 3000:3000 --env-file .env shopease
```

---

## 📸 Screenshots

| Home | Product | Cart | Checkout |
|------|---------|------|----------|
| ![Home](docs/screenshots/home.png) | ![Product](docs/screenshots/product.png) | ![Cart](docs/screenshots/cart.png) | ![Checkout](docs/screenshots/checkout.png) |

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "feat: add amazing feature"`
4. Push the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request.

Please follow the existing code style and include tests for new features.

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## 📬 Contact

- **Author:** <Your Name>
- **Email:** <your.email@example.com>
- **GitHub:** [@<your-username>](https://github.com/<your-username>)
- **Live Demo:** <https://your-demo-url.com>

---

<p align="center">Made with ❤️ by <Your Name></p>
