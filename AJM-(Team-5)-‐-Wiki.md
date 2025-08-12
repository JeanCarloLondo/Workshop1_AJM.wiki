# 1. Problem Selection

## Autonomous Delivery Drone with Limited Battery Capacity

### Problem Description

In this project, we address the problem of route planning for an autonomous delivery drone operating under battery constraints. The drone must deliver a package from a Distribution Center to the Customer's Location within a small city map. The drone’s battery capacity is limited, and each movement between two locations consumes a specific amount of battery.

Some intermediate locations contain charging stations, which can fully recharge the drone’s battery when visited. The drone must find an optimal route that allows it to reach the delivery destination without running out of battery, while minimizing the total battery consumption.

**The search agent will operate in a weighted graph, where:**

- Nodes represent locations (e.g., intersections, charging stations, delivery points).

- Edges represent possible drone movements between locations, with each edge having an associated cost representing battery consumption.
----
# 2. Algorithm Justification

## Algorithms Compared

**For this problem, we evaluated two uninformed search algorithms:**

### **_Uniform Cost Search (UCS)_** – Implemented as a Best-First Search variant where the evaluation function is defined as:

## 𝑓(𝑛)=path_cost(𝑛)

This means the algorithm always expands the node with the lowest accumulated cost from the start state.

### **_Breadth-First Search (BFS)_** – Explores the search space level by level, expanding all nodes at a given depth before moving to the next depth. BFS does not consider varying action costs; it assumes all edges have equal cost.


## Comparison Table

Property | Uniform Cost Search (UCS) | Breadth-First Search (BFS)
-- | -- | --
Completeness | Yes – guarantees finding a solution if one exists. | Yes – guarantees finding a solution if one exists.
Optimality | Yes – always finds the least-cost path. | Only if all actions have the same cost.
Memory | High – keeps all frontier nodes in a priority queue. | High – keeps all frontier nodes in a FIFO queue.
Time | Can be high – expands nodes in increasing cost order, which may explore many nodes before reaching the goal. | Can be high – expands nodes in breadth without cost prioritization.

## Why UCS Was Chosen

We selected Uniform Cost Search as our main algorithm for the following reasons:

- **Variable Costs:** In our drone delivery problem, each path between locations consumes different amounts of battery. UCS naturally handles varying action costs, while BFS assumes uniform costs.

- **Optimality:** UCS guarantees the path found will be the one with the lowest total battery consumption, which is the primary goal in our problem.

- **Realism:** In real-world delivery scenarios, energy efficiency is more important than simply minimizing the number of moves.
