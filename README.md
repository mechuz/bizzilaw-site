# bizzilaw.com

The BizziLaw site: sales page, free-trial reservations and the live demo. Everything served is in `public/`.
Pushing to `main` publishes it to GitHub Pages (`.github/workflows/deploy.yml`).

The source is built in the private `mechuz/claude` repo (`bizzilaw/`, `python3 bizzilaw/build_demo.py`) and copied here.
The demo app in `public/app/` is obfuscated and domain-locked; see `public/disclosure.html`.
