# Componente Header

El componente `Header` es una barra de navegación superior que forma parte de la interfaz de usuario de la aplicación. Proporciona enlaces a secciones clave y un área de inicio de sesión. Este componente está escrito en TypeScript y utiliza React.

## Uso

Para utilizar este componente en tu aplicación, simplemente importa `Header` y colócalo en la parte superior de tu componente principal o en cualquier lugar donde desees una barra de navegación.

```jsx
import Header from './Header';

function App() {
  return (
    <div>
      <Header />
      {/* Resto del contenido de la aplicación */}
    </div>
  );
}
```

## Props
Este componente no acepta ninguna propiedad (props).

## Estado
El estado interno del componente incluye:

- `activeLink`: Almacena el nombre del enlace activo.
- `isLogin`: Un booleano que indica si el usuario está autenticado.

## Funciones
`handleLinkClick(linkName: string): void`
Esta función se utiliza para manejar el clic en un enlace de navegación. Toma el nombre del enlace como argumento y actualiza el estado activeLink.

## Ejemplo de Uso
```tsx
import React from 'react';
import Header from './Header';

function App() {
  return (
    <>
      <Header />
      {/* Resto del contenido de la aplicación */}
    </>
  );
}

export default App;
```