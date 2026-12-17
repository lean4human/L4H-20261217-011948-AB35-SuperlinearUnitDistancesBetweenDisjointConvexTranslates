# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős–Pach conjecture on superlinear unit-distance counts for disjoint convex translates

## Original statement

    Is there a real constant $c>0$ such that $h(n)>n^{1+c}$ for all sufficiently large $n$? Equivalently, for every sufficiently large $n$ there is an admissible packing with more than $n^{1+c}$ unit-distance pairs, with the same $c$ for all those $n$.

## Source or original work

    Paul Erdős and János Pach, Variations on the theme of repeated distances, Combinatorica 10(3), 261–269, 1990. See also Valtr’s Conjecture 1 and the last clause of Erdős Problems 956.

## Definitions and assumptions

    For each packing, choose a nonempty compact convex set $C\subseteq\mathbb{R}^2$ and a finite set $X\subseteq\mathbb{R}^2$ with $|X|=n$. The translates $C+x$ for $x\in X$ are pairwise disjoint as sets. The common set $C$ may depend on the packing. Compact convex sets of any dimension are allowed.
    
    The Euclidean distance between two such sets is
    $$\delta(A,B)=\inf\{\|a-b\|_2:a\in A,\ b\in B\}.$$
    Count each unordered pair $\{x,y\}\subseteq X$ with $x\ne y$ and $\delta(C+x,C+y)=1$ once. Let $h(n)$ be the maximum of this count over admissible packings.
