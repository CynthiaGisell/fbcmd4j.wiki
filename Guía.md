* **_Configuración_**
En el archivo fbcmd4j.properties se puede cambiar la configuración de la conexión al API de Facebook

oauth.appId : ID de la aplicación (generada por Facebook.)

oauth.appSecret Clave secreta de la aplicación

oauth.permissions: Permisos para que la aplicación acceda a la información pn

oauth.accessToken Token de acceso del usuario.

* **_Ejecución del Programa_**

1. Clonar el repositorio en Eclipse 
https://github.com/CynthiaGisell/fbcmd4j/ 

Importar a Eclipse
 1. Dar clic en File -> Import -> Existing Projects into Workspace.

2. Seleccionar la carpeta 

3. Correr el programa para verificar la salida del resultado esperado

4. Crear el archivo JAR

* **_Crear un archivo JAR_**
1. Después de haber ejecutado el programa sin errores de compilación, dar clic en la pestaña File y exportar el archivo.

2. Seleccionar Runnable JAR File 

3. Seleccionar la aplicación correspondiente

4. Extraer las librerías generadas 

5. Correr el programa en la terminal (cmd) y verificar que funcione el JAR

Abrir la carpeta bin.

Abrir la terminal (ejecutar como administrador en Windows).

Navegar a la carpeta fbcmd4j/bin donde se encuentra el archivo fbcmd4j.jar.

Ejecutar el comando java -jar fbcmd4j.jar

