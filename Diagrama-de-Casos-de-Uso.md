```mermaid
flowchart LR
    Jugador([👤 Jugador])
    Entrenador([👤 Entrenador])
    Administrador([👤 Administrador])

    subgraph Sistema [BowlingPro - Sistema Core]
        direction TB

        %% Épica 1 - Acceso seguro
        UC1(Registrarse)
        UC2(Iniciar Sesión)

        %% Épica 2 - Aprendizaje
        UC7(Elegir Nivel de Dificultad)
        UC8(Consultar Lección)
        UC9(Resolver Evaluación)

        %% Épica 3 - Puntuación oficial
        UC3(Registrar Lanzamiento)
        UC4(Consultar Puntaje)
        UC6(Guardar Partida)
        UC5(Ver Historial y Estadísticas)

        %% Gamificación
        UC11(Obtener Insignia Primer Strike)

        %% Épica 4 - Coaching
        UC10(Ver Progreso del Grupo)
        UC12(Dejar Comentarios al Jugador)

        %% Administración
        UC13(Gestionar Lecciones)
    end

    %% Jugador
    Jugador --> UC1
    Jugador --> UC2
    Jugador --> UC7
    Jugador --> UC3
    Jugador --> UC6
    Jugador --> UC5

    %% Entrenador
    Entrenador --> UC1
    Entrenador --> UC2
    Entrenador --> UC10

    %% Administrador
    Administrador --> UC2
    Administrador --> UC13

    %% Include
    UC3 -. "<< include >>" .-> UC4
    UC7 -. "<< include >>" .-> UC2
    UC5 -. "<< include >>" .-> UC2
    UC10 -. "<< include >>" .-> UC2

    %% Extend
    UC8 -. "<< extend >>" .-> UC7
    UC9 -. "<< extend >>" .-> UC8
    UC6 -. "<< extend >>" .-> UC3
    UC11 -. "<< extend >>" .-> UC6
    UC12 -. "<< extend >>" .-> UC10
```