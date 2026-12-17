Descripción del Proyecto
Sky Jumper es nuestro proyecto en el cual el jugador pasa a través de tres diferentes niveles celestiales que todos están interconectados. Cada nivel tiene una especifica habilidad que se puede desbloquear y es relevante al resto de los niveles. Al estar interconectado, las diferentes mecánicas se pueden utilizar para permitirle al jugador mas libertad para navegar los acertijos.
Cada nivel tiene una diferente estética, empezando en el nivel 1 en las cuevas, pasando por un bosque, luego al nivel 2 entrando a un pueblito, y en el nivel 3 subís una torre para alcanzar un castillo y planeas para llegar a la zona final. Todo esto en diferentes islas flotantes en el cielo.

Integrates del Grupo (The Last Of Us):
•	Karol Valeria Martinez Castillo 
•	Frank Eduar Menjivar Pavon
•	José Leonardo Lara Palma

Instrucciones para ejecutar el juego:
Para acceder al juego se requiere tener acceso a nuestro repositorio de GitHub, llamado “BlueprintCommunication-5.8”. Aquí se encontrará un archivo llamado “BlueprintCommunication.uproject”. De aquí se puede acceder a la pantalla de inicio donde uno le puede dar al botón de “Jugar” para empezar el juego. Esto de un solo pondrá al jugador en el nivel 1.

Nivel 1: Aquí el jugador tiene múltiples acertijos, iniciando con el primero donde debe recoger una pelota, atravesar un puente peligroso, utilizar la pelota para abrir la puerta. 
En el siguiente acertijo debe encontrar una palanca para desbloquear la siguiente puerta, la cual te lleva a una sección donde el jugador tiene que encontrar un sensor para abrir la siguiente puerta. 
En las últimas dos secciones, el jugador interactúa con una estatua para hacer aparecer un puente, y llega a la ultima zona del nivel donde el jugador recolecta múltiples monedas para desbloquear la puerta final.

 Nivel 2: 
En este nivel el jugador podrá conseguir la primera nueva habilidad, el “Salto Cargado” que le permitirá atravesar las nuevas plataformas móviles que están en todo el nuevo terreno.
Una vez desbloqueada la habilidad de salto cargado el jugador va a subir utilizando las plataformas móviles, rocas flotantes y las diferentes zonas del pueblo flotante hasta alcanzar el lugar mas alto del pueblo, donde hay una fogata y un planeador.

Nivel 3: Este nivel empieza desde que el usuario desbloquea el planeador. El usuario se tira y planea a la base de una isla flotante muy alta y utiliza el poder del salto, mas el planeador para subir las diferentes plataformas y rocas flotantes para alcanzar la cima.
Una vez en la cima, el jugador encontrara un castillo que lo dirige a planear hacia otra isla, donde hay varios obstáculos. Atravesando los obstáculos al planear, el jugador llega a la isla, y encuentra una pelota. 
Como el primer acertijo en el nivel 1, el jugador tiene que agarrar la pelota, dirigirse a la cima de la isla y tirarse para encontrar la zona final. En la zona final hay un sensor, y allí el jugador puede poner la pelota para abrir la puerta y ganar el nivel.

 
Descripción de las mecánicas implementadas:
-Recoger Pelota: Esta mecánica le permite al jugador recoger una pelota y moverla en su inventario a otras partes del mapa, para desbloquear puertas. Se utiliza esta habilidad al usar la tecla (E).
-Inventario: El jugador puede ver que objetos a almacenado, y así puede completar acertijos específicos. Esta mecánica se puede utilizar con la tecla (i).
-Salto: Con esta mecánica el personaje del jugador es levantado verticalmente por unos momentos. Se utiliza esta habilidad con la barra espaciadora.
-Salto Cargado: Con esta mecánica el personaje puede cargar su salto para poder saltar mas alto y por mas tiempo. Después de desbloquearse, se puede usar esta habilidad manteniendo presionada la barra espaciadora por más tiempo.
-Planeo: Con esta mecánica, el personaje puede planear y detener su caída y controlar hacia donde se dirige con un planeo lento. Después de desbloquearse se puede usar esta habilidad presionando la tecla (V) y se desactiva nuevamente presionando otra vez la misma tecla.
-Respawn: Esta mecánica permite que el jugador vuelva a aparecer inmediatamente si se cae de las islas flotantes. Esto sucede automáticamente en cuanto el jugador cae.
-Checkpoints: En ciertas partes del mapa, el jugador alcanzara un “Checkpoint” en donde si hace un error el jugador, y se cae de una isla, aparecerá en este punto seguro, en vez de al inicio del nivel. Estos puntos de partida están marcados con una flor pequeña y una vez el jugador la toque, allí va a reaparecer después de morir.
