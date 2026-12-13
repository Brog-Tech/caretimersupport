# CareTimers support documentation

Add Markdown files such as `privacy-policy.md` and `support.md` to `docs/`.
Give each file a top-level heading; Sphinx automatically adds the pages to the
site's navigation.

To build locally with Python 3.12:

```sh
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
sphinx-build -b html docs docs/_build/html
```

Open `docs/_build/html/index.html` to preview the site.

For publishing, select **GitHub Actions** as the source in the repository's
**Settings → Pages**. Changes pushed to `main` are then built and deployed
automatically. Pages will be available at
`https://brog-tech.github.io/caretimersupport/`, with individual pages such as
`support.html` and `privacy-policy.html`.
