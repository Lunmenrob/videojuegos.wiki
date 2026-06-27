
Esta página proporciona un desglose técnico de la arquitectura de la base de datos para la aplicación de gestión de trofeos de PlayStation. Detalla la estructura relacional, los tipos de datos, las estrategias de indexación y las reglas de integridad referencial definidas en el esquema primario del sistema.

Estructura relacional central 
La base de datos está construida sobre una base centralizada. juegos(juegos), que sirve como entidad principal para la mayoría de las demás mesas. La arquitectura admite una jerarquía de múltiples niveles: un juego puede tener múltiples trofeos y DLC, y esos DLC pueden, a su vez, tener sus propios trofeos y recursos multimedia específicos.

Visualización entidad-relación 
El siguiente diagrama ilustra las conexiones entre las tablas del sistema y sus relaciones de clave primaria/externa.

Mapa relacional (esquema de base de datos)









































































































Fuentes: 
Base de datos/base de datos.sql
# 14-221
 
Documentacion/DIAGRAMA_ER.md
# 5-147

Definiciones y atributos de entidades 
Entidades primarias 
juegos : El depósito central de metadatos del juego. Incluye campos para presentación visual como banner_urly banner_cropcoordenadas (x, y, ancho, alto) 
Base de datos/base de datos.sql
# 30-75
También almacena recuentos de trofeos específicos para categorías en línea y fuera de línea. 
Base de datos/base de datos.sql
# 53-60
administradores : almacena las credenciales para acceder al sistema. El password_hashEl campo está diseñado para contener hashes de bcrypt. 
Base de datos/base de datos.sql
# 14-21
Entidades Dependientes 
trofeos : Contiene la lista de trofeos del juego base. El tipocampo es un ENUMrestricting values to 'BRONCE', 'PLATA', 'ORO', or 'PLATINO' 
Base de datos/base de datos.sql
# 112-128
dlc : Representa contenido de expansión vinculado a un juego principal a través de videojuego_id 
Base de datos/base de datos.sql
# 80-107
trofeos_dlc : Similar a la tabla de trofeos estándar pero vinculada específicamente a un dlc_id. Cabe destacar que estos no pueden ser del tipo 'PLATINO'. 
Base de datos/base de datos.sql
# 152-171
media_juegos / media_dlcs : almacena URL para imágenes y vídeos de YouTube. Incluyen un ordencampo para gestionar la secuencia de visualización en el carrusel frontend 
Base de datos/base de datos.sql
# 176-187
Seguimiento del progreso 
progreso_trofeos : Esta tabla mantiene una relación 1:1 con juegos 
Documentacion/DIAGRAMA_ER.md
# 175-179
Actúa como un caché para estadísticas calculadas como porcentaje_completadopara evitar costosas operaciones JOIN y COUNT durante la representación de la lista 
Base de datos/base de datos.sql
# 133-148
Integridad y desempeño 
Reglas de eliminación en cascada 
El esquema utiliza en gran medida ON DELETE CASCADErestricciones para asegurar la integridad referencial. Cuando un registro en el juegosCuando se elimina la tabla, la base de datos elimina automáticamente todos los registros asociados en las siguientes tablas:

trofeos 
Base de datos/base de datos.sql
# 127
dlcs 
Base de datos/base de datos.sql
# 106
progreso_trofeos 
Base de datos/base de datos.sql
# 147
media_juegos 
Base de datos/base de datos.sql
# 186
Una regla similar se aplica a dlcs, donde la eliminación de un registro DLC desencadena la eliminación de su contenido específico trofeos_dlcy media_dlcsentradas 
Base de datos/base de datos.sql
# 170

Estrategia de indexación 
Para optimizar el rendimiento de las consultas más frecuentes (filtrado y búsqueda en el panel de administración/público), se implementan los siguientes índices:

idx_titulo : Aplicado a juegos.titulopara búsqueda rápida de texto 
Base de datos/base de datos.sql
# 72
idx_plataforma : Aplicado a juegos.plataformapara acelerar el filtrado de la barra lateral (PS4/PS5/AMBOS) 
Base de datos/base de datos.sql
# 73
idx_videojuego_id : Se coloca en todas las columnas de clave externa en las tablas secundarias para optimizar las operaciones JOIN 
Base de datos/base de datos.sql
# 103
 
Base de datos/base de datos.sql
# 126
idx_orden : Se utiliza en tablas de medios para garantizar que los elementos de la galería se recuperen en la secuencia correcta. 
Base de datos/base de datos.sql
# 185
Campos de auditoría 
La mayoría de las tablas incluyen TIMESTAMPcampos para auditar:

fecha_adicionado: Establecer en CURRENT_TIMESTAMPen la creación de registros 
Base de datos/base de datos.sql
# 50
ultima_actualizacion: En el progreso_trofeostabla, este campo utiliza ON UPDATE CURRENT_TIMESTAMPpara rastrear exactamente cuándo un usuario modificó por última vez su progreso de trofeos 
Base de datos/base de datos.sql
# 142
Fuentes: 
Base de datos/base de datos.sql
# 1-221
 
Documentacion/DIAGRAMA_ER.md
# 149-222

Mapeo de código a esquema 
El siguiente diagrama asigna conceptos del sistema de alto nivel a los identificadores de bases de datos específicos y tipos de SQL utilizados en la implementación.

Diagrama de mapeo de datos














Fuentes: 
Base de datos/base de datos.sql
# 32-33
 
Base de datos/base de datos.sql
# 117
 
Base de datos/base de datos.sql
# 141