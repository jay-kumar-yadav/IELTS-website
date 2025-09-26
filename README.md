# IELTS Pro - Modern IELTS Institute Website

A modern, responsive website for a fictional IELTS Institute built with React JS and Tailwind CSS. This project showcases a professional design with clean UI/UX principles and full responsiveness across all devices.

## 🚀 Features

- **Modern Design**: Clean, professional interface with gradient backgrounds and smooth animations
- **Fully Responsive**: Optimized for mobile phones, tablets, and desktop screens
- **Interactive Components**: Hover effects, smooth transitions, and engaging animations
- **SEO Friendly**: Semantic HTML structure with proper heading hierarchy
- **Accessible**: ARIA labels and keyboard navigation support

## 📱 Responsive Design

The website is fully responsive and optimized for:

- **Mobile Phones** (320px - 768px)
- **Tablets** (768px - 1024px) 
- **Desktop/Laptop** (1024px+)

## 🎨 Design Sections

### 1. **Navigation Bar**
- Fixed header with smooth scrolling
- Mobile-responsive hamburger menu
- Logo and navigation links
- Call-to-action button

### 2. **Hero Section**
- Eye-catching headline with gradient text
- Compelling sub-text and value proposition
- Dual call-to-action buttons
- Interactive hero image with floating elements
- Trust indicators (free trial, no credit card)

### 3. **Features Section**
- 4 feature cards with icons and descriptions:
  - AI Speaking Practice
  - Mock Tests
  - AI Band Score Predictor
  - Personalized Study Plan
- Statistics showcase
- Hover animations and transitions

### 4. **Testimonials Section**
- 3 student testimonials with photos
- Star ratings and band scores
- Country information
- Call-to-action section

### 5. **Footer**
- Company information and social links
- Quick navigation links
- Resource links
- Contact information
- Legal links (Privacy Policy, Terms)

## 🛠️ Technology Stack

- **Frontend Framework**: React 19.1.1
- **Build Tool**: Vite 7.1.7
- **Styling**: Tailwind CSS 3.4.17
- **Icons**: Heroicons (SVG)
- **Images**: Unsplash (placeholder images)

## 📦 Installation & Setup

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Build for production**
   ```bash
   npm run build
   ```

5. **Preview production build**
   ```bash
   npm run preview
   ```

## 🏗️ Project Structure

```
frontend/
├── public/
│   └── vite.svg
├── src/
│   ├── components/
│   │   ├── Navbar.jsx          # Navigation component
│   │   ├── Hero.jsx            # Hero section component
│   │   ├── Features.jsx       # Features section component
│   │   ├── Testimonials.jsx    # Testimonials component
│   │   └── Footer.jsx          # Footer component
│   ├── assets/
│   │   └── react.svg
│   ├── App.jsx                 # Main app component
│   ├── App.css                 # App styles
│   ├── index.css               # Global styles with Tailwind
│   └── main.jsx                # Entry point
├── index.html                  # HTML template
├── package.json                # Dependencies and scripts
├── tailwind.config.js          # Tailwind configuration
├── vite.config.js              # Vite configuration
└── README.md                   # Project documentation
```

## 🎨 Design Features

### Color Palette
- **Primary Blue**: #2563eb (Blue-600)
- **Secondary Purple**: #7c3aed (Purple-600)
- **Success Green**: #10b981 (Green-500)
- **Warning Orange**: #f59e0b (Orange-500)
- **Text Gray**: #374151 (Gray-700)
- **Background**: #f8fafc (Gray-50)

### Typography
- **Headings**: Bold, large sizes with proper hierarchy
- **Body Text**: Clean, readable font with good line height
- **Responsive**: Font sizes adjust based on screen size

### Animations
- **Hover Effects**: Smooth color transitions
- **Transform Effects**: Scale and translate animations
- **Gradient Backgrounds**: Dynamic color transitions
- **Floating Elements**: Subtle movement animations

## 📱 Responsive Breakpoints

```css
/* Mobile First Approach */
sm: 640px   /* Small devices */
md: 768px   /* Medium devices */
lg: 1024px  /* Large devices */
xl: 1280px  /* Extra large devices */
2xl: 1536px /* 2X large devices */
```

## 🚀 Performance Features

- **Optimized Images**: WebP format with fallbacks
- **Lazy Loading**: Images load as needed
- **Minimal Bundle**: Tree-shaking and code splitting
- **Fast Loading**: Vite's fast build system
- **SEO Optimized**: Semantic HTML and meta tags

## 🔧 Customization

### Adding New Sections
1. Create a new component in `src/components/`
2. Import and add to `App.jsx`
3. Style with Tailwind classes

### Modifying Colors
Update the color palette in `tailwind.config.js`:
```javascript
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#your-color',
        secondary: '#your-color',
      }
    }
  }
}
```

### Adding Animations
Use Tailwind's animation utilities or add custom CSS:
```css
@keyframes custom-animation {
  from { transform: translateY(0); }
  to { transform: translateY(-10px); }
}
```

## 📄 License

This project is created for educational purposes. Feel free to use and modify as needed.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or support, please contact:
- Email: support@ieltspro.com
- Phone: +1 (555) 123-4567

---

**Built with ❤️ using React and Tailwind CSS**