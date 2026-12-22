# mirror-test-gh

> The canonical repository is <https://github.com/mcallaghan/mirror-test-gh>.
> The copy at <https://gitlab.pik-potsdam.de/maxca/mirror-test-gh> is a read-only mirror,
> so please open issues and pull or merge requests at the canonical repository.

## Getting started

Install dependencies and set up the development environment

```
uv sync
uv add -e .
```

## Development

Run code quality checks before committing:

```
uv run prek run --all-files
```