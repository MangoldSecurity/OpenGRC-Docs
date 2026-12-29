# OpenGRC Community Docs

This repository contains the documentation for the Community edition of [OpenGRC](https://github.com/LeeMangold/OpenGRC), a cyber Governance, Risk, and Compliance (GRC) web application for small businesses and teams.

It does not apply to OpenGRC Enterprise.

**Live documentation**: https://docs.opengrc.com

## Local Development

This documentation site is built with [MkDocs](https://www.mkdocs.org/).

```bash
# Install the pinned MkDocs Material theme (includes MkDocs)
pip install -r requirements.txt

# On some systems (e.g., Debian/Ubuntu), you may need:
# pip install -r requirements.txt --break-system-packages
# Note: This bypasses system package protection. Consider using a virtual environment instead.

# Serve locally with live reload
mkdocs serve

# Build static site
mkdocs build
```

The local server runs at http://127.0.0.1:8000 by default.

## Publishing

The site is hosted on GitHub Pages. The workflow in `.github/workflows/docs.yml` builds it on every pull request and publishes it on every push to `main`. To publish again without a new commit, run the **Docs** workflow by hand from the **Actions** tab.

The build uses `mkdocs build --strict`, so any MkDocs warning fails it. The theme version is pinned in `requirements.txt`; update it there in a pull request.

The custom domain, `docs.opengrc.com`, is set under **Settings > Pages** in this repository.

## Contributing

1. Fork this repository
2. Create a branch for your changes
3. Add or edit Markdown files in the `docs/` directory
4. Update `mkdocs.yml` navigation if adding new pages
5. Test locally with `mkdocs serve`
6. Submit a pull request

## License

This documentation is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International license. The OpenGRC application is licensed separately, under the [Elastic License 2.0](https://github.com/LeeMangold/OpenGRC/blob/main/LICENSE.txt).
