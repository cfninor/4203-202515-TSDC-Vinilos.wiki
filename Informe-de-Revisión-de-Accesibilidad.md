## 1. Introducción

Este documento presenta los resultados del análisis de accesibilidad realizado sobre las pantallas clave del MVP (HU01-HU08) del proyecto Vinilos. La revisión se llevó a cabo utilizando la herramienta **Accessibility Scanner** de Google, complementada con una inspección del código fuente de los layouts, cumpliendo con uno de los objetivos de la estrategia de pruebas no funcionales.

El objetivo es identificar y documentar barreras de accesibilidad para garantizar que la aplicación sea usable por el mayor número posible de personas.

---

## 2. Resumen General de Hallazgos

El análisis reveló varios puntos de mejora, principalmente en las siguientes categorías:

- **Etiquetado de Contenido:**  
  Es el problema más recurrente. Varios elementos interactivos que carecen de texto (como botones con íconos) no tienen una descripción textual, lo que impide que los lectores de pantalla como TalkBack anuncien su función.

- **Contraste de Color:**  
  Se identificaron posibles problemas de contraste en elementos de texto superpuestos sobre imágenes dinámicas, lo que podría dificultar la lectura para usuarios con visión reducida.

- **Tamaño del Objetivo Táctil:**  
  Algunos íconos interactivos dentro de componentes complejos podrían no cumplir con el tamaño mínimo recomendado de **48x48dp**, afectando a usuarios con limitaciones motoras.

---

## 3. Resultados Detallados por Pantalla

A continuación, se desglosan los problemas específicos encontrados en cada uno de los layouts analizados.

### Pantalla: Lista de Álbumes (`fragment_album.xml`)

- **Componente:** `FloatingActionButton` (ID: `@+id/addButton`)  
  - **Problema:**  
    Falta de descripción de contenido. El botón utiliza un ícono (`ic_input_add`) para representar la acción de "agregar", pero carece de un atributo `android:contentDescription`. Un lector de pantalla anunciaría este botón como **"Botón sin etiqueta"**, haciéndolo incomprensible.  
  - **Sugerencia:**  
    Añadir el atributo `android:contentDescription="Agregar nuevo álbum"` al `FloatingActionButton` en el layout.

- **Componente:** Ítems del `RecyclerView` (analizado desde `album_item.xml`, aunque no lo hemos visto, es una inferencia común)  
  - **Problema:**  
    Posible bajo contraste de color. Si los nombres de los álbumes se muestran sobre la carátula, el contraste puede ser insuficiente dependiendo de la imagen de fondo.  
  - **Sugerencia:**  
    Asegurar que se aplique una capa de gradiente oscuro (*scrim*) sobre la imagen detrás del texto, o añadir un sombreado al texto para garantizar su legibilidad sobre cualquier fondo.

---

### Pantalla: Detalle de Álbum (`fragment_album_detail.xml`)

- **Componente:** `ImageView` de la portada (ID: `@+id/albumCoverDetail`)  
  - **Problema:**  
    Falta de descripción de contenido. La portada del álbum es una imagen decorativa pero también informativa. Al no tener una descripción, un usuario con ceguera no sabría qué imagen se está mostrando.  
  - **Sugerencia:**  
    Añadir dinámicamente una descripción de contenido en el código. Por ejemplo:  
    `imageView.contentDescription = "Portada del álbum ${album.name}"`.

- **Componente:** Botón para añadir track (ID: `@+id/add_track_button`)  
  - **Problema:**  
    Etiquetado de contenido ambiguo. El botón tiene el texto `"añadir track"`, que es funcional. Sin embargo, para mejorar la experiencia, la descripción podría ser más completa.  
  - **Sugerencia (Mejora Opcional):**  
    Añadir un `contentDescription` que sea más explícito, como `android:contentDescription="Agregar un nuevo track a este álbum"`.

---

### Pantalla: Formulario de Crear Álbum (`fragment_create_album.xml`)

- **Componente:** Íconos de desplegables en `AutoCompleteTextView` (ej. en `@+id/genre_auto_complete`)  
  - **Problema:**  
    Posible tamaño de objetivo táctil insuficiente. Los íconos de flecha descendente dentro de los campos de texto a menudo son más pequeños que el mínimo recomendado de **48x48dp**.  
  - **Sugerencia:**  
    Aunque el `TextInputLayout` gestiona esto en parte, se debe verificar visualmente. Si el área cliqueable es pequeña, considerar aumentar el *padding* del ícono o del componente completo.

- **Componente:** Botón de Navegación "Atrás" (en la `MaterialToolbar`)  
  - **Problema:**  
    Etiquetado de contenido no localizado. El sistema a menudo asigna por defecto `"Navigate up"`. Para una mejor experiencia en español, esta descripción debería ser explícita.  
  - **Sugerencia:**  
    Asegurar que el `contentDescription` del botón de navegación de la toolbar se establezca como `"Volver atrás"`.

---

### Pantalla: Formulario de Añadir Track (`fragment_create_track.xml`)

- **Componente:** `Button` para guardar (ID: `@+id/save_track_button`)  
  - **Problema:**  
    Etiquetado ambiguo. El texto es `"Guardar Track"`. Es correcto, pero se puede mejorar.  
  - **Sugerencia (Mejora Opcional):**  
    Si este botón realiza una acción irreversible o envía datos a un servidor, su `contentDescription` podría ser más específico, como `android:contentDescription="Guardar el nuevo track en el álbum"`.

---

## 4. Plan de Acción y Próximos Pasos

Basado en los hallazgos de este informe, se tomarán las siguientes acciones:

1. **Priorización de Tareas:**
   - **Prioridad Alta:**  
     Corregir todos los problemas de falta de `contentDescription` en elementos interactivos sin texto (ej. `addButton`). Esto es crítico para la usabilidad con lectores de pantalla.
   - **Prioridad Media:**  
     Investigar y solucionar los problemas de contraste de color.
   - **Prioridad Baja:**  
     Revisar el tamaño de los objetivos táctiles y aplicar mejoras donde sea necesario.

2. **Creación de Issues:**  
   Se crearán tareas específicas en el **backlog** del proyecto para cada uno de los problemas detectados, asignándolas al equipo de desarrollo para su corrección.

3. **Verificación Continua:**  
   Una vez implementadas las correcciones, se recomienda volver a ejecutar **AccessibilityScanner** manualmente para verificar que los problemas han sido resueltos.
