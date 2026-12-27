# Amazon Clone

A React e-commerce storefront clone featuring product listings, banner carousels, a Redux-powered shopping cart, and a checkout page.

**Live Demo:** [myamazone.netlify.app](https://myamazone.netlify.app/)

## Features

- **Storefront & Hero Sliders:** Multi-banner homepage layout mimicking Amazon’s shopping experience.
- **Shopping Cart & State:** Global cart state managed with Redux and React-Redux.
- **Checkout Flow:** Dedicated checkout page with empty-cart state illustration (`CartEmpty.svg`).
- **API Integration:** Product data fetched with Axios and smooth loading indicators.

## Tech Stack

- **Framework:** React (Create React App)
- **State Management:** Redux, React-Redux
- **Routing:** React Router DOM
- **Networking:** Axios
- **UI & Icons:** `react-icons`, `react-loading-icons`, custom CSS

## Getting Started

```bash
git clone https://github.com/brijeshyadav2312/AmazonClone.git
cd AmazonClone
npm install
npm start
```

### Build for Production

```bash
npm run build
```

## Project Structure

```text
src/
├── Assets/       # Banners, sliders, logos, empty cart illustration
├── components/   # Navbar, Main, Checkout, Footer
└── css/          # Component-specific stylesheets
```
