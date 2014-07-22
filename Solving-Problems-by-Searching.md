reflex agent (a direct mapping from states to actions) はマッピングが大きくなると大変(forward chaining はだめ？)。ここでは goal-based agent をやる。そのひとつ、**problem-solving agent**。ゴールのstateへ導くための、一連の action を探す。ここでは **uninformed** な探索アルゴリズムを扱う --- problem の定義以外には情報を知らされていない、ということ。Chapter 4 では **informed** (または **heuristic**)な探索アルゴリズムを扱う。

asymptotic complexity や [NP-completeness](https://github.com/tkobayas/AI-study-ja/wiki/NP-completeness) がわからない人は Appendix A を参照すること.

### 3.1 Problem-Solving Agents
お題：ルーマニアで旅行。Aradから都市を回ってBucharestへ(Goal)。

formulate -> search -> execute を繰り返す

Problem を定義する
* initial state
* 取りうる action。 一般的には successor function を使う
* goal test
* path cost

Solution は initial state から goal state までの path。 Optimal solution は solution の中で、最も path cost の低いもの。

### 3.2 Example Problems
**Toy problems**
* Vacuum world (See Chapter 2) : 掃除機で各部屋を掃除する
* 8-puzzle : カチャカチャするやつ。NP-complete
* 8-queens : チェスのやつ。better formulation で state space が激減するがそれでも 100-queen ならでかい

**Real-world problems**
* route-finding problem : いつもの
* Touring problem : 「各都市を必ず一度訪れる」とか
* traveling salesperson problem (TSP) : 巡回セールスマン問題(http://ja.wikipedia.org/wiki/巡回セールスマン問題 ) NP-hard
* VLSI layout

...
### 3.3 Searching for Solutions
initial state + successor function から定義される state space から生成される search tree もしくは search graph を使って探索する。

search node (search tree のためのデータ構造)と state (世界の状態)をごっちゃにしないように。

アルゴリズムのパフォーマンスの評価方法
* Completeness : solutionがひとつのとき、ちゃんと見つけられるか
* Optimality : Optimal solution を見つけられるか
* Time complexity : 所要時間
* Space complexity : 所要メモリ

Factors of complexity
* b : the branching factor
* d : the depth of the shallowest goal node
* m : the maximum length of any path in the state space

### 3.4 Uninformed Search Strategies
**Breadth-first search**

浅いものから順番に。基本

TREE-SEARCH(problem, FIFO-QUEUE())

* Time  : O(b^(d+1))
* Space : O(b^(d+1))

一般的に、exponential-complexity search problem は uninformed method では解決できない（smallest instances の場合以外）

**Uniform-cost search**

path cost の順序で breadth-first

* Time  : O(b^(C/ε))
* Space : O(b^(C/ε))

**Depth-first search**

一番深いのを優先。使用済みツリーを捨てられるので、Spaceは効率的だが、Timeは遅い

* Time  : O(b^m)
* Space : O(bm)

**Depth-limited search**

指定Depthまでの Depth-first

* Time  : O(b^l)
* Space : O(bl)

**Iterative deepening depth-firtst search**

depthを段階的にやる Depth-first。結果はいいとこ取り。uninformed ではこれがベストの場合が多い

* Time  : O(b^d)
* Space : O(bd)

**Bidirectional search**

init state と goal state から同時に breadth-first をやる。よって半分の深さで済む

* Time  : O(b^(d/2))
* Space : O(b^(d/2))

goal state が限定できる場合のみ可能

### 3.5 Avoiding Repeated States

nodeをメモリに持っておけば回避できる。

TREE-SEARCH を GRAPH-SEARCH に修正。

depth-firstとその仲間はノードを捨てられなくなるので、Spaceのメリットを失う。

### 3.6 Searching with Partial Information
stateやactionの情報が不十分だったらどうなる？

**Sensorless problems**

init state とその後のstate が分からないケース。 -> でも action の結果により、起こりうる state を推測できる　(belief state)

**Contingency problems**

actionの結果が不定だが、その結果情報をセンサーが取得できるケース　See Chapter 12. 

**Exploration problems**

state も action も分からないケース。それらを発見できるよう agent は働かねばならない。
### 3.7 Summary