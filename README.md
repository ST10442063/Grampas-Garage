# Grampas Garage

Website for Grampas Garage: chauffeur-driven classic British cars hired by the hour for weddings and matric dances.

It is plain HTML and CSS with no build step. Open any `.html` file in a browser to see it.

| File | Page |
|---|---|
| `index.html` | Home |
| `cars.html` | Our Cars |
| `gallery.html` | Gallery: photos from weddings and matric dances |
| `about.html` | About |
| `contact.html` | Contact |
| `404.html` | Shown by GitHub Pages for any address on the site that doesn't exist |
| `css/styles.css` | Colours, fonts and layout for every page. The top holds the design tokens in three layers: base values, roles, components |
| `styleguide.html` | Style guide: every colour, size and building block on one page (not linked from the site, hidden from search engines) |
| `images/` | `logo.jpg` (header, footer, browser tab), `singer-le-mans.jpg` (home page hero, Singer car card), `singer-le-mans-tall.jpg` (About page), `austin-seven.jpg` (Austin Seven car card) |

## Before going live: replace the placeholders

Every spot that still needs real details has a `<!-- TODO: ... -->` comment. Search all files for `TODO` and work through them.

Use find-and-replace across all files for the contact details:

| Placeholder | Replace with |
|---|---|
| `27820000000` | Your number in international form, without `+` or the leading 0 (e.g. `27831234567`) |
| `082 000 0000` | Your number as people read it (e.g. `083 123 4567`) |
| `bookings@example.com` | Your email address |
| `your-instagram-name` | Your Instagram name (About page) |
| `your-facebook-page` | Your Facebook page name (About page) |

Other placeholders:
- **Cars** (`cars.html`, plus the cards and list on `index.html`): the name, colour, seats, minimum hours (`__`) and hourly rate (`R____`).
- **Photos**: put each photo in `images/` (e.g. `images/jaguar.jpg`). Cars without a photo are listed under the photo cards on Our Cars and on the home page. When a car gets a photo, copy a car card for it, point its `<img>` at the new file, write `alt` text that describes the photo, and take the car out of both lists. Wide photos (about 1600×1067) fill the card best; `style="object-position: 50% 80%"` on the `<img>` moves the crop.
- **Gallery** (`gallery.html`): the photos are stand-ins. The note above the weddings shows how to add a real photo; any shape works, since the tile crops it and the big view shows all of it.
- **About** (`about.html`): the story in `[square brackets]` and the "Included with every hire" list.
- **Contact** (`contact.html`): the area you cover, your hours, and the address in the map link.

To add a car, copy one whole `<article class="card">...</article>` block in `cars.html` and edit it.

## Publishing on GitHub Pages

1. Push the files to the `main` branch on GitHub.
2. On GitHub, open the repo's **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, then **`main`** and **`/ (root)`**, and click **Save**.
3. After a minute or two the site is live at `https://st10442063.github.io/Grampas-Garage/`.

On a free GitHub plan the repository has to be **public** for Pages to work. You can add your own domain (e.g. `grampasgarage.co.za`) later under **Settings → Pages → Custom domain**.

## Previewing locally

```
python -m http.server 8000
```

Then open http://localhost:8000.
