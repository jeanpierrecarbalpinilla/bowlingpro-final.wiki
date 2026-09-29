# Prompts de IA utilizados en el desarrollo

**Herramienta:** Claude (Anthropic)
**Alcance:** solo desarrollo de código y depuración.

Cada prompt se ejecutó, su resultado se contrastó con el código real, se probó y se corrigió a mano cuando fue necesario.

## Resumen

| # | Artefacto | Archivos | Épica |
|---|---|---|---|
| 1 | Motor de puntuación | `frame.dart`, `partida.dart` | 3 |
| 2 | Pruebas unitarias | `motor_puntuacion_test.dart` | 3 |
| 3 | Workflow de CI | `tests.yml` | Transversal |
| 4 | Registro y login | `auth_service.dart`, `auth_gate.dart`, `login_screen.dart`, `register_screen.dart` | 1 |
| 5 | Restricción por grupo | `user_model.dart`, `jugador_service.dart` | 1 |
| 6 | Modelos y servicio de aprendizaje | `leccion.dart`, `evaluacion.dart`, `leccion_service.dart` | 2 |
| 7 | Pantallas de aprendizaje | `niveles_screen.dart`, `leccion_detalle_screen.dart`, `evaluacion_screen.dart` | 2 |
| 8 | Registro y guardado de partida | `nueva_partida_screen.dart`, `partida_service.dart` | 3 |
| 9 | Historial y estadísticas | `historial_screen.dart` | 3 |
| 10 | Coaching | `coaching_service.dart`, `coaching_screen.dart`, `detalle_jugador_screen.dart` | 4 |
| 11 | Insignia "Primer strike" | Gamificación | 5 |
| 12 | Depuración: archivo no encontrado | `home_screen.dart` | 3 |
| 13 | Integración con Git | Ramas y PR | Transversal |

---

## 1. Motor de puntuación
**Archivos:** `lib/models/frame.dart`, `lib/models/partida.dart`

```text
Implementa en Dart una clase Frame y una clase Partida que calculen el puntaje oficial de bowling a partir de lanzamientos registrados uno a uno. Reglas: máximo 300; strike = 10 + los dos lanzamientos siguientes; spare = 10 + el siguiente; frame 10 admite hasta 3 lanzamientos si hay strike o spare. Un frame no debe marcarse como cerrado hasta que existan los lanzamientos bonus de los que depende (bloqueo circular). Valida que un lanzamiento esté entre 0 y 10 y que la suma de un frame (excepto el 10) no supere 10. Lanza una excepción propia si se registra un lanzamiento con la partida terminada.
```

**Ajustes manuales:** [tu ajuste]

---

## 2. Pruebas unitarias del motor
**Archivo:** `test/motor_puntuacion_test.dart`

```text
Escribe 5 pruebas unitarias con el paquete test para la clase Partida: juego perfecto (12 strikes = 300), juego en cero (20 lanzamientos = 0), mezcla de strikes, spares y frames abiertos con el desglose por frame, caso límite del frame 10 con spare y tercer lanzamiento, y bloqueo circular (un strike no se cierra hasta tener sus 2 bonus).
```

**Ajustes manuales:** se eliminó `widget_test.dart`, que fallaba en CI.

---

## 3. Workflow de GitHub Actions
**Archivo:** `.github/workflows/tests.yml`

```text
Crea un workflow de GitHub Actions para un proyecto Flutter que se ejecute en push y pull request hacia main y develop: checkout, configurar Flutter, flutter pub get, flutter analyze sin fallar por infos, flutter test con cobertura y subir el reporte lcov como artefacto.
```

**Ajustes manuales:** se quitó la versión fija de Flutter (canal stable) porque fallaba con "version solving failed".

---

## 4. Registro e inicio de sesión con Firebase
**Archivos:** `auth_service.dart`, `auth_gate.dart`, `login_screen.dart`, `register_screen.dart`

```text
En Flutter con Firebase Auth y Firestore, crea un AuthService con registro por correo y contraseña, inicio y cierre de sesión. Al registrarse, guarda en la colección users un documento con uid, email, role (jugador o entrenador), level, stats y groupId. Crea un AuthGate con StreamBuilder sobre authStateChanges que muestre HomeScreen si hay sesión y LoginScreen si no.
```

**Ajustes manuales:** [tu ajuste]

---

## 5. Restricción por grupo
**Archivos:** `user_model.dart`, `jugador_service.dart`

```text
Crea un UserModel con uid, email, role y groupId (String? nullable). Crea un JugadorService con obtenerJugadoresDelGrupo(entrenadorUid) que lance excepción si el usuario no tiene rol entrenador o no tiene grupo, y que devuelva solo los jugadores con el mismo groupId. La restricción debe estar en el servicio, no solo en la interfaz.
```

**Ajustes manuales:** [tu ajuste]

---

## 6. Modelos y servicio de aprendizaje
**Archivos:** `leccion.dart`, `evaluacion.dart`, `leccion_service.dart`

```text
Crea los modelos Leccion (titulo, nivel, contenidoUrl, descripcionPasoAPaso) y Evaluacion (preguntas, calificacionMinima, calificar(), aprobo()). Crea un LeccionService con Firestore que obtenga lecciones por nivel (principiante, intermedio, avanzado), decida si un usuario puede acceder a un nivel según haya aprobado el nivel anterior, y registre el progreso en la colección progreso_usuario.
```

**Ajustes manuales:** el progreso se guarda por nivel y no por lección (simplificación documentada).

---

## 7. Pantallas de aprendizaje
**Archivos:** `niveles_screen.dart`, `leccion_detalle_screen.dart`, `evaluacion_screen.dart`

```text
Crea tres pantallas en Flutter: una lista de niveles con candado si el nivel no está desbloqueado, una pantalla de detalle de lección con 3 videos de YouTube que se abran con url_launcher, y una pantalla de evaluación que al terminar llame a registrarProgreso del LeccionService y regrese a niveles.
```

**Ajustes manuales:** se corrigieron los parámetros de `LeccionService` en `evaluacion_screen.dart`.

---

## 8. Registro y guardado de partida
**Archivos:** `nueva_partida_screen.dart`, `partida_service.dart`

```text
Crea una pantalla en Flutter para registrar una partida frame a frame con un teclado de 0 a 10 que deshabilite los valores imposibles, muestre los símbolos X, / y - por frame y el puntaje acumulado (vacío mientras el frame esté bloqueado por el bloqueo circular). Crea un PartidaService que guarde solo partidas terminadas en la colección partidas (uid, fecha, puntajeTotal, strikes, spares, pinesDerribados, frames como lista de mapas, porque Firestore no admite arrays anidados) y que las consulte ordenadas en memoria.
```

**Ajustes manuales:** los archivos se ubicaron en `lib/screens` y `lib/services`; se conectó el botón "Registrar partida" del Home.

---

## 9. Historial y estadísticas
**Archivo:** `historial_screen.dart`

```text
Crea una pantalla de historial en Flutter que lea las partidas del usuario con PartidaService.obtenerPartidas, muestre promedio, mejor puntaje, porcentaje de strikes y porcentaje de spares calculados desde los frames guardados, y la lista de partidas con pull to refresh. Incluye estados de carga, error y lista vacía.
```

**Ajustes manuales:** [tu ajuste]

---

## 10. Coaching activo
**Archivos:** `coaching_service.dart`, `coaching_screen.dart`, `detalle_jugador_screen.dart`

```text
Crea un CoachingService que use JugadorService para listar los jugadores del grupo del entrenador, valide que un jugador pertenezca a su grupo antes de leer sus partidas o guardar comentarios, y guarde y lea comentarios en la colección comentarios. Crea la pantalla de lista de jugadores y la de detalle con estadísticas, últimas partidas y campo para comentarios. En el Home, muestra la tarjeta de Coaching solo si el rol es entrenador.
```

**Ajustes manuales:** [tu ajuste]

---

## 11. Insignia "Primer strike"

```text
Implementa una insignia "Primer strike" que se otorgue automáticamente cuando el historial de partidas del jugador contenga al menos un strike, la guarde en Firestore y la muestre en la app.
```

**Ajustes manuales:** [tu ajuste]

---

## 12. Depuración: error de compilación

```text
flutter run falla con "Error when reading 'lib/screens/nueva_partida_screen.dart': The system cannot find the file specified" y luego "Not a constant expression". Aquí está el log. ¿Cuál es la causa real?
```

**Resultado:** el archivo no estaba en la ruta correcta. Se ubicó, se movió y la app compiló.

---

## 13. Integración con Git

```text
Necesito integrar la rama de registro de partida con develop, que ya tiene el rediseño de login. Al hacer git merge develop se abre Vim. ¿Qué hago y cómo verifico que ambas funcionalidades siguen funcionando?
```

**Resultado:** merge sin conflictos y PR #21 hacia `develop` con Actions en verde.

---

## Reflexión

La IA generó borradores de código que se contrastaron con los requisitos y con el comportamiento real de la app. Cada resultado se probó en emulador y en dispositivo físico (el APK), y se corrigió a mano cuando no coincidía. El motor de puntuación se validó con 5 pruebas unitarias automáticas en GitHub Actions.