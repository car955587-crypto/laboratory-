# Agarsen Laboratory - Professional Healthcare Platform

## Overview
Agarsen Laboratory is a modern, professional, and responsive Laboratory Test Comparison and Booking website built with a premium white and blue medical theme. The platform enables patients to search laboratory tests, compare prices, book tests online, request home sample collection, and download reports.

## Features
- 🔍 Advanced test search and comparison
- 💰 Real-time price comparison across laboratories
- 📅 Easy online booking system
- 🏥 Laboratory profile management
- 👨‍⚕️ Patient dashboard with booking history
- 📊 Comprehensive admin panel
- 📱 Fully responsive design (Mobile, Tablet, Desktop)
- 🎨 Modern glassmorphism UI effects
- 🌙 Dark mode support
- 🌍 Multi-language support (English & Hindi)
- 📧 Email, SMS & WhatsApp notifications
- 🗺️ Google Maps integration
- 💳 Multiple payment gateways (UPI, Card, Net Banking)

## Tech Stack
**Frontend:**
- HTML5
- CSS3 (Flexbox, Grid, Animations)
- JavaScript (ES6+)
- Bootstrap 5
- Icons: Font Awesome / Material Icons

**Backend:**
- PHP Laravel Framework

**Database:**
- MySQL

## Project Structure
```
agarsen-laboratory/
├── public/
│   ├── index.html
│   ├── css/
│   │   ├── style.css
│   │   ├── responsive.css
│   │   └── animations.css
│   ├── js/
│   │   ├── main.js
│   │   ├── search.js
│   │   └── booking.js
│   └── images/
│       ├── logos/
│       ├── laboratories/
│       ├── banners/
│       └── icons/
├── pages/
│   ├── home.html
│   ├── about.html
│   ├── search-tests.html
│   ├── compare-prices.html
│   ├── laboratories.html
│   ├── health-packages.html
│   ├── test-details.html
│   ├── book-test.html
│   ├── home-collection.html
│   ├── patient-dashboard.html
│   ├── lab-dashboard.html
│   ├── admin-dashboard.html
│   ├── blog.html
│   ├── contact.html
│   ├── faq.html
│   ├── privacy-policy.html
│   └── terms-conditions.html
├── backend/
│   ├── app/
│   ├── config/
│   ├── database/
│   ├── routes/
│   └── resources/
├── database/
│   └── migrations/
└── documentation/
    └── api-docs.md
```

## Getting Started

### Prerequisites
- PHP 8.0+
- MySQL 8.0+
- Composer
- Node.js (for build tools)

### Installation
1. Clone the repository
2. Run `composer install`
3. Copy `.env.example` to `.env`
4. Run `php artisan key:generate`
5. Run migrations: `php artisan migrate`
6. Start the development server: `php artisan serve`

## Pages & Features

### Patient-Facing Pages
1. **Home** - Hero section with search, popular tests, featured labs
2. **Search Tests** - Advanced search with filters and suggestions
3. **Compare Prices** - Side-by-side laboratory price comparison
4. **Test Details** - Comprehensive test information with FAQs
5. **Laboratories** - Laboratory profiles with ratings and reviews
6. **Health Packages** - Curated health checkup packages
7. **Book Test** - Streamlined booking workflow
8. **Home Collection** - Sample collection scheduling

### Patient Dashboard
- My Bookings & Booking History
- Download Reports
- Home Collection Status
- Payment History
- Profile Settings

### Laboratory Dashboard
- Test Management
- Price Management
- Booking Management
- Report Upload
- Staff Management
- Earnings Analytics

### Admin Dashboard
- Complete system management
- User management (Patients, Labs, Staff)
- Test & category management
- Booking & revenue analytics
- CMS for content management

### Information Pages
- About Us
- Blog
- Contact
- FAQ
- Privacy Policy
- Terms & Conditions

## Design Highlights
- **Color Scheme:** White (#FFFFFF), Professional Blue (#0066CC), Accent Blue (#00A8FF)
- **Glassmorphism Effects:** Modern frosted glass UI elements
- **Responsive Grid:** Mobile-first approach with Bootstrap 5
- **Smooth Animations:** CSS3 transitions and keyframe animations
- **Professional Typography:** Clean, readable medical-grade fonts
- **Dark Mode:** Complete dark theme support
- **Accessibility:** WCAG 2.1 AA compliant

## Available Tests
- CBC (Complete Blood Count)
- LFT (Liver Function Test)
- KFT (Kidney Function Test)
- Blood Sugar
- HbA1c
- Lipid Profile
- Vitamin D
- Vitamin B12
- Thyroid Profile
- Dengue
- Malaria
- COVID-19
- Urine Test
- Pregnancy Test

## Health Packages
- Full Body Checkup
- Diabetes Package
- Women's Health
- Men's Health
- Senior Citizen Package
- Heart Checkup
- Liver Package
- Kidney Package

## Extra Features
- 🔔 WhatsApp, Email & SMS Notifications
- 🗺️ Google Maps Integration
- 💬 Live Chat Support
- 📄 PDF Report Download with QR Code
- 🏷️ Offers & Coupons System
- ⭐ Ratings & Reviews
- 🔍 Search Suggestions & Advanced Filters
- 🎯 Sticky Header Navigation
- 🌐 Multi-language Support

## License
Proprietary - Agarsen Laboratory

## Support
For technical support, contact: tech@agarsen-laboratory.com
