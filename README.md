# AI Labs — Vehicle Path Planning and TUC Chess

**Technical University of Crete (TUC) · Spring 2022**<br>
ΠΛΗ 311 · Artificial Intelligence · Two group lab assignments

In the first lab, we searched for a route around obstacles. In the second, we searched for a move against another player. Both exercises asked how much of the search tree we could afford to explore before making a decision.

## Lab 1 · Vehicle path planning in Python

<p align="center">
  <img src="docs/astar-zero.png" width="90%" alt="A* with weight zero explores many yellow branches above and below the obstacles. The green route passes above them.">
  <img src="docs/astar-one.png" width="90%" alt="A* with weight one explores fewer branches and takes the green route below the obstacles.">
</p>

*The same road with two search settings. Yellow lines show the paths explored, green shows the selected route, and the orange rectangle marks the goal.*

We used short driving maneuvers to build a route through each of three CommonRoad scenarios. **A\*** ranks a partial route by the distance already traveled plus a weighted estimate of the distance left to the goal. Setting the weight to zero makes the search ignore that estimate.

In the first scenario, adding the estimate cut the number of visited nodes from **264 to 41**. Increasing the weight again reduced the search further, but the route was slightly longer.

| Scenario 1 | Nodes visited | Path cost |
| --- | ---: | ---: |
| A\* with weight 0, top figure | 264 | 35.144 |
| A\* with weight 1, bottom figure | 41 | 35.077 |
| A\* with weight 2 | 23 | 35.144 |

We also implemented **iterative deepening A\* (IDA\*)**. It searches up to a cost limit and raises that limit when it needs another pass. The report compares both algorithms across all three scenarios.

[Scenario runner](AI_LAB1/ai_assignment1/main.py) · [A\*](AI_LAB1/ai_assignment1/Algorithms/Astar.py) · [IDA\*](AI_LAB1/ai_assignment1/Algorithms/IDAstar.py) · [Lab 1 report in Greek](AI_LAB1/LAB_1_AI_REPORT.pdf)

## Lab 2 · TUC Chess in Java

TUC Chess is a chess variant played on a **7 × 5 board** with kings, rooks, pawns and collectible prizes.

<p align="center">
  <img src="docs/chess-start.png" width="36%" alt="Opening position with five prizes across the middle row and both kings in the center of their back rows.">
  <img src="docs/chess-midgame.png" width="37%" alt="A game in progress with the white king near the center and three prizes left on the board.">
</p>

*Opening position and a game in progress, from figures 1 and 2 of the [TUC Chess assignment](AI_LAB2/AI_project_2_2022%20%28TUC-CHESS-2022%29-Final.pdf#page=3).*

We played two search algorithms against each other, then tested each one against a player that moves at random.

- **Minimax** considers the opponent’s best reply. We switched alpha–beta pruning on and off to see how much time we could save by skipping branches that could no longer affect the decision.
- **Monte Carlo Tree Search (MCTS)** plays out simulated games from candidate moves and uses the outcomes to decide which moves to explore further.

<p align="center">
  <img src="docs/mcts-games.png" width="560" alt="Against a player using 1,000 MCTS iterations, the recorded win rate rises to 90 percent at 10,000 iterations and 100 percent at 50,000.">
</p>

*Win rates from our lab matches against an MCTS player using 1,000 iterations per move.*

The 10,000-iteration player won **90%** of those games. The 50,000-iteration player won all of them. When the two stronger players faced each other, the 50,000-iteration player won **80%** of the games.

[Minimax](AI_LAB2/LAB2/Minimax/src/main/World.java) · [MCTS](AI_LAB2/LAB2/MCTS/src/main/World.java) · [Experimental player](AI_LAB2/LAB2/MCTS_EXPERIMENTAL/src/main/World.java) · [Random player](AI_LAB2/LAB2/Random/src/main/World.java) · [Lab 2 report in Greek](AI_LAB2/LAB_2_AI.pdf)
