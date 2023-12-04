# Componente AnimatedTitle

El componente `AnimatedTitle` proporciona un título animado donde cada letra se revela secuencialmente, creando un efecto visual atractivo.

## Estructura de Carpetas

- **scss:** Contiene archivos de estilo relacionados con el componente.

## Dependencias

- `react`: Librería principal de React.
- Estilos CSS definidos en el archivo `Home.scss`.

## Uso

El componente `AnimatedTitle` se puede utilizar en otros componentes de la siguiente manera:

```jsx
import AnimatedTitle from './AnimatedTitle';

// ...

<AnimatedTitle title="Ejemplo" />
```
## Propiedades
El componente AnimatedTitle acepta las siguientes propiedades:

`title (obligatorio)`: Una cadena de texto que representa el título a animar.
Estructura del Componente
El componente utiliza un efecto de React (useEffect) para iniciar la animación cuando el componente se monta. Cada letra del título se representa como un elemento span y se revela secuencialmente.

## Estilo
El componente utiliza estilos definidos en el archivo Home.scss para controlar la apariencia de la animación.
