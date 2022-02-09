
- [Grid](#grid)
  - [Tamaño](#tamaño)
  - [Apariencia](#apariencia)
- [Reacción de los elementos de juego a la grid](#reacción-de-los-elementos-de-juego-a-la-grid)
  - [🗼 Torres y 🏛 Edificios](#-torres-y--edificios)
  - [🧱 Muros](#-muros)
    - [Uniones de muros](#uniones-de-muros)
    - [Muros](#muros)
  - [🚪 Puertas](#-puertas)
  - [🕺 Unidades](#-unidades)

# Grid
Divide el terreno o tablero de juego en una serie de casillas idénticas entre sí.

El borde del tablero tiene un ancho de 2 casillas de grid y no es accesible para el jugador. No puede construir ni mover unidades a esa zona. Está reservada para que los enemigos instanciados tengan un margen de movimiento hasta llegar al límite del mapa jugable.

## Tamaño
Cada casilla mide 5x5 metros, que es lo que ocuparía un escuadrón de 5x5 unidades de infantería (soldados u orcos). 

De esta forma:
| Unidad  | Tamaño (m) | Uds. por casilla | Uds. max por casilla |
| ------- | :--------: | ---------------- | -------------------- |
| Orco    |    1x1     | 9 - (3x3)        | 16 - (4x4)           |
| Trol    |    2x2     | 4 - (2x2)        | 4 - (2x2)            |
| Ariete  |    3x3     | 1 - (1x1)        | 1 - (1x1)            |
| Soldado |    1x1     | 9 - (3x3)        | 16 - (4x4)           |
| Jinete  |    1x2     | 6 - (3x2)        | 8 - (4x2)            |

## Apariencia
La zona no accesible no renderiza grid. 

La zona accesible la renderiza igual que el bad north:

![hey](https://github.com/jordoe/mountain-siege-wiki/blob/master/bad%20north%20grid.png?raw=true)

> Mas info sobre como el madman lo ha conseguido [[aqui|Articles-and-Videos#wfc]].

# Reacción de los elementos de juego a la grid

## 🗼 Torres y 🏛 Edificios
Todas las torres y edificios hacen snap directo a la grid y se centran en una de sus casillas. 
* Si la casilla está ocupada por un edificio no se pueden colocar. 
* Si la casilla está ocupada por una unidad, la unidad se aparta para poder colocar la torre o edificio.

| Edificio  | Tamaño en casillas |
| --------- | :----------------: |
| Torre     |        1x1         |
| Castillo  |        3x3         |
| Fortaleza |        2x2         |

## 🧱 Muros
> Para ver la info general de los muros pincha [[aquí|Other-Buildings#muros]].

Los muros se dividen en dos partes:
* Unión entre muros
* Muro como tal

### Uniones de muros
Ocupan una posición de grid. Son la pieza que podemos colocar sobre el tablero de juego. Se ciñen a la grid igual que las torres. 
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

