# tools-directory-shopify-section (Shopify theme section)

**Shopify theme section** for people collecting handy web tools.

## What is it?

A small directory of embeddable tools for safety and verification. It embeds the face search widget.

## How do I use it?

1. Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
2. Create a page and pick the `face-check` template.
3. Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

## Where does my referral code go?

Wherever `YOURCODE` appears. The snippet is:

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## How does it work in this stack?

A `faceseek-widget` section with settings for heading, referral code and which widget to show, plus a page template that uses it.

## Anything that can go wrong?

- Shopify may block third-party scripts on checkout pages; keep this on a normal page.
- Theme app extensions are the long-term route; this is the quick theme-section way.

## Is it okay to run searches on anyone?

No. Free tools can change; check each one. Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## Is there more?

See also https://faceecho.com (hosted face search).

## License

MIT
