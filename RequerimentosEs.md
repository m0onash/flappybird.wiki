# Requisitos funcionales
|ID|Requisito|
|-|-|
|RQ01|El sistema deberá mostrar un menú principal con opciones para iniciar una partida, configurar los ajustes y consultar las estadísticas de los jugadores u obtener información adicional.|
|RQ02|El sistema deberá permitir al jugador cambiar el idioma de la interfaz entre inglés y español.|
|RQ03|El sistema deberá permitir al jugador cambiar el tamaño de la ventana o la resolución del juego.|
|RQ04|El sistema deberá permitir al jugador activar, desactivar o ajustar el sonido del juego.|
|RQ05|El sistema deberá permitir al jugador iniciar una nueva partida desde el menú principal.|
|RQ06|El sistema deberá permitir que el pájaro salte cuando el jugador presione la barra espaciadora, W o la flecha hacia arriba.|
|RQ07|El sistema deberá detectar las colisiones entre el pájaro y los obstáculos, y pasar al estado de fin de partida.|
|RQ08|El sistema deberá guardar las estadísticas de los jugadores, como las puntuaciones y otros datos relevantes de la partida, en una base de datos local.|
|RQ09|El sistema deberá recuperar y mostrar las estadísticas de los jugadores guardadas previamente.|
|RQ10|El sistema deberá permitir que dos o tres jugadores jueguen simultáneamente en una misma sesión de juego, donde cada jugador controle un pájaro individual.|
|RQ11|El sistema deberá asignar un conjunto independiente de controles de teclado a cada jugador, permitiendo que todos controlen sus respectivos pájaros de forma independiente.|
|RQ12|El sistema deberá detectar las colisiones del pájaro de cada jugador de forma independiente.|
|RQ13|Cuando un pájaro colisione con un obstáculo, el sistema deberá finalizar la partida activa de ese jugador y mostrar una indicación de fin de partida asociada a dicho jugador, sin interrumpir la partida de los demás jugadores.|
|RQ14|El sistema deberá registrar la puntuación y las estadísticas relevantes de la partida de cada jugador por separado.|
|RQ15|El sistema deberá mostrar los resultados de la sesión multijugador, incluyendo la puntuación y el estado final de cada jugador.|

# Requisitos no funcionales
|ID|Requisito|
|-|-|
|RQ01|El sistema deberá desarrollarse en Java y gestionarse mediante Maven.|
|RQ02|El sistema deberá seguir los principios SOLID para promover un código mantenible, modular y extensible.|
|RQ03|El sistema deberá almacenar las estadísticas de los jugadores localmente, sin requerir conexión a Internet ni servicios en la nube.|
|RQ04|El sistema deberá proporcionar una experiencia de juego fluida, procesando las entradas del jugador sin retrasos perceptibles.|
|RQ05|El sistema deberá proporcionar una interfaz coherente tanto en inglés como en español.|