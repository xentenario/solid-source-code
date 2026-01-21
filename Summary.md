# SolidJS Signals: A Technical Deep Dive

This document provides a comprehensive technical analysis of how Signals are implemented in SolidJS, based on direct examination of the source code.

## Table of Contents

1. [What is a Signal?](#what-is-a-signal)
2. [Core Architecture](#core-architecture)
3. [Signal Implementation](#signal-implementation)
4. [Dependency Tracking](#dependency-tracking)
5. [Update Propagation](#update-propagation)
6. [Computation Types](#computation-types)
7. [Memory Management](#memory-management)
8. [Scheduler Integration](#scheduler-integration)
9. [Store Integration](#store-integration)
10. [Key Design Insights](#key-design-insights)

---

## What is a Signal?

A **Signal** in SolidJS is the fundamental reactive primitive - a container for a value that can notify dependents when that value changes. Unlike React's `useState`, signals are:

- **Fine-grained**: Only computations that actually read a signal are notified when it changes
- **Automatically tracked**: Dependencies are discovered at runtime when signals are read
- **Synchronous by default**: Updates propagate immediately (with batching support)

From the source code (`packages/solid/src/reactive/signal.ts`):

```typescript
export type Signal<T> = [get: Accessor<T>, set: Setter<T>];
```

A signal returns a tuple of:
- **Accessor**: A function that returns the current value and registers tracking
- **Setter**: A function that updates the value and triggers notifications

---

## Core Architecture

### Inspiration and License

SolidJS's reactive system is inspired by [S.js](https://github.com/adamhaile/S) by Adam Haile, as noted in the source code header (lines 1-24 of signal.ts).

### Global State Variables

The reactive system maintains several global variables for tracking context:

```typescript
let Listener: Computation<any> | null = null;      // Currently executing computation
let Updates: Computation<any>[] | null = null;     // Pure computations to update
let Effects: Computation<any>[] | null = null;     // Effects to run
let ExecCount = 0;                                  // Execution counter for ordering

const STALE = 1;      // Needs recomputation
const PENDING = 2;    // Waiting for upstream updates
```

**Key insight**: `Listener` is the magic that enables automatic dependency tracking. When a signal is read, it checks if there's an active `Listener` and registers itself.

---

## Signal Implementation

### The `createSignal` Function

Location: `packages/solid/src/reactive/signal.ts:227-261`

```typescript
export function createSignal<T>(
  value?: T,
  options?: SignalOptions<T | undefined>
): Signal<T | undefined> {
  options = options ? Object.assign({}, signalOptions, options) : signalOptions;

  const s: SignalState<T | undefined> = {
    value,                              // Current value
    observers: null,                    // Computations tracking this signal
    observerSlots: null,                // Index mapping for efficient cleanup
    comparator: options.equals || undefined  // Custom equality check
  };

  const setter: Setter<T | undefined> = (value?: unknown) => {
    if (typeof value === "function") {
      // Functional update: pass previous value
      value = value(s.value);
    }
    return writeSignal(s, value);
  };

  return [readSignal.bind(s), setter];
}
```

### The SignalState Interface

```typescript
export interface SignalState<T> {
  value: T;                               // Current value
  observers: Computation<any>[] | null;   // Computations watching this signal
  observerSlots: number[] | null;         // Index mapping for cleanup
  tValue?: T;                             // Transition value (concurrent rendering)
  comparator?: (prev: T, next: T) => boolean;
}
```

### Reading a Signal (`readSignal`)

Location: `packages/solid/src/reactive/signal.ts:1293-1327`

This is where the automatic dependency tracking magic happens:

```typescript
export function readSignal(this: SignalState<any> | Memo<any>) {
  // 1. If this is a memo, check if it needs updating
  if ((this as Memo<any>).sources && state) {
    if (state === STALE) updateComputation(this as Memo<any>);
    else {
      // PENDING state - check upstream first
      runUpdates(() => lookUpstream(this as Memo<any>), false);
    }
  }

  // 2. CRITICAL: Register with current listener for dependency tracking
  if (Listener) {
    const sSlot = this.observers ? this.observers.length : 0;

    // Add this signal to listener's sources
    if (!Listener.sources) {
      Listener.sources = [this];
      Listener.sourceSlots = [sSlot];
    } else {
      Listener.sources.push(this);
      Listener.sourceSlots!.push(sSlot);
    }

    // Add listener to this signal's observers
    if (!this.observers) {
      this.observers = [Listener];
      this.observerSlots = [Listener.sources.length - 1];
    } else {
      this.observers.push(Listener);
      this.observerSlots!.push(Listener.sources.length - 1);
    }
  }

  // 3. Return the value
  return this.value;
}
```

**Key mechanism**: The bi-directional registration creates a graph:
- Signal knows which computations observe it (`observers`)
- Computation knows which signals it depends on (`sources`)

### Writing a Signal (`writeSignal`)

Location: `packages/solid/src/reactive/signal.ts:1329-1364`

```typescript
export function writeSignal(node: SignalState<any>, value: any, isComp?: boolean) {
  let current = node.value;

  // 1. Check if value actually changed
  if (!node.comparator || !node.comparator(current, value)) {
    // 2. Update the value
    node.value = value;

    // 3. Notify all observers
    if (node.observers && node.observers.length) {
      runUpdates(() => {
        for (let i = 0; i < node.observers!.length; i += 1) {
          const o = node.observers![i];

          // Mark observer as STALE
          o.state = STALE;

          // Queue for update
          if (o.pure) Updates!.push(o);
          else Effects!.push(o);

          // Propagate staleness downstream (for memos)
          if ((o as Memo<any>).observers) markDownstream(o as Memo<any>);
        }
      }, false);
    }
  }
  return value;
}
```

---

## Dependency Tracking

### The Computation Interface

```typescript
export interface Computation<Init, Next extends Init = Init> extends Owner {
  fn: EffectFunction<Init, Next>;      // The reactive function
  state: ComputationState;             // 0=clean, 1=STALE, 2=PENDING
  sources: SignalState<Next>[] | null; // Signals this depends on
  sourceSlots: number[] | null;        // Index mapping
  value?: Init;                        // Current/last value
  updatedAt: number | null;            // Execution counter
  pure: boolean;                       // true=memo, false=effect
}
```

### The Owner Interface (Hierarchy)

```typescript
export interface Owner {
  owned: Computation<any>[] | null;    // Child computations
  cleanups: (() => void)[] | null;     // Cleanup functions
  owner: Owner | null;                 // Parent
  context: any | null;                 // Context object
}
```

### How Dependencies Are Discovered

1. When `createEffect` or `createMemo` runs, it sets `Listener = computation`
2. As the function executes, any signal reads call `readSignal`
3. `readSignal` sees `Listener` and registers the bidirectional relationship
4. After execution, `Listener` is restored to its previous value

This is the "pull" phase of the reactive system - dependencies are discovered by actually running code.

---

## Update Propagation

### The `runUpdates` Orchestrator

Location: `packages/solid/src/reactive/signal.ts:1521-1537`

```typescript
function runUpdates<T>(fn: () => T, init: boolean) {
  if (Updates) return fn();  // Already batching, just run

  let wait = false;
  if (!init) Updates = [];
  if (Effects) wait = true;
  else Effects = [];
  ExecCount++;  // Increment for topological ordering

  try {
    const res = fn();
    completeUpdates(wait);  // Run queued computations
    return res;
  } catch (err) {
    handleError(err);
  }
}
```

### Downstream Propagation (`markDownstream`)

Location: `packages/solid/src/reactive/signal.ts:1651-1663`

When a signal changes, all downstream computations are marked:

```typescript
function markDownstream(node: Memo<any>) {
  for (let i = 0; i < node.observers!.length; i += 1) {
    const o = node.observers![i];
    if (!o.state) {  // If not already marked
      o.state = PENDING;  // Mark as potentially needing update

      if (o.pure) Updates!.push(o);
      else Effects!.push(o);

      // Recursively mark further downstream
      if (o.observers) markDownstream(o);
    }
  }
}
```

### Upstream Verification (`lookUpstream`)

Location: `packages/solid/src/reactive/signal.ts:1635-1649`

Before running a PENDING computation, verify upstream dependencies:

```typescript
function lookUpstream(node: Computation<any>) {
  node.state = 0;  // Clear PENDING state

  for (let i = 0; i < node.sources!.length; i += 1) {
    const source = node.sources![i] as Memo<any>;
    if (source.sources) {  // If source is a memo
      const state = source.state;
      if (state === STALE) {
        // Update stale upstream dependency first
        runTop(source);
      } else if (state === PENDING) {
        // Recursively check further upstream
        lookUpstream(source);
      }
    }
  }
}
```

### Topological Execution (`runTop`)

Location: `packages/solid/src/reactive/signal.ts:1488-1519`

Ensures ancestors execute before descendants:

```typescript
function runTop(node: Computation<any>) {
  if (node.state === 0) return;  // Already clean
  if (node.state === PENDING) return lookUpstream(node);

  // Walk up ownership tree to find stale ancestors
  const ancestors = [node];
  while ((node = node.owner as Computation<any>) &&
         (!node.updatedAt || node.updatedAt < ExecCount)) {
    if (node.state) ancestors.push(node);
  }

  // Execute from root to leaf (topological order)
  for (let i = ancestors.length - 1; i >= 0; i--) {
    if (ancestors[i].state === STALE) {
      updateComputation(ancestors[i]);
    }
  }
}
```

---

## Computation Types

### 1. Pure Computations (Memos)

Created with `createMemo`, these are cached derived values:

```typescript
export function createMemo<Next extends Prev, Init, Prev>(
  fn: EffectFunction<Init | Prev, Next>,
  value?: Init,
  options?: MemoOptions<Next>
): Accessor<Next> {
  const c = createComputation(fn, value!, true, 0) as Memo<Init, Next>;

  // Memos can have observers (they're also signals)
  c.observers = null;
  c.observerSlots = null;
  c.comparator = options.equals || undefined;

  updateComputation(c);
  return readSignal.bind(c);
}
```

**Key**: Memos are both computations (have sources) AND signals (have observers).

### 2. Effects

Created with `createEffect`, these run side effects after render:

```typescript
export function createEffect<Next, Init>(
  fn: EffectFunction<Init | Next, Next>,
  value?: Init
): void {
  runEffects = runUserEffects;  // Enable user effect scheduling
  const c = createComputation(fn, value!, false, STALE);
  c.user = true;  // Mark as user effect
  Effects ? Effects.push(c) : updateComputation(c);
}
```

### 3. Render Effects

`createRenderEffect` runs during the render phase (before effects):

```typescript
export function createRenderEffect<Next, Init>(
  fn: EffectFunction<Init | Next, Next>,
  value?: Init
): void {
  const c = createComputation(fn, value!, false, STALE);
  updateComputation(c);  // Run immediately
}
```

### 4. Computed

`createComputed` is similar to render effects but marks as pure:

```typescript
export function createComputed<Next, Init>(
  fn: EffectFunction<Init | Next, Next>,
  value?: Init
): void {
  const c = createComputation(fn, value!, true, STALE);
  updateComputation(c);
}
```

---

## Memory Management

### The `cleanNode` Function

Location: `packages/solid/src/reactive/signal.ts:1665-1703`

Efficient cleanup using **swap-and-pop** pattern:

```typescript
function cleanNode(node: Owner) {
  // Remove from all sources' observer lists
  if ((node as Computation<any>).sources) {
    while ((node as Computation<any>).sources!.length) {
      const source = (node as Computation<any>).sources!.pop()!;
      const index = (node as Computation<any>).sourceSlots!.pop()!;
      const obs = source.observers;

      if (obs && obs.length) {
        // Swap-and-pop for O(1) removal
        const n = obs.pop()!;
        const s = source.observerSlots!.pop()!;
        if (index < obs.length) {
          // Move last element to this position
          n.sourceSlots![s] = index;
          obs[index] = n;
          source.observerSlots![index] = s;
        }
      }
    }
  }

  // Run cleanup functions
  if (node.cleanups) {
    for (let i = node.cleanups.length - 1; i >= 0; i--)
      node.cleanups[i]();
    node.cleanups = null;
  }

  // Clean owned computations (children)
  if (node.owned) {
    for (let i = node.owned.length - 1; i >= 0; i--)
      cleanNode(node.owned[i]);
    node.owned = null;
  }
}
```

**Key insight**: The `sourceSlots` and `observerSlots` arrays maintain index mappings that enable O(1) removal from both sides of the dependency graph.

---

## Scheduler Integration

Location: `packages/solid/src/reactive/scheduler.ts`

The scheduler is a port of React's scheduler, providing:

### MessageChannel-based Task Scheduling

```typescript
function setupScheduler() {
  const channel = new MessageChannel();
  const port = channel.port2;

  scheduleCallback = () => port.postMessage(null);

  channel.port1.onmessage = () => {
    if (scheduledCallback !== null) {
      const currentTime = performance.now();
      deadline = currentTime + yieldInterval;  // 5ms default

      const hasMoreWork = scheduledCallback(currentTime);
      if (hasMoreWork) port.postMessage(null);  // Continue later
    }
  };
}
```

### Input-aware Yielding

```typescript
shouldYieldToHost = () => {
  const currentTime = performance.now();
  if (currentTime >= deadline) {
    // Check if user has pending input
    if (navigator.scheduling.isInputPending()) {
      return true;  // Yield to handle input
    }
    // Otherwise, only yield if past max deadline (300ms)
    return currentTime >= maxDeadline;
  }
  return false;
};
```

### Work Loop

```typescript
function workLoop(initialTime: number) {
  let currentTime = initialTime;
  currentTask = taskQueue[0] || null;

  while (currentTask !== null) {
    // Yield if task hasn't expired but we've hit deadline
    if (currentTask.expirationTime > currentTime && shouldYieldToHost!()) {
      break;
    }

    // Execute task
    const callback = currentTask.fn;
    if (callback !== null) {
      currentTask.fn = null;
      callback(currentTask.expirationTime <= currentTime);
      taskQueue.shift();
    }

    currentTask = taskQueue[0] || null;
  }

  return currentTask !== null;  // More work pending
}
```

---

## Store Integration

Location: `packages/solid/store/src/store.ts`

Stores build on signals to provide deep reactivity via Proxies:

### DataNode - Per-property Signals

```typescript
export function getNode(nodes: DataNodes, property: PropertyKey, value?: any) {
  if (nodes[property]) return nodes[property]!;

  // Create a signal for this property
  const [s, set] = createSignal<any>(value, {
    equals: false,
    internal: true
  });
  (s as DataNode).$ = set;
  return (nodes[property] = s as DataNode);
}
```

### Proxy Trap for Reading

```typescript
const proxyTraps: ProxyHandler<StoreNode> = {
  get(target, property, receiver) {
    const nodes = getNodes(target, $NODE);
    const tracked = nodes[property];
    let value = tracked ? tracked() : target[property];

    // Auto-track on read if there's a listener
    if (!tracked && getListener()) {
      value = getNode(nodes, property, value)();
    }

    // Recursively wrap nested objects
    return isWrappable(value) ? wrap(value) : value;
  }
};
```

---

## Key Design Insights

### 1. Automatic Dependency Discovery

Dependencies are discovered by actually running code, not declared. This eliminates:
- Stale closure bugs
- Dependency array mismatches
- Manual dependency management

### 2. Fine-grained Updates

Unlike Virtual DOM diffing, SolidJS tracks dependencies at the signal level. A change to one signal only updates computations that actually read it.

### 3. Efficient Graph Maintenance

The parallel `observers`/`observerSlots` and `sources`/`sourceSlots` arrays enable:
- O(1) subscription
- O(1) unsubscription (via swap-and-pop)
- Minimal memory overhead

### 4. Push-Pull Hybrid

- **Push**: When a signal changes, observers are marked STALE
- **Pull**: Computations only update when actually read (lazy evaluation for memos)

### 5. Topological Ordering

The `ExecCount` counter and ancestor-first execution ensure:
- Parents update before children
- No glitches (intermediate inconsistent states)
- Deterministic execution order

### 6. Transition Support

The `tValue` and `tState` fields enable concurrent rendering:
- Synchronous updates use `value`/`state`
- Transition updates use `tValue`/`tState`
- Transitions can be committed or discarded atomically

### 7. Batching

`batch()` and `runUpdates()` defer notifications until all changes complete, preventing:
- Multiple renders for multiple updates
- Intermediate state visibility
- Unnecessary work

---

## File Reference

| File | Purpose |
|------|---------|
| `packages/solid/src/reactive/signal.ts` | Core signal implementation (1808 lines) |
| `packages/solid/src/reactive/scheduler.ts` | Task scheduling (167 lines) |
| `packages/solid/src/reactive/observable.ts` | RxJS integration (107 lines) |
| `packages/solid/store/src/store.ts` | Proxy-based deep reactivity |

---

## Summary

SolidJS Signals represent a carefully designed reactive primitive that achieves:

1. **Simplicity**: Just `createSignal()` returns a getter/setter pair
2. **Performance**: Fine-grained tracking with O(1) subscription management
3. **Correctness**: Topological execution prevents glitches
4. **Flexibility**: Composable with memos, effects, and stores
5. **Compatibility**: Observable integration for RxJS interop

The implementation balances elegance with performance through techniques like swap-and-pop cleanup, lazy memo evaluation, and input-aware scheduling.
