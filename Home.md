Welcome to the Sip-and-Flip wiki!
## 🔑 Key Features of *Sip and Flip*

### ☕ Core Concept:
A cozy café-themed web app where users can browse, search, and reserve books — combining the love for coffee and reading.

---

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

### 🖼️ Clean UI with Book Cards
- Each book displayed as a visual card
- Includes image, description, rating, and a reserve button
- Unavailable books have a disabled “Not Available” button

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
  - `/books`: view all or search books
  - `/reserve`: reserve a book
  - `/reserved`: view reserved books

### 📆 Timestamped Reservations
- Each reservation records the current date and time
- Useful for tracking, organizing, or future overdue logic

---

> 💡 Future ideas: Add login system, book return feature, or a digital café menu!- ✅

   **feedback.ejs**: Used for submitting reviews. **Real-Time Feedback**: Instant success or error messages for actions like reservations.
