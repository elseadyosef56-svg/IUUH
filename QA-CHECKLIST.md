# ✅ Yosef.store - Quality Assurance Checklist

## 🔧 Installation & Setup

- [ ] PowerShell execution policy resolved
- [ ] `npm install` completed successfully
- [ ] `npm run dev` running without errors
- [ ] Browser opens to `http://localhost:3000`
- [ ] No TypeScript compilation errors
- [ ] No console errors in browser

## 🎨 Visual Design

- [ ] Animated background visible (moving grid, particles)
- [ ] Glassmorphism effects working (blurred backgrounds)
- [ ] Gradient colors displaying correctly (blue/purple/pink)
- [ ] Custom scrollbar visible (gradient blue/purple)
- [ ] Smooth animations on all elements
- [ ] Neon glow effects on hover
- [ ] All text readable and properly styled

## 📱 Responsiveness

### Desktop (> 1024px)
- [ ] Navbar horizontal with all links visible
- [ ] Hero section 2-column grid
- [ ] Services in 3-column grid
- [ ] Courses in 2-column grid
- [ ] Contact in 2-column grid
- [ ] All spacing looks good

### Tablet (640px - 1024px)
- [ ] Services in 2-column grid
- [ ] Courses in 1-column grid
- [ ] Hero adjusts appropriately
- [ ] Contact stacks vertically
- [ ] Navbar still horizontal

### Mobile (< 640px)
- [ ] Hamburger menu icon appears
- [ ] Mobile menu opens/closes correctly
- [ ] All sections stack vertically
- [ ] Services in 1-column grid
- [ ] Text sizes readable
- [ ] Buttons full-width where appropriate
- [ ] Touch targets adequate (44px minimum)

## 🌐 Bilingual Functionality

### Language Toggle
- [ ] AR/EN button visible in navbar
- [ ] Clicking toggles language instantly
- [ ] NO page reload on language change
- [ ] All text updates immediately
- [ ] Direction changes (RTL ↔ LTR)
- [ ] Layout adjusts for direction

### Arabic (RTL)
- [ ] Text aligns right
- [ ] Navbar items in reverse order
- [ ] Cards read right-to-left
- [ ] Icons positioned correctly
- [ ] All Arabic text displays correctly
- [ ] No text cutoff or overflow

### English (LTR)
- [ ] Text aligns left
- [ ] Navbar items in normal order
- [ ] Cards read left-to-right
- [ ] Icons positioned correctly
- [ ] All English text displays correctly

## 🔗 Navigation

- [ ] Logo scrolls to top (Home)
- [ ] "Services" link scrolls to services section
- [ ] "Courses" link scrolls to courses section
- [ ] "Contact" link scrolls to contact section
- [ ] Smooth scroll behavior working
- [ ] Mobile menu closes after clicking link
- [ ] "Order Now" CTA scrolls to services

## 🏪 Services Section

### Service Cards (All 7)
- [ ] 1. Web Design & Development
- [ ] 2. Professional QR Code Creation
- [ ] 3. Business Card Design
- [ ] 4. CV / Resume Design
- [ ] 5. UI/UX Mobile App Interfaces
- [ ] 6. E-Book Creation
- [ ] 7. Professional Logo Design

### Card Features
- [ ] Badge displays (Best Seller/Premium/New)
- [ ] Badge color matches type
- [ ] 5-star rating visible
- [ ] Image placeholder with description
- [ ] "Order Now" button works
- [ ] "Details" button present
- [ ] Hover effect (lift + glow)
- [ ] Card border glows on hover

## 📝 Order Modal

- [ ] Opens when clicking "Order Now"
- [ ] Backdrop blur effect visible
- [ ] Modal animates in smoothly
- [ ] Service name pre-filled and readonly
- [ ] Name field accepts input
- [ ] Phone field accepts input
- [ ] Details textarea accepts input
- [ ] Validation works (empty name/phone)
- [ ] Error messages display
- [ ] Error messages in correct language
- [ ] WhatsApp button has icon
- [ ] Clicking sends to WhatsApp
- [ ] Message properly formatted
- [ ] Includes: Name, Phone, Service, Details, Location, Language
- [ ] WhatsApp opens in new tab
- [ ] Modal closes after submit
- [ ] "Close" button works
- [ ] Clicking backdrop closes modal
- [ ] Form resets after closing

## 📚 Courses Section

### Course Cards (Both)
- [ ] 1. How to Use AI in Daily Life
- [ ] 2. Website Creation from Scratch
- [ ] Course icon displays
- [ ] Title displays correctly
- [ ] Description displays
- [ ] Duration shows (4 Weeks / 8 Weeks)
- [ ] Level shows (Beginner / Intermediate)
- [ ] "Register Now" button works
- [ ] Hover glow effect works

## 🎓 Course Modal

- [ ] Opens when clicking "Register Now"
- [ ] Course name pre-filled and readonly
- [ ] Name field accepts input
- [ ] Phone field accepts input
- [ ] Device toggle works (Phone/Computer)
- [ ] Selected device highlights
- [ ] Validation works
- [ ] Error messages display
- [ ] WhatsApp button works
- [ ] Message includes device choice
- [ ] Modal closes after submit
- [ ] Form resets properly

## 📞 Contact Section

### Info Cards
- [ ] Phone card displays: 0915166502
- [ ] Phone is clickable (tel: link)
- [ ] Location card displays: Tripoli, Libya
- [ ] Icons visible and styled
- [ ] Cards have gradient backgrounds
- [ ] Hover effects work

### Contact Form
- [ ] Name field works
- [ ] Phone field works
- [ ] Subject field works
- [ ] Validation works
- [ ] Error messages display
- [ ] WhatsApp button works
- [ ] Message includes all fields
- [ ] Form clears after submit

### Quote Block
- [ ] Quote icon visible
- [ ] Text displays correctly
- [ ] Changes with language

## 🦶 Footer

- [ ] Brand name displays: Yosef.store
- [ ] Brand has gradient effect
- [ ] 4 social icons visible
- [ ] Social icons clickable
- [ ] Hover effects on icons
- [ ] Copyright year is current (2026)
- [ ] "All rights reserved" text
- [ ] "Made with ❤️ in Libya" displays
- [ ] Heart animates (pulse)
- [ ] Background glow effects visible

## 💬 WhatsApp Integration

### Phone Number
- [ ] Correct number: +218915166502
- [ ] Display number: 0915166502
- [ ] All links use international format

### Service Order Message
- [ ] Includes emoji headers
- [ ] Name field populated
- [ ] Phone field populated
- [ ] Service name correct
- [ ] Details included (or "N/A")
- [ ] Location: Tripoli, Libya
- [ ] Language displays correctly (Arabic/English)
- [ ] Message properly encoded

### Course Registration Message
- [ ] Course name correct
- [ ] Device choice included
- [ ] All other fields present
- [ ] Formatted correctly

### Contact Message
- [ ] Subject included
- [ ] All fields present
- [ ] Formatted correctly

## 🎯 Hero Section

- [ ] Badge displays "Yosef.store"
- [ ] Main title displays correctly
- [ ] Subtitle displays correctly
- [ ] "Browse Services" button works
- [ ] "WhatsApp" button works
- [ ] WhatsApp icon visible
- [ ] Hero image placeholder visible
- [ ] Floating orbs animate
- [ ] Text animates in on load
- [ ] Responsive on mobile

## 🎨 Animations & Effects

- [ ] Float animation on particles
- [ ] Gradient animation on background
- [ ] Pulse on glowing orbs
- [ ] Navbar background change on scroll
- [ ] Card hover lift effect
- [ ] Button hover scale effect
- [ ] Modal fade in/out
- [ ] Smooth color transitions
- [ ] Text gradient animates
- [ ] Footer heart pulse

## 🚀 Performance

- [ ] Page loads in < 3 seconds
- [ ] Smooth scrolling (60 FPS)
- [ ] No layout shift on load
- [ ] Images lazy load (if added)
- [ ] No memory leaks (check DevTools)
- [ ] Animations smooth on mobile
- [ ] No jank or stuttering

## 🔍 SEO & Accessibility

- [ ] Page title correct
- [ ] Meta description present
- [ ] Keywords meta tag present
- [ ] Language tag updates (lang="ar" / lang="en")
- [ ] Direction tag updates (dir="rtl" / dir="ltr")
- [ ] All images have alt text (if using real images)
- [ ] Buttons have proper labels
- [ ] Links have aria-labels where needed
- [ ] Form inputs have labels
- [ ] Keyboard navigation works
- [ ] Focus states visible

## 🛠️ Code Quality

- [ ] No TypeScript errors
- [ ] No ESLint errors
- [ ] No console errors
- [ ] No console warnings
- [ ] Clean code structure
- [ ] Components properly organized
- [ ] Imports work correctly
- [ ] No unused imports
- [ ] Proper TypeScript types

## 🌐 Browser Compatibility

- [ ] Chrome/Edge (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Mobile Safari (iOS)
- [ ] Mobile Chrome (Android)

## 📋 Final Checks

- [ ] All requirements from brief met
- [ ] Bilingual without reload ✅
- [ ] 7 services ✅
- [ ] 2 courses ✅
- [ ] WhatsApp integration ✅
- [ ] Glassmorphism ✅
- [ ] Animated background ✅
- [ ] Responsive ✅
- [ ] TypeScript strict ✅
- [ ] No errors ✅
- [ ] Production-ready ✅

---

## 🎉 Success Criteria

✅ **All checkboxes above should be checked**
✅ **No TypeScript or runtime errors**
✅ **Smooth UX on mobile and desktop**
✅ **Language toggle works instantly**
✅ **All WhatsApp links work correctly**
✅ **Design is visually stunning**
✅ **Code is clean and maintainable**

---

**If all checks pass, congratulations! Your Yosef.store is production-ready! 🚀**
