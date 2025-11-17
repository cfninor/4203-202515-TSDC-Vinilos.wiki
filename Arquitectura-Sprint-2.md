# Diagramas de Arquitectura

## **Diagrama de Clases (Versión 2.0):**
<img alt="Diagrama de Clases" src="https://github.com/user-attachments/assets/46d8d6bb-2a65-484d-81f8-5787782c78ca" />

## **Diagrama de Componentes (Versión 2.0):**
<img alt="Sprint 2 - Diagrama de Componentes" src="https://github.com/user-attachments/assets/f3a1d7ea-709d-42d2-9d4e-46115f788411" />

## **Diagrama de Paquetes (Versión 2.0):**
<img width="562" alt="Diagrama de Paquetes" src="https://github.com/user-attachments/assets/366cc333-ab94-46f0-a3f6-038e3a58ee94" />

## **Diagrama de Flujo (Versión 1.0):**
<img alt="Sprint 2 - Diagrama de Paquetes" src="https://github.com/user-attachments/assets/fde20c23-c2ca-486b-81aa-20ad9b2f8712" />

---

# Implementación de Patrones de Diseño & Arquitectónicos

Actualmente los patrones se encuentran implementados de la siguiente manera listada, no obstante, se realizará en la siguiente semana una estructuración para que las clases Repository implementen una interfaz repository, y los viewmodel en su parámetro referencien a la interfaz.

## Patrón MVVM (Model-View-ViewModel)
Este patrón fundamental separa la lógica de negocio de la interfaz de usuario (UI).

### **Model (Modelo)**
- **Representa:** Los datos puros.  
- **Ubicación:** `com.example.appvinilos.models`  
- **Archivos:** `Album.kt`, `Performer.kt`, `Track.kt`, `Comment.kt`, `Collector.kt`  
- **Función:** Son *data classes* de Kotlin que definen la estructura de los datos que se reciben de la API.  
  No contienen ninguna lógica, solo definen propiedades.

### **View (Vista)**
- **Representa:** La interfaz de usuario.  
- **Ubicación:** `MainActivity.kt` (contiene el `RecyclerView`) y `AlbumAdapter.kt`  
- **Función:** Su única responsabilidad es mostrar los datos y reaccionar a las interacciones del usuario (por ejemplo, clics).  
  La Vista "observa" al `ViewModel` a través de `LiveData` para saber cuándo hay datos nuevos o cambios y actualiza la pantalla.

### **ViewModel (Vista-Modelo)**
- **Representa:** El intermediario entre el Modelo y la Vista.  
- **Ubicación:** `com.example.appvinilos.viewmodel`  
- **Archivo:** `AlbumViewModel.kt`  
- **Función:** Contiene la lógica para preparar los datos que la Vista necesita.  
  Utiliza `LiveData` (por ejemplo, `val albums`) para que la Vista pueda suscribirse a los cambios.  
  No se preocupa por la fuente de los datos: solo los solicita al Repositorio.

---

## Patrón Repositorio (Repository Pattern)
Este patrón actúa como una abstracción entre la capa de datos y el ViewModel, permitiendo que este último no dependa de implementaciones concretas.

### Estructura actual

El proyecto implementa el patrón de repositorio usando interfaces y clases concretas, siguiendo prácticas recomendadas de Clean Architecture y SOLID.
Para cada tipo de dato existe:
Una interfaz que define el contrato del repositorio (qué operaciones se pueden hacer).
Una implementación concreta responsable de obtener los datos (cómo se realizan esas operaciones).

### Integración con el ViewModel

El AlbumViewModel depende de la interfaz, no de AlbumRepositoryImpl, lo cual logra:
Desacoplamiento
Inversión de dependencias (SOLID: D)
Facilidad para hacer pruebas unitarias

### Ventajas del cambio

Facilita pruebas unitarias (FakeRepository)
Permite cambiar la fuente de datos (API → caché → base de datos local) sin modificar el ViewModel
Reduce el acoplamiento
Hace que la arquitectura sea más limpia, extensible y mantenible



---

## Patrón Adaptador de Servicio (Service Adapter)
Esta capa se encarga exclusivamente de la comunicación con la API externa (el backend).

- **Ubicación:** `com.example.appvinilos.network`  
- **Archivos:** `VinilosApiService.kt` y `RetrofitClient.kt`  
- **Función:**  
  - **`VinilosApiService.kt`**: Interfaz que define las operaciones posibles contra la API (por ejemplo, `@GET("albums")`),  
    usando las anotaciones de Retrofit. Define *qué* hacer.  
  - **`RetrofitClient.kt`**: Objeto que construye y configura Retrofit.  
    Define la URL base de la API y crea la implementación concreta de la interfaz que realiza las llamadas HTTP reales,  
    convirtiendo el JSON en objetos del Modelo (`Album.kt`).

---

## Flujo de Datos



La Vista (Activity/Fragment) solicita datos al ViewModel.

El ViewModel llama a los métodos definidos en la interfaz AlbumRepository.

La implementación concreta (AlbumRepositoryImpl) ejecuta la operación real (solicitud a la API).

El Servicio (VinylsApiService) obtiene los datos del backend.

Los datos vuelven por la cadena:
Servicio → RepositorioImpl → ViewModel → LiveData → Vista.
