# kind-hub

Kind Library — a browsable library of 100 study PDFs across 4 subjects
(Engineering Mathematics II, Signals & Systems, Falsafah, Digital Electronics),
published as a static site with GitHub Pages.

- The site itself is the static build in the repo root (`index.html`,
  `library.json`, `toc.json`, `assets/`). The reader shows pre-rendered page
  images from `assets/pages/`.
- The 100 source PDFs live under `assets/pdfs/`, encrypted with a password
  (AES-256). Opening one asks for the password.
- Search on the Pages site matches document titles only; full content search
  needs the server version.

Live site: https://nuruddin7hub.github.io/kind-hub/
