# Manoj Krishna — Digital Growth Portfolio

A responsive, static website built with HTML, CSS and vanilla JavaScript. It is ready to publish using GitHub Pages.

## Project structure

```text
manoj-krishna-portfolio/
├── index.html
├── README.md
├── css/
│   └── style.css
├── js/
│   └── main.js
└── assets/
    ├── aryan-dashboard.jpg
    ├── aryan-profile.jpg
    ├── aryan-reels-grid.jpg
    ├── skykids-*.jpg
    ├── studymedic-*.jpg
    └── google-ads-*.png
```

## Run locally

Open `index.html` in a browser. No build process, package manager or server is required.

## Publish with GitHub Pages

1. Create a new GitHub repository (for example, `manoj-krishna-portfolio`).
2. Extract this ZIP file on your computer.
3. Upload the **contents** of the extracted folder to the repository root. `index.html` must be at the root, not inside another nested folder.
4. Commit the files to the `main` branch.
5. In GitHub, open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch `main`, folder `/ (root)`, then click **Save**.
8. Wait for GitHub Pages to publish the site. Your live URL will appear in the Pages settings.

## Replace gallery images

1. Put your new image in the `assets` folder.
2. Open `index.html`.
3. Find the gallery card you want to change and update the `src`, for example:

```html
<img src="assets/my-new-reel-cover.jpg" alt="Description of my reel">
```

For video, add an MP4 to `assets/` and use:

```html
<video controls playsinline poster="assets/my-video-cover.jpg">
  <source src="assets/my-reel.mp4" type="video/mp4">
</video>
```

You can add YouTube or Instagram links by changing a gallery card into an anchor link.

## Edit text and prices

All portfolio copy and pricing tiers are in `index.html`. Styling is in `css/style.css`; navigation and gallery filters are in `js/main.js`.

## Important content notes
Website deployment test – November 2026

- Campaign results are described as approximate where the user supplied approximate totals.
- Social screenshots represent different dates / reporting windows. The website labels them as snapshots rather than combining them into one period.
- Campaign performance screenshots are called **Results & Campaign Proof**, not testimonials, because they are platform evidence rather than customer quotes.
- Brand names are text-based placeholders. Replace them with approved logo files only if you have permission to display those logos.
- Update contact details, social links, case-study details and claims before publishing if anything has changed.
- Package prices are presented as starting rates. Confirm deliverables and terms in a written proposal before accepting a client.
