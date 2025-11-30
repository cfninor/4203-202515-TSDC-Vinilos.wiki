# Bugs Detectados Durante la Ejecución de la Estrategia de Pruebas Automatizadas (Sprint 3)

Los bugs detallados al momento de la ejecución de la estrategia de pruebas fueron los siguientes:

---

## Bug 1: El botón "Guardar Álbum" no se habilita al llenar los campos obligatorios

https://github.com/cfninor/4203-202515-TSDC-Vinilos/issues/90

**Título:** El botón "Guardar Álbum" no se habilita al llenar los campos obligatorios.

**Descripción:**  
Según el criterio de aceptación de la **HU07**, el botón para crear un álbum debe habilitarse una vez que todos los campos obligatorios (**nombre**, **fecha de lanzamiento** y **género**) han sido diligenciados. Sin embargo, al llenar estos campos, el botón permanece deshabilitado (`isEnabled = false`), impidiendo que el usuario pueda guardar el nuevo álbum.

**Pasos para replicar:**

1. Navegar a la pantalla de **"Álbumes"**.  
2. Pulsar el botón para **agregar un nuevo álbum**.  
3. Llenar el campo **"Nombre del Álbum"** con un texto válido (ej: `"Nuevo Álbum de Prueba"`).  
4. Llenar el campo **"Fecha de Lanzamiento"** con una fecha válida (ej: `"2024-05-23"`).  
5. Llenar el campo **"Género"** con un texto válido.  
6. Observar el estado del botón **"Guardar Álbum"**.

---

## Bug 2: La aplicación no regresa a la lista de álbumes después de una creación exitosa

https://github.com/cfninor/4203-202515-TSDC-Vinilos/issues/91

**Título:** La aplicación no regresa a la lista de álbumes después de una creación exitosa.

**Descripción:**  
De acuerdo con el criterio de aceptación de la **HU07**, después de que un usuario crea un álbum exitosamente, la aplicación debe mostrar el nuevo álbum en el catálogo. Esto implica que la app debe navegar de regreso a la pantalla de la lista de álbumes.  

Actualmente, después de pulsar el botón **"Guardar Álbum"** en el formulario, la aplicación permanece en la pantalla de creación, impidiendo que el usuario vea el resultado de su acción.

**Pasos para replicar:**

1. Navegar a la pantalla de **"Álbumes"**.  
2. Pulsar el botón para **agregar un nuevo álbum**.  
3. Llenar **todos los campos del formulario** con datos válidos.  
4. Pulsar el botón **"Guardar Álbum"**.  
5. **Resultado Esperado:**  
   La aplicación debería navegar de regreso a la pantalla que lista todos los álbumes, donde el `RecyclerView` con el ID `recyclerAlbums` estaría visible.  
6. **Resultado Actual:**  
   La aplicación se queda en la pantalla de **"Crear Álbum"**. La jerarquía de vistas no muestra la lista de álbumes, lo que causa que la prueba automatizada falle.
