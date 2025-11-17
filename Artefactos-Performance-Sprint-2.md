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
}


Paso 1 — viewModelScope.launch:
Se inicia una co-rutina asociada al ciclo de vida del ViewModel. Aunque inicia en Dispatchers.Main, las bibliotecas modernas como Retrofit cambian automáticamente a Dispatchers.IO para ejecutar la solicitud de red.

Paso 2 — albumRepository.getAlbums():
La llamada a la API se ejecuta en un hilo de fondo, permitiendo que la UI continúe respondiendo sin bloqueos.

Paso 3 — _albums.postValue(albumList):
Una vez obtenidos los datos, se actualiza el LiveData desde un hilo secundario mediante postValue(). La vista observa este LiveData y actualiza la UI en el hilo principal.

3.2 Función searchAlbums(query: String)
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
}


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

## Conclusión

Las optimizaciones realizadas fortalecen el rendimiento de la aplicación y mejoran su comportamiento frente a escenarios de presión de memoria. La combinación de ajustes en la jerarquía de vistas, la implementación correcta de onTrimMemory() y el uso de herramientas como Lint y Profiler permiten que la aplicación sea más eficiente, estable y alineada con las buenas prácticas de desarrollo móvil enseñadas en clase.




prueba de rendimiento con un Tekno spark 10 - android 13 - 8gb de ram - gpu helio g88

<img width="1392" height="476" alt="image" src="https://github.com/user-attachments/assets/8b9b3f98-9739-4fe9-bf16-0216c6ab73eb" />


Xiaomi redmi note 11 pro - Android 12 - 6GB Ram CPU Helio G96

<img width="1393" height="444" alt="image" src="https://github.com/user-attachments/assets/914bca17-0054-4b76-9ed1-2ab9d252c323" />


Samsung A RAM 8Gm procesador Dimensity6100

<img width="1411" height="486" alt="image" src="https://github.com/user-attachments/assets/34eb3a28-9f13-4574-ad58-b1fb614a727c" />

