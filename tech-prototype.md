Guía
===============================

General
---------------- 

- Edificios y unidades descritos en la columna de gamedesign.

Waves
---------------- 

- La cadencia de loners baja cuando se acerca el momento de una wave
- 5 segundos antes, aparece trompetita con sonidito, y banner de se acerca wave
- Mientras la wave esta activa, se muestra un banner de "wave" o similar
- Al terminar la wave, la cadencia de loners sigue siendo baja durante un tiempo

Ejércitos
---------------- 

- Entran hasta cierto punto lentamente. Cuando llegan a ese punto, rompen formación los batallones y fijan sus objetivos
- Cada ejercito se setea un target (deberá haber una lista de targets, con la info de si tienen ya army/batallón asignado o no). La puerta del castillo será siempre la primera en asignarse

Terreno
---------------- 

- Castillo pegado a montaña colocado por el juego
- Mapas prefabricados (2), con pequeñas variaciones

Mundo
---------------- 

- Ciclo día y noche
- Ciclo de estaciones: que se pueda definir cuantos días dura cada estación
- De momento, las estaciones no tienen impacto visual

Construcción
---------------- 

- El castillo, los outpost y los barracones generan un área de construcción alrededor suya (un circulo alrededor)
- Si un edificio de ampliación ha sido destruido, se deja de poder construir en esa zona, y los edificios construidos (excepto las puertas) dejan de funcionar
- Los muros se snapean entre si, y las torres se snapean a los extremos de los muros (incluidos los muros con puertas). Si uno de estos buildeables toca con cualquier parte de su collider (trigger) un buildeable ya colocado snapeable, se snapea (para evitar atravesae muros o torres). Buscar una forma general de hacer esto: si un objeto es snapeable, tendra unos snap points. El objeto que se este colocando, si es snapeable, se snapeara al snap point mas cercano si toca un objeto snapeable ya colocado

Edificios
---------------- 

- Indestructibles: torres y outpost
- Destructibles: castillo (fin del juego), walls (y doors) y barracones
- Cuando un edificio se destruye (walls, barracks), se queda la foundation. Esa foundation se puede clickar y reconstruir el edificio
- Los barracones no pueden recolocarse

Barracones
---------------- 

- Te permiten comprar batallones aliados
- Se especializan en un tipo de unidad (soldier o cavalry), se setea a la hora de construirlo
- Se puede cambiar de tipo, y cuesta dinero (por reentrenarles). Los batallones que tengas asignados a ese barracón, cambian de tipo
- Los barracones se pueden subir de nivel pagando
- El aumento de nivel aumenta el numero de batallones que puedes contratar

Batallones en general
---------------- 

- Meter la opción de que haya un capitán y un numero x de unidades con estandarte

Batallones aliados
---------------- 

- Están asignados exclusivamente a un barracón
- Si hay algún barracón disponible (que no este destruido y que no haya ya un batallón curándose en el) en el mapa, en el menu de batallones, cada batallón tiene una opción de "recuperarse", y al pulsarla van a su barracón a recuperar vida. En un barracón solo puede haber un batallón curándose a la vez
- Si su barracón esta destruido, no estará disponible esa opción
- Suben de nivel matando unidades (igual que las torres). El capitán sube de nivel y el batallón es del nivel del capitán

Unidades enemigas
---------------- 

- Ragdoll al morir

Batallones enemigos
---------------- 

- Si un batallón aliado entra en su radio de detección, van a atacarle para defenderse

Flujo de juego
---------------- 

- Como esta ahora

Guardado
---------------- 

- El guardado guarda la posición y estado de todos los edificios y unidades (aliados y enemigos)
- No hay slots de guardado, solo hay una partida en curso
- Si le das a nueva partida teniendo un guardado, se borra la que hay curso (avisando de antemano para que el jugador decida si quiere hacerlo)
- Al terminar una partida, esa se borra
- La opción de pausa de salir del juego es guardar y salir (guarda el estado actual y sale)
- Opción de guardado automático: si esta activado (lo estará por defecto), guarda el juego cada x tiempo (esto deberá hacerlo en un thread diferente (multi threading))

Galería de mapas
---------------- 

- Al terminar una run (perder), te permite guardar el mapa en la galería de mapas
- Esos mapas puedes visitarlos (sin poder construir ni interactuar, solo mirar)
- De momento, slots infinitos
- Cada slot se puede eliminar
- Molaría meterle un shader de nostalgia 

Sonido
---------------- 

- SFXs en todo el juego, música y sonidos de feedback