# Length bounds for a longest path and a longest cycle in a highly connected graph

## Original statement

For every integer $k\ge 2$, if $P$ is a longest path and $C$ a longest cycle in a finite simple $k$-connected graph, then the number of edges of $P$ is at least the number of edges of $C$ minus one, and $C$ has at least $k+1$ edges.

## Source or original work

Xingzhi Zhan, Intersection of a longest path and a longest cycle in a k-connected graph, arXiv preprint 2612.14683, version 1, December 2026. Section 2, opening paragraph of the proof of Theorem 1, page 2.

## Definitions and assumptions

Graphs are finite and simple. A graph is $k$-connected when it has more than $k$ vertices and deleting any set of fewer than $k$ vertices leaves a connected graph. A detour is a path whose length is maximum among all paths of the graph, and a cummerbund is a cycle whose length is maximum among all cycles of the graph. Common vertices are counted once each.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Intersection of a longest path and a longest cycle in a k-connected graph

https://arxiv.org/pdf/2612.14683v1

File SHA-256: 5fe28b8577a7fba52a5ae5070ace55afef3a0cd71cd6857eb61c60e9961b62af

Section 2, lengths of the detour and the cummerbund, page 2

Fix a detour $P$ and a cummerbund $C$, and let $p = e(P)$ and $c = e(C)$. We have $p \ge c - 1$ by opening $C$ at an edge. Also $c \ge k + 1$.
