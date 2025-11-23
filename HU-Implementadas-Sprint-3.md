<a name="top"></a>
# Historias de Usuario Sprint 3

Las siguientes historias de usuario serán implementadas en el sprint actual.

## Navegación
- [HU06 — Consultar información detallada de coleccionista](#hu06)
- [HU07 — Crear un álbum](#hu07)
- [HU08 — Asociar tracks con un álbum](#hu08)

---

<a name="hu06"></a>
## HU06 — Consultar información detallada de coleccionista

| **Campo** | **Detalle** |
|------------|-------------|
| **Descripción** | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales. |
| **Criterios de aceptación** | - Dado un coleccionista válido, cuando abro su detalle, entonces veo nombre/alias y, si aplica, su biografía o datos adicionales.<br>- Dado el detalle, cuando se muestran sus artistas favoritos y álbumes asociados, entonces puedo navegar a HU04/HU02 respectivamente.<br>- Dado datos opcionales, cuando un campo no existe, entonces no se muestra y el diseño permanece consistente.<br>- Dado un error, cuando falla la carga, entonces veo mensaje y reintento. |
| **Definition of Done** | - PR con review; pruebas unitarias.<br>- Navegación hacia HU04/HU02.<br>- Estados de carga/vacío/error.<br>- Documentación en la Wiki. |
| **Puntos de historia** | 5 |
| **Subtareas** |  BACK<br>-Testear y desplegar el servicio del backend <br>FRONT<br>-Crear el layout<br>-Mostrar dentro del detalle del coleccionista información relevante<br>-Conectar la UI con el servicio del detalle<br>-Implementar los mensajes de validaciones<br>PRUEBAS<br>-Crear pruebas de integración<br>-Crear pruebas unitarias|
| **Diseño UI** | <img width="228" height="491" alt="image" src="https://github.com/user-attachments/assets/b2e99f65-dd7e-4873-9d48-ef16d2aff7b0" /> |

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
| **Subtareas** | BACK<br>-Testear y desplegar el servicio del backend <br>FRONT<br>-Crear el layout del formulario<br>-Conectar la UI con el servicio del detalle<br>-Implementar los mensajes de validaciones<br>-Deshabilitar el botón “Crear” hasta que los campos obligatorios sean válidos<br>PRUEBAS<br>-Crear pruebas de integración<br>-Crear pruebas unitarias |
| **Diseño UI** | <img width="228" height="493" alt="image" src="https://github.com/user-attachments/assets/b49b1c1e-5143-4801-986a-70cc312f5693" /> |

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
| **Subtareas** |BACK<br>-Testear y desplegar el servicio del backend<br>FRONT<br>-Crear el layout del formulario<br>-Conectar la UI con el servicio del detalle<br>-Implementar los mensajes de validaciones<br>-Deshabilitar el botón “Crear” hasta que los campos obligatorios sean válidos<br>PRUEBAS<br>-Crear pruebas de integración<br>-Crear pruebas unitarias|
| **Diseño UI** | <img width="214" height="494" alt="image" src="https://github.com/user-attachments/assets/0a7b4c95-8326-42e3-96a5-1bda9f8b904b" /> |

[↑ Volver al inicio](#top)
