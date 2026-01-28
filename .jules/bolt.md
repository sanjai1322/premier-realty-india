# BOLT'S JOURNAL - CRITICAL LEARNINGS ONLY

## 2026-01-28 - Unstable Callbacks Causing Child Re-renders
**Learning:** A stateful parent component (`Index.tsx`) was passing unstable callback functions (recreated on each render) as props to child components (`Header`, `Hero`). This pattern defeats memoization in child components and causes unnecessary re-renders, wasting CPU cycles.
**Action:** When a parent component passes callbacks to children, always wrap the callback definitions in `useCallback` and memoize the child components with `React.memo`. This ensures prop stability and prevents wasted renders.
