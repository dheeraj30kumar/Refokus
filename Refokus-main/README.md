# 🎯 Refokus

A modern, high-performance React application showcasing cutting-edge web technologies and design patterns. Built with Vite, React 18, Tailwind CSS, and smooth animations powered by Motion and Lenis.

## 📋 Table of Contents

- [Features](#features)
- [Demo](#demo)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Available Scripts](#available-scripts)
- [Components Overview](#components-overview)
- [Development](#development)
- [Build & Deployment](#build--deployment)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

- **Lightning-Fast Performance** - Built with Vite for instant HMR and optimized builds
- **Smooth Animations** - Powered by Motion library for fluid, performant animations
- **Smooth Scrolling** - Lenis integration for enhanced scroll experience
- **Responsive Design** - Mobile-first approach using Tailwind CSS
- **Modern React** - React 18 with functional components and hooks
- **Icon Support** - React Icons for comprehensive icon library
- **HTTP Client** - Axios for reliable API communication
- **Deployed on GitHub Pages** - Live demo accessible online

## 🎬 Demo

[Live Demo](https://user007ash.github.io/Refokus/)

## 🛠️ Tech Stack

### Frontend Framework
- **React** 18.3.1 - UI library
- **React DOM** 18.3.1 - DOM rendering
- **React Router** 7.0.2 - Client-side routing

### Build & Development
- **Vite** 6.0.1 - Next-generation build tool
- **ESLint** 9.15.0 - Code quality and linting
- **Autoprefixer** 10.4.20 - CSS vendor prefixes

### Styling
- **Tailwind CSS** 3.4.16 - Utility-first CSS framework
- **PostCSS** 8.4.49 - CSS transformation

### Libraries & Utilities
- **Motion** 11.13.1 - Animation library
- **Lenis** 1.1.18 - Smooth scroll behavior
- **Axios** 1.7.9 - HTTP client
- **React Icons** 5.4.0 - Icon library
- **gh-pages** 6.3.0 - GitHub Pages deployment

## 📁 Project Structure

```
Refokus-main/
├── public/
│   └── Fonts/              # Custom font files
├── src/
│   ├── Components/
│   │   ├── Assets/         # Reusable asset files
│   │   ├── Button/         # Button component
│   │   ├── Card/           # Card components
│   │   │   ├── Card.jsx
│   │   │   └── Cards.jsx
│   │   ├── Footer/         # Footer component
│   │   ├── Hero/           # Hero section
│   │   │   └── Work.jsx
│   │   ├── Marqees/        # Marquee/scrolling components
│   │   │   ├── Marqee.jsx
│   │   │   └── Marqees.jsx
│   │   ├── Navbar/         # Navigation bar
│   │   ├── Products/       # Products showcase
│   │   │   ├── Product.jsx
│   │   │   └── Products.jsx
│   │   └── Stripes/        # Stripe/divider components
│   │       ├── Stripe.jsx
│   │       └── Stripes.jsx
│   ├── App.jsx             # Root application component
│   ├── index.css           # Global styles
│   └── main.jsx            # Application entry point
├── .eslintrc.config.js     # ESLint configuration
├── index.html              # HTML entry point
├── package.json            # Project dependencies
├── postcss.config.js       # PostCSS configuration
├── tailwind.config.js      # Tailwind CSS configuration
├── vite.config.js          # Vite configuration
└── README.md               # This file
```

## 📦 Installation

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/dheeraj30kumar/Refokus.git
   cd Refokus-main
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

The application will be available at `http://localhost:5173`

## 🚀 Available Scripts

- **`npm run dev`** - Start the development server with HMR
- **`npm run build`** - Create optimized production build
- **`npm run lint`** - Run ESLint to check code quality
- **`npm run preview`** - Preview the production build locally
- **`npm run deploy`** - Deploy to GitHub Pages
- **`npm run predeploy`** - Automatically build before deployment

## 🧩 Components Overview

### Navbar
Navigation component at the top of the page with links and branding.

### Work (Hero Section)
Main hero/landing section showcasing the primary message and call-to-action.

### Stripes
Decorative stripe components for visual separation and design hierarchy.

### Products
Showcase section displaying product cards or features.

### Marqees
Animated marquee/scrolling text components for dynamic content display.

### Cards
Reusable card components for displaying content in structured layouts.

### Footer
Footer section with links, information, and additional navigation.

### Button
Reusable button component with customizable styles and functionality.

## 💻 Development

### File Structure Guidelines
- Components are organized in the `src/Components/` directory
- Each component typically has its own folder
- Use functional components with React hooks
- Follow the existing naming conventions (PascalCase for components)

### Styling
- Use Tailwind CSS utility classes for styling
- Custom styles should be added to `src/index.css`
- Follow responsive design principles (mobile-first)

### Code Quality
Run the linter before committing:
```bash
npm run lint
```

Fix linting issues automatically:
```bash
npm run lint -- --fix
```

## 🏗️ Build & Deployment

### Local Production Build
```bash
npm run build
```

This creates a `dist/` folder with optimized production files.

### Preview Production Build
```bash
npm run preview
```

### Deploy to GitHub Pages
```bash
npm run deploy
```

The application is automatically built and deployed to GitHub Pages at `https://user007ash.github.io/Refokus/`

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is private. Please check with the repository owner for license details.

## 👤 Author

**Dheeraj Kumar**
- GitHub: [@dheeraj30kumar](https://github.com/dheeraj30kumar)

---

**Happy coding!** 🚀
