# ChikChukChat

WhatsApp any phone number without saving it as a contact. A lightweight PWA that opens `wa.me/<number>` directly.

## Features

- Country code selector (defaults to +972 Israel)
- Strips non-numeric characters automatically
- Validates minimum 7 digits before sending
- Saves last 5 used numbers as tappable chips
- Installable as a home screen app (PWA)
- Works offline after first load
- Dark mode support
- Mobile-first, numeric keyboard on phones

## Usage

1. Select a country code
2. Enter a phone number
3. Tap "Open in WhatsApp"

## Hosting

### GitHub Pages

1. Fork or push this repo to GitHub
2. Go to **Settings > Pages > Source**: deploy from `main` branch, `/ (root)`
3. Access at `https://<username>.github.io/<repo-name>/`

### Netlify

1. Go to [app.netlify.com](https://app.netlify.com) > **Add new site** > **Deploy manually**
2. Drag and drop this folder
3. Done

> HTTPS is required for PWA features (install prompt + service worker). Both GitHub Pages and Netlify provide it by default.

## Tech Stack

Single `index.html` with embedded CSS and JS. No build step, no dependencies.

## License

MIT
