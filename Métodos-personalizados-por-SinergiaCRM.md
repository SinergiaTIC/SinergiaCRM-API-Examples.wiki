
Desde SinergiaCRM estamos añadiendo diferentes métodos personalizados, listados a continuación, a la API del CRM. 

Antes de ver los métodos y tal y como comentamos en el apartado de configuración, esto supone tener que indicar la siguiente URL en vez de la que está documentada por SuiteCRM:

    $url = '<INSTANCIA_URL>/TEST/custom/service/v4_1_SticCustom/rest.php';


### get_image

- Obtener la imágen asociada al campo **FIELD** del registro cuyo id = **ID**
- Carpeta de ejemplos: **Ejemplos/GET/get_image.php**

### set_image

- Establece la imágen *test_image.jpg* (existente en la carpeta *assets*) en el campo **FIELD** del registro cuyo id = **ID** del módulo **MODULE**
- Carpeta de ejemplos: **Ejemplos/SET/set_image.php**
