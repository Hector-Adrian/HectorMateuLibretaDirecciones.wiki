#Descripción
Este es un programa simple que permite utilizar una libreta de direcciones  (o contactos). Este permite que los usuarios puedan agregar datos desde consola o cargar desde un archivo de texto plano, también permite buscar y encontrar contactos, eliminarlos y mostrar todas las entradas actuales. Este proyecto se desarrolló tanto en inglés como español para que cualquiera tenga comodidad de usarlo.


***

# El proyecto está dividido en 3 paquetes y 7 clases, además de 3 paquetes de prueba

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