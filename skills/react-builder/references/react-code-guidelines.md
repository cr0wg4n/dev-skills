<!-- Generated from docs/guidelines/react-code-guidelines.md by scripts/sync-guidelines.sh. Do not edit. -->

# React Code Guidelines

Version: 1.0.0  Last updated: 2026-12-20

These rules target React 19 with function components and TypeScript. They are framework-neutral: they apply to Vite, Remix, Next.js, or any other setup. Sources: the official [react.dev](https://react.dev) docs (Rules of React, You Might Not Need an Effect, Choosing the State Structure, React Compiler), the `eslint-plugin-react-hooks` rule set, and widely shared community practice (state colocation, testing at the user level, network-boundary mocking).

## 1. Naming

These rules are shared with the Vue and TypeScript guidelines and must stay identical in all three documents.

- Use camelCase for variables, functions, and parameters.
- Use PascalCase for classes, interfaces, types, enums, and components.
- Use UPPER_SNAKE_CASE for module-level constants that never change.
- Use PascalCase for enum names and enum members, e.g. `UserRole.Admin`.
- Use lowercase strings for string literal union members, e.g. `'asc' | 'desc'`.
- Prefix boolean variables and props with `is`, `has`, `can`, or `should`, e.g. `isActive`, `hasPermission`.
- Use descriptive names that state the purpose. Avoid abbreviations unless they are widely understood.
- Use `function` declarations for named functions and methods. Use arrow functions for inline callbacks.
- Name files in lowercase, with the file's type as a middle segment: `.util.ts`, `.service.ts`, `.store.ts`, `.schema.ts`, `.type.ts`. For example: `http.service.ts`, `date.util.ts`, `auth.store.ts`, `login.schema.ts`, `auth.type.ts`.
- Name composables `useX.ts` after their purpose, e.g. `useForm.ts`, `useAuth.ts`.

### React-specific naming

- Name component files in PascalCase after the component they export, one component per file: `UserCard.tsx`. Name hook files `useX.ts` (`.tsx` only if they contain JSX, which they should not).
- Name hooks `useX`. A function that calls no hooks is not a hook, so do not give it the `use` prefix.
- Name event handlers `handleX` inside a component, e.g. `handleSubmit`.
- Name callback props `onX` and describe the outcome, e.g. `onTodoDelete`, `onModalClose`.
- Name context objects `XContext` and their provider component `XProvider`.
- Name components with the highest-level word first and a descriptive modifier last, e.g. `UserProfileBadge`, `SearchButtonClear`.

## 2. Code Structure and Organization

- Use function components only. Do not write new class components. The exception is an error boundary, which still needs a class (or a library such as `react-error-boundary`).
- Organize by feature, not by file type. Each feature owns its components, hooks, services, types, and tests. Put code used by several features in a shared `core/` (or `shared/`) folder.
- Follow the folder structure below as a general guideline. Adjust it to the needs of the project.

```
  src/
  ├── app/                        # Bootstrap: main.tsx, App.tsx, providers, router
  ├── core/                       # Shared between features
  │   ├── components/             # Generic UI (Button, Modal, Input)
  │   ├── hooks/                  # usePagination.ts, useDebouncedValue.ts
  │   ├── services/               # http.service.ts, storage.service.ts
  │   ├── types/                  # common.type.ts
  │   ├── constants/
  │   └── utils/                  # date.util.ts, format.util.ts
  │
  ├── features/
  │   └── products/
  │       ├── components/         # ProductCard.tsx, ProductList.tsx
  │       ├── hooks/              # useProducts.ts
  │       ├── services/           # product.service.ts
  │       ├── types/              # product.type.ts
  │       ├── pages/              # ProductsPage.tsx
  │       └── index.ts            # The feature's public API
  │
  └── assets/
```

- `index.ts` is the feature's public API: code in other features imports from it. Code inside the same feature imports from the file that defines the symbol. Do not re-export everything from a barrel file, because it pulls unused code into bundles and hurts tree-shaking.
- Use this order inside a component:
  1. Props destructuring and type
  2. State (`useState`, `useReducer`) and context
  3. Custom hooks
  4. Derived values
  5. Event handlers
  6. Effects
  7. Early returns (loading, error, empty)
  8. The returned JSX
- When a file grows too long (for example, more than 250 lines) or a component does several unrelated jobs, split it into smaller components, hooks, services, or utilities.
- Never define a component inside another component. It is a new component type on every render, so React destroys and recreates its DOM and state each time. Define it at module level and pass data as props.

## 3. Purity and the Rules of React

React assumes components and hooks follow these rules. Breaking them causes bugs that are hard to trace, and breaks the React Compiler's optimizations.

- Keep components and hooks pure. The same props, state, and context must produce the same JSX. Do not read or write `Math.random()`, `Date.now()`, or mutable module variables during render.
- Do not perform side effects during render (network calls, subscriptions, DOM changes, logging to external systems). Run them in event handlers or in effects.
- Never mutate props, state, context values, or the values a hook returns. Create a new object or array instead:
```tsx
// Wrong: mutates state, React sees no change
todos.push(newTodo);
setTodos(todos);

// Right
setTodos([...todos, newTodo]);
```
- Never mutate a value after passing it to JSX.
- Call hooks only at the top level of a component or custom hook. Never call them inside conditions, loops, nested functions, `try`/`catch`, or after an early `return`.
- Call hooks only from components and other hooks. Never from plain functions or class components.
- Never call a component as a function (`Profile()`). Render it as JSX (`<Profile />`).
- Never pass hooks around as values or call them dynamically.
- Wrap the app in `<StrictMode>` in development, and fix what it reveals. It runs renders and effects twice to surface impure components and missing effect cleanup.
- Enable `eslint-plugin-react-hooks` with its `recommended` preset (it includes `rules-of-hooks`, `exhaustive-deps`, and the React Compiler rules). Do not disable its rules with `eslint-disable` comments. Fix the code.

## 4. Props and Component Design

- Define a named type or interface for the props, with the name `XProps`, and type the parameter with it. Destructure props in the parameter list:
```tsx
interface TodoListProps {
  todos: Array<Todo>;
  isLoading: boolean;
  onTodoDelete: (id: number) => void;
}

function TodoList({ todos, isLoading, onTodoDelete }: TodoListProps) {
  ...
}
```
- Do not use `React.FC`. Type the props and let the return type be inferred.
- Set default values with default parameters in the destructuring, not with `defaultProps` (removed for function components in React 19).
- In React 19, `ref` is a regular prop on function components. Do not use `forwardRef` in new code.
- Keep the props API small. A component with more than about seven props, or several boolean flags that change its look, needs to be split or to use composition.
- Prefer composition over configuration. Accept `children` or named slot props (`header`, `footer`) instead of adding a prop for every variation.
- Model mutually exclusive props with a discriminated union, so impossible combinations do not compile.
- Avoid prop drilling. Passing a prop through more than two levels that do not use it is a sign to use composition (pass the element as `children`), context, or a store.
- Do not copy props into state. A `useState(props.value)` ignores later changes to `props.value`. Use the prop directly, or derive from it. If you need initial-only state, name the prop `initialValue`.
- Do not use an index or other unstable value as a `key` for lists that can be reordered, filtered, or inserted into. Use a stable, unique ID from the data.
- Use the `key` prop to reset a component's state when its identity changes, e.g. `<Profile key={userId} />`, instead of writing an effect that resets state.
- Use the container/presentational split. Containers fetch data and own state. Presentational components render from props and are easy to test.
- Render explicit loading, error, and empty states for async data, so the UI never shows blank or stale content by accident.
- Use `Suspense` for loading states and error boundaries for render errors. Place boundaries around independent regions, not only at the app root, so one failure does not blank the page.

## 5. State

- Keep state minimal. Store the smallest data that describes the UI, and derive everything else during render.
- Do not store values that can be computed from props or other state. Redundant state goes out of sync:
```tsx
// Wrong: fullName is redundant state kept in sync by an effect
const [fullName, setFullName] = useState('');
useEffect(() => setFullName(`${firstName} ${lastName}`), [firstName, lastName]);

// Right
const fullName = `${firstName} ${lastName}`;
```
- Store an ID, not a copy of the selected object. `selectedId` plus the list avoids stale duplicates.
- Group state that changes together into one object or `useReducer`. Avoid several booleans that can contradict each other (`isLoading`, `isError`, `isSuccess`); use one `status` value with a string union.
- Avoid deeply nested state. Normalize it (by ID) or flatten it, so updates do not need deep copies.
- Colocate state. Keep it in the closest component that needs it. Lift it up only when siblings need to share it. Lifting too high re-renders large trees for no reason.
- Use `useReducer` when the next state depends on several kinds of actions or when updates are complex. Use `useState` otherwise.
- When the next state depends on the previous one, use the updater form: `setCount(c => c + 1)`.
- Pass an initializer function for expensive initial state: `useState(() => parse(data))`, not `useState(parse(data))`.
- Choose the right tool for the kind of state:

| State kind | Tool |
|------------|------|
| Local UI state | `useState` / `useReducer` |
| Server data (fetched, cached, synced) | A data library such as TanStack Query or SWR, or the framework's loader/Server Component data |
| Shared client state used across features | Context for low-frequency values (theme, locale, auth); a store such as Zustand or Redux Toolkit for frequently changing state |
| URL-derived state (filters, pagination, tabs) | The URL (search params), not `useState` |
| Form state | A form library (React Hook Form) or React 19 form Actions |

- Do not keep server data in global client state by hand. Fetching, caching, deduplication, and retries are the data library's job.
- Do not put fast-changing values in context. Every consumer re-renders on each change. Split contexts by update frequency, and split state from dispatch.
- Do not subscribe to an external store with an effect and `useState`. Use `useSyncExternalStore` (or the store's own hook).

## 6. Effects

Effects synchronize a component with an external system (the network, a browser API, a third-party widget). They are an escape hatch, not a general tool.

- Do not use an effect to compute data for rendering. Calculate it during render.
- Do not use an effect to reset or adjust state when a prop changes. Use a `key`, or derive the value during render.
- Do not use an effect to respond to a user action. Put that logic in the event handler (a purchase `POST`, a notification, an analytics event for a click).
- Do not chain effects that set state to trigger other effects. Compute the next state in one event handler.
- Do not use an effect to notify a parent of a state change. Call the parent's callback in the same event handler that updates the state, or lift the state up.
- Do not fetch data with a bare `useEffect` in new code. It causes request waterfalls, race conditions, and no caching. Use a data library, the framework's data loading, or `use` with a promise created outside render. If you must use an effect, ignore stale responses with an `ignore` flag or `AbortController`:
```tsx
useEffect(() => {
  const controller = new AbortController();
  fetch(`/api/users/${userId}`, { signal: controller.signal })
    .then(r => r.json())
    .then(setUser)
    .catch(error => {
      if (error.name !== 'AbortError') setError(error);
    });
  return () => controller.abort();
}, [userId]);
```
- Every effect that starts something (subscription, timer, listener, connection, observer) must return a cleanup function that stops it.
- List every reactive value the effect reads in the dependency array. Do not suppress `exhaustive-deps`. If a dependency makes the effect run too often, change the code, not the dependency list: move the value inside the effect, move the function outside the component, or use `useEffectEvent` for logic that must read the latest values without re-triggering the effect.
- Do not use objects or functions created during render as dependencies, unless they are memoized or stable. They change on every render.
- Run one-time app initialization at module level or in the app entry point, not in a component's effect.
- Use `useLayoutEffect` only to measure the DOM before paint. It blocks painting.

## 7. Hooks and Custom Hooks

- Extract a custom hook when stateful logic is reused, or when a component mixes several concerns. A custom hook shares logic, not state: each call gets its own state.
- Give a hook one clear job and a small, stable API (an object for several return values, a tuple only for two).
- Do not wrap a single `useEffect` in a hook named `useMount` or `useUpdate`. Those hide the dependencies. Name hooks for what they do (`useOnlineStatus`, `useDocumentTitle`).
- Hooks must not render JSX or touch the DOM outside refs. Return data and functions, and let the component render.
- Memoize functions and objects that a hook returns only when consumers depend on their identity. Without the React Compiler, wrap returned functions in `useCallback`, so consumers can list them as dependencies.
- Use `useRef` for values that must persist across renders without causing one (timers, previous values, DOM nodes). Do not read or write `ref.current` during render, except for lazy initialization.
- Use `useId` for IDs that link labels and inputs, not `Math.random()` or a counter. The ID stays the same between server and client rendering.
- Use `useTransition` or `useDeferredValue` to keep input responsive when a state update triggers heavy rendering.
- For form submissions and mutations in React 19, use form `action`, `useActionState` for pending state and results, and `useOptimistic` for instant feedback. These replace hand-written `isSubmitting` state and `onSubmit` plumbing.
- Use `use(context)` or `use(promise)` when reading context conditionally or unwrapping a promise created outside render (for example, in a Server Component or a cached loader). Never create the promise during render.

## 8. Rendering and Performance

- Measure first. Use the React DevTools Profiler and the browser Performance panel before optimizing. See also the web performance guidelines, which apply to React too.
- Use the React Compiler (React 19, stable since v1.0) in new projects, and let it do the memoization. With it, do not write `useMemo`, `useCallback`, or `memo` by hand for performance. Keep them only where the compiler cannot help, such as a value used as an effect dependency that must stay referentially stable.
- Without the compiler, memoize deliberately: `memo` for components that re-render often with unchanged props, `useMemo` for measurably expensive calculations, `useCallback` for functions passed to memoized children. Do not memoize everything. Memoization has a cost and it breaks silently if one prop (an inline object, array, or function) changes every render.
- Move state down or lift content up (pass `children`) before reaching for `memo`. A component that receives its slow subtree as `children` does not re-render that subtree when its own state changes.
- Give every list item a stable, unique `key`. Virtualize long lists (for example with TanStack Virtual) and paginate large data sets.
- Split code by route and by heavy feature with `React.lazy` and `Suspense`. Do not lazy-load components needed for the first paint.
- Do not create new objects, arrays, or functions inline in JSX props for memoized children. Hoist constants out of the component.
- Avoid expensive work during render. Move heavy calculations to a web worker, or defer them with `useDeferredValue`.
- Use the `<Activity>` component to keep hidden UI mounted with preserved state, instead of rendering and unrendering it, when users switch back often.
- Avoid layout thrash in effects: batch DOM reads and writes.

## 9. Server Components and Hydration

Applies when the project uses a framework that supports React Server Components.

- Default to Server Components. Add `'use client'` only to the components that need state, effects, event handlers, or browser APIs, and place the boundary as deep in the tree as possible. Everything a client module imports becomes part of the client bundle.
- Props passed from a Server Component to a Client Component must be serializable (no functions, class instances, or symbols).
- Treat Server Functions (`'use server'`) as public HTTP endpoints. Validate their inputs, and check authentication and authorization inside each one.
- Do not pass secrets or whole database records to Client Components. Pass only the fields the UI needs.
- Make server rendering and the first client render produce identical output. Do not read `window`, `localStorage`, `Date.now()`, or `Math.random()` while rendering. A mismatch forces React to throw away server HTML and re-render. For client-only values, read them in an effect or with `useSyncExternalStore`.

## 10. Typing

See the TypeScript guidelines for general typing rules. React-specific rules:

- Enable `strict` in `tsconfig.json`.
- Type event handlers with React's event types, e.g. `React.ChangeEvent<HTMLInputElement>`, or let inference work by defining the handler inline.
- Extend native element props instead of retyping them: `React.ComponentPropsWithoutRef<'button'>`. Spread the rest props onto the native element.
- Type `children` as `React.ReactNode`.
- Type context with a non-nullable value and create a hook that throws when the provider is missing, so consumers never check for `undefined`:
```tsx
const AuthContext = createContext<AuthValue | null>(null);

function useAuth(): AuthValue {
  const value = use(AuthContext);
  if (value === null) throw new Error('useAuth must be used inside AuthProvider');
  return value;
}
```
- Give `useState` an explicit type when the initial value does not describe the full type, e.g. `useState<User | null>(null)`.
- Do not cast with `as` to silence errors, and do not use `any` for props or events.

## 11. Accessibility and Security

- Use semantic HTML first: `button` for actions, `a` for navigation, `label` for inputs, headings in order, lists for lists. Do not put `onClick` on a `div` or `span`. If you must, add a `role`, `tabIndex`, and keyboard handlers, which a `button` gives you for free.
- Every input needs an associated label (`htmlFor` with `useId`, or a wrapping `label`). Every image needs an `alt` (empty `alt=""` when decorative). Icon-only buttons need an `aria-label`.
- Move focus on route changes, modal open, and modal close. Do not remove focus outlines without a visible replacement.
- Announce dynamic changes (errors, toasts, loading) with `aria-live` regions or `role="alert"`.
- Enable `eslint-plugin-jsx-a11y`.
- Do not use `dangerouslySetInnerHTML` with untrusted content. If you must, sanitize it with a library such as DOMPurify.
- Do not put user-controlled values into `href` or `src` without validating the protocol. `javascript:` URLs run code.
- Never put secrets in client code or in environment variables that the bundler exposes to the browser (`VITE_*`, `NEXT_PUBLIC_*`, `REACT_APP_*`).
- Do not store access tokens in `localStorage`. Prefer `HttpOnly` cookies.

## 12. Testing

- Test behavior the way a user sees it. Use React Testing Library, query by role, label, or text (`getByRole`, `getByLabelText`), and interact with `userEvent`. Do not test implementation details such as internal state or a component's instance.
- Use `getByTestId` only when no accessible query is possible.
- Mock at the network boundary (for example with MSW), not by mocking your own hooks or components. Tests then survive refactors.
- Test custom hooks through the components that use them, or with `renderHook` when the hook is shared and has complex logic.
- Test the loading, error, and empty states, not only the success path.
- Await asynchronous UI with `findBy*` or `waitFor`. Do not use fixed delays.
- Do not rely on snapshot tests for whole components. They are noisy and hide intent.
- Run `eslint-plugin-testing-library` and fix what it reports.

## 13. Miscellaneous

- Prefer `async`/`await` over `.then()` chains, except where an API expects a promise (such as `use`).
- Use `&&` carefully in JSX. `{count && <List />}` renders `0` when `count` is `0`. Use a boolean: `{count > 0 && <List />}`, or a ternary.
- Do not use inline `style` objects for static styling. Use CSS modules, a utility CSS framework, or a CSS-in-JS library that extracts static CSS. Avoid runtime CSS-in-JS in performance-sensitive code.
- Put every user-facing string behind an i18n function if the product may be localized.
- Remove `console.log` calls and dead code before merging.
- Pin the React version and upgrade deliberately. Read the release notes for deprecations (for example, `defaultProps`, `forwardRef`, string refs, legacy context).
