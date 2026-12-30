# Installation and runtime prerequisites

## Core environment

The project declares its core Python dependencies in `pyproject.toml`. Use Python 3.11 or newer and install from the repository root in an isolated environment.

Linux/macOS:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

Windows PowerShell:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e .
```

Optional PostGIS and interactive integrations are declared as extras:

```bash
python -m pip install -e ".[postgis,interactive]"
```

Use the project's declared extras rather than installing GeoPandas, Shapely, database drivers, or Folium globally. Native geospatial wheels and dependencies vary by OS/architecture; when pip cannot resolve a compatible wheel, follow the upstream [GeoPandas installation guidance](https://geopandas.org/en/stable/getting_started/install.html) and verify the GDAL/PROJ/GEOS runtime actually loaded.

## Verification

Run the synthetic example from the repository root:

```bash
python examples/01-spatial-joins/run.py
```

Additional demos write generated artifacts; use a disposable output directory and review paths before cleanup. This guide does not establish production suitability or validate every optional integration.

**Status: pyproject-based core and optional-extra installation documented; no independent clean-machine install performed in this audit.**
