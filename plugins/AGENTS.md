# plugins/

## Overview

Custom Sphinx extensions and validation plugins used during the documentation build. These are Python modules loaded by `conf.py`.

## Structure

```text
plugins/
|-- adopters_schema.py      # Shared schema constants + validation for adopters.yaml (no Sphinx dependency)
|-- ros_checkers.py         # sphinxlint checker: one sentence per line for .rst/.md
|-- sphinx_adopters.py      # Sphinx extension: `.. adopters-table::` directive → filterable HTML table
`-- sphinx_sitemap_ros.py   # Sphinx extension: customized sitemap.xml generator (forked from sphinx_sitemap)
```

## Where To Look

| Task | Location | Notes |
|------|----------|-------|
| Validate adopters YAML | `adopters_schema.py` | Also used by tests (no Sphinx import) |
| Sentence-per-line linting | `ros_checkers.py` | Shells out to `sphinx_sentence_scan_single` |
| Adopters table directive | `sphinx_adopters.py` | Reads `adopters.yaml`, generates interactive HTML table |
| Sitemap generation | `sphinx_sitemap_ros.py` | Multi-language, multi-version sitemap with skip support |
