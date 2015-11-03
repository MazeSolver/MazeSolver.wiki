**V1.2.1** [Descargar](http://banot.etsii.ull.es/alu4364/MazeSolver/MazeSolver-v1.2.1.jar)

- Simulaciones:
  * Mejora de la consistencia en el comportamiento de todos los agentes
    (todos los agentes deciden el siguiente movimiento antes de que ninguno
    se mueva en cada iteración)

- General:
  * Traducción de la aplicación al griego
  * Copia de agentes utilizando Ctrl+C y Ctrl+V, y borrado de los mismos
    utilizando Del

******** 

**V1.2** [Descargar](http://banot.etsii.ull.es/alu4364/MazeSolver/MazeSolver-v1.2.jar)

- Agentes:
  * El color de los agentes se puede personalizar, y se almacena al guardarlos en ficheros
  * El nombre de los agentes se puede cambiar
  * Se ha reestructurado el código asociado a los paneles de configuración de los agentes para hacer la reutilización de componentes más sencilla

- Simulaciones:
  * Añadida la opción de "Ejecución rápida"

- Entornos:
  * Reestructuración completa de las distintas opciones de creación de entornos para facilitar la comprensión de la diferencia entre "Entorno" y "Laberinto"
  * El nombre de los entornos puede ser modificado
  * Implementación de un modo de edición manual de laberintos

- General:
  * Reorganización de los menús de la aplicación
  * Adición de enlaces a las páginas web del proyecto
  * Traducción de la aplicación a italiano, esloveno y rumano
  * Mejora general del diseño de clases de la aplicación para hacerla más fácilmente extensible y modificable

******** 

**V1.1** [Descargar](http://banot.etsii.ull.es/alu4453/MazeSolver/MazeSolver-v1.1.jar)

- Menu de Traducción, esto es posible con la librería [C10N](https://github.com/rodionmoiseev/c10n) hecha por [@rodionmoiseev](https://github.com/rodionmoiseev). El usuario puede seleccionar el idioma en el que quiere ver la aplicación.
- Añadida traducción al alemán, hecha por ([@Getshi](https://github.com/Getshi)) [#48](https://github.com/MazeSolver/MazeSolver/pull/48)
- Añadida traducción al ruso, hecha por ([@rodionmoiseev](https://github.com/rodionmoiseev)) [#49](https://github.com/MazeSolver/MazeSolver/pull/49)
- Añadida traducción al francés, hecha por ([@AL3XEY](https://github.com/AL3XEY)) [#50](https://github.com/MazeSolver/MazeSolver/pull/50)
- Separado traducciones de las interfaces con los resourcebundle de java [#47](https://github.com/MazeSolver/MazeSolver/issues/47)

******** 

**V1.0** [Descargar](http://banot.etsii.ull.es/alu4453/MazeSolver/MazeSolver-v1.0.jar)

Esta versión completamente funcional contiene las siguientes funcionalidades:

- Algoritmos de creación de laberintos:
  * Aldous-Broder
  * Hunt and Kill
  * Kruskal
  * Prim
  * Backtracking Recursivo
  * División Recursiva
  * Wilson
  * Laberinto vacío

- Algoritmos de resolución de laberintos (Agentes):
  * A*
  * D* Colaborativo (Mediante sistema de pizarras)
  * Escalada (Hill-Climb)
  * Tablas de percepción-acción
  * Backtracking Recursivo
  * Reglas de situación-acción
  * Recocido simulado (Simulated Annealing)
  * Seguidor de paredes (Wall Follower)

- Algoritmos de medición de distancias:
  * Distancia de Manhattan
  * Distancia Euclídea

- Comunicación mediante sistemas de pizarras
- Comunicación mediante paso de mensajes
- Simulación paso a paso y continua
- Resultados de las simulaciones
- Carreras entre agentes
- Interacción entre agentes en el entorno
- Configuración de los agentes por el usuario en tiempo real
- Guardado y cargado de la configuración de los agentes
- Guardado y cargado de laberintos