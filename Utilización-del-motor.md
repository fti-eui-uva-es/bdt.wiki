# Arquitectura modular
Para el motor del BdT todo son **módulos**, a ser directorios que se encuentra en `app/modules/` y que tienen la siguiente estructura:
- `app/modules/[NOMBRE_MODULO]/class.php`: La clase principal del módulo que debe tener el nombre del mismo y ser estática. Este archivo añade funcionalidades al motor y *es opcional*.
- `app/modules/[NOMBRE_MODULO]/view.php`: Contiene la interfaz gráfica que se mostrará al cargar la URL `http://bdt.com/[NOMBRE_MODULO]/` mediante una petición `GET`. Solo es obligatorio cuando se trate de interfaces gráficas.
- `app/modules/[NOMBRE_MODULO]/post.php`: Se comporta igual que `view.php` pero es cargado en caso de petición `POST`.

# API principal
Los comandos básicos que proporciona el motor son:
- `boolean App::loadModule(string modName)` - Carga un módulo que contenga una clase
- `void App:die()` - Termina la ejecución de la aplicación

# Módulos base
Por defecto, el motor carga los siguientes módulos base con cada ejecución: `DB`, `Session` y `Router`.

## DB
Permite al programador interactuar con la base de datos.
- `mixed DB::query(string mysqlQuery)` - Ejecuta una consulta de MySQL y devuelve el resultado
- `string DB::sanitize(Mixed value, string type="text")` - Sanetiza un valor para prevenir inyección SQL. El parámetro `type` puede ser `number`, `field` o `text`
- `int DB::getLastInsertID()` - Devuelve el último ID autogenerado por la conexión con MySQL

## Session
Contiene los datos del usuario y del dispositivo desde el cual se ha conectado.
- `array Session::$user` - Contiene los datos de la cuenta del usuario, si no ha iniciado sesión toma el valor de `NULL`
- `array Session::$device` - Contiene los datos del dispositivo desde el que se conecta el usuario
- `boolean Session::$isLogged` - Almacena el estado de inicio de sesión

## Router
Gestiona la carga de vistas (interfaces gráficas y respuestas al cliente).
- `string Router::getParam(string field, string type="PATH")` - Obtiene un parámetro de tipo `GET`, `POST` o `PATH` (la URL) y lo devuelve sanetizado para evitar ataques de XSS