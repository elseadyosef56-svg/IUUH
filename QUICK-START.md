# 🚀 Quick Start Guide

## ⚡ TL;DR - Just Run This!

**Open Command Prompt (CMD) and paste:**

```cmd
cd "c:\Users\yosed\OneDrive\Desktop\index.html\yosef-store"
npm install
npm run dev
```

Then open your browser to: **http://localhost:3000**

---

## 📋 Step-by-Step

### Step 1: Open Command Prompt

Press `Win + R`, type `cmd`, press Enter.

### Step 2: Navigate to Project

Copy and paste this:
```cmd
cd "c:\Users\yosed\OneDrive\Desktop\index.html\yosef-store"
```
Press Enter.

### Step 3: Install Dependencies

Copy and paste this:
```cmd
npm install
```
Press Enter. This will take 1-2 minutes.

### Step 4: Start Development Server

Copy and paste this:
```cmd
npm run dev
```
Press Enter.

### Step 5: Open Browser

You'll see something like:
```
  ▲ Next.js 14.1.0
  - Local:        http://localhost:3000
  - Ready in 2.5s
```

Open: **http://localhost:3000**

---

## ✅ What You Should See

1. **Animated Background** — Moving grid with particles
2. **Navbar** — "Yosef.store" logo, AR/EN button
3. **Hero Section** — Big title in Arabic + 2 buttons
4. **Services** — 7 cards in a grid
5. **Courses** — 2 purple cards
6. **Contact** — Form + info cards
7. **Footer** — Brand + social icons

---

## 🎮 Things to Try

### 1. Language Toggle
- Click **"AR"** or **"EN"** button in top-right
- Watch page instantly switch languages
- No reload! Text changes immediately

### 2. Order a Service
- Scroll to Services section
- Click **"اطلب الآن"** (Order Now) on any service
- Fill the form
- Click **"إرسال عبر واتساب"**
- WhatsApp opens with your order

### 3. Register for a Course
- Scroll to Courses section
- Click **"سجل الآن"** (Register Now)
- Choose device: Phone or Computer
- Click send
- WhatsApp opens with registration

### 4. Contact Form
- Scroll to Contact section
- Fill: Name, Phone, Subject
- Click send
- WhatsApp opens

### 5. Mobile View
- Resize browser to narrow width
- See hamburger menu appear
- Click to open mobile menu
- Everything stacks vertically

---

## 🐛 Troubleshooting

### "npm is not recognized"
**Solution:** Node.js not installed. Download from [nodejs.org](https://nodejs.org)

### "running scripts is disabled"
**Solution:** You're using PowerShell. Use CMD instead (see above).

### Port 3000 already in use
**Solution:** 
```cmd
npm run dev -- -p 3001
```
Opens on port 3001 instead.

### Changes not showing
**Solution:** 
- Stop server: `Ctrl + C`
- Restart: `npm run dev`
- Hard refresh browser: `Ctrl + Shift + R`

---

## 🎨 Color Reference

If you want to customize:

```javascript
// tailwind.config.js

colors: {
  neon: {
    blue: '#00d4ff',    // Change this
    purple: '#b74cff',  // Change this
    pink: '#ff4db8',    // Change this
  }
}
```

---

## 📱 WhatsApp Number

Currently set to: **+218915166502** (Display: 0915166502)

To change, edit: `lib/whatsapp.ts`

```typescript
export const WHATSAPP_NUMBER = '+218915166502'; // Change here
export const WHATSAPP_DISPLAY_NUMBER = '0915166502'; // And here
```

---

## 🌍 Location

Currently: **Tripoli, Libya**

To change, edit: `lib/whatsapp.ts`

```typescript
export const LOCATION = 'Tripoli, Libya'; // Change here
```

---

## ✏️ Editing Text

All text is in: `lib/translations.ts`

```typescript
export const translations = {
  en: {
    hero: {
      title: "Professional Digital Services Store", // Change this
      subtitle: "Web, QR, Branding, UI/UX, E-Books", // Change this
    }
  },
  ar: {
    hero: {
      title: "متجر خدمات رقمية احترافية", // Change this
      subtitle: "مواقع، رموز QR، هوية تجارية...", // Change this
    }
  }
}
```

---

## 🚀 Deploy to Vercel

When ready for production:

1. Create Vercel account: [vercel.com](https://vercel.com)
2. Install Vercel CLI:
   ```cmd
   npm i -g vercel
   ```
3. Deploy:
   ```cmd
   vercel
   ```
4. Follow prompts
5. Done! Live in ~30 seconds

---

## 📚 Learn More

- **Full Docs:** See `README.md`
- **Project Structure:** See `PROJECT-STRUCTURE.md`
- **Setup Help:** See `SETUP-INSTRUCTIONS.md`
- **Testing:** See `QA-CHECKLIST.md`
- **Summary:** See `DELIVERY-SUMMARY.md`

---

## 🆘 Still Stuck?

1. Make sure Node.js is installed
2. Use Command Prompt (cmd.exe), not PowerShell
3. Check you're in the right folder
4. Try restarting your computer
5. Check if port 3000 is available

---

## 🎉 That's It!

**Your luxury digital services store is ready!**

**Three commands, that's all:**
```cmd
cd "c:\Users\yosed\OneDrive\Desktop\index.html\yosef-store"
npm install
npm run dev
```

**Happy selling! 🚀**
