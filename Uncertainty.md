### 13.1 Acting Under Uncertainty
- Uncertainty のもと、飛行機出発の90分前に家を出るという rational decision はどうやったら出てくるのか。
- "すべての歯痛=>虫歯" "すべての虫歯=>歯痛" のどちらも正しくはない
- Laziness, Theoretical ignorance, Practical ignorance, degree of belief, probability theory, fuzzy logic
- evidence によって probability は更新される
- Decision theory = probability theory + utility theory
- Maximum Expected Utility (MEU) : An agent is rational if and only if it chooses the action that yields the highest expected utility, averaged over all the possible outcomes of the action

### 13.2 Basic Probability Notation
- random variable : P(a)
- atomic event : Cavity = false ^ Toothache = true とか
 - mutually exclusive 
 - exhaustive
- Prior (Unconditional) probability
 - P(Cavity = true) = 0.1 とか
 - P(Weather) = <0.7,0.2,0.08,0.02> とか
 - joint probability distribution : P(Cavity, Toothache, Weather)
 - probability density functions よくわからん
- Conditional probability
 - P(a|b)
 - P(cavity|toothache)
 - product rule : P(a^b)=P(a|b)P(b)
 - P(X,Y) = P(X|Y)P(Y) で各値組み合わせの一覧を表す
- これらが uncertainty における logical implication と考えてはいけない。あくまで与えられた条件における probability だ

### 13.3 The Axioms of Probability
- Kolmogorov's axioms
 - 0≦P(a)≦1
 - P(true)=1 P(false)=0
 - P(a∨b)=P(a)+P(b)-P(a^b)
- Where do probabilities come from?
 - frequentist (頻度論者)
 - objectivist (客観論者)
 - subjectivist (主観論者)
 - 厳密な frequentist でも subjective を含んでしまう（完全に正確なデータは取れない）
- Using the axioms of probability
 - ΣP(D=di)=1
 - P(a)=ΣP(ei)
- Why the axioms of probability are reasonable
 - 公理に反する予測をたてる Agent は負ける的な

### 13.4 Inference Using Full Joint Distributions
- probabilistic inference
 - marginalization, conditioning : 普通に足す
- O(2^n) : doesn't scale well
- full joint distribution in tabular form is not practical

### 13.5 Independence
### 13.6 Bayes' Rule and its Use
### 13.7 The Wumpus World Revisited