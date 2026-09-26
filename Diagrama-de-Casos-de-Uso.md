"""mermaid"""
actor Jugador
actor Entrenador
actor Administrador

package "BowlingPro - Sistema Core" {
  usecase "Registrarse" as UC1
  usecase "Iniciar Sesión" as UC2
  usecase "Registrar Lanzamiento" as UC3
  usecase "Consultar Puntaje (Motor)" as UC4
  usecase "Ver Historial y Estadísticas" as UC5
  usecase "Ver Progreso del Grupo" as UC6
  usecase "Gestionar Lecciones" as UC7
}

Jugador --> UC1
Jugador --> UC2
Jugador --> UC3
Jugador --> UC4
Jugador --> UC5

Entrenador --> UC2
Entrenador --> UC6

Administrador --> UC2
Administrador --> UC7

UC3 ..> UC4 : <<include>>