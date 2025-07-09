# Welcome to the Sip-and-Flip wiki!

### ☕ Core Concept:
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

### 🔍 Search & Filter
- Users can search books by **title** or **author**
- Gracefully handles no-match results with a friendly message

### 📝 Book Reservation System
- Users can **reserve books** that are available
- Reservation data includes:
  - Title, author, description, image
  - Timestamp of reservation
- Clear success and error messages shown on action

### 📂 Reserved Books Page
- Displays all books that the user has reserved
- Retains consistent layout and design with main book page

### Drink Ordering System

- Users can browse a list of drinks.

- Each drink includes name, image, and description.

- Option to add a drink to their order/cart.

-Sort or filter drinks by categories like:

>  Coffee

>  Tea

> Smoothies

### Drink Detail Page

- Integrates Wikipedia content (e.g., history, origin).
- Auto-fetch and display short historical background for the drink.

### 📂 Reserved Drinks Page
- Store and display user orders.
- Link to order details

### Drink Details Page
- Show History & Description of a drink from Wikipedia.


### 🖼️ Clean UI with Book Cards
- Each book displayed as a visual card
- Includes image, description, rating, and a reserve button
- Unavailable books have a disabled “Not Available” button
- Inspired by this mockup: [Figma Design](https://www.figma.com/design/8A9mNCcVfKujV0qhss1QL7/Co-Choc-Cafe--Community-?node-id=79-818&p=f&t=WZ6LRdXgsd1b3dZ0-0)

### 💬 Success/Error Feedback
- Friendly messages shown for:
  - Successful reservation
  - Errors like double booking

### 📦 JSON-Based Book Storage
- Book data is managed via a structured `books.json` file
- Includes fields like:
  - `title`, `author`, `genre`, `description`
  - `rating`, `image`, `availability`

### 🎨 Responsive Design
- Uses custom CSS and layout
- Icons via FontAwesome for interactive buttons
- Styled for a café + book-lover aesthetic

### 🛠️ Built with Express.js + EJS
- Backend: **Node.js + Express**
- Templating: **EJS**
- Routes:
 - `/books`: View all available books or search by title/author
 - `/reserve`:  Reserve a selected book
 - `/drinksMenu`:  View all available drinks on the café menu
 - `/contact`:  Get a random drink recommendation
 - `/`: Home page with tagline, navigation, and random drink/book highlights

### 📆 Timestamped Reservations
- Each reservation records the current date and time
- Useful for tracking, organizing, or future overdue logic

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


>💡 Future Ideas

- Implement a login system for personalized user experience

- Add a book return feature to manage borrowings

- Allow users to mark books/drinks as favorites

- Highlight the bestseller of the week

- Display inspiring book quotes on the homepage

- Update the "About" page to share the story behind Sip & Flip
