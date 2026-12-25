# Township America Python SDK

Sync and async Python client for the Township America API (`https://developer.townshipamerica.com`): PLSS and Texas TXSS conversion, plus Energy, Federal Land and Texas parcel reports. Published to PyPI as `townshipamerica`. Requires Python 3.9+. The MCP server is a separate repo (`python-mcp`).

## Commands

```bash
pip install -e ".[dev]"
pytest -q
hatch build      # needs: pip install hatch
```

No lint or type check is configured.

## Verification

Run `pytest -q`. The only workflow is publish, so no CI runs on pull requests.

## Release

Pushing a `v*` tag runs `.github/workflows/publish.yml`: tests, build, a check that the tag matches the `version` in `pyproject.toml`, then `hatch publish` to PyPI (secret `PYPI_API_TOKEN`). "A tag should never publish code the suite rejects."

## Rules

- `base_url` must use HTTPS to protect the API key in transit (`townshipamerica/client.py`).
- In report array sections, "silent truncation is never allowed" (`townshipamerica/models.py`).

## Gotchas

- The version is also written in `townshipamerica/__init__.py` (fallback) and in both `User-Agent` headers in `townshipamerica/client.py`. The tag check covers only `pyproject.toml`.
- A failed report section is listed in `meta.unavailable` instead of failing the report (`README.md`).

## Docs map

- `README.md`: public API, methods, exceptions, report sections.
- `CHANGELOG.md`: add an entry for a release; breaking changes are marked there.
