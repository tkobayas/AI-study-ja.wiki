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

back jumpはforward checking を使っていれば不要のはず。

conflict-directed back jumping : むずい

### 5.3 Local Search for Constraint Satisfaction Problems
### 5.4 The Structure of Problems
### 5.5 Summary