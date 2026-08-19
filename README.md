# AquaMind website

The first static website for AquaMind Limited. It is built with semantic HTML, CSS and a small amount of JavaScript, with no framework or build step required.

## Preview locally

From the project directory, run:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Structure

- `index.html` — Home
- `about.html` — About Us
- `work.html` — Our Work
- `contact.html` — Contact
- `styles.css` — Shared visual and responsive styles
- `script.js` — Accessible mobile navigation

## Publish with GitHub Pages

1. In the GitHub repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then save.
4. GitHub will publish the site at `https://edithyiu.github.io/aquamind-website/`.

## Connect the custom domain later

When `aquamindconsulting.com` is ready:

1. Add the domain under **Settings → Pages → Custom domain**.
2. Follow GitHub's displayed DNS instructions at the domain provider.
3. Enable **Enforce HTTPS** after GitHub validates the DNS records.

Do not add a `CNAME` file until the DNS configuration and production domain are ready.
