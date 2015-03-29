La interfaz gráfica (GUI) de MazeSolver te permite crear laberintos, agentes y muchas cosas más.  

## GUI

![Principal](http://banot.etsii.ull.es/alu4453/MazeSolver/ima/GUI-Principal.png)

En esta captura de pantalla se puede ver la GUI de MazeSolver, en la barra de menu superior se puede ver los menu de ``File``, ``Maze``, ``Agent``, ``Help`` y ``Language``. Los tres primeros menus citados serán explicados en las siguientes capturas.

#### Help
En este menu podrémos acceder a una breve descripción de la Licencia de MazeSolver.

#### Language
En este menu, podemos seleccionar los distintios idiomas a los que esta traducido MazeSolver, en estos momentos (``V1.0``) nos estan llegando algunas traducciones de diferentes personas de la comunidad por lo que tenemos inglés, español, alemán y ruso.

Una ves le des click a un idioma, toda la interfaz cambiará de idioma excepto los mensajes de log ya que de haber alguno fue de una simunación anterior donde tenias otro idioma.

## GUI - Maze

![CreateMaze](http://banot.etsii.ull.es/alu4453/MazeSolver/ima/GUI-CreateMaze.png)

#### File
Para crear laberintos, disponemos de diferentes algoritmos además de la posibilidad de recrear laberintos no perfectos (con algún ciclo o con alguna pared de más). Para hacer esto debeis ir al menu ``File`` -> ``New Maze`` y os saldrá lo que veis en la captura anterior, una vez configureis vuestro laberinto y se creará. Recuerda que tenemos puesto que como máximo los laberintos sean de 100x100 ya que el objetivo de este programa es simular agentes de forma de que una persona pueda verlo y con un laberinto de mas de 100x100 es demasiado grande.

#### Maze
Una vez creado el laberinto, se creara un entorno con dicho laberinto, los laberintos se pueden guardar en ficheros y pueden ser cargados desde ficheros. Todo esto se puede hacer en el menu de Maze con las opciones de ``Copy Maze`` y ``Change Maze``

## GUI - Agentes

![CreateAgent](http://banot.etsii.ull.es/alu4453/MazeSolver/ima/GUI-CreateAgent.png)

En el menu de ``Agents`` puedes crear diferentes agentes para resolver el laberinto. Cada agente tiene su propio menu de configuración dependiendo del paradigma de agente que implemente. La configuración puedes cambiarla una vez creado o cuando lo creas.

Además puedes cargar agentes desde un fichero al igual que guardar los agentes en ficheros.

``Nota:``Los agentes despues de ser añadidos a cada laberinto puedes moverlo arrastrandolos con el ratón.

## GUI - Simulación

![Statistics](http://banot.etsii.ull.es/alu4453/MazeSolver/ima/GUI-Statistics.png)

Una ves hayas creado un laberinto y un agente o varios de cada al simulador puedes darle al boton ``Run``  y ver como cada uno de los agentes se mueven siguiendo sus diferentes algoritmos y configuraciones o ``step`` y ejecutar paso a paso.

Las simulaciones pueden ser pausadas, detenidas y despues ser reaunudadas.

Cuando termine la simulación saldran en la parte de ``Log`` información sobre la simulación.