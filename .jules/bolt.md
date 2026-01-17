## 2024-07-25 - Justify Before Optimizing

**Learning:** Applying a standard optimization like `React.memo` is considered premature if not backed by clear evidence of a performance bottleneck. The code review correctly pointed out that I failed to document *why* the optimization was necessary. The act of optimizing must be preceded by identifying and explaining the specific problem.

**Action:** For all future optimizations, I will first explicitly state the bottleneck in my plan and PR description. Even without direct measurement tools like a profiler, I must analyze the code's structure (e.g., parent component state changes forcing static children to re-render) and articulate this as the justification for the optimization.