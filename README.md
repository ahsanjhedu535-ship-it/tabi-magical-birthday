# Tabi's Magical Birthday World ♡

A responsive, static birthday surprise website made for Tabi by Ahsan.

## Included
- Magical pink, blush and rose-gold design
- Countdown to 16 December 2026 at 12:00 AM Pakistan Standard Time (UTC+5)
- Birthday-day reveal when the countdown has passed
- Personal birthday letter
- Five supplied photos with captions and tap-to-zoom gallery
- Fifteen interactive reason cards
- Interactive birthday cake candle moment and confetti
- User-supplied MP3 background music with play/pause controls
- PIN-gated supplied video (PIN: `1433`)
- Downloadable birthday wish card
- Mobile and desktop responsive layout

## Deploy on Vercel
This is a plain HTML/CSS/JavaScript site. No build command or framework is required.

1. Extract the ZIP.
2. Upload the project folder contents to a GitHub repository (keep `index.html`, `styles.css`, `script.js`, and `assets/` together at the repository root).
3. In Vercel, import that GitHub repository.
4. Choose **Other** as the framework preset if prompted.
5. Leave Build Command and Output Directory empty/default; the root contains `index.html`.
6. Deploy.

You can also test locally by opening `index.html` in a modern browser. For best results, use a local static server, such as `python -m http.server 8000`, then visit `http://localhost:8000`.

## Personalize
- Edit the 15 messages in the `reasons` array in `script.js`.
- Edit the letter text in `index.html`.
- Replace gallery captions in the `photos` array in `script.js` and matching captions in `index.html`.
- Replace media files in `assets/photos/`, `assets/audio/`, and `assets/video/` while keeping the filenames the same, or update the paths in `index.html` and `script.js`.
- The birthday target is set in `script.js` as `2026-12-16T00:00:00+05:00`.

## Important notes
- Background audio is started after a visitor interaction because mobile browsers generally block autoplay with sound.
- The PIN screen is a playful surprise gate, not real security. The video is included in the public static site and can be accessed by someone who inspects its files.
- The gallery captions and 15 reasons are starter copy and can be personalized further.
- Use the supplied song and video only where you have the rights or permission to share them.
