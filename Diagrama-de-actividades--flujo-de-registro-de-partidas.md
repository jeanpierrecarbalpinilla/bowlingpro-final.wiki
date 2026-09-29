```mermaid
flowchart TD
    Inicio([Inicio]) --> NuevaPartida[Iniciar nueva partida]
    NuevaPartida --> Lanzar[Registrar lanzamiento]
    Lanzar --> Valido{Pines validos? 0-10 y suma del frame menor o igual a 10}
    Valido -->|No| Error[Mostrar mensaje de error]
    Error --> Lanzar
    Valido -->|Si| EsFrame10{Es frame 10?}
    EsFrame10 -->|No| TipoFrame{Strike, spare o abierto?}
    EsFrame10 -->|Si| Frame10{Strike o spare en frame 10?}
    Frame10 -->|Si| TercerLanz[Permitir tercer lanzamiento]
    Frame10 -->|No| FrameCompleto[Frame 10 completo con 2 lanzamientos]
    TipoFrame -->|Strike o spare| EsperarBonus[Frame pendiente de bonus]
    TipoFrame -->|Abierto| FrameCompleto
    EsperarBonus --> Revisar
    TercerLanz --> Revisar
    FrameCompleto --> Revisar[Revisar frames pendientes]
    Revisar --> BonusListo{Bonus disponible?}
    BonusListo -->|No| Bloqueado[Mantener frame bloqueado - bloqueo circular]
    BonusListo -->|Si| Cerrar[Cerrar frame y calcular puntaje]
    Bloqueado --> Terminada
    Cerrar --> Terminada{Partida terminada? 10 frames cerrados}
    Terminada -->|No| Lanzar
    Terminada -->|Si| Guardar[Guardar partida y estadisticas en Firestore]
    Guardar --> Insignia{Hubo strike?}
    Insignia -->|Si| Otorgar[Otorgar insignia Primer strike]
    Insignia -->|No| Historial
    Otorgar --> Historial[Mostrar historial]
    Historial --> Fin([Fin])
```