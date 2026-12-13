# Neil Diamond fan store

Static educational demo. The Listening Room loads iTunes previews at runtime and limits playback to 30 seconds. Availability depends on Apple and the visitor’s network. Prices are illustrative. The bag is stored in the browser; checkout takes no payment and issues no downloads, gift codes or orders.

### Deploy to Cloudflare Pages

1. Put `index.html` at the root of your GitHub repository on `main`.
2. In Cloudflare, open **Workers & Pages → Create application → Pages → Connect to Git**. Authorize GitHub and choose that repository.
3. Set production branch to `main`, framework preset to **None**, leave the build command empty, and set the build output directory to `/`.
4. Choose **Save and Deploy**. Open the Pages URL and test a preview and the bag.

No build tools, environment variables or tokens belong in the site.
