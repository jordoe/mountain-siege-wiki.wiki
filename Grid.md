# Reacción de los elementos de juego a la grid

## 🗼 Torres y 🏛 Edificios
Todas las torres y edificios hacen snap directo a la grid y se centran en una de sus casillas. 
* Si la casilla está ocupada por un edificio no se pueden colocar. 
* Si la casilla está ocupada por una unidad, la unidad se aparta para poder colocar la torre o edificio.

## 🧱 Muros
Los muros se dividen en dos partes:
* Unión entre muros
* Muro como tal

### Uniones de muros
Son la pieza que podemos colocar sobre el tablero de juego. Se ciñen a la grid igual que las torres. 
<br> <br>
En el caso de querer poner una unión sobre una casilla en la cual ya hay una torre, dicha torre pasará a comportarse a efectos como una unión de muro. Básicamente, la unión se crea pero no activa su modelo 3D.

### Muros
Conectan dos uniones entre sí ignorando la grid.

## 🚪 Puertas
Ignoran la grid. Solo se pueden colocar sobre un muro.

## 🕺 Unidades
La grid solo afecta al punto objetivo hacia el cual avanzan las unidades. 
<br> <br>
¿Que quiere decir esto? 
<br> <br>
Básicamente el pathfinding de las unidades ignora por completo la grid, pero toda unidad al quedarse quieta tiene que hacerlo dentro de una casilla de grid. Esto va a ser usado principalmente por los batallones aliados y por los ejércitos enemigos antes de lanzarse al ataque, ya que en cualquier otro momento las unidades van a estar siempre en movimiento.

