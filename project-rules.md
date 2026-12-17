# Reglas del proyecto: Chesslish

## Reglas técnicas
- Tecnologías: HTML5, CSS3, JavaScript (ES6), Tailwind CSS (CDN), chess.js 0.10.3 (CDN),
  Firebase 10.12.2 (Authentication con Google y Cloud Firestore) y Firebase Hosting.
- No se usan frameworks de frontend ni backend propio.
- Separación por archivo:
  - index.html: estructura y elementos visuales.
  - styles.css: estilos propios del tablero y componentes.
  - questions.js: banco de preguntas (datos).
  - script.js: lógica del juego y conexión con Firebase.
- El código debe ser comprensible para estudiantes: sin patrones avanzados ni dependencias innecesarias.
- Las preguntas se agregan solo en questions.js.

## Reglas visuales
- Tema oscuro con colores neón: azul #00f2fe, morado #7f00ff, rosa #ff007f, verde #00ff87 y dorado #ffd700.
- Tipografías: Orbitron para títulos y Rajdhani para el texto.
- Textos bilingües: el inglés es el texto principal y el español es el apoyo.
- El tablero tiene tamaño fijo y no se desplaza al mover piezas.
- La interfaz debe funcionar en computadora y en celular (diseño responsivo).

## Reglas pedagógicas
- Ninguna jugada se ejecuta sin responder antes una pregunta.
- La traducción está oculta por defecto y se muestra con un botón.
- Un error no quita piezas: solo se pierde el turno.
- Cada sector tiene 32 preguntas, igual al número de piezas de una partida.

## Reglas de datos
- No se piden nombres ni datos personales. Solo se usa la cuenta de Google para identificar el progreso.
- La base de datos guarda únicamente el progreso (victorias y sectores desbloqueados), sin nombre ni correo.
