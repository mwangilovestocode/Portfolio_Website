# Moses Mwangi — Portfolio Website

Personal portfolio and business site for **Moses Mwangi (Moses G / MG)**, a freelance web designer & developer based in Nairobi, Kenya, helping local SMEs and service providers build credible, conversion-focused online presences.

🔗 Live site: [mosesmwangi.co.ke](https://mosesmwangi.co.ke)

## About This Project

This site serves as both a personal portfolio and a working business front-end — showcasing real client work, services, and an active blog, while doubling as a hands-on build for sharpening front-end fundamentals (HTML, CSS, JavaScript, and basic PHP).

## Pages

| Page | File | Description |
|---|---|---|
| Home | `index.html` | Hero intro, services overview, principles, testimonials, CTA |
| About | `about.html` | Personal story and background |
| Web Design & Development | `web-development.html` | Core service offering |
| SEO Services | `seo-service.html` | Local SEO & Google Business Profile focused service page, built for Kenyan SMEs |
| Projects | `projects.html` | Filterable case studies — real client work for **GreenDoctors Limited** and **Usafi Dental Service**, with pulled testimonials |
| Blog | `blog.html` | Articles on visibility, SEO, and growing a business online |
| Contact | `contact.html` | Contact form (PHP-powered) + embedded map |

## Built With

- **HTML5** — semantic markup across all pages
- **CSS3** — custom properties (CSS variables) for a consistent purple brand palette, responsive layout
- **Vanilla JavaScript** — mobile nav toggle, project filtering (`script.js`)
- **PHP** — contact form handler (`form-handler.php`)
- **Font Awesome** — icons
- **Google Fonts** — Poppins / Miniver

## Features

- Fully responsive layout across all pages
- Mobile hamburger navigation menu
- Filterable project grid (All / Web Design / Healthcare) with real client testimonials
- Unified 4-column footer (`footer-v3`) shared across all pages
- Contact form with PHP backend mail handler

## Project Structure

```
├── index.html
├── about.html
├── web-development.html
├── seo-service.html
├── projects.html
├── blog.html
├── contact.html
├── form-handler.php
├── script.js
├── styles.css
└── Images/
```

## Running Locally

Static pages (everything except the contact form) can be opened directly in a browser, or served with a tool like VS Code's Live Server.

The contact form (`form-handler.php`) requires a PHP server to run — use **XAMPP** locally, or any PHP-enabled host in production. It won't function by opening `contact.html` directly in a browser.

## Notes / Known Issues

- Image paths are inconsistently cased (`Images/...` vs `images/...`) across some files. This works fine on Windows/Mac locally but **will break on case-sensitive hosting** (e.g., GitHub Pages on Linux). Worth standardizing before going live.

## Author

**Moses Mwangi**
Freelance Web Designer & Developer · Nairobi, Kenya
📧 info@mosesmwangi.co.ke · 📞 0771 671502

---
© 2026 Moses Mwangi. All rights reserved.
