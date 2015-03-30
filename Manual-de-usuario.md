La interfaz gráfica (GUI) de MazeSolver te permite crear laberintos, agentes, manipular simulaciones, cargar y guardar datos en ficheros y muchas cosas más.  

## GUI
![Principal](http://banot.etsii.ull.es/alu4453/MazeSolver/ima/GUI-Principal.png)

En esta captura de pantalla se puede ver la GUI de MazeSolver. En la barra de menú superior se sitúan los menús de ``File``, ``Maze``, ``Agent``, ``Help`` y ``Language``, los cuales explicaremos por separado.

### Help
En este menú podremos acceder a una breve descripción de la licencia de MazeSolver.

### Language
En este menú podemos seleccionar los distintios idiomas a los que está traducido MazeSolver, en estos momentos nos están llegando algunas traducciones de diferentes personas de la comunidad y tenemos inglés, español, alemán y ruso. Una vez optimicemos su funcionamiento y determinemos que los idiomas disponibles son suficientes lanzaremos la versión 1.1; por el momento el menú está sólo disponible en el repositorio, la versión 1.0 no dispone del mismo.

Una vez le des click a un idioma, toda la interfaz cambiará de idioma excepto los mensajes de log previamente creados, ya que de haber alguno fue de una simulación anterior donde la aplicación tenía otro idioma.

Para localizar fácilmente los algoritmos y agentes sus controles de selección no se traducen y están en todo momento en inglés.

### File
![CreateMaze](http://banot.etsii.ull.es/alu4453/MazeSolver/ima/GUI-CreateMaze.png)

#### New maze
Para crear laberintos, disponemos de diferentes algoritmos además de la posibilidad de crear laberintos perfectos o no perfectos (con algún ciclo o con alguna pared de más). Para hacer esto debéis ir al menú `File > New maze` y os saldrá lo que veis en la captura anterior; una vez configuréis vuestro laberinto, éste se creará.

Tenemos asignado como tamaño máximo de los laberintos 100x100 ya que el objetivo de este programa es simular agentes de forma de que una persona pueda verlo y con un laberinto de más grande que eso la simulación sería demasiado larga.

#### Open maze / Save maze
Estas dos opciones son autoexplicativas, pero sirven para cargar un nuevo entorno en la aplicación o guardar alguno que ya esté cargado en la misma.

### Maze
Una vez creado el laberinto, se creará un entorno con dicho laberinto. La diferencia entre entorno y laberinto es algo que se debe conocer. El laberinto es el conjunto de paredes que lo forman, mientras que un entorno incluye un laberinto y un conjunto de agentes que interactúan entre sí. Varios entornos pueden compartir un mismo laberinto.

#### Copy maze
Esta acción crea un nuevo entorno con el mismo laberinto que el laberinto activo actual. Se debe tener en cuenta que esta operación no es equivalente a guardar el laberinto seleccionado y volver a cargarlo, ya que en ese caso habrían dos entornos con laberintos iguales, pero no el mismo laberinto compartido.

Cuando se tiene el mismo laberinto compartido en varios entornos, en los resultados de las simulaciones aparecerá el agente ganador de cada laberinto además del ganador de cada entorno. Esto permite hacer "carreras" entre agentes, porque se pueden colocar en entornos diferentes y posiciones iguales y medir el número de pasos que utiliza cada uno en alcanzar la salida.

#### Change maze
Esta opción permite cambiar el laberinto asociado al entorno seleccionado, sin crear un nuevo entorno. Para ello se debe especificar un fichero del que cargarlo.

### Agent
![CreateAgent](http://banot.etsii.ull.es/alu4453/MazeSolver/ima/GUI-CreateAgent.png)

En el menu de `Agent` puedes crear diferentes agentes para resolver el laberinto. Cada agente tiene su propio menú de configuración dependiendo del algoritmo que implemente. La configuración puedes realizarla en el momento de crearlo o también seleccionándolo dentro del laberinto y entrando en `Configure agent...`

Los agentes, al igual que los laberintos, se pueden guardar y cargar desde ficheros, para que sea más fácil compartir su configuración con otras personas. Aunque haya agentes para los cuales no tenga mucho sentido guardarlos, también los hay (como en el caso de las reglas de situación-acción) para los que esto es muy importante.

Para configurar los agentes basados en reglas de situación-acción se ha desarrollado un lenguaje específico que permite la definición de las reglas. Por defecto se genera el código que demuestra las posibilidades del lenguaje y que proporciona un comportamiento sencillo a los agentes. Tan sólo echando un vistazo a dicho código y leyendo los comentarios la sintaxis se hace sencilla.

Para el resto de agentes la configuración es bastante simple; destacando en complejidad el agente `Simulated Annealing`, que requiere del conocimiento del algoritmo para poder configurarlo.

`Nota:` Los agentes después de ser añadidos a un laberinto pueden ser movidos arrastrándolos con el ratón.

### Simulación
![Statistics](http://banot.etsii.ull.es/alu4453/MazeSolver/ima/GUI-Statistics.png)

Una vez se haya creado un laberinto y al menos un agente puedes pulsar el botón `Run` y ver cómo cada uno de los agentes se mueven siguiendo sus diferentes algoritmos y configuraciones o `Step` y ejecutar paso a paso.

Las simulaciones pueden ser pausadas, reanudadas y detenidas. Cuando se detiene una simulación, la memoria de los agentes vuelve a su estado original, por lo que se puede comenzar una simulación de nuevo sin que la simulación anterior altere el comportamiento de los agentes.

Cuando termine la simulación aparecerá en el apartado de `Log` su resultado. Estos resultados se pueden guardar en ficheros para su posterior análisis.