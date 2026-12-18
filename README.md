[readme_del_repositorio.md](https://github.com/user-attachments/files/36568157/readme_del_repositorio.md)
# Examen Aplicado ML1 — California Housing

Hola, este es mi repositorio para el examen aplicado de **Machine Learning 1** (Ingeniería en IA). Aquí dejo todo el flujo de trabajo con el dataset **California Housing** (`fetch_california_housing`, 20.640 filas y 9 columnas), desde mirar los datos hasta comparar modelos.

## Dataset y tarea
- **Datos:** [Scikit-Learn — California Housing](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html) (8 variables numéricas + `MedHouseVal`).
- **Qué intenté resolver:** regresión supervisada para estimar el valor mediano de vivienda, apoyado con PCA y K-Means para entender mejor los grupos de zonas.

## Cómo lo trabajé 
1. **EDA:** revisé distribuciones, correlaciones y outliers; los 13 gráficos quedaron en `figures/` (dpi=150).
2. **Split primero:** separé 80/20 antes de escalar o transformar, para que el test no se filtre al entrenamiento.
3. **No supervisado:** probé PCA y K-Means como exploración complementaria.
4. **Modelos:** comparé **Ridge** y **Random Forest** con `GridSearchCV`.

## Resultados 
También está el CSV en `comparacion_modelos.csv`.

| Modelo | RMSE | MAE | R2 | MAPE | R2 Train | Tiempo (s) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Random Forest** | **0.5051** | **0.3274** | **0.8053** | **0.1891** | 0.9736 | 76.7582 |
| Regresión Ridge | 0.7456 | 0.5332 | 0.5758 | 0.3195 | 0.6126 | 1.4733 |

Random Forest rindió bastante mejor que Ridge en prueba, aunque se nota diferencia entre `R2 Train` (0.9736) y `R2` (0.8053), así que hay algo de sobreajuste que vale la pena tener en cuenta.

## Archivos del repositorio
- `ML1_ExamenAplicado_Luisromero.ipynb`: cuaderno ejecutado con salidas.
- `figures/`: 13 imágenes `.png`.
- `comparacion_modelos.csv`: tabla exportada.
- `requirements.txt`: dependencias del entorno (`pip freeze` de Colab).
- `README.md`: este resumen.

## Instalar dependencias
```bash
pip install -r requirements.txt
```
*(Viene de Colab, así que tiene paquetes de más; lo principal es `numpy`, `pandas`, `matplotlib`, `seaborn` y `scikit-learn`.)*

## Video (max. 8 min)
- Link: https://drive.google.com/file/d/1uECs2jw4ySkKdL4GmZg27mMrvs1xxiI7/view?usp=drive_link 

## Uso de IA generativa
Usé Gemini IA como apoyo para ordenar ideas, destrabar errores en Colab/GitHub y redactar parte del texto; revisé y validé los resultados y conclusiones yo mismo para entender a mayor profundidad  cada paso realizado.
