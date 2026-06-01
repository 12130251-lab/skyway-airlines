# ✈ SkyWay Airlines — Flight Reservation Web App

A full-featured, responsive **Flight Reservation Web Application** built with **React.js** as part of the Web Design and Development course project (Phase II).

---

## 📋 Project Description

SkyWay Airlines is a multi-page frontend web application that allows users to:
- Browse the airline's home page with popular destinations and features
- **Add new flight reservations** via an interactive form
- **View all reservations** in a clean table
- **Delete reservations** with a single click
- Learn about the airline (About page)
- Send inquiries (Contact page)

---

## 🛠 Technologies Used

| Tool | Purpose |
|------|---------|
| React.js 18 | Frontend UI framework |
| React Router v6 | Client-side navigation |
| CSS3 | Styling & animations |
| Google Fonts | Typography (Playfair Display, DM Sans) |
| Git / GitHub | Version control & deployment |

---

## 🗂 Project Structure

```
skyway/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Navbar.js / Navbar.css
│   │   └── Footer.js / Footer.css
│   ├── pages/
│   │   ├── Home.js / Home.css
│   │   ├── FlightList.js / FlightList.css
│   │   ├── About.js / About.css
│   │   └── Contact.js / Contact.css
│   ├── App.js
│   ├── index.js
│   └── index.css
└── package.json
```

---

## ⚙️ Setup Instructions

### Prerequisites
- Node.js (v18 or higher)
- npm

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/skyway-airlines.git

# 2. Enter the project directory
cd skyway-airlines

# 3. Install dependencies
npm install

# 4. Start the development server
npm start
```

The app will open at **http://localhost:3000**

### Build for Production

```bash
npm run build
```

---

## 🚀 Deployment

The project is deployed on **GitHub Pages / Vercel / Netlify**.

Live URL: `https://YOUR_USERNAME.github.io/skyway-airlines`

### Deploy to GitHub Pages

```bash
npm install --save-dev gh-pages
# Add to package.json: "homepage": "https://YOUR_USERNAME.github.io/skyway-airlines"
npm run deploy
```

---

## 📄 Key Features

### ✅ Functional Requirements
- **4 Pages**: Home, Reservations (FlightList), About, Contact
- **Responsive Design**: Works on mobile and desktop
- **React Router**: Seamless navigation between pages
- **useState Hook**: Manages form state and reservations list
- **push()**: Adds new reservations to the list
- **map()**: Renders reservations in the table
- **filter()**: Removes deleted reservations

### 🎨 UI/UX Highlights
- Dark navy theme with sky-blue and gold accents
- Animated navbar with scroll detection
- Smooth hover effects and transitions
- Form validation with error messages
- Success feedback on reservation submission
- Fully responsive grid layouts

---

## 👥 Group Contribution Statement

| Member | Contribution |
|--------|-------------|
| Member 1 | App setup, routing, Navbar component |
| Member 2 | Home page, About page |
| Member 3 | FlightList component (form + table logic) |
| Member 4 | Contact page, Footer, CSS styling |

---

## 📸 Screenshots

> *(Add screenshots of your UI here after running the app)*

- Home page hero section
- Flight reservations table
- About page timeline
- Contact form

---

© 2026 SkyWay Airlines — Web Dev Project
