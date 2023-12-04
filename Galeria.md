## Galería Component
El componente Galeria se encarga de mostrar una galería de fotos con funcionalidad de paginación y una presentación de diapositivas. Aquí se detallan las principales características y estructuras del componente.

## Uso

```jsx
import Galeria from './Galeria';

function App() {
  return (
    <div className="App">
      <Galeria />
    </div>
  );
}
```
## Propiedades
El componente Galeria no recibe propiedades externas.

## Estado Local
- `galeria`: Almacena los datos de la galería recuperados de la API.
- `currentPage`: Almacena el número de la página actual en la paginación.

## Funciones
- `handleGoToPage(pageNumber)`: Cambia la página actual en la paginación.
- `handlePreviousPage()`: Maneja el evento del botón "Anterior" en la paginación.
- `handleNextPage()`: Maneja el evento del botón "Siguiente" en la paginación.

## Efectos
- `useEffect`: Realiza una solicitud a la API al montar el componente para obtener los datos de la galería y actualiza el estado local galeria.

## Componentes Relacionados
- **Slider*+: Un componente utilizado para mostrar una presentación de diapositivas.

## Estructura del Componente
- **Presentación de Diapositivas**: Utiliza el componente Slider para mostrar una presentación de diapositivas.
- **Introducción**: Sección que proporciona una breve descripción de la galería.
- **Tarjetas de la Galería**: Muestra las tarjetas de la galería con imágenes, títulos, fechas y descripciones.
- **Paginación**: Utiliza el componente Pagination para permitir la navegación entre páginas.

## Estilos
Utiliza estilos específicos definidos en el archivo Album.scss.

## API Endpoint
Utiliza el endpoint https://von-haus-data-backend.onrender.com/gallery/cards para obtener los datos de la galería.