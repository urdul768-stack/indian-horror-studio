# Indian Horror Stories Studio — Android starter

This is a **starter prototype**, not a full Karx Grow clone.

## What works
- Calls gemini-3.5-flash-lite to create an original Hindi horror script and 30 scene cards.
- Downloads the Hindi script as TXT.
- Creates a simple procedural 2D haunted-house/ghost animation on Canvas.
- Can mix an uploaded narration audio file into the browser recording.
- Records a 5-minute WebM file at 720p (or 1080p if selected).

## What it does NOT do yet
- It does not generate detailed AI character PNGs or backgrounds.
- It does not perform real puppet rigging, advanced lip-sync, or cinematic character animation.
- Browser output is WebM, not MP4. Import it into a free mobile editor and export MP4.
- Hindi voice MP3 must be supplied by you. No paid voice service is included.

## Android setup
1. Download and unzip `indian-horror-studio.zip`.
2. Open `index.html` in a modern Android browser or publish it using GitHub Pages.
3. For GitHub Pages: create a **public** repository (the site is public), upload `index.html` and `README.md`, then open Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save. Wait for deployment.
4. Open the published HTTPS page in Chrome.
5. Create a Gemini API key at https://aistudio.google.com/apikey. Free quota/available models vary by account, region and time. Do not enable billing if you want free-only use.
6. Paste the key into the page at runtime. Do not put it into the HTML file or GitHub repository.
7. Enter a topic and press Generate. If the free quota is exhausted, wait for reset or try later.
8. Upload a Hindi narration MP3, preview, and render. Keep Chrome in foreground and prevent the phone from sleeping.
9. Import the downloaded WebM into your mobile editor and export MP4 at 720p.

## API key warning
This is a client-side demo. Your key is sent from your browser to Google's Gemini API and can be exposed to browser inspection or malicious scripts if you use a modified copy. Use only your own key, restrict it to the Gemini API where supported, monitor usage, and never publish the key in source code. For a public multi-user app, a secure backend is required.

## Notes
- Rendering five minutes in a mobile browser may be slow or may fail if Android kills the tab or runs out of memory.
- Try 720p first. 1080p is more demanding.
- GitHub Pages hosts static files only; it does not run Python/FFmpeg server-side.
