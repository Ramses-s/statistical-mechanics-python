# Mecánica estadística con Python

[English](README.md) · **Español**

¿Qué determina la posición de un máximo? En el paramagneto de espín 1, duplicar el campo desplaza el máximo de la capacidad calorífica hacia una temperatura dos veces mayor. En el espectro de radiación bidimensional, duplicar la temperatura reduce a la mitad la longitud de onda del máximo.

[Ver los cálculos y las seis gráficas](statistical_mechanics.ipynb)

## Resultados del modelo

| Sistema | Resultado numérico |
|---|---|
| Gas relativista clásico | La entropía por partícula pasa de 7.99 a 38.37 en unidades de kB entre 10⁴ y 10¹¹ K. |
| Espín 1 | Al aumentar el campo reducido de 1 a 2, el máximo pasa de T = 0.524 a 1.055. |
| Radiación 2D | El máximo pasa de 1.469 µm a 0.732 µm al subir de 2 500 a 5 000 K. |

Los máximos corresponden a los puntos de la malla. El notebook explica la diferencia entre las unidades reducidas y las del SI y contrasta el espectro con la condición analítica del máximo.

## Ejecución

Desde la carpeta del proyecto, ejecuta los comandos siguientes. El notebook guarda tres figuras PNG en el directorio de trabajo. Si lo ejecutas de nuevo, reemplazará los archivos del mismo nombre.

```bash
python -m pip install -r requirements.txt notebook
jupyter notebook statistical_mechanics.ipynb
```
