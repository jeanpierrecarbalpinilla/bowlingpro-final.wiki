```mermaid
flowchart TD
    Inicio([Inicio]) --> NuevaPartida[Iniciar nueva partida]
    NuevaPartida --> Lanzar[Registrar lanzamiento]
    Lanzar --> EsFrame10{¿Es frame 10?}
    EsFrame10 -->|No| TipoFrame{¿Strike, spare o abierto?}
    EsFrame10 -->|Sí| ExtraLanzamiento[Permitir hasta 3 lanzamientos]
    TipoFrame -->|Strike o spare| EsperarBonus[Esperar lanzamientos bonus]
    TipoFrame -->|Abierto| Calcular[Calcular puntaje del frame]
    EsperarBonus --> BonusListo{¿Bonus disponible?}
    BonusListo -->|No| Lanzar
    BonusListo -->|Sí| Calcular
    ExtraLanzamiento --> Calcular
    Calcular --> MasFrames{¿Quedan frames?}
    MasFrames -->|Sí| Lanzar
    MasFrames -->|No| GuardarPartida[Guardar partida y estadísticas]
    GuardarPartida --> Fin([Fin])
```
