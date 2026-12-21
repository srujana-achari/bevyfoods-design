# Bevy website — GitHub Pages

This package excludes the generated mobile-page folders and the original `.git` history.
The root `index.html` redirects visitors to `home/`, where the desktop website lives.

## Publish with GitHub Pages
1. Create a new GitHub repository (or use an empty one).
2. Extract this ZIP and open the `stitch_bevy_premium_tofu_brand_website` folder.
3. Upload/commit the contents of that folder to the repository root.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select **main** and **/(root)**, then Save.
7. Wait for the Pages deployment. The URL will be shown in Settings → Pages.

Note: this is a static HTML site. The contact/enquiry pages are static forms unless their form submission is connected to a backend or form service.

## Photo contrast and map update
The shared `styles/photo-treatment.css` file provides forest-green photo frames and must be deployed along with the HTML pages. The Contact page now embeds the specific U K Food Industries map listing.

The supplied project did not contain `public/video.mp4`; if you have the production film in your existing project, retain it when applying the update. Otherwise, add a web-optimized version at that path before publishing the production video section.
