reflex agent (a direct mapping from states to actions) はマッピングが大きくなると大変(forward chaining はだめ？)。ここでは goal-based agent をやる。そのひとつ、**problem-solving agent**。ゴールのstateへ導くための、一連の action を探す。ここでは **uninformed** な探索アルゴリズムを扱う --- problem の定義以外には情報を知らされていない、ということ。Chapter 4 では **informed** な探索アルゴリズムを扱う。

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
### 3.4 Uninformed Search Strategies
### 3.5 Avoiding Repeated States
### 3.6 Searching with Partial Information
### 3.7 Summary