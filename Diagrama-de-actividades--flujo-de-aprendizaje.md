```mermaid
flowchart TD
    Inicio([Inicio]) --> Login[Iniciar sesion]
    Login --> VerNiveles[Ver niveles disponibles con candados]
    VerNiveles --> ElegirNivel[Elegir nivel de dificultad]
    ElegirNivel --> Desbloqueado{Nivel desbloqueado?}
    Desbloqueado -->|No| Bloqueado[Mostrar aviso: completa el nivel anterior]
    Bloqueado --> VerNiveles
    Desbloqueado -->|Si| Seleccionar[Seleccionar leccion del nivel]
    Seleccionar --> VerContenido[Ver video, ilustracion y descripcion]
    VerContenido --> Evaluacion{Resolver evaluacion}
    Evaluacion -->|Calificacion insuficiente| Repetir[Repetir leccion]
    Repetir --> VerContenido
    Evaluacion -->|Calificacion minima alcanzada| Registrar[Registrar progreso en progreso_usuario]
    Registrar --> MasLecciones{Quedan lecciones del nivel?}
    MasLecciones -->|Si| Seleccionar
    MasLecciones -->|No| UltimoNivel{Es el ultimo nivel?}
    UltimoNivel -->|No| Avanzar[Desbloquear siguiente nivel]
    UltimoNivel -->|Si| Completado[Curso completado]
    Avanzar --> VerNiveles
    Completado --> Fin([Fin])
```