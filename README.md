# Wedding invitation

A static wedding invitation with an 18-second trailer. Edit the names, event details, styles and playback logic in `dist/index.html`.

## Preview

Run `python3 -m http.server 8000 --bind 127.0.0.1 --directory dist` from the repository root and open http://localhost:8000.

## Hosting

Serve the contents of `dist/` directly. No build is required. The .openai directory contains the original Sites project configuration.

The selected song streams from YouTube. The local instrumental provides fallback audio. Some browsers require a tap to begin playback.
