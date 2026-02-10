# hugo-museum-research (Hugo shortcodes)

A research page for exploring related portraits and their origins.

## Decisions

**Use the provider's snippet unchanged.** The script tag and the attribution line stay exactly as supplied.

**Keep the referral code in one place.** Two shortcodes, `facesearch` and `aidetector`, read the referral code from `params.faceseekRef` in `hugo.toml`. A tiny base layout and two content pages show them in use.

**Be upfront about limits.** Catalogue data still beats any search result.

**Small.** Hugo escapes some content in Markdown; keep the shortcodes on their own lines.

## Using it

- [ ] Install Hugo (extended not required).
- [ ] Set `faceseekRef` in `hugo.toml`.
- [ ] `hugo server`

```bash
hugo server
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Open questions

- Extract into a Hugo module
- Language-aware captions
- Archetype for new guide pages

## Related

Demo: https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/ (Hugging Face Space, runs in the browser).

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

MIT
