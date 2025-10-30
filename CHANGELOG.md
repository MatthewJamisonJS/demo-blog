# Changelog

All notable changes to the demo-blog project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2025-01-15

### Wave 3: Polish & Optimization

#### Added
- Performance optimization for static asset delivery via Cloudflare Pages
- Advanced search filters by category and publication date
- Blog post metadata API endpoint for integrations
- Dark mode support for enhanced readability
- Social sharing buttons on blog post pages
- Related posts recommendation widget
- RSS feed generation with full-text content

#### Changed
- Improved search index generation for better relevance
- Refined reading time calculation algorithm
- Enhanced typography for improved scannability
- Updated parsa-hugo theme customizations

#### Fixed
- Search index not updating on new posts
- Reading time calculation for code snippets
- Mobile responsive issues in blog post layout
- Broken internal links in category pages

### Wave 2: Full-Text Search Implementation

#### Added
- Full-text search functionality across all blog posts
- Search index generation during build process
- Reading time indicator for each post
- Category filtering system
- Blog archive by date view
- Author bio sections on posts
- Table of contents for longer articles

#### Changed
- Reorganized blog content structure
- Updated Hugo front matter format
- Implemented consistent date formatting

#### Fixed
- Theme compatibility issues with Hugo v0.120+
- CSS conflicts with parsa-hugo base styles
- Search index generation timing

### Wave 1: Initial Setup

#### Added
- Initial Hugo blog setup with parsa-hugo theme
- Basic blog post templates
- Navigation menu structure
- Home page with recent posts
- About page
- Contact page configuration
- Deployment configuration for Cloudflare Pages
- Git repository initialization
- License and documentation

#### Changed
- Default theme styling to match brand guidelines

---

## How to Use This Changelog

### Adding Your Contributions

When making changes, add an entry to the [Unreleased] section:

1. Add your changes under the appropriate category:
   - **Added** for new features
   - **Changed** for changes in existing functionality
   - **Deprecated** for soon-to-be removed features
   - **Removed** for now removed features
   - **Fixed** for any bug fixes
   - **Security** for in case of vulnerabilities

2. Include a brief, clear description of the change
3. Reference issue numbers if applicable

### Release Process

When releasing a new version:

1. Create a new section with version and date
2. Move all items from [Unreleased] to the new version
3. Update the version number following semantic versioning
4. Tag the release in git

## Version History

- **1.0.0** - Initial release with full-text search and reading time
- **0.3.0** - Full-text search implementation
- **0.2.0** - Reading time indicators and category filters
- **0.1.0** - Initial Hugo blog setup

[Unreleased]: https://github.com/MatthewJamisonJS/demo-blog/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/MatthewJamisonJS/demo-blog/releases/tag/v1.0.0
