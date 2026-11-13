# Accessibility

The public pages aim at **WCAG 2.2 AA**. In 4.7.1 the default theme has no violations of the automated axe-core
rules on the home, A–Z, by-vendor, guide, staff, FAQ, TalkBack and search pages.

Built in:

* skip link to the main content; visible keyboard focus everywhere;
* zoom never blocked; reduced motion respected;
* every dropdown and the search box have an accessible name; TalkBack fields have labels;
* links that open a new window say so to screen readers;
* "more information" toggles are keyboard buttons; decorative icons are hidden from screen readers;
* text and button contrast at least 4.5 : 1 (SP-Lux's turquoise is darkened for white text);
* readable link colours chosen automatically from your `$sp_brand` colours.

For editors: the guide editor's **Check** panel and *Guides → Guide Health → Accessibility* list missing image
descriptions, unclear link text ("click here"), skipped heading levels, tables without headers, low-contrast text
colours and untitled embeds.

Custom themes: keep `sp_brand_head()` in the page `<head>` — it loads the accessibility stylesheet and script.
