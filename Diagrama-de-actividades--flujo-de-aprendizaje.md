```mermaid
flowchart TD
    Inicio([Inicio]) --> Login[Iniciar sesión]
    Login --> VerNiveles[Ver niveles disponibles]
    VerNiveles --> Seleccionar[Seleccionar lección del nivel actual]
    Seleccionar --> VerContenido[Ver video/ilustración/descripción]
    VerContenido --> Evaluacion{Resolver evaluación}
    Evaluacion -->|Calificación insuficiente| Repetir[Repetir lección]
    Repetir --> VerContenido
    Evaluacion -->|Calificación mínima alcanzada| MasLecciones{¿Quedan lecciones del nivel?}
    MasLecciones -->|Sí| Seleccionar
    MasLecciones -->|No| Avanzar[Avanzar al siguiente nivel]
    Avanzar --> Fin([Fin])
```
