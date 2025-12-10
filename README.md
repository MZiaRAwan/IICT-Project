# WeTech - Technology Hub Website

A modern, responsive website for a technology hub that provides the latest news, events, resources, and community information about developments in technology and AI.

## 📋 Table of Contents

- [About](#about)
- [Features](#features)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Technologies Used](#technologies-used)
- [Pages Overview](#pages-overview)
- [Features Details](#features-details)

## 🎯 About

WeTech is a comprehensive technology hub website designed to keep users informed about the latest developments in technology, AI, blockchain, quantum computing, and other emerging technologies. The platform offers news updates, event listings, community resources, and a directory of tech professionals.

## ✨ Features

- **Dark Mode Toggle**: Switch between light and dark themes with a smooth transition
- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean, modern interface with smooth animations and transitions
- **Navigation**: Sticky navigation bar with active page highlighting
- **Multiple Pages**: Six main sections covering different aspects of the tech community
- **Accessibility**: Semantic HTML and proper structure for better accessibility

## 📁 Project Structure

```
IICT-Project-main/
└── IICT Web Project/
    └── IICT Web Final/
        ├── index.html          # Home page
        ├── news.html           # News page
        ├── events.html         # Events page
        ├── directory.html      # Directory page
        ├── contact.html        # Contact page
        ├── resources.html      # Resources page
        ├── common.css          # Shared styles and common components
        ├── index.css           # Home page specific styles
        ├── news.css            # News page specific styles
        ├── directory.css       # Directory page specific styles
        ├── contact.css         # Contact page specific styles
        ├── resources.css       # Resources page specific styles
        └── logo.png            # Website logo
```

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (optional, for development)

### Installation

1. Clone or download this repository
2. Navigate to the project directory:
   ```bash
   cd "IICT Web Project/IICT Web Final"
   ```

3. Open `index.html` in your web browser:
   - **Option 1**: Double-click `index.html` to open it directly
   - **Option 2**: Use a local web server (recommended for development):
     ```bash
     # Using Python 3
     python -m http.server 8000
     
     # Using Node.js (with http-server)
     npx http-server
     
     # Using PHP
     php -S localhost:8000
     ```
   Then visit `http://localhost:8000` in your browser

## 🛠 Technologies Used

- **HTML5**: Semantic markup for structure
- **CSS3**: Styling with modern features including:
  - CSS Variables (Custom Properties)
  - Flexbox and Grid Layout
  - CSS Animations and Transitions
  - Media Queries for Responsive Design
  - Gradient Backgrounds
  - Box Shadows and Backdrop Filters

## 📄 Pages Overview

### 1. **Home Page** (`index.html`)
- Hero section with main call-to-action
- Overview of offerings (News, Events, Resources)
- Testimonials from community members
- Links to other sections

### 2. **News Page** (`news.html`)
- Latest technology news and updates
- Articles about AI, blockchain, quantum computing, and emerging technologies
- Industry insights and expert opinions

### 3. **Events Page** (`events.html`)
- Upcoming tech events and workshops
- Event details with dates and descriptions
- Join buttons for event registration

### 4. **Directory Page** (`directory.html`)
- Directory of tech professionals
- Contact information and specializations
- Community member listings

### 5. **Contact Page** (`contact.html`)
- Contact information and office location
- Contact form (if implemented)
- Support information
- Map integration

### 6. **Resources Page** (`resources.html`)
- Learning resources and tutorials
- Tools and utilities
- Community support materials
- Free educational content

## 🎨 Features Details

### Dark Mode
- Toggle button located in the top-right corner
- Smooth color transitions between themes
- Preserves user experience across all pages
- Uses CSS custom properties for easy theme management

### Responsive Design
- Mobile-first approach
- Breakpoints at 768px and 992px
- Flexible grid layouts
- Adaptive navigation and content

### Navigation
- Sticky navigation bar that stays visible while scrolling
- Active page highlighting
- Smooth hover effects
- Logo with hover animation

### Styling Architecture
- **common.css**: Contains shared styles including:
  - CSS variables for colors and spacing
  - Dark mode styles
  - Navigation styles
  - Footer styles
  - Base typography and layout
  - Responsive breakpoints
  
- **Page-specific CSS files**: Each page has its own CSS file for unique styling needs

## 📝 Notes

- All pages share the same navigation structure and footer
- The dark mode toggle state is not persisted between page loads (uses CSS only)
- Images and assets should be placed in the same directory as HTML files
- The website uses relative paths, so all files should maintain their relative structure

## 🤝 Contributing

This is a project for IICT (Institute of Information and Communication Technology). For contributions or modifications, please follow the existing code structure and styling conventions.

## 📧 Contact

For inquiries about this project:
- Email: info@WeTech.com
- Phone: +92 333 645455
- Address: F8 Markaz, Islamabad, Pakistan

---

**Note**: This project is part of the IICT Web Project coursework. The website showcases modern web development practices with HTML and CSS.

