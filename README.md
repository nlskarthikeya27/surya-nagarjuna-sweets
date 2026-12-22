# 🍬 Surya Nagarjuna Sweets: Online Ordering Website

A full-stack MERN web app that lets customers of a family sweet shop in Bāpatla browse products and place **Cash on Delivery** orders online.

**Live site:** https://surya-nagarjuna-sweets.vercel.app

## Features
- Product catalog: sweets, hot items and ghee
- Category filters, sugar-free filter and price range slider
- Add to cart with quantity controls
- Checkout with name, phone and delivery address (Cash on Delivery)
- Orders saved permanently in MongoDB Atlas
- Password-protected admin page (`/admin`) to view all orders

## Tech Stack
| Layer | Technology |
|---|---|
| Frontend | React (Vite), Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas (Mongoose) |
| Hosting | Vercel (frontend), Render (backend) |

## How It Works
Customer (React) → REST API (Express on Render) → MongoDB Atlas

- `POST /api/orders`: places a new order
- `GET /api/orders`: returns all orders (used by the admin page)
- `GET /api/products`: product listing with filters

## Run Locally
```bash
# Backend
cd backend
npm install
# create a .env file with PORT and MONGO_URI
npm run dev

# Frontend
cd frontend
npm install
npm run dev
```

## Future Improvements
- Order status updates (Pending → Delivered)
- Secure backend authentication for admin
- WhatsApp notification on new orders
- Online payments

## Author
Karthikeya, CSE student
