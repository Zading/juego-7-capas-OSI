## Juego OSI - Siete Capas

Juego educativo en una sola página para practicar el modelo OSI. Cada ronda
presenta una descripción y debes seleccionar la capa correcta. Además incluye
un minijuego para ordenar las capas en modo ascendente o descendente.

### Requisitos

- Un navegador web moderno.

### Cómo jugar

- Abre `osi-game.html` en tu navegador.
- Lee la descripción de la tarjeta.
- Pulsa `Iniciar` para activar la ronda.
- Selecciona la capa correcta.
- Usa "Ver pista" si necesitas ayuda (penaliza puntos).
- Responde antes de que termine el tiempo para obtener bonus.
- Completa 10 rondas para ver el resultado final.
- En "Ordena las capas", elige modo y arrastra o toca las capas en el orden correcto.

### Controles

- `Iniciar`: comienza el juego y activa el temporizador.
- `Pausar/Reanudar`: detiene o continúa la ronda actual.
- `Nueva ronda`: avanza a la siguiente pregunta.
- `Ver pista`: muestra una pista y resta 2 puntos.
- `Reiniciar`: reinicia puntaje, racha y ronda.
- `Ascendente/Descendente`: inicia el minijuego de orden.
- `Tiempo`: cuenta regresiva por ronda con bonus de tiempo.
- `Mejor`: récord guardado en `localStorage`.
- `Sonido`: activa/desactiva efectos de audio del juego.
- `Tema`: alterna claro/oscuro y guarda la preferencia.

### Personalización rápida

- Cambia el número de rondas en `maxRounds`.
- Agrega preguntas en el arreglo `questions`.
- Ajusta colores en las variables CSS del bloque `:root` y `html[data-theme="light"]`.
- El total de rondas se ajusta a la cantidad de preguntas disponibles.

