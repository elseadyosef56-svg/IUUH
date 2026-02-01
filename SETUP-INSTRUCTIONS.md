# 🚀 How to Run Yosef.store

## ⚠️ PowerShell Execution Policy Issue

Your system has a PowerShell execution policy that prevents running npm commands directly.

## 🔧 Solution 1: Enable PowerShell Scripts (Recommended)

Run PowerShell as **Administrator** and execute:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then navigate to the project folder and run:

```powershell
cd "c:\Users\yosed\OneDrive\Desktop\index.html\yosef-store"
npm install
npm run dev
```

## 🔧 Solution 2: Use Command Prompt (CMD)

Instead of PowerShell, use **Command Prompt**:

1. Open **Command Prompt** (cmd.exe)
2. Navigate to the project:
   ```
   cd "c:\Users\yosed\OneDrive\Desktop\index.html\yosef-store"
   ```
3. Install dependencies:
   ```
   npm install
   ```
4. Run development server:
   ```
   npm run dev
   ```

## 🔧 Solution 3: Use VS Code Terminal

1. Open the project in **Visual Studio Code**
2. Open the integrated terminal (Ctrl + `)
3. Change terminal to Command Prompt or enable PowerShell
4. Run:
   ```
   npm install
   npm run dev
   ```

## ✅ After Installation

Once `npm install` completes successfully, run:

```bash
npm run dev
```

Then open your browser to: **http://localhost:3000**

## 📝 Project Features Checklist

✅ Bilingual (Arabic RTL / English LTR)
✅ Instant language toggle
✅ 7 Premium services
✅ WhatsApp integration
✅ 2 Featured courses
✅ Contact form
✅ Glassmorphism design
✅ Animated background
✅ Fully responsive
✅ TypeScript (no errors)
✅ Production-ready

## 🎨 What You'll See

- **Navbar**: Logo, navigation, language toggle (AR/EN), and "Order Now" button
- **Hero Section**: Title, subtitle, "Browse Services" and "WhatsApp" buttons
- **Services**: 7 service cards with order modals
- **Courses**: 2 course cards with registration modals
- **Contact**: Phone, location, and contact form
- **Footer**: Brand, social links, copyright

## 🔥 Next Steps

After running the dev server:

1. **Test Language Toggle**: Click AR/EN button - instant switch without reload
2. **Test Service Order**: Click "Order Now" on any service → Fill form → WhatsApp
3. **Test Course Registration**: Click "Register Now" → Select device → WhatsApp
4. **Test Contact Form**: Fill name, phone, subject → WhatsApp
5. **Test Responsiveness**: Resize browser or check on mobile

## 📱 WhatsApp Number

All orders/registrations go to: **+218915166502** (Display: 0915166502)

## 🌍 Location

Tripoli, Libya

---

**Need help?** Check the README.md file for more details!
