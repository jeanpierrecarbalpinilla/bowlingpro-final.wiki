```mermaid
sequenceDiagram
    participant J as Jugador
    participant App as App Móvil
    participant M as Motor de Puntuación
    participant DB as Base de Datos

    J->>App: Registra lanzamiento (frame N)
    App->>M: enviarLanzamiento(frame, pines)
    M->>M: ¿Es strike o spare?
    alt Es strike
        M->>M: Marcar frame como pendiente de bonus (2 lanzamientos)
    else Es spare
        M->>M: Marcar frame como pendiente de bonus (1 lanzamiento)
    else Frame abierto
        M->>M: Calcular puntaje directo del frame
    end
    M->>M: ¿Existen los lanzamientos bonus requeridos?
    alt Bonus disponible
        M->>M: Cerrar frame y calcular puntaje final
        M->>DB: Guardar puntaje del frame
    else Bonus no disponible aún
        M->>M: Mantener frame bloqueado (bloqueo circular)
    end
    M-->>App: puntajeActualizado
    App-->>J: Mostrar puntaje en pantalla
```
