# Autonomous Delivery Drone with Limited Battery Capacity

## 1. Problem selection

### Problem Description

In this project, we address the problem of route planning for an autonomous delivery drone operating under battery constraints. The drone must deliver a package from a Distribution Center to the Customer's Location within a small city map. The drone’s battery capacity is limited, and each movement between two locations consumes a specific amount of battery.

Some intermediate locations contain charging stations, which can fully recharge the drone’s battery when visited. The drone must find an optimal route that allows it to reach the delivery destination without running out of battery, while minimizing the total battery consumption.

**The search agent will operate in a weighted graph, where:**

- Nodes represent locations (e.g., intersections, charging stations, delivery points).

- Edges represent possible drone movements between locations, with each edge having an associated cost representing battery consumption.
----
# 2. Algorithm Justification

## Algorithms Compared

For this problem, we evaluated two uninformed search algorithms:

**Uniform Cost Search (UCS)** – Implemented as a Best-First Search variant where the evaluation function is defined as:

**𝑓(𝑛)=path_cost(𝑛)**

**This means the algorithm always expands the node with the lowest accumulated cost from the start state.**

**Breadth-First Search (BFS)**: Explores the search space level by level, expanding all nodes at a given depth before moving to the next depth. BFS does not consider varying action costs; it assumes all edges have equal cost.


## Comparison Table

Property | Uniform Cost Search (UCS) | Breadth-First Search (BFS) | Depth-First Search (DFS)
-- | -- | -- | --
Completeness | Yes – guarantees finding a solution if one exists. | Yes – guarantees finding a solution if one exists. | No - it can be directed to an infinite cicle if depth limit is not defined (which will not happen because of its purity). 
Optimality | Yes – always finds the least-cost path. | Only if all actions have the same cost. | No - it can find longer solutions even if a shorter one exists.
Memory | High – keeps all frontier nodes in a priority queue. | High – keeps all frontier nodes in a FIFO queue. | Low - it only keeps the actual path and neighbor nodes. 
Time | Can be high – expands nodes in increasing cost order, which may explore many nodes before reaching the goal. | Can be high – expands nodes in breadth without cost prioritization. | Can be extremely high - in the worst case, it can explore the worst path of them all before finding the goal. 

## Why UCS Was Chosen

We selected Uniform Cost Search as our main algorithm for the following reasons:

- **Variable Costs:** In our drone delivery problem, each path between locations consumes different amounts of battery. UCS naturally handles varying action costs, while BFS assumes uniform costs.

- **Optimality:** UCS guarantees the path found will be the one with the lowest total battery consumption, which is the primary goal in our problem.

- **Realism:** In real-world delivery scenarios, energy efficiency is more important than simply minimizing the number of moves.
---- 
# 3. State Space Definition

## Overview (short)

We model the delivery-drone problem as a search in a weighted graph with battery constraints and recharge stations.
A state must encode both the drone’s location and its remaining battery. Actions are moving along edges (consuming battery) or recharging at special nodes (restoring battery). The search cost is the total energy consumed (sum of edge weights). The search must never take a move that would reduce battery below zero.
----
## Formal definitions

### Environment (graph):

Let 𝐺 = (𝑉,𝐸)
G = (V,E) be an undirected graph.

### Each edge
- (𝑢,𝑣) ∈ 𝐸
- (u,v)∈ E has a positive weight
- 𝑤(𝑢,𝑣) > 0
- w(u,v)>0 representing battery consumption (energy units).
----
- Let ChargingStations ⊆ V be the set of nodes with recharging capability.
- Let B_MAX ∈ ℕ be the drone's battery capacity (discrete units).

----
## State space 𝑆

- S: Each state is a pair

- 𝑠 = (location,battery_remaining)
- Where location ∈ V and battery_remaining ∈ \{0,1,...,B_MAX\}.

- Thus ∣𝑆∣≤∣𝑉∣×(𝐵_𝑀𝐴𝑋+1)

## Actions 𝐴(𝑠)

- A(s): for state 

- 𝑠 = (𝑢,𝑏)

- Move(u → v) for every neighbor

- u such that 𝑤(𝑢,𝑣) ≤ 𝑏

- w(u,v) ≤ b. (This action is only allowed if the drone has enough battery for the edge)

 **Recharge (only available if 𝑢 ∈ ChargingStations u ∈ ChargingStations and 𝑏 < 𝐵_𝑀𝐴𝑋)**

- This action sets battery back to full.

## Transition function result(s, action):

- If action = Move(u→v) and 𝑠 = (𝑢,𝑏)

s=(u,b): 𝑟𝑒𝑠𝑢𝑙𝑡((𝑢,𝑏), 𝑀𝑜𝑣𝑒(𝑢→𝑣)) = (𝑣, 𝑏−𝑤(𝑢,𝑣))

result((u,b),Move(u→v))=(v, b−w(u,v))

- If action = Recharge at 𝑢

u:𝑟𝑒𝑠𝑢𝑙𝑡((𝑢,𝑏),𝑅𝑒𝑐ℎ𝑎𝑟𝑔𝑒)=(𝑢,𝐵_𝑀𝐴𝑋)

## Action cost cost(s, action) (edge weight model):

- cost((u,b), Move(u→v)) = w(u,v) (energy consumption for the edge).

- cost((u,b), Recharge) = 0 (recharge does not consume battery; it restores battery but does not reduce total energy consumed).**

## Path cost / evaluation (for UCS / Best-First with f = path_cost):

- The path cost for a sequence of actions is the sum of edge weights along the path (recharge actions contribute 0).

## Initial and goal states

- initial_state = (StartNode, B_INITIAL).

- is_goal((loc,b)) returns True if loc == GoalNode. Battery remaining at goal may be any non-negative value (the drone must simply arrive)

----

# 4. Presentation of results

<img width="1227" height="482" alt="Presentación resultados" src="https://github.com/user-attachments/assets/4d04e414-d9fb-4b34-ae72-61f54c93d4db" />

## Analysis:

### Observed Results:

**Uniform Cost Search (UCS)**

Path found: Center → Est1 → C → Customer

Total energy cost: 6

Nodes expanded: 9

Max frontier size: 13

Runtime: 0.000053 s

First expansions: Shows expansion in order of lowest accumulated cost, with multiple re-expansions due to better cost paths being found.

**Breadth-First Search (BFS)**

Path found: Center → A → C → Customer

Total energy cost: 9

Nodes expanded: 6

Max frontier size: 6

Runtime: 0.000021 s

First expansions: Expands nodes strictly in breadth order, ignoring path costs.

** Depth-First Search ** 

Path found: Center → A → B → Customer

Total energy cost: Pure DFS does not care about costs

Nodes expanded: 4

Max frontier size: 4

Runtime: 3.857 s

First expansions: DFS expands nodes down to the deepest level before backtracking.

| Feature              | Uniform Cost Search (UCS)               | Breadth-First Search (BFS)         | Depth-First Search (DFS |
|----------------------|-----------------------------------------|-------------------------------------|------------------------------------- |
| **Optimality**       | Found the lowest-cost path (**6**)    |  F ound a higher-cost path (**9**) | Does not care about cost path |
| **Expansion strategy** | Expands nodes by **lowest path cost**  | Expands nodes level-by-level        | Expands node and its children until final goal or stuck (backtracks) | 
| **Nodes expanded**   | 9 (more expansions to ensure optimality) | 6 (less expansions but not optimal) | 4 (lucky I guess) |
| **Frontier size**    | 13 (larger due to re-checking costs)     | 6 (smaller due to no cost checks)   | 4 (smaller due to no cost checks and luck) |
| **Runtime**          | Slightly slower (**0.000053 s**)         | Slightly faster (**0.000021 s**)    | Slowest (**3.857 s **) (First time running it) |

## Interpretation

- UCS outperforms BFS in solution quality – it guarantees the most energy-efficient route, which is crucial for battery-limited drones.

- BFS is faster and expands fewer nodes, but ignores edge weights, leading to less efficient routes in terms of battery usage.

- The larger frontier size in UCS is expected because it must maintain a priority queue sorted by path cost and may revisit states with lower costs.

- In real-world applications where energy cost matters more than speed, UCS is the preferred choice. If path length (steps) is the only concern and all moves cost the same, BFS could be considered.

- DFS is slower and shorter (out of luck) because coincidentially the first option goes to one of the fastest solutions (it ignores path costs). However it doesn't guarantee its optmality 

---

# Conclusions

This project allowed us to tackle a realistic route planning problem for an autonomous delivery drone with battery limitations, integrating both theoretical and practical aspects of search algorithms.

From a technical perspective:

- We successfully modeled the problem as a state space search in a weighted graph with additional constraints (battery capacity, recharge stations).

- We implemented and compared Uniform Cost Search and Breadth-First Search, analyzing their performance in terms of optimality, runtime, nodes expanded, and frontier size.

- The results clearly showed how UCS guarantees optimality in scenarios with variable costs, while BFS sacrifices optimality for slightly better runtime and fewer expansions.

- We learned how priority queues (via heapq) and FIFO queues (via deque) affect search behavior and performance.

- DFS really is not useful for the activity (worst of them all) 

**From a learning experience perspective:**

Even though the initial scope was to implement and compare two algorithms, we decided to explore more than the required number purely out of curiosity and the desire to deepen our understanding.

**This extra effort helped us:**

- Strengthen our algorithmic thinking and Python implementation skills.

- Improve our problem modeling abilities for AI search problems.

- Gain hands-on experience with performance metrics and algorithmic trade-offs.

- Overall, the project was an enriching experience for us as students of the course and as future systems engineers, reinforcing both our theoretical knowledge and our ability to translate it into practical, working solutions.
# Section 2. Evolutionary Algorithm Problems

## 2.1 Problem Description

In this project, we address the problem of scheduling multiple dishes in a **multi-dish kitchen in record time**. The kitchen has to prepare **five dishes** using **three resources**: **Oven (M1)**, **Stove (M2)**, and **Blender (M3)**.  

Each dish is modeled as a **job** with a **sequence of operations** (e.g., blend → sauté → bake). Machines cannot process two operations simultaneously, and each dish must respect its internal order.  

**Goal:** minimize the **total completion time (makespan)** required to finish all dishes.

**Alternate mapping:** this problem can also be represented as a **“Course plan”** where each course has prerequisites. The objective is to find a **valid order** that also minimizes penalties.

---

# 2. Algorithm Justification

## Why a Genetic Algorithm (GA)?

We selected a **Genetic Algorithm (GA)** for the following reasons:

- **Huge, discrete search space**: the number of permutations grows combinatorially.  
- **Constraints**: precedence within each job and exclusivity of machine usage.  
- **Flexible objective**: we can combine makespan with additional priorities or deadlines.  

A GA explores such combinatorial spaces without requiring gradients or convexity, and it produces **good feasible schedules** in reasonable time.

---

# 3. Representation

## Chromosome Encoding

- **Gene**: a concrete operation \((\text{job } J_k, \text{index } i)\).  
- **Chromosome**: a permutation of all operations across all jobs.  
- Individuals are **valid by construction**, since job precedence is respected in the encoding.

## Resources

- `M1` → **Oven**  
- `M2` → **Stove**  
- `M3` → **Blender**

---

# 4. Fitness Function

1. Build a feasible schedule from the chromosome, enforcing:
   - **Job precedence** (job ready time).  
   - **Machine availability** (machine ready time).  

2. Compute the **makespan** = maximum end time across all operations.  

3. Since GA maximizes by default, we use:  
   **`fitness = -makespan`**

---

# 5. Genetic Operators

- **Selection:** tournament of size 2.  
- **Crossover:** preserve a slice from one parent and fill remaining positions from the other, ensuring uniqueness.  
- **Mutation:** swap two genes with probability \(p\).  
- **Initial population:** individuals always respect constraints.  
- **Stopping criteria:** number of generations, stagnation, or time limit.  
- **Elitism (recommended):** keep the best individual unchanged for the next generation.

---

# 6. Mapping to Code Variants

- **Job-Shop (kitchen)**: scheduling code with makespan calculation.  
- **Course plan (prerequisites)**: ordering problem with prerequisite constraints.  

---

# 7. Suggested Parameters

- **Population size:** 30–60  
- **Generations:** 150  
- **Mutation probability:** 0.15–0.25  
- **Selection:** tournament(2)  
- **Replacement:** generational with elitism  

---

# 8. Deliverables

- `GeneticAlgorithm.py` → GA implementation  
- Screenshot/CSV of best **schedule** and **makespan**

---

# 9. Quick Start

1. Use the provided `jobs_kitchen_example.json` or pass your own file via `--jobs-file`.  
2. Run:

```bash
python GeneticAlgorithm.py --pop-size 40 --generations 150 --mutation 0.2 --seed 42
