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
---- 
# 3. State Space Definition

## Overview (short)

We model the delivery-drone problem as a search in a weighted graph with battery constraints and recharge stations.
A state must encode both the drone’s location and its remaining battery. Actions are moving along edges (consuming battery) or recharging at special nodes (restoring battery). The search cost is the total energy consumed (sum of edge weights). The search must never take a move that would reduce battery below zero.

## Formal definitions

### Environment (graph):

## Let 𝐺 = (𝑉,𝐸)
## G = (V,E) be an undirected graph.

**Each edge**
## (𝑢,𝑣) ∈ 𝐸

**(u,v)∈ E has a positive weight**

## 𝑤(𝑢,𝑣) > 0

**w(u,v)>0 representing battery consumption (energy units).**

## Let ChargingStations ⊆ V be the set of nodes with recharging capability.

## Let B_MAX ∈ ℕ be the drone's battery capacity (discrete units).

----
## State space 𝑆

### S: Each state is a pair

## 𝑠 =(location,battery_remaining)

**where location ∈ V and battery_remaining ∈ \{0,1,...,B_MAX\}.**

## Thus ∣𝑆∣≤∣𝑉∣×(𝐵_𝑀𝐴𝑋+1)

## Actions 𝐴(𝑠)

### A(s): for state 

## 𝑠 = (𝑢,𝑏)

**Move(u → v) for every neighbor**

## u such that 𝑤(𝑢,𝑣) ≤ 𝑏

**w(u,v) ≤ b. This action is only allowed if the drone has enough battery for the edge.**

## Recharge (only available if 𝑢 ∈ ChargingStations u ∈ ChargingStations and 𝑏 < 𝐵_𝑀𝐴𝑋)

**This action sets battery back to full.**

### Transition function result(s, action):

**If action = Move(u→v) and 𝑠 = (𝑢,𝑏)**

## s=(u,b): 𝑟𝑒𝑠𝑢𝑙𝑡((𝑢,𝑏), 𝑀𝑜𝑣𝑒(𝑢→𝑣)) = (𝑣, 𝑏−𝑤(𝑢,𝑣))

**result((u,b),Move(u→v))=(v, b−w(u,v))**

## If action = Recharge at 𝑢

## u:𝑟𝑒𝑠𝑢𝑙𝑡((𝑢,𝑏),𝑅𝑒𝑐ℎ𝑎𝑟𝑔𝑒)=(𝑢,𝐵_𝑀𝐴𝑋)

### Action cost cost(s, action) (edge weight model):

## cost((u,b), Move(u→v)) = w(u,v) (energy consumption for the edge).

**cost((u,b), Recharge) = 0 (recharge does not consume battery; it restores battery but does not reduce total energy consumed).**

## Path cost / evaluation (for UCS / Best-First with f = path_cost):

**The path cost for a sequence of actions is the sum of edge weights along the path (recharge actions contribute 0).**

### Initial and goal states

## initial_state = (StartNode, B_INITIAL).

## is_goal((loc,b)) returns True if loc == GoalNode. Battery remaining at goal may be any non-negative value (the drone must simply arrive)

----

