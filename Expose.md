## Sip☕ & Flip📖

Sip & Flip is a tailored web app designed exclusively for a specific café, offering a seamless ordering experience for customers. Whether you're immersed in a book or simply relaxing, you can order food and drinks straight from your phone without leaving your seat. The platform enhances in-café comfort by allowing users to place orders with just a few taps, ensuring a personalized and uninterrupted experience.

### Why Sip & Flip?

In today's distracted world, Sip & Flip helps us maintain focus while growing as a community at the same time. Sip & Flip comforts us with a warm coffee on a cold winter day in a cozy corner of the café, reading The Alchemist — and sometimes with a cold drink in the middle of a hot summer day, enjoying a warm chat in the community. Whether you want to experience your own world of books or take a glimpse into someone else's, Sip & Flip has got you.

### What do I want to achieve with this project?
This project is primarily an implementation of an old idea shared by me and my sister. We always dreamed of having a café where anyone could freely come, read, and share experiences. In our community, reading was not very common, and we wanted the younger generation to learn and get started with books. But it remained just an idea, and I always wondered what it would look like if I tried to bring it to life. I hope that one day, my sister and I will be together and have the chance to turn this into reality.

## 💡Key Features

- 🍽 Browse and order drinks from a dynamic menu with their details

- 📚 Explore and borrow books through an integrated café library

- ☕ Enjoy both a digital café menu and a cozy book reservation system.

- 📚 Browse, search, and reserve books.

- 🔍 Filter books easily by title or author.

- 🔍 Filter drinks easily by name or description.

- 📱 Smooth experience across desktop and mobile devices.

- 🛠 Focused on usability, with a pleasant aesthetic.

## Scope and functionalities I plan to implement

Initially, the scope of this project extends beyond what has been implemented so far. I believe it requires further development and can be enhanced with more features and a better tech stack. Key improvements include integrating a database, adding login functionality to provide a personalized experience for users, and — my favorite part — enabling feedback and reviews.

# ⚙️ Implementation Outline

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

## 👥 User Story

Users can browse the café menu to discover available food and drink options with detailed descriptions, then place an order and check out seamlessly - whether dining in or ordering online. The platform also features a mini library where visitors can explore and borrow books. Through their personal profiles, users can view past orders, track borrowed books, and save preferences. Additionally, they can leave feedback on both food and books to share their experiences and help enhance the café’s services.



I hope this web app enhances the café experience, allowing customers to enjoy browsing drinks, reserving books, and connecting with the community — all in one cozy digital space.