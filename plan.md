# Plan de arquitectura: Chesslish

## 1. Arquitectura general
Aplicación web de una sola página, sin framework. Todo se ejecuta en el navegador:
- Interfaz: index.html + styles.css + clases de Tailwind.
- Reglas de ajedrez: chess.js (movimientos legales, jaque, jaque mate, FEN).
- Lógica del juego: script.js (estado, turnos, racha, IA, bitácora).
- Datos de preguntas: questions.js.
- Persistencia: Firebase Authentication (Google) y Cloud Firestore (colección progreso).
- Publicación: Firebase Hosting.

## 2. Flujo de datos
1. Al abrir la página, Firebase verifica si hay una sesión activa.
2. Si el jugador inicia sesión con Google, script.js lee progreso/{uid} y dibuja el mapa.
3. Al elegir un sector, se crea un tablero nuevo con chess.js.
4. Cada jugada pasa por una pregunta; si es correcta, se ejecuta con chessGame.move().
5. Al ganar una partida o reiniciar, saveProgress() escribe en progreso/{uid}.

## 3. Estructura de carpetas
```
chesslish/
├── index.html
├── styles.css
├── questions.js
├── script.js
├── firebase.json
├── .firebaserc
├── .gitignore
├── project-rules.md
├── spec.md
├── plan.md
├── tasks.md
└── walkthrough.md
```

## 4. Modelo de datos
Documento progreso/{uid}:
- levelProgress: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 0 }
- unlockedLevels: { "1": true, "2": false, "3": false, "4": false, "5": false }
- actualizado: timestamp del servidor

## 5. Navegación
Mapa de sectores → Partida → Pregunta → Partida → Resultado → Mapa de sectores.

## 6. Despliegue
firebase init hosting → firebase deploy → https://cheish.web.app
