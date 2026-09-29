```mermaid
classDiagram
    class Usuario {
        +String uid
        +String email
        +String role
        +String groupId
    }

    class Jugador {
        +String level
        +verEstadisticas()
        +registrarPartida()
    }

    class Entrenador {
        +verProgresoJugador(jugador)
        +dejarComentario(jugador, texto)
    }

    class Administrador {
        +gestionarLeccion(leccion)
    }

    class Grupo {
        +String groupId
    }

    class Partida {
        +String id
        +String uid
        +DateTime fecha
        +int strikes
        +int spares
        +int pinesDerribados
        +bool terminada
        +registrarLanzamiento(pines)
        +puntajeFrame(numero)
        +puntajeTotal()
    }

    class Frame {
        +int numero
        +List~int~ lanzamientos
        +bool esStrike
        +bool esSpare
        +bool esFrame10
        +bool completo
        +bool cerrado
    }

    class Leccion {
        +String titulo
        +String nivel
        +String contenidoUrl
        +String descripcionPasoAPaso
    }

    class Evaluacion {
        +List~Pregunta~ preguntas
        +double calificacionMinima
        +calificar(respuestas)
        +aprobo(calificacion)
    }

    class Pregunta {
        +String enunciado
        +List~String~ opciones
        +int respuestaCorrecta
    }

    class ProgresoUsuario {
        +Map leccionesCompletadas
    }

    class Comentario {
        +String jugadorUid
        +String entrenadorUid
        +String texto
        +DateTime fecha
    }

    class Insignia {
        +String nombre
        +String criterio
    }

    class Reto {
        <<futuro>>
        +String descripcion
        +validarCumplimiento(historial)
    }

    Usuario <|-- Jugador
    Usuario <|-- Entrenador
    Usuario <|-- Administrador
    Entrenador "1" --> "1" Grupo : dirige
    Grupo "1" o-- "*" Jugador : agrupa
    Jugador "1" --> "*" Partida : registra
    Partida "1" *-- "10" Frame : contiene
    Jugador "1" --> "1" ProgresoUsuario : tiene
    ProgresoUsuario "*" --> "*" Leccion : registra
    Leccion "1" --> "1" Evaluacion : tiene
    Evaluacion "1" *-- "*" Pregunta : incluye
    Entrenador "1" --> "*" Comentario : escribe
    Comentario "*" --> "1" Jugador : dirigido a
    Jugador "*" --> "*" Insignia : obtiene
    Reto "*" --> "1" Insignia : otorga
```
