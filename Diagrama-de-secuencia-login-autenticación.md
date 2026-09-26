```mermaid
sequenceDiagram
    participant U as Usuario
    participant App as App Móvil
    participant Auth as Servicio de Autenticación
    participant DB as Base de Datos

    U->>App: Ingresa correo y contraseña
    App->>Auth: validarCredenciales(correo, contrasena)
    Auth->>DB: buscarUsuario(correo)
    DB-->>Auth: datosUsuario o null
    alt Usuario existe y contraseña correcta
        Auth-->>App: token de sesión + rol
        App->>App: Redirigir según rol (jugador/entrenador/administrador)
        App-->>U: Mostrar pantalla principal
    else Credenciales inválidas
        Auth-->>App: error de autenticación
        App-->>U: Mostrar mensaje de error
    end
```