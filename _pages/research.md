---
layout: single
title: Research Statement
permalink: /research/
---

## Exploration and Exploitation in Abstract Spaces

Imagine a puzzle in which a few examples show how to transform a grid of colored squares. An agent might spend its first ten attempts tweaking a rule about which colors to replace. On the eleventh, it might notice that the squares form objects and that each object moves as a whole. What would help the agent make that leap sooner?

I think the exploration–exploitation trade-off matters at the level of ideas. By an *abstract space*, I mean the set of ways an agent can represent a problem and the strategies those representations make available. Exploitation might mean refining a promising rule about colors. Exploration might mean asking whether shape, symmetry, or motion offers a better explanation.

The distinction matters when experience is scarce. Ten different answers can all depend on the same mistaken assumption. Yet abandoning an idea after one failed attempt can also be costly. **How can an agent tell whether it needs a better solution within its current representation or a new representation altogether?**

I would start with visual reasoning puzzles and short programming tasks. In both settings, an agent can test a hypothesis against examples and inspect where it fails. One experiment I want to try is to give two agents the same number of attempts. One would generate a fresh solution each time. The other would keep track of the assumptions behind its attempts and use failures to decide which assumption to revisit.

The test I care about most comes on the next problem. If an agent discovers a useful idea in one setting, can it recognize the same structure when the surface details change? I want to build systems that carry those ideas forward, learn when to trust them, and stay willing to revise them.
