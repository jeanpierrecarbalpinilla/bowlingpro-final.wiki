```mermaid
classDiagram
    class Usuario {
        +String id
        +String nombre
        +String correo
        +String contrasenaHash
        +String rol
        registrarse()
        iniciarSesion()
    }

    class Jugador {
        +String nivelActual
        +List~Partida~ historial
        verEstadisticas()
        registrarLanzamiento()
    }

    class Entrenador {
        +List~Jugador~ grupoAsignado
        verProgresoJugador(jugador)
        dejarRetroalimentacion(jugador, comentario)
    }

    class Administrador {
        gestionarLeccion(leccion)
    }

    class Partida {
        +String id
        +Date fecha
        +int puntajeTotal
        +List~Frame~ frames
        calcularPuntajeTotal()
    }

    class Frame {
        +int numero
        +List~int~ lanzamientos
        +bool esStrike
        +bool esSpare
        +bool cerrado
        calcularPuntajeFrame()
    }

    class Leccion {
        +String titulo
        +String nivel
        +String contenido
        +Evaluacion evaluacion
    }

    class Evaluacion {
        +List~Pregunta~ preguntas
        +int calificacionMinima
        calificar(respuestas)
    }

    class Reto {
        +String descripcion
        +String condicionCumplimiento
        +bool completado
        validarCumplimiento(historial)
    }

    class Insignia {
        +String nombre
        +String criterio
    }

    Usuario <|-- Jugador
    Usuario <|-- Entrenador
    Usuario <|-- Administrador
    Jugador "1" --> "*" Partida
    Partida "1" --> "*" Frame
    Jugador "*" --> "*" Leccion : completa
    Leccion "1" --> "1" Evaluacion
    Jugador "*" --> "*" Reto : cumple
    Reto "1" --> "1" Insignia
    Entrenador "1" --> "*" Jugador : supervisa
```