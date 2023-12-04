## Dashboard Component

El componente Dashboard en React representa la interfaz del panel de administrador de la aplicación. Su función principal es proporcionar enlaces intuitivos a diferentes secciones administrativas, como la publicación de artículos, el listado de artículos y la administración de la galería.

## Estructura del Componente:
1. Encabezado:
- El componente incluye un título centralizado "Panel de Administrador" para proporcionar una identificación clara de la sección.
2. Autenticación:
- Utiliza el hook useEffect para verificar si existe un token de autenticación almacenado en el localStorage.
- Si no hay un token, redirige al usuario al inicio (navigate("/")).
3. Secciones Administrativas:
- El componente presenta tres secciones principales, cada una representada por una tarjeta en la interfaz.
a. Publicar un Artículo:
Sección con una imagen relacionada y un enlace para publicar nuevos artículos.
b. Listado de Artículos:
Sección con una imagen relacionada y un enlace para ver el listado completo de artículos publicados.
c. Agregar en Galería:
Sección con una imagen relacionada y un enlace para gestionar la galería de imágenes.

## Estilo y Diseño:
Utiliza estilos y clases de Bootstrap para mantener una apariencia limpia y responsiva.

## Uso del Componente:
- Instalación:
Este componente se importa y utiliza en la aplicación principal de React donde se gestiona el enrutamiento.
- Autenticación:
La verificación de la autenticación se realiza al cargar el componente, asegurando que solo los usuarios autenticados tengan acceso al panel.
- Navegación:
Cada tarjeta en el panel está vinculada a una sección específica del panel de administrador, permitiendo una navegación fluida.
- Diseño Responsivo:
El diseño se adapta a diferentes tamaños de pantalla, gracias a las clases de Bootstrap utilizadas para mantener la legibilidad y usabilidad.

Este componente Dashboard ofrece una interfaz fácil de usar para que los administradores naveguen y gestionen las funciones administrativas de la aplicación.