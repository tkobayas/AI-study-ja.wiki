reflex agent (a direct mapping from states to actions) はマッピングが大きくなると大変(forward chaining はだめ？)。ここでは goal-based agent をやる。そのひとつ、**problem-solving agent**。ゴールのstateへ導くための、一連の action を探す。ここでは **uninformed** な探索アルゴリズムを扱う --- problem の定義以外には情報を知らされていない、ということ。Chapter 4 では **informed** な探索アルゴリズムを扱う。

asymptotic complexity や [NP-completeness](https://github.com/tkobayas/AI-study-ja/wiki/NP-completeness) がわからない人は Appendix A を参照すること.

### 3.1 Problem-Solving Agents