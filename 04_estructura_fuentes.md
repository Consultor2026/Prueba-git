## 5. Estructura

| Carpeta o archivo | Contenido |
|---|---|
| `notebooks/` | `e1_analisis.ipynb`: el notebook del análisis (sin salidas), con carga de datos, limpieza, los cinco gráficos B1–B5 y los hallazgos. |
| `figures/` | Los gráficos exportados por el notebook: `b1_distribucion.png`, `b2_relacion.png`, `b3_evolucion.png`, `b5_geoespacial.png` y `b4_interactiva.html`. |
| `data/` | Respaldos CSV de las dos APIs (`wdi_global_respaldo.csv` y `osm_rm_respaldo.csv`), con un `README.md` que indica la fuente, la licencia y la fecha de descarga. |
| `requirements.txt` | Versiones exactas de las bibliotecas usadas. |
| `LICENSE` | Licencia MIT del código. |
| `.gitignore` | Excluye la caché de las APIs, el entorno virtual, archivos de Jupyter y secretos. |

## 6. Fuentes y licencias

- **Banco Mundial, World Development Indicators** (API v2): licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **© colaboradores de OpenStreetMap**, vía API de Overpass: licencia [ODbL](https://opendatacommons.org/licenses/odbl/).
- **Código**: licencia MIT (ver `LICENSE`).

