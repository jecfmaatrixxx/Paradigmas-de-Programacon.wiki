1. Para convertirse en usuario raíz, ejecute el comando su e introduzca la contraseña del superusuario.

1. Cambie al directorio en el que desee efectuar la instalación. Escriba: cd nombre_acceso_ruta_directorio Por ejemplo, para instalar el software en el directorio /usr/java/ , escriba: cd /usr/java

1. Desinstale todas las instalaciones anteriores de los paquetes Java. rpm -e nombre_paquete

1. Instale el paquete. rpm -ivh jre-8u73-linux-x64.rpm 

1. Para actualizar un paquete: rpm -Uvh jre-8u73-linux-x64.rpm 

1. Suprima el archivo .rpm si desea ahorrar espacio en el disco. 

1. Salga del shell de raíz. No es necesario reiniciar.