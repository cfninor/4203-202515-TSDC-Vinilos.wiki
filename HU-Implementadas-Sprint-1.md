Las historias de usuario implementadas exitosamente en el Sprint 1 corresponden a las siguientes:

<a name="hu01"></a>
### HU01 — Consultar catálogo de álbumes

| **Campo** | **Detalle** |
|------------|-------------|
| **Descripción** | Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan. |
| **Criterios de aceptación** | - Dado que abro la sección “Álbumes”, cuando estoy en la aplicación, entonces veo una lista paginada con portada, título y artista.<br>- Dado que la lista se está cargando, cuando aún no llega la respuesta, entonces veo un estado de “cargando”.<br>- Dado que no hay resultados, cuando la API responde una lista vacía, entonces se muestra un estado que dice “sin resultados” con opción de reintentar.<br>- Dado que toco un álbum, cuando selecciono un ítem, entonces navego al detalle del álbum (HU02).<br>- Dado que no tengo conexión, cuando abro la sección, entonces veo un mensaje de error y una acción de reintentar.<br>- Dado que la respuesta de la API es grande, cuando hago scroll, entonces la lista debe paginarse sin bloqueos. |
| **Definition of Done** | - PR con review aprobado.<br>- Compilación correcta y pruebas unitarias de repositorio.<br>- Manejo de estados: cargando, vacío, error, datos.<br>- Accesibilidad básica.<br>- Documentación cargada en la wiki |
| **Puntos de historia** | 8 |
| **Subtareas** |  BACK <br> -Testear y desplegar el servicio del backend <br> FRONT<br>-Crear el layout para la lista de álbumes<br>-Conectar la UI con los service<br>-Diseñar el item de la lista mostrando portada, título y artista.<br>-Implementar el estado de “sin resultados” con texto “Sin resultados” y botón “Reintentar”.<br>PRUEBAS<br>-Crear pruebas unitarias<br>-Crear pruebas de integración|
| **Diseño UI** | <img width="228" height="692" alt="image" src="https://github.com/user-attachments/assets/2fcf0950-36ce-412a-b659-b0acaf9a4b0f" /> |


---

<a name="hu02"></a>
### HU02 — Consultar información detallada de un álbum

| **Campo** | **Detalle** |
|------------|-------------|
| **Descripción** | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él. |
| **Criterios de aceptación** | - Dado un álbum válido, cuando abro su detalle, entonces veo portada, nombre, fecha de lanzamiento y género.<br>- Dado un álbum con tracks, cuando estoy en el detalle, entonces veo listado de tracks con nombre y duración.<br>- Dado un error de red, cuando la carga falla, entonces se muestra mensaje y acción de reintentar.<br>- Dado que giro el dispositivo, cuando cambia la orientación, entonces el estado de la pantalla (datos/scroll) se mantiene. |
| **Definition of Done** | - PR con review; pruebas unitarias y smoke UI.<br>- Estados de carga/vacío/error implementados.<br>- Link al detalle (`albums/{id}`) registrado.<br>- Documentación cargada en la wiki. |
| **Puntos de historia** | 5 |
| **Subtareas** |  BACK<br>-Testear y desplegar el servicio del backend <br>FRONT<br>-Crear el layout para el detalle del álbum<br>-Conectar la UI con los service<br>-Implementar el estado de sin datos (en caso de que el álbum no tenga información detallada o tracks).<br> PRUEBAS<br>-Crear pruebas unitarias<br>-Crear pruebas de integración|
| **Diseño UI** | <img width="221" height="818" alt="image" src="https://github.com/user-attachments/assets/ccc73f3b-1872-4318-9b1d-69ea27d1de5f" /> |