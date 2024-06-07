# Descripción
Este es un programa simple que permite utilizar una libreta de direcciones  (o contactos). Este permite que los usuarios puedan agregar datos desde consola o cargar desde un archivo de texto plano, también permite buscar y encontrar contactos, eliminarlos y mostrar todas las entradas actuales. Este proyecto se desarrolló tanto en inglés como español para que cualquiera tenga comodidad de usarlo.


***

## El proyecto está dividido en 3 paquetes y 7 clases, además de 3 paquetes de prueba

## Package address
Compuesto de:

* Menu: Despliega el menú para ejecutar las distintas funciones llamando al AddressBook, este a su vez tiene que ser llamado por la AddressBookApplication.
* AddressBookApplication: Se encarga de ejecutar el programa y presentar la interfaz.

## Package address.data
Compuesto de:

* AddressEntry: Plantilla de los datos necesarios para crear un registro de AddressBook.
* AddressBook: Maneja el ArrayList que contiene las entradas y contiene los métodos esenciales para la ejecución.

## Package tests
En este paquete se encuentran las clases encargadas de realizar las pruebas unitarias con JUnit Jupiter

* AddressEntryTest: Prueba los getters, setters y toString.
* AddressBookTest: Prueba los métodos de manipulación de los datos del ArrayList que conforman la libreta de direcciones.
* MenuTest: Comprueba los métodos para evitar duplicados.

### Aclaración 
Al ejecutar toda la clase AddressBookTest hay un error con los métodos de prueba. 
Pero al ejecutar los métodos por separado, no presentan problemas en su funcionamiento.

Operaciones
Este programa tiene las siguientes operaciones disponibles para el usuario:

* Añadir contacto: Mediante el ingreso de datos por la terminal, crea un nuevo registro para el directorio.
* Cargar archivo: Permite añadir un registro desde un archivo .txt.
* Buscar registros: Ingresar un apellido o el comienzo, muestra al usuario los contactos que encuentre con ese fragmento del apellido.
* Eliminar un registro: Mediante la busqueda por apellido, se puede eliminar por completo.
* Mostrar todos los registros: Muestra todos los registros actuales del directorio.


***
# URL del documento
Usted ya esta aquí pero la url es https://github.com/Hector-Adrian/HectorMateuLibretaDirecciones/wiki/Home/_edit


***
# Diseño UML de las clases
![Clase UML](https://github.com/Hector-Adrian/HectorMateuLibretaDirecciones/assets/163967287/93aa65e5-ff46-4530-b78e-39193ec1ba8b)


***

# Capturas de Pantalla del sistema
Opciones principales del menú:

![image](https://github.com/Hector-Adrian/HectorMateuLibretaDirecciones/assets/163967287/be200597-170f-405f-a40a-279969b06b9e)

(Hay unos simbolos que no cargan, pero al ser decorativos no importa mucho)
D.1) Evidencia 1:
Leer entradas del archivo seguidas de Mostrar listado. El archivo datos debe contener un mínimo de 2 direcciones. Incluir captura de pantalla de salida y también mostrar el contenido correspondiente del archivo de datos

![image](https://github.com/Hector-Adrian/HectorMateuLibretaDirecciones/assets/163967287/8e1df9d0-2111-4669-86fa-8aa637907c82)

![image](https://github.com/Hector-Adrian/HectorMateuLibretaDirecciones/assets/163967287/963124e5-76f3-4ef6-aa63-4356d26961ed)

![image](https://github.com/Hector-Adrian/HectorMateuLibretaDirecciones/assets/163967287/ad98ceb5-41ef-431a-bc1f-7494e300f43f)

D.2) Evidencia 2:
Inmediatamente después de D.1, agregue un nuevo objeto AddressEntry seguido de un mostrar el resultado de un nuevo listado en consola

![image](https://github.com/Hector-Adrian/HectorMateuLibretaDirecciones/assets/163967287/42bd7d47-ee10-4af6-9683-b35b7d91c455)

![image](https://github.com/Hector-Adrian/HectorMateuLibretaDirecciones/assets/163967287/9d155ee6-9f78-4122-a8c7-b399ce3eb75c)


D.3) Evidencia 3:
Inmediatamente después de D.2 hacer una eliminación de una entrada seguida de un mostrar listado
![image](https://github.com/Hector-Adrian/HectorMateuLibretaDirecciones/assets/163967287/55036bce-a4a5-449f-ad29-5f71645cdad1)

![image](https://github.com/Hector-Adrian/HectorMateuLibretaDirecciones/assets/163967287/72b8fc2a-18e8-49b7-ac7c-9a5891f817ef)


D.4) Evidencia 4:
Inmediatamente siguiendo D.3 hago una búsqueda usando una entrada que debería recuperar al menos una entrada. Ahora haga una búsqueda usando una entrada que no debería recuperar ninguna entrada. Coloque capturas de pantalla de cada hallazgo aquí.

![image](https://github.com/Hector-Adrian/HectorMateuLibretaDirecciones/assets/163967287/e3ff73b6-1f2b-4852-ab0f-e79960c6595e)

![image](https://github.com/Hector-Adrian/HectorMateuLibretaDirecciones/assets/163967287/ab693d5c-d082-4d38-a664-b3652442dbd8)

