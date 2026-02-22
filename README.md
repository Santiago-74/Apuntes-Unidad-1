# Apuntes Unidad 1: Introducción a la Graficación por Computadora

Este repositorio contiene la investigación documental correspondiente a la **Unidad 1** de la asignatura **Graficación**

---

## 📑 Índice
1. [Historia y evolución](#11-historia-y-evolución-de-la-graficación-por-computadora)
2. [Áreas de aplicación](#12-áreas-de-aplicación)
3. [Aspectos matemáticos](#13-aspectos-matemáticos-de-la-graficación)
4. [Modelos del color](#14-modelos-del-color-rgb-cmy-hsv-y-hsl)
5. [Representación y trazo](#15-representación-y-trazo-de-líneas-y-polígonos)
6. [Procesamiento de mapas de bits](#16-procesamiento-de-mapas-de-bits)

---

## 1.1. Historia y evolución de la graficación por computadora
La graficación ha pasado de ser una herramienta de visualización de datos científicos a la base de la interacción humana moderna. Su evolución se divide en etapas tecnológicas clave:

* **Era Pre-Pixel (1950s - 1970s):** Surgió para visualizar cálculos matemáticos y trayectorias militares. Se utilizaban pantallas vectoriales que dibujaban líneas de luz continuas.
* **Hito Histórico:** Ivan Sutherland introdujo **Sketchpad** en 1963, estableciendo las bases de la graficación interactiva.
* **La Revolución del Rasterizado (1980s - 1990s):** La llegada de la PC y las tarjetas VGA democratizaron el color. Se produjo el cambio crítico de la línea de comandos a la **Interfaz Gráfica de Usuario (GUI)**.
* **Realismo Programable (2000s - Presente):** Marcada por la era del GPU y la IA, permitiendo el trazado de rayos (*Ray Tracing*) y simulación física en tiempo real.

---

## 1.2. Áreas de aplicación
La graficación no es solo estética; es ingeniería aplicada en múltiples sectores:

1.  **Ciencia y Medicina:** Visualización de datos volumétricos (MRI, tomografías) para diagnósticos y simulación de cirugías libres de riesgo.
2.  **Diseño e Ingeniería (CAD/CAM):** Análisis estructural en arquitectura y pruebas de aerodinámica automotriz mediante túneles de viento virtuales.
3.  **Entretenimiento y Arte:** Videojuegos con renderizado de millones de polígonos y efectos visuales cinematográficos (VFX).
4.  **Capacitación:** Simuladores de vuelo y entornos virtuales para el manejo de maquinaria peligrosa.

---

## 1.3. Aspectos matemáticos de la graficación
El software interpreta formas como listas de coordenadas y operaciones matriciales.

* **El Lienzo Digital:** Existe un reto entre el espacio continuo (matemáticas puras) y el espacio discreto (píxeles de la pantalla).
* **Primitivas Geométricas:** Los bloques básicos son el punto (vector de posición), la línea y el polígono (generalmente triángulos por ser coplanares).
* **Coordenadas:** En sistemas gráficos, el origen **(0,0)** suele ser la esquina superior izquierda, donde el eje $Y$ aumenta hacia abajo.

---

## 1.4. Modelos del color: RGB, CMY, HSV y HSL
Un modelo de color es un sistema de coordenadas para cuantificar el espectro lumínico.

| Modelo | Tipo | Aplicación | Descripción |
| :--- | :--- | :--- | :--- |
| **RGB** | Aditivo | Monitores, Web, OpenGL | Basado en luz; parte del negro y suma color hacia el blanco. |
| **CMY/K** | Sustractivo | Impresoras, medios físicos | Basado en pigmentos; parte del blanco (papel) y resta luz. |
| **HSV / HSL** | Perceptual | Selectores de color (UI), Visión | Basado en la percepción humana: Matiz, Saturación y Brillo/Luz. |

---

## 1.5. Representación y trazo de líneas y polígonos
La **rasterización** es el proceso de convertir ecuaciones matemáticas en puntos encendidos en la pantalla. Un píxel se define por su vector de posición $(x, y)$ y su vector de color $(r, g, b)$.

### 1.5.1 Formatos de imagen  

## Creación Procedimental de un Polígono 2D en Blender

El proceso de generación del polígono se basa en la automatización de la geometría mediante la API `bpy` de Blender, utilizando lógica matemática para posicionar vértices en un espacio bidimensional.

### 1. Definición del Contenedor Geométrico
Para iniciar, el script genera una nueva estructura de datos de malla (`mesh`) y un objeto contenedor. Este objeto se vincula a la colección activa de la escena para que sea visible en el entorno 3D.

### 2. Algoritmo de Posicionamiento (Trigonometría)
La ubicación de los vértices se calcula mediante la conversión de **coordenadas polares a cartesianas**. El algoritmo sigue este flujo lógico:
* **Cálculo del Ángulo**: Se divide el círculo completo ($2\pi$) entre el número de lados deseado para obtener el intervalo angular.
* **Cálculo de Coordenadas**: Se aplican las funciones de seno y coseno multiplicadas por el radio para obtener los puntos $(x, y)$.
* **Almacenamiento**: Cada punto se guarda como un vector $(x, y, 0)$, manteniendo la figura en un plano 2D.



### 3. Generación de Aristas y Malla
Una vez obtenidos los puntos, el sistema define las conexiones (aristas) entre ellos:
* **Conexión Secuencial**: Cada vértice se conecta con el siguiente mediante su índice.
* **Cierre Automático**: Se utiliza una operación de módulo (`%`) para conectar el último vértice con el primero, cerrando así la figura geométrica.
* **Carga de Datos**: Finalmente, la función `from_pydata` inyecta los vértices y aristas calculados directamente en la malla de Blender.



### 4. Ejecución Dinámica
El sistema permite generar cualquier polígono regular simplemente modificando los parámetros de entrada en la llamada a la función:
```python
# Ejemplo para crear un hexágono de radio 5
crear_poligono_2d(nombre="Poligono2D", lados=6, radio=5)
```
<img width="750" height="500" alt="Captura de pantalla 2026-02-22 103043" src="https://github.com/user-attachments/assets/1e61399e-ffb9-4a13-9c67-ad4dcdef0118" />  

## Generación Procedimental de la "Flor de la Vida" en Blender

Este proyecto utiliza la API de Blender (`bpy`) y lógica trigonométrica para automatizar la creación de un patrón geométrico complejo conocido como la Flor de la Vida.

### 1. Configuración de la Escena y Parámetros
El script comienza con una limpieza automatizada de la escena para eliminar objetos previos y asegurar un entorno de trabajo vacío. Se definen variables clave para controlar la geometría:
* **Radio**: Determina el tamaño de cada círculo individual (en este caso, valor de 4).
* **Ángulo Actual**: Funciona como un contador que inicia en 0 para rastrear la rotación del patrón.

### 2. Creación del Centro Geométrico
Se establece el origen del patrón mediante la creación de un **Círculo Central** primitivo posicionado en las coordenadas `(0, 0, 0)`. Este sirve como el eje sobre el cual rotarán los pétalos externos.

### 3. Implementación del Bucle `while` (Patrón Repetitivo)
La complejidad del diseño se resuelve mediante un ciclo iterativo que se ejecuta mientras el ángulo sea menor a 360 grados. Dentro de este bucle se aplican los siguientes pasos:

* **Cálculo de Coordenadas Polares**: Se utilizan las funciones `math.cos` y `math.sin` para transformar el ángulo actual en posiciones exactas `(x, y)` en el espacio.
* **Generación de Círculos Periféricos**: En cada iteración, el script coloca un nuevo círculo en la posición calculada, creando la superposición característica del patrón.
* **Incremento Angular**: El ángulo aumenta de forma constante (en saltos de 18 grados) en cada vuelta del ciclo para distribuir los círculos uniformemente alrededor del centro.

### 4. Resultado Visual
El resultado es una malla compuesta por círculos perfectamente alineados que se intersectan entre sí, formando una red geométrica simétrica y visualmente compleja lograda con apenas unas pocas líneas de código.  
<img width="750" height="500" alt="Captura de pantalla 2026-02-22 100454" src="https://github.com/user-attachments/assets/b80efa02-bba1-4483-89d3-26d2210b54e7" />


Gestionan el equilibrio entre calidad y peso de almacenamiento:
* **Con Pérdida (Lossy):** Ejemplo: `JPEG`. Descarta frecuencias altas imperceptibles para ahorrar espacio.
* **Sin Pérdida (Lossless):** Ejemplo: `PNG` (soporta transparencia mediante canal alfa) y `GIF` (limitado a 256 colores).
* **BMP:** Formato crudo ("raw") de Windows, sin compresión; rápido de leer pero ineficiente en peso.

---

## 1.6. Procesamiento de mapas de bits
Consiste en aplicar algoritmos a la matriz de datos de la imagen para mejorarla o extraer información.

### Ecuación Fundamental:
$$g(x,y) = T[f(x,y)]$$
> Donde $f$ es la entrada, $T$ la transformación y $g$ la salida.

### Operaciones principales:
* **Operaciones Puntuales:** Brillo, inversión (negativo) y umbralización (*thresholding*).
* **Operaciones Espaciales (Convolución):** El valor de un píxel depende de él mismo y sus vecinos mediante el uso de un **Kernel**.
    * **Suavizado (Blur):** Kernel de promedio que elimina ruido.
    * **Detección de Bordes:** Resalta cambios bruscos de intensidad.
* **Histograma:** Representación gráfica de la distribución de tonos, vital para mejorar el contraste mediante ecualización.

  ## Fuentes bibliograficas:
  * Foley, J. D., Van Dam, A., Feiner, S. K., & Hughes, J. F. (1996). Computer Graphics: Principles and Practice. Addison-Wesley Professional.
  * González, R. C., & Woods, R. E. (2018). Digital Image Processing. Pearson.
  * Shirley, P., & Marschner, S. (2009). Fundamentals of Computer Graphics. AK Peters/CRC Press.
  * Secretaría de Educación Pública (SEP). Plan de Estudios Ingeniería en Sistemas Computacionales: Graficación (SCC-1010).
