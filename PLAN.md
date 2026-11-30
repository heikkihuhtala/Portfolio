# Portfolio – byggplan

Startsidan byggs i ren HTML + CSS utifrån Figma-filen
[Heikki_Huhtala_Portfolio](https://www.figma.com/design/XuicUSPiXr1hmVQbVEVT16/Heikki_Huhtala_Portfolio?node-id=4-274)
(sidan **Startpage**, ramarna *Desktop* 1440px och *Mobile* 375px).

## Beslut

| Fråga | Beslut |
|---|---|
| Omfattning | Bara startsidan. Navigationen länkar till sektioner (`#about`, `#case`, `#contact`). Undersidor byggs när de är designade. |
| JavaScript | Ingen. Mobilmenyn byggs med `:target` (CSS-only): "Menu" länkar till `#menu`, och menyn stängs automatiskt när man klickar på en menylänk eller "Close". |
| Mobilinnehåll | Exakt som mobil-designen: 2 case-kort på mobil. Competences har samma texter på mobil och desktop (uppdaterat i Figma). |
| Git | Lokalt repo, commit efter varje steg. |
| Brytpunkt | Mobil-layout under 768px, desktop-layout från 768px. Mellan 375 och 1440 skalar layouten flytande; över 1440 centreras innehållet. |
| Typsnitt | **Tanker** (rubrik, från Fontshare) och **Space Grotesk** (övrigt, från Google Fonts). |

## Designtokens (från Figma)

| Token | Värde |
|---|---|
| `text/primary` | `#262626` |
| `text/secondary` | `#525252` |
| `border/secondary` | `#525252` |
| Heading | Tanker 400, 80px, line-height 1.2 |
| Subheading | Space Grotesk 700, 36px |
| H3 | Space Grotesk 500, 24px |
| Body | Space Grotesk 400, 20px |
| Link S | Space Grotesk 700, 20px |
| Grid | 12 kolumner, marginal 88px, gap 16px |

Mobil (375px): Heading 40, Subheading 20, H3 16, Body 16, Link S 16. Grid 6 kolumner,
marginal 16px, gap 8px. Alla storlekar skalar flytande mellan 375 och 1440 (`clamp()`
i `css/tokens.css`).

## Köra lokalt

```bash
python3 -m http.server 5173
```

Öppna sedan http://127.0.0.1:5173.

## Filstruktur

```
index.html
css/
  reset.css      – nollställning
  tokens.css     – färger, typsnitt, storlekar (custom properties)
  base.css       – grundtypografi och layout
  components.css – nav, hero, sektioner, kort osv.
images/          – texturer, rivna papperskanter, case-bilder
```

## Steg

Varje steg avslutas med en commit.

- [x] **0. Uppstart** – git-repo, plan, mappstruktur, `.gitignore`.
- [x] **1. Grund** – reset, designtokens (desktop + mobil), typsnitt, grundtypografi, HTML-skelett med semantiska sektioner (`header`, `main`, `section`, `footer`).
- [x] **2. Bilder** – exportera från Figma: kraftpappersbakgrund, vit pappersbakgrund, rivna kanter (topp och botten), case-bilder. Optimera storlek.

  | Fil | Används till | Figma-original |
  |---|---|---|
  | `paper-kraft.jpg` | Sidbakgrund, desktop (90 % opacitet över vitt) | 2894×4096, 9,6 MB |
  | `paper-kraft-mobile.jpg` | Sidbakgrund, mobil | 2785×4096, 8,9 MB |
  | `paper-white.png` | Rivet vitt papper i navigationen; vänds 180° i Contact | 2000×293 |
  | `case-web.png` | Case-kort (laptop) | 2048×1536 |
  | `case-print.png` | Case-kort (trycksaker) | 2000×1344 |

  De streckade avdelarna är SVG:er i Figma (streck 6px, mellanrum 6px, linje 2px på
  desktop och 1px på mobil). De ritas med CSS i steg 5 så att strecken behåller sin
  längd i alla skärmbredder.
- [x] **3. Navigation** – "Portfolio" + About/Case/Contact på desktop, "Menu" med öppen/stängd meny på mobil (CSS-only), hover-läge för länkar.
- [x] **4. Hero** – "Digital designer based in Gothenburg" på rivet kraftpapper.
- [x] **5. Avdelare + About** – streckad avdelare och textsektionen.
- [x] **6. Case** – rutnät med 4 kort (2 på mobil), streckad ram, hover-läge.
- [x] **7. Competences** – Tools och Education.
- [x] **8. Contact** – rivet vitt papper, e-post och LinkedIn.
- [x] **9. Finjustering** – jämför mot Figma på 375, 768, 1024, 1440 och 1920px, tillgänglighet (fokus, kontrast, alt-texter), HTML/CSS-validering.

  - Radhöjder exakt som Figma (20/26/31/46px) – sidan är 2279px hög på desktop
    (Figma 2279,5) och 1539px på mobil (Figma 1539,1).
  - Hero-rubriken har maxbredd i `em`, så radbrytningen blir samma som i Figma i
    alla bredder (desktop: efter "Designer", mobil: efter "Based").
  - Ingen sidledsscroll i 375, 767, 768, 1024, 1440 eller 1920px.
  - Kontrast (WCAG AA): text på kraftpapper 5,5:1, rubrik 4,7:1, grå hover-färg
    på vitt papper 4,8:1.
  - "Skip to content"-länk och tydlig fokusmarkering.

## Öppna frågor (tas när vi kommer dit)

- Riktig e-postadress och LinkedIn-länk (Figma har platshållare).
- Riktiga projekttitlar och vart case-korten ska länka.
- WebP-bilder (kräver t.ex. `brew install webp`) för mindre filer.
