# SpaceX Data Science Capstone

Proyecto capstone: predicción y análisis de éxitos de aterrizaje de Falcon 9 usando datos públicos de SpaceX.

## Overview
- Recolección, limpieza, visualización y modelado predictivo en Jupyter notebooks.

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
1. Create a Python environment and install requirements:

```powershell
python -m pip install -r requirements.txt
```

2. Execute notebooks in order (programmatic, non-interactive):

```powershell
python -m nbconvert --to notebook --execute notebooks\Data_Collection.ipynb --ExecutePreprocessor.timeout=300
python -m nbconvert --to notebook --execute notebooks\Data_Wrangling.ipynb --ExecutePreprocessor.timeout=300
python -m nbconvert --to notebook --execute notebooks\EDA_Visualization.ipynb --ExecutePreprocessor.timeout=300
python -m nbconvert --to notebook --execute notebooks\EDA_SQL.ipynb --ExecutePreprocessor.timeout=300
python -m nbconvert --to notebook --execute notebooks\Predictive_Modeling.ipynb --ExecutePreprocessor.timeout=300
```

3. Optional: run the Dash app locally:

```powershell
python scripts\Plotly_Dash_Dashboard.py
```

4. Build presentation (uses `template.pptx` if available):

```powershell
python scripts\build_presentation.py
```

## Requirements
See `requirements.txt`. Install with `python -m pip install -r requirements.txt`.

