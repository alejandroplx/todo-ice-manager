# Alcance Funcional — MVP: Gestor de Tareas Inteligente con Modelo ICE

**Proyecto:** ToDo ICE Manager  
**Stack:** React (Vite) · LocalStorage · API de IA gratuita  
**Contexto:** Proyecto de curso de React — complejidad mínima, máximo aprendizaje

---

## ¿Qué es el modelo ICE?

ICE es un framework de priorización que evalúa cada tarea con tres ejes:

| Eje | Pregunta | Rango |
|-----|----------|-------|
| **I**mpact (Impacto) | ¿Cuánto valor genera completarla? | 1 – 10 |
| **C**onfidence (Confianza) | ¿Qué tan seguro estás de que funcionará? | 1 – 10 |
| **E**ase (Facilidad) | ¿Qué tan fácil es ejecutarla? | 1 – 10 |

**Fórmula:** `ICE Score = (Impact × Confidence × Ease) / 100`

El puntaje resultante se usa para ordenar automáticamente la lista de tareas de mayor a menor prioridad.

---

## Funcionalidades incluidas en el MVP

### 1. Gestión básica de tareas (CRUD)

- **Crear tarea** con los campos:
  - Título (texto corto, obligatorio)
  - Descripción (texto libre, opcional — se usa para calcular ICE con IA)
- **Editar tarea** — título, descripción y scores ICE
- **Eliminar tarea** — con confirmación inline: al pulsar "Eliminar" aparecen los botones "Confirmar" y "Cancelar" en la misma tarjeta (estado condicional con `useState`)
- **Marcar como completada** — toggle checkbox, la tarea se mueve visualmente al final de la lista

### 2. Cálculo automático de ICE mediante IA

- El usuario escribe la descripción de la tarea y presiona **"Calcular ICE"**
- La app envía la descripción a una API de IA gratuita (Gemini Flash o Groq)
- La IA devuelve los tres valores (Impact, Confidence, Ease) en formato JSON
- Los campos de puntuación se rellenan automáticamente; el usuario puede ajustarlos antes de guardar

**Prompt enviado a la IA (ejemplo):**
```
Eres un experto en productividad. Dada la siguiente descripción de una tarea,
devuelve SOLO un JSON con tres valores enteros del 1 al 10:
{ "impact": X, "confidence": X, "ease": X }

Tarea: "<descripción del usuario>"
```

**Posibles APIs gratuitas:**
- Google Gemini Flash (`gemini-2.0-flash`) — clave gratuita en AI Studio
- Groq (`llama-3.3-70b-versatile`) — clave gratuita en console.groq.com

### 3. Scores ICE editables manualmente

- Si el usuario no quiere usar IA, puede ingresar los tres valores manualmente con sliders o inputs numéricos (rango 1–10)
- El score ICE final se recalcula en tiempo real al cambiar cualquier valor

### 4. Lista de tareas ordenada por ICE

- Las tareas pendientes se muestran ordenadas de mayor a menor ICE Score
- Las tareas completadas aparecen al final con estilo atenuado (opacidad reducida, tachado en el título)
- Cada tarjeta muestra: título, ICE Score, barra visual de progreso proporcional al score

### 5. Persistencia en LocalStorage

- Al crear, editar, eliminar o completar una tarea, el estado se sincroniza automáticamente con `localStorage`
- Al recargar la página, las tareas se restauran desde `localStorage`
- No requiere ningún servidor ni base de datos

### 6. UI / experiencia de uso

- Vista única (single page) — sin rutas
- Formulario de creación/edición en un panel lateral simple
- Indicador de carga mientras la IA calcula los scores
- Manejo de error básico si la API falla (mensaje de texto, no pantalla de error)
- Layout fijo centrado de ancho máximo 800px — sin breakpoints ni media queries

---

## Funcionalidades explícitamente excluidas

| Funcionalidad | Razón de exclusión |
|---------------|-------------------|
| Backend / API propia | Fuera del alcance del curso |
| Autenticación | Añade complejidad no relevante |
| Persistencia real (DB) | LocalStorage es suficiente para el MVP |
| Paginación | La lista es corta en un contexto de curso |
| Multiusuario | Un solo contexto de navegador |
| Tags / etiquetas | Aumentaría la UI sin añadir valor al aprendizaje de ICE |
| Filtros avanzados | Solo el ordenamiento por ICE es necesario |
| Historial de cambios | Complejidad innecesaria |

---

Ver la guía de implementación y normas en [REACT_TYPESCRIPT_MUI_GUIDELINES.md](REACT_TYPESCRIPT_MUI_GUIDELINES.md). Estas secciones (estructura de datos, componentes y hooks) fueron trasladadas allí para evitar duplicación.

---

## Criterios de aceptación del MVP

- [ ] Se puede crear una tarea con título y descripción
- [ ] Al pulsar "Calcular ICE" la IA sugiere los tres valores
- [ ] Los valores ICE se pueden ajustar manualmente antes de guardar
- [ ] El ICE Score se muestra calculado en la tarjeta de la tarea
- [ ] La lista se ordena automáticamente por ICE Score descendente
- [ ] Las tareas se pueden marcar como completadas y pasan al fondo de la lista
- [ ] Las tareas se pueden editar y eliminar
- [ ] Al recargar la página, las tareas persisten

---

## Conceptos de React que cubre el proyecto

- `useState` y `useEffect` — estado local y sincronización con localStorage
- `useCallback` / `useMemo` — optimización del ordenamiento
- Hooks personalizados — `useTasks`, `useIceCalculator`
- Lifting state up — estado compartido entre componentes
- Props y composición de componentes
- Fetch a API externa desde el cliente
- Manejo de estados asíncronos (loading, error, success)
- Renderizado condicional y listas con `key`
