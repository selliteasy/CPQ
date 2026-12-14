# CPQ
An interactive presentation that shows what CPQ does and how it can bring value to an organisation.

**Live address:** https://selliteasy.github.io/CPQ/

## Languages
The demo opens in English. Add `?lang=` to the address to open it in another language:

| Language | Address |
|---|---|
| English | https://selliteasy.github.io/CPQ/?lang=en |
| Nederlands | https://selliteasy.github.io/CPQ/?lang=nl |
| Français | https://selliteasy.github.io/CPQ/?lang=fr |

Visitors can also switch language with the EN / NL / FR buttons in the top bar.

## Showing it on the Webflow site
Add an **Embed** element to the Webflow page and paste the code below. On the Dutch and French pages, change `lang=en` to `lang=nl` or `lang=fr`.

```html
<iframe src="https://selliteasy.github.io/CPQ/?lang=en"
        title="What is CPQ? Interactive demo"
        style="width:100%;height:min(860px,92vh);border:0;border-radius:12px;display:block"
        loading="lazy"></iframe>
```

## Where the demo lives on the website
- https://www.selliteasy.tech/demo/cpq
- https://www.selliteasy.tech/nl/demo/cpq
- https://www.selliteasy.tech/fr/demo/cpq

Each page embeds this demo in an iframe, with the site's own contact form (id `scan`) underneath.

## Sales process scan button
"Request my scan" on the last screen does not send anything itself:
- **Embedded on the website:** it asks the page to scroll to the Webflow contact form (`#scan`) and pre-fills the message with the product explored. Form submissions are handled by Webflow (email notification + Make webhook).
- **Opened on its own:** it opens the matching demo page on the website, at the form.

## Auto-height and scroll on each step
On the website pages, the demo and the page talk to each other (window.postMessage):
- demo → page `sie:hello`, page → demo `sie:autoheight`: the demo switches to auto-height mode only after this handshake.
- demo → page `sie:height {h}`: the page sets the iframe height to fit the current step.
- demo → page `sie:step`: the page scrolls back to the top of the demo (100 px below the top, under the navbar).
- demo → page `sie:scan`: the page scrolls to the contact form (`#scan`) and pre-fills the message.

The page side lives in each Webflow page's footer custom code (Page settings → Custom code → Before </body>). Any page that embeds the demo without that script keeps the fixed-height frame with internal scrolling.

## Logos
When the demo runs inside a website (iframe), it hides its own Sell It Easy logos, because the website shows them already. Opened on its own, the logos are shown. Force either version with `?embed=1` (no logos) or `?embed=0` (logos).

## Changing the demo later
1. Replace `index.html` in this repository with the new version (**Add file → Upload files**, keep the name `index.html`).
2. Click **Commit changes**. The live page updates within a minute or two. Nothing needs to change in Webflow.

## Files
- `index.html`: the complete demo (one self-contained file).
- `.nojekyll`: an empty file that tells GitHub Pages to publish the page exactly as it is.

---

# Survey: automated quoting for turning & milling
A short market-study questionnaire (EN / NL / FR) for turning and milling companies.

**File:** `survey/index.html` (one self-contained file) · **Live address:** https://selliteasy.github.io/CPQ/survey/

| Language | Address used in the Webflow iframe |
|---|---|
| English | https://selliteasy.github.io/CPQ/survey/?lang=en |
| Nederlands | https://selliteasy.github.io/CPQ/survey/?lang=nl |
| Français | https://selliteasy.github.io/CPQ/survey/?lang=fr |

## Where the survey lives on the website
- https://www.selliteasy.tech/survey/turning-milling
- https://www.selliteasy.tech/nl/survey/turning-milling
- https://www.selliteasy.tech/fr/survey/turning-milling

Each page shows the survey in an iframe (`id="cpq-survey"`). The page's footer code resizes the iframe to fit each step and scrolls to its top when the visitor moves on.

## Where the answers go
The survey does not send anything itself. On submit it hands the answers to the website page, which submits them through a hidden Webflow form named **CPQ Survey** (`id="cpq-survey-form"`). Responses therefore appear in Webflow under **Site settings → Forms**, with the site's usual form notifications. Fields: survey, language, version, reference, contact_name, company, email, phone, summary (readable, in English) and answers_json (all answers).

Opened on its own (outside the website), the survey redirects to the matching website page, so answers are never lost. Add `?standalone=1` to view it on its own anyway, or `?review=1` to see all texts side by side for translation checks.

## Changing the survey later
Replace `survey/index.html` with the new version and commit. The live pages update within a minute or two; nothing needs to change in Webflow.
