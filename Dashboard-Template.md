# OpenCity Dashboard Styleguide and Template

## Colour system

### Brand

| Token | Name | Hex | Usage |
| --- | --- | --- | --- |
| `accent-1` | Forest | `#426133` | Primary brand colour; carries 60–70% of brand weight |
| logo green | Leaf | `#5E8B48` | Logo and supporting decoration |
| `accent-2` | Lime | `#C8E537` | Text and links on dark green or black surfaces |
| `accent-6` | Sun | `#FFD527` | Social icons, alerts, deadlines, active states |
| deep red | Brick | `#A62635` | Errors and destructive actions |
| contrast | Rose | `#BD1E1E` | Approved large accent areas |

A dashboard may add **one or two** subdomain accent colours of its own, used only for CTA buttons,
links and specific UI highlights. Everything else comes from the palette above.

### Neutrals (derived)

| Token | Hex | Usage |
| --- | --- | --- |
| `ink` | `#1A1A1A` | Text |
| `gray-600` | `#616161` | Muted text |
| `gray-300` | `#C1C1C1` | Borders |
| `gray-100` | `#F0F0F0` | Surfaces |

Pure black `#000000` remains the dark footer background. `#F8EEDD` (warm neutral) stays available
as an optional light footer surface.

### State tints (derived)

| Token | Hex | Usage |
| --- | --- | --- |
| `forest-tint` | `#EEF3EA` | Selected states |
| `sun-tint` | `#FFF8D6` | Notices |
| `brick-tint` | `#FAECEB` | Errors |

### The semantic layer

Components consume the palette through semantic custom properties rather than raw brand names, so a
subdomain can retheme without touching component CSS:

```css
--color-primary:    var(--forest);
--color-accent:     var(--sun);
--color-danger:     var(--brick);
--color-text:       var(--ink);
--color-text-muted: var(--gray-600);
--color-border:     var(--gray-300);
```

Both snippets below declare the full brand, neutral and semantic sets on their root element.

## Typography

- **Manrope:** headings, navigation, buttons, labels, and other interface text.
- **PT Sans:** descriptions, supporting labels, taglines, licences, and body copy.
- Both snippets load the fonts from Google Fonts and provide generic sans-serif fallbacks.

## Spacing and responsive behaviour

- Desktop component padding: `32px` horizontal.
- Mobile component padding: `16px`.
- The header switches to a two-row layout below `700px`; identity and menu remain on the first row,
  while “Dashboards” occupies the full second row.
- The footer changes from its four-column desktop grid to a single column below `800px`.
- Interactive targets are at least `44px` and use visible keyboard focus outlines.

## Header

The masthead is white and full-width, and sits directly above a Forest title band that introduces
the dashboard.

Its three-column grid uses equal flexible outer columns, which keeps “Dashboards” centred to the
full header rather than centred between the logo and menu.

**Identity (left).** “A joint initiative of”, then the OpenCity logo beside the partner logo. Both
logos link to their own sites.

**Dashboards (centre).** Links back to the OpenCity Dashboards page at `https://dashboards.opencity.in/`.

**Menu (right).** The hamburger holds the main OpenCity navigation: Datasets, Explainers, Analysis,
Jams, About Us, Donate and Apps. It no longer carries dashboard-local routes — those belong in the
dashboard's own page furniture. Donate is tinted Brick, matching opencity.in.

**Title band.** A Forest `#426133` band below the masthead carries the dashboard's `h1` in white and
a one-paragraph description in PT Sans. Replace both with the dashboard's own copy.

<img alt="OpenCity dashboard header preview" src="https://github.com/user-attachments/assets/77ce866e-b153-470b-9860-fac5c9e082be" />

### Header HTML

```html
<!doctype html>
<html lang="en-GB">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>OpenCity dashboard header</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Manrope:wght@600;700;800&family=PT+Sans:wght@400;700&display=swap');

.oc-dashboard-header{
  --forest:#426133;--leaf:#5e8b48;--lime:#c8e537;--sun:#ffd527;--brick:#a62635;
  --ink:#1a1a1a;--gray-600:#616161;--gray-300:#c1c1c1;--gray-100:#f0f0f0;--paper:#fff;
  --color-primary:var(--forest);--color-accent:var(--sun);--color-danger:var(--brick);
  --color-text:var(--ink);--color-text-muted:var(--gray-600);--color-border:var(--gray-300);
  box-sizing:border-box;width:100%;background:var(--paper);color:var(--color-text);font-family:"Manrope",sans-serif}
.oc-dashboard-header *{box-sizing:inherit}
.oc-dashboard-header p{margin:0}
.oc-dashboard-header img{display:block;max-width:100%;height:auto}

.oc-dashboard-header__bar{display:grid;grid-template-columns:minmax(0,1fr) auto minmax(0,1fr);align-items:center;gap:24px;padding:24px 32px}
.oc-dashboard-header__identity{justify-self:start;min-width:0}
.oc-dashboard-header__eyebrow{display:block;margin-bottom:8px;color:var(--color-text-muted);font:400 12px/1.2 "PT Sans",sans-serif}
.oc-dashboard-header__brands{display:flex;align-items:center;gap:14px}
.oc-dashboard-header__logo{width:116px}
.oc-dashboard-header__partner{display:grid;min-width:92px;height:30px;padding:0 10px;place-items:center;border:1px solid var(--color-border);border-radius:4px;color:var(--color-primary);font-size:12px;font-weight:700;text-decoration:none;white-space:nowrap}
.oc-dashboard-header__title{margin:0;font-size:clamp(22px,2.2vw,28px);line-height:1.2;text-align:center}
.oc-dashboard-header__title a{color:var(--color-primary);font-weight:800;text-decoration:none}
.oc-dashboard-header__title a:hover{text-decoration:underline;text-underline-offset:4px}

.oc-dashboard-header__state{position:absolute;width:1px;height:1px;overflow:hidden;clip-path:inset(50%);white-space:nowrap}
.oc-dashboard-header__open{display:grid;justify-self:end;width:44px;height:44px;padding:8px;place-items:center;cursor:pointer}
.oc-dashboard-header__open svg,.oc-dashboard-header__close svg{display:block;stroke:currentColor}
.oc-dashboard-header__state:focus-visible+.oc-dashboard-header__open,.oc-dashboard-header :focus-visible{outline:2px solid var(--color-primary);outline-offset:3px}
.oc-dashboard-header__nav{display:none;position:fixed;inset:0;z-index:100;padding:24px 32px;overflow-y:auto;background:var(--paper)}
.oc-dashboard-header__state:checked~.oc-dashboard-header__nav{display:block}
.oc-dashboard-header__close{display:grid;width:44px;height:44px;margin-left:auto;padding:8px;place-items:center;cursor:pointer}
.oc-dashboard-header__nav ul{display:grid;gap:20px;max-width:420px;margin:40px auto 0;padding:0;list-style:none;font-size:clamp(20px,3vw,32px)}
.oc-dashboard-header__nav a{color:var(--color-text);text-decoration:none}
.oc-dashboard-header__nav a:hover{text-decoration:underline;text-decoration-color:var(--color-primary)}
.oc-dashboard-header__donate{color:var(--color-danger)}

.oc-dashboard-header__hero{padding:28px 32px 32px;background:var(--color-primary);color:var(--paper)}
.oc-dashboard-header__hero-title{margin:0;font:800 clamp(26px,3.4vw,40px)/1.15 "Manrope",sans-serif}
.oc-dashboard-header__hero-text{max-width:110ch;margin-top:16px!important;color:#f3f3f3;font:400 15px/1.5 "PT Sans",sans-serif}

@media(max-width:700px){
  .oc-dashboard-header__bar{grid-template-columns:1fr auto;gap:16px;padding:16px}
  .oc-dashboard-header__title{grid-column:1/-1;grid-row:2;text-align:left}
  .oc-dashboard-header__logo{width:102px}
  .oc-dashboard-header__nav{padding:16px}
  .oc-dashboard-header__hero{padding:24px 16px}
}
</style>
</head>
<body style="margin:0">
<header class="oc-dashboard-header">
  <div class="oc-dashboard-header__bar">
    <div class="oc-dashboard-header__identity">
      <span class="oc-dashboard-header__eyebrow">A joint initiative of</span>
      <div class="oc-dashboard-header__brands">
        <a href="https://opencity.in/" aria-label="OpenCity home"><img class="oc-dashboard-header__logo" src="https://opencity.in/wp-content/uploads/2025/06/open-city-logo.png" width="180" height="52" alt="OpenCity"></a>
        <!-- Replace this placeholder with the partner logo, linked to the partner site. -->
        <a class="oc-dashboard-header__partner" href="https://example.org/">Partner logo</a>
      </div>
    </div>

    <p class="oc-dashboard-header__title"><a href="https://dashboards.opencity.in/">Dashboards</a></p>

    <input class="oc-dashboard-header__state" type="checkbox" id="oc-dashboard-menu">
    <label class="oc-dashboard-header__open" for="oc-dashboard-menu" aria-label="Open menu">
      <svg width="28" height="28" viewBox="0 0 28 28" fill="none" aria-hidden="true"><path d="M3 7h22M3 14h22M3 21h22" stroke-width="2" stroke-linecap="round"/></svg>
    </label>
    <nav class="oc-dashboard-header__nav" aria-label="OpenCity navigation">
      <label class="oc-dashboard-header__close" for="oc-dashboard-menu" aria-label="Close menu">
        <svg width="28" height="28" viewBox="0 0 28 28" fill="none" aria-hidden="true"><path d="m5 5 18 18M23 5 5 23" stroke-width="2" stroke-linecap="round"/></svg>
      </label>
      <ul>
        <li><a href="https://data.opencity.in/dataset">Datasets</a></li>
        <li><a href="https://opencity.in/category/explainers/">Explainers</a></li>
        <li><a href="https://opencity.in/category/analysis/">Analysis</a></li>
        <li><a href="https://opencity.in/category/jams/">Jams</a></li>
        <li><a href="https://opencity.in/about-us/">About Us</a></li>
        <li><a class="oc-dashboard-header__donate" href="https://oorvani.org/support-us" target="_blank" rel="noopener noreferrer">Donate</a></li>
        <!-- OpenCity's Apps listing page. Individual apps live on their own domains. -->
        <li><a href="https://opencity.in/apps/">Apps</a></li>
      </ul>
    </nav>
  </div>

  <!-- Replace the title and description with this dashboard's own. -->
  <div class="oc-dashboard-header__hero">
    <h1 class="oc-dashboard-header__hero-title">State of Bus Stops</h1>
    <p class="oc-dashboard-header__hero-text">Bus Stop Audit &mdash; Citizen-led Assessment (Phase 1). This dashboard presents findings from the first phase of a citizen audit of bus stops. The project aims to build community ownership and action for the government to build better bus stop infrastructure, accessibility and passenger amenities.</p>
  </div>
</header>
</body>
</html>
```

## Footer

The footer is the standard OpenCity identity block on the dark treatment, in four columns:

1. OpenCity wordmark and the “Democratising data of India’s cities” tagline.
2. Resource links: Datasets, Showcase, Explainers, Analysis, Jams, **Dashboards**.
3. Information links: About Us, Subscribe, Terms and Conditions, FAQs and Attribution, Donate, **Apps**.
4. Social profiles in Sun, then “A Programme of” and the Oorvani wordmark.

A dashboard may use `#F8EEDD` instead of the dark treatment when its visual treatment calls for a
light footer — add `class="oc-footer oc-footer--warm"` and swap the wordmark and Oorvani images for
their dark-on-light versions.

<img alt="OpenCity dashboard footer preview" src="https://github.com/user-attachments/assets/0eaee7d3-04e3-4f6b-ab1b-a2a608ea6062" />

### Footer HTML

```html
<!doctype html>
<html lang="en-GB">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>OpenCity dashboard footer</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Manrope:wght@600;700&family=PT+Sans:wght@400;700&display=swap');

.oc-footer{
  --forest:#426133;--leaf:#5e8b48;--lime:#c8e537;--sun:#ffd527;--brick:#a62635;
  --ink:#000;--gray-600:#616161;--gray-300:#c1c1c1;--gray-100:#f0f0f0;--paper:#fff;
  --surface:var(--ink);--on-surface:var(--lime);
  box-sizing:border-box;width:100%;padding:48px 32px;background:var(--surface);color:var(--on-surface);font:400 16px/1.45 "PT Sans",sans-serif}
.oc-footer *{box-sizing:inherit}
.oc-footer a{color:inherit;text-decoration:none}
.oc-footer a:hover{text-decoration:underline;text-underline-offset:3px}
.oc-footer :focus-visible{outline:2px solid var(--sun);outline-offset:3px}
.oc-footer ul{margin:0;padding:0;list-style:none}
.oc-footer img{display:block;max-width:100%;height:auto}
.oc-footer p{margin:0}
.oc-footer nav{font-family:"Manrope",sans-serif;font-size:15px}

.oc-footer__inner{display:grid;grid-template-columns:1.5fr 1fr 1.2fr 1.1fr;gap:40px 48px;max-width:1340px;margin:auto}
.oc-footer__wordmark{width:260px}
.oc-footer__tagline{margin-top:20px!important;font-weight:700}
.oc-footer__menu ul{display:grid;gap:18px}
.oc-footer__social{display:flex;gap:18px;margin-bottom:56px!important;color:var(--sun)}
.oc-footer__social a,.oc-footer__social svg{display:block;width:26px;height:26px}
.oc-footer__social svg{fill:currentColor}
.oc-footer__programme{margin-bottom:14px!important;font-family:"Manrope",sans-serif;font-size:15px}
.oc-footer__oorvani{width:230px}
.oc-sr-only{position:absolute;width:1px;height:1px;overflow:hidden;clip-path:inset(50%);white-space:nowrap}

/* Optional light treatment: add class "oc-footer--warm" to the <footer>. */
.oc-footer--warm{--surface:#f8eedd;--on-surface:var(--forest)}
.oc-footer--warm .oc-footer__social{color:var(--forest)}

@media(max-width:800px){
  .oc-footer{padding:32px 16px}
  .oc-footer__inner{grid-template-columns:1fr;gap:32px}
  .oc-footer__social{margin-bottom:24px!important}
}
</style>
</head>
<body style="margin:0">
<footer class="oc-footer">
  <div class="oc-footer__inner">
    <div>
      <a href="https://opencity.in/" aria-label="OpenCity home"><img class="oc-footer__wordmark" src="https://opencity.in/wp-content/uploads/2025/06/open-city_dark-background-wordmark-e1753117830698-1024x357.png" width="1024" height="357" alt="OpenCity" loading="lazy"></a>
      <p class="oc-footer__tagline">Democratising data of India&rsquo;s cities</p>
    </div>

    <nav class="oc-footer__menu" aria-label="OpenCity resources">
      <ul>
        <li><a href="https://data.opencity.in/dataset">Datasets</a></li>
        <li><a href="https://opencity.in/category/showcase/">Showcase</a></li>
        <li><a href="https://opencity.in/category/explainers/">Explainers</a></li>
        <li><a href="https://opencity.in/category/analysis/">Analysis</a></li>
        <li><a href="https://opencity.in/category/jams/">Jams</a></li>
        <li><a href="https://dashboards.opencity.in/">Dashboards</a></li>
      </ul>
    </nav>

    <nav class="oc-footer__menu" aria-label="OpenCity information">
      <ul>
        <li><a href="https://opencity.in/about-us/">About Us</a></li>
        <li><a href="https://opencity.in/subscribe/">Subscribe</a></li>
        <li><a href="https://opencity.in/terms-and-conditions/">Terms and Conditions</a></li>
        <li><a href="https://opencity.in/faqs/">FAQs and Attribution</a></li>
        <li><a href="https://oorvani.org/support-us" target="_blank" rel="noopener noreferrer">Donate</a></li>
        <!-- OpenCity's Apps listing page. Individual apps live on their own domains. -->
        <li><a href="https://opencity.in/apps/">Apps</a></li>
      </ul>
    </nav>

    <div>
      <ul class="oc-footer__social" aria-label="OpenCity social media">
        <li><a href="https://x.com/opencity_in" target="_blank" rel="noopener noreferrer nofollow"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M13.98 10.62 20.54 3h-1.55l-5.7 6.62L8.75 3H3.5l6.88 10.01L3.5 21h1.55l6.02-6.99L15.87 21h5.24l-7.13-10.38Zm-2.13 2.48L5.61 4.17H8l10.99 15.71H16.6l-4.75-6.78Z"/></svg><span class="oc-sr-only">X</span></a></li>
        <li><a href="https://www.linkedin.com/company/74925255" target="_blank" rel="noopener noreferrer nofollow"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M19.7 3H4.3A1.3 1.3 0 0 0 3 4.3v15.4A1.3 1.3 0 0 0 4.3 21h15.4a1.3 1.3 0 0 0 1.3-1.3V4.3A1.3 1.3 0 0 0 19.7 3ZM8.34 18.34H5.67V9.75h2.67v8.59ZM7 8.57a1.55 1.55 0 1 1 0-3.1 1.55 1.55 0 0 1 0 3.1Zm11.34 9.77h-2.67v-4.18c0-1-.02-2.28-1.39-2.28-1.39 0-1.6 1.09-1.6 2.21v4.25h-2.67V9.75h2.56v1.17h.04a2.8 2.8 0 0 1 2.53-1.39c2.7 0 3.2 1.78 3.2 4.1v4.71Z"/></svg><span class="oc-sr-only">LinkedIn</span></a></li>
        <li><a href="https://instagram.com/opencity.in" target="_blank" rel="noopener noreferrer nofollow"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 4.62c2.4 0 2.69.01 3.64.05.88.04 1.35.19 1.67.31.42.17.72.36 1.03.68.32.31.51.61.68 1.03.12.32.27.8.31 1.67.04.95.05 1.24.05 3.64s-.01 2.69-.05 3.64c-.04.88-.19 1.35-.31 1.67-.17.42-.36.72-.68 1.03-.31.32-.61.51-1.03.68-.32.12-.8.27-1.67.31-.95.04-1.24.05-3.64.05s-2.69-.01-3.64-.05c-.88-.04-1.35-.19-1.67-.31a3.77 3.77 0 0 1-1.03-.68c-.32-.31-.51-.61-.68-1.03-.12-.32-.27-.8-.31-1.67-.04-.95-.05-1.24-.05-3.64s.01-2.69.05-3.64c.04-.88.19-1.35.31-1.67.17-.42.36-.72.68-1.03.31-.32.61-.51 1.03-.68.32-.12.8-.27 1.67-.31.95-.04 1.24-.05 3.64-.05ZM12 3c-2.44 0-2.75.01-3.71.05-.96.05-1.61.2-2.19.42a5.56 5.56 0 0 0-2.63 2.63c-.22.58-.37 1.23-.42 2.19C3.01 9.25 3 9.56 3 12s.01 2.75.05 3.71c.05.96.2 1.61.42 2.19a5.56 5.56 0 0 0 2.63 2.63c.58.22 1.23.37 2.19.42.96.04 1.27.05 3.71.05s2.75-.01 3.71-.05c.96-.05 1.61-.2 2.19-.42a5.56 5.56 0 0 0 2.63-2.63c.22-.58.37-1.23.42-2.19.04-.96.05-1.27.05-3.71s-.01-2.75-.05-3.71c-.05-.96-.2-1.61-.42-2.19a5.56 5.56 0 0 0-2.63-2.63c-.58-.22-1.23-.37-2.19-.42C14.75 3.01 14.44 3 12 3Zm0 4.38A4.62 4.62 0 1 0 12 16.62 4.62 4.62 0 0 0 12 7.38ZM12 15a3 3 0 1 1 0-6 3 3 0 0 1 0 6Zm4.8-8.88a1.08 1.08 0 1 0 0 2.16 1.08 1.08 0 0 0 0-2.16Z"/></svg><span class="oc-sr-only">Instagram</span></a></li>
      </ul>
      <p class="oc-footer__programme">A Programme of</p>
      <a href="https://oorvani.org/" aria-label="Oorvani Foundation"><img class="oc-footer__oorvani" src="https://opencity.in/wp-content/uploads/2025/06/white-oorvani-with-tagline.png" width="997" height="352" alt="Oorvani &mdash; Empowering Citizens" loading="lazy"></a>
    </div>
  </div>
</footer>
</body>
</html>
```

## Optional additions

A dashboard that publishes data under a specific licence should add it as the last element
inside the footer:

```html
<p class="oc-footer__licence">Data are licensed under CC BY-NC-SA 4.0 and ODbL. See our
  <a href="https://opencity.in/faqs/">FAQs</a> for details.</p>
```

```css
.oc-footer__licence{grid-column:1/-1;padding-top:24px;border-top:1px solid #2b2b2b;color:var(--paper);font-size:14px;text-align:center}
.oc-footer__licence a{text-decoration:underline}
```

## Customisation checklist

Before publishing a dashboard:

- Replace every `Partner logo` placeholder with the correct organisation logo, link and meaningful
  alternative text.
- Replace the title-band heading and description with the dashboard's own.
- Confirm the data licence and attribution text for the project.
- Add at most two approved project accent colours and verify accessible contrast.
- Retain the OpenCity logo, tagline, standard links, social links, and Oorvani attribution.
- Test the header menu and both components at desktop and mobile widths.
- If these snippets are inserted into an existing document, move the `<style>` block into the project
  stylesheet and use only the `<header>` or `<footer>` element rather than nesting another document.