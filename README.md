# 5-Page Responsive Website

A clean, responsive website built with pure HTML5 and CSS3.

## Project Structure

```
joushua/
├── index.html          # Home page
├── page2.html          # Page 2
├── page3.html          # Page 3
├── page4.html          # Page 4
├── page5.html          # Page 5
├── css/
│   ├── variables.css   # CSS variables (design tokens)
│   ├── style.css       # Main stylesheet
│   └── responsive.css  # Responsive media queries
├── assets/
│   ├── images/         # Image assets
│   ├── icons/          # Icon assets
│   └── fonts/          # Custom fonts
└── README.md
```

## Getting Started

1. **Review the Figma Design**
   - Open your Figma file
   - Extract design tokens (colors, fonts, spacing)
   - Note the layout structure for each page

2. **Update CSS Variables**
   - Open `css/variables.css`
   - Replace placeholder values with actual values from Figma:
     - Colors (hex codes)
     - Font families and sizes
     - Spacing values
     - Border radius
     - Shadows

3. **Customize Each Page**
   - Open each HTML file (index.html, page2.html, etc.)
   - Update content to match Figma design
   - Add images to `assets/images/` folder
   - Reference images: `<img src="assets/images/your-image.jpg" alt="Description">`

4. **Test Responsiveness**
   - Open pages in browser
   - Use browser DevTools to test different screen sizes
   - Adjust breakpoints in `css/responsive.css` if needed

## How to Use

1. Simply open any HTML file in your browser
2. No build process required - pure HTML/CSS
3. All pages are linked via navigation menu

## Responsive Breakpoints

- **Mobile**: Up to 768px
- **Tablet**: 769px - 1024px
- **Desktop**: 1025px and above

## Next Steps

1. Extract design specifications from Figma
2. Update CSS variables with actual design values
3. Add content and images to each page
4. Customize styles to match Figma exactly
5. Test on multiple devices/browsers

## Tips

- Use browser DevTools (F12) to inspect and test
- Test on real devices when possible
- Keep images optimized (use WebP format if possible)
- Maintain semantic HTML structure
- Follow mobile-first approach

