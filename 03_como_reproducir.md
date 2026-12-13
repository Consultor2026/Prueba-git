## 4. Cómo reproducir

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Favio-Richar/dpl1056-supermercados-rm/blob/main/notebooks/e1_analisis.ipynb)

1. Abra el notebook con la insignia de Colab, o clone el repositorio:
   `git clone https://github.com/Favio-Richar/dpl1056-supermercados-rm.git`
2. Instale las dependencias (Python 3.10 o superior): `pip install -r requirements.txt`
   Las dependencias son `matplotlib==3.11.2`, `numpy==2.4.1`, `pandas==3.0.0`, `plotly==7.2.0`, `requests==2.32.5`, `scipy==1.18.1`, `seaborn==0.13.2`.
3. Ejecute `notebooks/e1_analisis.ipynb` de principio a fin. El notebook descarga los datos de las APIs del Banco Mundial y de Overpass, los guarda en la caché `datos/` y exporta las figuras a `figures/`.

Si las APIs no responden, usar los respaldos de data/.

