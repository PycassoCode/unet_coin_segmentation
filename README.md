# Práctica 3 – U-Net
Aprendizaje Automático II · Sara Carrizosa Tomé y Karla Mederos Delgado

Segmentación binaria de monedas con una U-Net. Sobre el modelo de referencia se estudian dos cosas:

- **Simplificación de la red**: reducción progresiva del número de canales en cada etapa del encoder y del decoder.
- **Ablación de las conexiones skip**: eliminación progresiva de las conexiones entre encoder y decoder.

## Estructura del repositorio

```
.
├── Monedas/                     # dataset: 4 imágenes de entrenamiento y 4 de test, con sus máscaras
│   ├── imagenes_entrenamiento/
│   ├── etiquetas_entrenamiento/
│   ├── imagenes_test/
│   └── etiquetas_test/
├── comun.ipynb                  # código base corregido, funciones comunes y baseline
├── P3_parte_A.ipynb             # experimentos de reducción de canales
├── P3_parte_B.ipynb             # experimentos de ablación de skips
└── resultados/
    ├── baseline.csv             # una fila por (configuración, semilla)
    ├── parte_A.csv
    ├── parte_B.csv
    ├── cruce.csv                # ablación de skips sobre el modelo reducido
    ├── historial/               # loss, exactitud e IoU por época (JSON)
    ├── figuras/                 # predicciones de test y comparaciones de bordes
    └── preds/                   # predicciones de test (.pt, no se suben a git)
```

## Cómo ejecutarlo (Google Colab)

1. Tener la carpeta del repositorio en Google Drive.
2. Abrir el cuaderno en Colab y activar la GPU: *Entorno de ejecución → Cambiar tipo de entorno de ejecución → GPU*.
3. En la celda **0.0 Configuración**, cambiar `RUTA_REPO` por la ruta de la carpeta en Drive.
4. Ejecutar las celdas en orden. Los resultados se guardan en `resultados/`.

Si Colab se desconecta a mitad, basta con volver a ejecutar: los experimentos que ya están en el CSV se saltan.

## Modelo

U-Net de 4 niveles para segmentación binaria (entrada `[N, 3, 512, 512]`, salida `[N, 1, 512, 512]` en logits). Respecto al código base se han corregido sus errores y se han añadido dos parámetros, cuyos valores por defecto reproducen la red original:

- `canales`: canales de e1, e2, e3, e4 y del bottleneck. Por defecto `(64, 128, 256, 512, 1024)`.
- `skips`: qué conexiones skip (s1, s2, s3, s4) están activas. s1 es la más superficial (512×512) y s4 la más profunda (64×64). Por defecto todas.

## Condiciones de los experimentos

Iguales para todas las configuraciones:

- 50 épocas, Adam (lr = 1e-3, weight_decay = 1e-5), `BCEWithLogitsLoss`, batch de 2, imágenes a 512×512.
- 3 semillas por configuración: 42, 43 y 44. Se informa la media y la desviación típica.
- Métricas sobre test: exactitud por píxel, IoU y Dice, además del número de falsos positivos y falsos negativos.

| Experimento | Configuraciones | Fichero |
|---|---|---|
| Baseline | Canales `(64, 128, 256, 512, 1024)`, todas las skips | `baseline.csv` |
| Reducción de canales | Canales divididos entre 2, 4, 8, 16 y 32 | `parte_A.csv` |
| Ablación de skips | 9 combinaciones de skips desactivadas | `parte_B.csv` |
| Cruce | Las mismas 9 combinaciones sobre el modelo reducido elegido | `cruce.csv` |