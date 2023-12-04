# Servicios Component

El componente `Servicios` representa la sección de servicios del criadero, que incluye información sobre Adiestramiento, Escuela y Ventas.

## Uso

```jsx
import Servicios from '../components/Servicios';

const App = () => {
  return (
    <div>
      <Servicios />
    </div>
  );
};
```
## Props
El componente Servicios no acepta ninguna prop.

## Estructura del Código
- `imgAdiestramiento`: Imagen relacionada con el servicio de adiestramiento.
- `imgEscuela`: Imagen relacionada con el servicio de la escuela.
- `imgEjemplares`: Imagen relacionada con el servicio de ventas.

## Componentes Relacionados
`AnimatedTitle`: Componente utilizado para la animación del título.

## Estilos
- `Home.scss`: Estilos específicos de la sección de inicio.
- `Animations.scss`: Estilos para animaciones.

## Dependencias Externas
- `AnimatedTitle`: Componente utilizado para animar los títulos.
- `react`: Biblioteca para construir interfaces de usuario.