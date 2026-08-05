# davidely

A deliberately simple personal website inspired by plain, text-first sites like Brian Timar's and Paul Graham's.

## Site structure

- `index.html` is the homepage.
- `style.css` controls the typography, spacing, links, and photo grid.
- `writing/` contains the writing index and individual posts.
- `links/` contains the links page.
- `projects/` contains the projects page.
- `photos/` contains the photos page.
- `assets/photos/` is where photo files should go.

## Add a subpage

1. Make a new folder, for example `about/`.
2. Copy an existing page like `projects/index.html` into `about/index.html`.
3. Change the `<title>`, `<h2>`, and body content.
4. Add `<a href="about/">about</a>` to the homepage nav and `<a href="../about/">about</a>` to subpage nav menus.

## Add a writing post

1. Copy `writing/example-post.html` to a new file, for example `writing/my-essay.html`.
2. Edit the title, date, and essay text.
3. Add a list item to `writing/index.html`:

```html
<li><a href="my-essay.html">My Essay</a> <span class="date">(2026-08-05)</span></li>
```

## Add photos

1. Put the image file in `assets/photos/`, for example `assets/photos/field.jpg`.
2. Add a new figure to `photos/index.html` inside `<div class="photo-grid">`:

```html
<figure>
    <img src="../assets/photos/field.jpg" alt="Short description of the photo">
    <figcaption>Caption for the photo.</figcaption>
</figure>
```

Use descriptive `alt` text so the photo still makes sense to screen readers and search engines.

## Preview locally

Open `index.html` in a browser, or run a tiny local server:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
