# Marginalia

> *For the notes you leave in the margins of your reading life.*

**Marginalia** is a full-stack book discovery, shelf-tracking, and reading-notes web application. It is built as a dedicated space to catalog what you read, record personal notes, and discover books—with upcoming social features planned to let readers share shelves and recommendations.

**Live Demo:** [marginalia-fm0c.onrender.com](https://marginalia-fm0c.onrender.com/)

---

## Features (v1)

- **Genre Discovery:** Browse trending books across curated categories including Sci-Fi, Romance, Mystery, History, Horror, Fantasy, Crime, Biography, Drama, and Thriller.
- **Search & Sort:** Search books by title or author and sort results to quickly find specific editions or popular titles.
- **Personal Accounts:** Register and log in securely to manage your own reading library.
- **Custom Bookshelf:** Save books to your personal list, update your reading status, rate books, and write personal reading notes.
- **Responsive Design:** Adapts cleanly across desktop, tablet, and mobile viewports with a custom monogram identity and standardized `2:3` book cover layout.

---

## Tech Stack

- **Frontend:** React, React Router, CSS Modules, `react-hot-toast`, Material UI Icons, Vite
- **Backend:** Node.js, Express.js
- **Database:** PostgreSQL
- **External API:** [Open Library API](https://openlibrary.org/developers/api) (book metadata, cover art, and subject browsing)
- **Hosting:** Render (Static Site for client, Web Service for API)

---

## Project Structure

```text
Marginalia/
├── client/                 # React + Vite frontend
│   ├── public/             # Static assets (favicon.svg, icons)
│   └── src/
│       ├── components/     # UI components (Header, Dropdown, Search, UserBookList, etc.)
│       ├── context/        # Auth context and ProtectedRoute
│       ├── hooks/          # Custom hooks (useDropdown)
│       └── utils/          # Helper and formatting utilities
├── server/                 # Node.js + Express backend
│   ├── queries.sql         # PostgreSQL schema and queries
│   └── server.js           # API routes, auth, and middleware
└── render.yaml             # Render deployment blueprint & SPA rewrite config
```

---

## 🚀 Getting Started Locally

### Prerequisites
* Node.js (v18+ recommended)
* PostgreSQL

### 1. Clone the Repository
```bash
git clone https://github.com/0xekaansh/Marginalia.git
cd Marginalia
```

### 2. Set Up the Database
Create a PostgreSQL database and run the SQL statements in `server/queries.sql` to initialize the required tables.

### 3. Configure & Run the Backend
```bash
cd server
npm install
```
Create a `.env` file inside `server/` with your database credentials, session/JWT secret, port, and frontend origin:
```env
PORT=3000
DATABASE_URL=postgresql://user:password@localhost:5432/marginalia
CLIENT_URL=http://localhost:5173
SESSION_SECRET=your_secret_key
```
Start the backend server:
```bash
npm start
```

### 4. Configure & Run the Frontend
Open a new terminal window:
```bash
cd client
npm install
```
Create a `.env` file inside `client/`:
```env
VITE_API_BASE_URL=http://localhost:3000
```
Start the Vite development server:
```bash
npm run dev
```
Visit `http://localhost:5173` in your browser.

---

## 🌐 Deployment Notes

* **SPA Routing:** Deployed as a Render Static Site with a rewrite rule (`/* -> /index.html` via `render.yaml`) and a React Router catch-all `<Route path="*" />` so direct links and page refreshes resolve cleanly.
* **Cross-Origin Authentication:** Frontend and API are hosted on separate subdomains on Render, requiring explicit CORS origin allowlisting with credentials enabled and `SameSite=None; Secure` cookies in production.

---

## 👤 Author

**Ekaansh Gautam**  
* GitHub: [@0xekaansh](https://github.com/0xekaansh)