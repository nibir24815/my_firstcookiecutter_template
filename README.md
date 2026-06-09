## myfirst cookiecuttertemplate

![PyPI version](https://img.shields.io/pypi/v/cookiecutter.svg)

idk

* [GitHub](https://github.com/nibir24815/cookiecutter/) | [PyPI](https://pypi.org/project/cookiecutter/) | [Documentation](https://nibir24815.github.io/cookiecutter/)
* Created by [Nibir Baruah](idk) | GitHub [@nibir24815](https://github.com/nibir24815) | PyPI [@idk](https://pypi.org/user/idk/)
* MIT License

## Features

* TODO

## Documentation

Documentation is built with [Zensical](https://zensical.org/) and deployed to GitHub Pages.

* **Live site:** https://nibir24815.github.io/cookiecutter/
* **Preview locally:** `just docs-serve` (serves at http://localhost:8000)
* **Build:** `just docs-build`

API documentation is auto-generated from docstrings using [mkdocstrings](https://mkdocstrings.github.io/).

Docs deploy automatically on push to `main` via GitHub Actions. To enable this, go to your repo's Settings > Pages and set the source to **GitHub Actions**.

## Development

To set up for local development:

```bash
# Clone your fork
git clone git@github.com:your_username/cookiecutter.git
cd cookiecutter

# Install in editable mode with live updates
uv tool install --editable .
```

This installs the CLI globally but with live updates - any changes you make to the source code are immediately available when you run `idk`.

Run tests:

```bash
uv run pytest
```

Run quality checks (format, lint, type check, test):

```bash
just qa
```

## Author

mlproject was created in 2026 by Nibir Baruah.

Built with [Cookiecutter](https://github.com/cookiecutter/cookiecutter) and the [audreyfeldroy/cookiecutter-pypackage](https://github.com/audreyfeldroy/cookiecutter-pypackage) project template.
