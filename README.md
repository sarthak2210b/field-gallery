# Field Gallery

An immersive WebXR photo gallery built with Three.js. The single HTML file displays framed photographs in an arc, supports tap-to-zoom and captions, and offers surface placement on compatible devices. Unsupported devices use a 3D orbit preview.

## Run locally

Clone the repository and start a local server from its directory.

```sh
python3 -m http.server 8000
```

Open http://localhost:8000/gallery.html. An internet connection is needed for the Three.js CDN and sample images.

## Test AR on a phone

Host gallery.html over HTTPS on a static host. Open the URL in Chrome on a compatible Android device with AR support. Tap **Enter AR**, allow the requested access, and use **Place on surface** when hit testing is available. iOS Safari uses the preview when immersive WebXR is unsupported.

## Customize

Edit the `PHOTOS` array near the top of `gallery.html`. Each entry has a CORS-enabled HTTPS image URL, title, and caption. Images retain their aspect ratio.

## Controls

- Tap a photo or select **View photo** to enlarge it and read its caption.
- Use the arrows or swipe to browse. Pinch to resize the gallery.
- Drag with a mouse to orbit in preview, or enable **Touch orbit** on mobile.
- Toggle sound for optional ambient audio.
