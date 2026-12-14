# Neil Diamond fan collection

Independent educational project. Plain HTML, CSS and JavaScript; no build, payment SDK, database or server functions.

### Try the store desk

Open `/admin` directly on the same site as the store. Default passcode: **`Encore1969`**. The storefront has no sign-in or link to the desk. The passcode is in the page source and is **not security**. Anyone with browser access can inspect or change the data. Do not use real personal information.

- Add clothing and accessories with a public HTTPS image or a JPG, PNG or WebP up to 1 MB. Uploaded images are stored as data URLs. If storage fills up, remove a previous addition or use an image link.
- Manage the built-in landing-page clothes in **Landing page clothes (built-in)**: delete a built-in Vault Collection item to remove it from the storefront, replace its name, price and image (HTTPS link or an upload up to 1 MB), or restore the original. Overrides are stored under `nd_builtin_merch` and applied by the storefront in this browser.
- Add a track with an authorized direct HTTPS audio link. The player limits playback to 30 seconds. Default Apple/iTunes previews require a connection and may be unavailable in some regions. Added items appear before the built-in products and tracks.
- The **Card payments** panel contains fixed fictional examples of masked processor records. It never reads customer data.
- Set a **public** Bitcoin address or save an empty field to remove it. The checkout displays the address for copying only. Never enter private keys or send funds. Card symbols are illustrative only. There is no card entry, charge, order, gift code or fulfillment. Real payments require a payment processor and a secure backend.
- Save a sample Meet & Greet request in the store. Open the desk to view or remove it. No messages or reservations are sent.

### Where changes live

`localStorage` belongs to one browser profile and one site origin. Open the store and desk on the same hostname, browser and device. Other visitors **will not** see your additions or address, and you **will not** see requests from other browsers. The same applies to built-in clothes you delete or replace at the desk: the change shows on the landing page in that browser only, and **Restore original** undoes it. Preview and production domains have separate data. Clearing site data removes the bag, additions, requests and settings. Real multi-user use requires a backend, database, access controls and proper authentication.

### Cloudflare Pages

Connect this GitHub repository with `main` as the production branch. Select **None** for the framework, leave the build command blank and serve the repository root (`/`). Cloudflare Pages maps `/admin` to `admin.html` automatically. `_redirects` normalizes `/admin/` to `/admin`; an explicit rewrite to the `.html` URL would create a redirect loop. No secrets are needed on the site.

Photography: [Neil Diamond concert photo, Getty Images via uDiscover Music](https://www.udiscovermusic.com/news/neil-diamond-sweet-caroline-fan-video/). Cover art: Apple/iTunes and [Neil Diamond's music catalog](https://www.neildiamond.com/music/). Merchandise photography: Unsplash. Obtain the necessary permissions before any commercial use.
