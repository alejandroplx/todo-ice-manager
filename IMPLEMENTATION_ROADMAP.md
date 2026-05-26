# Plan de implementación — ToDo ICE Manager (6-8 tareas)

Proyecto: Gestor de Tareas con priorización ICE mediante IA  
Stack: React + TypeScript + Material UI + Vite  
Duración estimada: 40-60 horas de desarrollo

---

## Task 1: Setup inicial y configuración del proyecto

**Objetivo:** Establecer la base del proyecto con herramientas y estructura correcta.

**Alcance:**
- Crear proyecto Vite con React + TypeScript
- Instalar Material UI (MUI v5+), ESLint, Prettier
- Configurar `tsconfig.json` con `strict: true`
- Crear estructura de carpetas según guía (src/components, src/hooks, src/types, src/theme, src/services, etc.)
- Definir tema MUI centralizado (colores, tipografía, espaciado)

**Criterios de aceptación:**
- [ ] Proyecto ejecutable sin errores
- [ ] Estructura de carpetas lista
- [ ] ESLint y Prettier configurados y ejecutándose
- [ ] Tema MUI aplicado globalmente

**Dependencias:** Ninguna
**Bloqueador:** Ninguno

---

## Task 2: Tipos TypeScript y utilidades compartidas

**Objetivo:** Definir los tipos base y funciones puras del proyecto.

**Alcance:**
- Crear archivo `src/types/Task.ts` con interfaz `Task` (id, title, description, impact, confidence, ease, iceScore, completed, createdAt)
- Crear archivo `src/utils/iceCalculator.ts` con función pura `calculateIceScore(impact, confidence, ease)`
- Crear archivo `src/utils/taskHelpers.ts` con funciones auxiliares (sortByIceScore, filterCompleted, etc.)
- Crear archivo `src/utils/validation.ts` con validaciones (título no vacío, valores 1-10, etc.)
- Crear archivo `src/utils/id.ts` para generar UUIDs

**Criterios de aceptación:**
- [ ] Tipos exportados y utilizables
- [ ] `calculateIceScore` calcula correctamente: (impact × confidence × ease) / 100
- [ ] Helpers de ordenamiento funcionan
- [ ] Validaciones previenen datos inválidos

**Dependencias:** Task 1
**Bloqueador:** Ninguno

---

## Task 3: Hooks personalizados — `useTasks` con persistencia

**Objetivo:** Implementar la lógica de estado central con localStorage.

**Alcance:**
- Crear hook `src/hooks/useTasks.ts` con `useReducer` interno
- Implementar reducer con acciones: `ADD_TASK`, `UPDATE_TASK`, `DELETE_TASK`, `TOGGLE_COMPLETE`, `HYDRATE_TASKS`
- Implementar sincronización con `localStorage` (guardar en cambios, cargar al montar)
- Exponer acciones: `addTask()`, `updateTask()`, `deleteTask()`, `toggleComplete()`, `hydrate()`
- Tipar correctamente la API del hook

**Criterios de aceptación:**
- [ ] Hook exporta `tasks` y funciones de acción
- [ ] localStorage se sincroniza en cada cambio
- [ ] Al recargar página, las tareas persisten
- [ ] No hay memory leaks
- [ ] Tests unitarios del reducer pasan

**Dependencias:** Task 1, Task 2
**Bloqueador:** Ninguno

---

## Task 4: Hook secundario — `useIceCalculator` para llamadas a IA

**Objetivo:** Encapsular la lógica de integración con API de IA.

**Alcance:**
- Crear hook `src/hooks/useIceCalculator.ts`
- Crear servicio `src/services/iaService.ts` con adaptador para Gemini o Groq
- Implementar llamada a API con prompt estandarizado
- Manejo de estados: `loading`, `error`, `result`
- Retry automático en caso de fallo
- Timeout de 30 segundos
- Parseo robusto del JSON de respuesta

**Criterios de aceptación:**
- [ ] Hook retorna `{ loading, error, calculateIce }` function
- [ ] `calculateIce(description)` devuelve `Promise<{ impact, confidence, ease }>`
- [ ] Maneja errores de red y parseo gracefully
- [ ] Muestra mensajes de error claros al usuario
- [ ] Tests cubren casos de éxito y error

**Dependencias:** Task 1, Task 2
**Bloqueador:** API key configurada (variables de entorno)

---

## Task 5: Componentes presentacionales de UI (MUI)

**Objetivo:** Construir componentes reutilizables basados en Material UI.

**Alcance:**
- Crear componente `TaskCard.tsx`: tarjeta con título, ICE Score, barra visual de prioridad, acciones (editar, eliminar, completar)
- Crear componente `TaskList.tsx`: lista de tarjetas ordenadas por ICE Score
- Crear componente `TaskForm.tsx`: formulario con campos título y descripción
- Crear componente `IceSliders.tsx`: tres sliders para Impact, Confidence, Ease (1-10)
- Crear componente `IceCalculatorButton.tsx`: botón "Calcular ICE" + indicador de carga
- Componentes auxiliares: `ScoreBar.tsx`, `TaskActions.tsx`

**Criterios de aceptación:**
- [ ] Componentes renderean correctamente con props tipadas
- [ ] TaskCard muestra score y acciones funcionales
- [ ] TaskList ordena por ICE descendente
- [ ] Sliders son interactivos y muestran valores en tiempo real
- [ ] Estilo basado en MUI theme centralizado

**Dependencias:** Task 1, Task 2
**Bloqueador:** Ninguno

---

## Task 6: Modal de creación/edición y orquestación de estado

**Objetivo:** Conectar formulario, IA y estado para permitir crear/editar tareas.

**Alcance:**
- Crear componente `PriorityModal.tsx`: Dialog MUI con TaskForm, IceSliders, IceCalculatorButton
- Estados internos: modo "crear" vs "editar", valores de input en construcción
- Llamar a `useTasks.addTask()` o `useTasks.updateTask()` al guardar
- Llamar a `useIceCalculator()` para sugerir valores
- Validar antes de guardar (título no vacío, valores entre 1-10)
- Manejo de cancelación y cierre modal

**Criterios de aceptación:**
- [ ] Modal se abre al pulsar "+ Nueva tarea"
- [ ] Usuario ingresa título y descripción
- [ ] Botón "Calcular ICE" llama a IA y rellena sliders
- [ ] Usuario puede ajustar valores manualmente
- [ ] Guardado valida y cierra modal
- [ ] TaskList actualiza correctamente

**Dependencias:** Task 3, Task 4, Task 5
**Bloqueador:** Hook `useTasks` y `useIceCalculator` funcionando

---

## Task 7: Componentes contenedores y App principal

**Objetivo:** Ensamblar todo en la aplicación principal.

**Alcance:**
- Crear componente `Navbar.tsx`: AppBar MUI con título y botón "+ Nueva tarea"
- Crear componente `TaskListContainer.tsx`: orquesta `useTasks` y renderiza TaskList + PriorityModal
- Crear `App.tsx`: envuelve todo con MUI ThemeProvider
- Crear `main.tsx`: punto de entrada
- Context Provider (si es necesario) para compartir estado
- Snackbar de feedback (crear, editar, eliminar, error)

**Criterios de aceptación:**
- [ ] App renderiza sin errores
- [ ] Navbar visible y funcional
- [ ] TaskList carga tareas desde localStorage
- [ ] Modal se abre/cierra correctamente
- [ ] Snackbars muestran feedback de acciones

**Dependencias:** Task 5, Task 6
**Bloqueador:** Todos los componentes presentes

---

## Task 8: Integración de IA, tests y pulido final

**Objetivo:** Validar flujo completo, agregar tests y optimizaciones.

**Alcance:**
- Configurar variables de entorno para API de IA
- Tests unitarios: `calculateIceScore.test.ts`, `useTasks.test.ts`, `useIceCalculator.test.ts`
- Tests de integración: crear tarea con IA, editar, eliminar
- Manejo de errores: fallback a input manual si IA falla
- Optimizaciones: `useMemo` para ordenamiento, `useCallback` para acciones
- Indicador de estado de carga global (opcional)
- Validación de tipos con TypeScript (ejecutar `tsc --noEmit`)
- Testing de accesibilidad (aria-labels en botones)

**Criterios de aceptación:**
- [ ] Tests unitarios pasan (min. 80% cobertura)
- [ ] Flujo "Crear tarea → IA → Guardar → Lista actualizada" funciona end-to-end
- [ ] Error handling robusto (API caída, timeout, parseo JSON inválido)
- [ ] `npm run build` no genera errores
- [ ] TypeScript strict mode pasa
- [ ] Lighthouse score > 90 en performance
- [ ] App totalmente funcional sin bugs conocidos

**Dependencias:** Todas las anteriores
**Bloqueador:** Acceso a API de IA

---

## Orden de ejecución recomendado

**Secuencial crítico:**
1. Task 1 (Setup)
2. Task 2 (Tipos)
3. Task 3 (useTasks)
4. Task 4 (useIceCalculator)

**Parallelizable (después de Task 1-2):**
- Task 5 (Componentes)
- Task 6 (Modal) — pero depende de Task 3 y 4

**Secuencial final:**
7. Task 7 (App)
8. Task 8 (Tests y pulido)

---

## Métricas y checkpoints

| Task | Horas estimadas | Check-in |
|------|-----------------|----------|
| 1 | 2-3h | Proyecto ejecutable |
| 2 | 3-4h | Tipos y utils testeados |
| 3 | 6-8h | Hook con localStorage funcionando |
| 4 | 5-6h | IA integrada y manejo de errores |
| 5 | 6-8h | Componentes MUI renderizando |
| 6 | 6-8h | Modal completo y validaciones |
| 7 | 4-5h | App ensamblada |
| 8 | 4-6h | Tests y optimizaciones |
| **Total** | **40-48h** | |

---

## Referencias y dependencias externas

- [MVP_SCOPE.md](MVP_SCOPE.md) — funcionalidades del MVP
- [REACT_TYPESCRIPT_MUI_GUIDELINES.md](REACT_TYPESCRIPT_MUI_GUIDELINES.md) — normas de desarrollo
- [UX_USER_FLOW.md](UX_USER_FLOW.md) — flujo de usuario
- [MUI Docs](https://mui.com/) — componentes y theming
- API: Google Gemini (gemini-2.0-flash) o Groq (llama-3.3-70b-versatile)
