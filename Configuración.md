Una vez desplegado en un entorno de ejecución PHP podemos empezar a configurar las variables que nos encontramos al comienzo del fichero **app.php** 

### URL
Podremos conectarnos tanto a la instancia de PRO como a la de TEST. Además, ya que en SinergiaCRM estamos añadiendo métodos API personalizados, la URL se diferencia de la que encontraremos en la documentación oficial de SuiteCRM. 

    `$url = '<INSTANCIA_URL>/TEST/custom/service/v4_1_SticCustom/rest.php';`

### Credenciales
Tendremos que indicar un usuario activo en el CRM y su contraseña

    `$username = '<USUARIO_CRM>';`
    `$password = '<CONTRASEÑA_USUARIO_CRM>';`

### Idioma 
Indicaremos el idioma en el que queremos interactuar con la API del CRM. Por defecto está en español pero podemos indicar cualquiera de los idiomas que tengamos operativos en el CRM: Español (es_ES), Catalán (ca_ES), Gallego (gl_ES) e Inglés(en_us)

    `$language = 'es_ES';` 

### Notificar al salvar
Indica si se enviará un correo, o no, cuando se guarde y asigne un nuevo registro a un usuario. Por defecto está desactivado.  

    `$notifyOnSave = false;`

### Verbose

Indicaremos si queremos mostrar información en pantalla, o no, de las llamadas a los métodos que realicemos: URL de conexión, método API llamado, parámetros del método y respuesta recibida. Por defecto está activado. 

    `$verbose = true;`