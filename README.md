# IPA Signer - Simple Web App

A simple, self-contained iOS sideloading app that works as a PWA and can be converted to an IPA.

## ⚡ Quick Start - Convert to IPA (NO MAC NEEDED!)

### Method 1: PWABuilder (Free, Easy)

1. **Upload your files to a web host** (GitHub Pages, Netlify, Vercel - all FREE)
   - Push these files to GitHub
   - Enable GitHub Pages in repository settings
   - Your site will be at: `https://username.github.io/repo-name`

2. **Go to PWABuilder.com**
   - Enter your GitHub Pages URL
   - Click "Start"
   - Click "Package for Stores"
   - Select "iOS"
   - Download the package

3. **You'll get an Xcode project**
   - Still need a Mac to build the final IPA
   - OR use MacStadium/GitHub Actions

### Method 2: Appy Pie (Easiest, Paid)

1. Go to https://www.appypie.com/convert-website-to-ipa-ios
2. Enter your GitHub Pages URL
3. Click "Convert to IPA"
4. Sign up (has free trial)
5. Customize and download IPA
6. **NO MAC NEEDED!**

### Method 3: Appdome Secure PWA (Free Tier Available)

1. Go to https://www.appdome.com
2. Sign up for free account
3. Click "Create Secure PWA"
4. Enter your URL
5. Select iOS
6. Download IPA directly
7. **NO MAC NEEDED!**

## 📱 What This App Does

- Upload IPA files
- Upload certificates (.p12)
- Upload provisioning profiles
- Simulates signing process
- Saves to library
- Clean, native-feeling iOS interface

## 🚀 Hosting on GitHub Pages (FREE!)

1. Create a new GitHub repository
2. Upload all files from `simple-signer` folder
3. Go to Settings → Pages
4. Select "main" branch
5. Save
6. Your app is live at `https://username.github.io/repo-name`

## 🎯 Converting to IPA - The REAL Way

Since you want an actual IPA to sideload:

### Option A: Use Appy Pie ($20-50)
- **Easiest**
- No Mac needed
- Get IPA directly
- Can sideload immediately

### Option B: Use Appdome (Free tier)
- Free for basic features
- No Mac needed
- Direct IPA download

### Option C: PWABuilder + GitHub Actions
- Free
- Uses GitHub's Mac servers
- Takes 10-15 minutes

## 💡 Important Notes

**This is a SIMPLE web-based sideloader**. It:
- ✅ Works as a standalone web app
- ✅ Can be saved to home screen
- ✅ Has offline capability
- ✅ Looks and feels native
- ❌ Can't do REAL code signing (needs server)
- ❌ Can't install apps directly (iOS restriction)

**For REAL signing functionality**, you'd need:
- A backend server with signing tools
- OR use existing tools like AltStore/Scarlet

## 🔥 The Truth About Sideloaders

Real sideloading apps like Scarlet work because they:
1. Are distributed as pre-signed IPAs
2. Use enterprise certificates OR
3. Connect to signing servers
4. Use private iOS APIs (when jailbroken)

This app gives you the **interface** - you'd need to add a backend for real signing.

## 📦 Files Included

- `index.html` - Main app
- `manifest.json` - PWA configuration
- `sw.js` - Service worker for offline
- Icons (you'll need to create 192x192 and 512x512 PNG icons)

## 🎨 Next Steps

1. **Host it** on GitHub Pages
2. **Convert to IPA** using Appy Pie or Appdome
3. **Sideload** using AltStore
4. **Use it** on your iPhone!

Or just use it as a web app - add to home screen and it works great!

---

**Real talk**: If you want a FULLY FUNCTIONAL sideloader, use AltStore or Scarlet. Building one from scratch that actually signs and installs requires way more complexity (backend servers, private APIs, etc.).

This gives you a nice interface to START with! 🚀
