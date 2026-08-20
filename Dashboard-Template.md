# OpenCity Dashboard Styleguide and Template

## Colour system

| Role | Colour | Hex | Usage |
| --- | --- | --- | --- |
| Primary | Forest | `#426133` | Primary branding, selected states, focus treatment |
| Decorative green | Leaf | `#5E8B48` | Logo and supporting decoration |
| On-dark accent | Lime | `#C8E537` | Footer links and text on dark surfaces |
| Alert accent | Sun | `#FFD527` | Social icons, alerts, and deadlines |
| Danger | Brick | `#A62635` | Errors and destructive actions |
| Large accent | Rose | `#BD1E1E` | Approved large accent areas |
| Warm surface | Warm neutral | `#F8EEDD` | Dashboard surfaces and optional light footer treatment |
| Text | Ink | `#000000` | Primary text and dark footer background |
| Paper | White | `#FFFFFF` | Header and light-on-dark text |

Neutral greys and state tints should be derived from these colours. Do not introduce unrelated colours.

## Typography

- **Manrope:** headings, navigation, buttons, labels, and other interface text.
- **PT Sans:** descriptions, supporting labels, taglines, licences, and body copy.
- Both snippets load the fonts from Google Fonts and provide generic sans-serif fallbacks.

## Spacing and responsive behaviour

- Desktop component padding: `32px`.
- Mobile component padding: `16px`.
- The header switches to a two-row layout below `700px`; identity and menu remain on the first row, while “Dashboards” occupies the full second row.
- The footer changes from its desktop grids to a single-column layout below `800px`.
- Project links remain in two columns until `420px`, then stack into one column.
- Interactive targets use visible keyboard focus outlines.

## Header

The masthead is white and full-width. Its three-column grid uses equal flexible outer columns, which keeps “Dashboards” centred to the full header rather than centred between the logo and menu.

The left identity area contains:

1. “A joint initiative of”.
2. The OpenCity logo.
3. A divider and replaceable partner-logo placeholder.

The right side contains a menu trigger. The included CSS-only menu provides Home, About this project, Data & Sources, and Methodology as starter routes.

<img alt="OpenCity dashboard header preview" src="https://github.com/user-attachments/assets/7dc8c629-e4d8-47e5-8c80-424c4baaf405" />

### Header HTML

```html
<!doctype html>
<html lang="en-GB">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>OpenCity dashboard header</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Manrope:wght@600;700&family=PT+Sans:wght@400;700&display=swap');

.oc-dashboard-header{--forest:#426133;--ink:#111;--paper:#fff;box-sizing:border-box;width:100%;background:var(--paper);color:var(--ink);font-family:"Manrope",sans-serif}
.oc-dashboard-header *{box-sizing:inherit}
.oc-dashboard-header__bar{display:grid;grid-template-columns:minmax(0,1fr) auto minmax(0,1fr);align-items:center;gap:24px;padding:32px}
.oc-dashboard-header__identity{justify-self:start;min-width:0}
.oc-dashboard-header__eyebrow{display:block;margin-bottom:5px;color:#555;font:400 12px/1.2 "PT Sans",sans-serif}
.oc-dashboard-header__brands{display:flex;align-items:center;gap:12px}
.oc-dashboard-header__logo{display:block;width:116px;height:auto}
.oc-dashboard-header__divider{width:1px;height:28px;background:#d1d1d1}
.oc-dashboard-header__partner{display:grid;min-width:92px;height:32px;padding:0 10px;place-items:center;border:1px solid #bdbdbd;border-radius:4px;color:var(--forest);font-size:12px;font-weight:700;white-space:nowrap}
.oc-dashboard-header__title{margin:0;color:var(--forest);font-size:clamp(20px,2vw,26px);line-height:1.2;text-align:center}
.oc-dashboard-header__state{position:absolute;width:1px;height:1px;overflow:hidden;clip-path:inset(50%);white-space:nowrap}
.oc-dashboard-header__open{display:grid;justify-self:end;width:44px;height:44px;padding:8px;place-items:center;cursor:pointer}
.oc-dashboard-header__open svg,.oc-dashboard-header__close svg{display:block;stroke:currentColor}
.oc-dashboard-header__state:focus-visible+.oc-dashboard-header__open,.oc-dashboard-header :focus-visible{outline:2px solid var(--forest);outline-offset:3px}
.oc-dashboard-header__nav{display:none;position:fixed;inset:0;z-index:100;padding:32px;background:var(--paper)}
.oc-dashboard-header__state:checked~.oc-dashboard-header__nav{display:block}
.oc-dashboard-header__close{display:grid;width:44px;height:44px;margin-left:auto;padding:8px;place-items:center;cursor:pointer}
.oc-dashboard-header__nav ul{display:grid;gap:20px;max-width:420px;margin:40px auto 0;padding:0;list-style:none;font-size:clamp(20px,3vw,32px)}
.oc-dashboard-header__nav a{color:var(--ink);text-decoration:none}
.oc-dashboard-header__nav a:hover{text-decoration:underline;text-decoration-color:var(--forest)}

@media(max-width:700px){
  .oc-dashboard-header__bar{grid-template-columns:1fr auto;gap:16px;padding:16px}
  .oc-dashboard-header__title{grid-column:1/-1;grid-row:2}
  .oc-dashboard-header__logo{width:102px}
  .oc-dashboard-header__nav{padding:16px}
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
        <span class="oc-dashboard-header__divider" aria-hidden="true"></span>
        <!-- Replace this placeholder with the partner logo. -->
        <span class="oc-dashboard-header__partner">Partner logo</span>
      </div>
    </div>

    <p class="oc-dashboard-header__title">Dashboards</p>

    <input class="oc-dashboard-header__state" type="checkbox" id="oc-dashboard-menu">
    <label class="oc-dashboard-header__open" for="oc-dashboard-menu" aria-label="Open menu">
      <svg width="28" height="28" viewBox="0 0 28 28" fill="none" aria-hidden="true"><path d="M3 7h22M3 14h22M3 21h22" stroke-width="2" stroke-linecap="round"/></svg>
    </label>
    <nav class="oc-dashboard-header__nav" aria-label="Dashboard navigation">
      <label class="oc-dashboard-header__close" for="oc-dashboard-menu" aria-label="Close menu">
        <svg width="28" height="28" viewBox="0 0 28 28" fill="none" aria-hidden="true"><path d="m5 5 18 18M23 5 5 23" stroke-width="2" stroke-linecap="round"/></svg>
      </label>
      <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/about/">About this project</a></li>
        <li><a href="/data/">Data &amp; Sources</a></li>
        <li><a href="/methodology/">Methodology</a></li>
      </ul>
    </nav>
  </div>
</header>
</body>
</html>
```

## Footer

The supplied footer uses the approved dark OpenCity treatment. A dashboard may instead use `#F8EEDD` when the project’s visual treatment calls for a light footer.

The footer contains two deliberately separated layers:

1. Project-specific links and an “A joint project by” partner area.
2. The standard OpenCity identity, navigation, social profiles, Oorvani attribution, and data licence.

Project links may be renamed or removed to suit the application. Full civic-tech applications can use a more project-specific footer, but OpenCity and Oorvani attribution must remain clear.

<img alt="OpenCity dashboard footer preview" src="https://github.com/user-attachments/assets/dc72d52f-04a7-49c4-833c-1440ebec545e" />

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

.oc-footer{--forest:#426133;--lime:#c8e537;--sun:#ffd527;--ink:#000;--paper:#fff;box-sizing:border-box;width:100%;padding:32px;background:var(--ink);color:var(--lime);font:400 16px/1.45 "PT Sans",sans-serif}
.oc-footer *{box-sizing:inherit}
.oc-footer a{color:inherit;text-decoration:none}.oc-footer a:hover{text-decoration:underline}.oc-footer :focus-visible{outline:2px solid var(--sun);outline-offset:3px}
.oc-footer ul{margin:0;padding:0;list-style:none}.oc-footer img{display:block;max-width:100%;height:auto}.oc-footer p{margin:0}
.oc-footer nav{font-family:"Manrope",sans-serif;font-size:14px}
.oc-footer__inner{max-width:1340px;margin:auto}
.oc-footer__project{display:grid;grid-template-columns:2fr 1fr;gap:48px;padding-bottom:32px;border-bottom:1px solid var(--forest)}
.oc-footer__project-links{display:grid;grid-template-columns:repeat(2,minmax(140px,1fr));gap:12px 40px}
.oc-footer__joint-title{margin-bottom:10px!important;font:600 14px/1.3 "Manrope",sans-serif}
.oc-footer__partners{display:flex;flex-wrap:wrap;gap:10px}
.oc-footer__partner{display:grid;min-width:126px;height:42px;padding:0 14px;place-items:center;border-radius:5px;background:var(--paper);color:var(--forest);font:700 13px/1 "Manrope",sans-serif}
.oc-footer__main{display:grid;grid-template-columns:1.35fr .7fr 1fr 1.1fr;gap:48px;padding:40px 0 28px}
.oc-footer__wordmark{width:250px}.oc-footer__tagline{margin-top:14px!important}
.oc-footer__menu ul{display:grid;gap:12px}
.oc-footer__social{display:flex;gap:16px;margin-bottom:28px!important;color:var(--sun)}
.oc-footer__social a,.oc-footer__social svg{display:block;width:28px;height:28px}.oc-footer__social svg{fill:currentColor}
.oc-footer__programme{margin-bottom:10px!important}.oc-footer__oorvani{width:220px}
.oc-footer__licence{padding-top:18px;border-top:1px solid #303b2a;color:var(--paper);font-size:14px;text-align:center}.oc-footer__licence a{text-decoration:underline}
.oc-sr-only{position:absolute;width:1px;height:1px;overflow:hidden;clip-path:inset(50%);white-space:nowrap}

@media(max-width:800px){
  .oc-footer{padding:32px 16px}
  .oc-footer__project,.oc-footer__main{grid-template-columns:1fr;gap:32px}
  .oc-footer__project-links{grid-template-columns:1fr 1fr}
}
@media(max-width:420px){.oc-footer__project-links{grid-template-columns:1fr}}
</style>
</head>
<body style="margin:0">
<footer class="oc-footer">
  <div class="oc-footer__inner">
    <section class="oc-footer__project" aria-label="Project information">
      <nav aria-label="Project links">
        <ul class="oc-footer__project-links">
          <li><a href="/about/">About this project</a></li>
          <li><a href="/methodology/">Methodology</a></li>
          <li><a href="/data/">Data &amp; Sources</a></li>
          <li><a href="/terms/">Terms of Use</a></li>
          <li><a href="/privacy/">Privacy policy</a></li>
          <li><a href="/contact/">Partner with us</a></li>
        </ul>
      </nav>
      <div>
        <p class="oc-footer__joint-title">A joint project by</p>
        <div class="oc-footer__partners">
          <!-- Replace with the collaborating organisation logo(s). -->
          <span class="oc-footer__partner">Partner logo</span>
        </div>
      </div>
    </section>

    <div class="oc-footer__main">
      <div>
        <img class="oc-footer__wordmark" src="https://opencity.in/wp-content/uploads/2025/06/open-city_dark-background-wordmark-e1753117830698-1024x357.png" width="1024" height="357" alt="OpenCity" loading="lazy">
        <p class="oc-footer__tagline">Democratising data of India&rsquo;s cities</p>
      </div>
      <nav class="oc-footer__menu" aria-label="OpenCity resources">
        <ul>
          <li><a href="https://data.opencity.in/dataset">Datasets</a></li>
          <li><a href="https://opencity.in/category/showcase/">Showcase</a></li>
          <li><a href="https://opencity.in/category/explainers/">Explainers</a></li>
          <li><a href="https://opencity.in/category/analysis/">Analysis</a></li>
          <li><a href="https://opencity.in/category/jams/">Jams</a></li>
        </ul>
      </nav>
      <nav class="oc-footer__menu" aria-label="OpenCity information">
        <ul>
          <li><a href="https://opencity.in/about-us/">About Us</a></li>
          <li><a href="https://opencity.in/subscribe/">Subscribe</a></li>
          <li><a href="https://opencity.in/terms-and-conditions/">Terms and Conditions</a></li>
          <li><a href="https://opencity.in/faqs/">FAQs and Attribution</a></li>
          <li><a href="https://oorvani.org/support-us" target="_blank" rel="noopener noreferrer">Donate</a></li>
        </ul>
      </nav>
      <div>
        <ul class="oc-footer__social" aria-label="OpenCity social media">
          <li><a href="https://x.com/opencity_in" target="_blank" rel="noopener noreferrer nofollow"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M13.98 10.62 20.54 3h-1.55l-5.7 6.62L8.75 3H3.5l6.88 10.01L3.5 21h1.55l6.02-6.99L15.87 21h5.24l-7.13-10.38Zm-2.13 2.48L5.61 4.17H8l10.99 15.71H16.6l-4.75-6.78Z"/></svg><span class="oc-sr-only">X</span></a></li>
          <li><a href="https://www.linkedin.com/company/74925255" target="_blank" rel="noopener noreferrer nofollow"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M19.7 3H4.3A1.3 1.3 0 0 0 3 4.3v15.4A1.3 1.3 0 0 0 4.3 21h15.4a1.3 1.3 0 0 0 1.3-1.3V4.3A1.3 1.3 0 0 0 19.7 3ZM8.34 18.34H5.67V9.75h2.67v8.59ZM7 8.57a1.55 1.55 0 1 1 0-3.1 1.55 1.55 0 0 1 0 3.1Zm11.34 9.77h-2.67v-4.18c0-1-.02-2.28-1.39-2.28-1.39 0-1.6 1.09-1.6 2.21v4.25h-2.67V9.75h2.56v1.17h.04a2.8 2.8 0 0 1 2.53-1.39c2.7 0 3.2 1.78 3.2 4.1v4.71Z"/></svg><span class="oc-sr-only">LinkedIn</span></a></li>
          <li><a href="https://instagram.com/opencity.in" target="_blank" rel="noopener noreferrer nofollow"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 4.62c2.4 0 2.69.01 3.64.05.88.04 1.35.19 1.67.31.42.17.72.36 1.03.68.32.31.51.61.68 1.03.12.32.27.8.31 1.67.04.95.05 1.24.05 3.64s-.01 2.69-.05 3.64c-.04.88-.19 1.35-.31 1.67-.17.42-.36.72-.68 1.03-.31.32-.61.51-1.03.68-.32.12-.8.27-1.67.31-.95.04-1.24.05-3.64.05s-2.69-.01-3.64-.05c-.88-.04-1.35-.19-1.67-.31a3.77 3.77 0 0 1-1.03-.68c-.32-.31-.51-.61-.68-1.03-.12-.32-.27-.8-.31-1.67-.04-.95-.05-1.24-.05-3.64s.01-2.69.05-3.64c.04-.88.19-1.35.31-1.67.17-.42.36-.72.68-1.03.31-.32.61-.51 1.03-.68.32-.12.8-.27 1.67-.31.95-.04 1.24-.05 3.64-.05ZM12 3c-2.44 0-2.75.01-3.71.05-.96.05-1.61.2-2.19.42a5.56 5.56 0 0 0-2.63 2.63c-.22.58-.37 1.23-.42 2.19C3.01 9.25 3 9.56 3 12s.01 2.75.05 3.71c.05.96.2 1.61.42 2.19a5.56 5.56 0 0 0 2.63 2.63c.58.22 1.23.37 2.19.42.96.04 1.27.05 3.71.05s2.75-.01 3.71-.05c.96-.05 1.61-.2 2.19-.42a5.56 5.56 0 0 0 2.63-2.63c.22-.58.37-1.23.42-2.19.04-.96.05-1.27.05-3.71s-.01-2.75-.05-3.71c-.05-.96-.2-1.61-.42-2.19a5.56 5.56 0 0 0-2.63-2.63c-.58-.22-1.23-.37-2.19-.42C14.75 3.01 14.44 3 12 3Zm0 4.38A4.62 4.62 0 1 0 12 16.62 4.62 4.62 0 0 0 12 7.38ZM12 15a3 3 0 1 1 0-6 3 3 0 0 1 0 6Zm4.8-8.88a1.08 1.08 0 1 0 0 2.16 1.08 1.08 0 0 0 0-2.16Z"/></svg><span class="oc-sr-only">Instagram</span></a></li>
        </ul>
        <p class="oc-footer__programme">A Programme of</p>
        <img class="oc-footer__oorvani" src="https://opencity.in/wp-content/uploads/2025/06/white-oorvani-with-tagline.png" width="997" height="352" alt="Oorvani — Empowering Citizens" loading="lazy">
      </div>
    </div>

    <p class="oc-footer__licence">Data are licensed under CC BY-NC-SA 4.0 and ODbL. See our <a href="https://opencity.in/faqs/">FAQs</a> for details.</p>
  </div>
</footer>
</body>
</html>
```

## Customisation checklist

Before publishing a dashboard:

- Replace every `Partner logo` placeholder with the correct organisation logo and meaningful alternative text.
- Update project routes, including About, Data & Sources, Methodology, Terms, Privacy, and contact links.
- Confirm the data licence and attribution text for the project.
- Add only approved project accent colours and verify accessible contrast.
- Retain the OpenCity logo, tagline, standard links, social links, and Oorvani attribution.
- Test the header menu and both components at desktop and mobile widths.
- If these snippets are inserted into an existing document, move the `<style>` block into the project stylesheet and use only the `<header>` or `<footer>` element rather than nesting another document.