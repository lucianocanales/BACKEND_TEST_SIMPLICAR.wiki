# Back End Test Simplicar

Para poner a funcionar la api debe tener instalado python 3 en su ordenador preferentemente 3.9
se recomienda crear un entorno virtual y cargar el archivo requeriment.txt vía pip
debes correr las migraciones y cargar la base de datos usando el file “data.json”, que se encuentra en la carpeta “fixtures”.
y para que funcione debe crear un archivo .env con lo siguiente:

EMAIL_PORT= # número de puerto del host de email

EMAIL_HOST_USER= # email desde el cual va a mandar el mail para el leads

EMAIL_HOST_PASSWORD= # contraseña del email antes nombrado

SECRET_KEY = ejemplo: #y4r9sy6i8@)-d9tutro82t#$7x@(fegzl2hqy3anl)up^17c^ 

Debe tener un usuario y contraseña para usar la api (puede usar el comando createsuperuser para hacer pruebas)
Advertencia: esta app no esta preparada para poner en producción

## Autenticación
Para obtener el token de autenticación en api/token/ con usuario y contraseña método POST, el token dura 5 min para actualizarlo api/token/refresh/ con el token refresh.
para el uso de la api deberá enviar el token en todas las peticiones

## api/library/<int:pk_library>/
Permite métodos 'GET', 'POST', 'PUT'
* 'GET': Pasando el id de la librería devuelve la librería 
* 'POST': Crea una nueva librería
* 'PUT': Actualiza la librería

## api/ library/<int:pk_library>/books/<int:pk_book>/
Permite método 'GET'
* 'GET': Pasando pk_book devuelve los libres que pertenecen a esa librería

## api/ book/<int:pk>/ 
Permite métodos 'GET', 'POST', 'PUT'
* 'GET': Pasando el id de la libro devuelve la libro 
* 'POST': Crea una nueva libro 
* 'PUT': Actualiza la libro 

## api/ book/search?text=”título de libro”
Permite método 'GET'
* 'GET': Pasando ?text=”título de libro” al final de la url devuelve el libro con ese nombre

## api/ author/<int:pk>/
Permite métodos 'GET', 'POST', 'PUT'
* 'GET': Pasando el id de la autor devuelve la libro 
* 'POST': Crea una nueva autor 
* 'PUT': Actualiza la autor 

## api/ lead/
Permite métodos 'POST'
* 'POST': Crea una nueva lead y le envía email



