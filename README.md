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

## Before go-live: activate the scan request form (one time only)
The "Request a sales process scan" form on the last screen sends requests to marc.demey@selliteasy.tech through FormSubmit, a free form-to-email service.

1. Open the live address, go to the last screen and send one test request.
2. Marc receives an email from FormSubmit with an activation link. Click it.
3. From then on, every request arrives in Marc's inbox.

Until this is done, visitors who use the form see an error message with an email link instead.

## Changing the demo later
1. Replace `index.html` in this repository with the new version (**Add file → Upload files**, keep the name `index.html`).
2. Click **Commit changes**. The live page updates within a minute or two. Nothing needs to change in Webflow.

## Files
- `index.html`: the complete demo (one self-contained file).
- `.nojekyll`: an empty file that tells GitHub Pages to publish the page exactly as it is.
