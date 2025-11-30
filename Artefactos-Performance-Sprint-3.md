# 1. Micro-optimizaciones y Calidad del Código

Se realizó un análisis estático utilizando Android Lint y las herramientas de inspección de código de Android Studio. Esto permitió identificar problemas de calidad, código redundante y el uso de constantes obsoletas.

Acciones realizadas

Se reemplazó el uso de la constante obsoleta TRIM_MEMORY_RUNNING_CRITICAL por la constante actualizada TRIM_MEMORY_COMPLETE.

Se eliminaron calificadores redundantes y código duplicado, incluyendo la eliminación de la doble definición de onSupportNavigateUp() en MainActivity.kt, lo cual generaba una sobrecarga conflictiva durante la compilación.

Se documentaron estos cambios en la wiki del proyecto para mantener historial técnico claro y trazable.

Impacto

Las optimizaciones mejoran la mantenibilidad, reducen riesgos de bugs silenciosos y garantizan compatibilidad con versiones recientes del sistema operativo.

# 2. Implementación de Buenas Prácticas

(Memoria, ANRs y Accesibilidad)**

Se trabajó sobre tres ejes fundamentales: la correcta gestión de hilos para evitar ANRs, la optimización del consumo de memoria y la mejora integral de la accesibilidad.

## 2.1 Prevención de ANRs mediante el uso adecuado de corrutinas

Para garantizar que la interfaz nunca se bloquee, se revisó el flujo de ejecución de todas las operaciones de larga duración.

Aclaración técnica documentada en la wiki

Inicialmente se identificó la necesidad de detallar en qué hilo se ejecutan las corrutinas, ya que por defecto viewModelScope.launch inicia su ejecución en el Main thread. Sin embargo:

Aunque la corrutina arranca en el hilo principal, Retrofit ejecuta automáticamente las llamadas de red en Dispatchers.IO, liberando así la UI.

Las operaciones intensivas en CPU como filtrados o búsquedas se delegaron explícitamente a Dispatchers.Default.

Toda la lógica asincrónica está correctamente implementada. El hilo principal permanece libre de bloqueos, mitigando eficazmente la ocurrencia de ANRs.

## 2.2 Optimización del Consumo de Memoria

La carga de imágenes representaba uno de los mayores puntos de consumo de memoria. Para optimizarla, se realizaron mejoras en el uso de Coil.

Acciones realizadas

Se actualizaron todos los adaptadores que muestran imágenes (AlbumAdapter, ArtistAdapter, TrackAdapter, DiscographyAdapter).

En cada carga de imagen se añadió size(ViewSizeResolver(view)).

Impacto

Esto permite que Coil cargue la imagen exactamente al tamaño del contenedor, evitando cargas innecesarias en memoria y mejorando el rendimiento de scroll.

## 2.3 Optimización de Layouts

Se revisó la jerarquía de vistas para reducir overdraw y acelerar renderizados.

Acciones realizadas

fragment_artist_detail.xml ya utilizaba ConstraintLayout de forma eficiente.

fragment_album_detail.xml fue optimizado reemplazando un LinearLayout anidado por una estructura más plana bajo ConstraintLayout.

Impacto

Menos vistas → Menos trabajo de GPU → Interfaz más fluida.

# 3. Reporte de Perfilamiento de la Aplicación

Se realizó una sesión de perfilamiento utilizando Android Studio Profiler para monitorear CPU y memoria en tiempo real.

<img width="1327" height="443" alt="Prueba de ejecución del profiler" src="https://github.com/user-attachments/assets/996b1b7a-0f50-49ce-b2c7-89e13c98da5a" />


Hallazgos

CPU: Los picos corresponden a interacciones normales del usuario (scroll, carga de datos). No hay ciclos sostenidos al 100% que sugieran bloqueos o procesos infinitos.

Memoria: El patrón observado corresponde al modelo saludable en “diente de sierra”, indicando una liberación correcta por parte del Garbage Collector.
No se detectaron indicios de memory leaks relevantes.


# 4. Inclusión de Accesibilidad en la Aplicación

Se revisaron todas las historias de usuario desde un punto de vista de accesibilidad y se realizaron pruebas con TalkBack y Accessibility Scanner.

## 4.1 Implementación de descripciones para TalkBack

Acciones realizadas:

Se agregó contentDescription a todos los elementos visuales y botones basados en íconos.

En listas (Artistas, Álbumes, Tracks), las imágenes ahora anuncian dinámicamente su contenido:
“Portada del álbum X”, “Foto del artista Y”.

Se añadieron descripciones compuestas en la pantalla de detalle de álbum (nombre de la pista + duración).

Se verificó que los campos de formularios usaran TextInputLayout con hint legible para lectores de pantalla.

## 4.2 Resultados del Accessibility Scanner

El análisis del escáner arrojó varios resultados. Dejamos uno de los scans a modo de ejemplo:

<img width="274" height="595" alt="Captura de pantalla 2025-11-29 a la(s) 5 05 36 p m" src="https://github.com/user-attachments/assets/44c5352b-97b8-4f26-8146-5f57670cb3cd" />


Item Label (corregido):
El FAB no tenía etiqueta. Se añadió contentDescription = "Añadir nuevo artista". Del mismo modo nos aseguramos de implementar etiquetas y hints para que los readers los pudieran leer

Text Contrast:
El texto del hint de búsqueda requiería mayor contraste para usuarios con diversidades visuales. Se probó la aplicación con usuarios con diversidades visuales (Daniel y Víctor afortunadamente son daltónicos) buscando encontrar problemas de contraste y experiencia de usuario que pudieramos corregir y evaluar desde el resultado del scanner

Text Visibility:
Los elementos se organizaron con alturas fijas lo suficientemente grandes, lo cual busca garantizar la lectura aún si el usuario incrementa el tamaño de fuente del sistema.



