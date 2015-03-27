# Tutorial de creación de agentes #
Para crear agentes MazeSolver dispone de una clase base que indica la estructura que uno de estos debe poseer para ser utilizable por la aplicación. Aunque se trata de un proceso muy sencillo, vamos a realizarlo paso a paso para ahorrar tiempo a todos los interesados en desarrollar nuevos algoritmos de búsqueda para MazeSolver.

Utilizaremos como ejemplo el agente de [escalada](https://en.wikibooks.org/wiki/Artificial_Intelligence/Search/Iterative_Improvement/Hill_Climbing). Se trata de un agente muy simple, pero al mismo tiempo utiliza la mayor parte de las características que suelen definir a los agentes: Decisión basada en el estado actual, memoria sobre estados anteriores y medida heurística del coste de celdas adyacentes.

## 1. Creación de la clase ##
Todos los agentes deben derivar de la clase `Agent` directa o indirectamente para poder utilizarse, por lo que para empezar debemos crear un fichero `HillClimbAgent.java` en `src/es/ull/mazesolver/agent/` que derive de dicha clase. Sin embargo, como el agente que queremos crear es heurístico (utiliza medidas aproximadas de la distancia de cada celda hasta la salida) podemos utilizar como base la clase [HeuristicAgent](https://github.com/MazeSolver/MazeSolver/blob/master/src/es/ull/mazesolver/agent/HeuristicAgent.java). Sólo con esto ya evitamos tener que explícitamente gestionar el objeto medidor de distancias y también obtenemos una plantilla gráfica para que el usuario pueda hacer la selección de este algoritmo de medición de distancias.

La plantilla general que tendríamos que rellenar para crear un agente sería la siguiente:

```java
public class HillClimbAgent extends HeuristicAgent {
  public TestAgent (Environment env) {
    super(env);
  }

  @Override
  public String getAlgorithmName () {

  }

  @Override
  public Direction getNextMovement () {

  }

  @Override
  public void resetMemory () {

  }

  @Override
  public AgentConfigurationPanel getConfigurationPanel () {

  }

  @Override
  public Object clone () {

  }
}
```
Un detalle que se debe tener en cuenta es que se espera de todos los agentes que proporcionen un constructor que reciba un solo parámetro del tipo `Environment`, que es el que será utilizado para crear nuevas instancias del agente cuando el usuario lo indique. Si no se tiene un constructor con esa forma, el momento en el que el usuario intente crear un agente de dicha clase se lanzará una excepción que inhabilitará la aplicación.

Antes de comenzar a implementar es recomendable consultar qué debe hacer cada uno de estos métodos en la [documentación de la API](http://mazesolver.github.io/MazeSolver/es/ull/mazesolver/agent/Agent.html).

## 2. Implementación del agente ##

Una vez tenemos la plantilla del agente creada vamos a proceder a implementar los métodos que heredamos de `Agent`. Para empezar vamos a implementar `getAlgorithmName()`, puesto que es el más sencillo. Este método no requiere de explicación, así que vamos directamente al código.

```java
@Override
public String getAlgorithmName () {
  return "Hill Climbing";
}
```

Antes de proseguir con la implementación debemos explicar las características específicas que queremos que tenga el agente. En principio el algoritmo hill climbing original no tiene ninguna memoria, se trataría de un agente reactivo. Sin embargo, vamos a hacerlo un poco más sofisticado: Añadiremos al agente la posibilidad de hacer backtracking para que no se quede encerrado en algún pasillo sin salida dentro del laberinto, y así garantizamos que siempre encuentra la salida. Para ello vamos a añadir una [pila](https://es.wikipedia.org/wiki/Pila_%28inform%C3%A1tica%29) a la que se añadirán los movimientos del agente. Cuando éste no tenga ningún movimiento posible que realizar y esté en la salida, tomará el último movimiento realizado (el que estará en el top de la pila) y lo invertirá, volviendo así atrás por donde vino.

Entonces vemos que hay dos elementos de información que el agente debería almacenar: La pila de movimientos y qué posiciones en el laberinto ya han sido visitadas por el agente. Agregamos campos en la clase para reflejar esta necesidad de información.

```java
public class HillClimbAgent extends HeuristicAgent {
  private transient Stack <Direction> m_stack;
  private transient boolean [][] m_visited;

  // ...
}
```

Los agentes deben ser serializables para que el usuario pueda guardarlos y cargarlos desde ficheros, pero por otro lado no estamos interesados en que se almacene en un fichero el estado del agente, sino sus características inherentes. Por eso marcamos los campos recién añadidos como `transient`. Como va a ser serializable debemos también generar un `serialVersionUID` único, para lo cual podemos confiar en nuestro IDE de preferencia.

```java
public class HillClimbAgent extends HeuristicAgent {
  private static final long serialVersionUID = /*...*/L;

  private transient Stack <Direction> m_stack;
  private transient boolean [][] m_visited;

  // ...
}
```

Además de esto hay que implementar el método `readObject()`, porque cuando el agente es leído desde un fichero se deben inicializar los campos marcados como `transient` igual que se haría en el constructor. Como la inicialización del agente en este caso es simple, ponemos un código similar en el constructor y en el método de lectura del objeto serializado, pero en caso de que fuera algo más complejo tal vez sería más conveniente crear un método de inicialización que se llamara desde el constructor y desde `readObject()`.

```java
public HillClimbAgent (Environment env) {
  super(env);
  m_stack = new Stack<Direction>();
}

private void readObject (ObjectInputStream input) throws ClassNotFoundException, IOException {
  input.defaultReadObject();
  m_stack = new Stack<Direction>();
}
```

Por otro lado hay que saber que los agentes tienen que ser clonables, porque esta característica es utilizada para crear múltiples instancias de un agente con la misma configuración desde la interfaz de usuario. Esta operación no copia el estado del agente, por lo que la implementación es sencilla.

```java
@Override
public Object clone () {
  HillClimbAgent ag = new HillClimbAgent(m_env);
  ag.setDistanceCalculator(m_dist);
  return ag;
}
```

Si has prestado atención a lo que estamos haciendo tal vez te hayas preguntado "¿Por qué no inicializa la matriz de celdas visitadas?". La respuesta es sencilla: Vamos a reescribir el método `Agent.setEnvironment()` para que inicialice esa matriz, porque tanto cuando se crea el agente como cuando se cambia de entorno ese método es llamado, y de todas maneras no queremos mantener el estado de visitas del entorno anterior.

```java
@Override
public void setEnvironment (Environment env) {
  super.setEnvironment(env);

  Maze maze = env.getMaze();
  m_visited = new boolean[maze.getHeight()][maze.getWidth()];
}
```

El método `resetMemory()` es el que se utiliza para dejar al agente en su estado inicial, como en el momento previo a comenzar una simulación. En este caso sabemos que los elementos de memoria de los que disponemos son la pila con los movimientos realizados y la matriz de celdas visitadas. Simplemente vaciando la pila y marcando todas las celdas como no visitadas conseguimos el efecto deseado.

```java
@Override
public void resetMemory () {
  m_stack.clear();
  for (int i = 0; i < m_visited.length; i++)
    for (int j = 0; j < m_visited[i].length; j++)
      m_visited[i][j] = false;
}
```

Ahora tenemos que pensar en qué pasará si el usuario cambia la posición del agente en tiempo de ejecución o mientras la simulación está pausada. En ese caso sabemos que debemos dejar la memoria en su estado inicial, porque de otro modo el comportamiento del agente sería erróneo. Para eso podemos sobreescribir el método `Agent.setPosition()`.

```java
@Override
public void setPosition (Point pos) {
  super.setPosition(pos);
  resetMemory();
};
```

Antes de implementar el método `getNextMovement()`, que es el que definirá la inteligencia del agente, vamos primero a resolver el problema de rellenar la pila de movimietos y actualizar la matriz de celdas visitadas a medida que el agente se va moviendo. Una primera aproximación podría ser añadir cada movimiento justo en el momento en el que se decide hacia dónde se va a mover el agente (en `getNextMovement()`), pero hay un problema con esto. Cuando se consulta a un agente hacia dónde quiere realizar el siguiente movimiento no se está garantizando que seguidamente se vaya a realizar el movimiento en esa dirección, aunque generalmente sí es así. Esto es porque el hecho de que un agente pueda tener una lógica errónea e intentar atravesar las paredes o que no tenga en cuenta a los demás agentes no puede hacer que el agente haga trampas o atraviese a los demás agentes en el entorno.

Para esto, existe el método `Agent.doMovement()` y que es sólo llamado cuando el movimiento es aceptado. Una nota a tener en cuenta es la diferencia entre `setPosition()` y `doMovement()`: El primer método se utiliza para indicar el posicionamiento global del agente, por ejemplo por el usuario, por código, etc. y el segundo método es llamado como consecuencia de la ejecución de la simulación y sólo especifica movimientos relativos.

```java
@Override
public void doMovement (Direction dir) {
  m_visited[m_pos.y][m_pos.x] = true;
  m_stack.push(dir);

  super.doMovement(dir);
}
```

Ahora bien, aunque esto pueda parecer correcto tal cual está, resulta que no es así. El problema es que cuando hagamos backtracking, los movimientos de vuelta atrás se almacenarán también en la pila, dejando al agente ciclado alternando dos posiciones. Para resolver este sencillo problema añadimos un flag que nos avisa de que estamos haciendo backtracking para no añadir el movimiento a la pila. Si estábamos haciendo backtracking desactivamos el flag de nuevo para que se vuelva a decidir en la siguiente iteración si se sigue retrocediendo o no.

También evitamos cualquier acción si el agente no se movió en la iteración, porque la existencia de Direction.NONE en la pila de movimientos no tendría ningún sentido, al igual que tampoco lo tendría cancelar el backtracking sin haber vuelto atrás.

```java
public class HillClimbAgent extends HeuristicAgent {
  private transient boolean m_backtracking;

  // ...

  @Override
  public void doMovement (Direction dir) {
    Point prev = m_pos;
    m_visited[m_pos.y][m_pos.x] = true;
    super.doMovement(dir);

    if (!prev.equals(m_pos)) {
      if (!m_backtracking)
        m_stack.push(dir);
      else
        m_backtracking = false;
    }
  }
}
```

Ya estamos casi terminando la implementación del agente, solamente nos falta lo que es la decisión del siguiente movimiento. En este caso el algoritmo es muy sencillo, tan sólo selecciona la celda adyacente accesible no visitada que tenga un valor heurístico (distancia a la salida) menor. En caso de que todas las celdas adyacentes estén visitadas o estén bloqueadas por una pared, hace backtracking. Al final este comportamiento resulta en un recorrido en profundidad por el laberinto, pero seleccionando cada vez la celda con menor distancia a la salida en lugar de hacer una selección sistemática.

```java
@Override
public Direction getNextMovement () {
  Direction dir = selectDirection();

  if (dir == Direction.NONE && !m_stack.empty()) {
    Direction head = m_stack.peek().getOpposite();
    if (m_env.movementAllowed(m_pos, head)) {
      m_backtracking = true;
      dir = m_stack.pop().getOpposite();
    }
  }

  return dir;
}

// Elige la dirección que le lleva a la celda más cercana no visitada que no tiene una pared delante
// Cuando no la hay, devuelve Direction.NONE
private Direction selectDirection () {
  Point exit = m_env.getMaze().getExit();
  TreeMap <Direction, Double> costs = new TreeMap <Direction, Double>();
  for (int i = 0; i < Direction.MAX_DIRECTIONS; i++) {
    Direction dir = Direction.fromIndex(i);
    Point pos = dir.movePoint(m_pos);
    if (pos.equals(exit))
      return dir;
    if (look(dir) == MazeCell.Vision.EMPTY && !m_visited[pos.y][pos.x])
      costs.put(dir, m_dist.distance(pos, exit));
  }

  Direction closest = Direction.NONE;
  double closest_val = Double.MAX_VALUE;
  for (Entry <Direction, Double> entry: costs.entrySet()) {
    if (entry.getValue() < closest_val) {
      closest_val = entry.getValue();
      closest = entry.getKey();
    }
  }
  return closest;
}
```

Hemos separado la lógica de evaluación de las celdas adyacentes de la lógica de backtracking para que el código sea más claro, aunque la implementación de `selectDirection()` no es ni mucho menos óptima. Considéralo tu primera oportunidad de desarrollo en MazeSolver :wink:.

La comprobación `m_env.movementAllowed(m_pos, head)` en `getNextMovement()` aunque pueda parecer redundante (tiene que estar permitido el movimiento hacia atrás porque vengo de ahí, ¿no?) en realidad no lo es por un sencillo motivo: Es un entorno multiagente, así que en cualquier momento se puede cruzar otro agente y obligarte a mantener la posición durante una o varias iteraciones. En el resto de métodos no teníamos en cuenta esta posibilidad, simplemente porque el gestor de la simulación va a impedir el movimiento de los agentes que intentan colisionar con otros agentes. En este caso tenemos que hacer la comprobación para no activar el backtracking por error antes de intentar el movimiento, lo que causaría que la pila quedara en un estado inconsistente.

En este punto lo único que falta es la interfaz gráfica que utilizaremos para configurar nuestro recién creado agente. Recuerda que uno de los puntos en los que más hincapié se hizo en el diseño de MazeSolver fue en permitir la máxima flexibilidad de configuración al usuario. Para este fin cada agente debe implementar el método `getConfigurationPanel()` que, como su propio nombre indica, debe proporcionar un panel de configuración. Pero no te preocupes, ¿recuerdas que heredamos de `HeuristicAgent`? Pues además de proporcionarnos gratis la gestión del calculador de distancias nos da también un panel para configurar este atributo y, como nuestra clase no tiene ningún otro parámetro configurable, sólo tenemos que colocar ese panel en la raíz que se nos proporciona y ya está, GUI terminada.

```java
@Override
public AgentConfigurationPanel getConfigurationPanel () {
  return new AgentConfigurationPanel() {
    private static final long serialVersionUID = 1L;
    private DistanceConfigurationPanel distance;

    @Override
    protected void createGUI (JPanel root) {
      distance = new DistanceConfigurationPanel();

      root.setLayout(new BorderLayout());
      root.setBorder(BorderFactory.createEmptyBorder(5, 5, 5, 5));
      root.add(distance, BorderLayout.NORTH);
    }

    @Override
    protected void cancel () {}

    @Override
    protected boolean accept () {
      setDistanceCalculator(DistanceCalculator.fromType(distance.getSelectedType()));
      return true;
    }

    @Override
    public void translate () {
      super.translate();
      distance.translate();
    }
  };
}
```

Creamos una instancia del panel de selección de distancias, la colocamos en el centro del panel central de la interfaz con unos bordes y ya tenemos una interfaz de configuración. Los métodos `accept()` y `cancel()` son llamados cuando el usuario pulsa los botones "Aceptar" o "Cancelar", respectivamente, y en ellos se deben ejecutar las acciones pertinentes de acuerdo a la [documentación de la clase](https://mazesolver.github.io/MazeSolver/es/ull/mazesolver/gui/AgentConfigurationPanel.html).

Implementamos el método `translate()` también para que al cambiar el idioma de la aplicación mientras se tiene el panel de configuración abierto éste se actualice sobre la marcha. Si la interfaz de configuración contuviera más controles y texto que el que obtenemos por defecto en el método `translate()` haríamos la actualización de los textos, además de la llamada a la superclase.

## 3. Adición al menú de agentes ##
Ya tenemos nuestro nuevo agente completamente implementado, pero... ¿Cómo hago que esté disponible en el menú de selección? Para esto simplemente debes ir a [AgentSelectorDialog.java](https://github.com/MazeSolver/MazeSolver/blob/master/src/es/ull/mazesolver/gui/AgentSelectorDialog.java) y añadir junto al resto de agentes la siguiente línea:

```java
ALGORITHMS.put("Hill Climbing", HillClimbAgent.class);
```

Estamos trabajando en una solución más modular a este problema, si tienes una idea mejor que esta [abre un issue](https://github.com/MazeSolver/MazeSolver/issues/new) y si soluciona el problema trabajaremos en implementarla. Y si te animas puedes probar tú mismo, te ayudamos en lo que quieras :wink:.

Happy coding!
