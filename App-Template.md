# OpenCity App Styleguide and Template

This document covers full civic-tech applications that have their own identity, their own
navigation and, often, their own accounts and languages. Each app is published on **its own
domain**.

The governing principle: **an app leads with its own brand, and keeps OpenCity and Oorvani
attribution unambiguous.** The chrome in this document is what makes an app recognisably part of
OpenCity without displacing the product's own identity.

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

An app may add **one or two** subdomain accent colours of its own, used only for CTA buttons, links
and specific UI highlights. The chrome itself stays on the palette above, so that every OpenCity app
reads as part of the same family regardless of what the product does inside.

### App surfaces

| Token | Hex | Usage |
| --- | --- | --- |
| `warm-paper` | `#FEFAEF` | Masthead and menu background — a light tint of warm neutral `#F8EEDD` |
| `warm-tint` | `#F0ECE1` | Selected state in the masthead, such as the active language |
| `warm-border` | `#D8D2C4` | Dividers and outlines on warm paper |
| `surface` | `#000000` | Footer background, with Lime `#C8E537` for text on it |

### Neutrals (derived)

| Token | Hex | Usage |
| --- | --- | --- |
| `ink` | `#1A1A1A` | Text |
| `gray-600` | `#616161` | Muted text |
| `gray-300` | `#C1C1C1` | Borders |
| `gray-100` | `#F0F0F0` | Surfaces |

### State tints (derived)

| Token | Hex | Usage |
| --- | --- | --- |
| `forest-tint` | `#EEF3EA` | Selected states |
| `sun-tint` | `#FFF8D6` | Notices |
| `brick-tint` | `#FAECEB` | Errors |

### The semantic layer

Components consume the palette through semantic custom properties rather than raw brand names, so an
app can retheme without touching component CSS:

```css
--color-primary:    var(--forest);
--color-accent:     var(--sun);
--color-danger:     var(--brick);
--color-text:       var(--ink);
--color-text-muted: var(--gray-600);
--color-border:     var(--warm-border);
```

Both snippets below declare the brand and neutral sets on their root element, so an app inherits the
tokens for its own content rather than redeclaring them.

## Typography

- **Manrope:** app name, navigation, buttons, labels, and other interface text.
- **PT Sans:** descriptions, taglines, attribution, and body copy.

## Spacing and responsive behaviour

- Desktop component padding: `32px` horizontal.
- Mobile component padding: `16px`.
- Below `800px` the chrome switches to mobile padding.
- Below `620px` the masthead stacks into three rows — app name, OpenCity lockup, utilities.
- The footer changes from three columns with vertical rules to a single column with horizontal rules
  below `900px`.
- Interactive targets are at least `44px` and use visible keyboard focus outlines.

## Header

The app header is a **single** warm-paper row. The application's own page content — hero, search,
sub-navigation, whatever the product needs — begins immediately below it.

From the left:

1. The application name, linked to its own home page.
2. A divider.
3. The co-branding lockup: OpenCity logo, `×`, partner logo. Both logos link to their own sites.

On the right sit the app's utilities and the menu:

- **Language switcher** — optional; remove it for single-language apps.
- **Sign in** — optional; remove it for apps without accounts.
- **Hamburger** — see below.

### The menu

The hamburger opens **app navigation and OpenCity together, as two visually separated sets**:

1. **First set — the application's own navigation.** Set at display size, at the top, because this is
   the navigation a visitor came for. Items are defined by the individual application; the four in
   the snippet are an example.
2. **Second set — OpenCity.** Separated by a rule and set smaller, holding exactly three entries:
   **Home** (opencity.in), **Datasets** and **Dashboards**.

The OpenCity set is deliberately short. An app is a destination in its own right, so those three
entries are a way back to the parent — not a full site menu competing with the app's own navigation
directly above them.

<img alt="OpenCity app header preview" src="https://github.com/user-attachments/assets/56ed0f7b-9b25-43ba-9cd8-41db4803b1e1" />

### Header HTML

```html
<!doctype html>
<html lang="en-GB">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>OpenCity app header</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Manrope:wght@600;700;800&family=PT+Sans:wght@400;700&display=swap');

.oc-app-header{
  --forest:#426133;--leaf:#5e8b48;--lime:#c8e537;--sun:#ffd527;--brick:#a62635;
  --ink:#1a1a1a;--gray-600:#616161;--gray-300:#c1c1c1;--gray-100:#f0f0f0;--paper:#fff;
  --warm-paper:#fefaef;--warm-tint:#f0ece1;--warm-border:#d8d2c4;
  --color-primary:var(--forest);--color-accent:var(--sun);--color-danger:var(--brick);
  --color-text:var(--ink);--color-text-muted:var(--gray-600);--color-border:var(--warm-border);
  box-sizing:border-box;width:100%;font-family:"Manrope",sans-serif}
.oc-app-header *{box-sizing:inherit}
.oc-app-header p{margin:0}
.oc-app-header img{display:block;max-width:100%;height:auto}
.oc-app-header a{text-decoration:none}
.oc-app-header ul{margin:0;padding:0;list-style:none}
.oc-app-header :focus-visible{outline:2px solid var(--color-primary);outline-offset:3px}

.oc-app-header__masthead{display:flex;flex-wrap:wrap;align-items:center;gap:16px 24px;padding:16px 32px;background:var(--warm-paper);color:var(--color-text)}
.oc-app-header__identity{display:flex;flex-wrap:wrap;align-items:center;gap:18px;min-width:0}
.oc-app-header__appname{color:var(--color-text);font-size:clamp(18px,1.8vw,22px);font-weight:700;white-space:nowrap}
.oc-app-header__divider{width:1px;height:30px;background:var(--color-border)}
.oc-app-header__lockup{display:flex;align-items:center;gap:14px}
.oc-app-header__oc-logo{width:104px}
.oc-app-header__cross{color:var(--color-text-muted);font-size:14px}
.oc-app-header__partner{display:grid;min-width:110px;height:28px;padding:0 12px;place-items:center;border:1px solid var(--color-border);border-radius:4px;color:var(--color-text);font-size:12px;font-weight:700;letter-spacing:.06em;white-space:nowrap}

.oc-app-header__utilities{display:flex;align-items:center;gap:12px;margin-left:auto}
.oc-app-header__lang{display:flex;gap:4px}
.oc-app-header__lang a{display:grid;min-width:38px;height:32px;padding:0 12px;place-items:center;border-radius:999px;color:var(--color-text-muted);font-size:13px;font-weight:700}
.oc-app-header__lang a[aria-current="true"]{background:var(--warm-tint);color:var(--color-text)}
.oc-app-header__signin{display:grid;height:38px;padding:0 20px;place-items:center;border:1px solid var(--color-text);border-radius:6px;color:var(--color-text);font-size:14px;font-weight:700}
.oc-app-header__signin:hover{background:var(--color-text);color:var(--warm-paper)}

.oc-app-header__state{position:absolute;width:1px;height:1px;overflow:hidden;clip-path:inset(50%);white-space:nowrap}
.oc-app-header__open{display:grid;width:44px;height:44px;padding:8px;place-items:center;color:var(--color-text);cursor:pointer}
.oc-app-header__open svg,.oc-app-header__close svg{display:block;stroke:currentColor}
.oc-app-header__state:focus-visible+.oc-app-header__open{outline:2px solid var(--color-primary);outline-offset:3px}
.oc-app-header__menu{display:none;position:fixed;inset:0;z-index:100;padding:16px 32px 40px;overflow-y:auto;background:var(--warm-paper);color:var(--color-text)}
.oc-app-header__state:checked~.oc-app-header__menu{display:block}
.oc-app-header__close{display:grid;width:44px;height:44px;margin-left:auto;padding:8px;place-items:center;color:var(--color-text);cursor:pointer}
.oc-app-header__menu-inner{max-width:420px;margin:32px auto 0}
.oc-app-header__menu ul{display:grid;gap:20px}
.oc-app-header__menu a{color:var(--color-text)}
.oc-app-header__menu a:hover{text-decoration:underline;text-decoration-color:var(--color-primary)}
.oc-app-header__menu-app ul{font-size:clamp(22px,3vw,32px)}
.oc-app-header__menu-oc{margin-top:32px;padding-top:32px;border-top:1px solid var(--color-border)}
.oc-app-header__menu-oc ul{gap:16px;font-size:clamp(17px,2vw,20px)}
.oc-app-header__menu-label{margin-bottom:20px!important;color:var(--color-text-muted);font:700 12px/1 "Manrope",sans-serif;letter-spacing:.12em;text-transform:uppercase}

@media(max-width:800px){
  .oc-app-header__masthead{padding:12px 16px}
  .oc-app-header__menu{padding:12px 16px 32px}
}
@media(max-width:620px){
  .oc-app-header__masthead{gap:12px}
  .oc-app-header__identity{gap:12px;width:100%}
  .oc-app-header__appname{width:100%}
  .oc-app-header__divider{display:none}
  .oc-app-header__oc-logo{width:88px}
  .oc-app-header__utilities{flex-wrap:wrap;justify-content:flex-end;width:100%;margin-left:0}
}
</style>
</head>
<body style="margin:0">
<header class="oc-app-header">
  <div class="oc-app-header__masthead">
    <div class="oc-app-header__identity">
      <!-- Replace with the application's name, linked to its home page. -->
      <a class="oc-app-header__appname" href="/">Bengaluru Votes</a>
      <span class="oc-app-header__divider" aria-hidden="true"></span>
      <span class="oc-app-header__lockup">
        <a href="https://opencity.in/" aria-label="OpenCity home"><img class="oc-app-header__oc-logo" src="https://opencity.in/wp-content/uploads/2025/06/open-city-logo.png" width="180" height="52" alt="OpenCity"></a>
        <span class="oc-app-header__cross" aria-hidden="true">&times;</span>
        <!-- Replace this placeholder with the partner logo, linked to the partner site. -->
        <a class="oc-app-header__partner" href="https://example.org/">Partner logo</a>
      </span>
    </div>

    <div class="oc-app-header__utilities">
      <!-- Optional. Remove the language switcher and sign-in if the application does not need them. -->
      <nav class="oc-app-header__lang" aria-label="Language">
        <a href="?lang=en" aria-current="true">EN</a>
        <a href="?lang=kn" lang="kn">&#3221;&#3240;&#3277;&#3240;&#3233;</a>
      </nav>
      <a class="oc-app-header__signin" href="/sign-in/">Sign in</a>

      <input class="oc-app-header__state" type="checkbox" id="oc-app-menu">
      <label class="oc-app-header__open" for="oc-app-menu" aria-label="Open menu">
        <svg width="28" height="28" viewBox="0 0 28 28" fill="none" aria-hidden="true"><path d="M3 7h22M3 14h22M3 21h22" stroke-width="2" stroke-linecap="round"/></svg>
      </label>

      <div class="oc-app-header__menu">
        <label class="oc-app-header__close" for="oc-app-menu" aria-label="Close menu">
          <svg width="28" height="28" viewBox="0 0 28 28" fill="none" aria-hidden="true"><path d="m5 5 18 18M23 5 5 23" stroke-width="2" stroke-linecap="round"/></svg>
        </label>
        <div class="oc-app-header__menu-inner">
          <!-- First set: navigation owned by the application. Items below are an example only. -->
          <nav class="oc-app-header__menu-app" aria-label="Bengaluru Votes">
            <ul>
              <li><a href="/">Home</a></li>
              <li><a href="/voter-faqs/">Voter FAQs</a></li>
              <li><a href="/methodology/">Methodology</a></li>
              <li><a href="/report-an-issue/">Report an issue</a></li>
            </ul>
          </nav>

          <!-- Second set: OpenCity. Keep these three entries. -->
          <nav class="oc-app-header__menu-oc" aria-label="OpenCity">
            <p class="oc-app-header__menu-label">OpenCity</p>
            <ul>
              <li><a href="https://opencity.in/">Home</a></li>
              <li><a href="https://data.opencity.in/dataset">Datasets</a></li>
              <li><a href="https://dashboards.opencity.in/">Dashboards</a></li>
            </ul>
          </nav>
        </div>
      </div>
    </div>
  </div>
</header>
</body>
</html>
```

## Footer

Three columns on the black footer surface, separated by vertical rules.

**1. Application identity.** Left-aligned. The app name in Lime, then “A joint project by” with the
partner logo and the Oorvani wordmark side by side, then the app's own social profiles in white.

**2. Explore.** A section label followed by the app's own routes. As with the header menu, these are
defined by the individual application.

**3. OpenCity.** The OpenCity wordmark, a two-column set of OpenCity links (About Us, Subscribe,
Terms and Conditions, FAQs and Attribution, Donate, Dashboards), and OpenCity's social profiles.

Oorvani attribution lives in column 1, alongside the partner: an app is framed as a joint project
between the partner and Oorvani. Column 3 carries no Oorvani wordmark as a result.

Columns 1 and 2 belong to the application and can be renamed, reordered or extended. Column 3 and the
Oorvani lockup in column 1 are the attribution that must survive customisation.

<img alt="OpenCity app footer preview" src="https://github.com/user-attachments/assets/320ca4b5-1aa8-4370-8262-3bee5e8e1231" />

### Footer HTML

```html
<!doctype html>
<html lang="en-GB">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>OpenCity app footer</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Manrope:wght@600;700&family=PT+Sans:wght@400;700&display=swap');

.oc-app-footer{
  --forest:#426133;--leaf:#5e8b48;--lime:#c8e537;--sun:#ffd527;--brick:#a62635;
  --ink:#1a1a1a;--gray-600:#616161;--gray-300:#c1c1c1;--gray-100:#f0f0f0;--paper:#fff;
  --surface:#000;--rule:#3a3a3a;
  box-sizing:border-box;width:100%;padding:48px 32px;background:var(--surface);color:var(--lime);font:400 15px/1.45 "PT Sans",sans-serif}
.oc-app-footer *{box-sizing:inherit}
.oc-app-footer a{color:inherit;text-decoration:none}
.oc-app-footer a:hover{text-decoration:underline;text-underline-offset:3px}
.oc-app-footer :focus-visible{outline:2px solid var(--sun);outline-offset:3px}
.oc-app-footer ul{margin:0;padding:0;list-style:none}
.oc-app-footer img{display:block;max-width:100%;height:auto}
.oc-app-footer p{margin:0}

.oc-app-footer__inner{display:grid;grid-template-columns:1.15fr .85fr 1.4fr;gap:40px;max-width:1340px;margin:auto}
.oc-app-footer__col{padding-left:48px;border-left:1px solid var(--rule)}
.oc-app-footer__col:first-child{padding-left:0;border-left:0}

/* Column 1 — application identity */
.oc-app-footer__app-name{margin:0;font:400 28px/1.2 "Manrope",sans-serif}
.oc-app-footer__joint-label{margin-top:26px!important;font-size:14px}
.oc-app-footer__joint{display:flex;flex-wrap:wrap;align-items:center;gap:14px 24px;margin-top:12px}
.oc-app-footer__partner{display:grid;min-width:130px;height:32px;padding:0 14px;place-items:center;border:1px solid var(--rule);border-radius:4px;color:var(--paper);font:700 12px/1 "Manrope",sans-serif;letter-spacing:.08em}
.oc-app-footer__oorvani{width:132px}

/* Column 2 — application navigation */
.oc-app-footer__label{margin-bottom:24px!important;font:700 13px/1 "Manrope",sans-serif;letter-spacing:.1em;text-transform:uppercase}
.oc-app-footer__links{display:grid;gap:20px;font-family:"Manrope",sans-serif}

/* Column 3 — OpenCity and Oorvani attribution */
.oc-app-footer__wordmark{width:210px}
.oc-app-footer__oc-links{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:16px 32px;margin-top:26px;font-family:"Manrope",sans-serif;font-size:14px}

.oc-app-footer__social{display:flex;gap:22px;margin-top:34px!important;color:var(--paper)}
.oc-app-footer__oc .oc-app-footer__social{justify-content:center}
.oc-app-footer__social a,.oc-app-footer__social svg{display:block;width:22px;height:22px}
.oc-app-footer__social svg{fill:currentColor}
.oc-sr-only{position:absolute;width:1px;height:1px;overflow:hidden;clip-path:inset(50%);white-space:nowrap}

@media(max-width:900px){
  .oc-app-footer{padding:32px 16px}
  .oc-app-footer__inner{grid-template-columns:1fr;gap:36px}
  .oc-app-footer__col{padding:36px 0 0;border-left:0;border-top:1px solid var(--rule)}
  .oc-app-footer__col:first-child{padding-top:0;border-top:0}
  .oc-app-footer__oc-links{grid-template-columns:1fr 1fr}
}
</style>
</head>
<body style="margin:0">
<footer class="oc-app-footer">
  <div class="oc-app-footer__inner">

    <!-- Column 1: the application's own identity and partners. -->
    <section class="oc-app-footer__col oc-app-footer__app" aria-label="About this application">
      <p class="oc-app-footer__app-name">Bengaluru Votes</p>
      <p class="oc-app-footer__joint-label">A joint project by</p>
      <div class="oc-app-footer__joint">
        <!-- Replace this placeholder with the partner logo, linked to the partner site. -->
        <a class="oc-app-footer__partner" href="https://example.org/">Partner logo</a>
        <a href="https://oorvani.org/" aria-label="Oorvani Foundation"><img class="oc-app-footer__oorvani" src="https://opencity.in/wp-content/uploads/2025/06/white-oorvani-with-tagline.png" width="997" height="352" alt="Oorvani" loading="lazy"></a>
      </div>
      <ul class="oc-app-footer__social" aria-label="Bengaluru Votes social media">
        <li><a href="https://instagram.com/" target="_blank" rel="noopener noreferrer nofollow"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 4.62c2.4 0 2.69.01 3.64.05.88.04 1.35.19 1.67.31.42.17.72.36 1.03.68.32.31.51.61.68 1.03.12.32.27.8.31 1.67.04.95.05 1.24.05 3.64s-.01 2.69-.05 3.64c-.04.88-.19 1.35-.31 1.67-.17.42-.36.72-.68 1.03-.31.32-.61.51-1.03.68-.32.12-.8.27-1.67.31-.95.04-1.24.05-3.64.05s-2.69-.01-3.64-.05c-.88-.04-1.35-.19-1.67-.31a3.77 3.77 0 0 1-1.03-.68c-.32-.31-.51-.61-.68-1.03-.12-.32-.27-.8-.31-1.67-.04-.95-.05-1.24-.05-3.64s.01-2.69.05-3.64c.04-.88.19-1.35.31-1.67.17-.42.36-.72.68-1.03.31-.32.61-.51 1.03-.68.32-.12.8-.27 1.67-.31.95-.04 1.24-.05 3.64-.05ZM12 3c-2.44 0-2.75.01-3.71.05-.96.05-1.61.2-2.19.42a5.56 5.56 0 0 0-2.63 2.63c-.22.58-.37 1.23-.42 2.19C3.01 9.25 3 9.56 3 12s.01 2.75.05 3.71c.05.96.2 1.61.42 2.19a5.56 5.56 0 0 0 2.63 2.63c.58.22 1.23.37 2.19.42.96.04 1.27.05 3.71.05s2.75-.01 3.71-.05c.96-.05 1.61-.2 2.19-.42a5.56 5.56 0 0 0 2.63-2.63c.22-.58.37-1.23.42-2.19.04-.96.05-1.27.05-3.71s-.01-2.75-.05-3.71c-.05-.96-.2-1.61-.42-2.19a5.56 5.56 0 0 0-2.63-2.63c-.58-.22-1.23-.37-2.19-.42C14.75 3.01 14.44 3 12 3Zm0 4.38A4.62 4.62 0 1 0 12 16.62 4.62 4.62 0 0 0 12 7.38ZM12 15a3 3 0 1 1 0-6 3 3 0 0 1 0 6Zm4.8-8.88a1.08 1.08 0 1 0 0 2.16 1.08 1.08 0 0 0 0-2.16Z"/></svg><span class="oc-sr-only">Instagram</span></a></li>
        <li><a href="https://www.linkedin.com/" target="_blank" rel="noopener noreferrer nofollow"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M19.7 3H4.3A1.3 1.3 0 0 0 3 4.3v15.4A1.3 1.3 0 0 0 4.3 21h15.4a1.3 1.3 0 0 0 1.3-1.3V4.3A1.3 1.3 0 0 0 19.7 3ZM8.34 18.34H5.67V9.75h2.67v8.59ZM7 8.57a1.55 1.55 0 1 1 0-3.1 1.55 1.55 0 0 1 0 3.1Zm11.34 9.77h-2.67v-4.18c0-1-.02-2.28-1.39-2.28-1.39 0-1.6 1.09-1.6 2.21v4.25h-2.67V9.75h2.56v1.17h.04a2.8 2.8 0 0 1 2.53-1.39c2.7 0 3.2 1.78 3.2 4.1v4.71Z"/></svg><span class="oc-sr-only">LinkedIn</span></a></li>
        <li><a href="https://x.com/" target="_blank" rel="noopener noreferrer nofollow"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M13.98 10.62 20.54 3h-1.55l-5.7 6.62L8.75 3H3.5l6.88 10.01L3.5 21h1.55l6.02-6.99L15.87 21h5.24l-7.13-10.38Zm-2.13 2.48L5.61 4.17H8l10.99 15.71H16.6l-4.75-6.78Z"/></svg><span class="oc-sr-only">X</span></a></li>
      </ul>
    </section>

    <!-- Column 2: navigation owned by the application. Items below are an example only. -->
    <nav class="oc-app-footer__col" aria-label="Explore this application">
      <p class="oc-app-footer__label">Explore</p>
      <ul class="oc-app-footer__links">
        <li><a href="/">Home</a></li>
        <li><a href="/voter-faqs/">Voter FAQs</a></li>
        <li><a href="/methodology/">Methodology</a></li>
        <li><a href="/report-an-issue/">Report an issue</a></li>
      </ul>
    </nav>

    <!-- Column 3: OpenCity and Oorvani attribution. Keep this block intact. -->
    <section class="oc-app-footer__col oc-app-footer__oc" aria-label="OpenCity">
      <a href="https://opencity.in/" aria-label="OpenCity home"><img class="oc-app-footer__wordmark" src="https://opencity.in/wp-content/uploads/2025/06/open-city_dark-background-wordmark-e1753117830698-1024x357.png" width="1024" height="357" alt="OpenCity" loading="lazy"></a>
      <nav aria-label="OpenCity links">
        <ul class="oc-app-footer__oc-links">
          <li><a href="https://opencity.in/about-us/">About Us</a></li>
          <li><a href="https://opencity.in/faqs/">FAQs and Attribution</a></li>
          <li><a href="https://opencity.in/subscribe/">Subscribe</a></li>
          <li><a href="https://oorvani.org/support-us" target="_blank" rel="noopener noreferrer">Donate</a></li>
          <li><a href="https://opencity.in/terms-and-conditions/">Terms and Conditions</a></li>
          <li><a href="https://dashboards.opencity.in/">Dashboards</a></li>
        </ul>
      </nav>
      <ul class="oc-app-footer__social" aria-label="OpenCity social media">
        <li><a href="https://instagram.com/opencity.in" target="_blank" rel="noopener noreferrer nofollow"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 4.62c2.4 0 2.69.01 3.64.05.88.04 1.35.19 1.67.31.42.17.72.36 1.03.68.32.31.51.61.68 1.03.12.32.27.8.31 1.67.04.95.05 1.24.05 3.64s-.01 2.69-.05 3.64c-.04.88-.19 1.35-.31 1.67-.17.42-.36.72-.68 1.03-.31.32-.61.51-1.03.68-.32.12-.8.27-1.67.31-.95.04-1.24.05-3.64.05s-2.69-.01-3.64-.05c-.88-.04-1.35-.19-1.67-.31a3.77 3.77 0 0 1-1.03-.68c-.32-.31-.51-.61-.68-1.03-.12-.32-.27-.8-.31-1.67-.04-.95-.05-1.24-.05-3.64s.01-2.69.05-3.64c.04-.88.19-1.35.31-1.67.17-.42.36-.72.68-1.03.31-.32.61-.51 1.03-.68.32-.12.8-.27 1.67-.31.95-.04 1.24-.05 3.64-.05ZM12 3c-2.44 0-2.75.01-3.71.05-.96.05-1.61.2-2.19.42a5.56 5.56 0 0 0-2.63 2.63c-.22.58-.37 1.23-.42 2.19C3.01 9.25 3 9.56 3 12s.01 2.75.05 3.71c.05.96.2 1.61.42 2.19a5.56 5.56 0 0 0 2.63 2.63c.58.22 1.23.37 2.19.42.96.04 1.27.05 3.71.05s2.75-.01 3.71-.05c.96-.05 1.61-.2 2.19-.42a5.56 5.56 0 0 0 2.63-2.63c.22-.58.37-1.23.42-2.19.04-.96.05-1.27.05-3.71s-.01-2.75-.05-3.71c-.05-.96-.2-1.61-.42-2.19a5.56 5.56 0 0 0-2.63-2.63c-.58-.22-1.23-.37-2.19-.42C14.75 3.01 14.44 3 12 3Zm0 4.38A4.62 4.62 0 1 0 12 16.62 4.62 4.62 0 0 0 12 7.38ZM12 15a3 3 0 1 1 0-6 3 3 0 0 1 0 6Zm4.8-8.88a1.08 1.08 0 1 0 0 2.16 1.08 1.08 0 0 0 0-2.16Z"/></svg><span class="oc-sr-only">Instagram</span></a></li>
        <li><a href="https://www.linkedin.com/company/74925255" target="_blank" rel="noopener noreferrer nofollow"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M19.7 3H4.3A1.3 1.3 0 0 0 3 4.3v15.4A1.3 1.3 0 0 0 4.3 21h15.4a1.3 1.3 0 0 0 1.3-1.3V4.3A1.3 1.3 0 0 0 19.7 3ZM8.34 18.34H5.67V9.75h2.67v8.59ZM7 8.57a1.55 1.55 0 1 1 0-3.1 1.55 1.55 0 0 1 0 3.1Zm11.34 9.77h-2.67v-4.18c0-1-.02-2.28-1.39-2.28-1.39 0-1.6 1.09-1.6 2.21v4.25h-2.67V9.75h2.56v1.17h.04a2.8 2.8 0 0 1 2.53-1.39c2.7 0 3.2 1.78 3.2 4.1v4.71Z"/></svg><span class="oc-sr-only">LinkedIn</span></a></li>
        <li><a href="https://x.com/opencity_in" target="_blank" rel="noopener noreferrer nofollow"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M13.98 10.62 20.54 3h-1.55l-5.7 6.62L8.75 3H3.5l6.88 10.01L3.5 21h1.55l6.02-6.99L15.87 21h5.24l-7.13-10.38Zm-2.13 2.48L5.61 4.17H8l10.99 15.71H16.6l-4.75-6.78Z"/></svg><span class="oc-sr-only">X</span></a></li>
      </ul>
    </section>

  </div>
</footer>
</body>
</html>
```

## Customisation checklist

Before publishing an app:

- Replace the application name in the masthead and in the footer.
- Replace every `Partner logo` placeholder with the correct organisation logo, link and meaningful
  alternative text, in both the header lockup and the footer's joint-project lockup.
- Define the app's own navigation in the first set of the hamburger menu and in the footer's Explore
  column, and mark the current route with `aria-current="page"` if the app highlights it.
- Keep the OpenCity set in the menu to Home, Datasets and Dashboards.
- Remove the language switcher and sign-in if the app does not need them.
- Point the app's social links at the app's own accounts, or remove them; keep the OpenCity social
  links in footer column 3 pointing at OpenCity.
- Add at most two approved app accent colours and verify accessible contrast — against warm paper in
  the header, against the black surface in the footer.
- Retain the OpenCity lockup in the header, the Oorvani wordmark in footer column 1, and the whole of
  footer column 3.
- Add a data-licence or map-attribution line if the app publishes data or basemaps.
- Test the hamburger menu and both components at desktop, tablet and mobile widths.
- If these snippets are inserted into an existing document, move the `<style>` block into the project
  stylesheet and use only the `<header>` or `<footer>` element rather than nesting another document.