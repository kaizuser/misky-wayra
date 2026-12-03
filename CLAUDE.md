# Misky Wayra — project memory

Single source of truth for this project: what we decided, why, what exists, and what's next.
Rewritten Nov 12, 2026 to match the current site (the editorial redesign). Earlier states are in git history (`git tag v0.1-balance` marks the old "crafty" version).

---

## 1. Context and how to work

**The project.** A website for a family-run complex of cottages in **Capilla del Monte, Córdoba, Argentina**, owned and run by the developer's parents, who receive guests in person.

**The complex is called Misky Wayra** ("sweet wind" in Quechua). It started with the first house, Misky Wayra; Sumaq Mayu ("beautiful river") was built later. Spelling used by the family: **Sumaq Mayu** (changed from "Sumaq" on Nov 21, 2026, the developer's call: every visible text, alt and SEO field; the URL slug, folders, file names and theme stay `sumac-mayu` / `mayu`) and **Misky Wayra** (not "Miski").

| Cottage | Building | Theme | Color |
|---|---|---|---|
| **Sumaq Mayu** (bigger; listed on Airbnb as "Cabaña Misky Wayra II") | Orange hand-sculpted adobe house: domes, tower, wavy mushroom-cap eaves, large arched glass façade, stone base | `mayu` | adobe (terracotta) |
| **Misky Wayra** (the original) | Round house, lime-cream plaster, green corrugated roof with scalloped trim, stone base, wooden gallery | `wayra` | techo (green) |

Shared: 3,000 m² park with fruit and native trees, pool (in season), decks, fire pit, barbecue, gazebo, grapevine pergola, covered parking, view of the Cerro Uritorco.

**The developer.** Junior frontend developer in Córdoba (UTN; works on AngularJS + Java at his job; knows React). **Arch Linux**, **Node 26** from pacman (if builds break after `pacman -Syu`, check Node first), **npm**. Doesn't draw. Writes English and Spanish mixed. Site content is **Spanish (es-AR, voseo)**.

**Standing instructions:**
- **Commit and push without asking** (Nov 1, 2026): anything the developer asked for or approved in the conversation gets committed and pushed to `master` right away. Pushing redeploys the GitHub Pages preview. Still ask before anything not discussed, or before destructive git operations (force push, rewriting history, deleting branches).
- **No attribution in commits** (Dec 2, 2026): no `Co-Authored-By` or any author/credit line in commit messages or PRs. The developer doesn't sign his work either; same criterion for both.
- **Quality over quantity** (Nov 1, 2026): when we take something on, go deep and polish it until it's solid before moving on. Fewer, better changes.
- **Restraint:** add one detail at a time, check it on desktop and mobile, keep it only if it serves the place. If it competes with the photos, it goes.
- Objective, analytical answers with honest trade-offs; concrete files and code; mockups to judge ideas; no overengineering.
- Structure changes (pages, sections, their order) are discussed first and recorded in section 9.
- Only real content: reviews never invented or rewritten (only trimmed/accent-fixed); only photos the family has rights to; people in photos need consent.
- **The developer looks at the compiled site, not `astro dev`** (dev re-encodes every photo on request and is slow). After each change: `npm run build`, keep `npx astro preview --port 4322` running for him (http://localhost:4322), and commit + push so GitHub Pages has it too. Otherwise stop any server you start when done.

---

## 2. Concept and aesthetic

**The house is the brand.** Sumaq's building is extraordinary; nothing in the area looks like it. The photos carry the site.

**Editorial aesthetic (since Nov 2, 2026), modeled on wolnylas.pl** (screenshots in `pagina-especifica/`, untracked): lots of air, big photos, a condensed high-contrast serif, a thin straight nav, thin rules, square buttons, minimal text. It replaced the first "crafty" aesthetic (eave dividers, arch/circle photo frames, volutas, dashed paths, Fraunces), which is in git history. Every page is in the editorial language now (Nov 12, 2026).

**Two houses, two colors.** Sumaq = adobe (left when shown side by side), Misky = green (right). The complex itself is olive (`monte`). Houses differ by color, not by type weight.

---

## 3. Stack

| Choice | Why |
|---|---|
| **Astro 7**, static output | Content site, zero JS by default, fast on mobile data, hosting-agnostic. |
| **TypeScript strict** | Astro's strict preset. |
| **Native CSS** (scoped component styles, nesting, custom properties, `clamp()`) | Bespoke look; no Tailwind/Sass/framework. |
| **CSS animations first** | Scroll-driven animations as progressive enhancement (Firefox static). No GSAP. |
| **Contact = WhatsApp** | That's how bookings happen in Argentina. No booking engine, no forms, no backend. |

Packages: `astro`, `@astrojs/sitemap`, `photoswipe` (lightbox); dev: `prettier`, `prettier-plugin-astro`, `@astrojs/check`, `typescript`. `npm run check` = `astro check`.

### Gotchas (learned the hard way)
- **CSS minifier:** `astro.config.mjs` sets `vite.build.cssMinify: 'esbuild'`. Vite's default (lightningcss) folds `animation-timeline` into the `animation` shorthand, which Chrome rejects: scroll animations work in dev and vanish in the build. If they break after an upgrade, grep `dist/_astro/*.css` for `animation-timeline`.
- **Never write a nameless `animation` shorthand** (`animation: linear both;`): esbuild minifies it to `animation: none`. Use longhands or include the name.
- **One dev server per project (Astro 7):** `npm run dev` reuses a running one. Check with `npx astro dev status`, stop with `npx astro dev stop`. After changing the content schema, stop, delete `.astro/data-store.json`, start again (the build is never affected).
- **Grids that contain a scroll track** need `grid-template-columns: minmax(0, 1fr)`, or the track stretches the page sideways.
- **No zoom-out on phones** (developer's request): viewport `minimum-scale=1` and `html, body { overflow-x: clip }` (in `reset.css`). Zooming in stays allowed. Rotated elements count toward scroll width: `.seccion { overflow-x: clip }`.
- **Reveal script safety:** elements only hide when `revelar.ts` itself runs (it adds `.revelar` to `<html>`). An inline head class once hid all text forever when the hashed JS 404'd after a deploy (Pages caches HTML ~10 min).
- **YAML:** quote every `alt:` (alts with ": " broke parsing).
- **Headless Chromium tests:** profile dir under `/tmp/claude-1000/` (long socket paths fail); to test hover, launch with `--blink-settings=primaryHoverType=2,availableHoverTypes=2,primaryPointerType=4,availablePointerTypes=4`. In a shell, run `pkill`/`kill` as its own command (it aborts the rest of a chain with exit 144).
- View transitions: test with `build` + `preview`, never `dev`.

---

## 4. Files

```
astro.config.mjs        site/base from env (SITIO_URL, SITIO_BASE), trailingSlash 'always', sitemap,
                        cssMinify esbuild, fonts: Instrument Serif (400, normal + italic) and Instrument Sans (400–700)
src/
├── config.ts           SITIO (name, WhatsApp placeholder, address split, redes), hayWhatsapp, whatsappUrl(), mapsUrl
├── content.config.ts   Zod schema for cottages (SEO limits, required alt, encuadre, equipamiento, resenas, recorrido)
├── content/cabanas/    sumac-mayu.md (orden 1), misky-wayra.md (orden 2): frontmatter only
├── data/relato.ts      the home story (principal + paradas with their composition); lorem until the texts arrive
├── lib/datos.ts        JSON-LD (LodgingBusiness for the home, Accommodation per cottage)
├── lib/rutas.ts        ruta() for every internal link (GitHub Pages subfolder), esVistaPrevia
├── layouts/Base.astro  <head> (fonts, SEO, OG 1200×630 JPG, JSON-LD, speculation rules), <main>, <Pie />
├── components/
│   ├── CabanaHero.astro  full-screen hero photo with name/meaning/phrase (home and cottages); prop transicion = view-transition-name
│   ├── Franja.astro      the site nav (+ scripts/franja.ts)
│   ├── Secciones.astro   the home story: main text + photo compositions
│   ├── Elegir.astro      home closing: the two houses side by side
│   ├── Ficha.astro       cottage data + grouped amenities
│   ├── Ambientes.astro   one carousel per room (+ scripts/carrusel.ts)
│   ├── Ampliable.astro   link that opens a photo in PhotoSwipe
│   ├── Resenas.astro     real guest reviews
│   ├── Reservar.astro    how to book + WhatsApp button
│   ├── OtraCasa.astro    link card to the sister cottage
│   ├── Pie.astro         footer
│   └── Emblema.astro     temporary emblem (completo | compacto)
├── scripts/            revelar.ts (triggered entrances), carrusel.ts, franja.ts, lightbox.ts
├── pages/              index, cabanas/[slug], galeria, ubicacion-y-contacto, 404, robots.txt.ts
├── assets/             home/hero.jpg (home hero), home/hero-sumac.jpg (default OG image), cabanas/<slug>/*.jpg
└── styles/             tokens.css → reset.css → global.css (import order matters)
public/favicon.svg      compact emblem (favicon.ico = the same emblem, 16+32 px, generated from the svg; the Astro rocket was removed)
```

Folder is `cabanas` (no ñ: it gets percent-encoded when shared).

---

## 5. Pages

**Home (`index.astro`) = the story told with photos:** `CabanaHero` (brand name, "Capilla del Monte · Córdoba", the park with Sumaq among the algarrobos, the fire pit and the pool: DSC_3435) → `Franja` → `Secciones` (content from `src/data/relato.ts`) → `Elegir` → footer. **Since Nov 21, 2026 it tells the place with the camera originals, in three parts** (`src/data/relato.ts`): **Misky Wayra** (trío: the path between the prickly pears, its side wall with jasmine, the gallery framed by jasmine) → **Sumaq Mayu** (cinco, with "Sumaq Mayu" as the staircase titular: top the dome entrance, the window through foliage, the window with jasmine; bottom the fruit with the house out of focus, the stone path) → **El parque** (cruz + the closing text: the symmetric pool, the sierras over the middle, orange flowers under, the algarrobos). **Texts from the family (Nov 21, 2026)** in `relato.ts`: the main phrase ("Desde lo profundo del Valle de Punilla…") + paragraph ("Todo comienza con un simple designio…"); the second section's titular is **"Conocenos"** (split by hand with `piezas: ['Cono', 'ce', 'nos']`, the automatic split gave "Con·oce·nos"; the real h2 says "Conocenos") and its note is the adobe text; the park closes with "3.000 metros cuadrados de parque…" in two paragraphs (`subtitulo` splits on blank lines). Only obvious typos were fixed ("hechas de adobe", "térmicas", "zorros" lowercase, "Sumaq" as the family spells it, "3.000"); "eco‑cabañas" uses a non-breaking hyphen. Sizes adjusted to fit: desktop phrase `min(4.9vw, 6.5rem)` over 18em (5 lines, the section still fills one screen), note paragraph 56ch, final title 11em wide (3 lines), more air under the titular (`--space-3xl + --space-l`). **Rule: only photos shot vertically** (re-selected Nov 21): every composition box is vertical, and a horizontal photo loses almost half its width there (the eave close-up and the Misky front read as fragments).

**`Secciones` (the home story):**
- **Main text:** a big centered phrase in Instrument Serif (house color) + a small paragraph, triggered entrance. **Desktop: a statement that fills the screen** (min-height 100svh minus the strip, vertically centered, phrase `min(4.9vw, 6.5rem)` for the real text, paragraph one step up); phones unchanged.
- **Compositions** (`disposicion` per parada), all built on an 80vw scale breaking out of the content axis, gray placeholders until photos exist:
  - `trio`: three tall 2:3 photos at staggered heights, slightly overlapping; scroll-scrubbed and reversible (shared view timeline `--trio`): they open outward and upward.
  - `cinco`: five 4:5 photos, three on top, two below centered on the gaps; staggered triggered entrance.
  - `cruz`: three columns, 3:4 photos at the sides, two 5:6 stacked in the taller middle column.
- **Expressive title** `titular: escalera`: the title split into stacked rotated pieces (by words, "Sumaq / Mayu"; one word splits in three, "Ad·en·tro"), huge, `aria-hidden` (the real `h2` is `.solo-lectores`). With two words it hangs lower: more space under it (`--space-2xl`).
- **`nota`**: a title + subtitle after the photos; `estilo: final` = the big left-aligned closing block near the screen edge.
- **Phones:** every composition becomes a one-photo-per-screen carousel with counter and arrows (`[data-carrusel]`).
- Reference font is OT Miniature (OffType, commercial); Instrument Serif stands in. If a web license is bought, self-host it and change `--font-display`/`--font-principal`.

**Cottage pages (`cabanas/[slug].astro`) are informative:** visitors there are comparing and deciding. Same structure for both:
1. `CabanaHero` (heroes since Nov 21: Sumaq DSC_3479, the façade behind purple flowers; Misky DSC_3425, the front with the pergola and the brick path; `100svh` on every screen; a leftover from the old thumb bar made it 6rem shorter on phones until Nov 21; parallax: photo `translateY` 0 → 33% and scale 1.06 → 1 over the first screen, text fades out; static in Firefox/reduced motion) + `Franja`.
2. **De un vistazo** (`Ficha`; on phones less air above and a tighter label, the nav already separates it from the hero): surface, guests, bedrooms, beds as big serif figures between thin rules; amenities grouped Adentro / Afuera / Incluido (`equipamiento`; falls back to `comodidades`).
3. **One carousel per room** (`Ambientes`, fed by `recorrido`): number + name, counter ("1–2 / 6" on desktop) and square arrows over a thin rule. Native scroll-snap (`scroll-snap-stop: always`); JS only for arrows and counter. **Exactly two 4:5 photos on desktop, exactly one on phones**, symmetric margins (`--margen`). Tap opens PhotoSwipe. A room with a single photo shows it centered. Gray placeholders only when a room has no photos.
   - Sumaq: La casa · El living comedor · La cocina · La cúpula (the playroom under the dome) · Los dormitorios · Baños (two: one full, one guest).
   - Misky: La casa y la galería · El living comedor · La cocina · Los dormitorios · Baño.
   - **Descriptions (Nov 24, 2026):** each ambiente's `texto` (family's wording) shows to the right of its name on desktop (Instrument Sans 0.92rem, muted, on the name's baseline, taking all the free space up to the controls, max 60ch: 34ch stacked long texts in a narrow block) and below it under 64rem. Misky's carousels got photos from the family's selection boards (`cambios/misky/`, gitignored): 8 more in La casa y la galería (the Redimensionadas versions of frente_01, galeria_02/03/04, parrilla_01/02 + two phone photos, IMG_0377 and IMG_6441, as 4:5 crops with `completa`) and living_03 + comedor_02 in the living. Existing photos stay; only missing ones are added; then the gallery was mixed by hand (overcast and sunny shots and themes alternate: house, table, barbecue).
   - **Sumaq additions (Nov 24, 2026, boards in `cambios/sumaq/`):** La casa 6 → 13, then 11 on Dec 2 (removed: sumac_frente_02, the brick path, and the last one, Pileta_04, which stays in the home story) (Redimensionadas frente_01/02, Jardin_01, Pileta_04, Jardin_03 + two family phone photos IMG_0388, IMG_6431 as 4:5 crops with `completa`; IMG_0384 was removed on Nov 25: the developer's mother is in it; IMG_6431/6438 are only 1008px, fine at carousel size), living +comedor_03, cocina +cocina_01/02/03, cúpula +living_02, escalera_02 (living_03 = the board's dome railing, already there). Every carousel was mixed by hand (sunny phone / overcast camera / Redimensionadas alternate).
   - **Only the house and its rooms.** Garden, pool and park belong to the Galería (Misky's gallery is its own porch, so it stays).
4. **Lo que dicen los huéspedes** (`Resenas`): real reviews (Misky 3 from Booking, Sumaq 4 from Airbnb, newest first), serif quotes; three columns, or 2×2 when there are four (Dec 2, 2026); first name, date, source. Only the public review text, never the private comment.
5. **Cómo reservar** (`Reservar`): "¿Te imaginás acá?", three steps (Escribinos / Confirmás / Llegás), square WhatsApp button in the house color with a prefilled message. **Next to the button (Nov 25, 2026): "También en Airbnb ↗ · Booking ↗"** in small caps, underlined in the house color, opening in a new tab: secondary, the direct booking with the family stays WhatsApp. Data in each `.md` (`plataformas`): Misky = Airbnb `airbnb.com.ar/h/miskywayra` + Booking `booking.com/hotel/ar/misky-wayra.es.html` (tracking params stripped); Sumaq = Airbnb `airbnb.com.ar/h/sumaqmayu` only. Phones: below the button.
6. **La otra casa** (`OtraCasa`): large photo of the sister house, name in its color, whole card is the link.

**Galería (`galeria.astro`, redone Nov 21, 2026 with the camera originals):** the grounds. Don't say the spaces are shared: some aren't (the developer's call).
- **Full-screen hero** (`CabanaHero`: "Galería", "Misky Wayra · El parque", the pool and deck seen through flowers, DSC_3526, with its vertical crop) + `Franja`.
- **No groups, no text after the hero (Nov 21, 2026, the developer's call):** one mosaic of **31 photos** (Nov 25: the five also used in the home story — Jardin_06/09/11/12, Pileta_02 — and the aerial hero photo were removed, so nothing repeats; columns 11/10/10, flush within 21px) (Nov 24: + Jardin_07 and three sunny family phone photos: the aerial park with the Uritorco IMG_0451, the pool in the park IMG_0360, Sumaq from the deck IMG_6438), each in its natural proportion, never cropped: the 14 November camera shots (overcast, natural) **plus the 19 sunny, warmer garden photos of the first delivery** (1080, restored on Nov 21 at the developer's request: "estaban hermosas, más cálidas, con el sol"; mixing sessions is fine). Desktop: three columns **curated by hand** in the frontmatter (`disposicion`; 12/13/12 since Nov 24, ~140px apart, uneven lengths are fine: the reading order loops over the longest), mixing verticals and horizontals so they end almost flush (any leftover is split above and below via `--desfase`); horizontals at different heights per column, sunny and overcast shots interleaved so no tone clusters. CSS `columns` looked uneven; an "optimal" automatic split stacked all horizontals in one column. Reading/lightbox and phone order: by rows, left to right (`order`). Phones: one per row, **all the same size (4:5, full width)** while scrolling, each whole in the lightbox; horizontals get `sizes` ×1.9 and widths up to 2000.
- The mosaic is one `[data-galeria]` for PhotoSwipe; slow zoom on hover. Photos in `src/assets/galeria/` (the first-delivery 1080 garden photos were removed).

**Ubicación y contacto (redone Nov 12, hero Nov 21, 2026):** same language as the Galería.
- **Full-screen hero** (the sierras from the deck, DSC_3514, with its vertical crop) + `Franja`, the developer's call. Then "Dónde estamos" (small olive label, h2), the street huge in Instrument Serif ("Los Alazanes 1077"), "Barrio Valentí · Capilla del Monte · Córdoba", square buttons "Abrir en Google Maps" (filled) and "Copiar la dirección" (outline; only if the clipboard API exists; "Copiado" status). Phones: full-width buttons.
- **Cómo llegar** and **Qué hay cerca:** big serif head over a thin rule, then rows between thin rules (label in small caps or place name in serif on the left, text on the right; stacked on phones).
- **Escribinos:** closing like "Cómo reservar": label, big olive "Escribinos", one line, WhatsApp button. Phone and Instagram are not repeated here (the footer has the socials).
- **Texts to confirm with the family:** RN 38 / ~110 km / ~2 h from Córdoba, direct buses to Capilla's terminal, Uritorco "the highest of the Sierras Chicas" and ~3 h ascent, Los Terrones "on the way to Ongamira", Ongamira "half an hour by car". Written conservatively; no distances from the cottages.

**404 (redone Nov 12, 2026):** "Error 404" label, "Te perdiste en el monte" huge, one line ("…o se la llevó el viento. Seguí por acá:"), then the four exits as an index of rows between thin rules: name in big serif in its color (Sumaq adobe, Misky green, Galería and Ubicación olive), a small-caps line (the cottages' meanings, "El parque y la pileta", "Cómo llegar") and an arrow; on hover the row fills with its color like the nav links. Then a square "Volver al inicio" button.

**Sunny heroes (Nov 25, 2026, test, the developer's call: the camera session was overcast; a better session will come later):** home = IMG_0451 (the park, pool and the Uritorco from above; also in the Galería mosaic as `parque-aereo`), Sumaq = IMG_0388 (front by the pool; also in its La casa carousel as `sumac-frente-parque`), Misky = briefly a WhatsApp image, replaced the same day by DSC_3486. Previous heroes (DSC_3435, 3479, 3425) are in `fotos-originales/exteriores` and git history. Mobile Lighthouse: home 96 / 2.8 s, Sumaq 96 / 2.7 s, Misky 99 / 2.1 s.

**Misky phone hero (Dec 2, 2026, the developer's pick):** `hero-vertical.jpg` is no longer a crop of the horizontal hero but DSC_3439 (the gallery framed by jasmine, a vertical shot), cropped 9:16 from the already graded `home/relato/misky-jazmin.jpg` so the grade is identical. The same photo closes the home trío (accepted repeat). It also feeds Elegí la tuya and La otra casa on phones.

**Nov 25, 2026 changes:** Misky hero = DSC_3486 (camera, side with the pergola and the stone ramp; the WhatsApp test looked bad). The duplicated hero photos were removed from the Galería (`parque-aereo`) and Sumaq's La casa (`sumac-frente-parque`). **Home story re-selected:** trío 1 = DSC_3426-2 (vertical: the brick path under the iron pergola to the gallery; after two horizontal crops that read badly), 2 = a 2:3 crop of DSC_3429 (curved gallery), with `completa` = the whole photo in the lightbox (the developer's picks; Secciones' `Foto` accepts `completa`), 3rd unchanged; **cinco = Sumaq's scale and shapes:** Sumac_frente_01 (mushroom eaves over the stone base, low angle), DSC_3475 (the whole house behind a carpet of yellow flowers), Pileta_04 (the arched window from the pool edge, under the eave), Jardin_09 (between trees with lilac flowers), Pileta_02 (the house over the pool, sunny); **cruz = the park's breadth and color:** Jardin_11 (the Uritorco with clouds over the stone-walled pool), Jardin_12 (stone path through flowering beds and big trees), Jardin_06 (lilac flowers by the pool, sierras behind), DSC_3433 (algarrobos with both houses). Chosen after reviewing all 121 exterior/park photos; mixed palettes on purpose. Fixed: on phones the closing note's two paragraphs overlapped (a negative margin assumed the desktop gap; now `--hueco-nota`).

**Texts from the family (Dec 2, 2026):** cottage heroes = name + "Del quechua _río hermoso_ / _viento dulce_" (the `frase`; `_x_` renders as italic in `CabanaHero`; the small `significado` line above the title is dropped on cottage pages so it doesn't repeat; `significado` is optional). Home hero subtitle "Eco‑cabañas"; footer line "Eco‑cabañas. Te esperamos."; **the Galería is called "Entorno"** in its hero, page title, nav and 404 (URL stays `/galeria/`), subtitle "El parque, la pileta, el fogón y las pérgolas." (no small line above the title); Ubicación subtitle "Cómo llegar, qué hay cerca y cómo escribirnos.", Qué hay cerca: new Ongamira and El pueblo texts, **+ Paso del Indio**, El cielo de noche removed, no line under "Qué hay cerca"; Escribinos line without "te responde la familia". Ambientes: Sumaq La casa / living / cúpula and Misky living (back to the curved walls and Ñuke text) / cocina rewritten by the family; Misky's country table is for four. Numbers in prose spelled out ("cuatro", "seis").

**Heroes everywhere:** home, both cottages, Galería and Ubicación open with `CabanaHero` (Nov 21, 2026).

### Nav (`Franja.astro` + `scripts/franja.ts`), on every page
- A thin full-width strip (~42px) right under the hero (at the top on pages without one): cottages on the left, compact emblem centered (3.2rem), Galería / Ubicación y contacto on the right, small uppercase Instrument Sans.
- In place it's part of the page (no background). Once scrolled past it becomes fixed and shows **only when scrolling up** (frosted cream, `blur(14px)`), hides when scrolling down (6px threshold).
- Hover: the link's color fades in (0.6s) as a full-height block, text turns cream; cottages in their house color, the rest olive.
- **Phones: one nav only.** "Menú" · emblem · "Consultar" (WhatsApp, house color). "Menú" opens a full-screen native popover with the four links in the strip's type, a square close cross and a WhatsApp bar (light dismiss, Esc, no JS).
- `aria-current="page"` from `Astro.url.pathname`.

### Footer (`Pie.astro`) and home closing (`Elegir.astro`)
- Footer: a closing, not a menu (no page links). Phones: one centered column (emblem, name, line, Instagram, © line). Desktop: compact single row on sand: full-color emblem (5.5rem), "Misky Wayra" in the nav's type, "Dos casas de adobe frente al Uritorco. Te esperamos.", social links (`SITIO.redes`, Instagram @misky.wayra), "© year · Capilla del Monte, Córdoba". A dark footer with link columns was rejected as corporate.
- Elegir: "Dos casas, un mismo parque / Elegí la tuya.", **one house per row (Dec 2, 2026)**: the hero's horizontal photo at 16:9, full content width (the Misky hero looked bad small); phones keep the hero's `vertical` crop at 4:5 (art-directed `<picture>`); meaning · guests · m², name in the house color, "Conocer la casa →".

### Shared behavior
- **Motion protocol (Nov 12, 2026), like a palette: every content element except the hero enters with one of three roles** (`global.css`, triggered by `revelar.ts`):
  - **Texto** (`data-revelar`): titles, phrases, paragraphs, figures, reviews. Fade 0.7s + rise from 7rem below over 1.1s, `cubic-bezier(0.16, 1, 0.3, 1)`.
  - **Foto** (`data-revelar="foto"`): a slow fade only (1.4s), no movement. **Carousels enter as a whole with the page's scroll** (`data-revelar-juntas` on the track: the script observes the track, not each photo), so sliding sideways never re-fades photos.
  - **Detalle** (`data-revelar="detalle"`): buttons, carousel controls, standalone labels, the footer. Fade 0.6s + a small rise (1.25rem).
  - Proportion: mostly photos (still fades), then text (rises), few details. **At most one special movement per page** (the hero's parallax, the home trío opening with the scroll). Stagger with `--retraso` in 0.08–0.12s steps, up to ~0.4s.
  - They're CSS **animations, not transitions**: an element's own hover transition used to override the entrance (the "Consultar" button appeared static).
  - `.visible` is added when the element peeks above the bottom 12% of the screen (one observer) and removed only once it's fully below the screen again (a second observer without margin: the first one fires while crossing its line, still on screen, and never again, so resets were random), so entrances replay on every pass down and photos leaving a carousel sideways stay visible. Whatever is in view enters right away, even in the bottom 12% band, at load (checked again after fonts and images load) and when reaching the end of the page (the last elements, like the footer's © line, can never rise above that band: it stayed invisible and looked like a stray margin on phones). Elements only hide when the script runs (`.revelar` on `<html>`). Reduced motion: a 0.4s fade for everything (`!important` beats the reset's 0.01ms).
  - **Exception: the home story (`Secciones`)** keeps its own motion, exactly as approved: composition photos (cinco, cruz, escalones) rise like text (`data-revelar`), the trío opens with the scroll, and in the mobile carousels the photos are static. The full-screen hero (`CabanaHero`) also keeps its own.
- **Every photo opens full screen** (`Ampliable` + `lightbox.ts`): each composition/track is one `[data-galeria]`; Spanish UI; background `--color-deep` of the page theme; **no caption** (removed Nov 12, 2026: it didn't look good; the alt stays for screen readers and Google); full-size WebP ≤2048px. The PhotoSwipe CSS is imported in `Ampliable.astro` (it once lived in a deleted component and the viewer broke: no close cross, an invisible layer catching clicks). Launcher ~5 KB gz; the viewer (~17 KB gz) loads on first tap. Placeholders open a gray slide.
- **Page transitions:** native cross-document view transitions (`@view-transition`, only with `prefers-reduced-motion: no-preference`), whole page cross-fades 550ms. Each cottage hero has `view-transition-name: casa-<slug>`; the home hero is `hero-inicio`. Speculation Rules prerender `/cabanas/*` on hover (Chrome). **Fallback (Nov 12, 2026):** browsers without cross-document View Transitions (Firefox, iOS before 18.2) showed the new page assembling itself; now an inline script in `Base.astro` adds `.aparecer` to `<html>` when the previous page was on the site and no view transition ran (`pagereveal` without `viewTransition`, or no `pagereveal` at all), and the body fades in from the cream background in 0.45s. First visits enter directly (no LCP cost). Nothing under reduced motion (that also turns View Transitions off).

### Cottage facts (from the family's texts)
- Address: **Los Alazanes 1077, Barrio Valentí, Capilla del Monte**.
- **Misky Wayra:** adobe, 80 m², 2 bedrooms (king + two singles), full kitchen with electric oven, living-dining with TV, WiFi and streaming, Ñuke salamandra + heaters, gallery with country table and barbecue, independent entrance, covered parking, alarm, bedding and towels. 4–5 guests.
- **Sumaq Mayu:** adobe, 140 m², 3 bedrooms (one king, two with singles), full kitchen, living-dining with TV, WiFi and streaming, salamandra, 50 m² playroom under the dome, pergola, barbecue, small greenhouse, independent entrance, covered parking, alarm, bedding and towels. Up to 6 guests.
- Booking: 40% deposit by transfer, rest on arrival (official exchange rate of the day); DNI and address for the invoice. **No prices on the site.**
- **WhatsApp (Nov 12, 2026): every button goes to the father's number, +54 9 3548 57-5161** (`SITIO.whatsapp = '5493548575161'`; the mother's number is not used, the developer's call). JSON-LD now includes `telephone`. On a cottage page the strip's mobile "Consultar" asks about that house. Instagram: **@misky.wayra**.
- **WhatsApp format:** `https://wa.me/549` + area code without 0 + number without 15, `?text=` + `encodeURIComponent(...)`.

---

## 6. Design system

### Palette v3 (`tokens.css`)
| Group | Token | Hex | |
|---|---|---|---|
| Complex | `--cal` | `#F4ECDF` | page background (Misky's lime plaster) |
| | `--arena` | `#E4D5BC` | the only surface |
| | `--monte` | `#5B6130` | olive |
| | `--tinta` | `#2B2119` | text (warm brown, never black) |
| Sumaq | `--adobe` / `--brasa` | `#9C4219` / `#4A1E0E` | |
| Misky | `--techo` / `--sombra` | `#2A674C` / `#183A2C` | |

Components use **roles only**: `--color-bg`, `--color-text`, `--color-surface`, `--color-primary`, `--color-accent`, `--color-deep`, `--color-on-color`. `data-theme="mayu" | "wayra"` (any element) swaps primary/accent/deep; default is the complex (`monte`, `tinta`). Contrast verified: on cal monte 5.6, adobe 5.6, techo 5.7; on arena all ≥ 4.5. The WhatsApp button uses `--color-primary`, never WhatsApp green; the WhatsApp icon is a generic chat bubble.

### Typography
- **Instrument Serif** (`--font-display`, `--font-principal`): titles, main texts, house names, figures. One weight (400); never ask for 600+ (faux bold). Real italic loaded; only the upright is preloaded.
- **Instrument Sans** (`--font-body`, variable 400–700): body, nav, buttons, data.
- Fluid scale `--step--1` … `--step-5`. Measure 65ch.

### Spacing and layout
- `--space-3xs` (0.25rem) … `--space-3xl` (6rem); `--space-section` fluid 3 → 7rem.
- `--axis-width: 72rem`, fluid `--gutter`.
- Breakpoints: mobile < 40rem, tablet 40–64rem, desktop ≥ 64rem.
- `main > section` spans full width; content stays on the axis via `padding-inline: max(var(--gutter), (100% - var(--axis-width)) / 2)`. `.banda` = surface background (unused right now).

### Emblem (temporary, `Emblema.astro`)
From the developer's `Frame.svg`: Sumaq's body in a terracotta gradient, the dome, the arched window. Full color (an illustration, not `currentColor`). `compacto` drops the plants and fine lines (favicon, nav). The definitive emblem is still open; when it changes, only `Emblema.astro` and `public/favicon.svg` change.

---

## 7. Requirements, SEO, deploy

- **Performance:** CWV good on a mid-range Android over 4G; Lighthouse mobile ≥ 95; hero ≤ ~200 KB; JS ≤ 30 KB gz outside the lightbox viewer.
- **Horizontal photo in a vertical box = blurry (Nov 21, 2026).** `object-fit: cover` scales a 3:2 photo until its height fills a 4:5 box, so it shows at ~2× the box width while `sizes` says "the box width": the browser downloads a small file and stretches it. Fix by never doing that: Elegí la tuya and La otra casa (phones) use the hero's `vertical` crop; the La casa carousels show a 4:5 crop (`*-4x5.jpg`, generated around the subject) with `completa` (schema field on recorrido photos) = the whole photo for PhotoSwipe; the home story and the galería use only photos that fit their box.
- **Heroes are art-directed (Nov 21, 2026):** a full-screen photo on a portrait phone shows only a vertical strip of a 3:2 photo, so `sizes="100vw"` made phones download a 640px file and stretch it (blurry since the beginning). Now `CabanaHero` renders its own `<picture>`: on `(max-aspect-ratio: 3/4)` it serves `foto.vertical`, a 9:16 crop around the subject (`hero-vertical.jpg`, generated from the original at the encuadre's x; widths up to 1200), elsewhere the 3:2 photo with `sizes` = `(max-aspect-ratio: 1.5) 150vh, 100vw` (widths up to 1920). Hero AVIF at quality 42 (indistinguishable from 50 full screen, ~35% lighter). Result (mobile Lighthouse): Sumaq 99 / LCP 2.1 s, Misky 98 / 2.3 s, home 95 / 2.9 s (its foliage-heavy hero is the limit: 125 KB).
- **Lighthouse audit (Nov 12, 2026, mobile, build + preview):** home 98/100/100/100 (performance/accessibility/best practices/SEO), Sumaq 98/100/100/100, Galería 99/100/100/100, Ubicación 99/100/100/100. CLS 0 and TBT 0 everywhere. LCP 2.0–2.4 s (the hero photo; the limit is Lighthouse's simulated 1.5 Mbps link sharing the photo with the two preloaded fonts; removing the Sans preload changed nothing, so it stays). Fixes: hero `widths` gained 1280 (dpr-3 phones took the 1600 file), gallery photos got per-photo `sizes` matching their real width (Galería 499 → 314 KB). Then every `sizes` was checked against the real rendered width on a dpr-3 phone (390px) and a 1920px desktop: each photo now downloads the next size above what it needs. Fixed: the home compositions said 38–45vw on phones but fill the carousel (soft on phones), and the cottage carousels / Elegí la tuya said 45vw on wide screens though they're capped at the content width (36rem); 1200 was added to the phone-facing width lists. **Rule: `sizes` must describe the real rendered width at each breakpoint** (content capped at 72rem → a fixed rem value above 76rem).
  **Re-run Lighthouse (phone and desktop) when the full-resolution photos arrive:** today the masters are 1080px so nothing larger exists; with 2560px masters, big/retina screens will download the 1600–2048 versions. Hero photos need horizontal shots: a vertical 1707×2560 only gives 1707px of width to a full-screen landscape hero (soft on retina).
  Re-run: `npx lighthouse@12 <url> --chrome-flags="--headless=new --user-data-dir=/tmp/claude-1000/lhprof"` with `CHROME_PATH=/usr/bin/chromium`.
- **Accessibility:** WCAG 2.2 AA, one `<h1>` per page, keyboard navigable, Spanish alt on every photo (schema enforces it), reduced motion respected.
- **Responsive:** mobile-first from 360px; most traffic comes from WhatsApp/Instagram links.
- **Privacy:** no cookies, no trackers.
- **SEO in code:** title/description (schema: ≤ 60 / ≤ 160), canonical, Open Graph (1200×630 JPG via `getImage`; cottages use their hero), JSON-LD (`src/lib/datos.ts`; `telephone` only once the real WhatsApp number exists, `hayWhatsapp`), sitemap, `robots.txt.ts`, `trailingSlash: 'always'`.
- **Google Business Profile exists** (Nov 12, 2026): 4.7 stars, 43 reviews, but categorized as a 3-star hotel: change the primary category to a cottage/cabin one ("Complejo de cabañas" or similar) and add the site's URL once the domain exists.
- **SEO outside code (highest impact):** reviews from every guest, Search Console once the domain exists, identical name/address/phone everywhere (Google, Booking, Airbnb — Sumaq is "Misky Wayra II" there; must match).
- **Production deploy (Dec 3, 2026): Cloudflare Workers, static assets** (`wrangler.jsonc`: serves `dist/`, `auto-trailing-slash`, `404-page`; `public/_headers`: `/_astro/*` cached a year, immutable). Connected to the GitHub repo: every push to master builds (`npm run build`) and deploys (`npx wrangler deploy`). A malformed `SITIO_URL` doesn't break the build (`astro.config.mjs` falls back to `https://miskywayra.com`). Also on the account's `workers.dev` subdomain (it shows the developer's mail user: share with family only, never publish it). Verified: 5 pages 200, `/galeria` → `/galeria/` (307), real 404, caching, noindex + robots Disallow.
- **Domain (Dec 3, 2026): `miskywayra.com`, live and indexable.** Registered at Cloudflare Registrar (at cost, same account as the Worker; auto-renew on). Chosen over `.com.ar` (NIC needs clave fiscal; the geo signal is already given by `es-AR`, the address in JSON-LD and the Google profile); optional later: register `miskywayra.com.ar` only to redirect it. Worker custom domains: apex + `www`; a Redirect Rule (template "Redirect from WWW to root", 301, path and query kept) sends www to the apex (the panel's "may not apply" warning was a false alarm: verified). Build variables: `NODE_VERSION=24`, `SITIO_URL=https://miskywayra.com`, no `VISTA_PREVIA`. Verified: 5 pages 200, robots Allow + sitemap, no noindex, canonical/OG/sitemap on the domain, 404, trailing-slash redirect. To redeploy without code changes: push an empty commit (or Deployments → Retry build). "Always Use HTTPS" on (http → https 301). **Search Console** (Dec 3): Domain property verified with the parents' Google account (the one that owns the Maps profile; the developer to be added as owner), TXT record in Cloudflare DNS; sitemap submitted as the full URL `https://miskywayra.com/sitemap-index.xml` (a Domain property has no URL prefix: the bare file name is rejected); "No se ha podido obtener" right after submitting is normal (fetched as Googlebot: 200, not blocked). Indexing requested for the home and both cottages. The father handles the Google profile (category → cabins, site link) and the site link in the Instagram bio (@misky.wayra). Pending: add a parent as member of the Cloudflare account and the developer as Search Console owner.
- **GitHub Pages builds took 12–17 min** (every photo re-encoded from scratch) and each push cancels the running one (`cancel-in-progress`): with pushes every ~5 min none finished for an hour. Fixed Dec 3 with `actions/cache` on `node_modules/.astro` (after `npm ci`, which wipes node_modules). Don't push while the first cache-building run is going.
- **Preview deploy:** GitHub Pages at https://kaizuser.github.io/misky-wayra/, built by `.github/workflows/vista-previa.yml` on every push to master (Node 24) with `SITIO_URL`, `SITIO_BASE=/misky-wayra`, `VISTA_PREVIA=1` (noindex + robots Disallow). Locally: `SITIO_URL=https://kaizuser.github.io SITIO_BASE=/misky-wayra VISTA_PREVIA=1 npm run build`. Production: Cloudflare + `miskywayra.com` (above).

---

## 8. Photos

- **Photo session delivered (Nov 12, 2026):** 95 edited JPGs from the family's photographer (zips in `fotos-drive-cabañas/`, extracted to `fotos-originales/drive/`, both gitignored): `Sumac` 41, `Misky` 32, `Jardin_y_Pileta` 22. All vertical **1080×1620 exports**, soft in full screen: **full resolution requested** (1707×2560 verticals / 2560×1707 horizontals, JPG 85–90 sRGB, same names). When they arrive, replace the files in `src/assets/cabanas/<slug>/` with the same names.
- **Second delivery (Nov 13, 2026): "Redimensionadas"** (105 verticals 1707×2560 + 10 horizontals 2560×1707, renamed `1000567xxx.jpg` / `1100567xxx.jpg`, extracted to `fotos-originales/alta/`). The verticals were **upscaled in Photoshop from the 1080 exports**: no real new detail (measured: down-and-up-scaling loses about what an upscale of the old 1080 loses; 100% crops look the same), but a slightly more natural color and a bit crisper in full screen. The 10 horizontals are real, sharp and natural-colored. **`fotos-originales/alta/equivalencias.json`** maps every new name to its old name and where it's used (93 pairs, verified by eye on side-by-side sheets), lists the 12 new photos with no old equivalent, and the 2 old ones that didn't come (Sumac_bano_02, Sumac_dormitorio_13). Matching method: 24×36 greyscale fingerprints + visual check (crops/edits differ, the numbers alone misfire).
- **Camera originals exist only for exteriors** (Nov 21, 2026; test file was a 6000×4000 Lightroom export from a Nikon NEF, natural edit). **Interiors stay as the Redimensionadas** (all 41 in-use interiors swapped on Nov 21, same file names, q88): slightly better color and full-screen than the 1080s; the carousels show ~1100 real px, which both versions cover.
- Two edit styles: a newer warm, shallow-depth series (Sumaq dormitorio_06–13, detalle_lampara, bano_03) is excellent; the rest (most of Misky) is saturated HDR with wide-angle distortion → one consistent, warmer, less saturated grade is pending.
- In use: the cottage carousels (copied as-is, lowercase names). Best garden/pool picks for the home story and the Galería: Jardin_11 (Uritorco), Jardin_12, Jardin_08, Jardin_09, Pileta_01, Pileta_03, Fogon_02, Jardin_05.
- Temporary heroes: home `src/assets/home/hero.jpg` (pool, deck and the Uritorco from Sumaq's roof), Sumaq `hero-sumac.jpg` (IMG_0389 frontal façade, also the default OG image), Misky `cabanas/misky-wayra/hero.jpg` (IMG_0416).
- **Third delivery (Nov 21, 2026): 56 exterior camera originals** (Nikon, ~6000×4000, natural edit, one overcast day: very consistent), in `fotos-originales/exteriores/Misky Wayra exterior nuevas/`. **`fotos-originales/exteriores/seleccion.json`** maps each `src/assets` file to its original. Used: the three heroes, the home story (12), the two "La casa" carousels (6 + 6: Sumaq front/dome entrance/roses/yellow flowers/window/pool; Misky gallery/tiles/barbecue/jasmine/trees/side path). Watch out: **a blue pool hose is coiled on the deck in most pool shots** (3509, 3454, 3435 in the shade at the right): ask the photographer to remove it in Lightroom if a pool photo becomes prominent. Also 3529 (the entrance sign) shows the mother's phone number.
- **Cleanup (Nov 21, 2026):** `fotos-originales/` keeps **only the originals of photos the site uses** (104: `alta/` 40 interiors, `drive/` 21 = the 19 sunny garden photos + Sumaq_bano_02 and Sumaq_dormitorio_13, `exteriores/` 43); 167 unused were deleted (486 MB), plus the old phone photos (`home/`, `cabanas/`) and the Drive zips. Each site photo was traced to its original (exteriores by `seleccion.json`, the rest by fingerprint, all matches < 8). The complete deliveries remain in the family's Drive. `equivalencias.json` and `seleccion.json` stay as the map.
- **Cleanup 2 (Nov 25, 2026):** `fotos-originales/` = only the originals of photos the site uses (120 files, 930 MB → ~860 MB after videos): `alta/` 60 (Redimensionadas interiors), `celular/` 7 (family phone photos: IMG_0451 home hero, IMG_0388 Sumaq hero, IMG_0377, IMG_6441, IMG_6431, IMG_6438, IMG_0360), `drive/` 21, `exteriores/` 32 (camera). Deleted: the full re-downloaded deliveries (`todas/`, ~400 photos + videos), replaced camera shots (old heroes 3435/3479/3425, old story photos), `cambios/` boards and the root zips. Every site photo was traced to its original by fingerprint (crops tried at several offsets) before deleting; `seleccion.json` had stale hero entries (it still said DSC_3435/3479 for the home/Sumaq heroes), fixed. Everything deleted is still in the family's Drive.
- **Warm grade (Nov 25, 2026):** the overcast camera shots (and a few flat Redimensionadas) were graded toward the home hero's sunny warmth, in Lab: greens rotated toward the hero's yellow-green (~106°), vibrance that skips greys, highlights (white overcast sky) and blues (pool, blue-cast floors), +6 b warmth in the midtones only, midtones slightly lighter (gamma 0.84–0.95, more for dark shots), each photo's vibrance searched so its midtone chroma reaches ~37 (cap 1.6). Crops (`-4x5`, `hero-vertical`, `misky-parrilla-2x3`) use the exact parameters of their full photo so they match. Graded: Misky hero, the home story's camera shots + Jardin_06/11, both La casa carousels' camera shots, misky_galeria_02 and misky_parrilla_01. The white overcast sky stays white (no sky replacement: real content). Second pass the same day: the 14 Galería camera shots, the Galería and Ubicación heroes (+ vertical crops), the home story's Sumaq photos (Sumac_frente_01, Pileta_04, Jardin_09, Pileta_02) and the Misky carousel's other edits (misky_frente_01, galeria_04, parrilla_02; galeria_03 with `DESAZUL`: blue casts below L 75 cut to 35% chroma, warmth 4, so its floor turns neutral grey). Still ungraded: the Galería's sunny first-delivery and phone photos, Sumaq's hero, the interiors. Already-edited photos take it well: vibrance adapts to each photo's chroma (a saturated one only gets the green/warmth shift). Ungraded versions are in git history; script: scratchpad `calidez.mjs` (not kept: re-derive from this note).
- Rules: start from originals (never WhatsApp copies); masters in `src/assets` ≤ 2560px (JPEG q88 via sharp; bigger files make `astro dev` slow); Astro generates AVIF/WebP. Remove distractions (hose, car, neighbors' roofs) where possible.

---

## 9. Explored and rejected (don't repeat)

- **The "crafty" aesthetic as a whole** (Oct–Nov 1, 2026): eave dividers (`Alero`), arch/circle photo frames with outlines, volutas along a trip line, dashed paths, Fraunces + Figtree, per-house type weights. Replaced by the editorial aesthetic (Nov 2). Code in git history (`v0.1-balance` and later).
- **Cottage page as a "trip"** (numbered stops along a drawn line) and then as photo compositions ("secciones"): the compositions moved to the home; cottage pages became informative (visitors there compare and decide).
- **Old home** (story hero with arch/circle windows, Encuentro, Frente a frente comparison table, Lo que comparten, ¿Cuándo venís?): replaced by the photo story.
- **Floating pill nav + mobile thumb bar** (`Nav.astro`): replaced by the strip; one nav on phones.
- **Emblem drawn with code** (several sketches): too stiff. Temporary `Frame.svg` emblem in use.
- **Hero options:** single arch with the Uritorco (too minimal), one arch split in two (too small), B1 two photos with eave edges (too generic, "too AI-generated").
- **Title over the sky** in heroes: white clouds kill contrast. Cottage heroes put the text low, over a gradient that only touches the ground.
- **Gradient blend between two different photos:** muddy middle; use a clean cut.
- **`escalones` composition** (two parallel staircases of six photos, right to left): removed Nov 21, 2026, the developer's call ("redundant, the idea wasn't solid"); the home story has enough photos in three parts.
- **Fraunces `WONK` axis:** does nothing in upright styles.
- **Nav hover ideas** (underlines, dots, etc.): all rejected; the full-height color fade was chosen.
- **Dark footer with link columns:** too corporate. A big centered footer: too tall.
- **Embedded Google Maps iframe:** heavy; a link that opens the Maps app instead.
- **Online check-in, booking engine, forms, published prices:** no.
- **Next.js, Vue, React islands, Tailwind, Sass, GSAP:** not needed.

---

## 10. Backlog

**Next session, start here (left Dec 3, 2026; the site is live at https://miskywayra.com):**
1. **Search Console** (parents' Google account): the sitemap `https://miskywayra.com/sitemap-index.xml` was submitted Dec 3 and showed "No se ha podido obtener" (normal at first; Googlebot gets 200). Check it reads "Correcto" with 5 URLs; if still failing after 3–4 days, look at the error detail. Indexing was requested for the home and both cottages.
2. **From ~Dec 17–24:** review Search Console together: indexed pages, queries, clicks; adjust page texts if a query shows up that the page doesn't answer.
3. **Accounts:** add a parent as member of the Cloudflare account (Manage Account → Members); the developer to be added as owner in Search Console (Configuración → Usuarios y permisos).
4. **The father** handles the Google profile (category hotel → "Cabaña" / "Complejo de cabañas", website `https://miskywayra.com`) and the link in the Instagram bio (`miskywayra.com`): ask whether it's done.
5. **When photos arrive:** the new session (sunny, vertical hero twins, no hose/people, full resolution; brief below) → swap heroes, re-run Lighthouse.
6. **Optional:** turn off the GitHub Pages preview (redundant now; noindex, harmless); register `miskywayra.com.ar` only to redirect; same name on Airbnb (Sumaq is "Misky Wayra II"); `/tu-llegada` guest page; definitive emblem.


**Lighthouse Dec 2, 2026 (phone / desktop):** home 92 / 100, Sumaq 91 / 99, Misky 95 / 100, Entorno 96 / 100, Ubicación 98 / 100; accessibility, best practices and SEO 100 everywhere; CLS 0; TBT 0. **Baseline moved:** the Nov 25 build re-measured the same day on the updated Chromium gives home 92 / Sumaq 92, so the lower numbers vs Nov 24 are the tool, not the site. On phones the LCP element is the hero's text (Chrome ignores full-viewport images as LCP), so anything that delays the hero text (fonts) costs points. **Fonts:** preload only the upright Serif and Sans; the Sans italic (hero subtitles) is a separate static 400 face (`--font-instrument-sans-italica`, 18 KB) and is never preloaded: the variable italic (61 KB) preloaded on every page cost the home/Sumaq ~0.3 s of LCP. Also checked in the build: titles ≤ 60, descriptions ≤ 160, one h1, canonical, OG image, `lang="es-AR"`, alts everywhere, 0 broken internal links, sitemap + robots. Script: `npx lighthouse@12 …` (section 7).

**Lighthouse Nov 24, 2026 (after the Misky/Sumaq/gallery additions), phone / desktop:** home 95 / 100, Sumaq 99 / 100, Misky 98 / 100, Galería 97 / 100, Ubicación 99 / 100; accessibility, best practices and SEO 100 everywhere; CLS 0; TBT 0 (one 60 ms run). Carousel photos are lazy: adding photos doesn't change the first load.

**State (Nov 21, 2026): the site is essentially done.** Final mobile Lighthouse: home 95, Sumaq 99, Misky 98, Galería 97, Ubicación 99 (accessibility, best practices and SEO 100 everywhere; CLS 0); 0 broken internal links; every page has its share image (the home uses Sumaq's façade).

**Live since Dec 3, 2026 at https://miskywayra.com.** Next: check Search Console in 2–3 weeks (indexing, queries); Google profile category (hotel → cabins) and the site link. Optional: a redirect if the URL should say `sumaq-mayu`.

**Next photo session (Dec 2, 2026, the developer's call: the phone heroes look bad because they're vertical crops of horizontal photos):** ask for a **vertical (9:16 or 2:3) twin of every hero shot**, from the same spot and moment as the horizontal one, subject centered with sky above for the text-free top and calm ground at the bottom for the title (the lower third gets the gradient + name). Sunny day, no pool hose, no people. Heroes: home (the park with the Uritorco), Sumaq front, Misky front, Galería (pool through flowers), Ubicación (sierras from the deck). Then `hero-vertical.jpg` stops being a crop.

**Confirmed by the family (Dec 2, 2026):** the cottage facts as they are on the site (beds, guests, streaming, booking steps) and the Ubicación texts. Still outside the site: the same name on Google/Booking/Airbnb (Sumaq is "Misky Wayra II" on Airbnb).

**Later / ideas:**
- Home story with both houses (Misky first, then Sumaq, the park, the surroundings).
- Unlisted `/tu-llegada` guest page (`noindex`): check-in/out, exact directions, what to bring, rules, local tips.
- Definitive emblem (maybe a designer).
- "The page feels alive" (ambient motion, the place's real time of day, a night wink to the Uritorco UFO lore): only after structure and photos are final. Rules: almost subliminal, never moves text being read or the WhatsApp button, `transform`/`opacity` only, off under reduced motion, no sound.
