¿Quieres arrimar el hombro y echar un cable con algun issue que esté abierto? ¿Has detectado un error en la aplicación y quieres resolverlo o simplemente comunicarlo? Aquí esta la guía para ello.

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
1. El proyecto está siendo desarrollado con un IDE (Eclipse Luna) y un compilador (Zulu 8) libres. Hemos colocado en el proyecto la carpeta `.settings/` del IDE para que todos tengamos una misma configuración y que el estilo del código no varíe mucho de un programador a otro, manteniéndolo así relativamente uniforme.
2. Seguir el paso 1 está bien, pero no es necesario ser demasiado estrictos. Si el formato automático del IDE corta una línea y hace que sea mas difícil de leer que antes déjala mejor como estaba.
3. Para asegurarnos de que el proyecto puede atraer a la mayor cantidad de desarrolladores posible hemos decidido escribir el código en inglés, y así gente de todos los paises puede arrimar el hombro.
4. Código limpio y claro vale por dos.
5. El mejor comentario es el propio código ;)

Espero que estos consejos te sean útiles, muchos son de sentido común. ¡Así que ahora sal ahí afuera y ve a comerte el mundo! (y de paso, colabora en nuestro repositorio que así te ganaras el cielo =) )