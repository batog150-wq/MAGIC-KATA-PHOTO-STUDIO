# MAGIC KATA PHOTO STUDIO — v0.1 prototype

A responsive, installable PWA starter for iPhone and modern browsers.

## Included and functional in this prototype
- Local image loading in browser (no upload to a server)
- Reversible basic exposure, contrast, saturation and warmth adjustments
- Starter looks: MAGIC KATA, KATA NIGHT, Hollywood Cinematic, DSLR, Natural Pro, Film Look
- Aspect-ratio crop presets: original, 4:5, 9:16, 1:1, 16:9 and headshot
- Basic local composition recommendations
- JPEG, PNG and WebP export
- Browser-side resizing up to a selectable 16K long edge, subject to device memory
- PWA manifest and service worker for HTTPS hosting

## Important limitations
This is a working first prototype, not the complete AI product described in the roadmap. It does not yet include generative face/body edits, true AI smart crop/face detection, RAW development, Photoshop-like layers/masks, cloud processing, Topaz/Luminar/Adobe integrations, or AI detail reconstruction. The 16K option is high-quality browser resampling, not AI upscaling. No facial identity change is performed.

## Run locally
Serve this folder over HTTP (for example with Python `python -m http.server 8000`) and open `http://localhost:8000`.

## Install on iPhone
Deploy the folder to an HTTPS static host. Open its URL in Safari, use Share → Add to Home Screen. PWA installation and offline caching require HTTPS (or localhost for testing).

## Next development stage
Add a secure cloud backend, provider adapters for licensed image AI services, real face/person segmentation, smart composition scoring, edit history, and an exact-preview export pipeline. Keep API keys server-side; never embed secret keys in the iPhone web app.
