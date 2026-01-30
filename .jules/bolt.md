# Bolt's Performance Journal ⚡

## 2025-05-14 - React Render Tree Pruning
**Learning:** In a flat component architecture where a single parent (`Index.tsx`) manages global modal state, every toggle of the modal causes the entire page to re-render unless memoization is strictly applied. This is exacerbated by passing inline function references which break `React.memo` if not stabilized with `useCallback`.
**Action:** Always pair `useCallback` for event handlers in parent components with `React.memo` for all child components receiving those handlers to effectively prune the render tree.

## 2025-05-14 - Image Lazy Loading
**Learning:** Many projects in this stack (Vite + React) use high-resolution Unsplash images without explicit loading strategies.
**Action:** Systematically add `loading="lazy"` to all `img` tags that are likely below the fold to improve initial LCP and reduce TTI.
