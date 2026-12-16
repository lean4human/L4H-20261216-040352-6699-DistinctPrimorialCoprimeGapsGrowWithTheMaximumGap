# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    A lower bound on the number of distinct gaps between consecutive integers coprime to a primorial (Erdős Problem 854)

## Original statement

    Does there exist a real constant $c>0$ and an integer $K\ge 2$ such that every integer $k\ge K$ satisfies
    $$|G_k|\ge c M_k\,?$$
    Here $|G_k|$ counts each distinct even gap value once.

## Source or original work

    Paul Erdős, Some Problems on Number Theory, Congressus Numerantium 54 (1986), printed pp. 230 and 232. The finite-list formulation appears in T. F. Bloom’s Erdős Problems, no. 854, second question.

## Definitions and assumptions

    For an integer $k\ge 2$, let $p_1=2<p_2<\cdots$ be the primes and put $n_k=\prod_{j=1}^k p_j$. Write the integers in $[1,n_k-1]$ that are coprime to $n_k$ in increasing order as $1=a_1<\cdots<a_{m_k}=n_k-1$, where $m_k=\varphi(n_k)$. Set
    $$G_k=\{a_{i+1}-a_i:1\le i<m_k\},\qquad M_k=\max G_k.$$
    Every member of $G_k$ is even, since all entries in the list are odd.
