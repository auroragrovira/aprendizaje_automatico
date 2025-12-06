# Aprendizaje Automático

Este repositorio contiene una colección de implementaciones en Python de algoritmos fundamentales de Inteligencia Artificial y Machine Learning, desarrollados desde cero con fines educativos.

## 📋 Contenido

El proyecto incluye implementaciones puras (sin librerías externas de ML) de los siguientes conceptos:

- **Redes Neuronales (`red_neuronal.py`, `neurona_original.py`)**: 
  - Implementación manual de una red neuronal multicapa.
  - Incluye propagación hacia adelante (*feedforward*) y retropropagación (*backpropagation*).
  - Cálculo de pesos y manejo de errores sin frameworks como TensorFlow o PyTorch.

- **Algoritmos Genéticos (`evolution_algorithm.py`, `evolution_original.py`)**:
  - Simulación de evolución biológica para optimización.
  - Funciones de selección, cruce (*crossover*), mutación y cálculo de *fitness*.
  - Generación y gestión de poblaciones.

- **Algoritmos de Búsqueda (`busqueda.py`)**:
  - Lógica de búsqueda y adaptación de pesos similar a un perceptrón.
  - Integración y suavizado de datos de entrada.

## 🛠️ Tecnologías

- **Lenguaje**: Python 3
- **Dependencias**: Ninguna externa. Se utilizan únicamente librerías estándar como `math` y `random`.

## 🚀 Instalación y Uso

Dado que no hay dependencias externas, no es necesario instalar paquetes adicionales.

1. Clona el repositorio:
   ```bash
   git clone <url-del-repositorio>
   ```
2. Navega al directorio:
   ```bash
   cd Aprendizaje_automatico
   ```
3. Ejecuta los scripts directamente con Python:
   ```bash
   python red_neuronal.py
   python evolution_algorithm.py
   ```

## 📝 Notas Adicionales

- El código fuente contiene comentarios en español detallando la lógica de los algoritmos (`recalcularPesos`, `crearPoblacion`, etc.).
- Algunos archivos contienen referencias comentadas a `pyoo` (Python-OpenOffice), lo que sugiere que originalmente estos scripts podían interactuar con hojas de cálculo para la entrada/salida de datos.
