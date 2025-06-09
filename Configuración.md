Una vez desplegado en un entorno de ejecución PHP podemos empezar a configurar las variables que nos encontramos al comienzo del fichero **app.php** 

### URL
Podremos conectarnos tanto a la instancia de producción como a la instancia de TEST indicando la carpeta TEST o no en la URL.

- **Instancia de producción:**  $url = '<INSTANCIA_URL>/custom/service/v4_1_SticCustom/rest.php';
- **Instancia de TEST:**  $url = '<INSTANCIA_URL>/**TEST**/custom/service/v4_1_SticCustom/rest.php';

Además, SinergiaCRM ha definido nuevos métodos API. Para disponer de ellos se recomienda usar la siguiente URL: 

- $url = '<INSTANCIA_URL>/TEST/custom/service/v4_1_SticCustom/rest.php';

en vez de la propuesta en a documentación oficial de SuiteCRM:

- $url = '<INSTANCIA_URL>/TEST/service/v4_1/rest.php';

Los métodos añadidos hasta el momento están indicados en esta [página de la wiki](https://github.com/SinergiaTIC/SinergiaCRM-API-Examples/wiki/M%C3%A9todos-personalizados-por-SinergiaCRM)

### Credenciales
Tendremos que indicar un usuario activo en el CRM y su contraseña

    $username = '<USUARIO_CRM>';
    $password = '<CONTRASEÑA_USUARIO_CRM>';

### Idioma 
Indicaremos el idioma en el que queremos interactuar con la API del CRM. Por defecto está en español pero podemos indicar cualquiera de los idiomas que tengamos operativos en el CRM: Español (es_ES), Catalán (ca_ES), Gallego (gl_ES) e Inglés(en_us)

    $language = 'es_ES'; 

### Notificar al salvar
Indica si se enviará un correo, o no, cuando se guarde y asigne un nuevo registro a un usuario. Por defecto está desactivado.  

    $notifyOnSave = false;

### Verbose

Indicaremos si queremos mostrar información en pantalla, o no, de las llamadas a los métodos que realicemos: URL de conexión, método API llamado, parámetros del método y respuesta recibida. Por defecto está activado. 

    $verbose = true;