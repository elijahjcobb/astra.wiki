# PUIHookState

This set of hooks provide helpful hooks for dealing with state management.

## usePUIState

Will return an array much like `useState` does, but from the global state's context.

```ts
const [state, setState] = usePUIState();
```

## usePUIGetState

Will return the current state and update components when changed.

*Yes this is the same as* `usePUIState()[0]`.

```ts
const state = usePUIGetState();
```

### usePUISetState

Will return a function to change the current state.

*Yes this is the same as* `usePUIState()[1]`.

```ts
const setState = usePUISetState();
```

