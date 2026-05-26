# Guía de desarrollo — React + TypeScript + Material UI (Clean Code)

Propósito: proporcionar normas concisas y accionables para desarrollar la aplicación ToDo ICE Manager usando React, TypeScript y Material UI, siguiendo principios de Clean Code y minimizando dependencias.

## Principios generales
- **Simplicidad:** priorizar la solución más simple que funcione.
- **Cohesión:** cada componente tiene una única responsabilidad.
- **Legibilidad:** código explícito y fácil de leer; evita trucos innecesarios.
- **Tipado estricto:** usar `strict` en TypeScript y tipos explícitos para `props`, estados y API.
- **Pocas dependencias:** únicamente React, MUI, Vite, TypeScript y herramientas de calidad (ESLint/Prettier). Evitar Redux/RTK salvo que la complejidad lo justifique.

## Stack recomendado
- React (Vite)
- TypeScript (config: `strict: true`)
- Material UI (MUI v5+)
- Persistencia local: `localStorage` mediante hooks personalizados
- Linter/formatter: `ESLint` + `Prettier` (config mínima)

## Estructura de carpetas (sugerida)

src/
- assets/                — imágenes y fonts
- components/            — componentes puros (presentational)
  - ui/                  — átomos/molecules reutilizables (Buttons, Inputs)
  - layout/              — componentes de layout (Header, Container)
- containers/            — componentes conectados al estado (TaskListContainer)
- hooks/                 — hooks reutilizables (`useTasks`, `useIceCalculator`)
- pages/                 — vistas (si se usan rutas)
- services/              — llamadas a APIs externas y adaptadores (IA)
- stores/                — contextos y reducers (app-wide state)
- types/                 — tipos TypeScript compartidos (`Task`, `AppState`)
- utils/                 — funciones utilitarias puras
- theme/                 — tema MUI y tokens de diseño
- App.tsx
- main.tsx

Racional: separar `components` (presentational) de `containers` (logica/estado) facilita pruebas y reutilización.

## División en componentes
- Atómicos (`components/ui`): `IconButton`, `TextField`, `Slider`, `Badge` — envueltos para añadir tokens de diseño.
- Moleculas: `TaskCard`, `TaskForm`, `IceSliders`.
- Organismos / Containers (`containers`): `TaskListContainer` orquesta `useTasks` y pasa props a `TaskList`.
- Layouts: `AppShell`, `Header`, `SidePanel` (para crear/editar tarea).

Convención de nombres: archivos `PascalCase.tsx` para componentes y `useCamelCase.ts` para hooks.

## Gestión del estado
- Preferir: React Context + `useReducer` para estado global (tareas). Ventajas: cero dependencias extra, debugeable.
- Local state: `useState` para UI local (modales, inputs no persistentes).
- Hook principal: `useTasks()` (encapsula `useReducer`, efectos de persistencia y API de acciones).
- Hook para IA: `useIceCalculator()` (maneja `loading`, `error`, resultado). No mezclar lógica de IA con `useTasks`.
- Persistencia: middleware interno en `useTasks` que sincroniza con `localStorage` en cambios.

Recomendación alternativa ligera: si se requiere estado compartido simple, usar `useContext` con un objeto que exponga acciones, evitando prop drilling.

### Estructura de `useReducer` (sugerida)
- State: `{ tasks: Task[] }`
- Actions: `ADD_TASK`, `UPDATE_TASK`, `DELETE_TASK`, `TOGGLE_COMPLETE`, `HYDRATE_TASKS`

## Tipos TypeScript clave

```ts
export type Task = {
  id: string;
  title: string;
  description?: string;
  impact: number;
  confidence: number;
  ease: number;
  iceScore: number;
  completed: boolean;
  createdAt: string;
}
```

Definir interfaces para hooks y props: `TaskCardProps`, `TaskFormProps`, `UseTasksReturn`.

## Material UI — pautas de uso
- Centralizar tokens en `theme/` y usar `ThemeProvider`.
- Preferir componentes MUI: `Card`, `Slider`, `TextField`, `Button`, `Snackbar`.
- Evitar CSS global; usar `sx` y el sistema de theming de MUI.
- Alojar estilos complejos en `styled()` o pequeñas utilidades en `components/ui`.

## Normas de estilo y Clean Code prácticas
- Componentes pequeños: máximo ~150 líneas preferible; si crece, separar.
- Props: tiparlas siempre y documentar con nombres claros.
- Evitar lógica asíncrona en render: usar efectos y hooks.
- Nombres explícitos: `calculateIceScore` mejor que `calc`.
- No duplicar lógica: extraer utilidades puras a `utils/`.
- Tests: priorizar pruebas unitarias de hooks y utilidades.

## Convenciones de commits y PRs (breve)
- Mensajes de commit claros: `feat(tasks): add task creation`.
- PR pequeño y enfocado; describir cambios y pasos de prueba.

## Accesibilidad y buenas prácticas UI
- Usar `aria-label` en botones sin texto.
- Contraste suficiente en colores del tema.
- Teclado: permitir crear/confirmar acciones con Enter/Escape en modales.

## Ejemplos rápidos

`useTasks` — API esperada:

```ts
type UseTasksReturn = {
  tasks: Task[];
  addTask: (t: Omit<Task,'id'|'createdAt'|'iceScore'>) => void;
  updateTask: (id: string, patch: Partial<Task>) => void;
  deleteTask: (id: string) => void;
  calculateAndSetIce: (id: string, desc: string) => Promise<void>;
}
```

`calculateIceScore` — util puro:

```ts
export const calculateIceScore = (impact:number, confidence:number, ease:number) =>
  (impact * confidence * ease) / 100;
```

## Minimizar librerías
- Evitar Redux, MobX o Zustand salvo necesidad real.
- Para llamadas a la IA, un wrapper simple en `services/ia.ts` y `fetch` es suficiente.

## Checklist de entrega (rápido)
- [ ] `tsconfig.json` con `strict:true`
- [ ] `ESLint` + `Prettier` configurados
- [ ] `Tema MUI` definido en `theme/`
- [ ] Hooks `useTasks` y `useIceCalculator` implementados y testeados
- [ ] Componentes `TaskCard`, `TaskList`, `TaskForm` implementados según convención

---

Referencias: tomar como entrada el alcance funcional en [MVP_SCOPE.md](MVP_SCOPE.md) y mantener esta guía como la fuente de normas de implementación.
