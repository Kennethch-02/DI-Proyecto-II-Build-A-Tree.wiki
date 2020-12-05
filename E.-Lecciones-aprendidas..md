Lecciones aprendidas, donde se describan los retos enfrentados por el equipo y la
sugerencia de cómo gestionarlos en el futuro
# Optimización del servidor.
* Thread dentro de un while
A pesar de sonar un tanto irónico, surgió un error gracias a esto, se puso un  hilo dentro de un ciclo y gracias a ello al generar un random lo generaba varias veces cuando su finalidad era generarlo una vez por ejecución, esto evidentemente se solucionó tras unos cuantos tropiezos detectar el error y sacar el hilo del ciclo.
* Implementación correcta

`Thread event_s = new Thread(this::Eventos_Secundarios);`

`event_s.start();`

`while (isServerActive()){`

`...`

`}`

* Implementación incorrecta


`event_s.start();`

`while (isServerActive()){`

`Thread event_s = new Thread(this::Eventos_Secundarios);`

`}`

# Manejo de elementos dinámicos.
* Hacer uso de prefabs cuando se requiera cualidades de un objeto en tiempo real.
Este error surgió de la imposibilidad de modificar los objetos de la interfaz, lo cual es necesario par una correcta interacción con el usuario. El error se solucionó con la con la investigación e implementación de los prefabs, los cuales permiten crear, configurar y almacenar un GameObject completo con todos sus componentes, valores de propiedad y elementos secundarios.

* Ejemplo de uso de prefabs


![](https://github.com/AlonsoCh25/Proyecto-II-Build-A-Tree/blob/master/Uso%20sin%20prefabs.png)

# Uso de versiones
* Salvar los cambios realizados para evitar conflictos.
Este error fue uno de los más constantes, sin embargo se aprendió a través de la perdida ya que se realizaban sincronizados o descargas desde github sin tener un respaldo anterior y por esta razón se perdieron horas de trabajo sin oportunidad de recuperarlas, sin embargo este problema se ocasiona por falta de observación y se soluciona manteniendo un cuidado de los archivos suficientemente atento.
 
* Evitar utilizar merge(github) para sincronizar los datos
Antes de descubrir la opción de UnityCollaborator se intentó realizar el trabajo a partir de diferentes branch en guthub y luego realizar el merge correspondiente para unir el trabajo, sin embargo todo el trabajo realizado se cayó al realizar el merge y se debió descartar esa idea, para solucionarlo se investigaron formas de trabajar y así se descubrió la herramienta de UnityCollaborator que solucionó conflictos de choques de archivos y agilizó el trabajo del equipo.

* Presentación inicial de Unity Collaborate

![](https://github.com/AlonsoCh25/Proyecto-II-Build-A-Tree/blob/master/Unity%20Collaborate.png)


# Investigación sobre las herramientas utilizadas
Surgieron errores con el uso de Unity ya que al realizar investigaciones en internet las actualizaciones no eran las mas recientes y surgían choques de algunos comandos y había que realiza una investigación más exhaustiva sobre como solucionar los conflictos a partir de la actualización correspondiente a la utilizada para dicho trabajo. 