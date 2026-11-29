# Czysta Kanapa — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a complete 13-page static HTML/CSS/JS website for a Polish upholstery cleaning company, deployed live on Vercel.

**Architecture:** Pure HTML5/CSS3/vanilla JS — no frameworks, no build tools. Shared CSS and JS files are included on every page. Navigation and footer are copy-pasted into each HTML file (no server-side includes needed for a static demo). Images use picsum.photos placeholders.

**Tech Stack:** HTML5, CSS3, vanilla JS, Google Fonts (Inter), Vercel (deployment), GitHub (source)

---

## File Map

| File | Responsibility |
|------|---------------|
| `css/style.css` | All styles: reset, variables, nav, footer, hero, cards, forms, responsive |
| `js/main.js` | Hamburger menu toggle, smooth scroll |
| `index.html` | Strona główna — 9 sekcji |
| `oferta.html` | Przegląd 6 usług |
| `oferta/tapicerka-meblowa.html` | Podstrona usługi |
| `oferta/tapicerka-samochodowa.html` | Podstrona usługi |
| `oferta/materace.html` | Podstrona usługi |
| `oferta/dywany.html` | Podstrona usługi |
| `oferta/wykladziny.html` | Podstrona usługi |
| `oferta/wozki-dzieciece.html` | Podstrona usługi |
| `blog.html` | Lista 3 artykułów |
| `blog/jak-czyscic-kanape.html` | Artykuł 1 |
| `blog/czyszczenie-materaca.html` | Artykuł 2 |
| `blog/dywany-w-domu.html` | Artykuł 3 |
| `kontakt.html` | Formularz + dane + mapa |

---

## Task 1: Project Setup

**Files:**
- Create: cały katalog projektu ze strukturą podfolderów

- [ ] **Step 1: Utwórz strukturę folderów**

```bash
cd "/Users/michalkobylinski/Library/Mobile Documents/com~apple~CloudDocs/Projekty AI/Czysta kanapa"
mkdir -p css js oferta blog
```

- [ ] **Step 2: Zainicjuj git**

```bash
git init
echo "# Czysta Kanapa — strona internetowa" > README.md
echo ".DS_Store" > .gitignore
```

- [ ] **Step 3: Commit initial**

```bash
git add README.md .gitignore
git commit -m "chore: initial project setup"
```

---

## Task 2: CSS — style.css

**Files:**
- Create: `css/style.css`

- [ ] **Step 1: Utwórz plik CSS z pełną zawartością**

```css
/* css/style.css */

/* ===== RESET & VARIABLES ===== */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --primary: #1a5c3a;
  --primary-dark: #134429;
  --accent: #f5a623;
  --text: #1a1a1a;
  --text-muted: #6b7280;
  --bg-alt: #f8f9fa;
  --white: #ffffff;
  --border: #e5e7eb;
  --shadow: 0 4px 6px -1px rgba(0,0,0,0.1);
  --shadow-lg: 0 10px 25px -5px rgba(0,0,0,0.15);
  --radius: 12px;
  --max-width: 1200px;
}

html { scroll-behavior: smooth; }

body {
  font-family: 'Inter', sans-serif;
  color: var(--text);
  line-height: 1.6;
  font-size: 16px;
}

img { max-width: 100%; display: block; }
a { text-decoration: none; color: inherit; }
ul { list-style: none; }

.container {
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 0 24px;
}

/* ===== TYPOGRAPHY ===== */
h1 { font-size: clamp(2rem, 5vw, 3.5rem); font-weight: 800; line-height: 1.15; }
h2 { font-size: clamp(1.6rem, 3vw, 2.5rem); font-weight: 700; line-height: 1.25; }
h3 { font-size: 1.25rem; font-weight: 600; }
p { color: var(--text-muted); }

.section-label {
  text-transform: uppercase;
  letter-spacing: 0.1em;
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--accent);
  margin-bottom: 8px;
}

/* ===== BUTTONS ===== */
.btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 14px 28px;
  border-radius: 8px;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  border: none;
  transition: all 0.2s;
}

.btn-primary {
  background: var(--accent);
  color: var(--text);
}
.btn-primary:hover { background: #e09515; transform: translateY(-1px); box-shadow: var(--shadow-lg); }

.btn-outline {
  background: transparent;
  color: var(--white);
  border: 2px solid rgba(255,255,255,0.6);
}
.btn-outline:hover { background: rgba(255,255,255,0.1); }

.btn-green {
  background: var(--primary);
  color: var(--white);
}
.btn-green:hover { background: var(--primary-dark); transform: translateY(-1px); }

/* ===== NAVIGATION ===== */
.nav {
  position: sticky;
  top: 0;
  z-index: 100;
  background: var(--white);
  border-bottom: 1px solid var(--border);
  box-shadow: 0 1px 3px rgba(0,0,0,0.08);
}

.nav-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 72px;
}

.nav-logo {
  font-size: 1.4rem;
  font-weight: 800;
  color: var(--primary);
}
.nav-logo span { color: var(--accent); }

.nav-links {
  display: flex;
  align-items: center;
  gap: 32px;
}

.nav-links a {
  font-weight: 500;
  color: var(--text);
  transition: color 0.2s;
}
.nav-links a:hover, .nav-links a.active { color: var(--primary); }

.nav-cta {
  background: var(--primary);
  color: var(--white) !important;
  padding: 10px 20px;
  border-radius: 8px;
  font-weight: 600;
}
.nav-cta:hover { background: var(--primary-dark) !important; }

.hamburger {
  display: none;
  flex-direction: column;
  gap: 5px;
  cursor: pointer;
  background: none;
  border: none;
  padding: 4px;
}
.hamburger span {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--text);
  transition: all 0.3s;
  border-radius: 2px;
}

/* ===== FOOTER ===== */
.footer {
  background: var(--primary-dark);
  color: rgba(255,255,255,0.8);
  padding: 60px 0 24px;
}

.footer-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  gap: 40px;
  margin-bottom: 48px;
}

.footer-brand .nav-logo { color: var(--white); margin-bottom: 12px; }
.footer-brand p { color: rgba(255,255,255,0.6); font-size: 0.9rem; }

.footer h4 {
  color: var(--white);
  margin-bottom: 16px;
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.footer ul li { margin-bottom: 8px; }
.footer ul li a { color: rgba(255,255,255,0.65); font-size: 0.9rem; transition: color 0.2s; }
.footer ul li a:hover { color: var(--accent); }

.footer-bottom {
  border-top: 1px solid rgba(255,255,255,0.1);
  padding-top: 24px;
  text-align: center;
  font-size: 0.85rem;
  color: rgba(255,255,255,0.4);
}

/* ===== HERO ===== */
.hero {
  background: linear-gradient(135deg, var(--primary) 0%, #2d8a5e 100%);
  color: var(--white);
  padding: 100px 0;
  position: relative;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  inset: 0;
  background: url('https://picsum.photos/1600/900?grayscale') center/cover;
  opacity: 0.1;
}

.hero-content { position: relative; max-width: 720px; }
.hero h1 { color: var(--white); margin-bottom: 20px; }
.hero p { color: rgba(255,255,255,0.85); font-size: 1.2rem; margin-bottom: 40px; }
.hero-buttons { display: flex; gap: 16px; flex-wrap: wrap; }

/* ===== SECTION SPACING ===== */
section { padding: 80px 0; }
.section-header { text-align: center; margin-bottom: 56px; }
.section-header h2 { margin-bottom: 12px; }
.section-header p { max-width: 560px; margin: 0 auto; }

/* ===== STATS ===== */
.stats {
  background: var(--primary);
  color: var(--white);
  padding: 60px 0;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 40px;
  text-align: center;
}

.stat-number {
  font-size: 3rem;
  font-weight: 800;
  color: var(--accent);
  line-height: 1;
}

.stat-label { color: rgba(255,255,255,0.8); margin-top: 8px; }

/* ===== CARDS ===== */
.cards-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.card {
  background: var(--white);
  border-radius: var(--radius);
  padding: 32px;
  box-shadow: var(--shadow);
  transition: transform 0.2s, box-shadow 0.2s;
  border: 1px solid var(--border);
}

.card:hover { transform: translateY(-4px); box-shadow: var(--shadow-lg); }

.card-icon {
  width: 56px;
  height: 56px;
  background: #e8f5ee;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 20px;
  color: var(--primary);
  font-size: 1.5rem;
}

.card h3 { margin-bottom: 10px; color: var(--text); }
.card p { font-size: 0.95rem; margin-bottom: 20px; }
.card a { color: var(--primary); font-weight: 600; font-size: 0.9rem; }
.card a:hover { color: var(--primary-dark); }

/* ===== PROCESS ===== */
.process { background: var(--bg-alt); }

.process-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 40px;
}

.process-step { text-align: center; }

.step-number {
  width: 64px;
  height: 64px;
  background: var(--primary);
  color: var(--white);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  font-weight: 800;
  margin: 0 auto 20px;
}

.process-step h3 { margin-bottom: 8px; }

/* ===== TESTIMONIALS ===== */
.testimonials { background: var(--bg-alt); }

.testimonials-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.testimonial {
  background: var(--white);
  border-radius: var(--radius);
  padding: 28px;
  box-shadow: var(--shadow);
  border-left: 4px solid var(--accent);
}

.testimonial-stars { color: var(--accent); font-size: 1.2rem; margin-bottom: 12px; }
.testimonial p { font-style: italic; margin-bottom: 16px; color: var(--text); }
.testimonial-author { font-weight: 600; font-size: 0.9rem; color: var(--primary); }

/* ===== GUARANTEE ===== */
.guarantee {
  background: var(--primary);
  color: var(--white);
  text-align: center;
}
.guarantee h2 { color: var(--white); margin-bottom: 16px; }
.guarantee p { color: rgba(255,255,255,0.85); max-width: 560px; margin: 0 auto 32px; }

/* ===== CTA SECTION ===== */
.cta-section {
  background: var(--bg-alt);
  text-align: center;
}
.cta-section h2 { margin-bottom: 16px; }
.cta-section p { margin-bottom: 32px; max-width: 480px; margin-left: auto; margin-right: auto; }

/* ===== BREADCRUMB ===== */
.breadcrumb {
  background: var(--bg-alt);
  padding: 16px 0;
  font-size: 0.9rem;
}
.breadcrumb a { color: var(--primary); }
.breadcrumb span { color: var(--text-muted); margin: 0 8px; }

/* ===== PAGE HERO (inner pages) ===== */
.page-hero {
  background: linear-gradient(135deg, var(--primary) 0%, #2d8a5e 100%);
  color: var(--white);
  padding: 64px 0;
}
.page-hero h1 { color: var(--white); margin-bottom: 12px; }
.page-hero p { color: rgba(255,255,255,0.85); font-size: 1.1rem; }

/* ===== SERVICE DETAIL ===== */
.service-content {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 48px;
  align-items: start;
}

.service-image {
  border-radius: var(--radius);
  overflow: hidden;
  margin-bottom: 32px;
}

.service-features {
  background: var(--bg-alt);
  border-radius: var(--radius);
  padding: 28px;
}
.service-features h3 { margin-bottom: 16px; color: var(--primary); }
.service-features li {
  padding: 8px 0;
  border-bottom: 1px solid var(--border);
  padding-left: 24px;
  position: relative;
  color: var(--text);
  font-size: 0.95rem;
}
.service-features li::before {
  content: '✓';
  position: absolute;
  left: 0;
  color: var(--primary);
  font-weight: 700;
}

.price-box {
  background: var(--primary);
  color: var(--white);
  border-radius: var(--radius);
  padding: 28px;
  text-align: center;
  margin-top: 24px;
}
.price-box .price { font-size: 2.5rem; font-weight: 800; color: var(--accent); }
.price-box p { color: rgba(255,255,255,0.8); font-size: 0.9rem; margin-bottom: 20px; }

/* ===== BLOG ===== */
.blog-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 32px;
}

.blog-card {
  background: var(--white);
  border-radius: var(--radius);
  overflow: hidden;
  box-shadow: var(--shadow);
  border: 1px solid var(--border);
  transition: transform 0.2s;
}
.blog-card:hover { transform: translateY(-4px); }

.blog-card-img { height: 200px; overflow: hidden; }
.blog-card-img img { width: 100%; height: 100%; object-fit: cover; }

.blog-card-body { padding: 24px; }
.blog-date { font-size: 0.8rem; color: var(--text-muted); margin-bottom: 8px; }
.blog-card h3 { margin-bottom: 10px; font-size: 1.1rem; }
.blog-card p { font-size: 0.9rem; margin-bottom: 16px; }
.blog-card a.read-more { color: var(--primary); font-weight: 600; font-size: 0.9rem; }

/* ===== ARTICLE ===== */
.article-content {
  max-width: 760px;
  margin: 0 auto;
}
.article-content h2 { font-size: 1.6rem; margin: 40px 0 16px; color: var(--text); }
.article-content p { color: var(--text); line-height: 1.8; margin-bottom: 20px; }
.article-content ul { padding-left: 24px; margin-bottom: 20px; }
.article-content ul li { margin-bottom: 8px; list-style: disc; color: var(--text); }

/* ===== CONTACT ===== */
.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 48px;
}

.contact-info { }
.contact-info h3 { margin-bottom: 24px; }

.contact-item {
  display: flex;
  gap: 16px;
  margin-bottom: 24px;
  align-items: flex-start;
}

.contact-icon {
  width: 44px;
  height: 44px;
  background: #e8f5ee;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--primary);
  font-size: 1.2rem;
  flex-shrink: 0;
}

.contact-item strong { display: block; margin-bottom: 2px; color: var(--text); }
.contact-item span { color: var(--text-muted); font-size: 0.9rem; }

.contact-form { background: var(--bg-alt); border-radius: var(--radius); padding: 36px; }
.contact-form h3 { margin-bottom: 24px; }

.form-group { margin-bottom: 20px; }
.form-group label { display: block; font-weight: 500; margin-bottom: 6px; font-size: 0.9rem; }
.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 12px 16px;
  border: 1px solid var(--border);
  border-radius: 8px;
  font-family: inherit;
  font-size: 1rem;
  transition: border-color 0.2s;
  background: var(--white);
}
.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: var(--primary);
}
.form-group textarea { height: 120px; resize: vertical; }

.map-placeholder {
  background: var(--bg-alt);
  border-radius: var(--radius);
  height: 300px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-muted);
  margin-top: 48px;
  border: 1px solid var(--border);
  font-size: 0.9rem;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 1024px) {
  .footer-grid { grid-template-columns: 1fr 1fr; }
  .service-content { grid-template-columns: 1fr; }
}

@media (max-width: 768px) {
  .nav-links { display: none; flex-direction: column; position: absolute; top: 72px; left: 0; right: 0; background: var(--white); padding: 24px; border-top: 1px solid var(--border); box-shadow: var(--shadow-lg); gap: 20px; }
  .nav-links.open { display: flex; }
  .hamburger { display: flex; }
  .nav { position: sticky; }

  .hero { padding: 64px 0; }
  .hero-buttons { flex-direction: column; }
  .hero-buttons .btn { justify-content: center; }

  section { padding: 56px 0; }

  .stats-grid { grid-template-columns: 1fr; gap: 24px; }
  .cards-grid { grid-template-columns: 1fr; }
  .process-grid { grid-template-columns: 1fr; }
  .testimonials-grid { grid-template-columns: 1fr; }
  .blog-grid { grid-template-columns: 1fr; }
  .contact-grid { grid-template-columns: 1fr; }
  .footer-grid { grid-template-columns: 1fr; }
}
```

- [ ] **Step 2: Commit**

```bash
git add css/style.css
git commit -m "feat: add complete CSS stylesheet"
```

---

## Task 3: JavaScript — main.js

**Files:**
- Create: `js/main.js`

- [ ] **Step 1: Utwórz plik JS**

```js
// js/main.js

// Hamburger menu
const hamburger = document.querySelector('.hamburger');
const navLinks = document.querySelector('.nav-links');

if (hamburger && navLinks) {
  hamburger.addEventListener('click', () => {
    navLinks.classList.toggle('open');
    const isOpen = navLinks.classList.contains('open');
    hamburger.setAttribute('aria-expanded', isOpen);
  });

  document.addEventListener('click', (e) => {
    if (!hamburger.contains(e.target) && !navLinks.contains(e.target)) {
      navLinks.classList.remove('open');
    }
  });
}

// Active nav link
const currentPath = window.location.pathname.split('/').pop() || 'index.html';
document.querySelectorAll('.nav-links a').forEach(link => {
  const linkPath = link.getAttribute('href').split('/').pop();
  if (linkPath === currentPath) link.classList.add('active');
});
```

- [ ] **Step 2: Commit**

```bash
git add js/main.js
git commit -m "feat: add hamburger menu JS"
```

---

## Task 4: Nawigacja i Footer — snippety HTML

Oba fragmenty są kopiowane do każdej strony. Poniżej kanoniczne wersje.

**Nawigacja (wklej zaraz po `<body>`):**

```html
<nav class="nav">
  <div class="container nav-inner">
    <a href="/index.html" class="nav-logo">Czysta <span>Kanapa</span></a>
    <ul class="nav-links" id="nav-links">
      <li><a href="/index.html">Strona główna</a></li>
      <li><a href="/oferta.html">Oferta</a></li>
      <li><a href="/blog.html">Blog</a></li>
      <li><a href="/kontakt.html">Kontakt</a></li>
      <li><a href="tel:+48500123456" class="nav-cta">📞 Zadzwoń</a></li>
    </ul>
    <button class="hamburger" aria-label="Menu" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>
  </div>
</nav>
```

**Footer (wklej przed `</body>`):**

```html
<footer class="footer">
  <div class="container">
    <div class="footer-grid">
      <div class="footer-brand">
        <div class="nav-logo">Czysta <span style="color:var(--accent)">Kanapa</span></div>
        <p>Profesjonalne czyszczenie tapicerki meblowej i samochodowej w Warszawie i okolicach. Ponad 18 lat doświadczenia.</p>
      </div>
      <div>
        <h4>Usługi</h4>
        <ul>
          <li><a href="/oferta/tapicerka-meblowa.html">Tapicerka meblowa</a></li>
          <li><a href="/oferta/tapicerka-samochodowa.html">Tapicerka samochodowa</a></li>
          <li><a href="/oferta/materace.html">Materace</a></li>
          <li><a href="/oferta/dywany.html">Dywany</a></li>
          <li><a href="/oferta/wykladziny.html">Wykładziny</a></li>
          <li><a href="/oferta/wozki-dzieciece.html">Wózki dziecięce</a></li>
        </ul>
      </div>
      <div>
        <h4>Firma</h4>
        <ul>
          <li><a href="/blog.html">Blog</a></li>
          <li><a href="/kontakt.html">Kontakt</a></li>
        </ul>
      </div>
      <div>
        <h4>Kontakt</h4>
        <ul>
          <li><a href="tel:+48500123456">+48 500 123 456</a></li>
          <li><a href="mailto:kontakt@czysta-kanapa.pl">kontakt@czysta-kanapa.pl</a></li>
          <li><a href="#">Warszawa i okolice</a></li>
          <li><a href="#">Pn–Pt 8:00–18:00</a></li>
          <li><a href="#">Sb 9:00–14:00</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <p>© 2026 Czysta Kanapa. Wszystkie prawa zastrzeżone.</p>
    </div>
  </div>
</footer>
<script src="/js/main.js"></script>
```

> **Uwaga dla podstron:** ścieżki `/css/style.css` i `/js/main.js` są absolutne (zaczynają się od `/`) — działają na Vercel. Linki nawigacji też absolutne.

---

## Task 5: Strona Główna — index.html

**Files:**
- Create: `index.html`

- [ ] **Step 1: Utwórz index.html**

```html
<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Czysta Kanapa — Profesjonalne Czyszczenie Tapicerki Warszawa</title>
  <meta name="description" content="Profesjonalne czyszczenie tapicerki meblowej i samochodowej w Warszawie. 18 lat doświadczenia. Zadzwoń i umów wizytę!">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="/css/style.css">
</head>
<body>

<!-- NAV -->
<nav class="nav">
  <div class="container nav-inner">
    <a href="/index.html" class="nav-logo">Czysta <span>Kanapa</span></a>
    <ul class="nav-links" id="nav-links">
      <li><a href="/index.html" class="active">Strona główna</a></li>
      <li><a href="/oferta.html">Oferta</a></li>
      <li><a href="/blog.html">Blog</a></li>
      <li><a href="/kontakt.html">Kontakt</a></li>
      <li><a href="tel:+48500123456" class="nav-cta">📞 Zadzwoń</a></li>
    </ul>
    <button class="hamburger" aria-label="Menu" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>
  </div>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="container">
    <div class="hero-content">
      <p class="section-label">Warszawa i okolice · 18 lat doświadczenia</p>
      <h1>Twoja kanapa zasługuje na świeży start</h1>
      <p>Profesjonalne czyszczenie tapicerki meblowej, samochodowej i materacy. Wyjeżdżamy do Ciebie — bez wychodzenia z domu.</p>
      <div class="hero-buttons">
        <a href="tel:+48500123456" class="btn btn-primary">📞 Zadzwoń: +48 500 123 456</a>
        <a href="/oferta.html" class="btn btn-outline">Zobacz ofertę →</a>
      </div>
    </div>
  </div>
</section>

<!-- STATS -->
<section class="stats">
  <div class="container">
    <div class="stats-grid">
      <div>
        <div class="stat-number">18</div>
        <div class="stat-label">lat doświadczenia</div>
      </div>
      <div>
        <div class="stat-number">5000+</div>
        <div class="stat-label">zadowolonych klientów</div>
      </div>
      <div>
        <div class="stat-number">100%</div>
        <div class="stat-label">gwarancja satysfakcji</div>
      </div>
    </div>
  </div>
</section>

<!-- PROBLEM/SOLUTION -->
<section>
  <div class="container">
    <div class="section-header">
      <p class="section-label">Dlaczego my?</p>
      <h2>Plamy, alergeny, nieprzyjemny zapach?</h2>
      <p>Wiemy, jak trudno pozbyć się skutecznie zabrudzeń z tapicerki. Nieodpowiednie środki mogą uszkodzić materiał lub tylko zamaskować problem. Nasi specjaliści używają profesjonalnych urządzeń i certyfikowanych środków bezpiecznych dla dzieci i zwierząt.</p>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section style="background: var(--bg-alt)">
  <div class="container">
    <div class="section-header">
      <p class="section-label">Co czyścimy</p>
      <h2>Nasze usługi</h2>
      <p>Zajmujemy się kompleksowym czyszczeniem wszystkich rodzajów tapicerki i tekstyliów domowych.</p>
    </div>
    <div class="cards-grid">
      <div class="card">
        <div class="card-icon">🛋️</div>
        <h3>Tapicerka meblowa</h3>
        <p>Kanapy, sofy, fotele, krzesła, pufy — przywracamy im świeży wygląd i zapach.</p>
        <a href="/oferta/tapicerka-meblowa.html">Dowiedz się więcej →</a>
      </div>
      <div class="card">
        <div class="card-icon">🚗</div>
        <h3>Tapicerka samochodowa</h3>
        <p>Fotele, podsufitka, dywaniki, bagażnik — kompletne czyszczenie wnętrza pojazdu.</p>
        <a href="/oferta/tapicerka-samochodowa.html">Dowiedz się więcej →</a>
      </div>
      <div class="card">
        <div class="card-icon">🛏️</div>
        <h3>Materace sypialniane</h3>
        <p>Usuwamy plamy, roztocza i nieprzyjemne zapachy. Śpij zdrowo i czysto.</p>
        <a href="/oferta/materace.html">Dowiedz się więcej →</a>
      </div>
      <div class="card">
        <div class="card-icon">🏠</div>
        <h3>Pranie dywanów</h3>
        <p>Wieloetapowe pranie dywanów w pralni — efekty, których nie osiągniesz w domu.</p>
        <a href="/oferta/dywany.html">Dowiedz się więcej →</a>
      </div>
      <div class="card">
        <div class="card-icon">🧹</div>
        <h3>Wykładziny dywanowe</h3>
        <p>Czyszczenie wykładzin w domu i obiektach komercyjnych bez demontażu.</p>
        <a href="/oferta/wykladziny.html">Dowiedz się więcej →</a>
      </div>
      <div class="card">
        <div class="card-icon">👶</div>
        <h3>Wózki dziecięce</h3>
        <p>Bezpieczne, gruntowne czyszczenie wózków — środkami przebadanymi dla niemowląt.</p>
        <a href="/oferta/wozki-dzieciece.html">Dowiedz się więcej →</a>
      </div>
    </div>
  </div>
</section>

<!-- PROCESS -->
<section class="process">
  <div class="container">
    <div class="section-header">
      <p class="section-label">Jak działamy</p>
      <h2>Proste jak 1, 2, 3</h2>
    </div>
    <div class="process-grid">
      <div class="process-step">
        <div class="step-number">1</div>
        <h3>Zadzwoń lub napisz</h3>
        <p>Opisz problem — wycenimy bezpłatnie. Umawiamy termin w dogodnym dla Ciebie czasie.</p>
      </div>
      <div class="process-step">
        <div class="step-number">2</div>
        <h3>Przyjeżdżamy do Ciebie</h3>
        <p>Nasz specjalista przyjeżdża ze sprzętem. Pracujemy u Ciebie w domu — bez transportu mebli.</p>
      </div>
      <div class="process-step">
        <div class="step-number">3</div>
        <h3>Efekt WOW</h3>
        <p>Tapicerka wygląda jak nowa. Płacisz dopiero po wykonaniu usługi i pełnej satysfakcji.</p>
      </div>
    </div>
  </div>
</section>

<!-- TESTIMONIALS -->
<section class="testimonials">
  <div class="container">
    <div class="section-header">
      <p class="section-label">Opinie klientów</p>
      <h2>Co mówią o nas klienci</h2>
    </div>
    <div class="testimonials-grid">
      <div class="testimonial">
        <div class="testimonial-stars">★★★★★</div>
        <p>"Kanapa wyglądała jak nowa po zaledwie 2 godzinach. Pan Marek był bardzo profesjonalny i punktualny. Polecam!"</p>
        <div class="testimonial-author">Anna K. — Warszawa, Mokotów</div>
      </div>
      <div class="testimonial">
        <div class="testimonial-stars">★★★★★</div>
        <p>"Myślałam, że plama z wina na kremowej sofie to koniec. Czysta Kanapa zrobiła cuda — śladu nie ma!"</p>
        <div class="testimonial-author">Monika W. — Warszawa, Żoliborz</div>
      </div>
      <div class="testimonial">
        <div class="testimonial-stars">★★★★★</div>
        <p>"Fotel samochodowy wyglądał fatalnie po 5 latach. Teraz znowu pachnie jak nowy. Cena uczciwa, robota solidna."</p>
        <div class="testimonial-author">Krzysztof T. — Pruszków</div>
      </div>
    </div>
  </div>
</section>

<!-- GUARANTEE -->
<section class="guarantee">
  <div class="container">
    <p class="section-label" style="color: var(--accent)">Bez ryzyka</p>
    <h2>100% Gwarancja Satysfakcji</h2>
    <p>Jeśli nie będziesz zadowolony z efektów czyszczenia — wracamy i poprawiamy bezpłatnie. Twoje zadowolenie jest dla nas priorytetem.</p>
    <a href="tel:+48500123456" class="btn btn-primary">Zadzwoń i umów wizytę</a>
  </div>
</section>

<!-- CTA -->
<section class="cta-section">
  <div class="container">
    <p class="section-label">Gotowy na zmianę?</p>
    <h2>Umów bezpłatną wycenę już dziś</h2>
    <p>Działamy w Warszawie i okolicach. Zadzwoń lub napisz — odpowiadamy w ciągu godziny.</p>
    <div style="display:flex; gap:16px; justify-content:center; flex-wrap:wrap;">
      <a href="tel:+48500123456" class="btn btn-green">📞 +48 500 123 456</a>
      <a href="/kontakt.html" class="btn btn-outline" style="color:var(--primary); border-color: var(--primary);">Formularz kontaktowy</a>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer class="footer">
  <div class="container">
    <div class="footer-grid">
      <div class="footer-brand">
        <div class="nav-logo">Czysta <span style="color:var(--accent)">Kanapa</span></div>
        <p>Profesjonalne czyszczenie tapicerki meblowej i samochodowej w Warszawie i okolicach. Ponad 18 lat doświadczenia.</p>
      </div>
      <div>
        <h4>Usługi</h4>
        <ul>
          <li><a href="/oferta/tapicerka-meblowa.html">Tapicerka meblowa</a></li>
          <li><a href="/oferta/tapicerka-samochodowa.html">Tapicerka samochodowa</a></li>
          <li><a href="/oferta/materace.html">Materace</a></li>
          <li><a href="/oferta/dywany.html">Dywany</a></li>
          <li><a href="/oferta/wykladziny.html">Wykładziny</a></li>
          <li><a href="/oferta/wozki-dzieciece.html">Wózki dziecięce</a></li>
        </ul>
      </div>
      <div>
        <h4>Firma</h4>
        <ul>
          <li><a href="/blog.html">Blog</a></li>
          <li><a href="/kontakt.html">Kontakt</a></li>
        </ul>
      </div>
      <div>
        <h4>Kontakt</h4>
        <ul>
          <li><a href="tel:+48500123456">+48 500 123 456</a></li>
          <li><a href="mailto:kontakt@czysta-kanapa.pl">kontakt@czysta-kanapa.pl</a></li>
          <li>Warszawa i okolice</li>
          <li>Pn–Pt 8:00–18:00</li>
          <li>Sb 9:00–14:00</li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <p>© 2026 Czysta Kanapa. Wszystkie prawa zastrzeżone.</p>
    </div>
  </div>
</footer>
<script src="/js/main.js"></script>
</body>
</html>
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "feat: add homepage"
```

---

## Task 6: Strona Oferta — oferta.html

**Files:**
- Create: `oferta.html`

- [ ] **Step 1: Utwórz oferta.html**

Użyj tej samej struktury `<head>`, nawigacji i footera co w `index.html`. Zmień tylko `<title>` i zawartość główną:

```html
<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Oferta — Czysta Kanapa</title>
  <meta name="description" content="Czyszczenie tapicerki meblowej, samochodowej, materacy, dywanów i wykładzin. Sprawdź naszą pełną ofertę.">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="/css/style.css">
</head>
<body>

[NAWIGACJA — skopiuj z Task 4, usuń class="active" z "Strona główna", dodaj do "Oferta"]

<!-- PAGE HERO -->
<section class="page-hero">
  <div class="container">
    <p class="section-label" style="color:var(--accent)">Co oferujemy</p>
    <h1>Nasze Usługi</h1>
    <p>6 specjalizacji czyszczenia — wszystko czego potrzebujesz pod jednym dachem.</p>
  </div>
</section>

<!-- SERVICES GRID -->
<section>
  <div class="container">
    <div class="cards-grid">
      <div class="card">
        <img src="https://picsum.photos/400/250?random=1" alt="Tapicerka meblowa" style="border-radius:8px; margin-bottom:20px; width:100%; height:180px; object-fit:cover;">
        <div class="card-icon">🛋️</div>
        <h3>Tapicerka meblowa</h3>
        <p>Kanapy, sofy, wersalki, fotele, krzesła, pufy. Czyszczenie na sucho i metodą ekstrakcji.</p>
        <p style="color:var(--primary); font-weight:600; margin-top:12px;">od 149 zł</p>
        <a href="/oferta/tapicerka-meblowa.html" class="btn btn-green" style="margin-top:16px; width:100%; justify-content:center;">Dowiedz się więcej</a>
      </div>
      <div class="card">
        <img src="https://picsum.photos/400/250?random=2" alt="Tapicerka samochodowa" style="border-radius:8px; margin-bottom:20px; width:100%; height:180px; object-fit:cover;">
        <div class="card-icon">🚗</div>
        <h3>Tapicerka samochodowa</h3>
        <p>Fotele, drzwi, podsufitka, bagażnik, dywaniki. Osobowe i dostawcze.</p>
        <p style="color:var(--primary); font-weight:600; margin-top:12px;">od 199 zł</p>
        <a href="/oferta/tapicerka-samochodowa.html" class="btn btn-green" style="margin-top:16px; width:100%; justify-content:center;">Dowiedz się więcej</a>
      </div>
      <div class="card">
        <img src="https://picsum.photos/400/250?random=3" alt="Materace" style="border-radius:8px; margin-bottom:20px; width:100%; height:180px; object-fit:cover;">
        <div class="card-icon">🛏️</div>
        <h3>Materace sypialniane</h3>
        <p>Usuwanie plam, roztoczy i nieprzyjemnych zapachów. Bezpieczne dla alergików.</p>
        <p style="color:var(--primary); font-weight:600; margin-top:12px;">od 129 zł</p>
        <a href="/oferta/materace.html" class="btn btn-green" style="margin-top:16px; width:100%; justify-content:center;">Dowiedz się więcej</a>
      </div>
      <div class="card">
        <img src="https://picsum.photos/400/250?random=4" alt="Dywany" style="border-radius:8px; margin-bottom:20px; width:100%; height:180px; object-fit:cover;">
        <div class="card-icon">🏠</div>
        <h3>Pranie dywanów</h3>
        <p>Wieloetapowe pranie w pralni. Transport w obie strony. Każdy rozmiar i materiał.</p>
        <p style="color:var(--primary); font-weight:600; margin-top:12px;">od 15 zł/m²</p>
        <a href="/oferta/dywany.html" class="btn btn-green" style="margin-top:16px; width:100%; justify-content:center;">Dowiedz się więcej</a>
      </div>
      <div class="card">
        <img src="https://picsum.photos/400/250?random=5" alt="Wykładziny" style="border-radius:8px; margin-bottom:20px; width:100%; height:180px; object-fit:cover;">
        <div class="card-icon">🧹</div>
        <h3>Wykładziny dywanowe</h3>
        <p>Czyszczenie w miejscu bez demontażu. Domy, biura, hotele, restauracje.</p>
        <p style="color:var(--primary); font-weight:600; margin-top:12px;">od 12 zł/m²</p>
        <a href="/oferta/wykladziny.html" class="btn btn-green" style="margin-top:16px; width:100%; justify-content:center;">Dowiedz się więcej</a>
      </div>
      <div class="card">
        <img src="https://picsum.photos/400/250?random=6" alt="Wózki dziecięce" style="border-radius:8px; margin-bottom:20px; width:100%; height:180px; object-fit:cover;">
        <div class="card-icon">👶</div>
        <h3>Wózki dziecięce</h3>
        <p>Specjalistyczne czyszczenie środkami certyfikowanymi dla niemowląt. Transport do nas.</p>
        <p style="color:var(--primary); font-weight:600; margin-top:12px;">od 99 zł</p>
        <a href="/oferta/wozki-dzieciece.html" class="btn btn-green" style="margin-top:16px; width:100%; justify-content:center;">Dowiedz się więcej</a>
      </div>
    </div>
  </div>
</section>

[CTA SECTION + FOOTER — skopiuj z index.html]
```

- [ ] **Step 2: Commit**

```bash
git add oferta.html
git commit -m "feat: add offer overview page"
```

---

## Task 7: 6 Podstron Oferty

**Files:**
- Create: `oferta/tapicerka-meblowa.html`, `oferta/tapicerka-samochodowa.html`, `oferta/materace.html`, `oferta/dywany.html`, `oferta/wykladziny.html`, `oferta/wozki-dzieciece.html`

Każda podstrona ma identyczną strukturę. Poniżej szablon i dane dla każdej z 6 stron.

**Szablon podstrony usługi:**

```html
<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{{TYTUL}} — Czysta Kanapa</title>
  <meta name="description" content="{{OPIS_META}}">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="/css/style.css">
</head>
<body>

[NAWIGACJA z Task 4 — active class na "Oferta"]

<!-- BREADCRUMB -->
<div class="breadcrumb">
  <div class="container">
    <a href="/index.html">Strona główna</a>
    <span>›</span>
    <a href="/oferta.html">Oferta</a>
    <span>›</span>
    {{TYTUL}}
  </div>
</div>

<!-- PAGE HERO -->
<section class="page-hero">
  <div class="container">
    <p class="section-label" style="color:var(--accent)">Nasza usługa</p>
    <h1>{{TYTUL}}</h1>
    <p>{{PODTYTUL}}</p>
  </div>
</section>

<!-- CONTENT -->
<section>
  <div class="container">
    <div class="service-content">
      <div>
        <div class="service-image">
          <img src="https://picsum.photos/800/400?random={{IMG_ID}}" alt="{{TYTUL}}">
        </div>
        <h2 style="margin-bottom:16px;">{{H2}}</h2>
        <p style="margin-bottom:16px; color:var(--text);">{{P1}}</p>
        <p style="margin-bottom:16px; color:var(--text);">{{P2}}</p>
        <p style="color:var(--text);">{{P3}}</p>
      </div>
      <div>
        <div class="service-features">
          <h3>Co wliczamy w usługę:</h3>
          <ul>
            {{LISTA_LI}}
          </ul>
        </div>
        <div class="price-box">
          <p>Cena orientacyjna</p>
          <div class="price">{{CENA}}</div>
          <p>Dokładna wycena po oględzinach</p>
          <a href="tel:+48500123456" class="btn btn-primary" style="width:100%; justify-content:center; margin-top:16px;">📞 Zadzwoń po wycenę</a>
          <a href="/kontakt.html" class="btn btn-outline" style="width:100%; justify-content:center; margin-top:12px;">Formularz kontaktowy</a>
        </div>
      </div>
    </div>
  </div>
</section>

[CTA SECTION + FOOTER z index.html]

</body>
</html>
```

**Dane dla każdej strony:**

### oferta/tapicerka-meblowa.html
- TYTUL: Czyszczenie Tapicerki Meblowej
- PODTYTUL: Kanapy, sofy, fotele, krzesła — przywracamy im świeży wygląd i zapach
- IMG_ID: 10
- H2: Dlaczego warto oczyścić tapicerkę?
- P1: Tapicerka meblowa jest jedną z najczęściej dotykanych powierzchni w domu. Zbierają się na niej kurz, roztocza, pot, plamy z jedzenia i inne zanieczyszczenia. Regularne czyszczenie wydłuża żywotność mebli i poprawia higienę w domu.
- P2: Używamy profesjonalnych urządzeń ekstrakcyjnych i środków czyszczących certyfikowanych jako bezpieczne dla dzieci i zwierząt. Czyścimy tkaniny naturalne i syntetyczne, skórę i eko-skórę.
- P3: Czas schnięcia tapicerki po czyszczeniu wynosi 2–4 godziny. Pracujemy u Ciebie w domu — bez konieczności transportu mebli.
- LISTA_LI: `<li>Ocena rodzaju materiału</li><li>Odkurzanie tapicerki</li><li>Czyszczenie wstępne plam</li><li>Mycie metodą ekstrakcji</li><li>Dezynfekcja i odświeżanie</li><li>Sprawdzenie efektu</li>`
- CENA: od 149 zł

### oferta/tapicerka-samochodowa.html
- TYTUL: Czyszczenie Tapicerki Samochodowej
- PODTYTUL: Kompleksowe czyszczenie wnętrza pojazdu — fotele, drzwi, podsufitka, bagażnik
- IMG_ID: 20
- H2: Samochód czysty jak nowy
- P1: Wnętrze samochodu to wyjątkowo trudne środowisko do czyszczenia — wiele zakątków, różne materiały, często głęboko osadzone zabrudzenia. Nasi specjaliści mają doświadczenie z każdym typem tapicerki samochodowej.
- P2: Czyścimy fotele materiałowe i skórzane, podsufitki, panele drzwi, konsole, dywanki i bagażnik. Usuwamy zapachy (papierosy, zwierzęta, jedzenie), plamy i zabrudzenia.
- P3: Obsługujemy pojazdy osobowe, dostawcze i SUV-y. Cena zależy od wielkości i stopnia zabrudzenia wnętrza.
- LISTA_LI: `<li>Odkurzanie całego wnętrza</li><li>Czyszczenie foteli i oparć</li><li>Czyszczenie paneli drzwi</li><li>Czyszczenie podsufitki</li><li>Czyszczenie bagażnika</li><li>Dezynfekcja i odświeżanie</li>`
- CENA: od 199 zł

### oferta/materace.html
- TYTUL: Czyszczenie Materacy Sypialnianych
- PODTYTUL: Zdrowy sen zaczyna się od czystego materaca — usuwamy plamy, roztocza i alergeny
- IMG_ID: 30
- H2: Czy wiesz co śpi razem z Tobą?
- P1: Statystyczny materac po kilku latach użytkowania zawiera miliony roztoczy i ich odchodów. To główna przyczyna alergii, astmy i problemów ze snem. Regularne czyszczenie to inwestycja w zdrowie całej rodziny.
- P2: Używamy specjalistycznych urządzeń UV i ekstrakcyjnych, które skutecznie usuwają roztocza, alergeny, plamy i nieprzyjemne zapachy. Czyścimy materace lateksowe, piankowe i sprężynowe.
- P3: Zabieg trwa około 1–2 godziny. Materac można używać po 3–4 godzinach schnięcia. Zalecamy czyszczenie przynajmniej raz na rok.
- LISTA_LI: `<li>Odkurzanie z filtrem HEPA</li><li>Naświetlanie UV (dezynfekcja)</li><li>Czyszczenie plam</li><li>Mycie ekstrakcyjne</li><li>Odświeżanie i neutralizacja zapachów</li><li>Dwustronne czyszczenie</li>`
- CENA: od 129 zł

### oferta/dywany.html
- TYTUL: Pranie Dywanów
- PODTYTUL: Profesjonalne pranie dywanów w pralni — efekty nieosiągalne w domu
- IMG_ID: 40
- H2: Prawdziwe pranie, nie tylko odświeżanie
- P1: Domowe środki i odkurzacze tylko powierzchownie oczyszczają dywan. Prawdziwe pranie głęboko usuwa zanieczyszczenia, które osiadły przy korzeniach włókien przez lata. Efekt jest nieporównywalny.
- P2: Odbieramy dywan od Ciebie, pierzemy go w naszej pralni w wieloetapowym procesie czyszczenia, a następnie dostarczamy z powrotem. Czyścimy dywany wełniane, syntetyczne, perskie i orientalne.
- P3: Czas realizacji to zazwyczaj 3–5 dni roboczych. Transport jest wliczony w cenę dla Warszawy i okolic.
- LISTA_LI: `<li>Odbiór dywanu od klienta</li><li>Ocena materiału i zabrudzeń</li><li>Wstępne odpluskwianie</li><li>Pranie metodą strumieniową</li><li>Płukanie i odwirowanie</li><li>Suszenie w kontrolowanej temperaturze</li><li>Dostawa do klienta</li>`
- CENA: od 15 zł/m²

### oferta/wykladziny.html
- TYTUL: Czyszczenie Wykładzin Dywanowych
- PODTYTUL: Czyszczenie w miejscu bez demontażu — domy prywatne i obiekty komercyjne
- IMG_ID: 50
- H2: Wykładzina jak po wyjęciu ze sklepu
- P1: Wykładziny dywanowe w domach i biurach zbierają ogromne ilości kurzu, bakterii i alergenów. Nasze urządzenia ekstrakcyjne oczyszczają włókna w głębi, bez konieczności zrywania wykładziny z podłogi.
- P2: Obsługujemy domy prywatne, biura, hotele, restauracje i inne obiekty komercyjne. Pracujemy w godzinach dopasowanych do Twoich potrzeb — możemy przyjść wieczorem lub w weekend.
- P3: Czas schnięcia wykładziny po czyszczeniu wynosi 2–4 godziny przy dobrej wentylacji. Możemy przyspieszyć ten proces używając profesjonalnych dmuchaw.
- LISTA_LI: `<li>Odkurzanie wstępne</li><li>Nakładanie środka czyszczącego</li><li>Mycie ekstrakcyjne</li><li>Czyszczenie trudnych plam</li><li>Dezynfekcja</li><li>Przyspieszanie schnięcia</li>`
- CENA: od 12 zł/m²

### oferta/wozki-dzieciece.html
- TYTUL: Czyszczenie Wózków Dziecięcych
- PODTYTUL: Bezpieczne czyszczenie środkami certyfikowanymi dla niemowląt
- IMG_ID: 60
- H2: Bezpieczeństwo Twojego dziecka
- P1: Wózek dziecięcy to środowisko, w którym Twoje dziecko spędza wiele godzin dziennie. Zbiera się w nim jedzenie, kurz, bakterie i alergeny. Standardowe środki czyszczące mogą być szkodliwe — my używamy tylko produktów certyfikowanych dla niemowląt.
- P2: Demontujemy siedzisko, budkę i wszystkie zdejmowane elementy. Czyścimy każdą część osobno, w tym trudno dostępne miejsca w stelażu. Po czyszczeniu montujemy wózek z powrotem.
- P3: Prosimy o przywiezienie wózka do naszego punktu lub możemy zorganizować odbiór. Czas realizacji to zazwyczaj 1 dzień roboczy.
- LISTA_LI: `<li>Demontaż elementów tapicerki</li><li>Pranie tkanin w pralce (do 30°C)</li><li>Czyszczenie stelaża</li><li>Czyszczenie koszyka i budki</li><li>Montaż po czyszczeniu</li><li>Certyfikowane środki dla niemowląt</li>`
- CENA: od 99 zł

- [ ] **Step 2: Utwórz każdy z 6 plików** używając szablonu z Step 1, podstawiając dane z tabeli powyżej.

- [ ] **Step 3: Commit**

```bash
git add oferta/
git commit -m "feat: add 6 service subpages"
```

---

## Task 8: Blog — blog.html i 3 artykuły

**Files:**
- Create: `blog.html`, `blog/jak-czyscic-kanape.html`, `blog/czyszczenie-materaca.html`, `blog/dywany-w-domu.html`

- [ ] **Step 1: Utwórz blog.html**

```html
<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Blog — Czysta Kanapa</title>
  <meta name="description" content="Porady dotyczące czyszczenia tapicerki, dywanów i materacy. Sprawdź nasze artykuły.">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="/css/style.css">
</head>
<body>

[NAWIGACJA — active na "Blog"]

<section class="page-hero">
  <div class="container">
    <p class="section-label" style="color:var(--accent)">Wiedza i porady</p>
    <h1>Blog</h1>
    <p>Praktyczne wskazówki dotyczące czyszczenia i pielęgnacji tapicerki.</p>
  </div>
</section>

<section>
  <div class="container">
    <div class="blog-grid">
      <div class="blog-card">
        <div class="blog-card-img">
          <img src="https://picsum.photos/600/400?random=71" alt="Jak czyścić kanapę">
        </div>
        <div class="blog-card-body">
          <div class="blog-date">15 kwietnia 2026</div>
          <h3>Jak samodzielnie czyścić kanapę? 5 błędów których unikaj</h3>
          <p>Domowe metody czyszczenia kanapy mogą wyrządzić więcej szkody niż pożytku. Sprawdź co robić, a czego absolutnie unikać.</p>
          <a href="/blog/jak-czyscic-kanape.html" class="read-more">Czytaj więcej →</a>
        </div>
      </div>
      <div class="blog-card">
        <div class="blog-card-img">
          <img src="https://picsum.photos/600/400?random=72" alt="Czyszczenie materaca">
        </div>
        <div class="blog-card-body">
          <div class="blog-date">8 kwietnia 2026</div>
          <h3>Kiedy wyczyścić materac? Objawy których nie ignoruj</h3>
          <p>Większość ludzi nigdy nie czyści materaca. To błąd który może kosztować Twoje zdrowie. Sprawdź kiedy czas na profesjonalne czyszczenie.</p>
          <a href="/blog/czyszczenie-materaca.html" class="read-more">Czytaj więcej →</a>
        </div>
      </div>
      <div class="blog-card">
        <div class="blog-card-img">
          <img src="https://picsum.photos/600/400?random=73" alt="Dywany w domu">
        </div>
        <div class="blog-card-body">
          <div class="blog-date">1 kwietnia 2026</div>
          <h3>Dywan w domu z dziećmi i zwierzętami — jak dbać?</h3>
          <p>Dywan i małe dzieci to wyzwanie. Plamy, zapachy, alergeny — dowiedz się jak skutecznie dbać o dywan i kiedy oddać go do pralni.</p>
          <a href="/blog/dywany-w-domu.html" class="read-more">Czytaj więcej →</a>
        </div>
      </div>
    </div>
  </div>
</section>

[CTA SECTION + FOOTER z index.html]
</body>
</html>
```

- [ ] **Step 2: Utwórz blog/jak-czyscic-kanape.html**

```html
<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Jak czyścić kanapę? 5 błędów których unikaj — Czysta Kanapa Blog</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="/css/style.css">
</head>
<body>

[NAWIGACJA — active na "Blog"]

<div class="breadcrumb">
  <div class="container">
    <a href="/index.html">Strona główna</a>
    <span>›</span>
    <a href="/blog.html">Blog</a>
    <span>›</span>
    Jak czyścić kanapę?
  </div>
</div>

<section>
  <div class="container">
    <div class="article-content">
      <p class="blog-date" style="margin-bottom:12px;">15 kwietnia 2026</p>
      <h1 style="font-size:clamp(1.8rem,4vw,2.8rem); margin-bottom:24px;">Jak samodzielnie czyścić kanapę? 5 błędów których unikaj</h1>
      <img src="https://picsum.photos/800/400?random=71" alt="Czyszczenie kanapy" style="border-radius:12px; width:100%; margin-bottom:32px;">

      <h2>Dlaczego kanapa wymaga regularnego czyszczenia?</h2>
      <p>Kanapa to jeden z najczęściej używanych mebli w domu. Siedzisz na niej codziennie, jesz, odpoczywasz, a nierzadko śpisz. Przez to gromadzi się w niej kurz, pot, sebum, okruchy jedzenia i inne zanieczyszczenia. Tapicerka może wyglądać czysto, podczas gdy w jej głębi żyją miliony roztoczy.</p>

      <h2>5 błędów które niszczą tapicerkę</h2>
      <ul>
        <li><strong>Zbyt dużo wody.</strong> Nadmierne moczenie tapicerki powoduje rozwój pleśni i grzybów w głębi pianki. Zawsze używaj minimalnej ilości płynu.</li>
        <li><strong>Szorstkie szczotki.</strong> Agresywne szczotkowanie niszczy włókna materiału i powoduje mechacenie. Używaj miękkich szczotek lub ściereczek z mikrofibry.</li>
        <li><strong>Nieodpowiednie środki.</strong> Wybielacze, ocet w dużych stężeniach i płyny do naczyń mogą odbarwić lub zniszczyć tapicerkę. Zawsze testuj na ukrytym fragmencie.</li>
        <li><strong>Rozcieranie plam.</strong> Rozcieranie wpycha plamę głębiej w włókna. Zawsze usuwaj plamy delikatnym ruchem od zewnątrz do środka.</li>
        <li><strong>Ignorowanie etykiety.</strong> Każda tapicerka ma etykietę z kodem czyszczenia: W (woda), S (rozpuszczalnik), SW (oba), X (tylko odkurzanie). Ignorowanie kodu może zniszczyć materiał.</li>
      </ul>

      <h2>Kiedy zamiast samodzielnie — wezwij profesjonalistów?</h2>
      <p>Samodzielne czyszczenie ma swoje granice. Jeśli masz do czynienia z głęboko osadzonymi plamami, silnym zapachem, albo po prostu nie chcesz ryzykować uszkodzenia kosztownych mebli — zdecydowanie warto skorzystać z usług profesjonalnych. Dysponujemy sprzętem ekstrakcyjnym, który skutecznie czyści tapicerkę bez ryzyka jej uszkodzenia.</p>

      <p>Masz pytania lub chcesz umówić czyszczenie? Zadzwoń: <strong><a href="tel:+48500123456" style="color:var(--primary)">+48 500 123 456</a></strong></p>
    </div>
  </div>
</section>

[CTA SECTION + FOOTER z index.html]
</body>
</html>
```

- [ ] **Step 3: Utwórz blog/czyszczenie-materaca.html**

Struktura identyczna jak artykuł powyżej. Dane:
- Tytuł: Kiedy wyczyścić materac? Objawy których nie ignoruj
- Data: 8 kwietnia 2026
- Img random: 72
- H2 sekcje: "Czego nie widać gołym okiem", "5 sygnałów że materac wymaga czyszczenia", "Jak często czyścić materac?"
- Treść: 3–4 akapity o roztoczach, alergiach, plamach, zapachu potu, zaleceniu czyszczenia co 12 miesięcy

- [ ] **Step 4: Utwórz blog/dywany-w-domu.html**

Struktura identyczna. Dane:
- Tytuł: Dywan w domu z dziećmi i zwierzętami — jak dbać?
- Data: 1 kwietnia 2026
- Img random: 73
- H2 sekcje: "Dywan i małe dzieci — wyzwanie", "Jak usunąć zapachy ze zwierząt?", "Kiedy oddać dywan do pralni?"
- Treść: 3–4 akapity o bezpiecznych środkach, regularnym odkurzaniu, praniu profesjonalnym raz w roku

- [ ] **Step 5: Commit**

```bash
git add blog.html blog/
git commit -m "feat: add blog and 3 articles"
```

---

## Task 9: Strona Kontakt — kontakt.html

**Files:**
- Create: `kontakt.html`

- [ ] **Step 1: Utwórz kontakt.html**

```html
<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Kontakt — Czysta Kanapa Warszawa</title>
  <meta name="description" content="Skontaktuj się z nami. Telefon, email, formularz kontaktowy. Działamy w Warszawie i okolicach.">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="/css/style.css">
</head>
<body>

[NAWIGACJA — active na "Kontakt"]

<section class="page-hero">
  <div class="container">
    <p class="section-label" style="color:var(--accent)">Jesteśmy do Twojej dyspozycji</p>
    <h1>Kontakt</h1>
    <p>Zadzwoń, napisz lub wyślij formularz — odpowiadamy w ciągu godziny.</p>
  </div>
</section>

<section>
  <div class="container">
    <div class="contact-grid">
      <div class="contact-info">
        <h3>Dane kontaktowe</h3>
        <div class="contact-item">
          <div class="contact-icon">📞</div>
          <div>
            <strong>Telefon</strong>
            <span><a href="tel:+48500123456" style="color:var(--primary); font-weight:600;">+48 500 123 456</a></span>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-icon">✉️</div>
          <div>
            <strong>Email</strong>
            <span><a href="mailto:kontakt@czysta-kanapa.pl" style="color:var(--primary);">kontakt@czysta-kanapa.pl</a></span>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-icon">📍</div>
          <div>
            <strong>Obszar działania</strong>
            <span>Warszawa i okolice (do 30 km)</span>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-icon">🕐</div>
          <div>
            <strong>Godziny pracy</strong>
            <span>Pn–Pt: 8:00–18:00<br>Sobota: 9:00–14:00</span>
          </div>
        </div>
        <div style="background:var(--bg-alt); border-radius:var(--radius); padding:24px; margin-top:32px;">
          <h4 style="margin-bottom:12px; color:var(--primary);">⚡ Szybka wycena</h4>
          <p style="color:var(--text); font-size:0.95rem;">Zadzwoń i opisz co chcesz wyczyścić. Wyceniamy bezpłatnie przez telefon w kilka minut.</p>
          <a href="tel:+48500123456" class="btn btn-green" style="margin-top:16px;">📞 Zadzwoń teraz</a>
        </div>
      </div>
      <div class="contact-form">
        <h3>Wyślij wiadomość</h3>
        <form>
          <div style="display:grid; grid-template-columns:1fr 1fr; gap:16px;">
            <div class="form-group">
              <label for="imie">Imię i nazwisko</label>
              <input type="text" id="imie" name="imie" placeholder="Jan Kowalski" required>
            </div>
            <div class="form-group">
              <label for="telefon">Telefon</label>
              <input type="tel" id="telefon" name="telefon" placeholder="+48 500 000 000">
            </div>
          </div>
          <div class="form-group">
            <label for="email">Email</label>
            <input type="email" id="email" name="email" placeholder="jan@example.com" required>
          </div>
          <div class="form-group">
            <label for="usluga">Interesująca usługa</label>
            <select id="usluga" name="usluga">
              <option value="">Wybierz usługę...</option>
              <option>Tapicerka meblowa</option>
              <option>Tapicerka samochodowa</option>
              <option>Materace sypialniane</option>
              <option>Pranie dywanów</option>
              <option>Wykładziny dywanowe</option>
              <option>Wózki dziecięce</option>
              <option>Inne</option>
            </select>
          </div>
          <div class="form-group">
            <label for="wiadomosc">Wiadomość</label>
            <textarea id="wiadomosc" name="wiadomosc" placeholder="Opisz co chcesz wyczyścić, przybliżony rozmiar, lokalizację..."></textarea>
          </div>
          <button type="submit" class="btn btn-green" style="width:100%; justify-content:center;">Wyślij wiadomość</button>
          <p style="font-size:0.8rem; color:var(--text-muted); margin-top:12px; text-align:center;">Odpowiadamy w ciągu 1 godziny w dni robocze</p>
        </form>
      </div>
    </div>

    <div class="map-placeholder">
      🗺️ Mapa Google — do uzupełnienia po podaniu rzeczywistego adresu
    </div>
  </div>
</section>

[CTA SECTION + FOOTER z index.html]
</body>
</html>
```

- [ ] **Step 2: Commit**

```bash
git add kontakt.html
git commit -m "feat: add contact page"
```

---

## Task 10: Deploy na Vercel

**Files:** brak (konfiguracja online)

- [ ] **Step 1: Utwórz repozytorium GitHub**

```bash
# Upewnij się że jesteś w katalogu projektu
cd "/Users/michalkobylinski/Library/Mobile Documents/com~apple~CloudDocs/Projekty AI/Czysta kanapa"
git log --oneline
```

Wejdź na github.com, utwórz nowe repozytorium o nazwie `czysta-kanapa-website` (publiczne lub prywatne).

- [ ] **Step 2: Dodaj remote i wypchnij**

```bash
git remote add origin https://github.com/TWOJ_LOGIN/czysta-kanapa-website.git
git branch -M main
git push -u origin main
```

- [ ] **Step 3: Wdróż na Vercel**

1. Wejdź na vercel.com i zaloguj się
2. Kliknij "Add New Project"
3. Zaimportuj repozytorium `czysta-kanapa-website`
4. Framework: **Other** (lub "None" — to czysty HTML)
5. Build command: pozostaw puste
6. Output directory: pozostaw puste (lub `.`)
7. Kliknij "Deploy"

Po ~1 minucie Vercel wygeneruje URL w formacie: `czysta-kanapa-website.vercel.app`

- [ ] **Step 4: Zweryfikuj**

Otwórz w przeglądarce:
- `https://czysta-kanapa-website.vercel.app/` — strona główna
- `https://czysta-kanapa-website.vercel.app/oferta.html` — oferta
- `https://czysta-kanapa-website.vercel.app/kontakt.html` — kontakt
- `https://czysta-kanapa-website.vercel.app/blog.html` — blog
- Sprawdź hamburger menu na mobile (DevTools → Toggle device toolbar)

---

## Spec Coverage Check

| Wymaganie ze spec | Task |
|---|---|
| Strona główna z 9 sekcjami | Task 5 |
| Oferta (przegląd) | Task 6 |
| 6 podstron usług | Task 7 |
| Blog (lista) | Task 8 |
| 3 artykuły bloga | Task 8 |
| Kontakt z formularzem | Task 9 |
| CSS responsive + hamburger | Task 2 + 3 |
| Deployment Vercel | Task 10 |
| Dane przykładowe firmy | Task 5 (index) |
| Nawigacja + footer na każdej stronie | Task 4 |
