# Introducción
En esta práctica se desarrolla el juego de Memory utilizando la biblioteca Phaser.js. El juego está diseñado para proporcionar una experiencia interactiva, en la que los jugadores deben emparejar cartas idénticas en un tablero. El juego cuenta con dos modos de juego diferentes, opciones personalizables y la capacidad de guardar y cargar partidas.

# Descripción del diseño del juego
### Modos de juego:

Modo 1: El modo tradicional en el que los jugadores emparejan todas las cartas en el menor tiempo posible.

Modo 2: Un modo progresivo en el que la dificultad aumenta a medida que se avanza de nivel.

### Opciones personalizables:

Número de parejas de cartas.

Nivel de dificultad (fácil, normal, difícil).

### Sistema de puntuaciones:

Los jugadores reciben puntos por completar niveles y se les restan puntos de vida por errores.
Los puntos de vida decrecen con cada error y el juego termina cuando los puntos de vida llegan a cero.

### Guardado y carga de partidas:

Los jugadores pueden guardar su progreso en cualquier momento y continuar desde donde lo dejaron.

### Interfaz de usuario:

La interfaz consta de un menú principal con opciones para iniciar diferentes modos de juego, acceder a las opciones y cargar partidas guardadas.
También tiene pantallas que muestran las cartas y las puntuaciones actuales y un menú de opciones para configurar el juego según las preferencias del jugador.

# Descripción de las partes más relevantes de la implementación

### Estructura del Proyecto
El proyecto está organizado en varios archivos JavaScript y HTML:

* index.html: El punto de entrada del juego con el menú principal.
* game.html: La pantalla donde se juega el juego.
* options.html: La pantalla de opciones para personalizar la configuración del juego.
* styles/: Carpeta que contiene los archivos CSS.
* js/: Carpeta que contiene los archivos JavaScript que implementan la lógica del juego.
### Implementación del Menú Principal
menuScene.js: Define la escena del menú principal, donde se puede elegir entre los diferentes modos de juego, acceder a las opciones y cargar partidas guardadas.
### Implementación del Juego
gameScene.js: Contiene la lógica principal del juego, incluida la gestión de las cartas, la puntuación, la detección de clics, etc.
### Implementación del Menú de Opciones
options.js: Maneja la lógica para configurar las opciones del juego y guardarlas en el almacenamiento local.
# Conclusiones
La implementación con phaser me parece muy interesante porque simplifica mucho el código y es más intuitivo con respecto a las mecánicas y el comportamiento del juego. Me hubiera gustado saber hacer un buen diseño de la interficie para el juego, pero no me ha resultado tan fácil como con los archivos css.