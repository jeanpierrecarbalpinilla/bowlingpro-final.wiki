```mermaid
flowchart TB
    subgraph UI[Presentacion - screens]
        S1[login / register / auth_gate]
        S2[home / niveles / leccion / evaluacion]
        S3[nueva_partida / historial]
        S4[coaching / detalle_jugador]
    end
    subgraph SV[Servicios]
        V1[auth_service]
        V2[leccion_service]
        V3[partida_service]
        V4[jugador_service / coaching_service]
    end
    subgraph MD[Modelos y motor de reglas]
        M1[Partida + Frame]
        M2[Leccion + Evaluacion]
        M3[UserModel]
    end
    subgraph FB[Firebase]
        F1[(Auth)]
        F2[(Firestore: users, lecciones, progreso_usuario, partidas, comentarios)]
    end
    S1 --> V1 --> F1
    S2 --> V2 --> F2
    S3 --> V3 --> F2
    S3 --> M1
    S4 --> V4 --> F2
    V2 --> M2
    V1 --> M3
```
