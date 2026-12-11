# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Which finite monoids force the cellular automaton entropy dichotomy?

## Original statement

    Classify the finite monoids $M$ for which every unital monoid cellular automaton on the full shift $M^{\mathbb{Z}^D}$, in every integer dimension $D\ge 2$, either is equicontinuous with topological entropy zero or is sensitive to initial conditions with infinite topological entropy.
    
    Show that a finite monoid has this property if and only if every element has a two-sided multiplicative inverse.

## Source or original work

    Niccolò Castronuovo, Alberto Dennunzio, Jarkko Kari and Luciano Margara. Topological Entropy of Group Cellular Automata is Effectively Computable. Preprint, 2026. Section Nine, second research direction, second clause of the final sentence, printed page thirty-two.

## Definitions and assumptions

    The alphabet $M$ is a finite monoid with identity $1$ and the discrete topology. Its full shift $X=M^{\mathbb{Z}^D}$ has the product topology and pointwise multiplication. A cellular automaton here is a continuous map $F:X\to X$ commuting with every shift $\sigma^u$, where $(\sigma^u x)(z)=x(z+u)$. Equivalently it is given by a finite window $W\subseteq\mathbb{Z}^D$ and a local rule $f:M^W\to M$ with $F(x)(z)=f\big((x(z+w))_{w\in W}\big)$. The map $F$ preserves multiplication and the constant identity configuration.
    
    Use the Tychonoff metric $d(x,y)=2^{-\min\{\lVert z\rVert_\infty:x(z)\ne y(z)\}}$ for distinct configurations and $d(x,x)=0$. Equicontinuity means that for every $\varepsilon>0$ there exists $\delta>0$ such that for all $x,y\in X$ and all $k\in\mathbb{N}$, $d(x,y)<\delta$ implies $d(F^k x,F^k y)<\varepsilon$. Sensitivity means that some $\varepsilon>0$ works for every $x\in X$ and every $\delta>0$, in that there exist $y\in X$ and $k\in\mathbb{N}$ with $d(x,y)<\delta$ and $d(F^k x,F^k y)\ge\varepsilon$. Forward time includes $k=0$.
    
    The entropy $H(F)$ is taken on the entire full shift. For nonnegative integers $r,t$, let $N_F(r,t)$ count the distinct traces $\big(F^j(x)|_{[-r,r]^D\cap\mathbb{Z}^D}\big)_{0\le j\le t}$ as $x$ ranges over $X$. Then $H(F)=\lim_{r\to\infty}\lim_{t\to\infty}t^{-1}\log N_F(r,t)$, with the value $+\infty$ allowed.
