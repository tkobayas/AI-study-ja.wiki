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
- progression planning とも言う
- initial state / actions / goal test / step cost
- 現実的には効率的でない
 - doesn't address the irrelevant action problem
 - bogs down without a good heuristic

### Backward state-space search
- Backward search の利点は、 relevant action だけを考慮すること (search-space が減る)
- regression planning とも言う
- general process of constructing predecessors for backward search
 - Any positive effects of A that appear in G are deleted
 - Each precondition literal of A is added, unless it already appears

### Heuristics for state-space search
- forward でも backward でも、a good heuristic が必要
- admissible heuristic : doesn't overestimate
 - Derive a relaxed problem -> gives admissible heuristic
 - Divide-and-conquer = subgoal independence assumption
- Let us consider how to derive... : 勉強会で
- empty-delete-list heuristic : The solution cost of the resulting relaxed problem

## 11.3 Partial-Order Planning
- least commitment strategy : delaying a choice during search
- 靴問題
- partial-order planner : 2つのアクションのどちらが先かを決めずにプランできるアルゴリズム
- Figure 11.6 : Partial-Order Plan を1列ずつのtotal-orderに変形したのが linearization
- Define POP (Partial-Order Planning) algorithm
 - actions : Start, Finish 含む
 - ordering constraints : "A before B"
 - causal links : "A achieves p for B" ==> "p is an effect of A. p is a precondition of B" (protection interval)
 - open preconditions : まだ達成されていないprecoditionのこと
- consistent plan : ordering constraints にサイクルがない。causal links にコンフリクトがない。
- solution : open preconditions がない consistent plan のこと
- Now we are ready to formulate the search problem that POP solves : 重要
 - "Start before Finish", Finish の precondition を open precondition にする
 - action B の precondition p を恣意的にピックアップする。"A achieves p for B" と "A before B" を作る。Aを初めて導入するなら、"Start before A", "A before Finish" も追加 
 - 追加された causal link が既存の action と起こすコンフリクト、追加された action が既存の causal link と起こすコンフリクトを解決する。例えば、"A achieves p for B" と C がコンフリクトする場合、C を protection interval の外へ移動する
 - goal test : open precondition がなくなればOK

### A partial-order planning example
- 勉強会で

### Partial-order planning with unbound variables
- action に変数が入ると？
- inequality constraint
- 解決してるのかよくわからん：勉強会で

### Heuristics for partial-order planning
- count the number of distinct open preconditions : used to choose which plan to refine
- most-constrained-variable : select the open condition that can be satisfied in the fewest number if ways

## 11.4 Planning Graphs
- Figure 11.12
 - persistence action : Eat(Cake)とか。四角で囲んだアクション
 - mutual exclusion (mutex) : グレーのライン

### Planning graphs for heuristic estimation
- a literal that does not apper in the final level of the graph cannot be acheived by any plan
- max-level heuristic
- level sum heuristic
- set-level heuristic

### The Graphplan algorithm

あんまり読めてません

### Termination of Graphplan

あんまり読めてません

## 11.5 Planning with Propositional Logic

### Describing planning problems in propositional logic
- propositional logic : has no closed-world assumption
- precondition axiom
- action exclusion axiom / state constraint
- propositional logic 冗長やなー
- spurious = 偽の

### Complexity of propositional encodings
- knowledge base のサイズがでかくなる : T * |Act| * |O|^P
- arity = 引数［変数］の個数
- symbol splitting : T * |Act| * P * |O|

## 11.6 Analysis of Planning Approaches
- Planning は注目されているよ。search と logic の両方を扱うからね
- combinatorial explosion をコントロールする練習でもある
 - serializable subgoal
 - CSPのテクニックが使える
