```mermaid
flowchart LR
    %% Actores
    Jugador([👤 Jugador])
    Entrenador([👤 Entrenador])
    Administrador([👤 Administrador])

    %% Sistema Core
    subgraph Sistema [BowlingPro - Sistema Core]
        direction TB
        UC1(Registrarse)
        UC2(Iniciar Sesión)
        UC3(Registrar Lanzamiento)
        UC4(Consultar Puntaje)
        UC5(Ver Historial y Estadísticas)
        UC6(Ver Progreso del Grupo)
        UC7(Gestionar Lecciones)
    end

    %% Interacciones del Jugador
    Jugador --> UC1
    Jugador --> UC2
    Jugador --> UC3
    Jugador --> UC4
    Jugador --> UC5

    %% Interacciones del Entrenador
    Entrenador --> UC2
    Entrenador --> UC6

    %% Interacciones del Administrador
    Administrador --> UC2
    Administrador --> UC7

    %% Relación Include
    UC3 -. "<< include >>" .-> UC4
    %% Interacciones del Jugador
    Jugador --> UC1
    Jugador --> UC2
    Jugador --> UC3
    Jugador --> UC4
    Jugador --> UC5

    %% Interacciones del Entrenador
    Entrenador --> UC2
    Entrenador --> UC6

    %% Interacciones del Administrador
    Administrador --> UC2
    Administrador --> UC7

    %% Relación Include
    UC3 -. "<< include >>" .-> UC4