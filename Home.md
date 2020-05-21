Welcome to the twQ103_1920-twq103-app-banco wiki!
![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/logo.png)
**1.**	**Introducción:** nuestro proyecto consiste en una aplicación de un banco que contara con múltiples funciones a disposición de todo aquel que cuente con un usuario en nuestra App. 
En un primer momento, el programa ofrece la opción de registro o inicio de sesión. Todos los usuarios se irán guardando en un fichero “clientes.txt”.
Una vez introducido el usuario el cliente tendrá acceso al resto de funciones del programa. Entre las que están, comprobar el saldo actual, realizar transferencias, pedir un préstamo, cambiar su pin o cerrar sesión.
A continuación, adjuntamos un diagrama que explica el funcionamiento de nuestro trabajo. 
![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/DIAGRAMA%20INFOR1.png)
**2.**	**Objetivos:**                                                                                                             * Realizar un registro de los clientes.                                                                                  
*  Iniciar sesión de los usuarios.                                                                                                * Ver el saldo actual.                                                                                                                                                             * Realizar una transferencia a cualquiera de los usuarios de la aplicación.                                                                        * Pedir un préstamo al banco.                                                                                               * Cambiar el PIN.                                                                                                         * Realizar una actualización rápida de cualquier cambio.
* Cerrar sesión si el usuario lo desea.                                                   
**3.**	**Ejemplo del programa:**
* En un primer momento, el programa tiene dos opciones, registro de un nuevo usuario o iniciar sesión.                                                                                          
FOTO INICIO O REGISTRO
-Registro de usuario: el programa irá imprimiendo una serie de campos, que deberán ser rellenados para que el programa continue con el registro. Los campos serán los siguientes: nombre de usuario, nombre, apellidos, DNI y un PIN. Cada vez que uno de los campos no sea introducido correctamente el propio programa repetirá el proceso de dicho campo hasta que este sea introducido como se pide.
También se le pedirá al usuario que introduzca el saldo que quiere tener disponible en la App.
Una vez finalizado el registro los datos de nombre de usuario, PIN y saldo serán introducidos en el fichero “clientes.txt”.
FOTO REGISTRO USUARIO.
FOTO CUANTO DINERO QUIERE TENER.
FOTO DE UNA FILA DEL FICHERO(LA DEL USUARIO QUE SE ACABE DE CREAR)
-Inicio de sesión: el programa pedirá los campos de nombre de usuario y PIN y comprobará si los datos introducidos por teclado coinciden con alguna de las líneas de nuestro fichero “clientes.txt”. En el caso de coincidir aparecerá un banner de bienvenida; de lo contrario, si la entrada por teclado no coincide con ninguna de las filas del fichero repetirá el proceso de inicio de sesión un máximo de tres veces. Después de los tres intentos volverá a la opción de elegir Registro o Inicio de sesión.
FOTO INICIO DE SESIÓN(NOMBRE Y PIN)
FOTO BANNER  BIENVENIDOS
* En segundo lugar se imprimirá el menú de opciones
