<a name="top"></a>
# Historias de Usuario Sprint 2

Las siguientes historias de usuario serán implementadas en el sprint actual.

## Navegación

- [HU03 — Consultar listado de artistas](#hu03)
- [HU04 — Consultar información detallada de un artista](#hu04)
- [HU05 — Consultar listado de coleccionistas](#hu05)

---

<a name="hu03"></a>
## HU03 — Consultar listado de artistas

| **Campo** | **Detalle** |
|------------|-------------|
| **Descripción** | Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan. |
| **Criterios de aceptación** | - Dado que abro “Artistas” en la aplicación, entonces veo una lista paginada con foto y nombre de cada artista.<br>- Dado que escribo en el buscador, cuando ingreso texto, entonces la lista se filtra localmente.<br>- Dado que toco un artista, cuando selecciono un ítem, entonces navego al detalle del artista (HU04).<br>- Dado que no hay red o falla la API, cuando cargo la sección, entonces se muestra error con reintento.<br>- Dado que no hay resultados para el filtro, cuando aplico búsqueda, entonces se muestra estado “sin resultados”. |
| **Definition of Done** | - PR con review; pruebas unitarias.<br>- Estados de carga/vacío/error y búsqueda.<br>- Accesibilidad básica.<br>- Documentación en la Wiki. |
| **Puntos de historia** | 5 |
| **Subtareas** |  BACK<br>-Testear y desplegar el servicio del backend <br> FRONT<br>-Crear el layout para el listado de artistas<br>-Conectar la UI con los service<br>-Cada item del listado debe tener foto y nombre<br> PRUEBAS<br>-Crear pruebas unitarias<br>-Crear pruebas de integración|
| **Diseño UI** | <img width="228" height="692" alt="image" src="https://github.com/user-attachments/assets/0e9360f2-33f7-449c-84ff-a7163e2371ad" /> |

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
| **Subtareas** | BACK<br>-Testear y desplegar el servicio del backend <br>FRONT<br>-Crear el layout para artista_detail<br>-Conectar la UI con el servicio del detalle<br>-Implementar los mensajes de validaciones<br>PRUEBAS<br>-Crear pruebas de integración<br>-Crear pruebas unitarias|
| **Diseño UI** | <img width="215" height="750" alt="image" src="https://github.com/user-attachments/assets/25004463-4aea-496a-8af0-484ee44df576" /> |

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
| **Subtareas** | BACK<br>-Testear y desplegar el servicio del backend<br>FRONT<br>-Crear el layout<br>-Mostrar en el layout información relevante de los coleccionistas<br>-Conectar la UI con el servicio del detalle<br>-Implementar los mensajes de validaciones<br>PRUEBAS<br>-Crear pruebas de integración<br>-Crear pruebas unitarias |
| **Diseño UI** | <img width="227" height="665" alt="image" src="https://github.com/user-attachments/assets/954ec85d-777a-4a03-9deb-6f3489edc6bd" /> |

[↑ Volver al inicio](#top)