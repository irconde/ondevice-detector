# Avisos y licencias de terceros

Este proyecto incluye pesos derivados de RF-DETR Nano (Roboflow, https://github.com/roboflow/rf-detr), publicados bajo la licencia Apache 2.0. El fichero `weights.pt` (dataset de Kaggle) y los ficheros `rfdetr-nano*.onnx` (página web) son el resultado de ajustar (fine-tuning) esos pesos con el conjunto de acuarios del taller; el ONNX además está cuantizado a INT8 en algunas variantes. Modificado respecto al original: sí.

RF-DETR: Robinson, Robicheaux, Popov, Ramanan, Peri. «RF-DETR: Real-Time Detection Transformer». ICLR 2026. https://arxiv.org/abs/2511.09554

El modelo usa un backbone DINOv2 (Meta AI) y se preentrenó con Objects365. Los datos de ajuste, de test y de calibración proceden de Aquarium Combined, de Brad Dwyer / Roboflow (https://universe.roboflow.com/roboflow-20-vl/aquarium-combined-nlke), con licencia CC BY 4.0 (la copia de Universe declara MIT). Cualquier uso de las imágenes debe mantener esta atribución.

El código de la página (index.html) tiene licencia MIT. Los pesos y modelos tienen licencia Apache 2.0, no MIT: indicarlo para no mezclarlas.

Texto de la licencia Apache 2.0: LICENSE-APACHE-2.0.txt. El código propio (index.html) está bajo MIT, ver LICENSE.
