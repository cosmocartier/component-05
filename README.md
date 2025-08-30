# Capsules Animated Sticky Columns

A modern, interactive interior design showcase built with Next.js 15 and GSAP animations. This application features sophisticated scroll-triggered animations that create an engaging user experience for showcasing interior design services.

## 🎯 Project Overview

This is a **"Capsules Animated Sticky Columns"** application that demonstrates advanced web animation techniques. It creates a smooth, scroll-based experience where content columns animate in sequence as users scroll through the page.

### Key Features

- **Multi-Phase Scroll Animations**: 4 columns that animate in sequence based on scroll progress
- **Text Animation Effects**: Split text animations with line-by-line reveals
- **Smooth Scrolling**: Integrated Lenis for buttery-smooth scroll experience
- **Responsive Design**: Optimized for all device sizes
- **Modern UI**: Dark theme with sophisticated typography
- **Image Optimization**: Next.js Image component for performance

## 🛠️ Technology Stack

- **Framework**: Next.js 15 (App Router)
- **React**: Version 19
- **Animations**: GSAP (GreenSock Animation Platform) 3.13.0
- **Smooth Scrolling**: Lenis 1.3.4
- **Text Animation**: GSAP SplitText plugin
- **Styling**: CSS with custom properties
- **Typography**: DM Sans (Google Fonts)
- **Images**: Next.js Image optimization

## 📁 Project Structure

```
component-05/
├── public/
│   ├── img_01.jpg          # Interior design image 1
│   ├── img_02.jpg          # Interior design image 2
│   ├── img_03.jpg          # Interior design image 3
│   └── [other assets]
├── src/
│   └── app/
│       ├── globals.css     # Global styles and animations
│       ├── layout.js       # Root layout component
│       └── page.js         # Main page with animations
├── package.json            # Dependencies and scripts
├── next.config.mjs         # Next.js configuration
└── jsconfig.json          # JavaScript configuration
```

## 🚀 Getting Started

### Prerequisites

- **Node.js**: Version 18.17 or higher
- **npm**: Version 9 or higher (or yarn/pnpm)

### Installation

1. **Clone the repository**
   ```bash
   git clone [your-repository-url]
   cd component-05
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000) to see the application.

## 📦 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## 🎨 How It Works

### Animation Phases

The application uses scroll-triggered animations with three main phases:

1. **Phase 0 (0-30% scroll)**: Initial state with all columns positioned
2. **Phase 1 (30-60% scroll)**: First column fades out, second column slides in
3. **Phase 2 (60%+ scroll)**: Second column fades out, third column slides in with text swap

### Key Animation Components

- **ScrollTrigger**: Manages scroll-based animation triggers
- **SplitText**: Splits text into lines for individual animation
- **Lenis**: Provides smooth scrolling experience
- **GSAP Tweens**: Handles all transform and opacity animations

### Content Sections

1. **Intro Section**: Welcome message
2. **Sticky Columns Section**: Main animated content area
   - Column 1: Text content about design philosophy
   - Column 2: Two overlapping images with clip-path animations
   - Column 3: Text content with content swapping animation
   - Column 4: Final image showcase
3. **Outro Section**: Call-to-action message

## 🚀 Deployment

### Vercel (Recommended)

1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Deploy**
   ```bash
   vercel
   ```

3. **Follow the prompts** to connect your repository and deploy

### Other Platforms

#### Netlify

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Deploy the `out` folder** to Netlify

#### Traditional Server Deployment

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Start the production server**
   ```bash
   npm run start
   ```

3. **Configure your server** to run on port 3000 (or set `PORT` environment variable)

### Environment Variables

No environment variables are required for this application, but you can set:

- `PORT`: Custom port for the server (default: 3000)
- `NODE_ENV`: Set to `production` for production builds

## 🔧 Customization

### Adding New Images

1. Place images in the `public/` directory
2. Update the `src` attributes in `page.js`
3. Ensure images are optimized for web (recommended: JPG format, max 2MB)

### Modifying Animations

1. **Timing**: Adjust the scroll progress percentages in the `onUpdate` function
2. **Effects**: Modify GSAP tween parameters in the animation blocks
3. **Text**: Update the text content in the JSX structure

### Styling Changes

1. **Colors**: Modify CSS custom properties in `globals.css`
2. **Typography**: Update font imports and family declarations
3. **Layout**: Adjust column widths and positioning in CSS

## 📱 Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 🐛 Troubleshooting

### Common Issues

1. **Animations not working**
   - Ensure GSAP plugins are properly registered
   - Check browser console for errors
   - Verify all dependencies are installed

2. **Images not loading**
   - Check file paths in `public/` directory
   - Ensure image files exist and are accessible
   - Verify Next.js Image component usage

3. **Scroll animations jerky**
   - Ensure Lenis is properly initialized
   - Check for conflicting CSS scroll behaviors
   - Verify ScrollTrigger is registered

### Performance Optimization

- Images are automatically optimized by Next.js
- GSAP animations use `will-change` CSS property for GPU acceleration
- Lenis provides smooth scrolling with RAF (RequestAnimationFrame)

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or issues:
- Create an issue in the repository
- Check the troubleshooting section above
- Review GSAP and Next.js documentation

---

**Built with ❤️ using Next.js and GSAP**
