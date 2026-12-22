# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Six piles of two cards need twenty-three moves to reverse

## Original statement

    Reversing the order of the six piles $\{1,1\},\dots,\{6,6\}$ needs exactly $23$ moves: $a(6)=23$, one more than $\lceil 6\cdot11/3\rceil=22$.

## Source or original work

    Martin Strehler, arXiv 2612.11309 version 1, Section 1, citing a computer search by others.

## Definitions and assumptions

    Cards are named by their starting pile, so pile $i$ starts as $\{i,i\}$ and must end as $\{7-i,7-i\}$. A move exchanges a card $x$ of pile $i$ with a card $y\ne x$ of pile $i+1$, and $a(6)$ is the least number of moves that reverse the order of the six piles.
