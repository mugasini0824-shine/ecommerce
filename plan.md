# **E-Commerce Website — Project Plan**

## **Overview**

React + Vite + Tailwind web app for customers to browse products, view product details, and manage their shopping cart using a JSON file + `localStorage` (no backend).

**Time budget:** 3 hours/week for 15 weeks.

## **Pages & Wireframes**

### **1. Home (**`Home Screen.png`**)**

- Display featured and popular products.
- Show product categories.
- Provide a search bar to find products.
- Display product cards with images, names, and prices.
- Include Add to Cart and View Details buttons.
- Provide navigation to Home and Shopping Cart.

### **2. Product Details (**`Product Details Screen.png`**)**

- Display the selected product image.
- Show product name, price, and description.
- Display product category and availability.
- Provide quantity selection.
- Include an Add to Cart button.
- Show related products.

### **3. Shopping Cart (**`Shopping Cart Screen.png`**)**

- Display all selected products.
- Show product images, names, and prices.
- Provide increase and decrease quantity options.
- Include a remove product option.
- Calculate subtotal and total amount.
- Provide a Continue Shopping button.
- Include a Proceed to Checkout button.

## **Folder Structure**

```plaintext
src/
├── data/
│   └── products.json
├── components/
│   ├── Navbar.jsx
│   ├── ProductCard.jsx
│   ├── SearchBar.jsx
│   └── CartItem.jsx
├── pages/
│   ├── HomePage.jsx
│   ├── ProductDetailsPage.jsx
│   └── ShoppingCartPage.jsx
├── utils/
│   └── storage.js
├── App.jsx
└── main.jsx
```

## **Data Model**

**Product**

- `id`
- `name`
- `description`
- `price`
- `image`
- `category`
- `stock`

**Cart**

- `id`
- `productId`
- `quantity`
- `price`

## **Build Order**

1. Setup React + Vite project and install Tailwind CSS.
2. Create JSON file containing sample product details.
3. Design the Home page with product cards and search functionality.
4. Develop the Product Details page with product information and quantity selection.
5. Develop the Shopping Cart page with add, remove, and update quantity features.
6. Connect all three pages using React Router.
7. Use `localStorage` to save cart information.
8. Test functionality and improve responsive design.

## **Risks & Mitigations**

- **Data loss:** Store cart information in `localStorage`.
- **Scope creep:** Focus only on Home, Product Details, and Shopping Cart pages.
- **Incorrect calculations:** Validate product quantities and total price calculations.
- **Storage limitations:** Handle browser storage errors and provide JSON backup.
- **Responsive issues:** Test the website on mobile, tablet, and desktop screens.

## **Expected Outcome**

A responsive E-Commerce website that allows customers to browse products on the Home page, view complete product information on the Product Details page, and add, remove, and manage products in the Shopping Cart.