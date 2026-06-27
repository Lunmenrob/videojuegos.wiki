Interfaz: módulos de JavaScript 
La interfaz de la aplicación está impulsada por un conjunto de archivos JavaScript modulares que administran la interfaz de usuario, manejan las interacciones con la API REST y procesan contenido multimedia enriquecido. Estos módulos hacen la transición de la aplicación de un sitio estático renderizado en PHP a una experiencia dinámica de una sola página para buscar, editar y rastrear el progreso del juego.

Descripción general de la arquitectura del sistema 
La lógica del frontend está organizada por funciones, con módulos específicos que manejan el catálogo de juegos, el proceso administrativo de creación/edición y las vistas detalladas del juego. La mayoría de los módulos siguen un patrón asincrónico, utilizando el fetchAPI para comunicarse con el backend.

Mapeo de entidades de código y flujo de datos
El siguiente diagrama ilustra cómo las acciones del usuario en lenguaje natural se asignan a entidades JavaScript específicas y sus correspondientes puntos finales de API.

Acción del usuario para codificar la asignación de entidades



















Fuentes: 
Javascript/index.js
# 147-161
 
Javascripts/agregar_juego.js
# 18-72
 
Javascripts/detalles.js
# 568-580
 
Javascripts/carrusel.js
# 19-28

Módulos principales 
Lista de juegos y navegación ( index.js)
El VideojuegosAppLa clase gestiona la cuadrícula de juego principal. Maneja la recuperación inicial de los datos del juego y proporciona filtrado del lado del cliente por plataforma y clasificación por estado de finalización. Está diseñado para ser polimórfico, ajustando sus rutas API en función de si se está ejecutando en el /publico/directorio o la raíz del administrador.

Para más detalles, consulte [Lista de juegos y navegación (index.js) ](https://app.devin.ai/org/lunmenrob/wiki/Lunmenrob/videojuegos/page/7.1?branch=main).

Agregar y editar secuencias de comandos ( agregar_juego.jsy editar_juego.js)
Estos módulos manejan envíos de formularios complejos. agregar_juego.jsimplementa una canalización de varios pasos: crear carpetas de servidor físico a través de api/create_folder.php, cargando activos binarios y luego guardando datos relacionales para el juego y sus trofeos. editar_juego.jsgestiona registros existentes, incluida la gestión de DLC y la integración con Cropper.jspara ajustes de banner.

Para más detalles, consulte [Add and Edit Game Scripts (agregar_juego.js and editar_juego.js) ](https://app.devin.ai/org/lunmenrob/wiki/Lunmenrob/videojuegos/page/7.2?branch=main).

Vistas detalladas y medios ( detalles.js, detalles_public.js, carousel.js)
Los scripts detallados son responsables de completar la página de información del juego. Administran la lógica "Trophy Toggle", que actualiza el progreso_trofeostabla en tiempo real y vuelve a calcular la barra de progreso visual. carousel.jsproporciona una utilidad especializada para renderizar incrustaciones de YouTube y galerías de imágenes tanto para juegos base como para DLC.

Para más detalles, consulte [Guiones de vista detallada y carrusel de medios (detalles.js, detalles_public.js, carousel.js) ](https://app.devin.ai/org/lunmenrob/wiki/Lunmenrob/videojuegos/page/7.3?branch=main).

Diagrama de interacción del módulo 
Este diagrama muestra la relación entre las principales clases/funciones de JavaScript y los activos compartidos que manipulan.

Interacción de componentes

















Fuentes: 
Javascript/index.js
# 10
 
Javascripts/agregar_juego.js
# 65-67
 
Javascripts/detalles.js
# 149-156
 
Javascripts/carrusel.js
# 100-110

Comportamientos compartidos 
Resolución de ruta : La mayoría de los módulos detectan su entorno utilizando window.location.pathname.includes('/publico/')para alternar entre api/y ../api/caminos base 
Javascript/index.js
# 7-10
 
Javascripts/detalles.js
# 5-7
IU dinámica : Uso intensivo de MutationObserverpara garantizar que el contenido agregado dinámicamente (como nuevas filas de trofeos o imágenes del editor Quill) reciba los detectores de eventos necesarios para spoilers y cajas de luz. 
Javascripts/detalles.js
# 108-129
 
Javascripts/editar_juego.js
# 67-88
Manejo de medios : El renderMediaCarouselfuncionar en carousel.jsestandariza cómo se muestran las imágenes y videos en el sitio, incluido el manejo de errores de respaldo para enlaces rotos 
Javascripts/carrusel.js
# 48-63
Fuentes: 
Javascript/index.js
# 1-161
 
Javascripts/agregar_juego.js
# 1-168
 
Javascripts/detalles.js
# 1-160
 
Javascripts/carrusel.js
# 1-122