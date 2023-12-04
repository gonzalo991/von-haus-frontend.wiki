# Componente App

El componente `App` es el componente principal de la aplicación. Configura la estructura general de la interfaz de usuario y utiliza otros componentes, como `Header`, `Router` y `Footer`, para organizar y presentar el contenido.

## Estructura de Carpetas

- **components/layout:** Contiene los componentes de diseño, como `Header` y `Footer`.
- **components/contexts:** Contiene el contexto de autenticación (`LoginContext`).
- **Router:** Maneja las rutas de la aplicación.

## Dependencias

- `react`: Librería principal de React.
- `react-router-dom`: Proporciona herramientas de enrutamiento para React.

## Uso

El componente `App` establece la estructura básica de la aplicación. Aquí hay un ejemplo de cómo se utiliza:

```jsx
import React from 'react';
import { HashRouter } from 'react-router-dom';
import Header from './components/layout/Header';
import Footer from './components/layout/Footer';
import Router from './Router';
import { LoginProvider } from './components/contexts/LoginContext';
import './App.scss';

function App() {
  return (
    <>
      <HashRouter>
        <LoginProvider>
          <Header />
          <main>
            <Router />
          </main>
          <Footer />
        </LoginProvider>
      </HashRouter>
    </>
  );
}

export default App;
```
## Estructura del Componente
- **HashRouter**: Utiliza HashRouter de react-router-dom para habilitar el enrutamiento basado en el hash.
- **LoginProvider**: Envuelve el componente principal con el contexto de autenticación para gestionar el estado de inicio de sesión de la aplicación.
- **Header**: Representa la barra de navegación superior.
- **main**: Contiene el componente Router que maneja las rutas y la presentación del contenido principal.
- **Footer**: Representa el pie de página de la aplicación.