### 4.1 Informed (Heuristic) Search Strategies

h(n) = heuristic function : estimated cost of the cheapest path from node n to a goal node

例えば、Straight-Line Distance 直線距離

**Greedy best-first search**

f(n) = h(n)

not optimal

not complete

**A* search**

f(n) = g(n) + h(n)

g(n) = path cost from the start node to node n

なので

f(n) = estimated cost of the cheapest solution through n.

TREE-SEARCH の場合、h(n) が admissible のとき、A* は complete かつ optimal

GRAPH-SEARCH の場合、h(n) が consistent のとき、A* は complete かつ optimal

Straight-Line Distance は admissible かつ consistent

A* search 賢い... optimally efficient である

contours : f の値で等高線が書ける

prune : f(n) > C* のノードのサブツリーは捨てていい

いいことずくめのようだが、やはり問題はある: exponential growth にならない条件は |h(n) - h*(n)| _< O(log h*(n))

h*(n) は n から goal への本当のコスト。実際のユースケースでは、エラー(上記の誤差)は最低でも path cost に比例する、つまり結果的に指数増加する。

ともあれ、よりよい　heuristic を使えば良い結果になる。

GRAPH-SEARCH では Space がネックになる。

**Memory-bounded heuristic search**

Iterative-Deepening A* (IDA*)

Recursive best-first search (RBFS) : リニアに探索。選ばなかった子ノードの中でのbest value (=second best) を覚えておく。展開中のツリー探索で、そのbest valueよりよいものが無ければ、巻き戻す。Space complexity は O(bd) なので良い。が、逆に「可能な限りメモリを使う」方が頭がいいとも言える。

Memory-bounded A* (MA*)

Simplified MA* (SMA*) : メモリが許す限り、best leaf を開く

**Learning to search better**

どのように探索すればよいか、agent が学ぶには？ metalevel state space. See Chapter 21 

### 4.2 Heuristic Functions
8-puzzle で使える heuristic

- h1 = the number of misplaced tiles
- h2 = the sum of the distances of the tiles from their goal positions (Manhattan distance)

どちらも admissible. h2 が better.

**どうやって admissible heuristic を考えつくの？**

The cost of an optimal solution to a relaxed problem is an admissible heuristic for the original problem.

ABSOLVER : problem definition から 'relaxed problem' テクニックを使って、heuristic を生成する

admissible heuristic が複数あり、dominant が見つからなければ、 h(n) = max {h1(n),...,hm(n)} を採用すればいい

subproblem と pattern databases の組み合わせ

inductive learning




### 4.3 Local Search Algorithms and Optimization Problem
### 4.4 Local Search in Continuous Spaces
### 4.5 Online Search Agents and Unknown Environments
### 4.6 Summary