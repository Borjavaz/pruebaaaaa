# Simón Dice - Juego de Memoria

## 🎯 Objetivo del Juego
Aplicación Android del clásico juego Simón Dice donde el jugador debe memorizar y repetir secuencias de colores y sonidos que aumentan en dificultad.

## 🏗️ Arquitectura
La aplicación sigue el patrón **MVVM (Model-View-ViewModel)** con los siguientes componentes:

### Model (Datos.kt)
- `Datos`: Objeto singleton que gestiona el estado del juego
- `GameState`: Clase sellada que representa todos los estados posibles del juego
- `Colores`: Enum con los colores del juego y sus propiedades

### ViewModel (VM.kt)
- `VM`: Gestiona la lógica de negocio, estados del juego y comunicación con la UI
- Utiliza `StateFlow` para estados reactivos
- Implementa corrutinas para operaciones asíncronas

### View (UI.kt)
- `SimonDiceUI`: Composable principal que organiza la interfaz
- Componentes modulares y reutilizables
- Observa los estados del ViewModel de forma reactiva

## 🎨 Características Técnicas

### Estados del Juego
- `Inicio`: Estado inicial, esperando inicio
- `Preparando`: Preparando nueva partida
- `MostrandoSecuencia`: Simón muestra la secuencia
- `EsperandoJugador`: Turno del jugador
- `ProcesandoInput`: Procesando input del jugador
- `SecuenciaCorrecta`: Secuencia completada correctamente
- `GameOver`: Fin del juego

### Reactividad
- Todos los estados de UI se exponen mediante `StateFlow`
- La UI se actualiza automáticamente con los cambios de estado
- Separación clara entre estado y eventos

### Corrutinas
- Uso de `viewModelScope` para operaciones asíncronas
- `delay()` para temporizaciones cancelables
- Respeto del ciclo de vida de Android

## 🚀 Instrucciones de Compilación

1. **Requisitos**
    - Android Studio Arctic Fox o superior
    - Android SDK 21+
    - Kotlin 1.5+

2. **Ejecución**
    - Clona el repositorio
    - Abre el proyecto en Android Studio
    - Ejecuta en emulador o dispositivo físico

3. **Testing**
    - Ejecuta `VMTest` para tests unitarios
    - Cobertura >80% del ViewModel

## 📱 Funcionalidades
- ✅ Secuencias de colores con feedback visual
- ✅ Sistema de rondas progresivas
- ✅ Gestión de récords
- ✅ Estados de juego claramente definidos
- ✅ Interfaz responsive con Jetpack Compose
- ✅ Tests unitarios completos

## 🎵 Sonidos (Por Implementar)
Los tonos musicales están definidos pero requieren implementación de reproducción de audio.