# Componente LoggedIn

El componente `LoggedIn` es un componente de React que gestiona la visualización del contenido para un usuario autenticado. Muestra un mensaje de bienvenida y un botón de salida para cerrar sesión. Utiliza datos de administrador recuperados del servidor mediante una solicitud GET.

## Uso

```tsx
import LoggedIn from './LoggedIn';

// ...

<LoggedIn />
```
## Estado del Componente
- **adminData (array)**: Almacena los datos del administrador recuperados del servidor.
- **isToken (boolean)**: Indica si existe un token de autenticación en el almacenamiento local.
- **navigate (función)**: Función de navegación proporcionada por useNavigate para redirigir a otras páginas.

## Efecto Secundario
Al montar el componente, realiza una solicitud GET al servidor para obtener los datos del administrador utilizando el token de autenticación.
Funciones del Componente
handleLogout: Maneja el cierre de sesión al limpiar el almacenamiento local, redirigir al usuario y recargar la página.

## Dependencias
- **axios**: Cliente HTTP para realizar solicitudes al servidor.
- **react-router-dom**: Proporciona funciones de enrutamiento para navegar entre páginas.

## Ejemplo
```tsx
<LoggedIn />
```
Este ejemplo renderizará el componente LoggedIn, que mostrará un mensaje de bienvenida y un botón de salida si el usuario está autenticado, de lo contrario, mostrará el componente Login.