# Especificación de requisitos: Chesslish

## 1. Objetivo
Permitir que estudiantes practiquen vocabulario y gramática del inglés mientras juegan ajedrez,
respondiendo una pregunta antes de cada jugada.

## 2. Actores
| Rol | Descripción y permisos |
|---|---|
| Jugador (estudiante) | Inicia sesión con Google, juega partidas, responde preguntas y guarda su progreso. |
| Visitante | Puede jugar sin iniciar sesión; su progreso no se guarda. |
| Docente (modo Aula) | Usa el modo Team A vs B para jugar por turnos en clase. No tiene permisos especiales. |

## 3. Requisitos funcionales
| ID | Nombre | Descripción | Estado |
|---|---|---|---|
| RF-01 | Inicio de sesión con Google | Autenticación con Firebase Authentication (proveedor Google). | Implementado |
| RF-02 | Mapa de sectores | 5 sectores; el siguiente se desbloquea al ganar 5 partidas. | Implementado |
| RF-03 | Selección de pieza | Al tocar una pieza propia se resaltan las casillas legales. | Implementado |
| RF-04 | Pregunta antes de mover | Toda jugada abre un reto; se ejecuta solo si la respuesta es correcta. | Implementado |
| RF-05 | Preguntas de opciones y escritura | 32 preguntas por sector; la escritura acepta variaciones. | Implementado |
| RF-06 | Traducción bajo demanda | Botón "Ver traducción" (oculta por defecto). | Implementado |
| RF-07 | Pérdida de turno | Error: se muestra la respuesta correcta y pasa el turno. | Implementado |
| RF-08 | Racha y comodín 50/50 | Cada 3 aciertos seguidos suma un comodín. | Implementado |
| RF-09 | IA rival | Evalúa capturas, jaque mate y riesgo de pérdida. | Implementado |
| RF-10 | Modo Aula | Equipo A vs B por turnos, sin IA. | Implementado |
| RF-11 | Bitácora bilingüe con voz | Registro de cada jugada en inglés y español, con pronunciación. | Implementado |
| RF-12 | Progreso en la nube | Victorias y sectores guardados en Firestore por jugador. | Implementado |
| RF-13 | Rendirse y reiniciar | Con confirmación; reiniciar borra las victorias. | Implementado |
| RF-14 | Cerrar sesión | Botón "Salir". | Implementado |

## 4. Requisitos no funcionales
| ID | Categoría | Criterio medible |
|---|---|---|
| RNF-01 | Compatibilidad | Chrome, Edge y Safari actuales, en computadora y celular. |
| RNF-02 | Usabilidad | Textos bilingües y retroalimentación inmediata tras cada respuesta. |
| RNF-03 | Seguridad | Reglas de Firestore: cada usuario solo accede a su propio progreso. |
| RNF-04 | Rendimiento | El tablero mantiene tamaño fijo al mover. [Medir tiempo de carga.] |
| RNF-05 | Persistencia | El progreso se recupera al recargar y al entrar desde otro dispositivo con la misma cuenta. |

## 5. Pantallas
| N° | Pantalla | Propósito |
|---|---|---|
| 1 | Mapa de sectores | Elegir sector, ver progreso e iniciar sesión. |
| 2 | Partida | Jugar en el tablero, ver turno, racha y bitácora. |
| 3 | Modal de pregunta | Responder el reto antes de mover. |
| 4 | Modal de resultado | Mostrar victoria o derrota. |
| 5 | Modal de reglas | Explicar cómo jugar. |

## 6. Modelo de datos (Firebase)
| Colección / documento | Campos | Propósito |
|---|---|---|
| progreso / {uid} | levelProgress (mapa), unlockedLevels (mapa), actualizado (timestamp) | Progreso de cada jugador. |
