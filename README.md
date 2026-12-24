# Elevated • Drone landing page

A single-page design study pairing a drone hero image with animated typography. The page uses HTML, CSS and TweenMax from GSAP 2.

## Preview locally

Run this from the directory containing [index.html](index.html).

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [the preview](http://127.0.0.1:8000/) and reload to replay the entrance sequence. No package installation or build step is required. Animation needs access to the cdnjs script referenced in the HTML.

## Editing and checking the page

- Change copy and animation timing in [index.html](index.html). Keep selectors aligned with the markup.
- Adjust positioning and typography in [style.css](style.css). Check for clipped text at phone and desktop widths.
- Replace the hero in [images](images/) and check the path's capitalization. If the image appears but motion fails, inspect the browser console and the TweenMax request.

The navigation labels are visual elements in this prototype. Check keyboard access and reduced-motion behavior before adapting it for a live site.
