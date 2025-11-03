# Pruebas automatizadas (Espresso), Pruebas de regresión & Pruebas de integración (cliente-API)

## 1. Resumen de Resultados

Se ha completado con éxito la implementación y ejecución de un conjunto de **pruebas de interfaz de usuario (UI) automatizadas** para las historias de usuario **HU01 (Consultar catálogo de álbumes)** y **HU02 (Consultar información detallada de un álbum)**.

Los resultados confirman que las funcionalidades críticas del flujo de consulta de álbumes, incluyendo la visualización de la lista, la búsqueda de contenido, la navegación al detalle y la correcta renderización de la información desde el backend, operan de acuerdo con los criterios de aceptación definidos.

Todas las pruebas automatizadas ejecutadas finalizaron con éxito, validando la **estabilidad y calidad funcional de la aplicación**.

---

## 2. Implementación con Espresso

Las pruebas fueron implementadas utilizando el framework **Espresso** de Android, ejecutándose directamente sobre la **API real del backend** para simular con alta fidelidad la experiencia de un usuario final.

La estrategia de implementación se centró en:

- **Localización de Vistas:** Se utilizó `onView` en conjunto con `ViewMatchers` (como `withId`, `withText`) para localizar de forma fiable los componentes de la UI.
- **Interacción de Usuario:** Se simularon acciones clave del usuario a través de `ViewActions` (como `click()`, `typeText()`, `closeSoftKeyboard()`).
- **Manejo de Listas:** Se empleó la librería `espresso-contrib` y sus `RecyclerViewActions` para interactuar con las listas de álbumes (hacer clic en un ítem, realizar scroll), lo cual es fundamental para validar la **HU01**.
- **Aserciones y Verificaciones:** El estado de la UI fue validado mediante `ViewAssertions` (como `matches(isDisplayed())`), asegurando que los elementos correctos se mostraran en pantalla tras cada interacción.

---

## 3. Cobertura de Pruebas

Las pruebas automatizadas cubren los siguientes flujos y criterios de aceptación:

### HU01: Consultar catálogo de álbumes

- `test_isAlbumListVisible_and_hasItems`: Valida que la lista de álbumes se carga y muestra correctamente desde la API, verificando que no esté vacía.
- `test_navigateToAlbumDetail_onItemClick`: Asegura que el flujo de navegación desde la lista hacia la pantalla de detalle funciona al hacer clic en un álbum.
- `test_scrollAlbumList`: Confirma que el `RecyclerView` es funcional y permite al usuario hacer scroll, un prerrequisito para la paginación.
- `test_searchFunctionality_filtersAlbumList` Valida que la barra de búsqueda filtra correctamente la lista de álbumes en tiempo real según el texto introducido por el usuario.

### HU02: Consultar información detallada de un álbum

- `test_isAlbumDetailVisible`: Valida que los datos principales del álbum (nombre, artista, portada, etc.) se muestran correctamente al entrar en la pantalla de detalle.
- `test_tracksAreVisible`: Comprueba que, si un álbum contiene tracks, la sección correspondiente se renderiza en la UI.

---

## 4. Alineación con la Estrategia de Pruebas (TNT)

La implementación sigue estrictamente las directrices del plan de pruebas (TNT):

- **Pruebas de integración cliente–API:** Todas las pruebas se ejecutan con Espresso + API real, validando la correcta comunicación entre el front-end móvil y el backend, y asegurando que los datos se renderizan adecuadamente en la UI.
- **Pruebas de usabilidad y flujo de interfaz:** Pruebas como `test_navigateToAlbumDetail_onItemClick`, `test_scrollAlbumList` y `test_searchFunctionality_filtersAlbumList` califican como pruebas de flujo **E2E**, garantizando que la navegación y las interacciones básicas del usuario funcionan como se espera.

---

## 5. Evidencia de Ejecución

A continuación, se anexa el enlace a la grabación de video que muestra la ejecución exitosa del conjunto de pruebas automatizadas en un emulador de Android.

En el video se puede observar cómo Espresso controla la aplicación para realizar las validaciones descritas anteriormente.

[Ejecución de Pruebas Automatizadas](https://uniandes-my.sharepoint.com/:v:/g/personal/d_beltran_uniandes_edu_co/EfxqUjNbbe5MkcJlyU1119QBt2OpBqYbpHchJYbVS6HZDw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=7UPpjY)

---

# Pruebas E2E Manuales


## 1. Objetivo

El objetivo de las **pruebas manuales E2E** fue validar la estabilidad y la experiencia de usuario en escenarios del mundo real, cubriendo flujos que complementan las pruebas automatizadas.

---

## 2. Escenarios de Prueba Ejecutados

Se realizaron pruebas manuales en un **dispositivo físico** para simular el uso real, cubriendo los siguientes escenarios clave:

- **Flujo principal de usuario:**  
  Se validó el ciclo completo de abrir la aplicación, visualizar la lista de álbumes, hacer scroll, seleccionar un álbum para ver su detalle y regresar a la lista principal.

- **Manejo de conectividad:**  
  Se probó el comportamiento de la aplicación al perder y recuperar la conexión a internet.  
  Se verificó que la app muestra un estado de error adecuado y permite reintentar la carga de datos.

- **Ciclo de vida de la aplicación:**  
  Se probó que al minimizar la aplicación y volver a abrirla, el estado se mantiene y el usuario puede continuar donde lo dejó sin interrupciones.

---

## 3. Resultados

Todos los escenarios de prueba manual ejecutados fueron **exitosos**.  
La aplicación demostró ser **estable y robusta**, manejando adecuadamente los cambios de conectividad y de configuración del dispositivo sin perder el estado ni generar errores.

---

## 4. Conclusión

Se concluye que los **flujos principales de la aplicación AppVinilos** son funcionales y que la **experiencia de usuario es consistente y libre de errores críticos** en condiciones de uso real.

