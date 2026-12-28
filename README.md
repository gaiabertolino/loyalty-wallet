# Loyalty Wallet

A privacy-focused, iPhone-friendly progressive web app for keeping loyalty cards in one place.

## Features

- Add card photos using the camera or import existing images and screenshots.
- Keep front and back photos together.
- Save a card name, optional number, and notes.
- Search saved cards.
- Render a locally generated Code 39 barcode from a supported card number.
- Use the app offline after its static files have been cached by the service worker.

## Privacy and security

- Card details and images are stored in the browser's IndexedDB on the user's device.
- The app does not intentionally send card data, images, or card numbers to a remote server.
- No accounts, analytics, advertising trackers, or cloud synchronization are included.
- The service worker caches only the app's static files.
- A public source-code repository contains the app code, not users' locally stored cards.

**Security limitation:** this is an early-stage PWA. It does not currently implement application-level encryption, Face ID / Touch ID access control, encrypted backups, or an independent security audit. IndexedDB is browser storage, not a dedicated encrypted vault. Access to stored data also depends on the security of the device and browser. Do not use this version for highly sensitive information.

## Barcodes

The entered number is rendered locally as Code 39 without an external library or network request. The store's scanner must support Code 39. This does not reproduce the original barcode symbology of every loyalty card. For best compatibility, keep a photo of the original card barcode as well.

## Install on iPhone

1. Host the app files on an HTTPS web server.
2. Open the website in Safari on the iPhone.
3. Tap **Share → Add to Home Screen**.

## Development

There are no runtime third-party dependencies. Serve the files from localhost or HTTPS to test service-worker behavior and PWA installation.

## License

MIT. See [LICENSE](LICENSE).
