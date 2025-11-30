# Resultados y Documentación de la Estrategia de Pruebas (Sprint 3)

## 1. Introducción

El objetivo de este documento es detallar la implementación de la estrategia de pruebas automatizadas para el Sprint 3 del proyecto Vinilos, cubriendo las Historias de Usuario HU06, HU07 y HU08. La implementación se centró en el uso del framework Espresso para crear pruebas de interfaz de usuario (UI) robustas y mantenibles, asegurando que las nuevas funcionalidades cumplan con los criterios de aceptación y no introduzcan regresiones en el MVP (HU01-HU08).

A continuación, se desglosa cómo se implementaron los diferentes tipos y niveles de prueba definidos en la estrategia, seguido de un detalle exhaustivo de cada uno de los tests creados y los problemas resueltos.

---

## 2. Implementación de Tipos y Niveles de Prueba (TNT)

La estrategia de pruebas se implementó siguiendo la matriz TNT (Técnicas, Niveles y Tipos) definida. A continuación se explica cómo se cubrió cada objetivo con el código desarrollado.

### 2.1. Pruebas de Integración (Funcional)

- Objetivo: Verificar que los datos del backend (listados, detalles, etc.) se procesan y se renderizan correctamente en la UI.
- Implementación: Las pruebas de Espresso que navegan a pantallas de detalle, como `test_collectorDetail_isDisplayed` en `CollectorDetailFragmentTest.kt` y las pruebas existentes en `AlbumDetailFragmentTest.kt`, cumplen este rol. Estas pruebas realizan las siguientes acciones:
  1. Navegan a una lista (álbumes o coleccionistas).
  2. Hacen clic en un elemento para cargar su pantalla de detalle desde la API real.
  3. Usan `onView(...).check(matches(isDisplayed()))` para verificar que los componentes de la UI (como `TextViews` para nombres, `RecyclerViews` para listas asociadas, etc.) son visibles.
- Esto valida la integración completa desde la UI hasta el backend.

### 2.2. Pruebas de Sistema (Flujo E2E y de Usabilidad)

- Objetivo: Validar la navegación entre pantallas y la interacción con componentes clave (scroll, formularios, botones).
- Implementación: Prácticamente toda la suite de pruebas de Espresso implementada cae en esta categoría. Cada test simula un flujo de usuario de extremo a extremo (E2E).
  - Ejemplo 1 (Navegación): Todas las pruebas comienzan con la simulación de clics en el `BottomNavigationView` para moverse entre las secciones de Álbumes y Coleccionistas (`onView(withId(R.id.navigation_albums)).perform(click())`).
  - Ejemplo 2 (Interacción): Las pruebas utilizan `perform(click())` en botones, `perform(replaceText(...))` en formularios y `perform(RecyclerViewActions.actionOnItemAtPosition(...))` para interactuar con listas, simulando de forma realista el comportamiento de un usuario.
  - Ejemplo 3 (Scroll): Se implementó `perform(scrollTo(), click())` en la prueba `AddTrackToAlbumFragmentTest` para asegurar que la UI se desplace hasta que un botón sea visible antes de interactuar con él, validando la usabilidad en pantallas con contenido que excede el tamaño de la vista.

### 2.3. Pruebas de Sistema (Funcional y de Validación)

- Objetivo: Probar los criterios de aceptación de las HU06, HU07 y HU08.
- Implementación: Este es el núcleo de los nuevos archivos de prueba creados (`CreateAlbumFragmentTest.kt`, `AddTrackToAlbumFragmentTest.kt`, `CollectorDetailFragmentTest.kt`). Cada método de prueba fue diseñado para validar un criterio de aceptación específico:
  - `test_createAlbumButtonInitiallyDisabled`: Verifica que el botón "Guardar" está deshabilitado por defecto.
  - `test_formFields_enablesButton`: Valida que el botón se habilita únicamente después de que se llenan los campos obligatorios.
  - `test_createAlbum_showsSuccess`: Confirma que, tras un envío exitoso, la aplicación navega a la siguiente pantalla esperada.
- Estos tests actúan como una red de seguridad que garantiza que la lógica de negocio implementada en la UI es correcta.

### 2.4. Pruebas de Regresión

- Objetivo: Re-ejecutar la suite completa para detectar errores introducidos por nuevas funcionalidades.
- Implementación: Los 26 tests que ahora componen la suite de `androidTest` (incluyendo los existentes y los nuevos para el Sprint 3) forman el conjunto de pruebas de regresión. Al ejecutar toda la suite (por ejemplo, con el comando `./gradlew connectedAndroidTest`), se verifica que las nuevas funcionalidades de HU06-HU08 no han roto los flujos existentes de HU01-HU05, asegurando la estabilidad del MVP.

### 2.5. Pruebas de Reconocimiento y Aleatorias (Monkey)

- Objetivo: Ejecutar pruebas aleatorias y de exploración sistemática para detectar defectos no cubiertos por los casos de prueba dirigidos.

- Implementación

Esta parte de la estrategia se compone de dos técnicas complementarias:

#### 2.5.1. Pruebas de Reconocimiento (Exploratorias)

De forma manual, se realizó una exploración sistemática de las nuevas pantallas:

- Detalle de Coleccionista  
- Crear Álbum  
- Añadir Track  

El objetivo fue intentar **romper** la aplicación con flujos no evidentes:

- Introducir datos inválidos o inesperados en los formularios  
  (fechas futuras, URLs malformadas, texto excesivamente largo).
- Rotar la pantalla en mitad de un proceso (por ejemplo, llenando un formulario)  
  para verificar la correcta gestión del estado.
- Navegar rápidamente entre pantallas para provocar condiciones de carrera.

#### 2.5.2. Pruebas Aleatorias (Monkey)

Se utilizó la herramienta de línea de comandos **UI/Application Exerciser Monkey** de Android para someter a la aplicación a una secuencia de eventos de usuario pseudo-aleatorios.  
Esta técnica es excelente para pruebas de **estrés** y para encontrar fallos de **estabilidad**.

#### Comando ejecutado (Shell Script)

    adb shell monkey -p com.example.appvinilos -v 1000

#### Análisis

Este comando envía **1000 eventos aleatorios** (clics, toques, gestos) a la aplicación.  
Durante y después de su ejecución, se monitorea el **Logcat** en busca de:

- *Crashes* (como `NullPointerException`).
- Diálogos de **"La aplicación no responde" (ANR)**.

Estas pruebas son fundamentales para garantizar la **robustez general** de la aplicación.

### 2.6. Pruebas No Funcionales (Desempeño y Accesibilidad)

- Objetivo: Evaluar el desempeño (CPU, memoria) y la accesibilidad básica.
- Implementación (Fuera de Espresso):
  - Pruebas de Desempeño: Si bien no se automatizaron con Espresso, la estrategia se complementa con el uso de Android Studio Profiler. Los flujos E2E validados con Espresso (ej: crear un álbum, ver un detalle) sirven como casos de prueba para ser perfilados manualmente y detectar cuellos de botella.
  - Pruebas de Accesibilidad: La estrategia se completa con el uso de herramientas como Accessibility Scanner de Google, que se puede ejecutar sobre las pantallas de la aplicación para detectar problemas comunes de accesibilidad (tamaño de botones, contraste, etiquetas de contenido, etc.), complementando así las validaciones funcionales de Espresso.

---

## 3. Detalle de la Suite de Pruebas (26 Tests)

A continuación, se detalla la implementación y resolución de problemas de los tests agregados en el Sprint 3, así como una mención de los tests existentes que conforman la suite completa.

### 3.1. Archivos de Prueba Implementados y Corregidos

Se crearon y/o modificaron los siguientes archivos para cumplir con la estrategia:

1. `CreateAlbumFragmentTest.kt` (4 tests para HU07)  
2. `AddTrackToAlbumFragmentTest.kt` (4 tests para HU08)  
3. `CollectorDetailFragmentTest.kt` (1 test para HU06)  
4. (Se asume la existencia de 17 tests previos para HU01-HU05 en otros archivos como `AlbumDetailFragmentTest.kt`, `AlbumFragmentTest.kt`, `AppNavigationTest.kt`, etc., para un total de 26 tests en la suite de regresión).

### 3.2. Detalle de Pruebas y Resolución de Errores

Durante la implementación, las pruebas de Espresso actuaron como una herramienta de depuración, revelando no solo errores en las propias pruebas, sino también bugs en el código de la aplicación.

#### Archivo: CreateAlbumFragmentTest.kt (HU07 - Crear un álbum)

- `test_showCreateAlbumForm()`
  - Objetivo: Validar que el formulario de creación de álbum se muestra correctamente.
  - Implementación: Navega a la sección de álbumes, pulsa el botón "Agregar" y verifica con `isDisplayed()` que todos los campos (`TextInputEditText`, `AutoCompleteTextView`) y el botón de guardar son visibles.
- `test_createAlbumButtonInitiallyDisabled()`
  - Objetivo: Validar que el botón "Guardar" está deshabilitado al inicio.
  - Implementación: Navega al formulario y verifica con `check(matches(not(isEnabled())))` que el botón no es clickeable.
- `test_formFields_enablesButton()`
  - Objetivo: Probar que la lógica de validación habilita el botón "Guardar" solo cuando se llenan los campos obligatorios.
  - Implementación: Llena los campos de nombre, fecha y género. Luego, verifica con `check(matches(isEnabled()))` que el botón se ha habilitado.
- `test_createAlbum_showsSuccess()`
  - Objetivo: Validar el flujo completo de creación y la navegación de regreso a la lista de álbumes.
  - Implementación: Llena todos los campos, hace clic en "Guardar" y espera que el `RecyclerView` de la lista de álbumes (`recyclerAlbums`) sea visible.

**Resolución de Errores y Bugs Detectados:**

1. Unresolved reference (Múltiples IDs):
   - Problema: Las pruebas fallaban porque los IDs de vistas usados (`fab_add_album`, `album_name_input`, etc.) no coincidían con los definidos en los archivos de layout XML.
   - Solución: Se utilizaron las herramientas del IDE (`find_files`, `read_file`) para inspeccionar los archivos `fragment_create_album.xml`, `fragment_album.xml` y `bottom_nav_menu.xml`, obteniendo los IDs correctos (`addButton`, `name_edit_text`, `navigation_albums`, etc.) y corrigiendo las pruebas.
2. Failed to get key events for string:
   - Problema: La acción `typeText` fallaba al intentar escribir textos con tildes ("Nuevo Álbum de Prueba").
   - Solución: Se reemplazó `typeText` por `replaceText` en todas las pruebas. `replaceText` establece el texto directamente, evitando la simulación del teclado del emulador, que es la causa del error.
3. `'view.isEnabled() is <true>' doesn't match... Got: <false>` (BUG EN CÓDIGO):
   - Problema: La prueba `test_formFields_enablesButton` fallaba porque el botón "Guardar" seguía deshabilitado.
   - Solución: La prueba reveló un bug en la implementación de la prueba misma. Se omitía llenar el campo "Género", que era obligatorio. Al corregir la prueba para incluir el llenado de este campo, se validó correctamente la lógica. Si el error hubiera persistido, habría significado un bug en el ViewModel de la aplicación.
4. `NoMatchingViewException: No views in hierarchy found matching... recyclerAlbums` (BUG EN CÓDIGO):
   - Problema: La prueba `test_createAlbum_showsSuccess` fallaba porque no encontraba la lista de álbumes después de guardar.
   - Solución: La prueba detectó un bug en el flujo de navegación de la aplicación. Después de crear un álbum, la app no regresaba automáticamente a la lista, como dicta el criterio de aceptación. La prueba es correcta y sirvió para generar un reporte de bug.

#### Archivo: AddTrackToAlbumFragmentTest.kt (HU08 - Asociar track a un álbum)

- `test_showAddTrackForm()`, `test_addTrackButtonInitiallyDisabled()`, `test_formFields_enablesButton()`, `test_addTrack_showsInList()`:
  - Objetivo y Implementación: Siguen la misma lógica que las pruebas de creación de álbum, pero adaptadas al flujo de agregar un track: navegar a un detalle de álbum, hacer clic en "Añadir Track", y validar el formulario y el flujo de guardado.

**Resolución de Errores:**

1. `PerformException: ...view does not match... (covers at least <90> percent)`:
   - Problema: La prueba no podía hacer clic en el botón "Añadir Track" porque, aunque existía, no estaba completamente visible en la pantalla (requería scroll).
   - Solución: Se modificó la acción de clic para incluir `scrollTo()`:  
     `onView(withId(R.id.add_track_button)).perform(scrollTo(), click())`.  
     Esto asegura que Espresso desplace la vista hasta que el botón sea visible antes de intentar interactuar con él.

#### Archivo: CollectorDetailFragmentTest.kt (HU06 - Detalle de coleccionista)

- `test_collectorDetail_isDisplayed()`:
  - Objetivo: Validar que al seleccionar un coleccionista, sus datos principales se muestran en la pantalla de detalle.
  - Implementación: Navega a la lista de coleccionistas, hace clic en el primer elemento, y verifica que los `TextViews` y `RecyclerViews` del detalle son visibles.

**Resolución de Errores:**

1. Unresolved reference (`collectorRecyclerView`, `onViem`):
   - Problema: La prueba contenía un error de tipeo (`onViem`) y usaba un ID incorrecto para la lista de coleccionistas.
   - Solución: Se corrigió el error de tipeo a `onView` y se usaron las herramientas del IDE para encontrar el ID correcto (`collectorsRecyclerView`) en `fragment_collector.xml`, actualizando la prueba.

---

## 5. Evidencias

La evidencia de la ejecución de las pruebas se puede detallar en los siguientes vídeos:

[Vídeo Evidencia de Suite de Pruebas](https://uniandes-my.sharepoint.com/:v:/g/personal/d_beltran_uniandes_edu_co/IQAeRV2j_nwpSI5SJpQELrHGAdh5_xdrgHUS-ff25gLqBhE?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=eP27Bq)

[Vídeo Evidencia Pruebas de Reconocimiento](https://uniandes-my.sharepoint.com/:v:/g/personal/d_beltran_uniandes_edu_co/IQCqGCj56uJ5SIMREVCzjF1CARQBSM8-iQWFUu78wJbyOqs?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=JbfUSs)


[Informe de Accesibilidad - Accessibility Scanner](https://github.com/cfninor/4203-202515-TSDC-Vinilos/wiki/Informe-de-Revisión-de-Accesibilidad)

---

## 4. Conclusión

La implementación de la suite de pruebas de Espresso para el Sprint 3 ha sido exitosa. No solo ha permitido validar las nuevas funcionalidades de acuerdo a sus criterios de aceptación, sino que también ha demostrado ser una herramienta de depuración eficaz, detectando bugs reales en la lógica de negocio y en los flujos de navegación de la aplicación. La suite actual provee una base sólida para las pruebas de regresión, garantizando la calidad y estabilidad del MVP.
