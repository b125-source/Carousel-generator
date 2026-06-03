# Carousel Skills — Technical Architecture Reference

## Overview

This document defines the exact HTML, CSS, and JavaScript architecture for generating a **self-contained, responsive, swipeable, 1080×1350-aspect-ratio multi-slide carousel** in a single `.html` file. All logic must be embedded inline — zero external dependencies beyond Google Fonts and html2canvas (for PNG generation).

---

## 1. Canonical File Structure

```
carousel.html
└── <head>
    ├── <meta> viewport & charset
    ├── Google Fonts link (optional)
    ├── html2canvas CDN script
    └── <style> — ALL CSS inline
└── <body>
    ├── .carousel-wrapper
    │   ├── .carousel-track (contains all .slide elements)
    │   ├── .carousel-dots (navigation dots)
    │   └── .download-btn (Export slide button)
    └── <script> — ALL JS inline
```

---

## 2. Core HTML Skeleton

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Carousel</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;900&display=swap" rel="stylesheet">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
  <style>
    /* === PASTE CSS SECTION HERE === */
  </style>
</head>
<body>
  <div class="carousel-wrapper">
    <div class="carousel-track" id="carouselTrack">

      <!-- SLIDE 1 -->
      <div class="slide slide-1">
        <!-- slide content here -->
      </div>

      <!-- SLIDE N -->

    </div>

    <!-- Navigation Dots -->
    <div class="carousel-dots" id="carouselDots"></div>
    
    <!-- Download Button -->
    <button class="download-btn" id="downloadBtn" title="Download Slide as PNG">
      <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="7 10 12 15 17 10"></polyline><line x1="12" y1="15" x2="12" y2="3"></line></svg>
    </button>
  </div>

  <script>
    /* === PASTE JS SECTION HERE === */
  </script>
</body>
</html>
```

---

## 3. CSS Architecture

### 3.1 Root Tokens & Reset

```css
:root {
  /* Design tokens — override per brand */
  --brand-primary:   #0F0F10;
  --brand-accent:    #C8A96E;
  --brand-surface:   #1A1A1D;
  --brand-text:      #FFFFFF;
  --brand-subtext:   rgba(255,255,255,0.65);
  --font-main:       'Inter', sans-serif;

  /* Slide dimensions */
  --slide-w:         1080px;
  --slide-h:         1350px;
  --aspect-ratio:    1080 / 1350; /* 4:5 portrait */
}

*, *::before, *::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body {
  background: #000;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  font-family: var(--font-main);
  overflow: hidden;
}
```

### 3.2 Wrapper, Track & Slide

```css
.carousel-wrapper {
  position: relative;
  width: min(var(--slide-w), 100vw);
  aspect-ratio: 1080 / 1350;
  overflow: hidden;
  border-radius: 0px;         /* adjust per brand */
  box-shadow: 0 24px 80px rgba(0,0,0,0.8);
}

.carousel-track {
  display: flex;
  width: 100%;
  height: 100%;
  transition: transform 0.45s cubic-bezier(0.77, 0, 0.175, 1);
  will-change: transform;
}

.slide {
  min-width: 100%;
  height: 100%;
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 7% 8%;
}
```

### 3.3 Navigation Dots

```css
.carousel-dots {
  position: absolute;
  bottom: 28px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 10px;
  z-index: 10;
}

.dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: rgba(255,255,255,0.35);
  cursor: pointer;
  transition: background 0.3s, transform 0.3s;
}

.dot.active {
  background: var(--brand-accent);
  transform: scale(1.4);
}

.download-btn {
  position: absolute;
  top: 28px;
  right: 28px;
  background: rgba(0,0,0,0.5);
  border: 1px solid rgba(255,255,255,0.2);
  color: white;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  cursor: pointer;
  z-index: 20;
  transition: all 0.2s ease;
}

.download-btn:hover {
  background: var(--brand-accent);
  transform: scale(1.05);
}

.download-btn svg {
  width: 20px;
  height: 20px;
}
```

---

## 4. Layout Modes

### 4A. TEXT-ONLY SLIDE LAYOUT
Use when no images are present. Emphasize typographic hierarchy, generous spacing, and decorative line elements.

```html
<div class="slide slide-N" style="background: var(--brand-primary);">
  <!-- Optional decorative top bar -->
  <div class="slide-eyebrow">SLIDE LABEL / TOPIC TAG</div>

  <h2 class="slide-headline">Your Primary Headline Goes Here</h2>

  <div class="slide-divider"></div>

  <p class="slide-body">
    Supporting copy: 2–4 lines maximum. Clear, benefit-driven, direct.
  </p>

  <!-- Optional numbered stat or callout -->
  <div class="slide-stat">
    <span class="stat-number">82%</span>
    <span class="stat-label">of brands see ROI within 90 days</span>
  </div>

  <!-- Slide counter -->
  <div class="slide-counter">01 / 05</div>
</div>
```

**CSS for Text-Only:**
```css
.slide-eyebrow {
  font-size: clamp(11px, 1.1vw, 14px);
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: var(--brand-accent);
  margin-bottom: 20px;
}

.slide-headline {
  font-size: clamp(32px, 5.5vw, 68px);
  font-weight: 900;
  line-height: 1.1;
  color: var(--brand-text);
  text-align: center;
  max-width: 85%;
}

.slide-divider {
  width: 60px;
  height: 3px;
  background: var(--brand-accent);
  margin: 28px auto;
  border-radius: 2px;
}

.slide-body {
  font-size: clamp(15px, 2vw, 22px);
  line-height: 1.65;
  color: var(--brand-subtext);
  text-align: center;
  max-width: 78%;
}

.slide-stat {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 36px;
}

.stat-number {
  font-size: clamp(48px, 7vw, 96px);
  font-weight: 900;
  color: var(--brand-accent);
  line-height: 1;
}

.stat-label {
  font-size: clamp(12px, 1.4vw, 16px);
  color: var(--brand-subtext);
  margin-top: 8px;
  letter-spacing: 0.05em;
}

.slide-counter {
  position: absolute;
  bottom: 68px;
  right: 8%;
  font-size: 13px;
  letter-spacing: 0.15em;
  color: var(--brand-subtext);
}
```

---

### 4B. IMAGE + TEXT SLIDE LAYOUT
Use when images are present in `/images`. Images are mapped by filename in the JS `slideData` array.

**CRITICAL RULE:** Never hardcode image paths. Always resolve them from the `slideData` array.

```html
<div class="slide slide-N">
  <!-- Full-bleed background image with overlay -->
  <div class="slide-bg-image" style="background-image: url('./images/slide1_product.jpg');"></div>
  <div class="slide-overlay"></div>

  <!-- Content sits above image -->
  <div class="slide-image-content">
    <div class="slide-eyebrow">PRODUCT FEATURE</div>
    <h2 class="slide-headline slide-headline--image">Headline Over Image</h2>
    <p class="slide-body slide-body--image">Short supporting copy. 1–2 lines max.</p>
  </div>
</div>
```

**CSS for Image Slides:**
```css
.slide-bg-image {
  position: absolute;
  inset: 0;
  background-size: cover;
  background-position: center center;
  transform: scale(1.04);
  transition: transform 8s ease;
}

.slide.active-slide .slide-bg-image {
  transform: scale(1.0);  /* subtle Ken Burns effect */
}

.slide-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    160deg,
    rgba(0,0,0,0.18) 0%,
    rgba(0,0,0,0.72) 100%
  );
}

.slide-image-content {
  position: relative;
  z-index: 2;
  display: flex;
  flex-direction: column;
  align-items: flex-start;     /* left-align on image slides */
  gap: 18px;
  width: 100%;
  padding: 0 8%;
}

.slide-headline--image {
  text-align: left;
  max-width: 90%;
  text-shadow: 0 2px 12px rgba(0,0,0,0.45);
}

.slide-body--image {
  text-align: left;
  color: rgba(255,255,255,0.80);
}
```

---

## 5. JavaScript — Swipe, Keyboard & Auto-Advance

```javascript
(function () {
  const track = document.getElementById('carouselTrack');
  const dotsContainer = document.getElementById('carouselDots');
  const slides = track.querySelectorAll('.slide');
  const total = slides.length;
  let current = 0;
  let autoTimer;

  // ── Build nav dots ──────────────────────────────────────────
  slides.forEach((_, i) => {
    const d = document.createElement('div');
    d.className = 'dot' + (i === 0 ? ' active' : '');
    d.addEventListener('click', () => goTo(i));
    dotsContainer.appendChild(d);
  });

  function getDots() { return dotsContainer.querySelectorAll('.dot'); }

  // ── Core navigation ─────────────────────────────────────────
  function goTo(index) {
    slides[current].classList.remove('active-slide');
    current = (index + total) % total;
    track.style.transform = `translateX(-${current * 100}%)`;
    slides[current].classList.add('active-slide');
    getDots().forEach((d, i) => d.classList.toggle('active', i === current));
    resetAuto();
  }

  function next() { goTo(current + 1); }
  function prev() { goTo(current - 1); }

  slides[0].classList.add('active-slide');

  // ── Auto-advance (5 seconds) ─────────────────────────────────
  function resetAuto() {
    clearInterval(autoTimer);
    autoTimer = setInterval(next, 5000);
  }
  resetAuto();

  // ── Touch / swipe ────────────────────────────────────────────
  let touchStartX = 0;
  track.addEventListener('touchstart', e => { touchStartX = e.touches[0].clientX; }, { passive: true });
  track.addEventListener('touchend', e => {
    const delta = touchStartX - e.changedTouches[0].clientX;
    if (Math.abs(delta) > 40) delta > 0 ? next() : prev();
  });

  // ── Keyboard ─────────────────────────────────────────────────
  document.addEventListener('keydown', e => {
    if (e.key === 'ArrowRight') next();
    if (e.key === 'ArrowLeft')  prev();
  });

  // ── Mouse drag ───────────────────────────────────────────────
  let mouseStartX = 0;
  let isDragging = false;
  track.addEventListener('mousedown', e => { mouseStartX = e.clientX; isDragging = true; });
  track.addEventListener('mouseup', e => {
    if (!isDragging) return;
    isDragging = false;
    const delta = mouseStartX - e.clientX;
    if (Math.abs(delta) > 40) delta > 0 ? next() : prev();
  });
  track.addEventListener('mouseleave', () => { isDragging = false; });

  // ── Download Slide as PNG ────────────────────────────────────
  const downloadBtn = document.getElementById('downloadBtn');
  if (downloadBtn) {
    downloadBtn.addEventListener('click', () => {
      // Temporarily hide UI elements from capture if they exist and are inside the slide
      const activeSlide = slides[current];
      
      html2canvas(activeSlide, {
        scale: 2, // 2x resolution
        useCORS: true,
        backgroundColor: null
      }).then(canvas => {
        const link = document.createElement('a');
        link.download = `slide_${(current + 1).toString().padStart(2, '0')}.png`;
        link.href = canvas.toDataURL('image/png');
        link.click();
      });
    });
  }
})();
```

---

## 6. Conditional Image Routing Logic

When generating a carousel, follow this decision tree **before writing any HTML**:

```
Does the prompt mention images / photos / visuals?
│
├─ YES → Scan /images folder
│         Read all filenames
│         Map each image to the correct slide via slideData array
│         Use Layout Mode 4B (image + text)
│
└─ NO  → Use Layout Mode 4A (text-only)
          No <img> tags, no background-image URLs
          All visual interest comes from typography, color, and geometry
```

**slideData pattern (image-mode only):**
```javascript
const slideData = [
  { index: 0, image: './images/slide1_hero.jpg',    alt: 'Hero product shot' },
  { index: 1, image: './images/slide2_feature.jpg', alt: 'Feature close-up'  },
  // ... add one object per slide
];
```

---

## 7. Screenshot-Ready Considerations

- The `.carousel-wrapper` must have an explicit `width` and `aspect-ratio` so a headless browser can screenshot exactly one slide at a time at **1080×1350px**.
- Each slide must be **self-contained** — no content should overflow into adjacent slides.
- Use `overflow: hidden` on `.carousel-wrapper` at all times.
- Do **not** rely on viewport height for slide sizing; use `aspect-ratio` exclusively.

---

## 8. Brand Token Override Pattern

Every generated carousel must begin with a `:root {}` override block based on the brand style found in `/references`. Example:

```css
/* === BRAND OVERRIDE: Luxe Beauty Co === */
:root {
  --brand-primary:  #1C0B19;
  --brand-accent:   #D4AF8A;
  --brand-surface:  #2A1525;
  --brand-text:     #F5EDE6;
  --brand-subtext:  rgba(245,237,230,0.65);
}
```

This single block is the only thing that must change between campaigns.
