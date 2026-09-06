# Remote Hiring Fraud Notes: Node.js API client

**Version 0.1.0** | A working starting point rather than a finished product.

Some remote applicants use borrowed identities. This page covers photo checks as one small step.

### In this version

- Node.js API client with the face search widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- TypeScript declarations
- Streaming uploads
- CLI wrapper

### Run

- [ ] Node 18 or newer; no dependencies to install.
- [ ] Set `FACE_API_URL` and `FACE_API_KEY` from the provider's API docs.

```bash
node -e "import('./src/client.mjs').then(async m => console.log(m.normalise(await new m.FaceApiClient().search('me.jpg'))))"
```

### Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Everything in this repo runs on your machine. The hosted FaceOnLive alternative is https://faceonlive.com/face-search-online/.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
