Scrabble es un juego de mesa en el cual cada jugador intenta ganar más puntos mediante la
construcción de palabras sobre un tablero de 15x15 casillas. Las palabras pueden formarse horizontal
o verticalmente y se pueden cruzar siempre y cuando aparezcan en el diccionario estándar.
El juego se realiza entre 2, 3 o 4 jugadores (en general se juega de a 2), sobre un tablero de 15x15
casillas, en las que cada jugador coloca sus fichas. Cada jugador recibe un número específico de
fichas (o letras) extraídas aleatoriamente. Las letras se encuentran numeradas con su respectivo valor,
obteniéndose por cada palabra formada una puntuación que depende tanto del valor de las letras
empleadas como de la posición de dichas letras dentro del tablero.
En total hay 100 fichas, 98 marcadas con letras y dos en blanco (sin puntos, actúan como comodines
usándose para reemplazar letras). Según su frecuencia de aparición, las letras tienen más o menos
puntos, siempre las de mayor frecuencia valen menos.
La cantidad de fichas por letra y puntaje es:
● 2 fichas en blanco (0 puntos)
● 1 punto: A ×12, E ×12, O ×9, I ×6, S ×6, N ×5, L ×4, R ×5, U ×5, T ×4
● 2 puntos: D ×5, G ×2
● 3 puntos: C ×4, B ×2, M ×2, P ×2
● 4 puntos: H ×2, F ×1, V ×1, Y ×1
● 5 puntos: CH ×1, Q ×1
● 8 puntos: J ×1, LL ×1, Ñ ×1, RR ×1, X ×1
● 10 puntos: Z ×1,
Scrabble es un juego multiplayer y cliente-servidor. El servidor lleva el control de la puntuación de
los jugadores y del estado actual del tablero. El servidor tiene un diccionario de palabras (un
archivo con todas las posibles palabras) para validar que las palabras propuestas por los
jugadores sean correctas.
Se les solicita implementar el juego este juego en C++, en una arquitectura cliente-servidor. A
continuación los detalles.

----------------------------------------------------------------------------------------------------------------
El cliente es una aplicación de escritorio. Muestra una ventana inicial
en la que el jugador puede crear un nuevo juego en el servidor
(especificando cuántas personas pueden jugar) o unirse a un juego
existente. Cuando se crea un nuevo juego, se genera un código de 6
dígitos que se puede compartir con otras personas para que se unan.
Si un jugador trata de unirse a un juego con el máximo de personas,
se muestra un error. Al unirse a un juego, se debe especificar
también el nombre del jugador.
La aplicación cliente tiene un archivo de configuración en el que se
especifica el IP, puerto del servidor y teléfono del experto en
palabras. Más sobre esto adelante.
Una vez que se ha unido al juego, el cliente se conecta al servidor
para obtener las fichas asignadas. El cliente muestra las fichas y la
cuadrícula al usuario. El usuario puede entonces arrastrar fichas
hacia la cuadrícula y presionar el botón scrabble! para jugar su turno.
Cuando se presiona el botón, el servidor valida la palabra propuesta
contra un diccionario de palabras válidas. Si la palabra es válida, se
le conceden los puntos al jugador. Si la palabra no es correcta, el
servidor se lo indica al jugador y le da dos opciones: intentar otra vez
o consultar al experto. Si se consulta al experto, el servidor envía un
SMS al experto para que valide la palabra. El experto puede
responder al SMS aceptando o rechazando la palabra. SI es
aceptada, la palabra se agrega al diccionario y se le da el puntaje al
jugador.
Cada jugada válida de un jugador, actualiza la cuadrícula en el
server, el cual envía la nueva palabra al resto de jugadores para que
la muestren en pantalla.
El jugador que se quede sin letras, gana.
-------------------------------------------------------------------------------------------------------------
