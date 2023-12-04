# Componente EditButton

El componente `EditButton` es un componente de React que representa un botón de edición para artículos. Al hacer clic, se abre un formulario modal para editar un artículo. El componente utiliza el editor de texto React Quill para editar el contenido.

## Uso

```tsx
import EditButton from './EditButton';

// ...

<EditButton _id="id_del_articulo" />
```
## Propiedades
`_id (string)`: El identificador único del artículo que se va a editar.

## Estructura del Componente
El componente consta de un botón de edición y un formulario modal. El formulario modal incluye campos para el título, subtítulo, imagen y contenido del artículo. Se utiliza el editor React Quill para el campo de contenido.

## Estado del Componente
- **isOpen (boolean)**: Controla la visibilidad del formulario modal.
- **texto (string)**: Almacena el contenido del editor React Quill.
- **token (string)**: Recupera el token de autenticación del almacenamiento local.

##Funciones del Componente
- **handleToggle**: Alterna la visibilidad del formulario modal.
- **handleEditorChange**: Actualiza el estado con el contenido del editor React Quill.
- **handleSubmit**: Maneja la presentación del formulario enviando una solicitud POST al servidor para editar el artículo.

## Dependencias
- **react-icons/md**: Iconos de Material Design para el botón de edición.
- **react-quill**: Editor React Quill para la edición de texto enriquecido.
- **axios**: Cliente HTTP para realizar solicitudes al servidor.

## Ejemplo
```jsx
<EditButton _id="id_del_articulo" />
```
Este ejemplo renderizará un botón de edición y, al hacer clic, abrirá un formulario modal para editar el artículo especificado.

`Nota`: Este componente asume la existencia de un punto final del servidor para manejar las ediciones de los artículos.