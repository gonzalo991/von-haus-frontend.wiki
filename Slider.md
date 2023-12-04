# Componente Slider

El componente `Slider` muestra un carrusel de imágenes que puede ser utilizado para destacar contenido visual en la interfaz de usuario.

## Estructura de Carpetas

- **img:** Contiene las imágenes utilizadas en el carrusel.

## Dependencias

- `react`: Librería principal de React.

## Uso

El componente `Slider` se puede utilizar en otros componentes de la siguiente manera:

```jsx
import Slider from './Slider';

// ...

<Slider />
```
## Propiedades
El componente Slider no acepta propiedades externas.

## Estructura del Componente
El componente utiliza la biblioteca Bootstrap para crear un carrusel de imágenes con tres elementos. Las imágenes están predefinidas y se encuentran en la carpeta img. El carrusel tiene controles de navegación (anterior y siguiente) y presenta un intervalo automático de cambio de imágenes.

## Estilo
El estilo del componente se ajusta mediante las clases de Bootstrap y estilos en línea para controlar la altura de las imágenes.