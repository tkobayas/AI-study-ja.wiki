Ch３、４の例では、stateはblack boxで任意のデータ構造であり、 problem-specific な手段によりのみアクセス可能だった。
CSPの場合、stateはstandard,structured,very simple representation であり、general-purpose な heuristic で解決する。goal test の standard representation は 問題自身の構造を明らかにする。

### 5.1 Constraint Satisfaction Problems

オーストラリアの州の色分け

覆面算

### 5.2 Backtracking Search for CSPs

すべてのCSPは commutativity (可換性)を持つ

backtracking search : a depth-first search that chooses values for one variable at a time and backtracks when a variable has legal left to assign. (_普通のdepth-firstと同じような気がする_)

MRV(minimum remaining values) : 最も選択肢の少ない variable を選ぶ。"most constrained variable" / "fail-first"

Forward checking : variable X の決定を反映し、variable Y の値の選択肢を減らす

constraint propagation : ひとつの variable の制約から得られる implication を他のvariableに伝える。
 -> arc consistency : 2つの variable の値同士の制約を調べる
 -> k-consistency : k個のvariable同士で評価

resource constraint : variableに与える値の合計がnを超えないようにする。選択できる値の上限、下限を決定できる

conflict set : 失敗を引き起こしたvariableのセット -> conflict set 内の直近のvariableに backjump する

backjump (conflict set による backtracking) = branch prune はforward checking を使っていれば不要のはず。

conflict-directed back jumping : むずい

### 5.3 Local Search for Constraint Satisfaction Problems

Local search algorithm は CSP には効果的。Local search は制約に対する違反を無くすように手順を進めていく（例えば 8-queens を思い出そう）

制約違反が最小になるようにする -> min-conflicts すごく効果的だぞ！


### 5.4 The Structure of Problems

「問題の構造」も重要だ。

問題を複数の subproblems に分割しよう。例えば、色分け問題からタスマニアは簡単に分割できるよね。

tree グラフも簡単。 any tree-structured CSP can be solved in time linear in the number of variables. directed arc consistency or DAC を使う。

次はtreeじゃないグラフをtreeグラフに変えてみよう。方法は

- Node を取り除く
 - いくつかの node (= cycle cutset) に固定値を与えることで、そのnodeを取り除く。結果がtreeになる
 - 最小の cycle cutset を探すのは NP-hard
- Nodes を collapse する
 - connectされたsubproblemのセットにする
 - それぞれを解決し、最後に全体を解決する
 - minimal tree width の decomposition を探すのは NP-hard

### 5.5 Summary

----------------
## 勉強会後
3-consistency を hidden variable を使って 2-consistency にしよう！
 -> hypergraph を graph にできた
 ... graph の tree 化より一段階上のレベル？

Drools で V1+V2+V3=1, V1+V2-V4=0, V1<=V2 実装してみよう。
