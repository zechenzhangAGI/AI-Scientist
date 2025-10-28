# The AI Scientist Website

A modern, responsive website for The AI Scientist project - the first comprehensive system for fully automated scientific discovery.

## Features

- **Modern Design**: Clean, professional design with gradient effects and smooth animations
- **Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **Interactive Elements**: Smooth scrolling, copy-to-clipboard functionality, and engaging hover effects
- **Performance Optimized**: Lazy loading, efficient animations, and optimized assets
- **Accessible**: Semantic HTML and ARIA labels for better accessibility

## Structure

```
website/
├── index.html          # Main HTML file with all sections
├── styles.css          # Complete styling with CSS variables and responsive design
├── script.js           # Interactive features and animations
└── README.md           # This file
```

## Sections

1. **Hero Section**: Eye-catching introduction with key statistics
2. **About Section**: Overview of the AI Scientist and its capabilities
3. **Features Section**: Six key features with numbered cards
4. **Example Papers**: Showcase of automatically generated research papers
5. **Templates**: Display of available research templates (official and community)
6. **Getting Started**: Step-by-step installation and usage guide
7. **Resources**: Links to documentation, paper, and community
8. **Footer**: Additional links and citation information

## Usage

### Local Development

Simply open `index.html` in a web browser:

```bash
cd website
open index.html  # macOS
xdg-open index.html  # Linux
start index.html  # Windows
```

Or use a local server:

```bash
# Python 3
python -m http.server 8000

# Node.js (if you have http-server installed)
npx http-server

# Then visit http://localhost:8000
```

### Deployment

The website is static and can be deployed to any hosting service:

- **GitHub Pages**: Push to a `gh-pages` branch
- **Netlify**: Drag and drop the website folder
- **Vercel**: Connect your repository
- **Any static host**: Upload the files via FTP/SFTP

## Customization

### Colors

Edit CSS variables in `styles.css`:

```css
:root {
    --primary: #6366f1;
    --secondary: #ec4899;
    --accent: #14b8a6;
    /* ... more variables */
}
```

### Content

All content is in `index.html`. Key sections to update:

- Hero text and statistics
- Feature descriptions
- Example papers
- Templates
- Getting started commands

### Styling

The CSS is organized into sections:

- Variables and Reset
- Navigation
- Buttons
- Hero Section
- Individual sections
- Footer
- Responsive breakpoints
- Animations

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Features Implemented

### Visual

- Gradient text effects
- Smooth animations and transitions
- Hover effects on cards
- Floating animation for hero image
- Parallax scrolling effect
- Progress indicator bar

### Interactive

- Smooth scroll to sections
- Mobile hamburger menu
- Copy-to-clipboard for code blocks
- Active navigation highlighting
- Intersection Observer for scroll animations
- Staggered animations for feature items
- 3D hover effect on template cards

### Performance

- CSS-only animations where possible
- Efficient JavaScript (event delegation)
- Lazy loading support
- Optimized asset loading

## Accessibility

- Semantic HTML5 elements
- ARIA labels on interactive elements
- Keyboard navigation support
- Sufficient color contrast
- Responsive text sizing

## Credits

Website designed and developed for The AI Scientist project by Sakana AI.

## License

Same license as the main AI Scientist project (MIT).
