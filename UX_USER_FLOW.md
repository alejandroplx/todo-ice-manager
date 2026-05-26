# UX Flow y Estructura Visual — Gestor de Tareas ICE

## Objetivo
Describir el flujo de usuario de la aplicación ToDo ICE Manager y la jerarquía de pantallas basada en Material UI para React.

## 1. Flujo de proceso: crear una tarea con ICE sugerido por IA

```mermaid
flowchart TD
  A[Acceso a la app] --> B[Vista principal - TaskList]
  B --> C[Botón + Nueva tarea]
  C --> D[Abrir PriorityModal]
  D --> E[Usuario añade título y descripción]
  E --> F[Botón "Calcular ICE"]
  F --> G[IA procesa la descripción]
  G --> H[Mostrar valores sugeridos Impact / Confidence / Ease]
  H --> I[Usuario revisa y ajusta sliders]
  I --> J[Confirmar creación de tarea]
  J --> K[Persistir tarea y cerrar modal]
  K --> L[TaskList actualizada con nueva tarea ordenada por ICE]
  H --> M[Error de IA] --> N[Mostrar mensaje y permitir ingreso manual]
```

### Explicación del flujo
- El usuario entra a la app y encuentra la `TaskList` con tareas ordenadas por ICE.
- Pulsando el botón `+ Nueva tarea`, se abre un modal basado en Material UI.
- En el modal se ingresa título y descripción; la IA sugiere los valores ICE.
- El usuario puede ajustar los sliders de `Impact`, `Confidence` y `Ease`.
- Tras confirmar, la tarea se guarda y la lista se reordena.

## 2. Diagrama de navegación del usuario

```mermaid
flowchart LR
  A[Navbar / AppBar]
  B[TaskList]
  C[TaskCard]
  D[PriorityModal]
  E[Snackbars / Mensajes]

  A --> B
  B --> C
  C --> D
  D --> E
  D --> B
  C --> E
```

### Jerarquía de pantallas y componentes principales
- `Navbar` / `AppBar`
  - Logotipo / nombre de la app
  - Botón `+ Nueva tarea`
  - Indicador de estado de IA (opcional)
- `TaskList`
  - Lista ordenada de tarjetas de tarea
  - Sección de tareas pendientes y completadas
- `TaskCard`
  - Título
  - `ICE Score` visible
  - Barra de prioridad
  - Acciones: editar, eliminar, marcar completado
- `PriorityModal`
  - Formulario de título y descripción
  - Sección de IA: botón `Calcular ICE`, estado de carga y resultado
  - `IceSliders`: sliders para `Impact`, `Confidence`, `Ease`
  - Botones `Guardar` / `Cancelar`

## 3. Pantallas principales

1. **Pantalla principal**
   - `Navbar` superior con acción rápida `+ Nueva tarea`
   - `TaskList` central con tarjetas MUI `Card`
   - Filtro implícito por orden ICE
2. **Modal de prioridad**
   - `Dialog` MUI con formulario
   - `TextField` para título y descripción
   - Botón `Calcular ICE` en `Button`
   - Resultado en `Chip` o `Typography`
   - Sliders MUI para ajuste fino
3. **Pantalla de confirmación**
   - Estado dentro del modal: `Guardar` cierra modal y retorna a lista
   - Mensaje `Snackbar` de confirmación

## 4. Estilo visual basado en controles MUI
- Botones con variante `contained` para acciones primarias.
- `Cards` elevadas para cada tarea.
- `Slider` con `valueLabelDisplay="auto"` para ICE.
- `Typography` con jerarquía clara: `h5`, `body1`, `caption`.
- `Dialog` centrado con padding y separación.

## 5. Imagen de pantallas
La imagen `UX_SCREENS.png` muestra:
- Barra superior con `Navbar`
- Pantalla principal `TaskList`
- `TaskCard` con score ICE y acciones
- `PriorityModal` con controles MUI y sliders
