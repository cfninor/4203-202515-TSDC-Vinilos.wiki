# Implementación de Hilos y Co-rutinas
## 1. Objetivo de la implementación

El uso de co-rutinas en la aplicación Vinilos tiene como propósito gestionar de manera eficiente las operaciones de larga duración, especialmente las llamadas de red necesarias para obtener información desde la API. Estas tareas, si se ejecutan en el hilo principal (UI Thread), pueden bloquear la interfaz y generar errores del tipo Application Not Responding (ANR).

La implementación sigue las buenas prácticas recomendadas por Google para el desarrollo moderno en Android, priorizando una ejecución asíncrona segura, legible y optimizada.

## 2. Componentes y tecnologías utilizadas

La solución se fundamenta en la integración de los siguientes elementos:

• Kotlin Coroutines

Framework de concurrencia que permite escribir código asíncrono de manera secuencial y fácil de mantener.

• ViewModel (androidx.lifecycle.ViewModel)

Componente encargado de manejar la lógica y los datos de la interfaz, manteniéndose activo incluso ante cambios de configuración.

• viewModelScope

Ámbito integrado en la clase ViewModel desde el cual se lanzan co-rutinas seguras. Las co-rutinas creadas aquí se cancelan automáticamente cuando el ViewModel se destruye, evitando fugas de memoria.

• Dispatchers

Definen en qué hilo se ejecuta cada co-rutina:

Dispatchers.IO: óptimo para operaciones de red o lectura/escritura en disco.

Dispatchers.Default: diseñado para tareas intensivas de CPU, como filtrado o cálculos.

Dispatchers.Main: ejecuta operaciones en el hilo principal de la UI.

## 3. Análisis detallado de la implementación en AlbumViewModel.kt
3.1 Función fetchAlbums()

`
fun fetchAlbums() {
    viewModelScope.launch {              // Paso 1

        try {
            val albumList = albumRepository.getAlbums()  // Paso 2

            allAlbums = albumList

            _albums.postValue(albumList)                 // Paso 3

        } catch (e: Exception) {

            // Manejo de errores
        }
    }
}`




Paso 1 — viewModelScope.launch:
Se inicia una co-rutina asociada al ciclo de vida del ViewModel. Aunque inicia en Dispatchers.Main, las bibliotecas modernas como Retrofit cambian automáticamente a Dispatchers.IO para ejecutar la solicitud de red.

Paso 2 — albumRepository.getAlbums():
La llamada a la API se ejecuta en un hilo de fondo, permitiendo que la UI continúe respondiendo sin bloqueos.

Paso 3 — _albums.postValue(albumList):
Una vez obtenidos los datos, se actualiza el LiveData desde un hilo secundario mediante postValue(). La vista observa este LiveData y actualiza la UI en el hilo principal.

3.2 Función searchAlbums(query: String)

`
fun searchAlbums(query: String) {

    viewModelScope.launch(Dispatchers.Default) {     // Paso 1

        val filteredList = if (query.isEmpty()) {
            allAlbums
        } else {

            allAlbums.filter {                       // Paso 2
                it.name.contains(query, ignoreCase = true)
            }
        }
        withContext(Dispatchers.Main) {              // Paso 3

            _albums.value = filteredList             // Paso 4

        }
    }
}`


Paso 1 — Dispatchers.Default:
Se indica explícitamente que la operación debe ejecutarse en un hilo optimizado para tareas intensivas de CPU.

Paso 2 — Filtrado:
La lista de álbumes se procesa sin afectar el rendimiento del hilo principal.

Paso 3 — withContext(Dispatchers.Main):
Finalizado el cálculo, se regresa al hilo principal de manera segura.

Paso 4 — _albums.value = filteredList:
Al estar en el hilo de la UI, es válido actualizar el LiveData usando .value, lo que actualiza inmediatamente la interfaz.

## 4. Conclusión

La aplicación integra de manera correcta y eficiente las co-rutinas de Kotlin junto con ViewModel y LiveData para manejar tareas de red y operaciones intensivas sin bloquear la interfaz.
El uso de viewModelScope garantiza la cancelación automática de co-rutinas cuando el ViewModel se destruye, previniendo fugas de memoria. Al delegar cada operación al dispatcher adecuado, la aplicación mantiene una experiencia fluida, estable y libre de errores ANR.


# Informe de Optimización del Uso de Memoria en la Aplicación

Con el objetivo de mejorar el rendimiento general de la aplicación y cumplir con las buenas prácticas planteadas en la clase de Desarrollo Móvil, se realizaron una serie de ajustes orientados específicamente a optimizar el uso de memoria. Estas mejoras se organizaron en tres ejes principales: micro-optimización de layouts, adaptación del comportamiento de la app frente a escenarios de baja memoria y uso de herramientas de análisis estático y dinámico.

## 1. Micro-optimización de la jerarquía de vistas
Problema identificado

Durante la revisión se detectó que algunos de los layouts utilizados en los componentes artist_item.xml y collector_item.xml estaban construidos con LinearLayout. Aunque no se trataba de layouts anidados, la clase destacó que este tipo de estructuras generan jerarquías más profundas y requieren más procesos de medición y dibujo por parte de Android, lo cual aumenta ligeramente el consumo de memoria.

Acción realizada

Para reducir la complejidad de la jerarquía de vistas, ambos archivos fueron refactorizados para utilizar ConstraintLayout. Este tipo de layout permite crear interfaces con estructuras más planas y eficientes.

El resultado es un renderizado más rápido de los elementos de las listas y un consumo marginalmente menor de memoria. Este tipo de micro-optimización, aunque pequeña, aporta al desempeño general de la aplicación, siguiendo las recomendaciones del profesor.

## 2. Adaptación al uso de memoria del sistema (onTrimMemory)
Problema identificado

La aplicación no reaccionaba ante los avisos del sistema operativo cuando este empezaba a quedarse sin memoria. Esto podía provocar que la app fuera finalizada por el sistema para liberar recursos.

Acción realizada

Se implementó la interfaz ComponentCallbacks2 en MainActivity, habilitando la función onTrimMemory().
Con esta modificación, la aplicación ahora es capaz de:

Detectar eventos de memoria crítica (TRIM_MEMORY_RUNNING_CRITICAL).

Responder de manera preventiva liberando memoria caché, especialmente la utilizada por la librería de imágenes Coil.

Esta práctica contribuye a evitar cierres inesperados y mejora la estabilidad de la aplicación en dispositivos con recursos limitados.

## 3. Uso de herramientas de análisis y perfilamiento
3.1 Android Lint (análisis estático)

Se incluyó el uso de Lint, siguiendo las recomendaciones de la clase, para identificar:

Recursos no utilizados que aumentaban el tamaño del APK.

Cadenas duplicadas.

Problemas visuales o de estructura en layouts.

Reglas de buenas prácticas no cumplidas.

La ejecución del análisis por medio de Analyze > Inspect Code permite obtener una lista organizada por categorías y niveles de severidad, facilitando la corrección de problemas que no son visibles a simple inspección.

3.2 Android Profiler (análisis dinámico)

También se empleó Android Profiler para observar el comportamiento real de la aplicación en tiempo de ejecución. Este análisis cubrió:

Consumo de memoria.

Uso de CPU.

Actividad de red.

Consumo energético.

Gracias a esta herramienta es posible identificar picos anómalos, fugas de memoria o comportamientos inesperados relacionados con imágenes, navegación o ciclos de vida.

# Gráficos de Live Telemetry

Se hizo seguimiento al uso de memoria de la aplicación antes y después de optimizar el uso de la memoria. Para ambos casos se siguió un mismo recorrido por la aplicación, donde se inicia navegando por la interfaz y clickeando sobre objetos que generan redirección a pantallas o detalles y por último se hace uso de las barras de búsqueda de las pantallas que tienen dicha feature.

pre optimización

<img width="1834" height="447" alt="image" src="https://github.com/user-attachments/assets/f5207ebd-7d9d-482f-8618-b717e55ac477" />

post optimización

<img width="1843" height="405" alt="image" src="https://github.com/user-attachments/assets/62e0a264-d4c4-4461-95ff-7e99538eff7d" />

Una vez optimizada la aplicación notamos que el perfil de memoria de la aplicación es saludable. El consumo de recursos es predecible y coherente con las acciones del usuario, como navegar entre pantallas y realizar búsquedas. La presencia constante de eventos de recolección de basura (Garbage Collection) indica que no hay fugas de memoria evidentes, y el uso de CPU en picos cortos demuestra que las operaciones son eficientes. Las optimizaciones y la arquitectura MVVM implementadas están funcionando correctamente.


# Perfilamiento de Historias de Usuario y Consumo de Recursos en la Aplicación “Vinilos”
## 1. Objetivo

Este informe presenta los resultados del proceso de perfilamiento de rendimiento realizado sobre la aplicación Vinilos.
El objetivo principal fue evaluar el consumo de recursos —CPU, memoria y manejo de hilos— en tres dispositivos móviles reales, al ejecutar las historias de usuario relacionadas con la consulta de álbumes, artistas y coleccionistas. El análisis permite identificar comportamientos anómalos, potenciales cuellos de botella y validar la eficiencia de la arquitectura implementada.

## 2. Metodología
Herramienta utilizada

Android Studio Profiler
Utilizado para capturar métricas en tiempo real sobre uso de CPU, asignación de memoria, número de hilos activos y comportamiento gráfico durante la ejecución de la app.

Historias de usuario perfiladas

Correspondientes al módulo de consulta:

HU01 — Consultar catálogo de álbumes

HU02 — Consultar información detallada de un álbum

HU03 — Consultar listado de artistas

HU04 — Consultar información detallada de un artista

HU05 — Consultar listado de coleccionistas

Estas historias implican carga de datos vía API, renderizado de RecyclerViews, navegación entre fragments y filtrado.

Métricas Analizadas

CPU (LIVE_CPU): actividad del procesador durante carga, scroll y navegación.

Memoria: uso de memoria Java, nativa, gráfica y stack.

Threads: número de hilos activos creados por la aplicación.

## 3. Especificaciones de los dispositivos de prueba


Dispositivo | Modelo | Android | RAM | Procesador / GPU
-- | -- | -- | -- | --
1. Gama baja | Tecno Spark 10 | 13 | 8 GB | Helio G88
2. Gama media | Xiaomi Redmi Note 11 Pro | 12 | 6 GB | Helio G96
3. Gama media | Samsung A15 (Dimensity) | 13 | 8 GB | Dimensity 6100

## 4. Resultados y Análisis

Tekno spark 10 

<img width="1392" height="476" alt="image" src="https://github.com/user-attachments/assets/8b9b3f98-9739-4fe9-bf16-0216c6ab73eb" />


Xiaomi redmi note 11 pro

<img width="1393" height="444" alt="image" src="https://github.com/user-attachments/assets/914bca17-0054-4b76-9ed1-2ab9d252c323" />


Samsung A15

<img width="1411" height="486" alt="image" src="https://github.com/user-attachments/assets/34eb3a28-9f13-4574-ad58-b1fb614a727c" />

El perfilamiento realizado sobre las historias de usuario evidenció que la mayor carga de recursos se produce específicamente durante el uso de la funcionalidad de búsqueda en las pantallas de álbumes y artistas. En estos escenarios, se observaron picos breves en CPU correspondientes al filtrado de listas, especialmente en el dispositivo de menor gama. Sin embargo, estos picos fueron esperados y no afectaron la fluidez de la interfaz gracias a que el filtrado se ejecuta en un dispatcher optimizado para operaciones de CPU.

En contraste, el resto de las funcionalidades mostró un comportamiento estable y eficiente en los tres dispositivos evaluados. La navegación entre secciones, la carga inicial de datos y la visualización de detalles de álbumes, artistas y coleccionistas mantuvieron un uso constante y moderado tanto de CPU como de memoria, sin indicios de bloqueos, ralentizaciones o fugas de memoria.

En general, el comportamiento observado confirma que la arquitectura de la aplicación maneja correctamente la concurrencia y la gestión de recursos, concentrando los picos únicamente en las operaciones de filtrado lo cual es natural y esperado y manteniendo un rendimiento sólido en todas las demás interacciones del usuario.




