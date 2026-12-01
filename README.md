# NexusPlay

Frontend for **NexusPlay**, a game store web application. Users can browse games, manage a shopping cart, and check out, while admins get a dashboard to manage products and view orders.

This app connects to the [NexusPlay API](https://github.com/Briestro/NexusPlay-backend).

## Tech Stack

- **Vue 3** (Composition API, `<script setup>`)
- **Vite** for development and builds
- **Vue Router** with route guards for protected pages
- **Pinia** for state management (auth and cart)
- **Axios** for API requests
- **Bootstrap 5** and **Bootstrap Icons** for styling

## Features

### Shoppers
- Register and log in
- Browse active games and search or filter by name and price
- View game details and add games to the cart
- Update quantities, remove items, and check out from the cart

### Admins
- Dashboard with a products tab and an orders tab
- Add and update products
- Archive and reactivate products
- View all customer orders, with product names and quantities

### General
- Role-based routing: guests, users, and admins see only the pages meant for them
- Login persists across page refreshes
- Responsive layout with a mobile navigation menu

## Getting Started

### Prerequisites

- Node.js 18 or later
- A running instance of the NexusPlay API

### Installation

```bash
git clone https://github.com/Briestro/NexusPlay-frontend.git
cd NexusPlay-frontend
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
VITE_JOB_TRACKER_API=http://localhost:3000
```

Set this to the base URL of your NexusPlay API, with no trailing slash. Vite reads it at build time, so restart the dev server or rebuild after changing it.

### Run

```bash
npm run dev
```

The app runs at `http://localhost:5173`.

### Build for Production

```bash
npm run build
npm run preview
```

## Project Structure

```
├── public/images/        # Game cover images
├── src/
│   ├── assets/           # Global styles
│   ├── components/       # Navbar and footer
│   ├── router/           # Routes and navigation guards
│   ├── stores/           # Pinia stores (auth, cart)
│   ├── utils/            # Helpers
│   └── views/            # Pages (Products, Cart, Admin, Login, Register...)
├── api.js                # Axios instance with auth token interceptor
├── vercel.json           # SPA rewrite rule for Vercel
└── vite.config.js
```

## Deployment

Hosted on **Vercel**, with the backend on **Render** and the database on **MongoDB Atlas**. Set `VITE_JOB_TRACKER_API` in the Vercel project settings to the backend URL. The `vercel.json` rewrite lets direct links and page refreshes work with Vue Router.

## Author

**Brian Kelly Roque**