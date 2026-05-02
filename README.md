[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/1moSXVmO)

# HALISI CONNECT

**Sharif Alawi** | Reg: 5599 | BCS | Web Technologies Lab - SUZA Semester II 2025/2026

## 🌴 Platform Overview

A responsive web platform connecting **tourists** with **local Zanzibar cultural providers**. 

**Key Features:**
- **Tourists**: Search/browse providers, view detailed profiles (location maps, photos, videos), book & pay via M-Pesa mock.
- **Providers**: Create profiles showcasing services (Taarab music, spice tours, Swahili cooking, henna, walks).
- **Admins**: Login for platform management (future).
- **Responsive design** with Zanzibar-themed CSS (sunset/orange, ocean blue, spice gold).

**Live Demo:** Open `index.html` or use `live-server`.

## 🚀 Sample Providers (Mock Data)
1. **Amina Taarab Queen** (Stone Town) - Music shows/lessons
2. **Juma Spice Master** (Spice Farms) - Tours/cooking
3. **Fatma Swahili Chef** (Kendwa Beach) - Beach classes
4. **Omar Cultural Guide** (Jozani) - Nature walks
5. **Zainab Henna Artist** (Stone Town) - Traditional designs

## 📱 Features Implemented
- Hero landing page with search
- Filterable providers directory
- Dynamic provider profiles (Google Maps embed, YouTube videos)
- Services table with pricing (TZS)
- Mock M-Pesa payment modal + localStorage bookings
- Role-based login (tourist/provider/admin)
- Fully responsive mobile-first design
- Vanilla JS - no frameworks

## 🎨 Design
- **Zanzibar theme**: Vibrant sunset gradients, ocean blues, spice accents
- Animations/hovers for cards/modals
- Google Fonts (Poppins), Unsplash images, iframe embeds

## 🧪 Testing & Validation
Run validators:
```bash
cd html-webp-pages-al-sharif5599-main
python3 scripts/check_html.py files  # Note: Add image to pass
python3 scripts/check_html.py index_a11y  # OK
# etc.
```

## 📁 File Structure
```
├── index.html          # Landing page
├── providers.html      # Providers list
├── provider-profile.html # Detailed profile (?id=1)
├── login.html          # User roles
├── styles.css          # Zanzibar theme
├── scripts/app.js      # Data/logic/search/payment
└── images/             # Add local photos
```

## 🚀 Quick Start
```bash
# Preview
live-server  # npm i -g live-server
# or open index.html
```

**AI Assistance**: Used BLACKBOXAI for structure, theme design, JS logic.

---
*Karibu Zanzibar! Taste authentic culture with locals.*

# innovators-of-suza
# innovators-of-suza
# innovators-of-suza
