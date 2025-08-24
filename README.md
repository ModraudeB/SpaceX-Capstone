# SpaceX Data Science Capstone

Proyecto capstone: predicción y análisis de éxitos de aterrizaje de Falcon 9 usando datos públicos de SpaceX.

## Overview
- Recolección, limpieza, visualización y modelado predictivo en Jupyter notebooks.
- Nota: la carpeta `scripts/` contiene utilidades y artefactos auxiliares que NO se consideran en el análisis principal de este repositorio; el foco son los notebooks y los datos en `data/`.

## Files
- notebooks/Data_Collection.ipynb
- notebooks/Data_Wrangling.ipynb
- notebooks/EDA_Visualization.ipynb
- notebooks/EDA_SQL.ipynb
- notebooks/Interactive_Map_Folium.ipynb
- notebooks/Predictive_Modeling.ipynb
- scripts/Plotly_Dash_Dashboard.py
- scripts/normalize_and_query.py
- scripts/generate_sql_results.py
- scripts/build_presentation.py

## How to Run
1. Create and activate a Python virtual environment (PowerShell example):

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip; python -m pip install -r requirements.txt
```

2. Execute the notebooks in the recommended order (programmatic, non-interactive). Example using nbconvert:

```powershell
python -m nbconvert --to notebook --execute notebooks\Data_Collection.ipynb --ExecutePreprocessor.timeout=300
python -m nbconvert --to notebook --execute notebooks\Data_Wrangling.ipynb --ExecutePreprocessor.timeout=300
python -m nbconvert --to notebook --execute notebooks\EDA_Visualization.ipynb --ExecutePreprocessor.timeout=300
python -m nbconvert --to notebook --execute notebooks\EDA_SQL.ipynb --ExecutePreprocessor.timeout=300
python -m nbconvert --to notebook --execute notebooks\Predictive_Modeling.ipynb --ExecutePreprocessor.timeout=300
```

3. Optional utilities
- The `scripts/` folder contains helper scripts (Dash app, presentation builder). They are not part of the primary analysis and may require extra dependencies; run them only if needed.

4. Build presentation (uses `template.pptx` if available):

```powershell
python scripts\build_presentation.py
```

## Requirements
The environment requirements are listed in `requirements.txt`. The set was generated from imports across the notebooks (excluding `scripts/`). Install with:

```powershell
python -m pip install -r requirements.txt
```

