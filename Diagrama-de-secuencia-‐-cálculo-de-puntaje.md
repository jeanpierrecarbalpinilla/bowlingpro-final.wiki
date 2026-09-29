```mermaid
sequenceDiagram
    actor J as Jugador
    participant App as App Movil
    participant M as Motor de Puntuacion
    participant DB as Firestore partidas

    loop Por cada lanzamiento
        J->>App: Registra lanzamiento (pines)
        App->>M: registrarLanzamiento(pines)
        M->>M: Validar rango 0-10 y suma del frame
        M->>M: Agregar lanzamiento al frame actual
        alt Strike o spare
            M->>M: Frame completo pero pendiente de bonus
        else Frame abierto
            M->>M: Frame completo, puntaje directo
        end
        M->>M: Revisar frames (bonus disponibles?)
        alt Bonus disponible
            M->>M: Cerrar frame (cerrado = true)
        else Bonus no disponible aun
            M->>M: Mantener frame bloqueado (bloqueo circular)
        end
        M-->>App: Puntajes acumulados
        App-->>J: Mostrar puntaje en pantalla
    end

    J->>App: Pulsa Guardar partida
    Note over App,M: Solo habilitado si la partida esta terminada
    App->>DB: guardarPartida(uid, puntajeTotal, strikes, spares, pines, frames)
    DB-->>App: OK
    App->>App: Detectar Primer strike y otorgar insignia
    App-->>J: Muestra historial
```
