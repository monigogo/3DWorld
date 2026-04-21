# 3D Population World Globe

Visualización interactiva en 3D de la distribución de la población mundial utilizando datos geoespaciales y representaciones esféricas.


<img width="400" height="400" alt="globo_girando (1)" src="https://github.com/user-attachments/assets/0b804b7e-fef2-4c69-8ca0-282f58f20a24" />


## 🚀 Descripción

Este proyecto procesa datos de población global en formato TIFF (GeoTIFF) para generar visualizaciones 2D y 3D. Utiliza técnicas de agregación de datos para manejar grandes conjuntos de información y permite explorar la densidad poblacional sobre un globo interactivo.

## 🛠️ Tecnologías

*   **Python**: Lenguaje principal de desarrollo.
*   **Jupyter Notebook**: Entorno interactivo para el análisis y visualización.
*   **Rasterio**: Para la lectura y manipulación de datos geográficos (GeoTIFF).
*   **Plotly**: Generación de gráficos 3D interactivos.
*   **Matplotlib**: Visualizaciones de datos en 2D y mapas de calor.
*   **NumPy / PIL**: Procesamiento de matrices e imágenes para texturas del globo.

## 📊 Funcionalidades

1.  **Procesamiento de Datos Geoespaciales**: Lectura de archivos `.tif` con `rasterio` y limpieza de valores nulos.
2.  **Agregación por Bloques**: Reducción de la resolución de los datos mediante una agregación espacial (ej. bloques de 200x200km) para mejorar el rendimiento de la visualización.
3.  **Mapa de Calor 2D**: Visualización de la población agregada en escala logarítmica.
4.  **Globo Terrestre 3D**: Proyección de los datos sobre una esfera interactiva, incluyendo texturas topográficas extraídas de imágenes satelitales (NASA Blue Marble).

## 📥 Requisitos

Para ejecutar este cuaderno, necesitarás instalar las siguientes dependencias:

```bash
pip install rasterio plotly matplotlib numpy pillow
```

## 📋 Uso

1.  Asegúrate de tener el archivo de datos de población (ej. `global_pop_2030_CN_1km_R2025A_UA_v1.tif`) en el mismo directorio que el notebook.
2.  Ejecuta las celdas del archivo [3Dworld.ipynb](3Dworld.ipynb).
3.  La primera parte cargará y mostrará una vista previa en 2D.
4.  La segunda parte descargará la textura de la Tierra y generará el modelo 3D interactivo.

---
Proyecto desarrollado para la visualización de datos demográficos globales.
