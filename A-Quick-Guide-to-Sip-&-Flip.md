# Welcome to the Sip-and-Flip wiki!

A cozy café-themed web app where users can browse, search, and reserve books — combining the love for coffee and reading.

---
## 🔑 Key Features of *Sip and Flip*
### 📚 Book Display with Ratings
- Showcases a variety of books with:
  - Cover image
  - Title & author
  - Genre & description
  - Star rating (e.g., ⭐ 4.5)
  - Availability status
![displayBooks](https://github.com/elhamatokhi/Sip-and-Flip/blob/ed4336c0140e5d691db78e843e287fa7cb880f7e/public/images/displayBooks.png)

### 🔍 Search & Filter
- Users can search books by **title** or **author**
- Gracefully handles no-match results with a friendly message
![search&filter](https://github.com/elhamatokhi/Sip-and-Flip/blob/83eebee78cb64f16f467db800af7bdf6e5a0f24d/public/images/search%26filter.png)

### 📝 Book Reservation System
- Users can **reserve books** that are available

Reservation buttons behave dynamically:

“Reserve” button is active and clickable if the book is available

  *  Once reserved by the user, the button changes to “Reserved” and is disabled to prevent double booking.

  *  For books that are unavailable or already reserved by another user, the button shows “Not Available” and is disabled.

Users receive immediate feedback on reservation actions:

   *  Success message when reservation completes
   *  Error message if trying to reserve a book twice or if the book becomes unavailable during the action

![reseve](https://github.com/elhamatokhi/Sip-and-Flip/blob/ed4336c0140e5d691db78e843e287fa7cb880f7e/public/images/reserve.png)

### 📂 Reserved Books Page
- Displays all books that the user has reserved
- Retains consistent layout and design with main book page
![reseveDBooks](https://github.com/elhamatokhi/Sip-and-Flip/blob/ed4336c0140e5d691db78e843e287fa7cb880f7e/public/images/reservedBooks.png)

### ☕ Drink Ordering System

- Users can browse a list of drinks.

- Each drink includes name, image, and description.

- Option to add a drink to their cart.

- Sort or filter drinks by categories like:

>  Coffee

>  Tea

> Smoothies
- Add drinks to a session-based order/cart
![Drink menu](https://github.com/elhamatokhi/Sip-and-Flip/blob/e6add6999186d251d7094877f0b7eac956dbdf56/public/images/reservedDrinks.png)

### Drink Detail Page
- Integrates Wikipedia content (e.g., history, origin).
- Auto-fetch and display short historical background for the drink.

![Drink menu](https://github.com/elhamatokhi/Sip-and-Flip/blob/e6add6999186d251d7094877f0b7eac956dbdf56/public/images/drinkdetails.png)


### 🛒 Cart & Order Management
- View current order with all selected drinks

- Modify quantities or remove items from the cart

- Place orders, which get stored persistently

- View all past orders and delete orders if needed

![cart](https://github.com/elhamatokhi/Sip-and-Flip/blob/ed4336c0140e5d691db78e843e287fa7cb880f7e/public/images/cart.png)

### 🖼️ Clean UI with Book Cards
- Each book displayed as a visual card
- Includes image, description, rating, and a reserve button
- Unavailable books have a disabled “Not Available” button
- Inspired by this mockup: [Figma Design](https://www.figma.com/design/8A9mNCcVfKujV0qhss1QL7/Co-Choc-Cafe--Community-?node-id=79-818&p=f&t=WZ6LRdXgsd1b3dZ0-0)

![figma Mockup](https://github.com/elhamatokhi/Sip-and-Flip/blob/ed4336c0140e5d691db78e843e287fa7cb880f7e/public/images/mockup.png)

### 💬 Success/Error Feedback
- Friendly messages shown for:
  - Successful reservation
![Success](https://github.com/elhamatokhi/Sip-and-Flip/blob/7f0c3db6846b5ce252f8c1c6a3e7aa4f219477ed/public/images/success.png)
  - Errors like double booking
![Success](https://github.com/elhamatokhi/Sip-and-Flip/blob/02d37942dd6bb151061cdd98b7f71f5176d89ab8/public/images/failure.png)

### 🎨 Responsive Design
- Uses custom CSS and layout
- Icons via FontAwesome for interactive buttons
- Styled for a café + book-lover aesthetic
- Mobile Friendly

![mobile-1](https://github.com/elhamatokhi/Sip-and-Flip/blob/ed96b12ce74c9cdfbf7ff29abc107eb0a1a113cd/public/images/mobile-1.png)

### 🛠️ Built with Express.js + EJS
- Backend: **Node.js + Express**
- Templating: **EJS**
- Routes:
 - `/books`: View all available books or search by title/author
 - `/reserve`:  Reserve a selected book
 - `/drinksMenu`:  View all available drinks on the café menu
 - `/random` : Get a random drink.
 - `/`: Home page with tagline, navigation, and random drink/book highlights
 - `/orders/:name`: Get drink details using its name in order list.
 - `/orders`: Get ordered drinks. 
 - `/about`: Shows about page.
 - `/contact`: Displays a contact form.

### 📆 Timestamped Reservations
- Each reservation records the current date and time
- Useful for tracking, organizing, or future overdue logic

### 📦 JSON-Based Book Storage
- Book data is managed via a structured `books.json` file
- Includes fields like:
  - `title`, `author`, `genre`, `description`
  - `rating`, `image`, `availability`

## Architecture explanation (folder structure, how routes/controllers/data flow)

This project follows the MVC (Model-View-Controller) pattern. Instead of a database, JSON files are used to store data for drinks and books.

- The server is set up in index.js, which initializes the Express app.

- All application routes are defined in a main index.js within the routes folder.

- The controllers handle request logic, fetching and manipulating data from the JSON files.

- EJS is used as the templating engine to render views dynamically.

- Helper functions within controllers improve data handling and streamline the flow between routes and views.
 
- Use JavaScript’s built-in readFileSync function to read data synchronously from JSON files.
---

### Challenges Faced and How I Overcame Them
Broad Scope – Narrowing It Down Step by Step

Unlike many other projects, I didn’t struggle much with sketching a roadmap or defining milestones for this project. While it wasn’t perfect, my previous practice helped me feel more confident in planning. Defining features was actually the easiest part because it gave me the chance to think outside the box and dream about what I wanted to build, even if some goals eventually turned out to be unrealistic.

However, once I started implementing those features, things became more difficult. Some ideas turned out to be unrealistic given the time and resources. At the beginning, I found myself doubting whether I could complete everything. Then, I began narrowing down the scope, focusing on essential features first, with plans to add others in later versions. Importantly, guidance from my professor was invaluable, it boosted my confidence and helped me save a lot of time by prioritizing and refining the project scope. Moving forward, I focused on delivering a solid core app and left room for future improvements.

Here is the [Wireframes](https://github.com/elhamatokhi/Sip-and-Flip/tree/ce6fbb1861b51dd7788d54f83cc950d19e040054/public/PDF's) I drew. It's a little bit missy but it shows how I tried to plan the project. It includes so many features that I could not implement.

>💡 Future Ideas

- Implement a login system for personalized user experience

- Add a book return feature to manage borrowings

- Allow users to mark books/drinks as favorites

- Highlight the bestseller of the week

- Display inspiring book quotes on the homepage

- Update the "About" page to share the story behind Sip & Flip
