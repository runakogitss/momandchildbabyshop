# MomAndChild Baby Shop - Static Website

## 📋 Overview
This is a static HTML website for MomAndChild Baby Shop, converted from the original React application. The website is fully functional and can be run directly from your local computer without any server setup.

## 🚀 How to Run

### Method 1: Direct File Opening
1. Navigate to the `static-website` folder
2. Double-click on `index.html`
3. The website will open in your default browser

### Method 2: Local Server (Recommended)
For better performance and to avoid CORS issues:

1. **Using Python (if installed):**
   ```bash
   cd static-website
   python -m http.server 8000
   ```
   Then open: http://localhost:8000

2. **Using Node.js (if installed):**
   ```bash
   cd static-website
   npx serve .
   ```

3. **Using Live Server (VS Code Extension):**
   - Install "Live Server" extension in VS Code
   - Right-click on `index.html`
   - Select "Open with Live Server"

## 📁 File Structure
```
static-website/
├── index.html          # Main HTML file
├── styles.css          # All CSS styles
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## ✨ Features Included

### 🎯 Core Functionality
- ✅ Responsive design (mobile-first)
- ✅ Hero slider with 3 slides
- ✅ Smooth scrolling navigation
- ✅ WhatsApp integration
- ✅ Mobile hamburger menu
- ✅ Trust indicators section
- ✅ Consultation process steps
- ✅ Product categories
- ✅ Store locations
- ✅ About section
- ✅ Newsletter signup
- ✅ Footer with contact info

### 🎨 Design Features
- ✅ BabyBjörn-inspired clean aesthetic
- ✅ Custom color palette (Mint, Coral, Peach)
- ✅ Nunito & Inter fonts
- ✅ Smooth animations and transitions
- ✅ Hover effects
- ✅ Card-based layouts
- ✅ Professional shadows and spacing

### 📱 Interactive Elements
- ✅ Hero image slider with navigation
- ✅ WhatsApp floating button
- ✅ Product consultation buttons
- ✅ Store contact buttons
- ✅ Newsletter subscription
- ✅ Mobile-responsive navigation
- ✅ Touch/swipe support for slider

### 🔧 Technical Features
- ✅ Vanilla JavaScript (no dependencies)
- ✅ CSS Grid and Flexbox layouts
- ✅ Intersection Observer for animations
- ✅ Debounced scroll events
- ✅ Keyboard navigation support
- ✅ Accessibility improvements
- ✅ Error handling for images
- ✅ Performance optimizations

## 📞 WhatsApp Integration

The website includes multiple WhatsApp integration points:

1. **Floating Button** - Always visible for quick contact
2. **Hero CTAs** - Different messages per slide
3. **Product Consultations** - Category-specific messages
4. **Store Contacts** - Location-specific messages

### WhatsApp Number Configuration
Current number: `+62 812 3456 7890` (placeholder)

To change the WhatsApp number:
1. Open `script.js`
2. Find line: `const phoneNumber = '6281234567890';`
3. Replace with your actual WhatsApp number (without + sign)

## 🎨 Customization

### Colors
The website uses CSS custom properties for easy color customization:
```css
:root {
    --color-mint: #A8E6CF;
    --color-coral: #FFB3BA;
    --color-peach: #FFD3B6;
    --color-warm-gray: #F7F7F7;
    --color-soft-text: #6B7280;
    --color-dark-text: #374151;
}
```

### Images
Replace the Pexels placeholder images with your own:
1. Save your images in the same folder
2. Update the `src` attributes in `index.html`
3. Recommended sizes:
   - Hero images: 1200x800px
   - Product images: 400x300px
   - About image: 800x600px

### Content
All text content is in Indonesian and can be easily modified in `index.html`:
- Store names and addresses
- Phone numbers
- Product descriptions
- Company information

## 📱 Mobile Responsiveness

The website is fully responsive with breakpoints at:
- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: 320px - 767px

## 🔍 SEO Features

- ✅ Semantic HTML structure
- ✅ Meta descriptions
- ✅ Alt tags for images
- ✅ Proper heading hierarchy
- ✅ Clean URLs (when served)

## 🚀 Performance

- ✅ Optimized CSS and JavaScript
- ✅ Efficient animations
- ✅ Lazy loading considerations
- ✅ Minimal external dependencies
- ✅ Compressed images recommended

## 🛠️ Browser Support

- ✅ Chrome 60+
- ✅ Firefox 60+
- ✅ Safari 12+
- ✅ Edge 79+
- ✅ Mobile browsers

## 📝 Notes

1. **Images**: Currently uses Pexels placeholder images. Replace with actual product photos.
2. **WhatsApp**: Update the phone number in `script.js` before going live.
3. **Content**: All text is in Indonesian (Bahasa Indonesia) as specified.
4. **Analytics**: Add Google Analytics code if needed.
5. **Forms**: Newsletter form shows alert - integrate with email service.

## 🔧 Troubleshooting

### Images not loading
- Check image URLs in `index.html`
- Ensure images are in the correct folder
- Use relative paths for local images

### WhatsApp not working
- Verify phone number format in `script.js`
- Test on mobile device for best results

### Styling issues
- Clear browser cache
- Check CSS file path in `index.html`
- Verify all CSS custom properties are defined

## 📞 Support

For technical support or customization requests, contact the development team.

---

**MomAndChild Baby Shop** - 25+ Tahun Pengalaman | 4 Toko di Semarang | Konsultasi Gratis