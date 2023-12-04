## Blog Component

El componente Blog representa la página principal del blog en la aplicación. Esta página proporciona una lista paginada de artículos con información resumida. A continuación, se detallan los aspectos clave del componente:

## Descripción
- Función Principal: Muestra una lista paginada de artículos con información resumida y opciones para acceder a los detalles de cada artículo.

## Estado Local
1. **article**: Almacena la lista de artículos recuperados del servidor.
2. **currentPage**: Almacena el número de la página actual que se está visualizando.

## Paginación
- La paginación se realiza utilizando un componente llamado Pagination, que permite navegar entre las diferentes páginas de artículos.

## Datos de Paginación
- `articulosPorPagina`: Define la cantidad de artículos a mostrar por página.
- `totalDePaginas`: Calcula el número total de páginas necesarias para mostrar todos los artículos.

## Funciones de Paginación
- **handleGoToPage**: Cambia a la página seleccionada.
- **handlePreviousPage**: Maneja el evento del botón "Anterior" para retroceder a la página anterior.
- **handleNextPage**: Maneja el evento del botón "Siguiente" para avanzar a la siguiente página.

## Efecto de Carga de Datos
- Utiliza un efecto useEffect para cargar los artículos desde el servidor al montar el componente.
- La función axios.get se emplea para realizar la solicitud GET al endpoint del servidor.

## Renderizado de Artículos
- Utiliza un mapeo para renderizar la información resumida de cada artículo actual en la página.
- Proporciona un enlace (Link) para acceder a los detalles completos de cada artículo.

## Estilo
- Utiliza clases de estilos definidas en el archivo Blog.scss para dar formato a la página.

##Manejo de Errores
- Muestra una alerta en caso de que no se puedan cargar los datos desde el servidor.

## Componentes Relacionados
- `Pagination`: Se utiliza para gestionar la paginación de los artículos.