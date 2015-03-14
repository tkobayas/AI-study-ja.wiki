- a sequence of actions that will achieve a goal = planning : OptaPlanner の plan とはちょっと違う
- classical planning : fully observable, deterministic, finite, static, discrete

## 11.1 The Planning Problem
- difficulty
 - irrelevant actions
 - finding a good heuristic function
 - might not be able to use problem decomposition (でも nearly decomposable かも)

### The Language of planning problems
- STRIPS (STanford Research Institute Problem Solver) language
- Literals in first-order state must be ground and function-free
- action schema
 - precondition
 - effect (add list / delete list)

### Expressiveness and extensions
- STRIPS では不十分なので ADL (Action Description Language)
- STRIPS/ADL ができないこと : ramifications of actions (予期しない影響)

### Example: Air cargo transport
- 勉強会で

### Example: The spare tire problem
- 勉強会で

### Example: The blocks world
- 勉強会で

## 11.2 Planning with State-Space Search
- Planning のアルゴリズム
 - state-space search -> action により state が変化するので、その各状態を探索する。precondition と effect が定義されているので、どちらの方向にも探索できる。

### Forward state-space search

## 11.3 Partial-Order Planning

## 11.4 Planning Graphs

## 11.5 Planning with Propositional Logic

## 11.6 Analysis of Planning Approaches
