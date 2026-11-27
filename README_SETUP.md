# EMF Explorer Site: Setup Notes

Static site (5 pages plus shared CSS and JS), published with GitHub Pages at [emfexplorer.space](https://emfexplorer.space). Updated 2026-11-27.

## Pages
- `index.html`: Home. Photos of the badge, kit and workshop first, then sound examples, kit contents, how it works, where to buy, workshops, and the founder story.
- `docs.html`: Assembly guide, safety, how it works.
- `demos.html`: Soundwalk videos, interactive frequency monitor, workshop slides, zine.
- `workshops.html`: Workshop details, events by year, and the inquiry form.
- `tutorials.html`: "What to listen to" field guide.

## Theme
Green/space cyberpunk: dark background grid, neon green (#39ff94), cyan (#5ef1ff) and magenta (#ff5ec4) accents, Orbitron display font and Space Mono body font (Google Fonts), animated starfield canvas (`assets/main.js`).

## Media
- Photos are capped at 1600 px on the long edge, saved as progressive JPEG with location data removed. Keep new photos to that size so pages stay fast on phones.
- The soldering demos in `docs.html` play as looping videos from `assets/video/*.mp4` (1 to 2 MB each). The smaller GIF versions in `assets/images/` load only in browsers that can't play the video.
- YouTube videos on the home page load the player only when someone presses play (see the `.yt-lite` script in `assets/main.js`).

## Contact
- Workshop inquiries go to hello@darcyneal.com. The form on `workshops.html` opens the visitor's email app with their answers filled in; it does not use a form service.

## Interactive frequency monitor
`demos.html` links out to sporklogic.com/frequency-monitor/. To embed it instead, check whether that page can run in an `<iframe>`.

## Custom domain
The `CNAME` file holds `emfexplorer.space`. DNS points the domain at GitHub Pages. See [GitHub's custom domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

## Content sources used
- https://emfexplorer.space/
- https://sporklogic.com/emf-explorer-badge/
- https://sporklogic.com/emfguide
- https://darcyneal.com/emf-explorer-badge
- https://darcyneal.com/emf-explorer-workshops
- https://darcyneal.com/category/workshops
