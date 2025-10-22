# CarMarket - Premium Car Marketplace

A modern, feature-rich car marketplace built with React, TypeScript, and Tailwind CSS. Browse, compare, and purchase or rent vehicles with an intuitive, premium user experience.

## Features

### Core Functionality
- **Browse & Search**: Advanced search with real-time suggestions and comprehensive filtering
- **Car Catalog**: Sortable grid view with multiple filter options (brand, price, year, fuel type, etc.)
- **Car Details**: Detailed vehicle pages with image galleries, specifications, and seller information
- **Shopping Cart**: Add cars for purchase or rental with flexible rental day selection
- **Wishlist**: Save favorite cars for later viewing
- **Compare**: Side-by-side comparison of up to 3 vehicles
- **Checkout**: Complete mock checkout process with order confirmation

### Design & UX
- **Dark Mode**: Toggle between light and dark themes
- **Responsive Design**: Mobile-first approach with breakpoints for all device sizes
- **Animations**: Smooth transitions and microinteractions using Framer Motion
- **Accessibility**: Keyboard navigation, ARIA labels, and focus management
- **Premium UI**: Modern design with custom color palette and elevated shadows

### Technical Features
- **TypeScript**: Full type safety throughout the application
- **Context API**: State management for cart, wishlist, compare, and UI
- **Custom Hooks**: Reusable hooks for debouncing, dark mode, and local storage
- **Local Storage**: Persist user preferences and cart data
- **Mock Data**: Comprehensive JSON datasets for cars, brands, and categories

## Tech Stack

- **React 18** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Utility-first styling
- **Framer Motion** - Animations
- **React Router** - Client-side routing
- **Lucide React** - Icon library

## Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Type check
npm run typecheck

# Lint code
npm run lint
```

## Project Structure

```
src/
├── components/
│   ├── ui/              # Reusable UI components (Button, Input, Modal, etc.)
│   ├── car/             # Car-specific components (CarCard)
│   ├── layout/          # Layout components (Navbar, Footer)
│   └── forms/           # Form components
├── contexts/            # React context providers
│   ├── CartContext.tsx
│   ├── WishlistContext.tsx
│   ├── CompareContext.tsx
│   └── UIContext.tsx
├── hooks/               # Custom React hooks
│   ├── useDarkMode.ts
│   ├── useDebounce.ts
│   └── useLocalStorage.ts
├── pages/               # Page components
│   ├── Home.tsx
│   ├── Categories.tsx
│   ├── CarDetail.tsx
│   ├── Cart.tsx
│   ├── Checkout.tsx
│   ├── Wishlist.tsx
│   ├── Compare.tsx
│   ├── About.tsx
│   └── Contact.tsx
├── data/                # Mock JSON data
│   ├── cars.json
│   ├── brands.json
│   ├── categories.json
│   └── users.json
├── types/               # TypeScript type definitions
├── utils/               # Utility functions
└── styles/              # Global styles
```

## Key Features Explained

### Search & Filtering
- Real-time debounced search with autocomplete suggestions
- Multi-criteria filtering (brand, price range, year, fuel type, transmission, condition)
- Dynamic sorting (price, year, newest)

### Shopping Experience
- Add cars to cart for purchase or rental
- Rental day calculator with dynamic pricing
- Persistent cart state using local storage
- Mock checkout process with order confirmation

### Comparison Tool
- Compare up to 3 vehicles side-by-side
- View detailed specifications and pricing
- Easy-to-read comparison table

### Dark Mode
- System-wide dark mode toggle
- Preference saved to local storage
- Smooth color transitions

## Customization

### Colors
Edit `tailwind.config.js` to customize the color palette:
- Primary: Light blue accent color
- Secondary: Neutral grays for text and backgrounds
- Success, Warning, Error: Status colors

### Mock Data
Update JSON files in `src/data/` to change:
- Available cars and their details
- Brand listings
- Category definitions

## Performance

- Code splitting via React Router
- Lazy loading of images
- Optimized bundle size (~390KB JS, ~31KB CSS)
- Debounced search for reduced re-renders

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

MIT License - feel free to use this project for learning or production.

## Acknowledgments

- Car images from [Pexels](https://www.pexels.com)
- Icons from [Lucide](https://lucide.dev)
- Fonts from [Google Fonts](https://fonts.google.com)
# rent-car
