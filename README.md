# Modern Job Portal UI

A fully responsive job portal interface designed and developed as a front-end portfolio project. This application simulates a real-world hiring platform where users can browse job listings, explore company profiles, and manage their job search from a personal dashboard.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Responsive](https://img.shields.io/badge/Responsive-Yes-10b981?style=flat)

---

## About the Project

After learning HTML and CSS, I built this project to apply my skills to a practical, industry-relevant use case. The goal was to create a clean, modern job portal UI that mirrors the layout and user experience of platforms like LinkedIn Jobs and Indeed — without relying on frameworks or JavaScript.

The result is a three-page static web application focused on structure, visual hierarchy, and responsive design.

---

## What I Built

### 1. Jobs Listing Page (`index.html`)
The main landing page of the portal. It includes:
- A **hero section** with a keyword, location, and category search bar
- A **filter sidebar** for job type, experience level, salary range, and date posted
- **Job cards** displaying role title, company, location, salary, tags, and apply actions
- A sort dropdown and job count indicator for a realistic browsing experience

### 2. Company Profile Page (`company.html`)
A dedicated company overview page featuring:
- Company header with logo, industry, location, and key statistics
- Tabbed navigation (About, Jobs, Reviews, Photos)
- An about section with company description
- A **benefits & perks** grid highlighting employee offerings
- A list of **open positions** at that company

### 3. User Dashboard (`dashboard.html`)
A job seeker dashboard that includes:
- User profile sidebar with navigation links
- **Statistics cards** — applications sent, interviews, saved jobs, profile views
- **Profile completion** progress bar
- **Recent applications** tracker with status badges (Applied, Under Review, Interview, Not Selected)
- **Saved jobs** section with quick apply access

### 4. Shared Stylesheet (`css/styles.css`)
A single, organized CSS file powering the entire application with consistent design tokens, reusable components, and responsive breakpoints.

---

## How I Built It

### Planning & Structure
I started by defining the three core pages a job portal needs: job listings, company profiles, and a user dashboard. Each page shares a common layout — navbar, main content area, and footer — to keep the experience consistent across the site.

### HTML — Semantic Markup
I used semantic HTML5 elements to structure each page meaningfully:
- `<header>`, `<nav>`, `<main>`, `<section>`, `<aside>`, `<article>`, and `<footer>`
- Proper form elements for the search bar and filter controls
- Accessible labels on inputs, selects, and interactive elements

This approach keeps the code readable, SEO-friendly, and easy to extend later with JavaScript.

### CSS — Design System Approach
Rather than styling each element individually, I built a small design system using **CSS custom properties (variables)**:

```css
:root {
  --primary: #4f46e5;
  --text: #1e293b;
  --surface: #ffffff;
  --radius: 12px;
  --shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
}
```

This made it easy to maintain a consistent color palette, spacing, and component style across all three pages.

### Layout Techniques
| Technique | Where I Used It |
|-----------|-----------------|
| **CSS Grid** | Jobs page (sidebar + listings), dashboard layout, stats grid, perks grid |
| **Flexbox** | Navbar, job card internals, search bar, application list items |
| **Sticky positioning** | Navbar and filter sidebar stay visible while scrolling |
| **Media queries** | Breakpoints at 992px and 768px for tablet and mobile layouts |

### UI Components I Created
- Reusable **buttons** (primary, outline, ghost)
- **Job cards** with hover effects and featured state styling
- **Filter sidebar** with checkboxes, radio buttons, and salary inputs
- **Status badges** for application tracking
- **Stat cards** and **progress bar** on the dashboard
- **Tag system** for job metadata (Full-time, Remote, salary range)

### Typography & Visual Design
- **Inter** font from Google Fonts for a clean, professional look
- A purple-to-blue gradient hero section for visual impact
- Subtle shadows, rounded corners, and smooth hover transitions for a modern feel
- A restrained color system with primary, success, and muted text tones

### Responsive Design
The layout adapts across screen sizes:
- **Desktop** — Two-column layout with sticky sidebar filters
- **Tablet** — Sidebars stack above main content
- **Mobile** — Single-column layout, simplified navigation, full-width search bar

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Page structure and semantic markup |
| CSS3 | Layout, styling, animations, responsiveness |
| Google Fonts (Inter) | Typography |
| Git & GitHub | Version control and project hosting |

No frameworks, libraries, or build tools were used — keeping the project lightweight and focused on core web fundamentals.

---

## Project Structure

```
modern-job-portal-ui/
│
├── index.html              # Jobs listing page (homepage)
├── company.html            # Company profile page
├── dashboard.html          # User dashboard page
│
├── css/
│   └── styles.css          # Global stylesheet (900+ lines)
│
└── README.md               # Project documentation
```

---

## Getting Started

### Prerequisites
- Any modern web browser (Chrome, Firefox, Edge, Safari)
- No installation or dependencies required

### Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/AbdulR1345/modern-job-portal-ui.git
   ```
2. Navigate to the project folder
3. Open `index.html` in your browser
4. Use the navigation bar to explore all three pages

### Live Demo

🔗 **Live Site:** [https://abdulr1345.github.io/modern-job-portal-ui/](https://abdulr1345.github.io/modern-job-portal-ui/)

> Enable GitHub Pages in your repo settings (Settings → Pages → Branch: `main`) to activate the live link above.

---

## Screenshots

### Jobs Listing Page
![Jobs Listing Page](screenshots/jobs.png)

### Company Profile
![Company Profile](screenshots/company.png)

### User Dashboard
![User Dashboard](screenshots/dashboard.png)

---

## What I Learned

Through this project, I gained hands-on experience in:

- Building multi-page websites with shared components and consistent styling
- Using **CSS Grid** and **Flexbox** for complex, responsive layouts
- Creating a maintainable stylesheet with CSS variables and reusable classes
- Designing UI components that reflect real-world product interfaces
- Writing clean, semantic HTML that separates structure from presentation

---

## Future Improvements

- [ ] Add JavaScript for interactive search and live filter functionality
- [ ] Implement a dark mode toggle using CSS variables
- [ ] Create additional company profile pages
- [ ] Add mobile hamburger navigation menu
- [ ] Connect to a backend API for dynamic job data

---

## Author

**Abdul Rahaman**
- GitHub: [@AbdulR1345](https://github.com/AbdulR1345)
- LinkedIn: [Abdul Rahaman](https://www.linkedin.com/in/abdulrahaman13/)

---

## License

This project is open source and available for portfolio and educational purposes.
