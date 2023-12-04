## VideoSponsor Component

El componente VideoSponsor es una parte de la interfaz de usuario que muestra un video del patrocinador oficial, acompañado por un título centrado. A continuación, se proporciona una descripción detallada y comentarios en el código para entender mejor su funcionalidad.

## Descripción:
Este componente se utiliza para incorporar y presentar un video del patrocinador oficial en la interfaz de usuario. El video se reproduce automáticamente en un bucle continuo sin sonido.

## Importaciones:
- import React from 'react';: Importa la biblioteca React.
- import '../scss/Home.scss';: Importa la hoja de estilos asociada.

## Componente Funcional:
- const VideoSponsor: React.FC = () => {: Declara un componente funcional llamado VideoSponsor.

##Estructura del Renderizado:
- <div className="sponsor-vid">: Contenedor principal del componente con una clase específica.
- <h2 className='text-center sponsor-title'>Conocé a nuestro Patrocinador Oficial</h2>: Título centrado del patrocinador.
- <video className="elementor-video" src="..." autoPlay loop muted playsInline></video>: Elemento de video que reproduce automáticamente, en bucle, sin sonido y en línea.

## Exportación del Componente:
- export default VideoSponsor;: Exporta el componente para su uso en otros archivos.

## Uso
```jsx
import VideoSponsor from './VideoSponsor';

const App: React.FC = () => {
  return (
    <div>
      {/* ... otros componentes ... */}
      <VideoSponsor />
      {/* ... otros componentes ... */}
    </div>
  );
}

export default App;
```
Este componente se puede utilizar simplemente importándolo y colocándolo en la jerarquía de componentes de la aplicación principal (`App` en este caso).