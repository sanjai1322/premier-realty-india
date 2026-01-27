# BOLT'S JOURNAL - CRITICAL LEARNINGS ONLY
## 2024-07-16 - Unstable Callbacks Breaking Memoization
**Learning:** A common performance bottleneck occurs when a stateful parent component passes unstable callback functions (i.e., functions redefined on every render) as props to child components. Even if the child components are wrapped in `React.memo`, they will needlessly re-render because the callback prop is a new function instance every time, failing the shallow prop comparison.
**Action:** To fix this, wrap the callback function definitions in the parent component with the `useCallback` hook. This ensures the function reference is stable across re-renders, preserving the memoization of child components and preventing unnecessary render cycles.
