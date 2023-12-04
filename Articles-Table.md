## ArticlesTable Component
El componente ArticlesTable es una tabla de artículos que permite visualizar, editar y eliminar los artículos existentes. La tabla se carga al montar el componente y se actualiza cuando se realiza alguna acción, como la eliminación de un artículo.

## Propiedades:
Ninguna.

## Uso:

```jsx
import ArticlesTable from './ArticlesTable';

// Dentro de un componente o ruta...
const MyComponent = () => {
  return (
    <div>
      <ArticlesTable />
    </div>
  );
};
```
## Estructura:

1. Tabla de Artículos:
- Cada fila representa un artículo.
- Las columnas incluyen el ID, título, subtítulo, opciones de edición y eliminación.

## Funcionalidades:
1. Carga de Artículos:
- Al montar el componente, realiza una solicitud al servidor para obtener la lista de artículos.
- Actualiza la tabla con los datos recibidos.
2. Eliminación de Artículos:
- Permite eliminar un artículo al hacer clic en el icono de eliminación.
- Muestra una confirmación antes de realizar la eliminación.
3. Edición de Artículos:
- Utiliza el componente EditButton para editar un artículo.

## Dependencias Externas:
- **React**: Utiliza el framework React para la creación de componentes.

## Flujo de Funcionamiento:
1. Carga Inicial:
- Al montarse, se realiza una solicitud al servidor para obtener los artículos existentes.
- Se actualiza el estado del componente con la lista de artículos recibida.
2. Eliminación de Artículos:
- Al hacer clic en el icono de eliminación, se solicita confirmación al usuario.
- Si se confirma, se envía una solicitud al servidor para eliminar el artículo.
- Se actualiza la tabla después de la eliminación exitosa.
3. Edición de Artículos:
- Utiliza el componente EditButton para abrir un modal de edición al hacer clic en el botón de edición.
- La edición del artículo se realiza mediante el modal.

## Estilos:
Utiliza estilos de la hoja de estilos Table.scss para mejorar la presentación de la tabla.

Este componente proporciona una interfaz clara y funcionalidad para gestionar los artículos en una interfaz de administrador.