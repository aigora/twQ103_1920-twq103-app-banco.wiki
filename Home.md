Welcome to the twQ103_1920-twq103-app-banco wiki!
![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/logo.png)

**1.**	**Introducción:** 

Nuestro proyecto consiste en una aplicación de un banco que contará con múltiples funciones a disposición de todo aquel que cuente con un usuario en nuestra App. 
En un primer momento, el programa ofrece la opción de registro o inicio de sesión. Todos los usuarios se irán guardando en un fichero “clientes.txt”.
Una vez introducido el usuario, el cliente tendrá acceso al resto de funciones del programa. Entre las que están: comprobar el saldo actual, realizar transferencias, pedir un préstamo, cambiar su pin o cerrar sesión.
A continuación, adjuntamos un diagrama que explica el funcionamiento del trabajo. 

![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/DIAGRAMA%20INFOR1.png)

**2.**	**Objetivos:**                                      
* Realizar un registro de los clientes.
* Iniciar sesión de los usuarios.
* Ver el saldo actual.
* Realizar una transferencia a cualquiera de los usuarios de la aplicación.
* Pedir un préstamo al banco.
* Cambiar el PIN.
* Realizar una actualización rápida de cualquier cambio.
* Cerrar sesión si el usuario lo desea.                                                   

**3.**	**Uso de librerías y otros recursos:**

-Hemos usado la librería ` #include <stdlib.h>` para cambiar el color del texto a la hora de ejecutar el programa, dentro del código del programa, en la función main se intorduce `system("color 6")`. Nosotras hemos usado "color 6" ya que queríamos que las letras estuviesen en un tono amarillo, y pegase con el logo. 
Con la misma librería podemos borrar la pantalla escribiendo dentro del main ` system("cls")`.

-Incluimos la librería `#include <Windows.h>` para esperar un subproceso durante un tiempo específico, y escribimos dentro del main `Sleep(3000)`, en este caso hemos puesto 3000, pero este número puede variar dependiendo del tiempo que queramos que espere entre una impresión del programa y otra.

-Utilizamos la librería `#include <string.h>` para comparar cadenas de caracteres con un strcmp, como en el siguiente ejemplo: `Uexistente=strcmp(cuenta[n].usuario, cuenta[j].usuario);`

-Para limpiar el buffer usamos el ` fflush(stdin)` 

**4.**	**Funciones y ficheros:**

En primer lugar, hemos asignado la función `int menu()` para que muestre el menú de opciones en diversas ocasiones sin que ocupe gran espacio en el programa y no sea redundante.
```
int menu(){
	int opcion;
	
	printf("\n");
	printf("\n"); 
    	printf("\n");
    	printf("\n");  
	printf("                                                      Introduzca una opcion\n");
	printf("\n");
	printf("                                                      1.Saldo actual.\n");
	printf("                                                      2.Transferencias.\n");
	printf("                                                      3.Prestamos.\n");
	printf("                                                      4.Cambiar PIN.\n");
	printf("                                                      5.Cerrar sesion.\n");
	fflush(stdin);
	scanf("%i", &opcion);
	return opcion;
}
```
Además, contamos con la función `int Contar(int n)` para introducir un PIN de 4 dígitos y el DNI de 8 dígitos, la cual se encarga de contar el número de caracteres introducidos, que tiene que coincidir con el que le pedimos por pantalla. 
```
int Contar(int n){
	int pin2=0;
	
	while(n>0){
		pin2++;
		n=n/10;
	}
	
	return pin2;
}
```
Por último, nos encontramos con la función `void banner()`, para que aparezca en cada encabezado del programa sin tener que escribirlo en numerosas ocasiones.
```
void banner(){
    printf("\n");
    printf("\n"); 
    printf("\n");
    printf("\n");   
	printf("------------------------------------------------------------------------------------------------------------------------\n");
	printf("                                                      BANABANK\n");	
	printf("------------------------------------------------------------------------------------------------------------------------\n");
	printf("\n");   
	printf("------------------------------------------------------------------------------------------------------------------------\n");

}
```
Con respecto al fichero, creamos un fichero al que nombramos como `clientes.txt` donde se almacenan los datos en filas y columnas. Cada uno de los usuarios cuenta con una linea en el fichero en el que están almacenados los datos de su nombre de usuario, su PIN y la cantidad de dinero que tiene disponible. 
```
Mariafer 1515 695.00
cova 1111 500.00
carlota 2222 700.00
sonia 3333 300.00
raquel 3456 345.89
```
En nuestro programa, el fichero se abre al principio `pfichero = fopen("clientes.txt", "r")`, usamos el siguiente código en el caso de que no exista ningún fichero clientes.txt en nuestro dispositivo.
``` 
	if(pfichero == NULL){
		printf("     No se ha podido abrir el fichero\n");
		return -1;
	} 
```
En caso de seleccionar registro el programa creara un nuevo usuario en el fichero usando un fprintf para crear una nueva linea en el fichero.
`fprintf(pfichero,"%s %d %.2f\n", cuenta[n].usuario, cuenta[n].pin, cuenta[n].dinero)`  
En el caso de haber elegido la opción de inicio de sesión el programa comprobará con un strcmp que los campos introducidos por teclado coinciden con algunos de los usuarios ya creados en la App. 
Más tarde, con cada una de las opciones del menú, los datos del fichero se irán imprimiendo por pantalla o modificando.
En el caso de elegir la opción de saldo actual, el fichero leerá la cantidad de dinero disponible en la cuenta del usuario que anteriormente ha iniciado sesión. `printf("     Su saldo actual es: %f\n", cuenta[n].dinero)` 
En la opción de Transferencias, el programa abrirá el fichero y leerá los nombres de usuario de todos los clientes que están en posesión de una cuenta para que así el usuario que ha iniciado sesión pueda elegir a quién realizar una transferencia.
```
				printf("     Introduzca el nombre de USUARIO al que desea realizar una tranferencia:\n");			
					gets(transferencia);
					for(k=0; k<contador; k++){
						encontradoT=strcmp(transferencia, cuenta[k].usuario);
						if(encontradoT==0)
							break;
					}
```
Además  en esta opción realizara un cambio en el fichero del usuario que está realizando la transferencia y en el usuario seleccionado. `cuenta[n].dinero=cuenta[n].dinero-dineroT`, `cuenta[k].dinero=cuenta[k].dinero+dineroT`
En el caso de seleccionar la opción de préstamo, la columna de saldo del usuario cambiará de la siguiente manera. `cuenta[n].dinero += dinerosum`
En la opción de cambio de PIN la columna de PIN del usuario se verá alterada por el nuevo PIN introducido por pantalla.
`cuenta[n].pin=PinNuevo`
Por último, el usuario puede cerrar sesión y además de finalizar el programa se cerrará el fichero usando `fclose(pfichero)`

**5.**	**Ejemplo del programa:**
* En un primer momento, el programa tiene dos opciones, registro de un nuevo usuario o iniciar sesión.   
                                                                                       
![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/Images/FOTO1_inicioregistro.PNG)

-Registro de usuario: el programa irá imprimiendo una serie de campos, que deberán ser rellenados para que el programa continue con el registro. Los campos serán los siguientes: nombre de usuario, nombre, apellidos, DNI y un PIN. Cada vez que uno de los campos no sea introducido correctamente el propio programa repetirá el proceso de dicho campo hasta que este sea introducido como se pide.
También se le pedirá al usuario que introduzca el saldo que quiere tener disponible en la App.
Una vez finalizado el registro, los datos de nombre de usuario, PIN y saldo serán introducidos en el fichero “clientes.txt”.

![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/Images/FOTO2_registro.PNG)

En el fichero se irán guardando de la siguiente manera:

![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/Images/FOTO8_ficheroinicial.png)

-Inicio de sesión: el programa pedirá los campos de nombre de usuario y el PIN, mas adelante comprobará si los datos introducidos por teclado coinciden con alguna de las líneas de nuestro fichero “clientes.txt”. En el caso de coincidir aparecerá un banner de bienvenida; de lo contrario, si la entrada por teclado no coincide con ninguna de las filas del fichero repetirá el proceso de inicio de sesión un máximo de tres veces. Después de los tres intentos volverá a la opción de elegir Registro o Inicio de sesión.

![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/Images/FOTO3_inicio.PNG)

![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/Images/FOTO4_bienvenida.PNG)

* En segundo lugar se imprimirá el menú de opciones, el cual consta de 5 opciones como se muestra a continuación:

![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/Images/FOTO5_menu.PNG)

-En el caso que el usuario elija la primera opción, le saldrá por pantalla su saldo actual; a continuación, le vuelve a llevar al menú de opciones por si desea realizar otra operación. 

![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/Images/FOTO6_menusaldo.PNG)

-Si elige realizar una transferencia, le aparecerá por pantalla los diferentes usuarios a los que puede realizar dicha la transferencia. Estos usuarios han sido previamente introducidos en el fichero clientes.txt. Una vez introducido el usuario receptor, deberá decir la cantidad de dinero que desea ingresarle, esta transferencia se realizará con éxito siempre y cuando el usuario disponga en su cuenta dicha cantidad; en el caso de no tenerlo, podrá introducir una cantidad nueva. Al realizar la transferencia le aparecerá un mensaje con su saldo actual.

![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/Images/FOTO9_transferencia.png)

En el fichero se guarda de la siguiente manera:

![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/Images/FOTO10_ficherotransferencia.png)

El usuario tendrá otra vez la opción de seguir realizando más operaciones, como pedir un préstamo al banco o cambiar su número PIN entre otras.

-En caso de elegir la opción 3, el programa le pedirá la cantidad de dinero que desea recibir en su cuenta, saliendo a continuación su saldo actual. Si el usuario quiere comprobarlo solo tendrá que elegir la opción 1, ya que el programa vuelve al menú de opciones.

![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/Images/FOTO11_prestamo.png)

En el fichero se guarda de la siguiente manera:

![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/Images/FOTO12_ficheroprestamo.png)

-Si desea cambiar su PIN, tendrá que elegir la opción 4, donde le pedirá su PIN actual, con un máximo de 3 intentos; si el PIN no es introducido de manera correcta un número de 3 veces, el programa se cerrará. En cambio, si es introducido correctamente, se le pedirá que ponga un nuevo PIN, que lo tendrá que volver a introducir a continuación para comprobar que es ese el que desea tener, y se realizará dicha acción. 

![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/Images/FOTO13_cambioPIN.png)

En el fichero se guarda de la siguiente manera:

![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/Images/FOTO14_ficherocambioPIN.png)

-Si el usuario ya no desea realizar más operaciones, siempre tendrá la opción de cerrar sesión y salir del programa.

![](https://github.com/aigora/twQ103_1920-twq103-app-banco/blob/master/Images/FOTO7_cerrarsesion.PNG)

