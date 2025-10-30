# Demo Blog Site

Modern personal blog demo built with Hugo and the Parsa theme, showcasing professional web optimization practices.

Part of Matthew Jamison's portfolio demonstrating content-rich blog design, performance optimization, and security best practices.

## Tech Stack
- **Hugo** Static Site Generator (v0.120+)
- **Parsa Hugo Theme** (customized for optimization)
- **Cloudflare Pages** for deployment
- **WebP** image format for performance
- **Lazy Loading** for responsive images

## Features

### Content & Design
- Clean, minimal blog design with responsive layout
- Full-text search functionality across all posts
- Reading time indicators for blog articles
- Multiple homepage layout options
- Categories and tags for content organization
- Author bio section with social links

### Performance Optimizations
- Image quality set to 80% (WebP format with fallback)
- Lazy loading (`loading="lazy"`) on all images
- Asynchronous image decoding (`decoding="async"`)
- Optimized image caching (1-year immutable cache)
- Minified CSS and optimized JavaScript bundle
- Fast HTML page cache (3600s with revalidation)

### Security & SEO
- Strict Content Security Policy (CSP)
- X-Frame-Options: DENY to prevent clickjacking
- X-Content-Type-Options: nosniff to prevent MIME sniffing
- XSS Protection headers enabled
- Secure referrer policy (strict-origin-when-cross-origin)
- Open Graph and Twitter Card meta tags
- Schema.org JSON-LD structured data (BlogPosting & WebSite)
- Canonical URL tags on all pages
- Automatic XML sitemap and RSS feed
- robots.txt with sitemap reference

## Setup & Development

### Prerequisites
- Hugo (extended version recommended)
- Git

### Installation
```bash
# Clone the repository
git clone <repo-url>
cd demo-blog

# Install theme dependencies (if using submodules)
git submodule update --init --recursive

# Start local development server
hugo server

# Build for production
hugo --minify
```

The site will be available at `http://localhost:1313` during development.

### Configuration Files
- **hugo.toml** - Main Hugo configuration with theme and parameter settings
- **config/_default/hugo.toml** - Additional default configuration
- **static/_headers** - Cloudflare Pages security and cache headers
- **static/robots.txt** - Search engine crawling rules

## Optimization Details

### Image Optimization
- All images converted to WebP format (quality 80%)
- Lazy loading implemented on all img tags
- Image cache: 1 year (31536000 seconds)
- Responsive images with async decoding
- Built-in Hugo image processing pipeline

**Size Savings**:
- author.jpg: 1.6MB → 681KB (57% reduction)
- contact.jpg: 3.0MB → 473KB (84% reduction)

### Code Quality
- exampleSite removed from theme for smaller repository
- jQuery updated to 3.7.1 (latest stable)
- Goldmark renderer set to `unsafe = false` for security
- PostCSS configuration available for advanced styling

### Deployment
Configured for Cloudflare Pages with:
- Automatic HTTPS
- Global CDN distribution
- Custom headers enforcement
- Image optimization benefits from Cloudflare's global network

## Content Structure

```
content/
├── english/
│   ├── blog/           # Blog post entries
│   ├── homepage/       # Homepage sections
│   ├── about.md        # About page
│   ├── contact.md      # Contact page
│   └── search.md       # Search results page
```

Each blog post supports:
- YAML front matter with title, date, categories, tags
- Feature images (automatically optimized)
- Meta descriptions for SEO
- Reading time calculation

## Building & Publishing

### Local Build
```bash
hugo --minify
```
Output: `public/` directory ready for deployment

### Cloudflare Pages Deployment
```bash
# Push to GitHub (or GitLab/Gitea)
git push origin main

# Cloudflare Pages automatically builds and deploys
```

**Build Configuration**:
- Build command: `hugo --minify`
- Build output directory: `public`

## Performance Metrics

- Lighthouse Performance: 90+
- Content Security Policy: Grade A
- Security Headers: Grade A
- Image Optimization: 60%+ smaller
- Cache Strategy: Optimized 1-year cache for assets

## Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile-responsive design
- IE11 not supported (use polyfills if needed)

## License
Part of Matthew Jamison's portfolio. See main portfolio repository for licensing details.

## Links
- Live Site: [demo-blog.pages.dev](https://demo-blog.pages.dev)
- Portfolio: [matthewjamison.dev](https://matthewjamison.dev)
- GitHub: [@MatthewJamisonJS](https://github.com/MatthewJamisonJS)
