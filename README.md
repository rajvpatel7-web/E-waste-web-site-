# E-Waste Solutions Website

A modern, responsive website for e-waste recycling and management services built with React and Tailwind CSS.

## Features

- 🟢 **Modern Design** - Clean, professional green-themed UI
- 📱 **Responsive** - Works perfectly on all devices
- ⚡ **Fast** - Optimized performance
- ♻️ **Eco-Friendly** - Sustainable design principles
- 📧 **Contact Form** - Easy customer communication
- 🎯 **Service Showcase** - Display your offerings

## Tech Stack

- **Frontend**: React.js
- **Styling**: Tailwind CSS
- **Build Tool**: Create React App

## Project Structure

```
src/
├── components/
│   ├── Navbar.js      - Navigation component
│   ├── Hero.js        - Hero section
│   ├── Services.js    - Services showcase
│   ├── About.js       - About section
│   ├── Contact.js     - Contact form
│   └── Footer.js      - Footer
├── App.js             - Main app component
├── index.js           - React entry point
└── index.css          - Global styles
```

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/rajvpatel7-web/E-waste-web-site-.git
cd E-waste-web-site-
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## Available Scripts

- `npm start` - Run the app in development mode
- `npm build` - Build the app for production
- `npm test` - Run tests

## Customization

### Colors
Edit `tailwind.config.js` to customize the color scheme.

### Content
Update component files in `src/components/` to modify:
- Company name and logo
- Service descriptions
- Contact information
- Social media links

### Images
Replace emoji placeholders with actual images by updating component files.

## Deployment

### Deploy to Vercel (Recommended)
```bash
npm install -g vercel
vercel
```

### Deploy to GitHub Pages
```bash
npm install --save-dev gh-pages
npm run build
npm run deploy
```

### Deploy to Netlify
1. Build the project: `npm run build`
2. Connect your GitHub repository to Netlify
3. Set build command: `npm run build`
4. Set publish directory: `build`

## License

MIT License - feel free to use this project for your e-waste business

## Support

For questions or support, contact: info@ewaste.com