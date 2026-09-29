```mermaid
sequenceDiagram
    actor U as Usuario
    participant App as App Movil
    participant Auth as Firebase Auth
    participant Gate as AuthGate
    participant DB as Firestore users

    U->>App: Ingresa correo y contrasena
    App->>Auth: signInWithEmailAndPassword(correo, contrasena)
    alt Credenciales validas
        Auth-->>App: Sesion iniciada
        Auth-->>Gate: authStateChanges emite User
        Gate-->>U: Muestra HomeScreen
        App->>DB: Leer users/uid (role)
        DB-->>App: role
        App-->>U: Tarjeta Coaching solo si role = entrenador
    else Credenciales invalidas
        Auth-->>App: FirebaseAuthException
        App-->>U: Mostrar mensaje de error
    end
```
