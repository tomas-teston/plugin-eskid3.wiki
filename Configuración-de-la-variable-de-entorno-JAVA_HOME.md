Después de haber instalado el JDK de Oracle debemos establecer la variable de entorno JAVA_HOME para asegurarnos de que las tareas se compilan y se despliegan de una forma correcta.

## Acerca de
En el caso de que la dirección de instalación de Java contenga espacios debemos utilizar la forma reducida ya que los valores de las variables de entorno no pueden ir separadas por espacios. Por ejemplo, en el sistema operativo Windows, especifique C:\Probar~1\Java\jdk7.

## Procedimiento
### Windows
1. Hacemos click derecho en equipo y pulsamos en 'propiedades'. Vaya a los valores de sistema avanzados de su sistema.
2. En la pestaña Avanzadas, haga clic en Variables de entorno.
3. En Variables del sistema pulse Nueva.
4. Especifique JAVA_HOME como nombre de la variable y como valor la dirección donde se encuentre el JRE instalado.
5. Pulse Aceptar hasta que todas las ventanas estén cerradas.
6. Para verificar que se ha definido la variable de entorno de sistema JAVA_HOME, abra un terminal del sistema (Botón Windows + r; Teclear CMD y ejecutar) y ejecute el siguiente comando: `SET JAVA_HOME`

### Linux (Unix) - Mac OS
1. En la línea de comandos (Botón Windows + r; Teclear CMD y ejecutar), ejecute el siguiente comando: `vi~/.bash_profile`

2. Para establecer la variable ejecute la siguiente orden en la terminal para indicar la dirección del **java_path** donde se encuentre el JRE instalado.
 1. `export JAVA_HOME=vía de acceso_java`
 2. `export PATH=$JAVA_HOME/bin:$PATH`
3. Guarde y cierre el perfil .bash y ejecute el siguiente comando en el terminal para aplicar los cambios:`source ~/.bash_profile`
4. Para verificar que se ha definido la variable de entorno de sistema JAVA_HOME correctamente abra una nueva terminal y ejecute lo siguiente:`echo $JAVA_HOME`