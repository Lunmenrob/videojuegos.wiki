
Esta página proporciona una guía técnica para el despliegue y configuración inicial de la aplicación Gestión de Trofeos. Cubre la configuración del entorno, la inicialización de la base de datos mediante scripts automatizados y el flujo de navegación inicial hasta los puntos de entrada de la aplicación.

Configuración del entorno 
La aplicación se basa en un archivo de configuración centralizado ubicado en config.php. Este archivo define los parámetros de conexión de la base de datos y establece encabezados de seguridad globales para toda la aplicación.

Constantes de base de datos 
Se deben definir las siguientes constantes para que coincidan con su entorno local:

DB_HOST: El nombre de host del servidor MySQL (predeterminado: localhost).
DB_NAME: El nombre de la base de datos de destino (predeterminado: videojuegos).
DB_USER: Nombre de usuario de la base de datos (predeterminado: root).
DB_PASS: Contraseña de la base de datos (predeterminada: vacía).
La fábrica getConnection() 
El getConnection()función 
configuración.php
# 9-17
resume la creación de la PDOinstancia. Garantiza que la conexión utilice utf8codificación de caracteres y establece el modo de error en PDO::ERRMODE_EXCEPTIONpara permitir un manejo sólido de errores en los scripts de inicialización.

Fuentes: 
configuración.php
# 1-17

Flujo de trabajo de implementación de bases de datos 
El proceso de implementación se divide en dos fases distintas: crear la estructura de la base de datos y generar/rellenar tablas. Esto se maneja mediante dos scripts de utilidad ubicados en el Database/directorio.

Fase 1: Creación de base de datos (crear_bd.php) 
el guión Database/crear_bd.phpes responsable del arranque inicial. Se conecta al servidor MySQL sin especificar un contexto de base de datos. 
Database/crear_bd.php
# 6-7
lee el database.sqlarchivo 
Database/crear_bd.php
# 11
y ejecuta el volcado SQL completo para crear el videojuegosbase de datos y sus tablas primarias.

Phase 2: Seeding Tables (crear_tablas.php) 
el guión Database/crear_tablas.phpse utiliza para llenar la base de datos con datos de práctica o esquemas alternativos. Utiliza el getConnection()ayudante 
Database/crear_tablas.php
# 5
para conectarse a la base de datos ya creada. se lee db_videojuegos_guardados.sql, divide el contenido en declaraciones individuales utilizando el ;delimitador 
Database/crear_tablas.php
# 18
y los ejecuta secuencialmente.

Flujo de datos de inicialización 
El siguiente diagrama ilustra la transición de la interfaz de usuario a los scripts de inicialización del backend y, finalmente, al estado de la base de datos.

Secuencia de inicialización de la base de datos




Fuentes: 
Database/crear_bd.php
# 1-25
 
Database/crear_tablas.php
# 1-41
 
inicio.php
# 47-50

Puntos de acceso y entrada a las aplicaciones 
Una vez configurada la base de datos, se accede a la aplicación a través de home.php. Esta página sirve como puerta de enlace basada en roles, lo que permite a los usuarios elegir entre las Visitante (visitante) y Administrador Perfiles (administrador).

Lógica de selección de roles 
Visitante : Redirecciona directamente a publico/public_index.php 
inicio.php
# 20
Administrador : Activa un detector de eventos de JavaScript que revela un formulario de inicio de sesión oculto 
inicio.php
# 70-82
Este formulario se envía a admin_login.phpe incluye un campo de protección CSRF generado por csrfField() 
inicio.php
# 54
Mapeo de componentes del sistema 
Este diagrama asigna los elementos de la interfaz de usuario en home.phpa los archivos lógicos y operaciones de base de datos correspondientes.

Mapeo de lenguaje natural a código















Verificación de configuración 
El home.phpEl archivo incluye un mecanismo de retroalimentación para verificar que los scripts de configuración se ejecutaron correctamente. comprueba si GETparámetros:

success=database_created: Displays "Base de datos creada correctamente" 
inicio.php# 34-35
success=tables_inserted: Displays "Datos insertados correctamente" 
inicio.php# 36-37
error: Muestra el mensaje de error codificado en URL devuelto por el PDOException 
inicio.php# 42-46
Fuentes: 
inicio.php# 15-67
configuración.php# 28-42