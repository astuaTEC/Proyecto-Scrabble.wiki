## recorrerHorizontal (Tablero):
En este algoritmo lo que se hace es verificar la existencia de alguna palabra de manera horizontal, de manera que se recorre de izquierda a derecha el tablero (aumentando el valor de la columna en el tablero) hasta encontrar un espacio donde no exista una letra, para luego mandar a verificar la palabra

***
## recorrerVertical (Tablero):
En este algoritmo lo que se hace es verificar la existencia de alguna palabra de manera vertical, de manera que se recorre de arriba hacia abajo en el tablero (aumentando el valor de la fila en el tablero) hasta encontrar un espacio donde no exista una letra, para luego mandar a verificar la palabra

***

## validarPalabra (Tablero):
Verifica una palabra que le llega con todas las palabras disponibles en un archivo txt llamado lemario.txt, y al final retorna su puntaje respectivo en caso de encontarla, sino retorna null;

***

## setRecorrerVertical (Tablero):
Este algoritmo lo que hace es marcar una palabra vertical en el tablero como palabra validada, esto sirve para no eliminar indebidamente una palabra que ya ha sido validada

***
## setRecorrerHorizontal (Tablero):
Este algoritmo lo que hace es marcar una palabra horizontal en el tablero como palabra validada, esto sirve para no eliminar indebidamente una palabra que ya ha sido validada

***

## repartir (Dealer):
Este algoritmo lo que hace es repartir las cartas dependiendo de la cantidad de jugadores disponibles, mediante la división de la lista de cartas totales entre la cantidad de jugadores

***
## funcionGeneral (Converter):
Lo que hace es validar mediante las keys que están en el JSON, y llamar la función correspondiente dependiendo de la key que sea

***
## fichasToJson (Converter):
lo que hace es serializar una lista de fichas y pasarlas a formato JSON

***

## JsonToFicha (Converter):
Este algoritmo lo que hace es pasar del formato JSON a una lista de fichas, en otras palabras se crean fichas a partir del json que le llega
