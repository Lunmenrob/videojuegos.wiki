
El database.sqlEl archivo define el esquema de producción principal para el sistema PlayStation Trophy Management. Establece una estructura relacional diseñada para rastrear los metadatos del juego, las expansiones de DLC, el estado de los trofeos individuales y los activos multimedia. El esquema está optimizado para MySQL/MariaDB usando el InnoDB motor para admitir el cumplimiento de ACID y restricciones de clave externa con eliminaciones en cascada.

Descripción general de entidad-relación 
La base de datos está estructurada en torno a juegosmesa, que sirve como eje central para todas las demás entidades. La mayoría de las relaciones son de uno a muchos (1:N), excepto el seguimiento del progreso, que mantiene una relación de uno a uno (1:1) con el registro del juego.

Diagrama de estructura de base de datos
Este diagrama asigna las entidades lógicas a las tablas físicas definidas en Database/database.sql.














































































Fuentes: 
Base de datos/base de datos.sql # 5-186
Documentacion/DIAGRAMA_ER.md # 5-147

Definiciones de tablas 
1. Gestión Central: admins
Almacena las credenciales de administrador para acceder al panel.

Implementación : Usos password_hashpara almacenar contraseñas con hash de Bcrypt 
Base de datos/base de datos.sql # 17
Restricción : El usuarioEl campo es único para evitar cuentas duplicadas. 
Base de datos/base de datos.sql # 20
2. Entidad Primaria: juegos
La tabla maestra para todos los datos del juego. Incluye metadatos para visualización y configuración de la guía de trofeos.

Soporte de plataforma : Utiliza un ENUM('PS4','PS5','AMBOS')para categorizar títulos 
Base de datos/base de datos.sql # 33
Recorte de pancartas : Incluye campos flotantes ( banner_crop_x, banner_crop_y, etc.) para almacenar coordenadas desde la integración frontend de Cropper.js 
Base de datos/base de datos.sql # 39-42
Estadísticas de trofeos : Almacena recuentos agregados de trofeos en línea y fuera de línea de todas las rarezas (Bronce, Plata, Oro, Platino) 
Base de datos/base de datos.sql # 53-61
3. Extensiones de contenido: dlcs
Vincula contenido adicional a un juego base.

clave externa : videojuego_idreferencias juegos.idcon ON DELETE CASCADE 
Base de datos/base de datos.sql # 106
Metadatos : Refleja muchos campos del juegosTabla para permitir que los DLC tengan sus propias clasificaciones de dificultad y recuento de trofeos. 
Base de datos/base de datos.sql # 88-95
4. Seguimiento de trofeos: trofeosy trofeos_dlc
Estas tablas almacenan datos de trofeos individuales.

Tipos : Restringido vía ENUM('BRONCE','PLATA','ORO','PLATINO') 
Base de datos/base de datos.sql # 117
Nota: trofeos_dlcexcludes 'PLATINO' 
Base de datos/base de datos.sql # 159
Estado : conseguido(TINYINT) actúa como un booleano para rastrear si el usuario ha ganado el trofeo. 
Base de datos/base de datos.sql # 118
Atributos : Incluye banderas para onliney perdibleTrofeos (perdibles) 
Base de datos/base de datos.sql # 119-120
5. Análisis: progreso_trofeos
Una tabla especializada para calcular los porcentajes de finalización.

Relación : Estrictamente 1:1 con juegoslejos a UNIQUE KEYen videojuego_id 
Base de datos/base de datos.sql
# 145
Actualización automática : Cuenta con un TIMESTAMPque se actualiza con cada actualización del registro 
Base de datos/base de datos.sql # 142
Fuentes: 
Base de datos/base de datos.sql # 14-171
 
Documentacion/DIAGRAMA_ER.md # 151-191

Integridad y rendimiento de los datos 
El esquema emplea estrategias específicas para garantizar la coherencia de los datos y una recuperación rápida.

Estrategia de indexación
Para optimizar el api/games.phpy api/game.phppuntos finales, se implementan varios índices:

Optimización de búsqueda : idx_tituloen juegos(titulo) 
Base de datos/base de datos.sql # 72
Filtración : idx_plataformaen juegos(plataforma) 
Base de datos/base de datos.sql # 73
Únase al rendimiento : cada columna de clave externa (p. ej., videojuego_id, dlc_id) está indexado para acelerar las consultas relacionales 
Base de datos/base de datos.sql # 103
 
Base de datos/base de datos.sql # 126
 
Base de datos/base de datos.sql # 168
Reglas en cascada
El sistema utiliza una estricta política de eliminación "de arriba hacia abajo". Eliminar un registro en juegosactiva automáticamente la eliminación de:

Todos los asociados trofeos 
Base de datos/base de datos.sql # 127
Todos los asociados dlcs 
Base de datos/base de datos.sql # 106
El progreso_trofeosentrada 
Base de datos/base de datos.sql # 147
Todo media_juegosactivos 
Base de datos/base de datos.sql # 186
Flujo de datos: esquema a código
Este diagrama ilustra cómo los tipos y restricciones de SQL se asignan a la lógica PHP de la aplicación.















Fuentes: 
Base de datos/base de datos.sql# 72-186
Documentacion/DIAGRAMA_ER.md# 205-222