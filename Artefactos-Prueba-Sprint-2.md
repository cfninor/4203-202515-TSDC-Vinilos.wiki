# Optimización del Uso de Memoria en la Aplicación

Con el objetivo de mejorar el rendimiento general de la aplicación y cumplir con las buenas prácticas planteadas en la clase de Desarrollo Móvil, se realizaron una serie de ajustes orientados específicamente a optimizar el uso de memoria. Estas mejoras se organizaron en tres ejes principales: micro-optimización de layouts, adaptación del comportamiento de la app frente a escenarios de baja memoria y uso de herramientas de análisis estático y dinámico.

## 1. Micro-optimización de la jerarquía de vistas
### Problema identificado

Durante la revisión se detectó que algunos de los layouts utilizados en los componentes artist_item.xml y collector_item.xml estaban construidos con LinearLayout. Aunque no se trataba de layouts anidados, la clase destacó que este tipo de estructuras generan jerarquías más profundas y requieren más procesos de medición y dibujo por parte de Android, lo cual aumenta ligeramente el consumo de memoria.

### Acción realizada

Para reducir la complejidad de la jerarquía de vistas, ambos archivos fueron refactorizados para utilizar ConstraintLayout. Este tipo de layout permite crear interfaces con estructuras más planas y eficientes.

El resultado es un renderizado más rápido de los elementos de las listas y un consumo marginalmente menor de memoria. Este tipo de micro-optimización, aunque pequeña, aporta al desempeño general de la aplicación, siguiendo las recomendaciones del profesor.

## 2. Adaptación al uso de memoria del sistema (onTrimMemory)
### Problema identificado

La aplicación no reaccionaba ante los avisos del sistema operativo cuando este empezaba a quedarse sin memoria. Esto podía provocar que la app fuera finalizada por el sistema para liberar recursos.

### Acción realizada

Se implementó la interfaz ComponentCallbacks2 en MainActivity, habilitando la función onTrimMemory().
Con esta modificación, la aplicación ahora es capaz de:

Detectar eventos de memoria crítica (TRIM_MEMORY_RUNNING_CRITICAL).

Responder de manera preventiva liberando memoria caché, especialmente la utilizada por la librería de imágenes Coil.

Esta práctica contribuye a evitar cierres inesperados y mejora la estabilidad de la aplicación en dispositivos con recursos limitados.

## 3. Uso de herramientas de análisis y perfilamiento
### 3.1 Android Lint (análisis estático)

Se incluyó el uso de Lint, siguiendo las recomendaciones de la clase, para identificar:

Recursos no utilizados que aumentaban el tamaño del APK.

Cadenas duplicadas.

Problemas visuales o de estructura en layouts.

Reglas de buenas prácticas no cumplidas.

La ejecución del análisis por medio de Analyze > Inspect Code permite obtener una lista organizada por categorías y niveles de severidad, facilitando la corrección de problemas que no son visibles a simple inspección.

### 3.2 Android Profiler (análisis dinámico)

También se empleó Android Profiler para observar el comportamiento real de la aplicación en tiempo de ejecución. Este análisis cubrió:

Consumo de memoria.

Uso de CPU.

Actividad de red.

Consumo energético.

Gracias a esta herramienta es posible identificar picos anómalos, fugas de memoria o comportamientos inesperados relacionados con imágenes, navegación o ciclos de vida.

---
Las optimizaciones realizadas fortalecen el rendimiento de la aplicación y mejoran su comportamiento frente a escenarios de presión de memoria. La combinación de ajustes en la jerarquía de vistas, la implementación correcta de onTrimMemory() y el uso de herramientas como Lint y Profiler permiten que la aplicación sea más eficiente, estable y alineada con las buenas prácticas de desarrollo móvil enseñadas en clase.

# Gráficos de Live Telemetry

Se hizo seguimiento al uso de memoria de la aplicación antes y después de optimizar el uso de la memoria. Para ambos casos se siguió un mismo recorrido por la aplicación, donde se inicia navegando por la interfaz y clickeando sobre objetos que generan redirección a pantallas o detalles y por último se hace uso de las barras de búsqueda de las pantallas que tienen dicha feature.

pre optimización

<img width="1834" height="447" alt="image" src="https://github.com/user-attachments/assets/f5207ebd-7d9d-482f-8618-b717e55ac477" />

post optimización

<img width="1843" height="405" alt="image" src="https://github.com/user-attachments/assets/62e0a264-d4c4-4461-95ff-7e99538eff7d" />

Una vez optimizada la aplicación notamos que el perfil de memoria de la aplicación es saludable. El consumo de recursos es predecible y coherente con las acciones del usuario, como navegar entre pantallas y realizar búsquedas. La presencia constante de eventos de recolección de basura (Garbage Collection) indica que no hay fugas de memoria evidentes, y el uso de CPU en picos cortos demuestra que las operaciones son eficientes. Las optimizaciones y la arquitectura MVVM implementadas están funcionando correctamente.