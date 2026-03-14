# The Ultimate SQL Tutorial

A comprehensive, modern SQL tutorial website built with clean HTML, CSS, and JavaScript. Features a dark theme, interactive code blocks, and a focus on user experience.

## Overview

This website provides an in-depth guide to SQL (Structured Query Language), covering installation, database creation, table operations, queries, and more. It's designed with a sleek dark interface and includes practical examples.

## Features

- **Dark Theme**: Modern dark color scheme with accent colors
- **Responsive Design**: Works on desktop and mobile devices
- **Interactive Code Blocks**: All SQL code examples include copy-to-clipboard buttons with visual feedback
- **Syntax Highlighting**: Automatic SQL syntax highlighting for keywords, functions, strings, and comments
- **Smooth Animations**: Staggered fade-in animations for content
- **Scroll Progress Bar**: Visual indicator of reading progress
- **Custom Branding**: Uses ShineVerse logo and images throughout

## Structure

- **Hero Section**: Introduction with tutorial badge, title, and ShineVerse branding images
- **Table of Contents**: Sidebar navigation for easy access to sections
- **Main Content**: Step-by-step SQL tutorial with code examples
- **Footer**: Links to GitHub and LeetCode profiles, with ShineVerse branding

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Custom properties (CSS variables), flexbox, grid, animations
- **JavaScript**: 
  - Scroll progress tracking
  - SQL syntax highlighting
  - Copy-to-clipboard functionality
  - Content animations

## Images

The website uses the following images (located in the same directory):
- `ShineVerse Logo.png`: Logo image used in hero and footer
- `ShineVerse.png`: Additional branding image used in hero and footer

## Setup

1. Clone or download the repository
2. Ensure all files are in the same directory:
   - `index.html`
   - `ShineVerse Logo.png`
   - `ShineVerse.png`
3. Open `index.html` in any modern web browser

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Features in Detail

### Code Blocks
- All `<pre><code>` blocks have copy buttons
- Icons: Clipboard (copy) → Checkmark (copied)
- Uses modern `navigator.clipboard` API
- Fallback handling for older browsers

### Syntax Highlighting
Automatically highlights:
- SQL keywords (SELECT, FROM, WHERE, etc.)
- Functions (COUNT, SUM, AVG, etc.)
- Strings (single quotes)
- Numbers
- Comments (--)

### Responsive Design
- Desktop: Sidebar TOC + main content grid
- Mobile: Stacked layout, hidden sidebar

### Animations
- Fade-in animations on scroll
- Staggered delays for content elements
- Smooth scroll behavior

## Customization

### Colors
Modify CSS custom properties in `:root`:
```css
--bg: #0a0c10;        /* Main background */
--accent: #6ee7f7;     /* Accent color */
--text: #e2e8f0;       /* Primary text */
```

### Fonts
Uses Google Fonts:
- Sora (main font)
- JetBrains Mono (monospace for code)
- Playfair Display (headings)

## Contributing

This is a static website. To contribute:
1. Edit `index.html`
2. Test in multiple browsers
3. Ensure images are optimized

## License

© 2025 ShineVerse. All rights reserved.

## Links

- [GitHub](https://github.com/Shivambansal96)
- [LeetCode](https://leetcode.com/u/Shivambansa96/)