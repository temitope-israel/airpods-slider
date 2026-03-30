# AirPods Max Promo Page

A modern, responsive promotional webpage showcasing **Apple AirPods Max Wireless Over-Ear Headphones**.
Built with **React**, **Tailwind CSS**, and **Framer Motion**, this project demonstrates how to combine utility-first styling with smooth animations for a sleek product landing page.

---

## 🚀 Features

- **Responsive Layout**: Uses Tailwind’s `container`, `flex`, and `grid` utilities to adapt across screen sizes.
- **Animated Background**: Radial gradient background animated with Framer Motion to create a glowing effect behind the product.
- **Dynamic Content**: Product details (image, title, description, price) are rendered from `activeData` for easy customization.
- **Navbar**: Simple navigation bar with logo and links (`Home`, `Categories`, `Blog`, `Contact`).
- **Hero Section**: Split layout with promotional text on the left and product image on the right, swapping order on smaller screens.
- **Responsive Image Scaling**: Product image resizes (`w-[300px]`, `md:w-[400px]`, `xl:w-[500px]`) for different breakpoints.

---

## 🛠️ Tech Stack

- **React** – Component-based UI
- **Tailwind CSS** – Utility-first styling
- **Framer Motion** – Declarative animations
- **JavaScript (ES6+)**

---

## 📂 Project Structure

src/
├── components/
│ ├── Navbar.jsx
│ └── Hero.jsx
├── data/
│ └── activeData.js # Product info (image, title, bgColor, etc.)
├── App.jsx
└── index.js
