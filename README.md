# Topico – E-commerce Website

A responsive e-commerce storefront interface built with HTML, CSS, and Vanilla JavaScript. The project demonstrates a modern online shopping experience with product showcases, promotional sections, category-based product sliders, and an interactive shopping cart.

Product information is loaded from a local JSON file and rendered dynamically using JavaScript DOM manipulation.

## Features

### Storefront UI

- E-commerce homepage layout
- Header with logo, search field, and cart summary
- Navigation menu with mobile menu toggle
- Product category sidebar
- Hero image slider
- Promotional banners
- Store benefits section
- Newsletter subscription form UI
- Footer with store information and useful links

---

### Product Display

- Load product data from a local JSON file
- Render product cards dynamically
- Display product images and hover images
- Show product names and prices
- Display old prices and calculated discount percentages
- Separate product sections for computer products and phones/tablets
- Featured and on-sale product sliders

---

### Shopping Cart

- Add products to the cart
- Remove products from the cart
- Open and close the cart drawer
- Update cart item count dynamically
- Calculate and display cart subtotal
- Update the cart summary in the header
- Visual feedback for added cart items

**Note:** The cart is managed on the client side and is not connected to a backend, persistent storage, checkout service, or payment gateway.

---

### Interactive UI

- Responsive navigation menu
- Mobile menu open and close controls
- Swiper-powered hero carousel
- Product sliders with autoplay and navigation controls
- Product image hover effects
- Smooth back-to-top interaction
- Interactive cart drawer

---

## Technologies

- HTML5
- CSS3
- JavaScript (ES6+)
- Vanilla JavaScript
- DOM Manipulation
- Fetch API
- JSON
- Swiper.js
- Font Awesome
- Google Fonts (Open Sans and Rubik)

---

## Project Structure

```text
E-commerce-Topico/
├── css/
│   ├── all.min.css
│   ├── normalize.css
│   └── style.css
├── img/
│   ├── banner/
│   ├── product/
│   ├── slider-01.jpg
│   ├── slider-02.jpg
│   ├── slider-03.jpg
│   └── ...
├── js/
│   ├── items.json
│   ├── items_home.js
│   ├── main.js
│   └── swiper.js
├── webfonts/
└── index.html
```

---

## Getting Started

### Prerequisites

- A modern web browser
- Visual Studio Code (recommended)
- Live Server extension or another local static server

### Run Locally

1. Clone the repository:

```bash
git clone https://github.com/wagih-2001/E-commerce-Topico.git
```

2. Navigate to the project directory:

```bash
cd E-commerce-Topico
```

3. Open the project using Visual Studio Code.

4. Run `index.html` with Live Server.

The application uses the Fetch API to load `js/items.json`, so running it through a local server is recommended instead of opening the HTML file directly.

---

## Project Type

**Frontend – Static E-commerce Website**

This project focuses on the client-side shopping interface and JavaScript interactions. It does not include a custom backend, database, user authentication, persistent cart storage, order management, or real payment processing.

---

## Author

**Wagih Ahmed**

- GitHub: [wagih-2001](https://github.com/wagih-2001)
- LinkedIn: [Wagih Ahmed](https://www.linkedin.com/in/wagih-ahmed12/)
