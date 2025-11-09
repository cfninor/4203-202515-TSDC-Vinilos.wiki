# Diagramas de Arquitectura

## **Diagrama de Clases (Versión 2.0):**
<img alt="Vinilos Sprint 2 - Diagrama de Clases" src="https://github.com/user-attachments/assets/200f03e7-0b75-4319-8d47-99240c6ad415" />

## **Diagrama de Componentes (Versión 2.0):**
<img alt="Sprint 2 - Diagrama de Componentes" src="https://github.com/user-attachments/assets/f3a1d7ea-709d-42d2-9d4e-46115f788411" />

## **Diagrama de Paquetes (Versión 2.0):**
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
Este patrón actúa como una única fuente de verdad para los datos de la aplicación, abstrayendo el origen de los mismos.

- **Ubicación:** `com.example.appvinilos.repository`  
- **Archivo:** `AlbumRepository.kt`  
- **Función:**  
  El `AlbumViewModel` le pide los datos al `AlbumRepository` (por ejemplo, `albumRepository.getAlbums()`).  
  El repositorio es quien decide de dónde obtenerlos (red o caché).  
  Esto permite flexibilidad: actualmente obtiene los datos directamente del servicio de red (`VinilosApiService`),  
  pero se podría añadir fácilmente lógica de *caching* sin modificar el `ViewModel`.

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

1. La **Vista** (`MainActivity`) le pide al **ViewModel** (`AlbumViewModel`) que cargue los álbumes.  
2. El **ViewModel** le pide los álbumes al **Repositorio** (`AlbumRepository`).  
3. El **Repositorio** se los solicita al **Adaptador de Servicio** (`VinilosApiService`).  
4. El **Adaptador de Servicio**, usando Retrofit, realiza la llamada a la red.  
5. Los datos regresan por el mismo camino:  
   - El **Repositorio** los recibe y se los pasa al **ViewModel**.  
   - El **ViewModel** actualiza su `LiveData`.  
   - La **Vista**, que está observando, se redibuja automáticamente para mostrar la lista de álbumes.
