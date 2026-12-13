TRIVIA SHOWDOWN — INSTALLABLE WEB APP

Files:
- index.html: the game
- manifest.webmanifest: install metadata
- sw.js: offline app-shell cache
- icon-192.png and icon-512.png: home-screen icons

IMPORTANT:
A PWA must be served from HTTPS (or localhost). Opening index.html directly from
your phone's Downloads folder will not enable installation.

EASIEST FREE PUBLISHING METHOD — GITHUB PAGES:
1. On GitHub, create a new public repository named trivia-showdown.
2. Upload ALL files in this folder to the repository root.
3. Open repository Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select branch main and folder /(root), then Save.
6. Wait for GitHub Pages to publish the site.
7. Open the published HTTPS address in Chrome on Android.
8. Open Chrome's ⋮ menu and choose Install app or Add to Home screen.

The question bank downloads from the OpenTriviaQA raw GitHub files when you
press Load Questions. The app shell is cached for subsequent launches, while
question data and used-question history are stored in browser local storage.
The app requires an internet connection to fetch new question files.

Question content is adapted from OpenTriviaQA by uberspot under CC BY-SA 4.0.
Keep this attribution with the app and share adaptations under the same license.
