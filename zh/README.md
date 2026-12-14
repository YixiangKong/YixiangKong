<picture>
  <source media="(max-width: 560px)" srcset="https://raw.githubusercontent.com/YixiangKong/YixiangKong/main/assets/compact.png">
  <img src="../assets/cover.png" width="100%" alt="Yixiang Kong · 组合数学与形式化证明。图中 111 个点对应 221 × 221 棋盘上的皇后。">
</picture>

我研究**图的支配问题**与**组合博弈**，用 Python 搜索构造和反例，用 Lean 4 检验证明。 &nbsp; [English](https://github.com/YixiangKong/YixiangKong#readme)

<img align="right" width="14%" src="../assets/queens.png" alt="俯视图。金线标出一枚皇后所在的行、列和两条对角线。">

### [皇后支配问题](https://github.com/YixiangKong/q221-queen-domination)

题图中的 **111 枚皇后**覆盖了 221 × 221 棋盘的全部 **48,841 格**。它们两两互不攻击，也没有一枚位于棋盘边界。

[论文](https://github.com/YixiangKong/q221-queen-domination/blob/main/paper/main.pdf) &nbsp;·&nbsp; [arXiv](https://arxiv.org/abs/2609.01513) &nbsp;·&nbsp; [皇后坐标](https://github.com/YixiangKong/q221-queen-domination/blob/main/data/q221_111_queens.json) &nbsp;·&nbsp; [密度定理的 Lean 证明](https://github.com/YixiangKong/q221-queen-domination/tree/main/lean)

<details>
<summary>用 Python 检查全部 48,841 格</summary>

在 [q221-queen-domination](https://github.com/YixiangKong/q221-queen-domination) 仓库根目录运行下方代码。任意两枚皇后不能共用同一行、同一列或同一条对角线。棋盘上的每一格都要落在至少一枚皇后所在的行、列或对角线上。

```python
import json
from pathlib import Path

data = json.loads(Path("data/q221_111_queens.json").read_text())
queens = data["queens"]
rows = {x for x, y in queens}
cols = {y for x, y in queens}
sums = {x + y for x, y in queens}
diffs = {x - y for x, y in queens}

assert len(queens) == len(rows) == len(cols) == len(sums) == len(diffs) == 111
assert all(abs(x) < 110 and abs(y) < 110 for x, y in queens)
axis = range(-110, 111)
assert all(x in rows or y in cols or x + y in sums or x - y in diffs
           for x in axis for y in axis)
```

</details>

---

<img align="right" width="14%" src="../assets/endgame.png" alt="四阶终局，五枚蓝子和三枚红子。">

### [囚犯与守卫](https://github.com/YixiangKong/prisoners-and-guards)

在 4 × 4 棋盘上，先手能保平吗？无论第一步落在哪里，双方最优对弈时，**后手都以 5 比 3 获胜**。到了 5 × 5 棋盘，后手的优势缩小到一分。

[中文论文](https://github.com/YixiangKong/prisoners-and-guards/blob/main/paper/chinese.pdf) &nbsp;·&nbsp; [英文论文](https://github.com/YixiangKong/prisoners-and-guards/blob/main/paper/main.pdf) &nbsp;·&nbsp; [四阶 Lean 证明](https://github.com/YixiangKong/prisoners-and-guards/blob/main/lean/Prisoners.lean) &nbsp;·&nbsp; [精确求解程序](https://github.com/YixiangKong/prisoners-and-guards/tree/main/compute)

<details>
<summary>看一局八步结束的对弈</summary>

红方先行，方块表示红子，圆点表示蓝子。每回合可以放入一枚己方棋子，或撤走任意一枚棋子，在另外两个空格各放一枚己方棋子。每步结束时，每枚棋子周围的空格数都要至少等于有棋子的格数，斜向也算相邻。

<img src="../assets/play.png" width="100%" alt="按从左到右、从上到下的顺序读图。蓝方每步都吃掉一枚红子，最终红方三子，蓝方五子。">

第八步后，两种走法都无法继续。[蓝方策略的形式化证明](https://github.com/YixiangKong/prisoners-and-guards/blob/main/lean/Prisoners/Blue.lean)覆盖了红方的全部合法应手。

</details>
