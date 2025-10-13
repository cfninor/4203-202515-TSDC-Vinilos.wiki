<a name="top"></a>
# Historias de Usuario — MVP Vinilos (HU01–HU08)

## Navegación
- [HU01 — Consultar catálogo de álbumes](#hu01)
- [HU02 — Consultar información detallada de un álbum](#hu02)
- [HU03 — Consultar listado de artistas](#hu03)
- [HU04 — Consultar información detallada de un artista](#hu04)
- [HU05 — Consultar listado de coleccionistas](#hu05)
- [HU06 — Consultar información detallada de coleccionista](#hu06)
- [HU07 — Crear un álbum](#hu07)
- [HU08 — Asociar tracks con un álbum](#hu08)

---

<a name="hu01"></a>
## HU01 — Consultar catálogo de álbumes

| **Campo** | **Detalle** |
|------------|-------------|
| **Descripción** | Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan. |
| **Criterios de aceptación** | - Dado que abro la sección “Álbumes”, cuando estoy en la aplicación, entonces veo una lista paginada con portada, título y artista.<br>- Dado que la lista se está cargando, cuando aún no llega la respuesta, entonces veo un estado de “cargando”.<br>- Dado que no hay resultados, cuando la API responde una lista vacía, entonces se muestra un estado que dice “sin resultados” con opción de reintentar.<br>- Dado que toco un álbum, cuando selecciono un ítem, entonces navego al detalle del álbum (HU02).<br>- Dado que no tengo conexión, cuando abro la sección, entonces veo un mensaje de error y una acción de reintentar.<br>- Dado que la respuesta de la API es grande, cuando hago scroll, entonces la lista debe paginarse sin bloqueos. |
| **Definition of Done** | - PR con review aprobado.<br>- Compilación correcta y pruebas unitarias de repositorio.<br>- Manejo de estados: cargando, vacío, error, datos.<br>- Accesibilidad básica.<br>- Documentación cargada en la wiki |
| **Puntos de historia** | 8 |
| **Subtareas** |  BACK <br> -Definir los modelos de datos: Album, artist, AlbumDetail,Track<br>-Crear entidades<br>-Crear DTO de salidas<br>-Crear servicio para obtener todos los álbumes<br>-Crear validaciones <br> FRONT<br>-Crear el layout para la lista de álbumes<br>-Conectar la UI con los service<br>-Diseñar el item de la lista mostrando portada, título y artista.<br>-Implementar el estado de “sin resultados” con texto “Sin resultados” y botón “Reintentar”.<br>PRUEBAS<br>-Crear pruebas unitarias<br>-Crear pruebas de integración|
| **Diseño UI** | <img width="228" height="692" alt="image" src="https://github.com/user-attachments/assets/2fcf0950-36ce-412a-b659-b0acaf9a4b0f" /> |

### Revisión
| Criterio      | Comentario       | Realizado por |
|---------------|------------------|---------------|
| Completo      | La historia de usuario esta completa, tiene un alcance acotado y se observan las funcionalidades necesarias para que un usuario visitante pueda navegar y visualizar los álbumes cargados en el sistema. Se contemplan diferentes escenarios (cargando, vacío, error y con datos) | @cfninor      |
| Consistente   | La historia es consistente, no se presentan contradicciones entre los criterios de aceptación, el DoD y las subtareas.| @cfninor      |
| Negociable    | La historia de usuario es negociable, permite ajustes en el UI. | @cfninor      |
| Valiosa       | La historia de usuario es valiosa, ya que brinda a los usuarios la posibilidad de explorar los álbumes, mejorando la experiencia de descubrimiento dentro de la aplicación. | @cfninor      |
| Estimable     | La historia de usuario se puede estimar, los criterios de aceptación y subtareas son claros. | @cfninor      |
| Pequeña       | La historia de usuario tiene un tamaño adecuado, ya que las subtareas pueden completarse en un máximo de 2 días por persona, manteniendo la implementación acotada entre las diferentes capas (back, front) | @cfninor      |
| Comprobable   | La historia de usuario es comprobable, cuenta con suficientes criterios de aceptación para que pueda ser verificada. | @cfninor      |

[↑ Volver al inicio](#top)

---

<a name="hu02"></a>
## HU02 — Consultar información detallada de un álbum

| **Campo** | **Detalle** |
|------------|-------------|
| **Descripción** | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él. |
| **Criterios de aceptación** | - Dado un álbum válido, cuando abro su detalle, entonces veo portada, nombre, fecha de lanzamiento y género.<br>- Dado un álbum con tracks, cuando estoy en el detalle, entonces veo listado de tracks con nombre y duración.<br>- Dado un error de red, cuando la carga falla, entonces se muestra mensaje y acción de reintentar.<br>- Dado que giro el dispositivo, cuando cambia la orientación, entonces el estado de la pantalla (datos/scroll) se mantiene. |
| **Definition of Done** | - PR con review; pruebas unitarias y smoke UI.<br>- Estados de carga/vacío/error implementados.<br>- Link al detalle (`albums/{id}`) registrado.<br>- Documentación cargada en la wiki. |
| **Puntos de historia** | 5 |
| **Subtareas** |  BACK<br>-Crear DTO salidas<br>-Crear servicio para obtener el detalle de un álbum pasando el id<br>-Crear Validaciones<br>FRONT<br>-Crear el layout para el detalle del álbum<br>-Conectar la UI con los service<br>-Implementar el estado de sin datos (en caso de que el álbum no tenga información detallada o tracks).<br> PRUEBAS<br>-Crear pruebas unitarias<br>-Crear pruebas de integración|
| **Diseño UI** | <img width="221" height="818" alt="image" src="https://github.com/user-attachments/assets/ccc73f3b-1872-4318-9b1d-69ea27d1de5f" /> |

### Revisión
| Criterio      | Comentario       | Realizado por |
|---------------|------------------|---------------|
| Completo      | La historia de usuario esta completa, tiene un alcance acotado y se observan las funcionalidades necesarias para que un usuario visitante pueda visualizar el detalle del álbum con portada, nombre, fecha, género y listado de tracks, dando detalle de la orientación del dispositivo y estados de carga. | @cfninor      |
| Consistente   | La historia no es consistente, se presenta diferencia con el diseño UI y los criterios de aceptación ya que no se visualiza la fecha de lanzamiento ni el género del álbum. Tampoco en el detalle, en el listado de los tracks muestra la duración. | @cfninor      |
| Negociable    | La historia de usuario es negociable, permite ajustes en el UI. | @cfninor      |
| Valiosa       | La historia de usuario es valiosa, ya que brinda a los usuarios la posibilidad de explorar los tracks del álbum, mejorando la experiencia de descubrimiento dentro de la aplicación. | @cfninor      |
| Estimable     | La historia de usuario se puede estimar, los criterios de aceptación y subtareas son claros. | @cfninor      |
| Pequeña       | La historia de usuario tiene un tamaño adecuado, ya que las subtareas pueden completarse en un máximo de 2 días por persona, manteniendo la implementación acotada entre las diferentes capas (back, front) | @cfninor      |
| Comprobable   | La historia de usuario es comprobable, cuenta con suficientes criterios de aceptación para que pueda ser verificada. | @cfninor      |

### Revisión #2
| Criterio      | Comentario       | Realizado por |
|---------------|------------------|---------------|
| Completo      | La historia de usuario esta completa, tiene un alcance acotado y se observan las funcionalidades necesarias para que un usuario visitante pueda visualizar el detalle del álbum con portada, nombre, fecha, género y listado de tracks, dando detalle de la orientación del dispositivo y estados de carga. | @cfninor      |
| Consistente   | La historia es consistente, los criterios de aceptación, el diseño UI y las subtareas definidas van en concordancia con lo planteado. | @cfninor      |
| Negociable    | La historia de usuario es negociable, permite ajustes en el UI. | @cfninor      |
| Valiosa       | La historia de usuario es valiosa, ya que brinda a los usuarios la posibilidad de explorar los tracks del álbum, mejorando la experiencia de descubrimiento dentro de la aplicación. | @cfninor      |
| Estimable     | La historia de usuario se puede estimar, los criterios de aceptación y subtareas son claros. | @cfninor      |
| Pequeña       | La historia de usuario tiene un tamaño adecuado, ya que las subtareas pueden completarse en un máximo de 2 días por persona, manteniendo la implementación acotada entre las diferentes capas (back, front) | @cfninor      |
| Comprobable   | La historia de usuario es comprobable, cuenta con suficientes criterios de aceptación para que pueda ser verificada. | @cfninor      |

[↑ Volver al inicio](#top)

---

<a name="hu03"></a>
## HU03 — Consultar listado de artistas

| **Campo** | **Detalle** |
|------------|-------------|
| **Descripción** | Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan. |
| **Criterios de aceptación** | - Dado que abro “Artistas” en la aplicación, entonces veo una lista paginada con foto y nombre de cada artista.<br>- Dado que escribo en el buscador, cuando ingreso texto, entonces la lista se filtra localmente.<br>- Dado que toco un artista, cuando selecciono un ítem, entonces navego al detalle del artista (HU04).<br>- Dado que no hay red o falla la API, cuando cargo la sección, entonces se muestra error con reintento.<br>- Dado que no hay resultados para el filtro, cuando aplico búsqueda, entonces se muestra estado “sin resultados”. |
| **Definition of Done** | - PR con review; pruebas unitarias.<br>- Estados de carga/vacío/error y búsqueda.<br>- Accesibilidad básica.<br>- Documentación en la Wiki. |
| **Puntos de historia** | 5 |
| **Subtareas** |  BACK<br>-Crear DTO de salida<br>-Crear servicio para obtener listado de artistas<br>-Crear Validaciones<br> FRONT<br>-Crear el layout para el listado de artistas<br>-Conectar la UI con los service<br>-Cada item del listado debe tener foto y nombre<br> PRUEBAS<br>-Crear pruebas unitarias<br>-Crear pruebas de integración|
| **Diseño UI** | <img width="228" height="692" alt="image" src="https://github.com/user-attachments/assets/0e9360f2-33f7-449c-84ff-a7163e2371ad" /> |

### Revisión
| Criterio      | Comentario       | Realizado por |
|---------------|------------------|---------------|
| Completo      | La historia de usuario esta completa, abarca la funcionalidad completa de la visualización del listado de artistas, incluyendo la búsqueda, manejo de errores y navegación hacia al detalle del artista. | @cfninor      |
| Consistente   | La historia es consistente, no se presentan contradicciones entre los criterios de aceptación, el DoD y las subtareas.| @cfninor      |
| Negociable    | La historia de usuario es negociable, permite ajustes en el UI, como la presentación del listado o los mensajes sin afectar el objetivo de mostrar a los artistas. | @cfninor      |
| Valiosa       | La historia de usuario es valiosa, ya que facilita al usuario poder explorar los diferentes artistas y poder seleccionarlos, aportando valor a la experiencia de descubrimiento dentro de la aplicación. | @cfninor      |
| Estimable     | La historia de usuario se puede estimar, los criterios de aceptación y subtareas son claros. | @cfninor      |
| Pequeña       | La historia de usuario tiene un tamaño adecuado, ya que las subtareas pueden completarse en un máximo de 2 días por persona, manteniendo la implementación acotada entre las diferentes capas (back, front) | @cfninor      |
| Comprobable   | La historia de usuario es comprobable, cuenta con suficientes criterios de aceptación para que pueda ser verificada. | @cfninor      |

[↑ Volver al inicio](#top)

---

<a name="hu04"></a>
## HU04 — Consultar información detallada de un artista

| **Campo** | **Detalle** |
|------------|-------------|
| **Descripción** | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él. |
| **Criterios de aceptación** | - Dado un artista válido, cuando abro su detalle, entonces veo foto, nombre y biografía/resumen (si existe).<br>- Dado el artista, cuando consulto su detalle, entonces veo sus álbumes asociados en una lista y puedo navegar a HU02.<br>- Dado datos opcionales, cuando un campo no está disponible, entonces se omite sin romper el diseño.<br>- Dado una falla, cuando ocurre error de red, entonces se muestra mensaje y opción reintentar. |
| **Definition of Done** | - PR con review; pruebas unitarias.<br>- UI con secciones y navegación a HU02.<br>- Estados de carga/vacío/error.<br>- Documentación en la wiki. |
| **Puntos de historia** | 5 |
| **Subtareas** | BACK<br>-Crear DTO de salida para el detalle de artista<br>-Crear servicio para obtener el detalle de un artista pasando su id<br>-Implementar la llamada al endpoint correspondiente /artists/{id}<br>-Agregar validaciones para manejar campos opcionales o nulos<br>-Manejar y retornar errores de red o respuesta inválida<br>FRONT<br>-Crear el layout para artista_detail<br>-Conectar la UI con el servicio del detalle<br>-Implementar los mensajes de validaciones<br>PRUEBAS<br>-Crear pruebas de integración<br>-Crear pruebas unitarias|
| **Diseño UI** | <img width="215" height="750" alt="image" src="https://github.com/user-attachments/assets/25004463-4aea-496a-8af0-484ee44df576" /> |

### Revisión
| Criterio      | Comentario       | Realizado por |
|---------------|------------------|---------------|
| Completo      | La historia de usuario esta completa, abarca la funcionalidad completa de la visualización de la información del artista, incluyendo su foto, su nombre y biografía (si existe), además de sus álbumes. También tiene en cuenta el manejo de errores y las validaciones para datos opcionales o nulos. | @cfninor      |
| Consistente   | La historia es no consistente, no queda muy claro lo que se visualiza en el diseño UI en relación a los números mostrados al lado del nombre del artista y abajo frente a una estrella. | @cfninor      |
| Negociable    | La historia de usuario es negociable, permite ajustes en el UI, como la presentación del listado de los álbumes. | @cfninor      |
| Valiosa       | La historia de usuario es valiosa, ya que facilita al usuario poder explorar los diferentes álbumes del artista y poder seleccionarlos, aportando valor a la experiencia de descubrimiento dentro de la aplicación. | @cfninor      |
| Estimable     | La historia de usuario se puede estimar, los criterios de aceptación y subtareas son claros. | @cfninor      |
| Pequeña       | La historia de usuario tiene un tamaño adecuado, ya que las subtareas pueden completarse en un máximo de 2 días por persona, manteniendo la implementación acotada entre las diferentes capas (back, front) | @cfninor      |
| Comprobable   | La historia de usuario es comprobable, cuenta con suficientes criterios de aceptación para que pueda ser verificada. | @cfninor      |

### Revisión #2
| Criterio      | Comentario       | Realizado por |
|---------------|------------------|---------------|
| Completo      | La historia de usuario esta completa, abarca la funcionalidad completa de la visualización de la información del artista, incluyendo su foto, su nombre y biografía (si existe), además de sus álbumes. También tiene en cuenta el manejo de errores y las validaciones para datos opcionales o nulos. | @cfninor      |
| Consistente   | La historia es consistente, los criterios de aceptación, el diseño UI, el DoD y las subtareas definidas van acorde a lo descrito. | @cfninor      |
| Negociable    | La historia de usuario es negociable, permite ajustes en el UI, como la presentación del listado de los álbumes. | @cfninor      |
| Valiosa       | La historia de usuario es valiosa, ya que facilita al usuario poder explorar los diferentes álbumes del artista y poder seleccionarlos, aportando valor a la experiencia de descubrimiento dentro de la aplicación. | @cfninor      |
| Estimable     | La historia de usuario se puede estimar, los criterios de aceptación y subtareas son claros. | @cfninor      |
| Pequeña       | La historia de usuario tiene un tamaño adecuado, ya que las subtareas pueden completarse en un máximo de 2 días por persona, manteniendo la implementación acotada entre las diferentes capas (back, front) | @cfninor      |
| Comprobable   | La historia de usuario es comprobable, cuenta con suficientes criterios de aceptación para que pueda ser verificada. | @cfninor      |

[↑ Volver al inicio](#top)

---

<a name="hu05"></a>
## HU05 — Consultar listado de coleccionistas

| **Campo** | **Detalle** |
|------------|-------------|
| **Descripción** | Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese. |
| **Criterios de aceptación** | - Dado que abro “Coleccionistas”, cuando hay conexión, entonces veo una lista (paginada) con nombre/alias y conteo de álbumes.<br>- Dado que toco un coleccionista, cuando selecciono un ítem, entonces navego a su detalle (HU06).<br>- Dado que no hay red, cuando intento cargar, entonces se muestra error con reintento.<br>- Dado que la lista está vacía, cuando la API responde sin elementos, entonces se muestra estado “sin resultados”. |
| **Definition of Done** | - PR con review; pruebas unitarias.<br>- Manejo de estados y paginación fluida.<br>- Accesibilidad básica en ítems de lista.<br>- Documentación en la Wiki |
| **Puntos de historia** | 5 |
| **Subtareas** | BACK<br>-Crear DTO de salida<br>-Crear servicio para obtener la lista paginada de coleccionistas<br>-Configurar la integración con el endpoint /collectors<br>-Agregar validaciones para manejar campos opcionales o nulos<br>-Manejar y retornar errores de red o respuesta inválida<br>FRONT<br>-Crear el layout<br>-Mostrar en el layout información relevante de los coleccionistas<br>-Conectar la UI con el servicio del detalle<br>-Implementar los mensajes de validaciones<br>PRUEBAS<br>-Crear pruebas de integración<br>-Crear pruebas unitarias |
| **Diseño UI** | <img width="227" height="665" alt="image" src="https://github.com/user-attachments/assets/954ec85d-777a-4a03-9deb-6f3489edc6bd" /> |

### Revisión
| Criterio      | Comentario       | Realizado por |
|---------------|------------------|---------------|
| Completo      | La historia de usuario esta completa, tiene un alcance acotado y se observan las funcionalidades necesarias para listar coleccionistas, visualización de nombre y alias y navegación hacia el detalle. | @cfninor      |
| Consistente   | La historia es consistente, no se presentan contradicciones entre los criterios de aceptación, el DoD y las subtareas.| @cfninor      |
| Negociable    | La historia de usuario es negociable, permite ajustes en el UI, visual o el tipo de información mostrada sin alterar el objetivo de listar y seleccionar coleccionistas. | @cfninor      |
| Valiosa       | La historia de usuario es valiosa, ya que permite al usuario explorar y seleccionar coleccionistas de interés, mejorando la exploración dentro de la aplicación. | @cfninor      |
| Estimable     | La historia de usuario se puede estimar, los criterios de aceptación y subtareas son claros. | @cfninor      |
| Pequeña       | La historia de usuario tiene un tamaño adecuado, ya que las subtareas pueden completarse en un máximo de 2 días por persona, manteniendo la implementación acotada entre las diferentes capas (back, front) | @cfninor      |
| Comprobable   | La historia de usuario es comprobable, cuenta con suficientes criterios de aceptación para que pueda ser verificada. | @cfninor      |

[↑ Volver al inicio](#top)

---

<a name="hu06"></a>
## HU06 — Consultar información detallada de coleccionista

| **Campo** | **Detalle** |
|------------|-------------|
| **Descripción** | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales. |
| **Criterios de aceptación** | - Dado un coleccionista válido, cuando abro su detalle, entonces veo nombre/alias y, si aplica, su biografía o datos adicionales.<br>- Dado el detalle, cuando se muestran sus artistas favoritos y álbumes asociados, entonces puedo navegar a HU04/HU02 respectivamente.<br>- Dado datos opcionales, cuando un campo no existe, entonces no se muestra y el diseño permanece consistente.<br>- Dado un error, cuando falla la carga, entonces veo mensaje y reintento. |
| **Definition of Done** | - PR con review; pruebas unitarias.<br>- Navegación hacia HU04/HU02.<br>- Estados de carga/vacío/error.<br>- Documentación en la Wiki. |
| **Puntos de historia** | 5 |
| **Subtareas** |  BACK<br>-Crear DTO de salida<br>-Crear servicio para obtener el detalle de un coleccionista pasando su id<br>-Integrar el servicio con el endpoint /collectors/{id}<br>-Agregar validaciones para manejar campos opcionales o nulos<br>-Manejar y retornar errores de red o respuesta inválida<br>FRONT<br>-Crear el layout<br>-Mostrar dentro del detalle del coleccionista información relevante<br>-Conectar la UI con el servicio del detalle<br>-Implementar los mensajes de validaciones<br>PRUEBAS<br>-Crear pruebas de integración<br>-Crear pruebas unitarias|
| **Diseño UI** | <img width="228" height="491" alt="image" src="https://github.com/user-attachments/assets/b2e99f65-dd7e-4873-9d48-ef16d2aff7b0" /> |

### Revisión
| Criterio      | Comentario       | Realizado por |
|---------------|------------------|---------------|
| Completo      | La historia de usuario esta completa, tiene un alcance acotado y se observan las funcionalidades necesarias para ver el detalle de un coleccionista, viendo su nombre o alias y más detalle si tiene. Se puede visualizar también el listado de artisitas y álbumes favoritos. | @cfninor      |
| Consistente   | La historia es consistente, no se presentan contradicciones entre los criterios de aceptación, el DoD y las subtareas.| @cfninor      |
| Negociable    | La historia de usuario es negociable, permite ajustes en el UI, visual o el tipo de información mostrada sin alterar el objetivo de ver el detalle de información de un coleccionista seleccionado, junto con sus artistas y álbumes favoritos. | @cfninor      |
| Valiosa       | La historia de usuario es valiosa, ya que permite al usuario explorar y seleccionar un artista o álbum de interés, mejorando la exploración dentro de la aplicación. | @cfninor      |
| Estimable     | La historia de usuario se puede estimar, los criterios de aceptación y subtareas son claros. | @cfninor      |
| Pequeña       | La historia de usuario tiene un tamaño adecuado, ya que las subtareas pueden completarse en un máximo de 2 días por persona, manteniendo la implementación acotada entre las diferentes capas (back, front) | @cfninor      |
| Comprobable   | La historia de usuario es comprobable, cuenta con suficientes criterios de aceptación para que pueda ser verificada. | @cfninor      |

[↑ Volver al inicio](#top)

---

<a name="hu07"></a>
## HU07 — Crear un álbum

| **Campo** | **Detalle** |
|------------|-------------|
| **Descripción** | Como coleccionista quiero agregar un álbum al listado para registrarlo en el catálogo. |
| **Criterios de aceptación** | - Dado un formulario con campos obligatorios (título, fecha, género), cuando los diligencio correctamente, entonces el botón “Crear” se habilita.<br>- Dado que envío un formulario válido, cuando la API responde éxito, entonces se muestra confirmación y el nuevo álbum aparece en el catálogo (HU01) sin recargar por completo la lista.<br>- Dado un error en la API cuando envío el formulario, entonces se muestra mensaje de error y puedo reintentar.<br>- Dado campos inválidos, cuando intento enviar, entonces veo mensajes de validación específicos por campo. |
| **Definition of Done** | - PR con review; validadores de campos y pruebas unitarias.<br>- Manejo de estados: enviando/éxito/error; actualización de HU01.<br>- Accesibilidad básica en formulario.<br>- Wiki con flujo y consideraciones de validación. |
| **Puntos de historia** | 8 |
| **Subtareas** | BACK<br>-Crear DTO de entrada y salida<br>-Crear servicio para crear un álbum<br>-Manejar respuestas exitosas y de error (códigos HTTP 201, 500)<br>-Integrar el servicio con el endpoint /album<br>-Agregar validaciones para manejar campos opcionales o nulos<br>-Manejar y retornar errores de red o respuesta inválida<br>-Asegurar que, tras crear un álbum, el endpoint devuelva el objeto completo del nuevo álbum<br>FRONT<br>-Crear el layout del formulario<br>-Conectar la UI con el servicio del detalle<br>-Implementar los mensajes de validaciones<br>-Deshabilitar el botón “Crear” hasta que los campos obligatorios sean válidos<br>PRUEBAS<br>-Crear pruebas de integración<br>-Crear pruebas unitarias |
| **Diseño UI** | <img width="228" height="493" alt="image" src="https://github.com/user-attachments/assets/b49b1c1e-5143-4801-986a-70cc312f5693" /> |

### Revisión
| Criterio      | Comentario       | Realizado por |
|---------------|------------------|---------------|
| Completo      | La historia de usuario esta completa, tiene un alcance acotado y se observan las funcionalidades necesarias para la creación de un nuevo álbum, contemplando el diligenciamiento del formulario hasta la validación de los campos. | @cfninor      |
| Consistente   | La historia es consistente, no se presentan contradicciones entre los criterios de aceptación, el DoD y las subtareas.| @cfninor      |
| Negociable    | La historia de usuario es negociable, permite ajustes en el UI ajustado el diseño del formulario y mensajes de validación sin alterar el objetivo de registrar un nuevo álbum en el catálogo. | @cfninor      |
| Valiosa       | La historia de usuario es valiosa, ya que permite al coleccionista agregar nuevo álbumes de manera controlada y validada, enriqueciendo el catálogo de la aplicación.  | @cfninor      |
| Estimable     | La historia de usuario se puede estimar, los criterios de aceptación y subtareas son claros. | @cfninor      |
| Pequeña       | La historia de usuario tiene un tamaño adecuado, ya que las subtareas pueden completarse en un máximo de 2 días por persona, manteniendo la implementación acotada entre las diferentes capas (back, front) | @cfninor      |
| Comprobable   | La historia de usuario es comprobable, cuenta con suficientes criterios de aceptación para que pueda ser verificada. | @cfninor      |

[↑ Volver al inicio](#top)

---

<a name="hu08"></a>
## HU08 — Asociar tracks con un álbum

| **Campo** | **Detalle** |
|------------|-------------|
| **Descripción** | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo. |
| **Criterios de aceptación** | - Dado el detalle de un álbum (HU02), cuando toco “Agregar track”, entonces se abre un formulario con campos obligatorios (nombre, duración).<br>- Dado un formulario de track válido, cuando confirmo, entonces el track aparece en la lista del álbum.<br>- Dado que la operación está en curso, cuando el usuario intenta agregar de nuevo, entonces el botón se deshabilita para evitar duplicados.<br>- Dado un fallo de red o validación, cuando la API responde error, entonces se muestra mensaje y puedo reintentar.<br>- Dado múltiples adiciones, cuando agrego varios tracks secuencialmente, entonces el orden se mantiene y no se crean duplicados. |
| **Definition of Done** | - PR con review; pruebas unitarias.<br>- Estados enviando/éxito/error y prevención de doble envío.<br>- Accesibilidad básica del formulario.<br>- Documentación en la Wiki. |
| **Puntos de historia** | 8 |
| **Subtareas** |BACK<br>-Crear DTO de entrada y salida<br>-Crear servicio para agregar tracks a un album<br>-Manejar respuestas exitosas y de error (códigos HTTP 201, 500)<br>-Integrar el servicio con el endpoint /albums/{id}/tracks<br>-Agregar validaciones para manejar campos opcionales o nulos<br>-Manejar y retornar errores de red o respuesta inválida<br>-Implementar control de duplicados en el backend (por nombre o ID) para evitar inserciones repetidas<br>FRONT<br>-Crear el layout del formulario<br>-Conectar la UI con el servicio del detalle<br>-Implementar los mensajes de validaciones<br>-Deshabilitar el botón “Crear” hasta que los campos obligatorios sean válidos<br>PRUEBAS<br>-Crear pruebas de integración<br>-Crear pruebas unitarias|
| **Diseño UI** | <img width="214" height="494" alt="image" src="https://github.com/user-attachments/assets/0a7b4c95-8326-42e3-96a5-1bda9f8b904b" /> |

### Revisión
| Criterio      | Comentario       | Realizado por |
|---------------|------------------|---------------|
| Completo      | La historia de usuario esta completa, tiene un alcance acotado y se observan las funcionalidades necesarias para la creación de un nuevo track dentro de un álbum, contemplando el diligenciamiento del formulario hasta la validación de los campos. | @cfninor      |
| Consistente   | La historia no es consistente, ya que en el criterio de aceptación se indica que se está ubicado dentro del detalle de un álbum y en el diseño UI se está solicitando el nombre del álbum. | @cfninor      |
| Negociable    | La historia de usuario es negociable, permite ajustes en el UI ajustado el diseño del formulario y mensajes de validación sin alterar el objetivo de registrar un nuevo álbum en el catálogo, así como es poner el nombre del artista en la canción también. | @cfninor      |
| Valiosa       | La historia de usuario es valiosa, ya que permite al coleccionista agregar nuevo track al álbum de manera controlada y validada, enriqueciendo el catálogo de la aplicación.  | @cfninor      |
| Estimable     | La historia de usuario se puede estimar, los criterios de aceptación y subtareas son claros. | @cfninor      |
| Pequeña       | La historia de usuario tiene un tamaño adecuado, ya que las subtareas pueden completarse en un máximo de 2 días por persona, manteniendo la implementación acotada entre las diferentes capas (back, front) | @cfninor      |
| Comprobable   | La historia de usuario es comprobable, cuenta con suficientes criterios de aceptación para que pueda ser verificada. | @cfninor      |

### Revisión #2
| Criterio      | Comentario       | Realizado por |
|---------------|------------------|---------------|
| Completo      | La historia de usuario esta completa, tiene un alcance acotado y se observan las funcionalidades necesarias para la creación de un nuevo track dentro de un álbum, contemplando el diligenciamiento del formulario hasta la validación de los campos. | @cfninor      |
| Consistente   | La historia es consistente, los criterios de aceptación, el DoD, el diseño UI y las subtareas son acordes a lo descrito. | @cfninor      |
| Negociable    | La historia de usuario es negociable, permite ajustes en el UI ajustado el diseño del formulario y mensajes de validación sin alterar el objetivo de registrar un nuevo álbum en el catálogo, así como es poner el nombre del artista en la canción también. | @cfninor      |
| Valiosa       | La historia de usuario es valiosa, ya que permite al coleccionista agregar nuevo track al álbum de manera controlada y validada, enriqueciendo el catálogo de la aplicación.  | @cfninor      |
| Estimable     | La historia de usuario se puede estimar, los criterios de aceptación y subtareas son claros. | @cfninor      |
| Pequeña       | La historia de usuario tiene un tamaño adecuado, ya que las subtareas pueden completarse en un máximo de 2 días por persona, manteniendo la implementación acotada entre las diferentes capas (back, front) | @cfninor      |
| Comprobable   | La historia de usuario es comprobable, cuenta con suficientes criterios de aceptación para que pueda ser verificada. | @cfninor      |

[↑ Volver al inicio](#top)
