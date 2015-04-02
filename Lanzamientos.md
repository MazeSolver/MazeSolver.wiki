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