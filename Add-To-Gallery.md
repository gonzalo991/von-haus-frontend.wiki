## Componente AddToGallery

## Descripción
El componente AddToGallery es una funcionalidad que permite a los usuarios agregar imágenes a la galería de un sitio web. Utiliza un formulario para recopilar información, como el título, la imagen y una descripción, que se envía al servidor para su procesamiento.

## Estructura y Funcionalidad
1. Encabezado:
- El componente comienza importando las dependencias necesarias, como React, axios y el hook useNavigate de 'react-router-dom'.
2. Función AddToGallery:
- Define un componente funcional de React llamado AddToGallery.
- Incluye estados para almacenar el token de autenticación, el estado de carga de la imagen y funciones para la navegación.
Función handleSubmit:
3. Maneja el evento de envío del formulario.
- Accede a los elementos del formulario de manera segura usando TypeScript.
- Extrae los valores del formulario (título, imagen y descripción).
- Verifica si se seleccionó una imagen y muestra una alerta si no se seleccionó.
- Crea un objeto FormData con los datos del formulario.
- Realiza una solicitud POST al servidor para agregar la imagen a la galería.
- Muestra una alerta de éxito y redirige al usuario a la página de la galería después de un breve tiempo.

## Interfaz de Usuario:
- Muestra un formulario con campos para el título, la imagen y la descripción.
- Utiliza Bootstrap para el diseño responsivo y la apariencia del formulario.
- Incluye un botón para enviar el formulario.

## Uso de Local Storage:
- Recupera el token de autenticación del Local Storage.

## Modal de Alerta:
- Utiliza window.alert para mostrar mensajes de éxito o error.

## Uso
- El componente se utiliza para permitir a los usuarios agregar nuevas imágenes a la galería del sitio web.
- Se integra con el backend a través de solicitudes HTTP para procesar y almacenar la información del formulario.

## Dependencias Externas
- El componente depende de axios para realizar solicitudes HTTP.
- Utiliza Bootstrap para el diseño y la apariencia del formulario.

## Ejemplo de Uso:

```jsx
import React from 'react';
import AddToGallery from './AddToGallery';

const GalleryPage: React.FC = () => {
  return (
    <div>
      <h1>Galería de Imágenes</h1>
      {/* Componente para agregar imágenes a la galería */}
      <AddToGallery />
      {/* Resto de la lógica de la página de la galería */}
    </div>
  );
};

export default GalleryPage;
```