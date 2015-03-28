
¿Quieres arrimar el hombro y echar un cable con algun issue que este abierto? ¿Haz detectado un error en la aplicación y quieres resolverlo o simplemente comunicarlo? Aqui esta la guia para ello.


1. Haz un [fork de MazeSolver](https://github.com/MazeSolver/MazeSolver/fork).
2. Clona el proyecto: `git clone git@github.com:<tu-usuario>/MazeSolver.git`.
3. Abre Eclipse.
4. Entra en `File > Import`...
5. Bajo el desplegable "General" elige "Existing Projects into Workspace" y pulsa "Next".
6. Pulsa el botón "Browse..." y selecciona el directorio "MazeSolver" creado al clonar el proyecto.
7. Aparecerá el proyecto en la lista "Projects". Selecciónalo si no lo está por defecto y pulsa "Finish".
8. Una vez MazeSolver aparezca en la lista de proyectos, navega hasta `src > es > ull > mazesolver > gui` y abre "MainWindow.java".
9. Ahora se debería poder ejecutar la aplicación pulsando Ctrl+F11.
10. Colabora en el código, crea agentes, tu imaginación es el límite...
11. Registra los cambios y súbelos a GitHub `git add . && git commit -m "Mi contribución a MazeSolver" && git push origin master`.
12. Haz un pull request y tras revisarla la añadiremos al programa para hacerlo disponible a la comunidad.

####Consejos:
1. El proyecto fue hecho con un IDE libre, el eclipse, y un compilador libre (zulu-8), esto no último no tiene mucha importancia pero lo del eclipse mas o menos si, hemos puesto en el proyecto la carpeta `.settings/` del eclipse para que todos tengamos una misma configuración y que el código no varie mucho de un programador a otro.
2. Seguir el paso primero esta bien, pero no a rajatabla. Si el IDE te corta una una linea y hace que sea mas difícil de leer dejala, no importa.
3. Creemos que es mejor que todos nos entendamos, entonces hemos decidido escribir el código en inglés para que todo el mundo de todos los paises pueda arrimar el hombro.
4. Código limpio y claro vale por dos
5. No te cobran 10€ por cada comentario necesario que no escribes, pero si te cobran 10€ por uno que sobra
6. El mejor comentario es el propio código ;)

Espero que estos consejos te sean útiles, son cosas lógicas que todo el mundo debería seguir. Así que ahora sal ahí afuera y ve a comerte el mundo! (y de paso, colabora en nuestro repositorio que te ganaras el cielo =) )