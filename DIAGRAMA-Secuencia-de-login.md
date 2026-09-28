```mermaid
sequenceDiagram
    actor U as Usuario
    participant A as App Movil
    participant F as Firebase Auth
    participant G as AuthGate
    participant D as Firestore users
    U->>A: Ingresa correo y contrasena
    A->>F: signInWithEmailAndPassword(correo, contrasena)
    alt Credenciales validas
        F-->>A: Sesion iniciada
        F-->>G: authStateChanges emite User
        G-->>U: Muestra HomeScreen
        A->>D: Leer users/uid (role)
        D-->>A: role
        A-->>U: Tarjeta Coaching solo si role = entrenador
    else Credenciales invalidas
        F-->>A: FirebaseAuthException
        A-->>U: Mostrar mensaje de error
    end
```
