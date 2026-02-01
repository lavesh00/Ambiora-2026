# ChainGPT Complete Element Extraction for Ambiora Clone

> **Reverse Engineering Documentation** - Created for building Ambiora 2026
> Source: https://www.chaingpt.org/
> Award: AWWWARDS Site of the Day (Sept 13, 2023) + Developer Award (Score: 7.3/10)

---

## Table of Contents
1. [Tech Stack](#1-tech-stack)
2. [Color System](#2-color-system)
3. [Typography](#3-typography)
4. [Navigation System](#4-navigation-system)
5. [Page Sections](#5-page-sections-in-order)
6. [Animation System](#6-animation-system)
7. [Design System](#7-design-system)
8. [Interactive Components](#8-interactive-components)
9. [Background & Visual Effects](#9-background--visual-effects)
10. [External Resources](#10-external-resources--cdns)
11. [Responsive Breakpoints](#11-responsive-breakpoints)
12. [Implementation Checklist](#12-implementation-checklist)

---

## 1. Tech Stack

### Platform & Framework
| Component | Technology |
|-----------|------------|
| **Platform** | Webflow (No-code/Low-code) |
| **Hosting** | Webflow Hosting (CDN-backed) |
| **Design Agency** | Sigma Software Design |
| **3D Engine** | Three.js / WebGL |
| **Editor** | Unicorn Studio (Low-code Three.js editor) |

### Animation Libraries
```
- Webflow Native Interactions
- GSAP (GreenSock Animation Platform) - for advanced scroll effects
- Three.js - for 3D WebGL elements
- Lottie - for micro-animations
```

### Key Technologies Identified (AWWWARDS)
- Technology
- Web & Interactive
- Animation
- Parallax
- Unusual Navigation
- 3D
- Interaction Design
- UI Design

---

## 2. Color System

### Primary Palette (AWWWARDS Verified)
```css
:root {
  /* Core Colors - From AWWWARDS */
  --bg-primary: #09090E;        /* Deep dark background */
  --text-primary: #EFEFE5;      /* Off-white/cream text */
  
  /* Brand Colors - From ChainGPT Brand Kit */
  --accent-pink: #E5417A;       /* RGB: 229, 65, 122 */
  --accent-cyan: #07D8F6;       /* RGB: 7, 216, 246 */
  --pure-black: #000000;        /* RGB: 0, 0, 0 */
  --pure-white: #FFFFFF;        /* RGB: 255, 255, 255 */
  --gray-muted: #BFBDBE;        /* RGB: 191, 189, 190 */
}
```

### Extended Color System
```css
:root {
  /* Background Variations */
  --bg-dark: #09090E;
  --bg-darker: #050508;
  --bg-card: rgba(255, 255, 255, 0.05);
  --bg-glass: rgba(255, 255, 255, 0.08);
  
  /* Text Colors */
  --text-white: #FFFFFF;
  --text-cream: #EFEFE5;
  --text-gray: #A0A0A0;
  --text-muted: #6B6B6B;
  
  /* Gradient Colors */
  --gradient-start: #E5417A;     /* Pink */
  --gradient-end: #07D8F6;       /* Cyan */
  
  /* Neon Glow Effects */
  --glow-pink: rgba(229, 65, 122, 0.6);
  --glow-cyan: rgba(7, 216, 246, 0.6);
  
  /* Border Colors */
  --border-subtle: rgba(255, 255, 255, 0.1);
  --border-glass: rgba(255, 255, 255, 0.2);
}
```

### Gradient Definitions
```css
/* Primary Brand Gradient */
.gradient-primary {
  background: linear-gradient(135deg, #E5417A 0%, #07D8F6 100%);
}

/* Text Gradient */
.gradient-text {
  background: linear-gradient(90deg, #E5417A, #07D8F6);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

/* Dark Gradient Overlay */
.gradient-overlay {
  background: linear-gradient(180deg, 
    rgba(9, 9, 14, 0) 0%, 
    rgba(9, 9, 14, 0.8) 50%, 
    #09090E 100%
  );
}

/* Radial Glow Effect */
.gradient-glow {
  background: radial-gradient(
    ellipse at center,
    rgba(229, 65, 122, 0.15) 0%,
    rgba(7, 216, 246, 0.1) 40%,
    transparent 70%
  );
}
```

---

## 3. Typography

### Font Families
```css
:root {
  /* Primary Font - Modern Sans-Serif */
  --font-primary: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  
  /* Display/Heading Font */
  --font-display: 'Inter', sans-serif;
  
  /* Monospace (for code/technical) */
  --font-mono: 'JetBrains Mono', 'Fira Code', monospace;
}
```

### Google Fonts Import
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
```

### Font Scale
```css
:root {
  /* Heading Sizes */
  --h1-size: clamp(3rem, 8vw, 6rem);      /* 48px - 96px */
  --h2-size: clamp(2rem, 5vw, 3.5rem);    /* 32px - 56px */
  --h3-size: clamp(1.5rem, 3vw, 2rem);    /* 24px - 32px */
  --h4-size: clamp(1.25rem, 2vw, 1.5rem); /* 20px - 24px */
  --h5-size: 1.125rem;                     /* 18px */
  --h6-size: 1rem;                         /* 16px */
  
  /* Body Sizes */
  --text-xl: 1.25rem;    /* 20px */
  --text-lg: 1.125rem;   /* 18px */
  --text-base: 1rem;     /* 16px */
  --text-sm: 0.875rem;   /* 14px */
  --text-xs: 0.75rem;    /* 12px */
  
  /* Font Weights */
  --weight-light: 300;
  --weight-regular: 400;
  --weight-medium: 500;
  --weight-semibold: 600;
  --weight-bold: 700;
  --weight-extrabold: 800;
  
  /* Line Heights */
  --leading-tight: 1.1;
  --leading-snug: 1.25;
  --leading-normal: 1.5;
  --leading-relaxed: 1.75;
  
  /* Letter Spacing */
  --tracking-tight: -0.02em;
  --tracking-normal: 0;
  --tracking-wide: 0.05em;
  --tracking-wider: 0.1em;
}

/* Typography Classes */
h1, .h1 {
  font-size: var(--h1-size);
  font-weight: var(--weight-bold);
  line-height: var(--leading-tight);
  letter-spacing: var(--tracking-tight);
}

h2, .h2 {
  font-size: var(--h2-size);
  font-weight: var(--weight-bold);
  line-height: var(--leading-snug);
}

h3, .h3 {
  font-size: var(--h3-size);
  font-weight: var(--weight-semibold);
  line-height: var(--leading-snug);
}

.body-text {
  font-size: var(--text-base);
  font-weight: var(--weight-regular);
  line-height: var(--leading-normal);
  color: var(--text-gray);
}

.label {
  font-size: var(--text-xs);
  font-weight: var(--weight-semibold);
  letter-spacing: var(--tracking-wider);
  text-transform: uppercase;
}
```

---

## 4. Navigation System

### Header Structure (HTML)
```html
<header class="header" data-sticky>
  <div class="header-container">
    <!-- Logo -->
    <a href="/" class="logo-link">
      <img src="logo.svg" alt="Logo" class="logo" />
    </a>
    
    <!-- Main Navigation -->
    <nav class="main-nav">
      <div class="nav-item dropdown">
        <span class="nav-link">Products</span>
        <div class="dropdown-menu">
          <!-- Dropdown items -->
        </div>
      </div>
      <a href="/pricing" class="nav-link">Pricing</a>
      <a href="/blog" class="nav-link">Blog</a>
      <a href="/contact" class="nav-link">Contact</a>
    </nav>
    
    <!-- CTA Button -->
    <a href="/app" class="btn btn-primary">Enter App</a>
    
    <!-- Mobile Menu Toggle -->
    <button class="mobile-menu-toggle" aria-label="Menu">
      <span class="hamburger-line"></span>
      <span class="hamburger-line"></span>
      <span class="hamburger-line"></span>
    </button>
  </div>
</header>
```

### Header CSS
```css
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  padding: 1rem 2rem;
  background: transparent;
  transition: all 0.3s ease;
}

.header.scrolled {
  background: rgba(9, 9, 14, 0.85);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.header-container {
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  height: 40px;
  width: auto;
}

.main-nav {
  display: flex;
  align-items: center;
  gap: 2rem;
}

.nav-link {
  color: var(--text-cream);
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  text-decoration: none;
  transition: color 0.2s ease;
  position: relative;
}

.nav-link:hover {
  color: var(--accent-cyan);
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 0;
  height: 2px;
  background: linear-gradient(90deg, var(--accent-pink), var(--accent-cyan));
  transition: width 0.3s ease;
}

.nav-link:hover::after {
  width: 100%;
}
```

### Vertical Dot Navigation (Side Menu)
```html
<nav class="side-nav" aria-label="Section Navigation">
  <ul class="side-nav-list">
    <li class="side-nav-item">
      <a href="#hero" class="side-dot active" data-section="hero">
        <span class="dot"></span>
        <span class="dot-label">Home</span>
      </a>
    </li>
    <li class="side-nav-item">
      <a href="#solutions" class="side-dot" data-section="solutions">
        <span class="dot"></span>
        <span class="dot-label">Solutions</span>
      </a>
    </li>
    <!-- More items... -->
  </ul>
</nav>
```

### Side Navigation CSS
```css
.side-nav {
  position: fixed;
  right: 2rem;
  top: 50%;
  transform: translateY(-50%);
  z-index: 100;
}

.side-nav-list {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  list-style: none;
  padding: 0;
  margin: 0;
}

.side-dot {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  text-decoration: none;
}

.dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.3);
  border: 2px solid transparent;
  transition: all 0.3s ease;
}

.side-dot.active .dot,
.side-dot:hover .dot {
  background: var(--accent-cyan);
  border-color: var(--accent-cyan);
  box-shadow: 0 0 15px var(--glow-cyan);
}

.dot-label {
  font-size: var(--text-xs);
  color: var(--text-muted);
  opacity: 0;
  transform: translateX(-10px);
  transition: all 0.3s ease;
  white-space: nowrap;
}

.side-dot:hover .dot-label {
  opacity: 1;
  transform: translateX(0);
}

/* Hide on mobile */
@media (max-width: 768px) {
  .side-nav {
    display: none;
  }
}
```

---

## 5. Page Sections (In Order)

### Section Map
1. **Preloader** - Loading animation
2. **Hero Section** - Main headline, 3D robot, CTA
3. **Awards/Partners Bar** - Scrolling logos
4. **Stats Section** - MAUs, metrics
5. **Solutions Grid** - Product cards
6. **Case Studies Slider** - Success stories
7. **Pricing Section** - Pricing tables
8. **Token Section** - $CGPT information
9. **Blog/News Grid** - Latest articles
10. **Team Section** - Team slider
11. **Partners Grid** - 184+ partners
12. **Roadmap** - Timeline
13. **FAQ Accordion** - Questions
14. **Social Proof** - Tweets/testimonials
15. **CTA Section** - Community stats
16. **Footer** - Links, newsletter

### Hero Section Structure
```html
<section class="hero" id="hero">
  <div class="hero-bg">
    <!-- 3D Background/Particles -->
    <canvas id="hero-canvas"></canvas>
    <div class="gradient-orb gradient-orb-1"></div>
    <div class="gradient-orb gradient-orb-2"></div>
  </div>
  
  <div class="hero-content">
    <span class="hero-label">Web3 AI Infrastructure</span>
    <h1 class="hero-title">
      Your Gateway To
      <span class="gradient-text">Web3 AI</span>
    </h1>
    <p class="hero-description">
      ChainGPT offers the fastest growing AI technology 
      for all Crypto and Blockchain related topics.
    </p>
    <div class="hero-cta">
      <a href="/app" class="btn btn-primary">Enter AI Hub</a>
      <a href="/docs" class="btn btn-secondary">Documentation</a>
    </div>
  </div>
  
  <div class="hero-3d">
    <!-- WebGL Robot Container -->
    <div id="robot-container"></div>
  </div>
  
  <div class="hero-scroll-indicator">
    <span>Scroll</span>
    <div class="scroll-line"></div>
  </div>
</section>
```

### Hero Section CSS
```css
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  background: var(--bg-dark);
}

.hero-bg {
  position: absolute;
  inset: 0;
  z-index: 0;
}

.gradient-orb {
  position: absolute;
  width: 600px;
  height: 600px;
  border-radius: 50%;
  filter: blur(120px);
  opacity: 0.4;
}

.gradient-orb-1 {
  top: -200px;
  right: -100px;
  background: var(--accent-pink);
}

.gradient-orb-2 {
  bottom: -200px;
  left: -100px;
  background: var(--accent-cyan);
}

.hero-content {
  position: relative;
  z-index: 10;
  text-align: center;
  max-width: 900px;
  padding: 2rem;
}

.hero-label {
  display: inline-block;
  padding: 0.5rem 1.5rem;
  background: var(--bg-glass);
  border: 1px solid var(--border-glass);
  border-radius: 100px;
  font-size: var(--text-sm);
  color: var(--accent-cyan);
  margin-bottom: 2rem;
  backdrop-filter: blur(10px);
}

.hero-title {
  font-size: var(--h1-size);
  font-weight: var(--weight-bold);
  color: var(--text-white);
  margin-bottom: 1.5rem;
  line-height: var(--leading-tight);
}

.hero-description {
  font-size: var(--text-xl);
  color: var(--text-gray);
  max-width: 600px;
  margin: 0 auto 2.5rem;
  line-height: var(--leading-relaxed);
}

.hero-cta {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}
```

---

## 6. Animation System

### Key Animation Elements (From AWWWARDS)
1. **Preloader** - Loading sequence animation
2. **Coin Animation** - 3D rotating coin/token
3. **WebGL Robot Interaction** - Mouse-following 3D robot
4. **Scroll Interaction** - Scroll-triggered animations
5. **Footer Interaction** - Interactive footer elements

### Webflow Interaction Triggers
```javascript
// Scroll-based triggers
const scrollTriggers = {
  'on-scroll-into-view': {
    // Element enters viewport
    offset: '20%',
    animation: 'fade-up'
  },
  'while-scrolling-in-view': {
    // Parallax-style continuous animation
    scrub: true
  },
  'on-page-scroll': {
    // Progress-based animation
    start: 'top',
    end: 'bottom'
  }
};
```

### CSS Animation Keyframes
```css
/* Fade Up Animation */
@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(40px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Fade In Animation */
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

/* Scale In Animation */
@keyframes scaleIn {
  from {
    opacity: 0;
    transform: scale(0.9);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

/* Slide In Left */
@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-60px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

/* Slide In Right */
@keyframes slideInRight {
  from {
    opacity: 0;
    transform: translateX(60px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

/* Float Animation */
@keyframes float {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-20px);
  }
}

/* Glow Pulse */
@keyframes glowPulse {
  0%, 100% {
    box-shadow: 0 0 20px var(--glow-cyan);
  }
  50% {
    box-shadow: 0 0 40px var(--glow-cyan), 0 0 60px var(--glow-pink);
  }
}

/* Gradient Shift */
@keyframes gradientShift {
  0% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
  100% {
    background-position: 0% 50%;
  }
}

/* Blinking Cursor */
@keyframes blink {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0; }
}

/* Rotate Animation */
@keyframes rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}
```

### Animation Utility Classes
```css
/* Base Animation Properties */
.animate {
  opacity: 0;
  animation-fill-mode: forwards;
  animation-timing-function: cubic-bezier(0.25, 0.46, 0.45, 0.94);
}

.animate.in-view {
  animation-name: fadeUp;
  animation-duration: 0.8s;
}

/* Animation Delays */
.delay-100 { animation-delay: 0.1s; }
.delay-200 { animation-delay: 0.2s; }
.delay-300 { animation-delay: 0.3s; }
.delay-400 { animation-delay: 0.4s; }
.delay-500 { animation-delay: 0.5s; }

/* Animation Durations */
.duration-300 { animation-duration: 0.3s; }
.duration-500 { animation-duration: 0.5s; }
.duration-700 { animation-duration: 0.7s; }
.duration-1000 { animation-duration: 1s; }

/* Easing Functions */
.ease-out { animation-timing-function: cubic-bezier(0, 0, 0.2, 1); }
.ease-in-out { animation-timing-function: cubic-bezier(0.4, 0, 0.2, 1); }
.ease-spring { animation-timing-function: cubic-bezier(0.34, 1.56, 0.64, 1); }
```

### GSAP ScrollTrigger Setup
```javascript
// GSAP + ScrollTrigger initialization
gsap.registerPlugin(ScrollTrigger);

// Fade up on scroll
gsap.utils.toArray('.animate-on-scroll').forEach(element => {
  gsap.from(element, {
    y: 60,
    opacity: 0,
    duration: 1,
    ease: 'power3.out',
    scrollTrigger: {
      trigger: element,
      start: 'top 85%',
      toggleActions: 'play none none none'
    }
  });
});

// Parallax effect
gsap.utils.toArray('.parallax').forEach(element => {
  gsap.to(element, {
    yPercent: -30,
    ease: 'none',
    scrollTrigger: {
      trigger: element,
      start: 'top bottom',
      end: 'bottom top',
      scrub: true
    }
  });
});

// Stagger children animation
gsap.from('.stagger-children > *', {
  y: 40,
  opacity: 0,
  duration: 0.6,
  stagger: 0.1,
  ease: 'power2.out',
  scrollTrigger: {
    trigger: '.stagger-children',
    start: 'top 80%'
  }
});
```

---

## 7. Design System

### Spacing Scale
```css
:root {
  --space-1: 0.25rem;   /* 4px */
  --space-2: 0.5rem;    /* 8px */
  --space-3: 0.75rem;   /* 12px */
  --space-4: 1rem;      /* 16px */
  --space-5: 1.5rem;    /* 24px */
  --space-6: 2rem;      /* 32px */
  --space-7: 2.5rem;    /* 40px */
  --space-8: 3rem;      /* 48px */
  --space-9: 4rem;      /* 64px */
  --space-10: 5rem;     /* 80px */
  --space-11: 6rem;     /* 96px */
  --space-12: 8rem;     /* 128px */
  
  /* Section Spacing */
  --section-padding: clamp(4rem, 10vw, 8rem);
  --container-padding: clamp(1rem, 4vw, 2rem);
  --container-max: 1400px;
}
```

### Border Radius
```css
:root {
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-2xl: 24px;
  --radius-3xl: 32px;
  --radius-full: 9999px;
}
```

### Shadows
```css
:root {
  --shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.3);
  --shadow-md: 0 4px 16px rgba(0, 0, 0, 0.4);
  --shadow-lg: 0 8px 32px rgba(0, 0, 0, 0.5);
  --shadow-xl: 0 16px 64px rgba(0, 0, 0, 0.6);
  
  /* Glow Shadows */
  --shadow-glow-pink: 0 0 30px rgba(229, 65, 122, 0.4);
  --shadow-glow-cyan: 0 0 30px rgba(7, 216, 246, 0.4);
  --shadow-glow-mixed: 0 0 40px rgba(229, 65, 122, 0.3), 0 0 60px rgba(7, 216, 246, 0.2);
}
```

### Z-Index Scale
```css
:root {
  --z-background: -1;
  --z-base: 0;
  --z-content: 10;
  --z-overlay: 50;
  --z-dropdown: 100;
  --z-sticky: 200;
  --z-fixed: 500;
  --z-modal-backdrop: 900;
  --z-modal: 1000;
  --z-tooltip: 1100;
}
```

---

## 8. Interactive Components

### Glassmorphism Card
```css
.glass-card {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: var(--radius-xl);
  padding: var(--space-6);
  transition: all 0.3s ease;
}

.glass-card:hover {
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(255, 255, 255, 0.2);
  transform: translateY(-4px);
  box-shadow: var(--shadow-glow-mixed);
}
```

### Button Variants
```css
/* Primary Button */
.btn-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.875rem 2rem;
  background: linear-gradient(135deg, var(--accent-pink), var(--accent-cyan));
  color: var(--text-white);
  font-weight: var(--weight-semibold);
  font-size: var(--text-sm);
  border: none;
  border-radius: var(--radius-full);
  cursor: pointer;
  transition: all 0.3s ease;
  text-decoration: none;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-glow-mixed);
}

/* Secondary Button */
.btn-secondary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.875rem 2rem;
  background: transparent;
  color: var(--text-white);
  font-weight: var(--weight-semibold);
  font-size: var(--text-sm);
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: var(--radius-full);
  cursor: pointer;
  transition: all 0.3s ease;
  text-decoration: none;
}

.btn-secondary:hover {
  background: rgba(255, 255, 255, 0.1);
  border-color: rgba(255, 255, 255, 0.5);
}

/* Ghost Button */
.btn-ghost {
  padding: 0.75rem 1.5rem;
  background: transparent;
  color: var(--accent-cyan);
  border: none;
  font-weight: var(--weight-medium);
  cursor: pointer;
  transition: color 0.2s ease;
}

.btn-ghost:hover {
  color: var(--text-white);
}
```

### Solution/Product Card
```css
.solution-card {
  position: relative;
  padding: var(--space-6);
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: var(--radius-xl);
  overflow: hidden;
  transition: all 0.4s ease;
}

.solution-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(90deg, var(--accent-pink), var(--accent-cyan));
  opacity: 0;
  transition: opacity 0.3s ease;
}

.solution-card:hover {
  background: rgba(255, 255, 255, 0.06);
  border-color: rgba(255, 255, 255, 0.15);
  transform: translateY(-8px);
}

.solution-card:hover::before {
  opacity: 1;
}

.solution-card-icon {
  width: 48px;
  height: 48px;
  margin-bottom: var(--space-4);
}

.solution-card-title {
  font-size: var(--h4-size);
  font-weight: var(--weight-semibold);
  color: var(--text-white);
  margin-bottom: var(--space-3);
}

.solution-card-description {
  font-size: var(--text-base);
  color: var(--text-gray);
  line-height: var(--leading-relaxed);
  margin-bottom: var(--space-4);
}

.solution-card-link {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  color: var(--accent-cyan);
  font-weight: var(--weight-medium);
  font-size: var(--text-sm);
  text-decoration: none;
  transition: gap 0.2s ease;
}

.solution-card-link:hover {
  gap: 0.75rem;
}
```

---

## 9. Background & Visual Effects

### Particle/Noise Background
```css
.noise-overlay {
  position: absolute;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
  opacity: 0.03;
  pointer-events: none;
}
```

### Gradient Orbs
```css
.bg-gradient-orbs {
  position: absolute;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
}

.orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(100px);
  animation: float 20s ease-in-out infinite;
}

.orb-1 {
  width: 500px;
  height: 500px;
  background: var(--accent-pink);
  opacity: 0.3;
  top: -200px;
  right: -100px;
  animation-delay: 0s;
}

.orb-2 {
  width: 400px;
  height: 400px;
  background: var(--accent-cyan);
  opacity: 0.25;
  bottom: -150px;
  left: -100px;
  animation-delay: -10s;
}

.orb-3 {
  width: 300px;
  height: 300px;
  background: linear-gradient(135deg, var(--accent-pink), var(--accent-cyan));
  opacity: 0.2;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  animation-delay: -5s;
}
```

### Grid Pattern Background
```css
.grid-pattern {
  position: absolute;
  inset: 0;
  background-image: 
    linear-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
  background-size: 60px 60px;
  mask-image: radial-gradient(ellipse at center, black 0%, transparent 70%);
  -webkit-mask-image: radial-gradient(ellipse at center, black 0%, transparent 70%);
}
```

---

## 10. External Resources & CDNs

### Font CDNs
```html
<!-- Google Fonts -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
```

### Animation Libraries (CDN)
```html
<!-- GSAP -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>

<!-- Three.js -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

<!-- Lottie -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/lottie-web/5.12.2/lottie.min.js"></script>
```

### Icon Libraries
```html
<!-- Heroicons (SVG) -->
<!-- Phosphor Icons -->
<script src="https://unpkg.com/@phosphor-icons/web"></script>
```

---

## 11. Responsive Breakpoints

### Media Queries
```css
/* Mobile First Approach */

/* Extra Small (phones) */
/* Default styles apply for 0-479px */

/* Small (large phones, landscape) */
@media (min-width: 480px) {
  /* 480px - 767px */
}

/* Medium (tablets) */
@media (min-width: 768px) {
  /* 768px - 1023px */
}

/* Large (desktops) */
@media (min-width: 1024px) {
  /* 1024px - 1279px */
}

/* Extra Large (large desktops) */
@media (min-width: 1280px) {
  /* 1280px - 1535px */
}

/* 2XL (wide screens) */
@media (min-width: 1536px) {
  /* 1536px+ */
}

/* CSS Variables Version */
:root {
  --bp-sm: 480px;
  --bp-md: 768px;
  --bp-lg: 1024px;
  --bp-xl: 1280px;
  --bp-2xl: 1536px;
}
```

### Responsive Container
```css
.container {
  width: 100%;
  max-width: var(--container-max);
  margin: 0 auto;
  padding-left: var(--container-padding);
  padding-right: var(--container-padding);
}

/* Responsive Adjustments */
@media (max-width: 768px) {
  :root {
    --section-padding: 3rem;
  }
  
  .hero-title {
    font-size: 2.5rem;
  }
  
  .main-nav {
    display: none;
  }
}
```

---

## 12. Implementation Checklist

### Phase 1: Foundation
- [ ] Set up project (Vite + Vanilla JS or framework)
- [ ] Create CSS variables file with all design tokens
- [ ] Import fonts (Inter from Google Fonts)
- [ ] Create base reset/normalize CSS
- [ ] Set up dark theme as default

### Phase 2: Core Structure
- [ ] Build HTML structure for all sections
- [ ] Create header with navigation
- [ ] Implement sticky header with blur effect
- [ ] Build hero section with gradient orbs
- [ ] Create glassmorphism card component
- [ ] Build button variants

### Phase 3: Sections
- [ ] Hero section with animated background
- [ ] Solutions/Products grid
- [ ] Stats/metrics section
- [ ] Case studies slider
- [ ] Pricing table
- [ ] Team slider
- [ ] Partners logo grid
- [ ] Roadmap timeline
- [ ] FAQ accordion
- [ ] Footer with newsletter

### Phase 4: Animations
- [ ] Install GSAP + ScrollTrigger
- [ ] Implement scroll-triggered animations
- [ ] Add hover effects to cards/buttons
- [ ] Create preloader animation
- [ ] Add parallax effects

### Phase 5: 3D Elements (Optional)
- [ ] Set up Three.js
- [ ] Create/import 3D robot model
- [ ] Implement mouse-follow interaction
- [ ] Add WebGL background effects

### Phase 6: Responsive
- [ ] Test all breakpoints
- [ ] Mobile navigation (hamburger menu)
- [ ] Touch-optimized interactions
- [ ] Hide side dot navigation on mobile

### Phase 7: Polish
- [ ] Performance optimization
- [ ] Accessibility audit (ARIA labels, focus states)
- [ ] SEO meta tags
- [ ] Image optimization
- [ ] Final cross-browser testing

---

## Quick Start Template

### HTML Boilerplate
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Ambiora 2026 - Your Gateway to Web3 AI</title>
  <meta name="description" content="Ambiora offers cutting-edge AI technology for blockchain and cryptocurrency solutions.">
  
  <!-- Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
  
  <!-- Styles -->
  <link rel="stylesheet" href="styles/main.css">
</head>
<body>
  <!-- Preloader -->
  <div id="preloader" class="preloader">
    <div class="preloader-content">
      <div class="preloader-logo"></div>
      <div class="preloader-bar"></div>
    </div>
  </div>
  
  <!-- Header -->
  <header class="header">
    <!-- Navigation content -->
  </header>
  
  <!-- Side Navigation -->
  <nav class="side-nav">
    <!-- Dot navigation -->
  </nav>
  
  <!-- Main Content -->
  <main>
    <section id="hero" class="hero"><!-- Hero content --></section>
    <section id="solutions" class="solutions"><!-- Solutions content --></section>
    <!-- More sections... -->
  </main>
  
  <!-- Footer -->
  <footer class="footer">
    <!-- Footer content -->
  </footer>
  
  <!-- Scripts -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
  <script src="scripts/main.js"></script>
</body>
</html>
```

---

## 13. Additional Components (Deep Dive)

### Preloader Animation
**Technology:** Lottie Animation
```html
<!-- Preloader Structure -->
<div class="preloader" id="preloader">
  <div class="preloader-content">
    <div class="preloader-logo">
      <!-- Lottie animation container -->
      <div id="lottie-loader"></div>
    </div>
    <div class="preloader-progress">
      <div class="progress-bar"></div>
      <span class="progress-text">0%</span>
    </div>
  </div>
</div>
```

```css
.preloader {
  position: fixed;
  inset: 0;
  z-index: 9999;
  background: var(--bg-dark);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: opacity 0.5s ease, visibility 0.5s ease;
}

.preloader.hidden {
  opacity: 0;
  visibility: hidden;
}

.preloader-logo {
  width: 120px;
  height: 120px;
  margin-bottom: 2rem;
}

.progress-bar {
  width: 200px;
  height: 2px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: var(--radius-full);
  overflow: hidden;
}

.progress-bar::after {
  content: '';
  display: block;
  height: 100%;
  width: var(--progress, 0%);
  background: linear-gradient(90deg, var(--accent-pink), var(--accent-cyan));
  transition: width 0.3s ease;
}
```

```javascript
// Lottie Preloader Setup
const preloaderAnimation = lottie.loadAnimation({
  container: document.getElementById('lottie-loader'),
  renderer: 'svg',
  loop: true,
  autoplay: true,
  path: '/animations/logo-loader.json' // Your Lottie JSON file
});

// Hide preloader on page load
window.addEventListener('load', () => {
  setTimeout(() => {
    document.getElementById('preloader').classList.add('hidden');
  }, 1000);
});
```

### 3D Robot Mascot Details
**Creation Tools:**
- **Modeling/Rigging:** Cinema 4D
- **Rendering:** Octane Render
- **Web Integration:** Three.js / WebGL
- **Low-code Editor:** Unicorn Studio

```javascript
// Basic Three.js Robot Setup
import * as THREE from 'three';
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer({ alpha: true, antialias: true });

const loader = new GLTFLoader();
let robot;

loader.load('/models/robot.glb', (gltf) => {
  robot = gltf.scene;
  scene.add(robot);
});

// Mouse interaction for robot
document.addEventListener('mousemove', (e) => {
  if (robot) {
    const mouseX = (e.clientX / window.innerWidth) * 2 - 1;
    const mouseY = (e.clientY / window.innerHeight) * 2 - 1;
    robot.rotation.y = mouseX * 0.3;
    robot.rotation.x = mouseY * 0.2;
  }
});
```

### Fluid-Responsive Typography (Key Technique)
ChainGPT uses **fluid-responsive design** - all fonts scale proportionally using viewport units.

```css
/* Fluid Typography System */
:root {
  /* Base fluid font using clamp() */
  --fluid-min-width: 320;
  --fluid-max-width: 1920;
  
  /* Fluid scale calculation */
  --fluid-screen: 100vw;
  --fluid-bp: calc(
    (var(--fluid-screen) - var(--fluid-min-width) / 16 * 1rem) /
    (var(--fluid-max-width) - var(--fluid-min-width))
  );
}

/* Fluid heading sizes */
.fluid-h1 {
  font-size: clamp(2.5rem, 2rem + 4vw, 6rem);
}

.fluid-h2 {
  font-size: clamp(1.75rem, 1.5rem + 2.5vw, 3.5rem);
}

.fluid-h3 {
  font-size: clamp(1.25rem, 1rem + 1.5vw, 2rem);
}

.fluid-body {
  font-size: clamp(0.875rem, 0.8rem + 0.5vw, 1.125rem);
}

/* All spacing also scales with viewport */
.fluid-section {
  padding: clamp(3rem, 2rem + 6vw, 8rem) 0;
}

.fluid-gap {
  gap: clamp(1rem, 0.5rem + 2vw, 3rem);
}
```

### FAQ Accordion Component
```html
<div class="faq-section">
  <h2 class="section-title">Frequently Asked Questions</h2>
  
  <div class="faq-categories">
    <button class="faq-tab active" data-category="about">About ChainGPT AI</button>
    <button class="faq-tab" data-category="token">$CGPT Utility Token</button>
    <button class="faq-tab" data-category="staking">Staking & DAO</button>
  </div>
  
  <div class="faq-list">
    <div class="faq-item">
      <button class="faq-question" aria-expanded="false">
        <span>What is ChainGPT?</span>
        <svg class="faq-icon" viewBox="0 0 24 24">
          <path d="M12 5v14M5 12h14"/>
        </svg>
      </button>
      <div class="faq-answer">
        <p>ChainGPT is an advanced AI model designed specifically for blockchain and crypto...</p>
      </div>
    </div>
    <!-- More FAQ items -->
  </div>
</div>
```

```css
.faq-item {
  border-bottom: 1px solid var(--border-subtle);
}

.faq-question {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.5rem 0;
  background: transparent;
  border: none;
  color: var(--text-white);
  font-size: var(--text-lg);
  font-weight: var(--weight-medium);
  text-align: left;
  cursor: pointer;
  transition: color 0.2s ease;
}

.faq-question:hover {
  color: var(--accent-cyan);
}

.faq-icon {
  width: 24px;
  height: 24px;
  stroke: currentColor;
  stroke-width: 2;
  transition: transform 0.3s ease;
}

.faq-item.active .faq-icon {
  transform: rotate(45deg);
}

.faq-answer {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 0.4s ease;
}

.faq-item.active .faq-answer {
  grid-template-rows: 1fr;
}

.faq-answer > p {
  overflow: hidden;
  padding-bottom: 0;
  transition: padding-bottom 0.4s ease;
}

.faq-item.active .faq-answer > p {
  padding-bottom: 1.5rem;
}
```

```javascript
// FAQ Accordion Logic
document.querySelectorAll('.faq-question').forEach(button => {
  button.addEventListener('click', () => {
    const item = button.parentElement;
    const isActive = item.classList.contains('active');
    
    // Close all items
    document.querySelectorAll('.faq-item').forEach(i => {
      i.classList.remove('active');
      i.querySelector('.faq-question').setAttribute('aria-expanded', 'false');
    });
    
    // Open clicked item if it wasn't active
    if (!isActive) {
      item.classList.add('active');
      button.setAttribute('aria-expanded', 'true');
    }
  });
});
```

### Partner Logo Marquee (Infinite Scroll)
```html
<section class="partners-section">
  <h2 class="section-title">Partners & Projects (184+)</h2>
  
  <div class="marquee-container">
    <div class="marquee-track">
      <div class="marquee-content">
        <img src="/logos/partner1.svg" alt="Partner 1" class="partner-logo">
        <img src="/logos/partner2.svg" alt="Partner 2" class="partner-logo">
        <!-- More logos... -->
      </div>
      <!-- Duplicate for seamless loop -->
      <div class="marquee-content" aria-hidden="true">
        <img src="/logos/partner1.svg" alt="" class="partner-logo">
        <img src="/logos/partner2.svg" alt="" class="partner-logo">
        <!-- Same logos duplicated... -->
      </div>
    </div>
  </div>
</section>
```

```css
.marquee-container {
  width: 100%;
  overflow: hidden;
  mask-image: linear-gradient(
    90deg,
    transparent,
    white 10%,
    white 90%,
    transparent
  );
  -webkit-mask-image: linear-gradient(
    90deg,
    transparent,
    white 10%,
    white 90%,
    transparent
  );
}

.marquee-track {
  display: flex;
  width: max-content;
  animation: marquee 40s linear infinite;
}

.marquee-container:hover .marquee-track {
  animation-play-state: paused;
}

.marquee-content {
  display: flex;
  align-items: center;
  gap: 4rem;
  padding-right: 4rem;
}

.partner-logo {
  height: 40px;
  width: auto;
  filter: grayscale(100%) brightness(0.7);
  opacity: 0.6;
  transition: all 0.3s ease;
}

.partner-logo:hover {
  filter: grayscale(0%) brightness(1);
  opacity: 1;
}

@keyframes marquee {
  0% {
    transform: translateX(0);
  }
  100% {
    transform: translateX(-50%);
  }
}

/* Reverse direction for second row */
.marquee-track.reverse {
  animation-direction: reverse;
}
```

### Stats Counter Animation
```html
<section class="stats-section">
  <div class="stat-item">
    <span class="stat-number" data-target="500000">0</span>
    <span class="stat-suffix">+</span>
    <span class="stat-label">MAUs</span>
  </div>
  <div class="stat-item">
    <span class="stat-number" data-target="184">0</span>
    <span class="stat-label">Partners</span>
  </div>
  <div class="stat-item">
    <span class="stat-prefix">$</span>
    <span class="stat-number" data-target="100">0</span>
    <span class="stat-suffix">M+</span>
    <span class="stat-label">Trading Volume</span>
  </div>
</section>
```

```css
.stats-section {
  display: flex;
  justify-content: center;
  gap: 4rem;
  padding: var(--section-padding) 0;
}

.stat-item {
  text-align: center;
}

.stat-number {
  font-size: clamp(2.5rem, 2rem + 4vw, 5rem);
  font-weight: var(--weight-bold);
  background: linear-gradient(135deg, var(--accent-pink), var(--accent-cyan));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.stat-prefix,
.stat-suffix {
  font-size: clamp(1.5rem, 1rem + 2vw, 3rem);
  font-weight: var(--weight-bold);
  color: var(--accent-cyan);
}

.stat-label {
  display: block;
  font-size: var(--text-sm);
  color: var(--text-gray);
  margin-top: 0.5rem;
  text-transform: uppercase;
  letter-spacing: var(--tracking-wider);
}
```

```javascript
// Stats Counter with Intersection Observer
const counters = document.querySelectorAll('.stat-number');

const countUp = (el) => {
  const target = parseInt(el.dataset.target);
  const duration = 2000; // 2 seconds
  const start = 0;
  const startTime = performance.now();
  
  const updateCount = (currentTime) => {
    const elapsed = currentTime - startTime;
    const progress = Math.min(elapsed / duration, 1);
    
    // Easing function (ease-out)
    const easeOut = 1 - Math.pow(1 - progress, 3);
    const current = Math.floor(start + (target - start) * easeOut);
    
    el.textContent = current.toLocaleString();
    
    if (progress < 1) {
      requestAnimationFrame(updateCount);
    }
  };
  
  requestAnimationFrame(updateCount);
};

const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      countUp(entry.target);
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.5 });

counters.forEach(counter => observer.observe(counter));
```

### Roadmap Timeline
```html
<section class="roadmap-section">
  <h2 class="section-title">Explore Our Roadmap</h2>
  
  <div class="roadmap-container">
    <div class="roadmap-line"></div>
    
    <div class="roadmap-item" data-year="2025">
      <div class="roadmap-dot"></div>
      <div class="roadmap-content">
        <span class="roadmap-period">Q1-Q2 2025</span>
        <h3 class="roadmap-title">AIVM Development</h3>
        <ul class="roadmap-list">
          <li>Crypto AI Hub v2: Advanced trading signals</li>
          <li>ChainGPT Pad Upgrade: Buzzdrops, IBOs</li>
          <li>AIVM Testnet Launch</li>
          <li>Solidity LLM v2: Enterprise-grade release</li>
        </ul>
        <a href="#" class="roadmap-link">More Details →</a>
      </div>
    </div>
    
    <!-- More roadmap items... -->
  </div>
</section>
```

```css
.roadmap-container {
  position: relative;
  max-width: 800px;
  margin: 0 auto;
}

.roadmap-line {
  position: absolute;
  left: 20px;
  top: 0;
  bottom: 0;
  width: 2px;
  background: linear-gradient(
    180deg,
    var(--accent-pink) 0%,
    var(--accent-cyan) 100%
  );
}

.roadmap-item {
  position: relative;
  padding-left: 60px;
  padding-bottom: 3rem;
  opacity: 0;
  transform: translateX(-20px);
  transition: all 0.6s ease;
}

.roadmap-item.in-view {
  opacity: 1;
  transform: translateX(0);
}

.roadmap-dot {
  position: absolute;
  left: 12px;
  top: 0;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: var(--bg-dark);
  border: 3px solid var(--accent-cyan);
  box-shadow: 0 0 20px var(--glow-cyan);
}

.roadmap-period {
  display: inline-block;
  padding: 0.25rem 0.75rem;
  background: var(--bg-glass);
  border-radius: var(--radius-full);
  font-size: var(--text-xs);
  color: var(--accent-cyan);
  margin-bottom: 0.75rem;
}

.roadmap-title {
  font-size: var(--h4-size);
  font-weight: var(--weight-semibold);
  color: var(--text-white);
  margin-bottom: 1rem;
}

.roadmap-list {
  list-style: none;
  padding: 0;
  margin: 0 0 1rem 0;
}

.roadmap-list li {
  position: relative;
  padding-left: 1.5rem;
  margin-bottom: 0.5rem;
  color: var(--text-gray);
  font-size: var(--text-sm);
}

.roadmap-list li::before {
  content: '→';
  position: absolute;
  left: 0;
  color: var(--accent-pink);
}
```

### Team Member Slider (Swiper.js)
```html
<section class="team-section">
  <h2 class="section-title">Faces Behind ChainGPT</h2>
  
  <div class="team-tabs">
    <button class="team-tab active" data-tab="team">The Team [45]</button>
    <button class="team-tab" data-tab="advisors">Advisors & Ambassadors [22]</button>
  </div>
  
  <div class="swiper team-swiper">
    <div class="swiper-wrapper">
      <div class="swiper-slide">
        <div class="team-card">
          <div class="team-image">
            <img src="/team/member1.jpg" alt="Team Member">
            <div class="team-overlay">
              <div class="team-socials">
                <a href="#" class="social-link"><svg><!-- LinkedIn --></svg></a>
                <a href="#" class="social-link"><svg><!-- Twitter --></svg></a>
              </div>
            </div>
          </div>
          <h3 class="team-name">John Doe</h3>
          <p class="team-role">CEO & Founder</p>
        </div>
      </div>
      <!-- More team slides... -->
    </div>
    <div class="swiper-pagination"></div>
  </div>
</section>
```

```css
.team-card {
  text-align: center;
}

.team-image {
  position: relative;
  width: 200px;
  height: 200px;
  margin: 0 auto 1.5rem;
  border-radius: 50%;
  overflow: hidden;
}

.team-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.team-overlay {
  position: absolute;
  inset: 0;
  background: rgba(229, 65, 122, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.team-card:hover .team-overlay {
  opacity: 1;
}

.team-card:hover .team-image img {
  transform: scale(1.1);
}

.team-socials {
  display: flex;
  gap: 1rem;
}

.social-link {
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 50%;
  color: white;
  transition: background 0.2s ease;
}

.social-link:hover {
  background: rgba(255, 255, 255, 0.4);
}

.team-name {
  font-size: var(--text-lg);
  font-weight: var(--weight-semibold);
  color: var(--text-white);
  margin-bottom: 0.25rem;
}

.team-role {
  font-size: var(--text-sm);
  color: var(--text-gray);
}
```

```javascript
// Swiper.js initialization for team slider
const teamSwiper = new Swiper('.team-swiper', {
  slidesPerView: 1,
  spaceBetween: 30,
  centeredSlides: true,
  loop: true,
  autoplay: {
    delay: 3000,
    disableOnInteraction: false,
  },
  pagination: {
    el: '.swiper-pagination',
    clickable: true,
  },
  breakpoints: {
    640: {
      slidesPerView: 2,
      centeredSlides: false,
    },
    1024: {
      slidesPerView: 4,
      centeredSlides: false,
    },
  },
});
```

### Complete Footer Section
```html
<footer class="footer">
  <div class="footer-top">
    <div class="footer-cta">
      <h2 class="footer-title">Join The Revolution</h2>
      <div class="footer-stats">
        <div class="footer-stat">
          <span class="stat-icon">💬</span>
          <div>
            <strong>195K+</strong>
            <span>Telegram Members</span>
          </div>
        </div>
        <div class="footer-stat">
          <span class="stat-icon">🎮</span>
          <div>
            <strong>45K+</strong>
            <span>Discord Members</span>
          </div>
        </div>
        <div class="footer-stat">
          <span class="stat-icon">🐦</span>
          <div>
            <strong>1M+</strong>
            <span>Twitter Followers</span>
          </div>
        </div>
      </div>
    </div>
    
    <div class="footer-newsletter">
      <h3>Subscribe to stay in touch</h3>
      <p>Only valuable resources.</p>
      <form class="newsletter-form">
        <input type="email" placeholder="Enter your email" required>
        <button type="submit" class="btn btn-primary">Subscribe</button>
      </form>
    </div>
  </div>
  
  <div class="footer-main">
    <div class="footer-brand">
      <img src="/logo.svg" alt="Logo" class="footer-logo">
      <p class="footer-tagline">Your Gateway to Web3 AI</p>
    </div>
    
    <div class="footer-links">
      <div class="footer-column">
        <h4>AI Solutions</h4>
        <ul>
          <li><a href="#">ChainGPT Chat Bot</a></li>
          <li><a href="#">AI NFT Generator</a></li>
          <li><a href="#">Smart Contract Generator</a></li>
          <li><a href="#">AI Generated News</a></li>
          <li><a href="#">AI Trading Assistant</a></li>
          <li><a href="#">API/SDK Access</a></li>
          <li><a href="#">CryptoGuard</a></li>
        </ul>
      </div>
      
      <div class="footer-column">
        <h4>Quick Links</h4>
        <ul>
          <li><a href="#">ChainGPT Pad</a></li>
          <li><a href="#">Blog</a></li>
          <li><a href="#">Documentation</a></li>
          <li><a href="#">$CGPT Staking</a></li>
          <li><a href="#">DAO Governance</a></li>
          <li><a href="#">Pricing</a></li>
          <li><a href="#">Brand Kit</a></li>
        </ul>
      </div>
      
      <div class="footer-column">
        <h4>Legal</h4>
        <ul>
          <li><a href="#">Official Verification</a></li>
          <li><a href="#">Privacy Policy</a></li>
          <li><a href="#">Terms of Service</a></li>
          <li><a href="#">Cookies Policy</a></li>
          <li><a href="#">Eligibility Policy</a></li>
        </ul>
      </div>
    </div>
  </div>
  
  <div class="footer-bottom">
    <p>© 2025 ChainGPT. All rights reserved.</p>
    <div class="footer-socials">
      <a href="#" aria-label="Telegram"><svg><!-- icon --></svg></a>
      <a href="#" aria-label="Discord"><svg><!-- icon --></svg></a>
      <a href="#" aria-label="Twitter"><svg><!-- icon --></svg></a>
      <a href="#" aria-label="YouTube"><svg><!-- icon --></svg></a>
      <a href="#" aria-label="GitHub"><svg><!-- icon --></svg></a>
    </div>
  </div>
</footer>
```

```css
.footer {
  background: var(--bg-darker);
  padding-top: var(--section-padding);
}

.footer-top {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  padding-bottom: 4rem;
  border-bottom: 1px solid var(--border-subtle);
}

.footer-title {
  font-size: var(--h2-size);
  margin-bottom: 2rem;
}

.footer-stats {
  display: flex;
  gap: 2rem;
}

.footer-stat {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.footer-stat strong {
  display: block;
  font-size: var(--text-xl);
  color: var(--text-white);
}

.footer-stat span {
  font-size: var(--text-sm);
  color: var(--text-gray);
}

.newsletter-form {
  display: flex;
  gap: 1rem;
  margin-top: 1.5rem;
}

.newsletter-form input {
  flex: 1;
  padding: 0.875rem 1.5rem;
  background: var(--bg-glass);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-full);
  color: var(--text-white);
  font-size: var(--text-base);
}

.newsletter-form input::placeholder {
  color: var(--text-muted);
}

.footer-main {
  display: grid;
  grid-template-columns: 1fr 3fr;
  gap: 4rem;
  padding: 4rem 0;
}

.footer-logo {
  height: 40px;
  margin-bottom: 1rem;
}

.footer-links {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
}

.footer-column h4 {
  font-size: var(--text-sm);
  font-weight: var(--weight-semibold);
  color: var(--text-white);
  margin-bottom: 1.5rem;
  text-transform: uppercase;
  letter-spacing: var(--tracking-wide);
}

.footer-column ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.footer-column li {
  margin-bottom: 0.75rem;
}

.footer-column a {
  color: var(--text-gray);
  font-size: var(--text-sm);
  text-decoration: none;
  transition: color 0.2s ease;
}

.footer-column a:hover {
  color: var(--accent-cyan);
}

.footer-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 2rem 0;
  border-top: 1px solid var(--border-subtle);
}

.footer-socials {
  display: flex;
  gap: 1rem;
}

.footer-socials a {
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--bg-glass);
  border-radius: 50%;
  color: var(--text-gray);
  transition: all 0.2s ease;
}

.footer-socials a:hover {
  background: var(--accent-cyan);
  color: var(--bg-dark);
}

/* Footer Mouse Interaction Effect (from AWWWARDS) */
.footer-cta {
  position: relative;
}

.footer-cta::before {
  content: '';
  position: absolute;
  width: 300px;
  height: 300px;
  background: radial-gradient(
    circle,
    rgba(229, 65, 122, 0.15) 0%,
    transparent 70%
  );
  pointer-events: none;
  transform: translate(-50%, -50%);
  opacity: 0;
  transition: opacity 0.3s ease;
}

.footer-cta:hover::before {
  opacity: 1;
}
```

---

## 14. Additional CDN Links

```html
<!-- Swiper.js for sliders -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.css">
<script src="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.js"></script>

<!-- Lottie for animations -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/lottie-web/5.12.2/lottie.min.js"></script>

<!-- GSAP + Plugins -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollToPlugin.min.js"></script>

<!-- Three.js -->
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"
  }
}
</script>
```

---

## Notes & Limitations

### [EXTRACTED SUCCESSFULLY] ✅
- ✅ Core color palette (verified via AWWWARDS): `#09090E`, `#EFEFE5`
- ✅ Brand colors (ChainGPT Brand Kit): `#E5417A`, `#07D8F6`
- ✅ Technology stack: Webflow
- ✅ Design agency: Sigma Software Design
- ✅ 3D Tools: Cinema 4D + Octane Render (for robot mascot)
- ✅ Animation libraries: Lottie, GSAP, Three.js/WebGL
- ✅ Animation types: Preloader, Coin Animation, WebGL Robot, Scroll Interaction, Footer Interaction
- ✅ Key features: Unusual Navigation, Parallax, 3D, Interaction Design
- ✅ Page section structure (16 sections mapped)
- ✅ Fluid-responsive typography approach
- ✅ Award recognition: AWWWARDS SOTD + Developer Award (7.3/10)

### [INFERRED FROM BEST PRACTICES] ⚠️
- ⚠️ Exact pixel values for spacing (using common 8px grid system)
- ⚠️ Specific GSAP easing curves (using standard power3.out, power2.out)
- ⚠️ Font weights (based on Inter font typical usage)
- ⚠️ Breakpoint values (standard responsive breakpoints)

### [UNABLE TO EXTRACT - Requires Direct Access] ❌
- ❌ Exact Webflow interaction JSON configurations
- ❌ Proprietary 3D robot model files (.glb/.gltf)
- ❌ Lottie JSON animation files
- ❌ Custom JavaScript code from Webflow embed blocks
- ❌ Server-side API configurations
- ❌ CMS structure and content

---

> **Document Version:** 2.0 (Enhanced)
> **Created:** February 1, 2026
> **Last Updated:** February 1, 2026
> **Source:** https://www.chaingpt.org/
> **Reference:** AWWWARDS Case Study, Codrops Case Study, Dribbble Portfolio
> **Purpose:** Ambiora 2026 Clone Development Blueprint
> **Total Sections:** 14 (with complete code examples)
