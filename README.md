# Yosef.store - Professional Digital Services Store

A luxury, production-ready digital services storefront built with Next.js, TypeScript, and TailwindCSS.

## 🌟 Features

- **Bilingual Support**: Instant language toggle between Arabic (RTL) and English (LTR) without page reload
- **Glassmorphism Design**: Modern luxury tech aesthetic with neon accents
- **Animated Background**: Moving grid particles, gradient animations, and glowing orbs
- **Service Ordering**: 7 premium services with WhatsApp integration for instant ordering
- **Course Registration**: 2 featured courses with device selection (Phone/Computer)
- **Contact Form**: Direct WhatsApp messaging with form validation
- **Fully Responsive**: Mobile-first design that works perfectly on all devices
- **Smooth Animations**: Framer Motion for delightful micro-interactions
- **Perfect RTL/LTR**: Seamless direction switching for Arabic and English

## 🚀 Tech Stack

- **Next.js 14** (App Router)
- **TypeScript** (Strict mode)
- **TailwindCSS** (Custom design system)
- **Framer Motion** (Animations)
- **React Context** (State management)

## 📦 Installation

1. Install dependencies:

```bash
npm install
```

2. Run the development server:

```bash
npm run dev
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser

## 🏗️ Project Structure

```
yosef-store/
├── app/
│   ├── layout.tsx          # Root layout with LanguageProvider
│   ├── page.tsx             # Main page
│   └── globals.css          # Global styles
├── components/
│   ├── AnimatedBackground.tsx  # Animated tech background
│   ├── Navbar.tsx              # Responsive navigation
│   ├── Hero.tsx                # Hero section
│   ├── Services.tsx            # Services grid
│   ├── OrderModal.tsx          # Service order modal
│   ├── Courses.tsx             # Courses section
│   ├── CourseModal.tsx         # Course registration modal
│   ├── Contact.tsx             # Contact section
│   └── Footer.tsx              # Footer
├── contexts/
│   └── LanguageContext.tsx     # Language state management
├── lib/
│   ├── translations.ts         # All translations
│   └── whatsapp.ts             # WhatsApp integration
├── package.json
├── tsconfig.json
├── tailwind.config.js
├── postcss.config.js
└── next.config.js
```

## 🎨 Design Features

- **Custom Color Palette**: Neon blue (#00d4ff), Neon purple (#b74cff), Neon pink (#ff4db8)
- **Glassmorphism Effects**: Backdrop blur with semi-transparent backgrounds
- **3D Card Hover**: Transform and shadow effects on service cards
- **Smooth Scrolling**: Anchor link navigation with smooth scroll behavior
- **Custom Scrollbar**: Gradient-styled scrollbar matching brand colors

## 📱 Responsive Breakpoints

- **Mobile**: < 640px
- **Tablet**: 640px - 1024px
- **Desktop**: > 1024px

## 🌐 WhatsApp Integration

All forms (Service Orders, Course Registrations, Contact) generate formatted WhatsApp messages with:
- User details (Name, Phone)
- Selected service/course
- Language preference
- Location (Tripoli, Libya)
- Additional details

WhatsApp Number: +218915166502

## 🎯 Services

1. Web Design & Development
2. Professional QR Code Creation
3. Business Card Design
4. CV / Resume Design
5. UI/UX Mobile App Interfaces
6. E-Book Creation
7. Professional Logo Design

## 📚 Courses

1. How to Use AI in Daily Life (4 Weeks, Beginner)
2. Website Creation from Scratch (8 Weeks, Intermediate)

## 🔧 Build for Production

```bash
npm run build
npm start
```

## 📄 License

© 2026 Yosef.store - All rights reserved

---

**Made with ❤️ in Tripoli, Libya**
