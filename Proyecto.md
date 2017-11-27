# Diagrama de Flujo



## Clases

Main (Clase principal)
Menú para llevar a cabo la interacción con el usuario

Util
Conexión del programa con el API de Facebook.


* Métodos

Clase Main
void main(String[] args) Método para la interacción con el usuario.

void askToSaveFile(String fileName, ResponseList<Post> posts, Scanner scan) Método para guardar los posts obtenidos

Util.java

Properties loadConfigFile(String folderName, String fileName: Inicializa las propiedades del archivo fbcmd4j.properties.

void configTokens(String folderName, String fileName, Properties props, Scanner scanner): Obtiene el 'acces_token' para permitir la conexión con Facebook.

void saveProperties(String folderName, String fileName, Properties props): Generación del archivo de configuración.

Facebook configFacebook(Properties props): Inicializa conexión con Facebook por medio de las propiedades dentro del archivo de configuración.

void printPost(Post p): Imprime la información de un Post.

void postStatus(String msg, Facebook fb): Publicación del estado del usuario en Facebook.

void postLink(String link, Facebook fb): Publicación de link  del usuario en Facebook.

String savePostsToFile(String fileName, List<Post> posts): Guarda la información de los Posts en un archivo txt.


* Variables

Clase Main
Logger logger: Instancia de la clase Log4j2.

String CONFIG_DIR: Carpeta de configuración.

String CONFIG_FILE: Archivo de configuración.

Clase Util

Logger logger: Instancia de la clase de Log4j2.



