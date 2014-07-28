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

pathを考慮せず、goal state を目指す場合、 Local Search が使える。8-queensとか。他に、goalが判明した後の optimization problem にも使える。

Local Search は、current state と、その隣のstateだけを見る。よって、横軸に 一次元の state space、縦軸に objective function (または cost)を取った、 state space landscape を描いて考察できる。

**Hill-climbing search** (= greedy local search)

次に、queenをひとつ、どこに動かすか、というのが succcessor. よりよい値を単純に選ぶ。それの繰り返しが、hill climbing. つまり登り続けるだけ。

問題点は、局所的なピーク(Local maxima)や、複数のlocal maxima(Ridges)や、複数の同値、つまり高台(Plateaux)に対処できないこと。

**Random-restart hill climbing**
複数回、ランダムな initial state から hill climbing する。単純だが、local maxima が少ない問題では効果的。

**Simulate annealing search**
焼きなまし。だんだん Temperature が下がってくる。下がってくると、bad move を受け入れる確率が下がってくる。 

**Local beam search**
ランダムな複数 state から、パラレルに climb する。Random-restart との違いは、各スレッドがコミュニケートし、見込みの無いstate を捨てて、良さそうなステートにリソースを割り当てること。

**Genetic algorithm**
fitness function を用いて、候補 state を選び、Crossover して、子孫 state を作る。さらに一部を Mutation する。

246****** という Crossover時の親の片割れは schema だと考えられる。生成された 24613578 は 246***** の instance である。

### 4.4 Local Search in Continuous Spaces
### 4.5 Online Search Agents and Unknown Environments
### 4.6 Summary