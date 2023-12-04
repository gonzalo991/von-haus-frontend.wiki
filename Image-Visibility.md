## Componente ImageVisibility:

## Descripción
El componente ImageVisibility es una función de React que se utiliza para gestionar la visibilidad y carga de una imagen basada en el evento de desplazamiento (scroll) en la ventana del navegador. Este componente puede ser útil cuando se desea cargar imágenes de manera diferida, es decir, cargar una imagen solo cuando es visible en la pantalla.

## Uso Básico

```jsx
import React from 'react';
import { ImageVisibility } from './tu-ruta/ImageVisibility';

const MiComponente = () => {
  const imageUrl = 'URL_DE_TU_IMAGEN';

  const { isImageLoaded, isImageVisible } = ImageVisibility(imageUrl);

  return (
    <div id="image-container">
      {isImageVisible && isImageLoaded ? (
        <img src={imageUrl} alt="Descripción de la imagen" />
      ) : (
        <p>La imagen no está visible o no se ha cargado aún.</p>
      )}
    </div>
  );
};
```
## Parámetros
- **imageUrl**: string: La URL de la imagen que se desea cargar y monitorizar.

## Valor de Retorno
- **{ isImageLoaded: boolean, isImageVisible: boolean }**: Un objeto que contiene dos propiedades booleanas:
- **isImageLoaded**: Indica si la imagen ha sido completamente cargada.
- **isImageVisible**: Indica si la imagen es visible en la ventana del navegador.

## Evento de Desplazamiento (Scroll)
El componente utiliza el evento de desplazamiento (scroll) para determinar si la imagen es visible en la ventana del navegador. Cuando el usuario desplaza la página, el componente verifica si el contenedor de la imagen está dentro de la ventana visible.

## Notas Importantes
Este componente es útil cuando se trabaja con muchas imágenes en una página y se quiere optimizar la carga diferida.