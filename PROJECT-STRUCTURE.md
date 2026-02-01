# 📁 Project File Structure

```
yosef-store/
│
├── 📂 app/                          # Next.js App Router
│   ├── layout.tsx                   # Root layout with metadata & LanguageProvider
│   ├── page.tsx                     # Main home page
│   └── globals.css                  # Global styles with TailwindCSS
│
├── 📂 components/                   # React Components
│   ├── AnimatedBackground.tsx       # Animated tech background (grid, particles, orbs)
│   ├── Navbar.tsx                   # Responsive navbar with language toggle
│   ├── Hero.tsx                     # Hero section with CTA buttons
│   ├── Services.tsx                 # 7 service cards in grid layout
│   ├── OrderModal.tsx               # Service order form modal
│   ├── Courses.tsx                  # 2 course cards
│   ├── CourseModal.tsx              # Course registration form modal
│   ├── Contact.tsx                  # Contact info + form
│   └── Footer.tsx                   # Footer with social links
│
├── 📂 contexts/                     # React Context
│   └── LanguageContext.tsx          # Language state (AR/EN toggle)
│
├── 📂 lib/                          # Utilities
│   ├── translations.ts              # All AR/EN translations
│   └── whatsapp.ts                  # WhatsApp link generators
│
├── 📄 package.json                  # Dependencies
├── 📄 tsconfig.json                 # TypeScript config
├── 📄 tailwind.config.js            # TailwindCSS config (colors, animations)
├── 📄 postcss.config.js             # PostCSS config
├── 📄 next.config.js                # Next.js config
├── 📄 .gitignore                    # Git ignore rules
├── 📄 README.md                     # Full documentation
└── 📄 SETUP-INSTRUCTIONS.md         # Setup guide (YOU ARE HERE)
```

## 🎯 Key Files Explained

### **app/layout.tsx**
- Root layout for the entire app
- Includes SEO metadata
- Wraps everything in LanguageProvider
- Sets initial lang="ar" and dir="rtl"

### **app/page.tsx**
- Main homepage
- Imports and displays all sections in order
- Client-side component

### **app/globals.css**
- TailwindCSS directives
- Custom utility classes (.glass, .text-gradient)
- Custom scrollbar styles
- Smooth transitions

### **components/Navbar.tsx**
- Sticky navigation with glassmorphism
- Language toggle (AR ↔ EN)
- Smooth scroll to sections
- Mobile menu with hamburger icon
- Changes background on scroll

### **components/Hero.tsx**
- Large title and subtitle
- Two CTA buttons (Browse Services, WhatsApp)
- Image placeholder with float animation
- Responsive grid layout

### **components/Services.tsx**
- Grid of 7 service cards
- Each card has: title, description, badge, 5-star rating, buttons
- "Order Now" opens OrderModal
- Hover effects with 3D transform
- Image placeholders for each service

### **components/OrderModal.tsx**
- Glassmorphism modal with form
- Fields: Name, Phone, Service (auto-filled), Details
- Form validation
- Generates WhatsApp link with formatted message
- Opens in new tab

### **components/Courses.tsx**
- 2 course cards with purple/pink gradient theme
- Shows duration and level
- "Register Now" opens CourseModal
- Hover glow effects

### **components/CourseModal.tsx**
- Course registration form
- Fields: Name, Phone, Course (auto-filled), Device (Phone/Computer)
- Toggle buttons for device selection
- WhatsApp integration

### **components/Contact.tsx**
- Left side: Phone and Location cards
- Right side: Contact form (Name, Phone, Subject)
- All sends to WhatsApp
- Decorative quote block

### **components/Footer.tsx**
- Brand logo with gradient
- Social media links (placeholders)
- Copyright notice
- Animated heart "Made with ❤️ in Libya"
- Background glow effects

### **contexts/LanguageContext.tsx**
- React Context for language state
- `language`: 'ar' | 'en'
- `t`: Current translations object
- `toggleLanguage()`: Switch between AR/EN
- `isRTL`: Boolean for text direction
- Updates document.dir and document.lang automatically

### **lib/translations.ts**
- Complete bilingual translations
- Nested object structure
- All UI text, services, courses, modals
- TypeScript typed for safety

### **lib/whatsapp.ts**
- WhatsApp number: +218915166502
- Display number: 0915166502
- Functions to create WhatsApp links:
  - `createOrderWhatsAppLink()`
  - `createCourseRegistrationWhatsAppLink()`
  - `createContactWhatsAppLink()`
- Formats messages with emojis

### **tailwind.config.js**
- Custom colors (neon-blue, neon-purple, neon-pink)
- Custom animations (float, pulse-slow, gradient)
- Extended theme
- Glassmorphism utilities

## 🔄 Data Flow

```
User clicks "Order Now" 
  → OrderModal opens
  → User fills form
  → Validation runs
  → createOrderWhatsAppLink() generates URL
  → Opens WhatsApp with pre-filled message
  → User sends message to +218915166502
```

## 🌐 Language Toggle Flow

```
User clicks AR/EN button
  → toggleLanguage() called
  → Context updates language state
  → useEffect detects change
  → Updates document.dir (rtl/ltr)
  → Updates document.lang (ar/en)
  → All components re-render with new translations
  → NO PAGE RELOAD! ✅
```

## 🎨 Design System

**Colors:**
- Neon Blue: `#00d4ff`
- Neon Purple: `#b74cff`
- Neon Pink: `#ff4db8`
- Background: `gray-950` to `gray-900`

**Effects:**
- Glassmorphism: `backdrop-blur` + `bg-white/10`
- Gradients: `from-neon-blue to-neon-purple`
- Shadows: `shadow-neon-blue/50`
- Hover: `scale-105`, `y: -8px`

**Animations:**
- Float: Vertical bounce (6s)
- Gradient: Background position shift (8s)
- Pulse-slow: Opacity pulse (4s)

## 📦 Dependencies

- **next**: 14.1.0
- **react**: 18.2.0
- **framer-motion**: 11.0.3
- **tailwindcss**: 3.4.1
- **typescript**: 5.3.3

## 🚀 Commands

```bash
npm install          # Install dependencies
npm run dev          # Start development server
npm run build        # Build for production
npm start            # Start production server
npm run lint         # Run ESLint
```

---

**All files are ready to run!** Just install dependencies and start the dev server. 🎉
