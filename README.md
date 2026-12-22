# Six piles of two cards need twenty-three moves to reverse

## Original statement

Reversing the order of the six piles $\{1,1\},\dots,\{6,6\}$ needs exactly $23$ moves: $a(6)=23$, one more than $\lceil 6\cdot11/3\rceil=22$.

## Source or original work

Martin Strehler, arXiv 2612.11309 version 1, Section 1, citing a computer search by others.

## Definitions and assumptions

Cards are named by their starting pile, so pile $i$ starts as $\{i,i\}$ and must end as $\{7-i,7-i\}$. A move exchanges a card $x$ of pile $i$ with a card $y\ne x$ of pile $i+1$, and $a(6)$ is the least number of moves that reverse the order of the six piles.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Section 1, Introduction

https://arxiv.org/pdf/2612.11309v1

Paper 6b2a01fcc055d8e48efa95e3 / 9 / s1

SHA-256: 14a0a0020f6a06114448902fc4dbec09adad6d8dd83f56253509fbefbd46edc4

Page 1, Section 1, third paragraph, six piles need twenty-three moves

but for n = 6 a computer search shows that 23 moves are needed [6, 3].
