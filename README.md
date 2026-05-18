# roofwallpainter-legal

Privacy Policy and Terms of Service for the iOS app **RoofWallPainter**, published as a static site via GitHub Pages.

## Live URLs

- Index (ja): https://koki-mobile-studio.github.io/roofwallpainter-legal/
- Index (en): https://koki-mobile-studio.github.io/roofwallpainter-legal/index.en.html
- Privacy Policy (ja): https://koki-mobile-studio.github.io/roofwallpainter-legal/privacy.html
- Privacy Policy (en): https://koki-mobile-studio.github.io/roofwallpainter-legal/privacy.en.html
- Terms of Service (ja): https://koki-mobile-studio.github.io/roofwallpainter-legal/terms.html
- Terms of Service (en): https://koki-mobile-studio.github.io/roofwallpainter-legal/terms.en.html

These URLs are used as the "Privacy Policy URL" and "Terms of Service URL" in the App Store Connect listing for RoofWallPainter.

## Repository layout

```
.
├── index.html             # ja landing page
├── index.en.html          # en landing page
├── privacy.html           # Privacy Policy (ja)
├── privacy.en.html        # Privacy Policy (en)
├── terms.html             # Terms of Service (ja)
├── terms.en.html          # Terms of Service (en)
├── assets/style.css       # shared stylesheet (self-hosted, no external resources)
├── LICENSE
└── README.md
```

The site is plain HTML and CSS. There is no build step, no JavaScript, no external fonts, no analytics, and no third-party CSS — the privacy pages themselves do not embed any tracking surface.

## Updating the content

1. Edit the relevant `.html` file directly.
2. Update the "最終更新日 / Last updated" date at the bottom of every page you change. Keep ja and en in sync.
3. Commit and push to `main`. GitHub Pages republishes automatically.

## Design notes

- Light/dark mode is handled via `prefers-color-scheme`.
- Mobile is supported via a `viewport` meta tag and a max-width container.
- Each page is self-contained and renders without JavaScript.

## Disclaimer

The content of this repository is provided as a template based on the product's
current behavior. Final legal verification (in particular for App Store review,
applicable jurisdictions, and any future analytics/SDK additions) should be
confirmed by the operator of the app before publication.

## License

See [LICENSE](LICENSE). The repository scaffolding is provided under MIT; the
prose of the Privacy Policy and Terms of Service is specific to the
RoofWallPainter app and is provided only for use with that app.
