# CareTimers support documentation

## Add your pages

Copy `privacy-policy.md` and `support.md` into the `docs/` folder. Give each
file a top-level heading (for example, `# Support`); Sphinx automatically adds
the pages to the site's navigation. You can upload the files using GitHub's
**Add file → Upload files** button inside `docs/` or commit them locally.

## Preview locally

Install [Pixi](https://pixi.sh/latest/installation/), then run:

```sh
pixi run --locked build
```

Pixi installs the locked dependencies automatically. Open
`docs/_build/html/index.html` to preview the site. Pixi is not needed if you
only upload files through GitHub.

## Publish on GitHub Pages

1. Merge the documentation pull request into `main` and add your Markdown files.
2. In the repository, open **Settings → Pages**. Under **Build and deployment**,
   select **GitHub Actions** as the source.
3. Open the **Actions** tab and select **Deploy documentation**. If the run
   triggered by the merge or file upload failed before Pages was configured,
   select **Run workflow**, choose `main`, and run it again.
4. Once the workflow succeeds, visit
   `https://brog-tech.github.io/caretimersupport/`. Your pages will have URLs
   such as `https://brog-tech.github.io/caretimersupport/support.html` and
   `https://brog-tech.github.io/caretimersupport/privacy-policy.html`.

Later changes pushed to `main` are published automatically. Check the Actions
tab if a deployment does not succeed.
