<picture>
  <source media="(max-width: 560px)" srcset="https://raw.githubusercontent.com/YixiangKong/YixiangKong/main/assets/compact.png">
  <img src="./assets/cover.png" width="100%" alt="Yixiang Kong · Combinatorics and formal verification. The 111 points show a queen placement on a 221 × 221 board.">
</picture>

I study **graph domination** and **combinatorial games**. I use Python to find constructions and counterexamples, and Lean 4 to check proofs. &nbsp; [中文](https://github.com/YixiangKong/YixiangKong/blob/main/README.zh-CN.md)

<img align="right" width="14%" src="./assets/queens.png" alt="The Q221 placement seen from above. Gold lines mark the four directions through one queen.">

### [Queen domination](https://github.com/YixiangKong/q221-queen-domination)

The **111 queens** in the banner cover all **48,841 squares** of a 221 × 221 board. No two attack each other, and none sits on the border.

[Paper](https://github.com/YixiangKong/q221-queen-domination/blob/main/paper/main.pdf) &nbsp;·&nbsp; [arXiv](https://arxiv.org/abs/2609.01513) &nbsp;·&nbsp; [Coordinates](https://github.com/YixiangKong/q221-queen-domination/blob/main/data/q221_111_queens.json) &nbsp;·&nbsp; [Density theorem in Lean](https://github.com/YixiangKong/q221-queen-domination/tree/main/lean)

<details>
<summary>Check the entire board in Python</summary>

Run this from the root of [q221-queen-domination](https://github.com/YixiangKong/q221-queen-domination). Each queen needs a distinct row, column and pair of diagonals. Every square must lie on at least one of those lines.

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

<img align="right" width="14%" src="./assets/endgame.png" alt="A terminal position with five blue circles and three red squares.">

### [Prisoners and Guards](https://github.com/YixiangKong/prisoners-and-guards)

Can the first player avoid losing on a 4 × 4 board? **The second player wins 5–3** under optimal play, whatever the opening. On a 5 × 5 board, the winning margin drops to one.

[Paper](https://github.com/YixiangKong/prisoners-and-guards/blob/main/paper/main.pdf) &nbsp;·&nbsp; [中文论文](https://github.com/YixiangKong/prisoners-and-guards/blob/main/paper/chinese.pdf) &nbsp;·&nbsp; [4 × 4 proof in Lean](https://github.com/YixiangKong/prisoners-and-guards/blob/main/lean/Prisoners.lean) &nbsp;·&nbsp; [Exact solvers](https://github.com/YixiangKong/prisoners-and-guards/tree/main/compute)

<details>
<summary>Follow an eight-move game</summary>

Red plays first. Squares represent red prisoners and circles represent blue prisoners. Each turn adds one prisoner or replaces one prisoner with two on other empty squares. Each prisoner must have at least as many empty neighbours as occupied ones, counting diagonals.

<img src="./assets/play.png" width="100%" alt="Eight successive positions, read left to right in two rows. Blue captures on every turn. The game ends with three red prisoners and five blue prisoners.">

After move eight, neither kind of move is legal. The [strategy proof](https://github.com/YixiangKong/prisoners-and-guards/blob/main/lean/Prisoners/Blue.lean) covers every reply Red can make.

</details>
