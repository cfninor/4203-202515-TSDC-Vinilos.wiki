## Menú

- [Informe de Pruebas (Sprint 2)](#informe-de-pruebas-sprint-2)
- [1. Resumen de Resultados](#1-resumen-de-resultados)
- [2. Implementación de Pruebas con Espresso](#2-implementación-de-pruebas-con-espresso)
  - [2.1. Pruebas de Integración (Cliente-API)](#21-pruebas-de-integración-cliente-api)
  - [2.2. Pruebas de Usabilidad y Flujo de Interfaz (Funcionales E2E)](#22-pruebas-de-usabilidad-y-flujo-de-interfaz-funcionales-e2e)
  - [2.3. Pruebas de Regresión Automatizadas](#23-pruebas-de-regresión-automatizadas)
- [3. Cobertura Detallada de Pruebas](#3-cobertura-detallada-de-pruebas)
- [4. Evidencias](#4-evidencias)
- [Optimización del Uso de Memoria en la Aplicación](#optimización-del-uso-de-memoria-en-la-aplicación)
- [Gráficos de Live Telemetry](#gráficos-de-live-telemetry)

---


# Informe de Pruebas (Sprint 2)

## 1. Resumen de Resultados

Se ha completado con éxito la implementación y ejecución de un conjunto de pruebas automatizadas con Espresso para las funcionalidades desarrolladas en el Sprint 2, cubriendo las Historias de Usuario HU03 (Listado de artistas), HU04 (Detalle de artista) y HU05 (Listado de coleccionistas).

Los resultados confirman que los flujos de usuario, la integración con los servicios del backend y la usabilidad de las nuevas interfaces operan de acuerdo con los objetivos de calidad establecidos. La ejecución de la suite de pruebas finalizó con éxito, validando la estabilidad y correcta implementación de las funcionalidades entregadas.

## 2. Implementación de Pruebas con Espresso

Para la ejecución de la estrategia, se utilizó el framework Espresso de Android. A continuación, se detalla cómo se implementó cada tipo de prueba definido en el plan.

### 2.1. Pruebas de Integración (Cliente-API)

**Definición y Objetivo:** Estas pruebas validan la correcta comunicación entre la aplicación móvil (cliente) y los servicios del backend (API). El objetivo es asegurar que las peticiones HTTP se envían correctamente, que la aplicación puede procesar las respuestas del backend, y que los datos recibidos se renderizan adecuadamente en la interfaz de usuario.

Implementación con Espresso:

1. Ejecución contra la API Real: Todas las pruebas se ejecutaron apuntando a los endpoints reales del backend, sin mocks ni datos falsos.
2. Espera Asíncrona: Dado que las llamadas de red son asíncronas, se implementó una espera (`waitForNetwork()`) para dar tiempo a que la API respondiera antes de que Espresso realizara las validaciones.
3. Validación de Datos en UI: Tras recibir la respuesta de la API, se verificó que la UI reaccionara correctamente. Por ejemplo, en la prueba `test_isArtistListVisible_and_hasItems`, se usó el matcher `hasMinimumChildCount(1)` para confirmar que el `RecyclerView` no solo estaba visible, sino que había sido poblado con al menos un elemento proveniente del backend.

### 2.2. Pruebas de Usabilidad y Flujo de Interfaz (Funcionales E2E)

**Definición y Objetivo:** Estas pruebas simulan un flujo de usuario completo de principio a fin (End-to-End), validando que la navegación y las interacciones del usuario a través de diferentes pantallas sean fluidas, intuitivas y funcionales.

Implementación con Espresso:

1. Simulación de Navegación: Se utilizó `onView()` junto con `perform(click())` para simular las acciones del usuario, como hacer clic en los íconos de la barra de navegación inferior (`BottomNavigationView`) o sobre un ítem de un `RecyclerView`.
2. Secuencia de Acciones: Las pruebas encadenan múltiples acciones para replicar un journey real. Por ejemplo, en `test_navigateToArtistDetail_onItemClick`, la prueba primero navega a la sección de artistas y luego hace clic en un artista para llegar a la pantalla de detalle.
3. Verificación de Pantalla: Después de cada acción de navegación, se utilizó `check(matches(isDisplayed()))` sobre un elemento único de la nueva pantalla (como un título o una imagen) para confirmar que la navegación fue exitosa.
4. Interacciones de UI: Se probaron interacciones clave como la búsqueda (`replaceText()`), el scroll en listas (`scrollToPosition()`) y la navegación hacia atrás (`pressBack()`), como se ve en las pruebas `test_artistSearchFunctionality`, `test_artistList_canScroll` y `test_navigation_fromArtistDetail_backToList`.

### 2.3. Pruebas de Regresión Automatizadas

**Definición y Objetivo:** El objetivo de las pruebas de regresión es garantizar que las nuevas funcionalidades o los cambios de código no hayan roto accidentalmente funcionalidades que ya existían y funcionaban correctamente.

Implementación con Espresso:

1. Reutilización de la Suite de Pruebas: No se crearon pruebas específicas de "regresión". En cambio, la totalidad de la suite de pruebas automatizadas (incluyendo las de integración y las funcionales E2E) actúa como nuestra red de seguridad para detectar regresiones.
2. Ejecución Completa: La estrategia consiste en ejecutar la suite completa de pruebas antes de integrar nuevos cambios a la rama principal (`develop`).
3. Detección de Errores: Si una prueba que antes pasaba, como `test_navigateToArtistDetail_onItemClick`, falla después de un cambio de código, se ha detectado una regresión. Esto permite al equipo de desarrollo identificar y corregir el error de forma temprana, antes de que llegue a producción, cumpliendo con el objetivo #5 del plan de pruebas.

## 3. Cobertura Detallada de Pruebas

### Prueba: `test_isArtistListVisible_and_hasItems()`

Objetivo: Probar la HU03. Verifica que, tras navegar a la sección de artistas, la lista se carga desde la API y contiene al menos un elemento.

Alineación con Objetivos (TNT):

- #1 (Integración Cliente-API): Valida que la respuesta del endpoint de artistas se procesa y renderiza correctamente.
- #4 (Validación Funcional): Cumple directamente con la prueba de la HU03.

### Prueba: `test_navigateToArtistDetail_onItemClick()`

Objetivo: Probar la HU04. Verifica que al hacer clic en un artista, se navega a su pantalla de detalle y se muestra la información correspondiente.

Alineación con Objetivos (TNT):

- #2 (Usabilidad y Flujo de Interfaz): Valida el flujo completo de navegación de lista a detalle.
- #4 (Validación Funcional): Cumple directamente con la prueba de la HU04.

### Prueba: `test_isCollectorListVisible_and_hasItems()`

Objetivo: Probar la HU05. Verifica que la lista de coleccionistas se carga y muestra correctamente desde la API.

Alineación con Objetivos (TNT):

- #1 (Integración Cliente-API): Asegura la correcta integración con el endpoint de coleccionistas.
- #4 (Validación Funcional): Cumple directamente con la prueba de la HU05.

### Prueba: `test_artistSearchFunctionality()`

Objetivo: Validar que la barra de búsqueda en la pantalla de artistas filtra la lista en tiempo real.

Alineación con Objetivos (TNT):

- #2 (Usabilidad y Flujo de Interfaz): Valida una interacción de usuario fundamental.
- #5 (Regresión Automatizada): Garantiza que la funcionalidad de búsqueda no se rompa con futuros cambios.

### Prueba: `test_artistList_canScroll()`

Objetivo: Validar que el usuario puede hacer scroll en la lista de artistas, asegurando la usabilidad con un gran volumen de datos.

Alineación con Objetivos (TNT):

- #2 (Usabilidad y Flujo de Interfaz): Verifica una interacción básica y esencial.
- #5 (Regresión Automatizada): Previene errores de visualización o bloqueo en el `RecyclerView`.

### Prueba: `test_navigation_fromArtistDetail_backToList()`

Objetivo: Validar que la navegación hacia atrás desde el detalle de un artista funciona, regresando al usuario a la lista principal de artistas.

Alineación con Objetivos (TNT):

- #2 (Usabilidad y Flujo de Interfaz): Confirma que la pila de navegación de la app se gestiona correctamente.
- #5 (Regresión Automatizada): Detecta errores en la gestión del "back stack".

### Prueba: `test_artistDetail_albumList_canScroll()`

Objetivo: Probar que la lista de álbumes dentro de la pantalla de detalle de un artista también es funcional y permite hacer scroll.

Alineación con Objetivos (TNT):

- #1 (Integración Cliente-API): Confirma que la sub-lista de álbumes del artista se carga correctamente.
- #2 (Usabilidad y Flujo de Interfaz): Prueba la usabilidad de componentes anidados.

### Prueba: `test_collectorList_canScroll()`

Objetivo: Validar que la lista principal de coleccionistas permite hacer scroll.

Alineación con Objetivos (TNT):

- #2 (Usabilidad y Flujo de Interfaz): Asegura la usabilidad de la pantalla de coleccionistas.
- #5 (Regresión Automatizada): Garantiza que la lista sigue siendo funcional.

## 4. Evidencias

Se adjunta la evidencia de la ejecución exitosa del conjunto completo de pruebas automatizadas. El video muestra cómo Espresso controla la aplicación en un emulador para realizar las validaciones descritas, demostrando el correcto funcionamiento de las funcionalidades del Sprint 2.

[Evidencia de Ejecución de Pruebas](https://uniandes-my.sharepoint.com/:v:/g/personal/d_beltran_uniandes_edu_co/IQBZR6xnIIFTSZo5ZuN2C7XaAcUSn7O88xMmzQ2c80dhR6E?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=a6EGg3)

---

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

---


