# Czysta Kanapa — Spec strony internetowej

**Data:** 2026-04-20  
**URL docelowy:** czysta-kanapa.pl  
**Deployment:** Vercel (statyczny HTML/CSS/JS)

---

## Cel

Zbudować działający statyczny szablon strony firmowej dla usługi czyszczenia tapicerki. Szablon ma być wdrożony online (Vercel) i służyć jako demo dla klienta końcowego.

---

## Stack

- Czysty HTML5 + CSS3 + vanilla JS (bez frameworków)
- Google Fonts: Inter
- Ikony: Heroicons (SVG inline)
- Deployment: GitHub + Vercel

---

## Dane firmowe (przykładowe)

- Nazwa: Czysta Kanapa
- Telefon: +48 500 123 456
- Email: kontakt@czysta-kanapa.pl
- Obszar: Warszawa i okolice
- Godziny: Pn–Pt 8:00–18:00, Sb 9:00–14:00
- Doświadczenie: 18 lat

---

## Paleta kolorów

| Rola | Kolor |
|------|-------|
| Primary (zieleń) | `#1a5c3a` |
| Akcent (złoty) | `#f5a623` |
| Tło | `#ffffff` |
| Tekst | `#1a1a1a` |
| Tło sekcji | `#f8f9fa` |

---

## Struktura plików

```
/
├── index.html              # Strona główna
├── kontakt.html            # Strona kontakt
├── blog.html               # Lista artykułów bloga
├── blog/
│   ├── jak-czyscic-kanapе.html
│   ├── czyszczenie-materaca.html
│   └── dywany-w-domu.html
├── oferta.html             # Przegląd usług
├── oferta/
│   ├── tapicerka-meblowa.html
│   ├── tapicerka-samochodowa.html
│   ├── materace.html
│   ├── dywany.html
│   ├── wykladziny.html
│   └── wozki-dzieciece.html
├── css/
│   └── style.css
├── js/
│   └── main.js
└── img/
    └── (placeholder images via picsum.photos)
```

---

## Komponenty wspólne (każda strona)

### Nawigacja
- Logo (tekst: "Czysta Kanapa")
- Menu: Strona główna | Oferta | Blog | Kontakt
- CTA button: "Zadzwoń teraz" → tel:+48500123456
- Hamburger menu na mobile

### Footer
- Dane firmy
- Linki do podstron oferty
- Godziny pracy
- Copyright 2026

---

## Strona główna (index.html)

Sekcje w kolejności:
1. **Hero** — nagłówek H1, podtytuł, 2 CTA (zadzwoń / sprawdź ofertę), tło z gradientem
2. **Zaufanie** — 3 liczby: 18 lat / 5000+ klientów / 100% gwarancja
3. **Problem/Rozwiązanie** — narracja "twoja kanapa zasługuje na więcej"
4. **Usługi** — 6 kart z ikonami i linkami do podstron
5. **Proces** — 3 kroki: Zadzwoń → Przyjeżdżamy → Efekt WOW
6. **Opinie** — 3 opinie klientów (realistyczne, nie lorem ipsum)
7. **Gwarancja** — blok wyróżniony kolorem primary
8. **CTA końcowe** — "Umów czyszczenie już dziś"
9. **Footer**

---

## Strona Oferta (oferta.html)

- Hero z tytułem "Nasze Usługi"
- 6 kart usług z opisem, ceną orientacyjną i linkiem "Dowiedz się więcej"

---

## Podstrony oferty (6 stron)

Każda zawiera:
- Breadcrumb (Oferta > Nazwa usługi)
- Hero z tytułem usługi
- Opis szczegółowy (3-4 akapity)
- Lista tego co wliczamy w usługę
- Cena orientacyjna
- Zdjęcia (przed/po z picsum)
- CTA "Zamów tę usługę"

### 6 usług:
1. Tapicerka meblowa (kanapy, sofy, fotele, krzesła)
2. Tapicerka samochodowa (fotele, podsufitka, bagażnik)
3. Materace sypialniane
4. Dywany (pranie w pralni)
5. Wykładziny dywanowe
6. Wózki dziecięce

---

## Blog (blog.html + 3 artykuły)

- Lista kart artykułów z datą, tytułem, excerpt, CTA "Czytaj więcej"
- 3 artykuły: jak dbać o tapicerkę, czy materac można wyczyścić, dywany w domu

---

## Kontakt (kontakt.html)

- Dane kontaktowe (telefon, email, godziny, obszar)
- Formularz: imię, telefon, email, usługa (dropdown), wiadomość
- Mapa Google (embed iframe — placeholder)
- CTA telefoniczne

---

## Mobile

- Breakpoint: 768px
- Hamburger menu (JS toggle)
- Karty usług: 1 kolumna na mobile, 2 na tablet, 3 na desktop
- Font size skalowany

---

## Deployment

1. `git init` w folderze projektu
2. Push do GitHub (nowe repo: czysta-kanapa-website)
3. Import w Vercel → auto-deploy
4. URL: `czysta-kanapa-website.vercel.app`
