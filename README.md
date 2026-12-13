# Successful bases in Shor's algorithm come in pairs

A small symmetry, and what it does to the search range.

Shor's algorithm normally picks its base $a$ at random from the whole range $1 < a < N$. A base is successful when its order $r$ is even and $a^{r/2} \not\equiv -1 \pmod{N}$. If $a$ is successful, then so is $N - a$, with the same order:

```math
a \text{ successful} \implies N - a \text{ successful}, \qquad \operatorname{ord}_N(N - a) = \operatorname{ord}_N(a)
```

So successful bases come in pairs $\{a, N - a\}$, and there is always an even number of them. Because $N$ is odd, each pair has one odd and one even base, so odd and even successful bases are equally many. The base can be picked from just the lower half, the upper half, the odd bases or the even bases without lowering the probability of success. This does not make Shor's algorithm faster.

This repository holds the blog post: a refresher on Shor's algorithm, the proof, the consequences, and a worked example for $N = 21$.

## Preprint

M. S. Bhatti, [Shor's Algorithm Base Range Reduction: Symmetry of Successful Bases](https://github.com/saadbhattii/Shors-Algorithm-Base-Range-Reduction)
