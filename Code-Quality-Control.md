## General

We're not overly picky, but please follow the Python PEP8 standards we want to adhere to.

- Always use under_scores, not camelCase.
- Always use four (4) spaces, not tabs.
- Avoid one-line if statements.
- Keep things simple; keep in mind that this is a tool for sysadmins and not Python developers.
- Use modules that are easily available (e.g. EPEL) but preferably in the base OS; otherwise, they have to be packaged.
  with the app, which usually runs afoul of distribution packaging guidelines.
- libcobblersignatures is Python 3 only.

## pre-commit

This repository uses pre-commit to verify that most of our code standards are automatically enforced. To install the pre-commit hooks, [install pre-commit](https://pre-commit.com/#install) (preferably into your venv) and then the hooks with:

```bash
pre-commit install
```