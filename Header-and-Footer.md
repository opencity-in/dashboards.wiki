# Header

```html
<!DOCTYPE html>
<html lang="en-GB">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>OpenCity header snippet</title>
</head>
<body style="margin:0">

<style>
@import url('https://fonts.googleapis.com/css2?family=PT+Sans:ital,wght@0,400;0,700;1,400;1,700&display=swap');

.oc-header {
  /* Brand palette (from the OpenCity theme) */
  --oc-green: #426133;
  --oc-lime: #c8e537;
  --oc-red: #a62635;
  --oc-ink: #000000;
  --oc-paper: #ffffff;

  /* Type + layout scale (matches the live site's fluid scale) */
  --oc-font: "PT Sans", sans-serif;
  --oc-font-size-medium: clamp(1rem, 1rem + ((1vw - 0.2rem) * 0.196), 1.125rem);
  --oc-font-size-large: clamp(1.125rem, 1.125rem + ((1vw - 0.2rem) * 0.392), 1.375rem);
  --oc-wide-size: 1340px;
  --oc-gutter: clamp(30px, 5vw, 50px);
  --oc-space-30: 20px;

  box-sizing: border-box;
  background-color: var(--oc-paper);
  color: var(--oc-ink);
  font-family: var(--oc-font);
  font-size: var(--oc-font-size-large);
  line-height: 1.4;
}
.oc-header *,
.oc-header *::before,
.oc-header *::after { box-sizing: inherit; }

/* --- Announcement bar (optional: delete this block and its markup) -------- */
.oc-header__announcement {
  background-color: var(--oc-green);
  padding: var(--oc-space-30);
  text-align: center;
}
.oc-header__announcement p {
  margin: 0;
  max-width: var(--oc-wide-size);
  margin-inline: auto;
  font-size: var(--oc-font-size-medium);
}
.oc-header__announcement a {
  color: var(--oc-paper);
  text-decoration: underline;
}

/* --- Logo + navigation row ----------------------------------------------- */
.oc-header__bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: nowrap;
  gap: 1.2rem;
  max-width: calc(var(--oc-wide-size) + (2 * var(--oc-gutter)));
  margin: 1.2rem auto 0;
  padding: var(--oc-space-30) var(--oc-gutter);
}
.oc-header__logo { display: block; line-height: 0; }
.oc-header__logo img {
  display: block;
  width: 180px;
  height: auto;
  max-width: 100%;
}

.oc-header__nav ul {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: flex-end;
  gap: var(--oc-space-30);
  margin: 0;
  padding: 0;
  list-style: none;
  font-size: var(--oc-font-size-medium);
}
.oc-header__nav a {
  color: var(--oc-ink);
  text-decoration: none;
}
.oc-header__nav a:hover,
.oc-header__nav a:focus-visible { text-decoration: underline; }

/* Outlined pill item, e.g. "Datasets" */
.oc-header__nav .oc-nav-item--outlined {
  border: 1px solid var(--oc-green);
  border-radius: 4px;
  padding: 3px 10px;
}
.oc-header__nav .oc-nav-item--outlined a { color: var(--oc-green); font-weight: 700; }

/* Emphasised item, e.g. "Donate" */
.oc-header__nav .oc-nav-item--accent a { color: var(--oc-red); font-weight: 700; }

/* --- Responsive menu (CSS-only, checkbox toggle) -------------------------- */
.oc-header__nav-state {
  position: absolute;
  width: 1px; height: 1px;
  margin: -1px;
  padding: 0;
  border: 0;
  overflow: hidden;
  clip: rect(0 0 0 0);
  clip-path: inset(50%);
  white-space: nowrap;
}
.oc-header__nav-open,
.oc-header__nav-close {
  display: none;
  cursor: pointer;
  background: none;
  border: 0;
  padding: 0;
  color: currentColor;
}
.oc-header__nav-open svg,
.oc-header__nav-close svg { display: block; fill: currentColor; }
.oc-header__nav-state:focus-visible + .oc-header__nav-open { outline: 2px solid var(--oc-green); outline-offset: 4px; }

@media (max-width: 599px) {
  .oc-header__nav-open { display: block; }
  .oc-header__nav {
    display: none;
    position: fixed;
    inset: 0;
    z-index: 100;
    background-color: var(--oc-paper);
    padding: var(--oc-space-30) var(--oc-gutter);
    overflow: auto;
  }
  .oc-header__nav-state:checked ~ .oc-header__nav { display: block; }
  .oc-header__nav-close {
    display: block;
    margin-left: auto;
    margin-bottom: var(--oc-space-30);
  }
  .oc-header__nav ul {
    flex-direction: column;
    align-items: flex-start;
    justify-content: flex-start;
    gap: var(--oc-space-30);
    font-size: var(--oc-font-size-large);
  }
}
</style>

<header class="oc-header">
  <div class="oc-header__announcement">
    <p><a href="https://citizenmatters.in/sir-for-karnataka-voters-all-you-need-to-know-about-enumeration/" target="_blank" rel="noreferrer noopener">SIR in Karnataka: Everything you need to know</a></p>
  </div>

  <div class="oc-header__bar">
    <a class="oc-header__logo" href="https://opencity.in/" rel="home">
      <img src="https://opencity.in/wp-content/uploads/2025/06/open-city-logo.png" width="180" height="52" alt="OpenCity">
    </a>

    <input class="oc-header__nav-state" type="checkbox" id="oc-nav-state">
    <label class="oc-header__nav-open" for="oc-nav-state" aria-label="Open menu">
      <svg width="24" height="24" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" aria-hidden="true" focusable="false"><path d="M4 7.5h16v1.5H4z"></path><path d="M4 15h16v1.5H4z"></path></svg>
    </label>

    <nav class="oc-header__nav" aria-label="Header Navigation">
      <label class="oc-header__nav-close" for="oc-nav-state" aria-label="Close menu">
        <svg width="24" height="24" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" aria-hidden="true" focusable="false"><path d="m13.06 12 6.47-6.47-1.06-1.06L12 10.94 5.53 4.47 4.47 5.53 10.94 12l-6.47 6.47 1.06 1.06L12 13.06l6.47 6.47 1.06-1.06L13.06 12Z"></path></svg>
      </label>
      <ul>
        <li class="oc-nav-item--outlined"><a href="https://data.opencity.in/dataset">Datasets</a></li>
        <li><a href="https://opencity.in/category/explainers/">Explainers</a></li>
        <li><a href="https://opencity.in/category/analysis/">Analysis</a></li>
        <li><a href="https://opencity.in/category/jams/">Jams</a></li>
        <li><a href="https://opencity.in/about-us/">About Us</a></li>
        <li class="oc-nav-item--accent"><a href="https://oorvani.org/support-us">Donate</a></li>
      </ul>
    </nav>
  </div>
</header>
<!-- END OpenCity header -->

</body>
</html>
```

# Footer

```html
<!DOCTYPE html>
<html lang="en-GB">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>OpenCity footer snippet</title>
</head>
<body style="margin:0">

<style>
@import url('https://fonts.googleapis.com/css2?family=PT+Sans:ital,wght@0,400;0,700;1,400;1,700&display=swap');

.oc-footer {
  /* Brand palette (from the OpenCity theme) */
  --oc-lime: #c8e537;
  --oc-yellow: #ffd527;
  --oc-ink: #000000;
  --oc-paper: #ffffff;

  /* Type + layout scale (matches the live site's fluid scale) */
  --oc-font: "PT Sans", sans-serif;
  --oc-font-size-medium: clamp(1rem, 1rem + ((1vw - 0.2rem) * 0.196), 1.125rem);
  --oc-font-size-large: clamp(1.125rem, 1.125rem + ((1vw - 0.2rem) * 0.392), 1.375rem);
  --oc-content-size: 860px;
  --oc-wide-size: 1340px;
  --oc-gutter: clamp(30px, 5vw, 50px);
  --oc-space-50: clamp(30px, 5vw, 50px);
  --oc-space-60: clamp(30px, 7vw, 70px);

  box-sizing: border-box;
  background-color: var(--oc-ink);
  color: var(--oc-lime);
  font-family: var(--oc-font);
  font-size: var(--oc-font-size-large);
  line-height: 1.4;
  padding: var(--oc-space-60) var(--oc-gutter) var(--oc-space-50);
}
.oc-footer *,
.oc-footer *::before,
.oc-footer *::after { box-sizing: inherit; }

.oc-footer a { color: currentColor; text-decoration: none; }
.oc-footer a:hover,
.oc-footer a:focus-visible { text-decoration: underline; }
.oc-footer img { display: block; max-width: 100%; height: auto; }

/* --- Column layout ------------------------------------------------------- */
.oc-footer__columns {
  display: flex;
  align-items: flex-start;
  flex-wrap: nowrap;
  gap: var(--oc-space-50) var(--oc-space-60);
  max-width: var(--oc-wide-size);
  margin-inline: auto;
}
.oc-footer__column { flex-grow: 0; }
.oc-footer__column--brand { flex-basis: 30%; }
.oc-footer__column--links { flex-basis: 15%; }
.oc-footer__column--links-wide { flex-basis: 30%; }
.oc-footer__column--about { flex-basis: 25%; }

.oc-footer :where(p) { margin: 0; }
.oc-footer__tagline {
  margin-top: 1.2rem;
  font-size: var(--oc-font-size-medium);
}
.oc-footer__wordmark { width: 387px; }

/* --- Footer menus -------------------------------------------------------- */
.oc-footer__menu ul {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 1.2rem;
  margin: 0;
  padding: 0;
  list-style: none;
  font-size: var(--oc-font-size-medium);
}

/* --- Social icons -------------------------------------------------------- */
.oc-footer__social {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 1.2rem;
  margin: 0 0 calc(25px + 2.4rem);
  padding: 0;
  list-style: none;
  font-size: 36px;
  color: var(--oc-yellow);
}
.oc-footer__social a {
  display: block;
  width: 1em;
  height: 1em;
}
.oc-footer__social svg {
  display: block;
  width: 1em;
  height: 1em;
  fill: currentColor;
}

.oc-footer__oorvani { width: 354px; margin-top: 1.2rem; margin-bottom: calc(30px + 1.2rem); }

/* --- Licence line -------------------------------------------------------- */
.oc-footer__licence {
  max-width: var(--oc-content-size);
  margin: calc(40px + 2.4rem) auto 0;
  color: var(--oc-paper);
  font-size: var(--oc-font-size-medium);
  text-align: center;
}
.oc-footer__licence a { text-decoration: underline; }

/* Screen-reader-only labels for the icon links */
.oc-footer .oc-sr-only {
  position: absolute;
  width: 1px; height: 1px;
  margin: -1px;
  padding: 0;
  border: 0;
  overflow: hidden;
  clip: rect(0 0 0 0);
  clip-path: inset(50%);
  white-space: nowrap;
}

/* --- Stack the columns on small screens ---------------------------------- */
@media (max-width: 781px) {
  .oc-footer__columns { flex-direction: column; }
  .oc-footer__column { flex-basis: auto; width: 100%; }
}
</style>

<footer class="oc-footer">
  <div class="oc-footer__columns">
    <div class="oc-footer__column oc-footer__column--brand">
      <img class="oc-footer__wordmark" src="https://opencity.in/wp-content/uploads/2025/06/open-city_dark-background-wordmark-e1753117830698-1024x357.png" width="1024" height="357" alt="OpenCity" loading="lazy">
      <p class="oc-footer__tagline">Democratising data of India&rsquo;s cities</p>
    </div>

    <nav class="oc-footer__column oc-footer__column--links oc-footer__menu" aria-label="Footer Menu 1">
      <ul>
        <li><a href="https://data.opencity.in">Datasets</a></li>
        <li><a href="https://opencity.in/category/showcase/">Showcase</a></li>
        <li><a href="https://opencity.in/category/explainers/">Explainers</a></li>
        <li><a href="https://opencity.in/category/analysis/">Analysis</a></li>
        <li><a href="https://opencity.in/category/jams/">Jams</a></li>
      </ul>
    </nav>

    <nav class="oc-footer__column oc-footer__column--links-wide oc-footer__menu" aria-label="Footer Menu 2">
      <ul>
        <li><a href="https://opencity.in/about-us/">About Us</a></li>
        <li><a href="https://opencity.in/subscribe/">Subscribe</a></li>
        <li><a href="https://opencity.in/terms-and-conditions/">Terms and Conditions</a></li>
        <li><a href="https://opencity.in/faqs/">FAQs and Attribution</a></li>
        <li><a href="https://oorvani.org/support-us" target="_blank" rel="noreferrer noopener">Donate</a></li>
      </ul>
    </nav>

    <div class="oc-footer__column oc-footer__column--about">
      <ul class="oc-footer__social">
        <li><a href="https://x.com/opencity_in" target="_blank" rel="noopener nofollow"><svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" aria-hidden="true" focusable="false"><path d="M13.982 10.622 20.54 3h-1.554l-5.693 6.618L8.745 3H3.5l6.876 10.007L3.5 21h1.554l6.012-6.989L15.868 21h5.245l-7.131-10.378Zm-2.128 2.474-.697-.997-5.543-7.93H8l4.474 6.4.697.996 5.815 8.318h-2.387l-4.745-6.787Z"/></svg><span class="oc-sr-only">X</span></a></li>
        <li><a href="https://www.linkedin.com/company/74925255" target="_blank" rel="noopener nofollow"><svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" aria-hidden="true" focusable="false"><path d="M19.7,3H4.3C3.582,3,3,3.582,3,4.3v15.4C3,20.418,3.582,21,4.3,21h15.4c0.718,0,1.3-0.582,1.3-1.3V4.3 C21,3.582,20.418,3,19.7,3z M8.339,18.338H5.667v-8.59h2.672V18.338z M7.004,8.574c-0.857,0-1.549-0.694-1.549-1.548 c0-0.855,0.691-1.548,1.549-1.548c0.854,0,1.547,0.694,1.547,1.548C8.551,7.881,7.858,8.574,7.004,8.574z M18.339,18.338h-2.669 v-4.177c0-0.996-0.017-2.278-1.387-2.278c-1.389,0-1.601,1.086-1.601,2.206v4.249h-2.667v-8.59h2.559v1.174h0.037 c0.356-0.675,1.227-1.387,2.526-1.387c2.703,0,3.203,1.779,3.203,4.092V18.338z"/></svg><span class="oc-sr-only">LinkedIn</span></a></li>
        <li><a href="https://instagram.com/opencity.in" target="_blank" rel="noopener nofollow"><svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" aria-hidden="true" focusable="false"><path d="M12,4.622c2.403,0,2.688,0.009,3.637,0.052c0.877,0.04,1.354,0.187,1.671,0.31c0.42,0.163,0.72,0.358,1.035,0.673 c0.315,0.315,0.51,0.615,0.673,1.035c0.123,0.317,0.27,0.794,0.31,1.671c0.043,0.949,0.052,1.234,0.052,3.637 s-0.009,2.688-0.052,3.637c-0.04,0.877-0.187,1.354-0.31,1.671c-0.163,0.42-0.358,0.72-0.673,1.035 c-0.315,0.315-0.615,0.51-1.035,0.673c-0.317,0.123-0.794,0.27-1.671,0.31c-0.949,0.043-1.233,0.052-3.637,0.052 s-2.688-0.009-3.637-0.052c-0.877-0.04-1.354-0.187-1.671-0.31c-0.42-0.163-0.72-0.358-1.035-0.673 c-0.315-0.315-0.51-0.615-0.673-1.035c-0.123-0.317-0.27-0.794-0.31-1.671C4.631,14.688,4.622,14.403,4.622,12 s0.009-2.688,0.052-3.637c0.04-0.877,0.187-1.354,0.31-1.671c0.163-0.42,0.358-0.72,0.673-1.035 c0.315-0.315,0.615-0.51,1.035-0.673c0.317-0.123,0.794-0.27,1.671-0.31C9.312,4.631,9.597,4.622,12,4.622 M12,3 C9.556,3,9.249,3.01,8.289,3.054C7.331,3.098,6.677,3.25,6.105,3.472C5.513,3.702,5.011,4.01,4.511,4.511 c-0.5,0.5-0.808,1.002-1.038,1.594C3.25,6.677,3.098,7.331,3.054,8.289C3.01,9.249,3,9.556,3,12c0,2.444,0.01,2.751,0.054,3.711 c0.044,0.958,0.196,1.612,0.418,2.185c0.23,0.592,0.538,1.094,1.038,1.594c0.5,0.5,1.002,0.808,1.594,1.038 c0.572,0.222,1.227,0.375,2.185,0.418C9.249,20.99,9.556,21,12,21s2.751-0.01,3.711-0.054c0.958-0.044,1.612-0.196,2.185-0.418 c0.592-0.23,1.094-0.538,1.594-1.038c0.5-0.5,0.808-1.002,1.038-1.594c0.222-0.572,0.375-1.227,0.418-2.185 C20.99,14.751,21,14.444,21,12s-0.01-2.751-0.054-3.711c-0.044-0.958-0.196-1.612-0.418-2.185c-0.23-0.592-0.538-1.094-1.038-1.594 c-0.5-0.5-1.002-0.808-1.594-1.038c-0.572-0.222-1.227-0.375-2.185-0.418C14.751,3.01,14.444,3,12,3L12,3z M12,7.378 c-2.552,0-4.622,2.069-4.622,4.622S9.448,16.622,12,16.622s4.622-2.069,4.622-4.622S14.552,7.378,12,7.378z M12,15 c-1.657,0-3-1.343-3-3s1.343-3,3-3s3,1.343,3,3S13.657,15,12,15z M16.804,6.116c-0.596,0-1.08,0.484-1.08,1.08 s0.484,1.08,1.08,1.08c0.596,0,1.08-0.484,1.08-1.08S17.401,6.116,16.804,6.116z"/></svg><span class="oc-sr-only">Instagram</span></a></li>
      </ul>

      <p>A Programme of</p>
      <img class="oc-footer__oorvani" src="https://opencity.in/wp-content/uploads/2025/06/white-oorvani-with-tagline.png" width="997" height="352" alt="Oorvani — Empowering Citizens" loading="lazy">
    </div>
  </div>

  <p class="oc-footer__licence">Data are licensed under: CC BY-NC-SA 4.0 and ODbL. For more information, see our <a href="https://opencity.in/faqs/">FAQs</a>.</p>
</footer>
<!-- END OpenCity footer -->

</body>
</html>
```