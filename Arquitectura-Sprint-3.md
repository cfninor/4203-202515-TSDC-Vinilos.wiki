# Diagramas de Arquitectura

## **Diagrama de Clases (Versión 3.0):**

<img  alt="Diagrama de Clases V 3 0" src="https://github.com/user-attachments/assets/3f6f3fa3-c17e-4562-9024-de8ddb77a5ae" />

## **Diagrama de Componentes (Versión 3.0):**

<img alt="Sprint 3 - Diagrama de Componentes" src="https://github.com/user-attachments/assets/f3a1d7ea-709d-42d2-9d4e-46115f788411" />


## **Diagrama de Paquetes (Versión 3.0):**

<img width="601" height="517" alt="Diagrama de Paquetes v3 0" src="https://github.com/user-attachments/assets/44352792-8fa5-480c-a072-cc59cf497940" />

## **Diagrama de Flujo (Versión 1.0):**
<img alt="Sprint 2 - Diagrama de Paquetes" src="https://github.com/user-attachments/assets/fde20c23-c2ca-486b-81aa-20ad9b2f8712" />

---

# Implementación de Patrones de Diseño & Arquitectónicos

La arquitectura de la aplicación se fundamenta en patrones de diseño modernos recomendados, como **MVVM**, el **Patrón Repositorio** y el **Patrón Adaptador de Servicio**. Esta estructura garantiza una clara separación de responsabilidades, facilita el mantenimiento y asegura que la aplicación sea robusta y escalable.

---

### Patrón Repositorio (Repository Pattern)

*   **Objetivo del Patrón:**
    Este patrón tiene como objetivo crear una capa de abstracción que centraliza el acceso a los datos y lo aísla de la lógica de negocio. El `ViewModel` no debe saber *cómo* se obtienen los datos (desde una API, una base de datos, etc.), solo debe pedirlos.

*   **Implementación en la Aplicación:**
    En nuestra arquitectura, **se implementan los principios del patrón repositorio a través de una capa de datos bien definida y centralizada en el paquete `network`**. La clase `RetrofitClient` actúa como un punto de acceso único y consolidado para todas las operaciones de datos remotos.

    Como se observa en `AlbumViewModel.kt`, el ViewModel delega la responsabilidad de obtener los datos a esta capa (`RetrofitClient.instance.getAlbums()`), en lugar de gestionar la creación de clientes HTTP o la configuración de Retrofit. De esta manera, el `AlbumViewModel` se mantiene enfocado en su única responsabilidad: gestionar el estado y la lógica de la UI, mientras que la capa de red se encarga de los detalles de la comunicación con el backend. Esta separación de responsabilidades es la esencia del patrón repositorio y nos permite, en el futuro, intercambiar o añadir fuentes de datos (como una caché local) sin necesidad de modificar el ViewModel.

---

### Patrón Adaptador de Servicio (Service Adapter) y Estructura de Endpoints

Esta capa se encarga exclusivamente de la comunicación con la API externa, actuando como un "adaptador" entre el lenguaje de nuestra aplicación (Kotlin) y el del backend (JSON sobre HTTP).

*   **Ubicación:** `com.example.appvinilos.network`
*   **Componentes:** `VinilosApiService.kt` y `RetrofitClient.kt`.
*   **Función:**
    *   **`RetrofitClient.kt`**: Construye y configura la instancia de Retrofit, definiendo la URL base de la API y creando una implementación funcional de nuestro servicio.
    *   **`VinilosApiService.kt`**: Esta interfaz **funciona como un Contrato de API completo**, utilizando las anotaciones de Retrofit (`@GET`, etc.) para definir de manera clara y centralizada todas las operaciones disponibles en el backend.

*   **Análisis de la Estructura de Servicio Único:**
    La decisión de centralizar todos los endpoints en la interfaz `VinilosApiService` es una implementación deliberada que ofrece **claridad y simplicidad** para el estado actual del proyecto. Al tener un único "contrato", cualquier desarrollador puede ver de un solo vistazo todas las interacciones posibles con el backend, lo que facilita el mantenimiento y la comprensión del flujo de datos. A medida que la aplicación escale, esta interfaz se puede segregar en servicios más específicos por dominio (ej. `AlbumService`, `ArtistService`) para adherirse al Principio de Segregación de Interfaces (ISP), pero la estructura actual proporciona un punto de acceso al backend que es robusto, consolidado y fácil de gestionar.

---

### Flujo de Datos

El flujo de datos en la aplicación sigue una arquitectura limpia y unidireccional, garantizando un comportamiento predecible y fácil de depurar:

1.  La **Vista** (`AlbumFragment`) interactúa con el usuario y notifica al `AlbumViewModel` de una acción (ej. la necesidad de cargar álbumes).
2.  El **ViewModel** (`AlbumViewModel`), que contiene la lógica de la UI, recibe la solicitud y delega la tarea de obtener los datos a la capa de acceso a datos.
3.  La **Capa de Servicio** (`VinilosApiService` y `RetrofitClient`) ejecuta la operación. Realiza la llamada HTTP al backend, gestiona la comunicación y deserializa la respuesta JSON en objetos del modelo (`List<Album>`).
4.  Los datos vuelven al **ViewModel**, que los publica a través de su `LiveData`.
5.  La **Vista**, al estar observando el `LiveData`, recibe la actualización de manera reactiva y la renderiza en la interfaz de usuario sin esfuerzo.
