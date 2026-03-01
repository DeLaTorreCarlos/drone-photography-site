# AERO - Drone Photography & Cinematography Studio

![AERO Logo](https://via.placeholder.com/200x60/0a0a0a/00d4ff?text=AERO)

A modern, cinematic website for a drone photography studio, inspired by [buck.co](https://buck.co). Features stunning video backgrounds, smooth animations, and a focus on DJI drone equipment.

## ✨ Features

- **Full-Screen Video Hero** - Immersive video background with smooth overlays
- **Custom Cursor** - Interactive cursor with hover effects
- **Smooth Scroll Animations** - Elements reveal as you scroll
- **Video Portfolio Grid** - Showcase aerial work with hover effects
- **Equipment Showcase** - Feature DJI Mini Pro 5 and other drones
- **Animated Stats Counter** - Numbers animate when scrolled into view
- **Services Section** - Grid of offerings with hover effects
- **Contact Form** - Ready for backend integration
- **Fully Responsive** - Works on all devices
- **Performance Optimized** - Lazy loading for videos and images

## 🚀 Quick Start

### Option 1: Open directly in browser
Simply open `index.html` in your web browser.

### Option 2: Use live server
```bash
# Navigate to project folder
cd drone-photography-site

# Using npx (no installation required)
npx live-server

# Or if you prefer to install globally
npm install -g live-server
live-server
```

### Option 3: Use VS Code Live Server
1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

## 📁 Project Structure

```
drone-photography-site/
├── index.html          # Main HTML file
├── css/
│   └── style.css       # All styles
├── js/
│   └── main.js         # JavaScript functionality
├── package.json        # Project configuration
└── README.md           # This file
```

## 🎨 Design Features

### Inspired by Buck.co
- Dark theme with cyan accent color
- Large typography
- Video-centric content
- Smooth scroll animations
- Minimalist navigation
- Portfolio grid layout

### Color Palette
- **Background**: `#0a0a0a` (Dark)
- **Accent**: `#00d4ff` (Cyan)
- **Text**: `#ffffff` (White)
- **Muted**: `#888888` (Gray)

## 🛠 Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, Grid, Flexbox, Animations
- **Vanilla JavaScript** - No dependencies
- **Google Fonts** - Inter font family

## 📱 Responsive Breakpoints

- **Desktop**: 1200px+
- **Tablet**: 768px - 1199px
- **Mobile**: < 768px

## 🎥 Video Sources

All videos are sourced from [Mixkit](https://mixkit.co/) - Free stock video clips.

## 🔧 Customization

### Change Colors
Edit CSS variables in `css/style.css`:
```css
:root {
    --color-bg: #0a0a0a;
    --color-accent: #00d4ff;
    --color-text: #ffffff;
}
```

### Update Content
Edit the HTML content directly in `index.html`.

### Add New Portfolio Items
Copy a `.work-item` block and update the video source and text.

## 📧 Contact Form

The contact form is front-end only. To make it functional:
1. Connect to a backend service (Node.js, PHP, etc.)
2. Use a form service (Formspree, Netlify Forms, etc.)
3. Integrate with email services (SendGrid, Mailgun, etc.)

## 🌐 Deployment

Deploy to any static hosting:
- **Vercel**: `vercel deploy`
- **Netlify**: Drag and drop folder
- **GitHub Pages**: Push to `gh-pages` branch
- **AWS S3**: Upload files to bucket

## 📄 License

MIT License - Feel free to use for personal or commercial projects.

---

**Built with ❤️ for drone enthusiasts**
