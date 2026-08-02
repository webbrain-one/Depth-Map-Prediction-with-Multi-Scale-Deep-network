# Predicción de mapas de profundidad con una red neuronal multiescala

En este proyecto, proponemos replicar la predicción de mapas de profundidad a partir de una sola imagen utilizando una red neuronal multiescala propuesta por Eigen et al. [1] (2014), implementada con PyTorch, y comparar nuestros resultados con los de estudios previos.

## Getting Started

Estas instrucciones te ayudarán a obtener una copia del proyecto y a ejecutarlo en tu máquina local para fines de desarrollo y pruebas.

## Explicación de los archivos

### main.py
Función principal del proyecto.

### model.py
Modelo CNN con una red gruesa y una red fina.

### IO.py
Maneja los datos de entrada.

### Requisitos previos

¿Qué necesitas instalar en tu entorno de Python?

```
import pytorch
```
```
import numpy as np
```
```
ejemplo
```

## Dataset
Utilizamos el dataset NYU Depth V2, proporcionado por Nathan Silberman y Rob Fergus. Este dataset contiene secuencias de video de diversas escenas interiores capturadas con cámaras RGB y de profundidad de Microsoft Kinect. Incluye 464 escenas interiores diferentes, pertenecientes a 26 tipos de escenas, y cuenta con 1446 pares densamente etiquetados de imágenes RGB y profundidad alineadas. Además, el dataset contiene un gran número de imágenes no etiquetadas nuevas.

## Tecnologías utilizadas

* Python3 - Lenguaje de programación empleado.
* Jupyter notebook - Entorno de programación utilizado.

## Autores

* **Yuqi Zhang**
* **Zheng Xu**
* **Rui Tang**
* **Xinyang Wang**
* **Sai Wu**

## Referencias
* Eigen, D., Puhrsch, C., y Fergus, R. (2014). Predicción de mapas de profundidad a partir de una sola imagen usando una red neuronal multiescala. En Advances in Neural Information Processing Systems (pp. 2366-2374).
* Dataset NYU Depth V2: Disponible en [https://cs.nyu.edu/~silberman/datasets/nyu_depth_v2.html].
* K. Karsch, C. Liu, S. B. Kang y N. England. Extracción de profundidad a partir de video usando muestreo no paramétrico. En TPAMI, 2014.
* L. Ladicky, J. Shi y M. Pollefeys. Extraer objetos de la perspectiva. En CVPR, 2014.
* Eigen, D., y Fergus, R. (2015). Predicción de profundidad, normales de superficie y etiquetas semánticas con una arquitectura convolucional multiescala común. En Proceedings of the IEEE International Conference on Computer Vision (pp. 2650-2658).

## Licencia

Este proyecto está licenciado bajo la Licencia MIT. Para más detalles, consulta el archivo [LICENSE.md](LICENSE.md).
