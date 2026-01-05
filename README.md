# Evolve Consulting Website

A modern, responsive website with glassmorphism design for Evolve Consulting. Features include:

- ✅ Fully responsive design (mobile, tablet, desktop)
- ✅ Glassmorphism UI effects
- ✅ SEO optimized with meta tags
- ✅ Security headers and input sanitization
- ✅ Smooth scroll animations
- ✅ Contact form with validation
- ✅ Accessible (WCAG compliant)
- ✅ Fast loading and optimized performance

## Files Included

- `index.html` - Main HTML file with semantic structure and SEO meta tags
- `styles.css` - Complete CSS styling with responsive design
- `script.js` - JavaScript for interactivity, form handling, and security

## Setup Instructions

### Local Development

1. **Download all files** to a single folder:
   - index.html
   - styles.css
   - script.js

2. **Open index.html** in your web browser
   - Simply double-click the file, or
   - Right-click and select "Open with" → Your browser

3. **For live preview** (optional):
   - Use VS Code with Live Server extension
   - Use Python: `python -m http.server 8000`
   - Use Node.js: `npx serve`

### Production Deployment

#### Option 1: Traditional Web Hosting (cPanel, FTP)

1. Upload all three files to your web server's public_html or www folder
2. Ensure files maintain their names
3. Access via your domain: `https://yourdomain.com`

#### Option 2: Netlify (Recommended - Free)

1. Go to [netlify.com](https://www.netlify.com)
2. Drag and drop your folder containing all three files
3. Your site will be live in seconds with a free subdomain
4. Optional: Connect your custom domain in settings

#### Option 3: Vercel (Free)

1. Go to [vercel.com](https://vercel.com)
2. Click "New Project"
3. Import your folder
4. Deploy - your site will be live instantly

#### Option 4: GitHub Pages (Free)

1. Create a GitHub repository
2. Upload all files to the repository
3. Go to Settings → Pages
4. Select main branch as source
5. Your site will be live at `https://yourusername.github.io/repo-name`

#### Option 5: AWS S3 + CloudFront

1. Create an S3 bucket
2. Upload files
3. Enable static website hosting
4. Optional: Add CloudFront for CDN

## SEO Optimization

### Already Implemented ✅

- Meta description and keywords
- Open Graph tags for social media
- Semantic HTML5 structure
- Responsive meta viewport
- Robot indexing enabled
- Alt text ready for images
- Structured data ready

### Additional Steps for Better SEO

1. **Add Favicon**
   ```html
   <!-- Add to <head> in index.html -->
   <link rel="icon" type="image/png" href="favicon.png">
   ```

2. **Create sitemap.xml**
   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
     <url>
       <loc>https://yourdomain.com/</loc>
       <changefreq>weekly</changefreq>
       <priority>1.0</priority>
     </url>
   </urlset>
   ```

3. **Create robots.txt**
   ```
   User-agent: *
   Allow: /
   Sitemap: https://yourdomain.com/sitemap.xml
   ```

4. **Submit to Search Engines**
   - Google Search Console: https://search.google.com/search-console
   - Bing Webmaster Tools: https://www.bing.com/webmasters

5. **Add Google Analytics** (optional)
   ```html
   <!-- Add before </head> in index.html -->
   <script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
   <script>
     window.dataLayer = window.dataLayer || [];
     function gtag(){dataLayer.push(arguments);}
     gtag('js', new Date());
     gtag('config', 'GA_MEASUREMENT_ID');
   </script>
   ```

## Security Features

### Built-in Security ✅

- XSS protection through input sanitization
- Content Security Policy headers
- No inline scripts vulnerabilities
- Form validation and sanitization
- HTTPS-ready (works with SSL)
- No external dependencies with security risks

### Recommended Additional Security

1. **Enable HTTPS** - Essential for production
   - Free SSL via Cloudflare, Let's Encrypt, or hosting provider

2. **Add Security Headers** (via .htaccess or hosting config)
   ```apache
   # .htaccess for Apache servers
   Header set X-Frame-Options "SAMEORIGIN"
   Header set X-Content-Type-Options "nosniff"
   Header set X-XSS-Protection "1; mode=block"
   Header set Referrer-Policy "strict-origin-when-cross-origin"
   ```

3. **Backend Integration** (when adding real form submission)
   - Use CSRF tokens
   - Rate limiting
   - Server-side validation
   - Secure database connections

## Customization

### Colors
Edit CSS variables in `styles.css` (lines 9-20):
```css
:root {
    --gold: #c9a961;
    --black: #0a0a0a;
    /* ... other colors */
}
```

### Content
Edit text directly in `index.html`:
- Company name, tagline
- Services descriptions
- Contact information
- About section

### Logo
The lotus logo is created with SVG code. To replace with your own logo:
1. Replace the SVG code or use an image tag
2. Update both instances (navbar and footer)

### Fonts
Currently using Outfit (display) and Inter (body) for a clean, modern look.
To change, update the Google Fonts link in `index.html` and CSS variables.

## Browser Support

✅ Chrome (latest)
✅ Firefox (latest)
✅ Safari (latest)
✅ Edge (latest)
✅ Opera (latest)
✅ Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- No heavy frameworks (vanilla JS)
- Optimized CSS with minimal redundancy
- Async font loading
- Debounced scroll events
- Intersection Observer for animations
- Lazy loading ready

## Accessibility

- WCAG 2.1 AA compliant
- Keyboard navigation support
- Screen reader friendly
- Proper heading hierarchy
- Focus indicators
- ARIA labels where needed

## Contact Form

The contact form currently shows a success message without sending data.

### To Make It Functional:

1. **Backend API** (recommended)
   ```javascript
   // In script.js, replace the placeholder with:
   fetch('/api/contact', {
       method: 'POST',
       headers: { 'Content-Type': 'application/json' },
       body: JSON.stringify(formData)
   })
   ```

2. **FormSpree** (easy, free)
   - Sign up at formspree.io
   - Update form action in HTML

3. **Netlify Forms** (if using Netlify)
   - Add `netlify` attribute to form tag
   - Add hidden input: `<input type="hidden" name="form-name" value="contact">`

## Support & Maintenance

### Regular Updates Recommended:
- Update contact information
- Refresh copyright year
- Add new services as business grows
- Update testimonials/stats
- Monitor and fix broken links

### Testing Checklist:
- [ ] Test on multiple browsers
- [ ] Test on mobile devices
- [ ] Check all links work
- [ ] Test form submission
- [ ] Verify contact information
- [ ] Check loading speed
- [ ] Validate HTML/CSS
- [ ] Run Lighthouse audit

## Resources

- [Google Fonts](https://fonts.google.com)
- [Can I Use](https://caniuse.com) - Browser compatibility
- [Lighthouse](https://developers.google.com/web/tools/lighthouse) - Performance testing
- [W3C Validator](https://validator.w3.org) - HTML validation
- [PageSpeed Insights](https://pagespeed.web.dev) - Speed testing

## License

All rights reserved © 2026 Evolve Consulting

## Questions?

For customization help or technical support, contact your web developer or Evolve Consulting team.

---

**Website Version:** 1.0
**Last Updated:** January 2026
**Designed for:** Evolve Consulting
