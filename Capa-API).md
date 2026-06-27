La capa API sirve como centro de comunicación central entre la interfaz (JavaScript) y el almacenamiento de datos (MySQL). Consiste en una colección de puntos finales tipo REST ubicados en el api/directorio. Estos puntos finales manejan operaciones CRUD para juegos, trofeos, DLC y activos multimedia, asegurando la integridad de los datos mediante el uso de declaraciones y transacciones preparadas por PDO.

Patrón arquitectónico 
La API sigue un patrón de implementación consistente en todos los puntos finales:

Inyección de dependencia : Cada guión requiere config.phppara acceder a la fábrica de conexiones de la base de datos getConnection() 
api/juegos.php
# 2-5
Enrutamiento del método HTTP : La lógica se ramifica usando $_SERVER['REQUEST_METHOD'](típicamente GET, POST, PUT, o DELETE) 
api/juegos.php
# 6-9
Seguridad : La entrada se desinfecta mediante declaraciones preparadas y las operaciones confidenciales (como las eliminaciones) se incluyen en transacciones de la base de datos. 
api/juegos.php
# 76-124
Respuesta estandarizada : Los datos se devuelven como JSON con códigos de estado HTTP apropiados (200 para éxito, 400/405/500 para errores) 
api/juegos.php
# 61-140
Solicitar diagrama de ciclo de vida 
El siguiente diagrama ilustra cómo fluye una solicitud desde el "Espacio de lenguaje natural"(Acción del usuario) al "Espacio de entidad de código"(API Logic).

Ciclo de vida de solicitud de API




Fuentes: 
Documentacion/DIAGRAMA_FLUJO.md
# 21-33
 
api/juegos.php
# 9-62

Descripción general del punto final 
La API se divide en varios archivos especializados según la entidad que gestionan:

4.1 Puntos finales del juego
Manejado por api/games.phpy api/game.php. Estos scripts gestionan el núcleo juegosmesa. games.phpse utiliza principalmente para recuperar listas con filtros complejos (términos de búsqueda, plataformas) y realizar eliminaciones profundas 
api/juegos.php
# 11-48
El proceso de eliminación en games.phpse destaca por la conexión en cascada manual a través de todas las tablas relacionadas ( media_dlcs, trofeos_dlc, dlcs, media_juegos, trofeos, y progreso_trofeos) dentro de una sola transacción para garantizar la coherencia de los datos 
api/juegos.php
# 76-124

Para más detalles, consulte [Puntos finales del juego (games.php y game.php) ](https://app.devin.ai/org/lunmenrob/wiki/Lunmenrob/videojuegos/page/4.1?branch=main).

4.2 Puntos finales del trofeo
Manejado por api/trophies.phpy api/trophy.php. Estos gestionan el trofeosmesa y el progreso_trofeosestadística. trophy.phpmaneja específicamente la lógica para alternar el conseguidoestado y activación de recálculos de porcentajes de finalización 
Documentacion/DIAGRAMA_FLUJO.md
# 128-132

Para más detalles, consulte [Puntos finales de trofeos (trophies.php y tropic.php) ](https://app.devin.ai/org/lunmenrob/wiki/Lunmenrob/videojuegos/page/4.2?branch=main).

4.3 Puntos finales de DLC y trofeos DLC
Manejado por api/dlcs.phpy api/dlc_trophies.php. Este subsistema gestiona la jerarquía de dos niveles donde un juegopuede tener múltiples dlcs, y cada DLC contiene su propio conjunto de trofeos_dlc. Estos puntos finales permiten agregar extensiones de contenido sin afectar la lista de trofeos principal del juego base. 
Documentacion/INFORME_COMPLETO.md
# 148-149

Para más detalles, consulte [Puntos finales de DLC y trofeo DLC ](https://app.devin.ai/org/lunmenrob/wiki/Lunmenrob/videojuegos/page/4.3?branch=main).

4.4 Punto final de medios
Manejado por api/game_media.php. Este punto final gestiona los metadatos de imágenes y vídeos almacenados en media_juegosy media_dlcs. Es compatible con un ordencampo para definir la secuencia de visualización en el carrusel de interfaz y maneja el análisis de URL de YouTube para incrustaciones de videos 
Documentacion/DIAGRAMA_FLUJO.md
# 76-78

Para más detalles, consulte [Punto final de medios (game_media.php) ](https://app.devin.ai/org/lunmenrob/wiki/Lunmenrob/videojuegos/page/4.4?branch=main).

Mapeo de API a base de datos 
Este diagrama asigna los archivos API a las entidades de base de datos específicas con las que interactúan.

Relación entidad-punto final















Fuentes: 
Documentacion/INFORME_COMPLETO.md
# 185-194
 
api/juegos.php
# 23-24