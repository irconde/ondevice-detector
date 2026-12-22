# ondevice-detector

Detección de objetos que se ejecuta por completo en el navegador, sin servidor. La página carga un modelo RF-DETR nano cuantizado a INT8 y lo ejecuta con ONNX Runtime Web (WebAssembly). Ninguna imagen sale del dispositivo.

Forma parte del bloque de aprendizaje automático en el dispositivo (on-device ML) del curso de formación para profesorado de FP, y enlaza con el bloque de Roboflow: el modelo procede del mismo conjunto de peces de acuario.

## Qué hace

1. Descarga el modelo (unos 34 MB) la primera vez que se abre la página.
2. Permite elegir una foto de la galería, hacer una con la cámara trasera del móvil o usar la imagen de ejemplo.
3. Detecta objetos de 4 clases, dibuja las cajas con su etiqueta y confianza, y muestra la latencia de inferencia.
4. La latencia es la mediana de 3 ejecuciones consecutivas, porque la primera incluye el calentamiento.

## Contenido del repositorio

| Ruta | Contenido |
|---|---|
| `index.html` | Interfaz y lógica (preprocesado, inferencia, posprocesado y dibujo) |
| `ort/` | ONNX Runtime Web 1.31.1, solo el backend WebAssembly |
| `model/rfdetr-nano_int8.onnx` | RF-DETR nano, INT8, entrada de 384 px, calibrado con 20 imágenes de entrenamiento |
| `ejemplo.jpg` | Imagen de ejemplo de Wikimedia Commons (CC BY-SA 4.0), ver abajo |
| `.nojekyll` | Evita que GitHub Pages procese los ficheros con Jekyll |

## Modelo y cifras de referencia

Medidas sobre 47 imágenes de test, con el modelo exportado a ONNX desde `aquarium-respaldo-1-rfdetr-nano-t1`:

| Variante | Tamaño | mAP50 |
|---|---|---|
| FP32 | 112,9 MB | 0,723 |
| INT8 | 35,7 MB | 0,741 |

La cuantización a INT8 reduce el tamaño unas tres veces sin pérdida medible de precisión en este test. La columna 0 de los logits corresponde a una clase ficticia; las clases reales son las columnas 1 a 4.

## Publicación en GitHub Pages

Publicada en https://irconde.github.io/ondevice-detector/ (Settings > Pages > Source: rama `main`, carpeta raíz). Probada en un móvil real (iPhone, un hilo): carga del modelo 3,7 s, inferencia 778 ms, 2 peces detectados en la imagen de ejemplo.

Ningún fichero supera el límite de 100 MB de GitHub. La página es estática y se puede servir también con `python -m http.server` desde la raíz del repositorio.

## Limitaciones conocidas

- GitHub Pages no envía las cabeceras COOP y COEP, por lo que WebAssembly corre con un solo hilo (`numThreads = 1`). La latencia en un móvil será mayor que la medida en escritorio con dos hilos (526 ms para INT8 en Node).
- Probada en Chrome headless de escritorio, donde detecta 8 peces en la imagen de ejemplo. En un iPhone real tardó 778 ms por imagen (mediana de 3 ejecuciones) con un hilo; es una sola prueba en un modelo de móvil.
- En Mac con chip M4 la variante INT8 resultó más lenta que FP32 en CPU, al contrario que en x86, donde es unas dos veces más rápida. Conviene medir en el dispositivo de destino.

## Imagen de ejemplo

`ejemplo.jpg` es [Yellowface angelfish, Baltimore Aquarium](https://commons.wikimedia.org/wiki/File:Yellowface_angelfish,_Baltimore_Aquarium.jpg), de PlanespotterA320, publicada en Wikimedia Commons bajo [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0). Se ha reducido a 1024 px de ancho; no se han hecho más cambios. No procede del dataset de Roboflow.

## Datos del modelo y licencia

El modelo se calibró y evaluó con imágenes de la versión 1 del proyecto `aquarium-respaldo` de Roboflow, sujetas a la [Platform Dataset License 1.0](https://roboflow.com/platform-dataset-license-1-0). Esa licencia permite compartir modelos entrenados con el dataset, pero restringe la redistribución de las imágenes a la plataforma de Roboflow. Este repositorio no contiene imágenes del dataset. 
## Licencia del código

El código propio de este repositorio (`index.html`) se publica bajo licencia [MIT](LICENSE). No cubre el resto de componentes, que conservan la suya:

- `ort/`: ONNX Runtime Web, de Microsoft, licencia MIT.
- `model/`: pesos derivados de RF-DETR nano (Roboflow); comprueba la licencia del modelo base en el [repositorio de RF-DETR](https://github.com/roboflow/rf-detr) antes de reutilizarlos.
- `ejemplo.jpg`: CC BY-SA 4.0, ver arriba.
