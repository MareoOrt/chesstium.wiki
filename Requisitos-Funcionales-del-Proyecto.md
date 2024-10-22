### 1. Tablero y Piezas

- **RF01: Tablero de ajedrez visible en pantalla**
El sistema mostrará un tablero de 8x8 casillas, con colores alternados entre blanco y negras.
- **RF02: Piezas en su posición inicial**
Al empezar el juego, las piezas deben estar colocadas correctamente en sus posiciones tradicionales.
- **RF03: Actualización del tablero en tiempo real**
Cada vez que un jugador realice un movimiento, el tablero debe reflejar el cambio de posición al instante.
- **RF04: Diferenciación entre las piezas de ambos jugadores**
Las piezas del jugador con blancas y las del jugador con negras.

### 2. Interacción con las Piezas

- **RF05: Movimientos según las reglas del ajedrez**
El sistema permitirá que los jugadores muevan las piezas de acuerdo a las reglas estándar (por ejemplo, los caballos deben moverse en "L", los peones avanzan hacia adelante, etc.).
- **RF06: Validación de movimientos**
Los movimientos que los jugadores realicen serán verificados por el sistema. Si una pieza intenta moverse a una casilla no válida según las reglas, el sistema no lo permitirá.
- **RF07: Detección de jaque y jaque mate**
Después de cada movimiento, el sistema comprobará si alguna de las piezas pone al rey en jaque o si la partida ha llegado a un jaque mate.
- **RF08: Captura de piezas**
Si un jugador mueve su pieza a una casilla ocupada por una pieza enemiga, el sistema permitirá la captura de esa pieza, eliminándola del tablero.
- **RF09: Control de turnos**
Los jugadores alternarán turnos, y no se podrá mover una pieza fuera del turno correspondiente.

### 3. Partida

- **RF10: Iniciar nueva partida**
El sistema debe permitir comenzar una nueva partida con las piezas en sus posiciones iniciales.
- **RF11: Rendirse**
Un jugador tendrá la opción de rendirse durante su turno, lo que dará la victoria automática al oponente.
- **RF12: Ofrecer empate**
Los jugadores podrán proponer un empate en cualquier momento de la partida. El empate se hará efectivo si ambos jugadores lo aceptan.
- **RF13: Finalización de la partida**
El sistema debe ser capaz de detectar el final de la partida, ya sea por jaque mate, empate, rendición.

### 4. Modo Multijugador

- **RF14: Partida entre dos jugadores (local)**
El sistema permitirá que dos jugadores jueguen en el mismo dispositivo, alternando turnos entre blancas y negras.
- **RF15: Partida en línea (opcional)**
De manera opcional, los jugadores podrán conectarse desde diferentes dispositivos y jugar en tiempo real a través de internet.
- **RF16: Guardado de partidas (opcional)**
Los jugadores podrán guardar una partida para continuarla más tarde, o almacenar las partidas finalizadas para revisarlas posteriormente.

### 5. Interfaz de Usuario (UI)

- **RF17: Movimientos de piezas mediante interfaz gráfica**
Los jugadores podrán seleccionar y mover las piezas usando el ratón o tocando la pantalla en dispositivos móviles, arrastrándolas hasta su nueva posición.
- **RF18: Historial de movimientos**
El sistema mostrará un registro de todos los movimientos realizados durante la partida en un área lateral, usando notación estándar de ajedrez (por ejemplo, e4, Nf3, etc.).
- **RF19: Notificaciones de estado**
Los jugadores recibirán notificaciones cuando estén en jaque, jaque mate, o si realizan un movimiento inválido.

### 6. Acceso y Configuración

- **RF20: Selección de color**
Antes de empezar, los jugadores podrán elegir si desean jugar con blancas, negras o al azar, y siempre y cuando se realice una partida en local.
- **RF21: Selección de tiempo de juego (opcional)**
Si lo desean, los jugadores podrán establecer un límite de tiempo para la partida, como un reloj de ajedrez, y el sistema mostrará el tiempo restante para cada jugador.
- **RF22: Ajustes de juego**
Habrá un menú de opciones donde los jugadores podrán personalizar diferentes aspectos, como el sonido, los efectos visuales o el tamaño del tablero.

### 7. Inteligencia Artificial (opcional)

- **RF23: Jugar contra la IA**
Los jugadores podrán enfrentarse a una inteligencia artificial que seguirá las reglas del ajedrez para sus movimientos.
- **RF24: Niveles de dificultad de la IA**
El nivel de dificultad de la IA será configurable, permitiendo que el jugador ajuste el reto, desde un oponente más simple hasta uno más avanzado.

### 8. Reglas cuánticas

- **RF25: Leyes cuánticas**
    
    Las leyes cuánticas serán aplicadas con base en como están explicadas [[aquí](https://www.notion.so/Reglas-Cu-nticas-125154e7359e801daaaaea8c1ad7e862?pvs=21)](https://www.notion.so/Reglas-Cu-nticas-125154e7359e801daaaaea8c1ad7e862?pvs=21).
