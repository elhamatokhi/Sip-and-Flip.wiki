## Sip & Flip

Sip & Flip is a tailored web app designed exclusively for a specific café, offering a seamless ordering experience for customers. Whether you're immersed in a book or simply relaxing, you can order food and drinks straight from your phone without leaving your seat. The platform enhances in-café comfort by allowing users to place orders with just a few taps, ensuring a personalized and uninterrupted experience.
Motivation / Problem Statement
Why does this project matter? What problem does it solve?

Objectives / Goals
What you want to achieve with this project.

## 💡Key Features

- 🍽 Browse and order drinks from a dynamic menu with their details

- 📚 Explore and borrow books through an integrated café library

- ☕ Enjoy both a digital café menu and a cozy book reservation system.

- 📚 Browse, search, and reserve books.

- 🔍 Filter books easily by title or author.

- 🔍 Filter drinks easily by name or description.

- 📱 Smooth experience across desktop and mobile devices.

- 🛠 Focused on usability, with a pleasant aesthetic.

# ⚙️ Implementation Outline

Scope 
------

functionalities you plan to implement.
## Built with

- **Frontend**: HTML/CSS/JavaScript with EJS templates
- **Backend**: Node.js, Express.js
- **Templating**: Embedded JavaScript (EJS)
- **Styling**: plain CSS

# 🧩 Architecture Overview

This project follows the Model-View-Controller (MVC) architectural pattern to maintain a clear separation of concerns, improve maintainability, and organize code effectively.

1. 🗂 Model (M) – Data & Business Logic

   **user.json**: Manages user details, past orders, and borrowed books.

   **drinks.json**: Stores menu item names, prices, images, and descriptions.

   **taglines.json**: Stores dynamic homepage taglines.

   **orders.json**: Keeps a record of all user drink orders.

   **reservedBooks.json**: Tracks books reserved by users.

   **books.json**: Stores library book data including title, author, genre, availability, and image.

2. View (V) – User Interface

   **index.ejs**: Home page with tagline, featured drink, and navigation.

   **drinksMenu.ejs**: Displays all available drinks.

   **drinksDetails.ejs**: Shows detailed info of a selected drink.

   **order.ejs**: Displays user's drink order history.

   **favorites.ejs**: Displays user's favorite drinks and books.

   **books.ejs**: Shows available books for borrowing.

   **reservedBooks.ejs**: Lists reserved books.

   **contact.ejs**: Displays a contact form for user inquiries.

3. Controller (C) – Request Handling

   **menuController.js**: Retrieves menu items and renders the menu view.

   **bookController.js**: Handles book borrowing logic and renders the library views.

   **drinksController.js**: Manages drink data, handles reservations, and serves related views.

Expected Outcome
What you hope the final product will look like or accomplish.