# 🛒 Amazon.ae Clone

A modern, full-featured **Amazon.ae-inspired** e-commerce storefront built as a single-file web application (`index.html`) with **Tailwind CSS**, **Vanilla JavaScript**, bilingual **English / Arabic (`LTR` & `RTL`)** support, **cross-device account authentication**, **Firebase / LocalStorage hybrid persistence**, checkout with payment method selection, order cancellation reasons, and one-click **Vercel** deployment.

---

## 📖 Overview

**Amazon.ae Clone** is a feature-rich e-commerce web application modeled closely after Amazon's shopping experience. It demonstrates modern frontend and serverless cloud practices by integrating account authentication, real-time cross-device data synchronization, multilingual `LTR`/`RTL` layout switching, promo codes, wishlists, customer reviews, and full order lifecycle management into a seamless, zero-build shopping platform.

The project emphasizes performance, clean UI polish, and ease of deployment—ready to run locally in any browser or deploy straight to **Vercel**.

---

## ✨ Features

- 🔐 **Account Authentication** (Sign Up, Sign In, Sign Out with credential validation)
- ☁️ **Cross-Device Cloud Sync** via Firebase Firestore with automatic `localStorage` fallback
- 🌐 **Bilingual English & Arabic (`EN / العربية`)** with dynamic `LTR` / `RTL` layout switching
- 🎠 **Auto-Playing Hero Carousel** (5 promotional banners with gradient overlays & indicator dots)
- 🛍️ **Browse 24 Products** across 5 departments (*Electronics, Luggage, Computers, Home & Kitchen, Fashion*)
- 🔍 **Live Search, Department Filter & Sorting** (Featured, Price Low→High, Price High→Low, Rating)
- ❤️ **Wishlist Management** (save/remove items with persistent state)
- 🛒 **Shopping Cart Drawer** with quantity controls & promo code support (`PRIME10` for 10% off)
- 💳 **Checkout with Payment Method Selection** (Card, Tabby 4×, Apple Pay, Cash on Delivery)
- 📦 **Authentic Order History** (starts empty—shows only real orders placed by the user)
- ❌ **Order Cancellation with Built-in Reasons** saved directly to the order record
- ⭐ **Customer Reviews** directly inside product detail modals
- 📱 **Fully Responsive Design** built with Tailwind CSS
- 🚀 **Zero-Build Single-File Deployment** optimized for Vercel

---

## 🌐 Live Demo

**Live Website**  
https://your-live-demo-link.vercel.app

---

## 🏗 Application Architecture

```text
                    User
                      │
                      ▼
       Single-File Storefront (index.html)
        Tailwind CSS + Vanilla JS + i18n
                      │
         ┌────────────┼──────────────┐
         ▼            ▼              ▼
  Auth & Session  State Store   Cloud / Local DB
  (Email & Pass) (window.state) (Firebase Firestore /
                                 localStorage fallback)
         │            │              │
         └────────────┼──────────────┘
                      ▼
               User Interface
       (Cart, Wishlist, Checkout, Orders)
```

---

## 🛠 Tech Stack

**Frontend**
- HTML5
- Tailwind CSS (CDN)
- Google Fonts (`Inter`)
- Vanilla JavaScript (ES6+)

**Authentication & Backend**
- Firebase Authentication & Firestore (`onSnapshot` real-time sync)
- Automatic `localStorage` fallback (for standalone / Vercel hosting)

**Media**
- Unsplash high-resolution product & banner photography (with `onerror` fallbacks)

**Deployment**
- Vercel (Static single-file hosting)

---

## 📂 Project Structure

```text
amazon-ae-clone/
├── index.html      # Complete single-file application (UI, styles, logic & backend)
└── README.md       # Project documentation
```

---

## 🚀 Getting Started

### Clone Repository
```bash
git clone https://github.com/hafidars/Amazon-Clone-Next.js-.git
cd Amazon-Clone-Next.js-
```

### Run Locally
No build step or `npm install` is required. Simply open `index.html` directly in any modern web browser.

### Deploy to Vercel

#### Option 1: Vercel CLI (Fastest)
```bash
npx vercel --prod
```
Accept the default prompts (Framework Preset: **Other**, Output Directory: **`.`**).

#### Option 2: GitHub + Vercel Dashboard
1. Push `index.html` and `README.md` to your GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Leave **Build Command** empty and **Output Directory** as default, then click **Deploy**.

---

## 🧩 Core Functionalities

**Authentication**
- Create Account (Sign Up) with duplicate-email protection
- Sign In with credential validation & inline error feedback
- Secure Sign Out & automatic session restoration

**Shopping**
- Browse 24 products across 5 departments
- Product detail modal with verified customer reviews
- Add to Cart, Buy Now, Remove from Cart & Quantity Management
- Promo Code redemption (`PRIME10` for 10% discount)

**Wishlist**
- Save and remove favorite products
- Persistent wishlist synced to user account

**Checkout & Orders**
- Protected checkout (requires sign-in before placing orders)
- Payment method selector (Credit/Debit Card, Tabby, Apple Pay, COD)
- Empty-by-default real order history
- Cancel Order workflow with built-in cancellation reasons

**Bilingual & Responsive UI**
- Instant English (`LTR`) ↔ Arabic (`RTL`) switching
- Designed to work seamlessly on:
  - Desktop
  - Laptop
  - Tablet
  - Mobile

---

## 🎯 Key Learning Outcomes

Through this project, I gained practical experience in:
- Building a complex, Amazon-inspired e-commerce storefront UI
- Client-side state management and reactive DOM rendering
- Bilingual internationalization (`i18n`) with dynamic `LTR`/`RTL` switching
- Hybrid cloud persistence (Firebase Firestore + `localStorage` fallback)
- Real-time multi-device data synchronization using `onSnapshot`
- Checkout flows, promo code calculations, and order lifecycle management
- Responsive web design with Tailwind CSS
- Zero-build static deployment on Vercel

---

## 💡 Challenges Solved

- Replicating Amazon's signature hero fade, overlapping 2×2 quadrant merchandising grids, and horizontal carousel shelves cleanly across screen sizes.
- Implementing strict authentication gating so orders cannot be placed until an account is created or signed into.
- Keeping user carts, wishlists, orders, and reviews seamlessly synced across devices while providing an automatic `localStorage` fallback for standalone Vercel deployments.
- Supporting instant English/Arabic language switching with proper `RTL` directionality.
- Ensuring reliable media display across all 5 hero banners and 24 products with `onerror` fallbacks.

---

## 🔮 Future Enhancements

- Stripe / real payment gateway integration
- Google OAuth sign-in
- Admin Dashboard & Inventory Management
- Live order tracking map & status progression
- Dark Mode
- Email / SMS order confirmation notifications

---

## 🤝 Contributing

Contributions are welcome!

If you'd like to improve the project:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

---

## 👨‍💻 Author

**Hafid Rehman**  
Bachelor of Engineering in Computer Science & Engineering
- 📧 Email: mahdaouf123@gmail.com
- 🔗 LinkedIn: https://www.linkedin.com/in/ibrahim-mahammed-aouf-74a0a3247/
- 💻 GitHub: https://github.com/hafidars

---

## 📄 License

This project is intended for educational purposes.  
Feel free to fork, modify, and learn from it.

⭐ **If you found this project useful, consider giving it a star!**
