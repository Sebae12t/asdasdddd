## TO DO:

### Lo que hice
Se realizaron las correcciones pendientes:

Respuestas claras al borrar equipos, jugadores y plantillas.
POST y PUT de puntuaciones devuelven el nombre del jugador.
PUT /api/Puntuacion/{id} admite actualizaciones parciales.
Login admite email o nombre y apellido junto con contraseña.
Respuestas mejoradas para suplentes y posiciones.
Cifrado SHA-256 validado con las pruebas existentes.
Las fechas continúan usando DateOnly con formato AAAA-MM-DD

### Endpoints de:
Crear equipo
Crear jugador
Crear plantilla
GET posicion por id
**Devuelven informacion irrelevante o no entendible facilmente**
por ejemplo si pido algo por ID, me devuelve el id


### Endpoints de:
Borrar Equipo
GET puntuacion de jugador cuando no tiene
**Devuelven 1 o nada**


### Endpoints de:
Crear jugador y jugador en general
Todo lo de usuario
**Cambiar datetime por algo mas entendible y facilmente insertable**


### Endpoint de:
Post puntuacion

**No devuelve la informacion completa**
**Falta que devuelva el nombre del jugador al que se le dio la puntuación**

### Endpoint de:
PUT /api/Puntuacion/{idPuntuacion}​
POST /api/Usuario/login

**directamente no funcionan**
login no pide nombre de usuario ni "apellido"

------

Arreglar /api/PlantillaSuplente/{plantillaId}/{jugadorId}​ que es un DEL

/api/Puntuacion/jugador/{jugadorId}/mes/{nroMes}/fecha/{nroFecha} no sirve porque no deja poner puntuacion, y ya hay un POST que deja

chequear si funciona el cifrado


#  **!!!!!!PONER IDJUGADOR EN EQUIPO PARA VINCULAR LOS JUGADORES CON EL EQUIPO. SIN ESO LA MAQUINA SE CONFUNDE!!!!!!!!!!!!!!!!!!!!!**