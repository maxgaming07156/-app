# Francis Joe — Portfolio

An award-level, GSAP/Framer Motion powered Next.js portfolio for graphic designer & video editor Francis Joe.

---

## ✨ Features

- **Custom fluid cursor** with blob/ring animation and label states ("VIEW", "OPEN")
- **Lenis smooth scrolling** for buttery scroll experience
- **Framer Motion** throughout — staggered reveals, parallax, page transitions
- **Dark / Light mode** with localStorage persistence
- **Magnetic buttons** with spring physics
- **Marquee banner**, animated text reveals, scroll-triggered animations
- Fully responsive across desktop, tablet & mobile
- **6 project case study pages** with dynamic routing
- **5-star testimonials** carousel
- Contact form UI + direct contact details
- Custom 404 page
- Animated footer with giant watermark

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation

```bash
# 1. Clone or unzip the project
cd qasim-nadeem-portfolio

# 2. Install dependencies
npm install

# 3. Start development server
npm run dev

# 4. Open in browser
# http://localhost:3000
```

### Build for production

```bash
npm run build
npm start
```

---

## 📁 Project Structure

```
├── app/
│   ├── layout.tsx          # Root layout with providers
│   ├── page.tsx            # Home page
│   ├── globals.css         # Global styles, CSS variables
│   ├── not-found.tsx       # 404 page
│   └── work/
│       └── [slug]/
│           ├── page.tsx    # Dynamic project page (SSG)
│           └── ProjectDetailClient.tsx
│
├── components/
│   ├── layout/
│   │   ├── Navbar.tsx
│   │   ├── Footer.tsx
│   │   └── Providers.tsx   # Theme + Lenis + Cursor context
│   ├── sections/
│   │   ├── HeroSection.tsx
│   │   ├── MarqueeBanner.tsx
│   │   ├── AboutSection.tsx
│   │   ├── WorkSection.tsx
│   │   ├── SkillsSection.tsx
│   │   ├── TestimonialsSection.tsx
│   │   └── ContactSection.tsx
│   └── ui/
│       ├── CustomCursor.tsx
│       ├── MagneticButton.tsx
│       └── Reveal.tsx
│
├── lib/
│   └── projects.ts         # All project data
│
├── tailwind.config.ts
├── next.config.mjs
└── tsconfig.json
```

---

## 🎨 Customization

### Update personal info
Edit `lib/projects.ts` to add/edit projects.

### Change accent color
In `app/globals.css`, update:
```css
--accent: #FF4D00;
```

### Add real images
Replace Unsplash URLs in `lib/projects.ts` with your own hosted images.

### Add real fonts
Replace the Google Fonts import in `globals.css` with Clash Display + Satoshi from Fontshare:
```css
@import url("https://api.fontshare.com/v2/css?f[]=clash-display@700,600&f[]=satoshi@400,500,700&display=swap");
```
Then update `--font-clash` and `--font-satoshi` in `:root`.

---

## 🌐 Deployment

Deploy instantly on Vercel:

```bash
npx vercel
```

Or push to GitHub and connect to Vercel dashboard.

---

## 📞 Contact

- **Email:** knootix@gmail.com
- **Instagram:** @madebyqasim
- **Phone:** +92 341 44680668

---

## 📬 Activating the Contact Form (REQUIRED)

The form uses **Formspree** — free, no backend needed. Takes 5 minutes:

1. Go to [formspree.io](https://formspree.io) and sign up (free)
2. Click **"New Form"**
3. Set the email to wherever you want messages delivered
4. Copy the **Form ID** (the last part of the URL, e.g. `xyzabcde`)
5. Open `components/sections/ContactSection.tsx`
6. Replace `YOUR_FORM_ID` on line 10:
   ```
   const FORMSPREE_ENDPOINT = "https://formspree.io/f/xyzabcde";
   ```
7. Save and deploy — the form is now live ✅

---

## 📞 Francis Joe — Contact
- **Instagram:** @blindjoee — https://www.instagram.com/blindjoee/
- **Discord:** blindjoee
- **Company:** Blyndex
- **Also at:** Paladin Security, Isle of Man
