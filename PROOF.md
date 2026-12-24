# The mean number of 2-torsion elements in the class groups of monogenic cubic fields ordered by discriminant

- **Author:** Linh V. H. Le (`Unaffiliated, USA`, ORCID `0009-0009-4743-5806`)
- **Repository:** <https://github.com/linh-math-proofs/monogenic-cubic-fields-2-torsion-class-group-discriminant-ordering>
- **Zenodo DOI:** <https://doi.org/10.5281/zenodo.25555542>
- **Canonical files:** [`RESEARCH_NOTE.pdf`](RESEARCH_NOTE.pdf) · [`RESEARCH_NOTE.tex`](RESEARCH_NOTE.tex) · [`CITATION.cff`](CITATION.cff)

---
## Abstract

Bhargava, Hanke, and Shankar proved that monogenic cubic fields, ordered by the height of a monogenized pair, have average $2$-torsion in the class group equal to $3/2$ (totally real) and $2$ (complex), and average $2$-torsion in the narrow class group equal to $5/2$ (totally real); they left open whether the same holds when the fields themselves are ordered by discriminant. We prove that it does, with power-saving error terms. More generally, for every fixed $n \ge 1$ and every large collection $\Sigma$ of local specifications, the $n$-monogenic averages $5/4 + \rho(\Sigma)/4$, $3/2 + \rho(\Sigma)/2$, and $2 + \rho(\Sigma)/2$ persist under discriminant ordering for monogenized pairs, and for isomorphism classes of fields when $\Sigma$ is negation-invariant (with an explicit corrected density otherwise). The deep cusp of the discriminant region is cut off with rational abc, a Chan--Koymans cusp count, and uniform $2$-torsion bounds; the remaining bulk is handled by a curvature cut in Siegel coordinates and a slab-adapted Frobenius sieve.

## Introduction

A cubic number field $K$ is *monogenic* if $\OO_K = \Z[\alpha]$ for some $\alpha \in \OO_K$. Bhargava, Hanke, and Shankar~\cite{BHS} (henceforth BHS) discovered that monogenicity changes the $2$-part of class groups in a precise way. They ordered *monogenized* pairs $(K,\alpha)$ by the height $H(\alpha)$ of the characteristic polynomial and proved that the mean of $|\Cl(K)[2]|$ is $3/2$ for totally real and $2$ for complex fields~\cite[Thm.~4]{BHS}, and that the mean of $|\Cl^+(K)[2]|$ is $5/2$ for totally real fields~\cite[Thm.~7(c)]{BHS} (with $n = 1$). The first two are the Cohen--Lenstra--Martinet values $5/4$ and $3/2$ with the nontrivial part doubled; the narrow average rises from $2$ (Bhargava--Varma~\cite{BV}) to $5/2$. For $n$-monogenized fields and large families of local conditions they obtained the averages~(eq:targets) below~\cite[Thms.~5--7]{BHS}. Siad~\cite{Siad} proved that in every odd degree the average number of nontrivial $2$-torsion elements of monogenized fields is at most twice the Cohen--Lenstra--Martinet--Malle value, with equality in degree $3$ and, conditional on a tail estimate, in every odd degree $\ge 5$. In both works the ordering is by height of the pair, because that ordering turns the count into a lattice-point count in a compact homogeneous region of the space of binary cubic forms.

Ordering the fields themselves by discriminant is the natural arithmetic question, and Bhargava, Hanke, and Shankar left it open~\cite[\S1.1]{BHS}; the second-moment work of Bhargava, Shankar, and Swaminathan~\cite{BSS} also uses height ordering. Three obstacles stand in the way. First, the number of monogenic cubic fields with $0 < \pm\Disc(K) \le X$ was not known to be asymptotic to a constant times $X^{5/6}$; this was settled in our companion note~\cite{Le432}, with error $O_\varepsilon(X^{2/3+\varepsilon})$, and independently, in every degree and with an unspecified power saving, by Swaminathan~\cite[Thm.~1.8]{Swa26}. Second, a field may carry several monogenizers. Third, and most seriously, the discriminant region
\[
\{(I,J) \in \R^2 : 0 < \pm(4I^3 - J^2) \le 27X\}
\]
in the plane of translation invariants is not compact: it has a cusp along the curve $J^2 = 4I^3$, and pairs with $I(\alpha) \gg X^{1/3}$ are invisible to height ordering yet still have bounded discriminant.

### Main results

For a cubic field $K$ write $\Cl_2(K) := \Cl(K)[2]$ and $\Cl_2^+(K) := \Cl^+(K)[2]$. Let $\mathcal{F}^\pm_{\mathrm{mon}}(X)$ be the set of isomorphism classes of monogenic cubic fields with $0 < \pm\Disc(K) \le X$, and put
\begin{equation}
\Omega^\pm := \{(I,J) \in \R^2 : 0 < \pm(4I^3 - J^2) \le 27\},
\end{equation}
whose areas are
\[
\Area(\Omega^+) = \frac{18\sqrt{3\pi}\,\Gamma(1/6)}{5\cdot 2^{2/3}\,\Gamma(2/3)}, \qquad \Area(\Omega^-) = \sqrt{3}\,\Area(\Omega^+).
\]

**Theorem (Discriminant-ordered analogue of {\cite[Thms.~4 and~7).** {BHS}}]
For every $\varepsilon > 0$ and $X \ge 2$,
\[
\#\mathcal{F}^\pm_{\mathrm{mon}}(X) = \frac{\Area(\Omega^\pm)}{9\pi^2}\,X^{5/6} + O_\varepsilon\bigl(X^{2/3+\varepsilon}\bigr),
\]
and the averages of $|\Cl_2(K)|$ over $\mathcal{F}^+_{\mathrm{mon}}(X)$, of $|\Cl_2(K)|$ over $\mathcal{F}^-_{\mathrm{mon}}(X)$, and of $|\Cl_2^+(K)|$ over $\mathcal{F}^+_{\mathrm{mon}}(X)$ equal
\[
\frac{3}{2} + O_\varepsilon\bigl(X^{-1/48+\varepsilon}\bigr), \qquad 2 + O_\varepsilon\bigl(X^{-1/48+\varepsilon}\bigr), \qquad \frac{5}{2} + O_\varepsilon\bigl(X^{-1/48+\varepsilon}\bigr).
\]
The same three averages hold, with $o(1)$ error, over monogenic cubic fields satisfying any large collection of local specifications (Definition~(def:large)), and with the error terms of Theorem~(thm:B) when that collection is clopen modulo $p^r$.

Theorem~(thm:A) is the case $n = 1$ of a statement for $n$-monogenized fields.

Following~\cite{BHS}, an *$n$-monogenizer* of $K$ is an element $\alpha \in \OO_K$, primitive in $\OO_K/\Z$, with $[\OO_K : \Z[\alpha]] = n$; the pairs $(K,\alpha)$ and $(K',\alpha')$ are isomorphic if some field isomorphism $\tau$ satisfies $\tau(\alpha) = \alpha' + m$ with $m \in \Z$. 

The local specifications $\Sigma = (\Sigma_p)_p$, the density $\rho(\Sigma)$ of sufficiently ramified local pairs, and negation-invariance are recalled in Section~(sec:setup). Let $\Fp(n,X)$ be the set of isomorphism classes of $n$-monogenized pairs with $0 < \pm\Disc(K) \le X$ and local behaviour in $\Sigma$, and let $\Ff(n,X)$ be the set of isomorphism classes of fields admitting at least one such $n$-monogenizer.

**Theorem (Discriminant-ordered analogue of {\cite[Thms.~5--7).** {BHS}}]
Fix $n \ge 1$ and a large collection $\Sigma$ of local specifications for $n$, and put
\[
c^\pm_{n,\Sigma} := \frac{n^{-1/3}}{27}\,\Area(\Omega^\pm)\prod_p \mut_p(\Sigma_p) > 0.
\]
Define the error terms, with implied constants depending on $n$, $\Sigma$, and $\varepsilon$, by
\[
(E_{\mathrm{cnt}},E_{\mathrm{avg}}) := \begin{cases} (X^{2/3+\varepsilon},\ X^{-1/48+\varepsilon}) & \text{if $\Sigma$ is clopen mod $p^2$},\\ (X^{5/6-1/(18r+3)+\varepsilon},\ X^{-\min(\frac{1}{12(r+6)},\frac{1}{18r+3})+\varepsilon}) & \text{if $\Sigma$ is clopen mod $p^r$, $r \ge 3$},\\ (o(X^{5/6}),\ o(1)) & \text{in general}.\end{cases}
\]

-  We have $\#\Fp(n,X) = c^\pm_{n,\Sigma} X^{5/6} + O(E_{\mathrm{cnt}})$, and over $\Fp(n,X)$ the averages of $|\Cl_2(K)|$ $(+)$, $|\Cl_2(K)|$ $(-)$, and $|\Cl_2^+(K)|$ $(+)$ equal
\begin{equation}
\frac{5}{4} + \frac{\rho(\Sigma)}{4}, \qquad \frac{3}{2} + \frac{\rho(\Sigma)}{2}, \qquad 2 + \frac{\rho(\Sigma)}{2},
\end{equation}
each up to $O(E_{\mathrm{avg}})$.

-  If $\Sigma$ is negation-invariant, then $\#\Ff(n,X) = \tfrac12 c^\pm_{n,\Sigma} X^{5/6} + O(E_{\mathrm{cnt}})$ and the field-level averages again equal~(eq:targets) up to $O(E_{\mathrm{avg}})$. In particular, writing $n = m^2 k$ with $k$ squarefree and $\sigma(k) := \sum_{d \mid k} d$, the averages over all $n$-monogenic cubic fields are $\frac54 + \frac{1}{4\sigma(k)}$, $\frac32 + \frac{1}{2\sigma(k)}$, $2 + \frac{1}{2\sigma(k)}$, and over those with $\gcd(\Disc(K),k) = 1$ they are $\frac32, 2, \frac52$ if $k = 1$ and $\frac54, \frac32, 2$ if $k > 1$, all with error $O(X^{-1/48+\varepsilon})$.

-  For general $\Sigma$, put $\mut(\Sigma) := \prod_p \mut_p(\Sigma_p)$ and let $\Sigma'$ be the collection $(\Sigma_p \cap \iota_p\Sigma_p)_p$, with $c^\pm_{n,\Sigma'}$ defined by the same formula. If $\mut_p(\Sigma'_p) = 0$ for some $p$, set $\mut(\Sigma') := 0$ and $\mut(\Sigma')\rho(\Sigma') := 0$. Then $\#\Ff(n,X) = (c^\pm_{n,\Sigma} - \frac12 c^\pm_{n,\Sigma'})X^{5/6} + O(E_{\mathrm{cnt}})$, where $c^\pm_{n,\Sigma} - \frac12 c^\pm_{n,\Sigma'} \ge \frac12 c^\pm_{n,\Sigma} > 0$ because $\mut(\Sigma') \le \mut(\Sigma)$, and the field-level averages are~(eq:targets) with $\rho(\Sigma)$ replaced by
\[
\rho_{\mathrm{fld}}(\Sigma) := \frac{2\mut(\Sigma)\rho(\Sigma) - \mut(\Sigma')\rho(\Sigma')}{2\mut(\Sigma) - \mut(\Sigma')}.
\]

Proposition~(prop:asym) exhibits a clopen collection at $n = 3$ for which $\rho_{\mathrm{fld}}(\Sigma) > \rho(\Sigma)$, so the negation-invariance hypothesis in~(B2) cannot be dropped.

### Strategy

In the coordinates $(I,J)$ of~(eq:syzygy) below, the BHS height condition is a box, while the discriminant condition is the region $\{0 < \pm(4I^3 - J^2) \le 27n^2X\}$, which is unbounded in $I$. We split it at two thresholds into a core, dyadic slabs, and a deep cusp (Figure~(fig:zones)).

\begin{figure}[ht]
\centering
\begin{tikzpicture}[x=0.82cm,y=0.42cm]
  \fill[blue!6] (-1.2,-3.2) rectangle (1.6,3.2);
  \fill[orange!9] (1.6,-3.2) rectangle (5.2,3.2);
  \fill[red!7] (5.2,-3.2) rectangle (9.6,3.2);
  \fill[blue!40!black!55] plot[domain=0.05:9.4,samples=120] (\x,{0.105*(\x)^1.5}) -- plot[domain=9.4:0.05,samples=120] (\x,{max(0,0.105*(\x)^1.5-3.5/\x)}) -- cycle;
  \fill[blue!40!black!55] plot[domain=0.05:9.4,samples=120] (\x,{-0.105*(\x)^1.5}) -- plot[domain=9.4:0.05,samples=120] (\x,{-max(0,0.105*(\x)^1.5-3.5/\x)}) -- cycle;
  \draw[->] (-1.4,0) -- (9.9,0) node[right] {$I$};
  \draw[->] (0,-3.4) -- (0,3.6) node[above] {$J$};
  \draw[thick,domain=0:9.4,samples=60] plot (\x,{0.105*(\x)^1.5});
  \draw[thick,domain=0:9.4,samples=60] plot (\x,{-0.105*(\x)^1.5});
  \foreach \t in {2.4,3.4,4.3} \draw[orange!70!black,densely dashed] (\t,-3.2) -- (\t,3.2);
  \node[align=center,font=\footnotesize] at (0.2,-4.7) {core\\$|I| < 2n^{2/3}X^{1/3}$};
  \node[align=center,font=\footnotesize] at (3.4,-4.7) {dyadic slabs\\$I < n^{2/3}X^{3/8}$};
  \node[align=center,font=\footnotesize] at (7.4,-4.7) {deep cusp\\$I \ge n^{2/3}X^{3/8}$};
  \node[font=\footnotesize,anchor=west] at (6.0,2.75) {$J^2 = 4I^3$};
\end{tikzpicture}
\caption{The region $0 < 4I^3 - J^2 \le 27n^2X$ (dark) and its three zones; the sign $-$ is analogous, just outside the cusp curve $J^2 = 4I^3$. For $I \gg X^{1/3}$ the region is a band of $J$-width $\asymp XI^{-3/2}$ along the branches $J = \pm 2I^{3/2}$ (widths not to scale).}

\end{figure}

The *deep cusp* $I \ge n^{2/3}X^{3/8}$ carries only $O(X^{13/16+\varepsilon})$ pairs even after weighting by $|\Cl_2^+(K)|$: the unweighted count comes from a one-variable slicing argument together with a cusp count for $0 < |4I^3 - J^2| \ll X$ (rational abc plus Chan--Koymans~\cite{CK}), and the weight costs only $X^\varepsilon$ by the uniform torsion bound of Alp\"oge et al.~\cite{Alp26}. Before that bound, the best general estimate, the bound $|\Cl_2(K)| \ll |\Disc(K)|^{0.2784+\varepsilon}$ of Bhargava, Shankar, Taniguchi, Thorne, Tsimerman, and Zhao~\cite{BST3Z}, would overwhelm the main term on the cusp.

The *bulk* $|I| < n^{2/3}X^{3/8}$ is cut into dyadic slabs $I \asymp Z$, and on each slab we count $\SO_A(\Z)$-orbits on pairs of ternary quadratic forms as in~\cite{BHS}. The cut is placed by a balance. On a slab with $I \asymp \kappa n^{2/3}X^{1/3}$, the trivial count $\kappa^{-1/2}X^{5/6}$ (Lemma~(lem:slice)(sl2)) and the Davenport boundary error $\kappa^{3/2}X^{3/4}$ below the Siegel cut (Proposition~(prop:cusp)) are equal at $\kappa = X^{1/24}$, where both are $X^{13/16} = X^{5/6-1/48}$. This is why the bulk stops at $I = n^{2/3}X^{3/8}$ and why the averages carry the error $X^{-1/48}$. For specifications that are clopen only modulo $p^r$ with $r \ge 3$, the exponents $\theta = 1/(18r+3)$ and $\theta' = 1/(12(r+6))$ of Theorem~(thm:B) come from the same kind of balance, between a truncation or tail loss and a Davenport error that grows with the sieve modulus $q^r$ (Propositions~(prop:paircount) and~(prop:bulk)).

Three new ingredients replace the qualitative steps of~\cite{BHS} that do not survive the non-homogeneous slab geometry. In Siegel coordinates, the invariants $I$ and $J$ are affine in the last coordinate, and the slab condition is a curvature condition on the convex function $u \mapsto 2u^{3/2}$, which makes the deep part of the Siegel cusp negligible (Proposition~(prop:cusp)). On the rest of the domain, a sieve against $4$-cycle and $3$-cycle Frobenius classes removes non-generic points with an explicit saving (Proposition~(prop:frob)), replacing Bhargava's qualitative non-generic lemma. Finally, a sheared-sublattice form of the squarefree sieve (Lemma~(lem:shear)) keeps the Davenport error terms of size $\Lambda^4t^4/q$ rather than $\Lambda^4t^4$, which is what allows the sieve to run up to level $X^{1/24}$.

Two simpler approaches fail. The bulk $\{|I| < n^{2/3}X^{3/8},\ 0 < \pm\Disc \le X\}$ is not a homogeneously expanding box, and the BHS asymptotic is proved only for such boxes. The smallest height box containing the bulk has height $\asymp X^{9/8}$, and on it the BHS power-saving error $X^{(9/8)(5/6-\delta_0)}$ swamps the main term $X^{5/6}$ for the small saving $\delta_0$ available. So the bulk cannot be counted by subtracting from a height box. Cauchy--Schwarz with the height-ordered second moment of~\cite{BSS} gives $(XZ^{-1/2})^{1/2}(Z^{5/2})^{1/2} = X^{1/2}Z$ on a slab $I \asymp Z$, which is no better than the trivial bound $XZ^{-1/2}$ when $Z \ge X^{1/3}$.

The pair-level count (Proposition~(prop:paircount)) is a direct sieve on binary cubic forms. The passage from pairs to fields uses that negation $\alpha \mapsto -\alpha$ has no fixed points and that all but $O(X^{2/3+\varepsilon})$ fields have a single monogenizer up to sign (Proposition~(prop:multi)). Swaminathan~\cite[Thm.~1.8]{Swa26} shows that outside $O(X^{5/6-\delta})$ fields every generator of $\OO_K$ has the form $\pm\omega + j$; Proposition~(prop:multi), adapted from~\cite{Le432}, makes this an explicit $O(X^{2/3+\varepsilon})$ for $n = 1$ and extends it to $n$-monogenizers.

### Relation to companion papers

This note builds on three earlier papers of ours. From~\cite{Le432}, which proves the asymptotic for $\#\mathcal{F}^\pm_{\mathrm{mon}}(X)$ stated in Theorem~(thm:A) (obtained independently, with an unspecified power saving, by Swaminathan~\cite[Thm.~1.8]{Swa26}), we adapt the Hall-type cusp and slicing bounds (Lemmas~(lem:hall) and~(lem:slice)), the Taylor-jet/Farey and root-line sector lemmas (Lemmas~(lem:jet) and~(lem:sector)), the direct sieve on binary cubic forms (Proposition~(prop:paircount)), and the multiple-monogenizer bound (Proposition~(prop:multi)), each extended from monogenizers to $n$-monogenizers and to local specifications. The class-group counts of Section~(sec:bulk), the cyclic-field cap (Proposition~(prop:C3)), and the passage from pairs to fields in Section~(sec:fields) are new.

The quartic sequel~\cite{Le451} treats the cusp $0 < |c_4^3 - c_6^2| \ll X$ for binary quartic forms by the same combination of rational abc and~\cite{CK}. Its maximality sieve does not transfer to pairs of ternary quadratic forms. An overramified maximal quartic ring can have a nonmaximal cubic resolvent, so sieving by maximality of the quartic ring gives the wrong local densities; we sieve by maximality of the cubic resolvent, as in~\cite{BHS}.

Finally,~\cite[Thm.~1.4(c)]{Le45} bounds the Hessian of a cubic form $F$ at a solution of the Thue equation $F(x,y) = h$ polynomially in the discriminant, without an abc input. For monogenizers this gives the same kind of cap on $I(\alpha)$ as Lemma~(lem:hall)(hall1). We keep the abc route because Lemma~(lem:hall)(hall2) counts arbitrary integer pairs $(I,J)$.

## Setup and imported results

### Binary cubic forms

For $F(x,y) = ax^3 + bx^2y + cxy^2 + dy^3 \in \Z[x,y]$ put
\[
I(F) := b^2 - 3ac, \qquad J(F) := -2b^3 + 9abc - 27a^2d,
\]
so that
\begin{equation}
4I(F)^3 - J(F)^2 = 27a^2\Disc(F).
\end{equation}
Let $U_n(R)$ denote the forms with $a = n$ over a ring $R$. The substitution $x \mapsto x + ky$ fixes $a$, $I$, $J$, and $\Disc$ and sends $b$ to $b + 3ak$, so the forms
\[
\mathfrak{M}_a := \{(a,b,c,d) \in \Z^4 : 0 \le b < 3a\}
\]
represent each translation class exactly once.

By~\cite[Thm.~2.7]{BHS}, an irreducible $F \in \mathfrak{M}_n$ corresponds to the order $R(F) = \Z + \Z\omega + \Z\beta$ in $K = \Q(\theta)$, $F(\theta,1) = 0$, with $\omega = n\theta$ and $\beta = n\theta^2 + b\theta$. The class $\bar\omega$ is primitive in $R(F)/\Z$, $[R(F):\Z[\omega]] = n$, $\Disc(R(F)) = \Disc(F)$, and $(I(\omega),J(\omega)) = (I(F),J(F))$. 

Moreover $R(F) = \OO_K$ exactly when $F$ is maximal at every prime, in which case $(K,\omega)$ is an $n$-monogenized field. Negating $\omega$ fixes $\beta$ and sends $(n,b,c,d)$ to $(n,-b,c,-d)$.

### Local specifications

Over $\Z_p$ we have $3n\Z_p = p^{v_p(3n)}\Z_p$, so
\[
\mathcal{D}_{n,p} := \bigsqcup_{r=0}^{p^{v_p(3n)}-1}\{nx^3 + rx^2y + cxy^2 + dy^3 : (c,d) \in \Z_p^2\}
\]
is a fundamental domain for translations on $U_n(\Z_p)$. (Remark~2.20 of~\cite{BHS} writes $\gcd(p,3n)$ for the number of slices; the correct number is $p^{v_p(3n)}$, which differs when $p^2 \mid 3n$.) Let $\mut_p$ be the probability measure on $\mathcal{D}_{n,p}$ that is $p^{-v_p(3n)}$ times counting measure on $r$ times Haar measure on $(c,d)$. By~\cite[Cor.~2.19, Lemma~4.33]{BHS}, the set $T_p$ of isomorphism classes of $n$-monogenized \'etale cubic $\Q_p$-algebras is the clopen subset of $\mathcal{D}_{n,p}$ of forms maximal at $p$. We write $T := (T_p)_p$ for the trivial collection, so that $\mathcal{F}^{\mathrm{pairs},\pm}_T(n,X)$ is the set of all $n$-monogenized pairs with $0 < \pm\Disc(K) \le X$.

**Definition.** 
A collection $\Sigma = (\Sigma_p)_p$ with $\Sigma_p \subset T_p$ measurable, $\mut_p(\Sigma_p) > 0$, and $\mut_p(\partial\Sigma_p) = 0$ is *large* if, for all $p$ larger than some $M_0$, $\Sigma_p$ contains every pair whose algebra is not a totally ramified cubic field. It is *clopen modulo $p^r$* $(r \ge 2)$ if every $\Sigma_p$ is clopen and, for $p > M_0$, membership in $\Sigma_p$ depends only on the form modulo $p^r$.

For example, $\Sigma$ is clopen modulo $p^2$ when $\Sigma_p = T_p$ for all large $p$, or when it imposes squarefree discriminant at any set of primes together with finitely many local conditions of any depth.

For $p \mid n$, a pair in $T_p$ is *sufficiently ramified* if its algebra is a totally ramified cubic field, or is $\Q_p \times F$ with $F/\Q_p$ ramified quadratic and $\Z_p[\alpha_p] = \Z_p \times \OO$ for an order $\OO \subset F$. With $\Sigma_p^{\mathrm{sr}} \subset \Sigma_p$ the sufficiently ramified part, put $\rho_p(\Sigma_p) := \mut_p(\Sigma_p^{\mathrm{sr}})/\mut_p(\Sigma_p)$ and
\[
\rho(\Sigma) := \prod_{p \mid n,\ 2 \nmid v_p(n)} \rho_p(\Sigma_p).
\]
Negation $\iota_p(\mathcal{K}_p,\alpha_p) := (\mathcal{K}_p,-\alpha_p)$ preserves $\mut_p$. We call $\Sigma$ *negation-invariant* if $\iota_p\Sigma_p = \Sigma_p$ for all $p$; this holds whenever $\Sigma_p$ depends only on the algebra or on the order $\Z_p[\alpha_p]$.

### Pairs of ternary quadratic forms

Let $V(R)$ be the space of pairs $(A,B)$ of ternary quadratic forms, with cubic resolvent $\Res(A,B) := 4\det(Ax - By)$, acted on by $G(R) = \{(g_2,g_3) \in \GL_2 \times \GL_3 : \det g_2\det g_3 = 1\}$. Let $\mathcal{A}_n$ be a set of representatives for the finitely many $\SL_3(\Z)$-classes of integral ternary forms $A$ with $4\det A = n$, and for $0 \le b < 3n$ put $V_{A,b}(\Z) := \{B : \Res(A,B) \in U_{n,b}(\Z)\}$. Since $\SL_3(\Z) \cap \mathrm{O}_A(\Z) = \SO_A(\Z)$, for every $f \in U_{n,b}(\Z)$ the natural map
\[
\bigsqcup_{A \in \mathcal{A}_n}\SO_A(\Z)\backslash\bigl(V_{A,b}(\Z) \cap \Res^{-1}(f)\bigr) \longrightarrow \SL_3(\Z)\backslash\Res^{-1}(f)
\]
is a bijection. A form is *generic* if its cubic ring lies in an $S_3$-cubic field, and a pair $(A,B)$ is generic if its quartic ring lies in an $S_4$-quartic field. Let $V^{(i)}$ be the real orbit types of~\cite[Constr.~4.8]{BHS}, with $i = 0$ for type $(1111)$, $i = 1$ for type $(112)$, and $i \in \{2+,2-,2\#\}$ for type $(22)$, and let $m_i = |\mathrm{Stab}|$ with $m_1 = 2$ and $m_i = 4$ otherwise. If $f$ corresponds to $\OO_K$ for an $S_3$-cubic field $K$, then by~\cite[Thm.~2.15]{BHS} the fibre $\Res^{-1}(f)$ contains one reducible orbit (the trivial class) and every other orbit is generic, so
\begin{equation}
|\Cl_2(K)| = 1 + \sum_{A \in \mathcal{A}_n}\#\SO_A(\Z)\backslash\bigl(V_{A,b}(\Z)^{(i_\pm),\gen} \cap \Res^{-1}(f)\bigr),
\end{equation}
with $i_+ = 0$ and $i_- = 1$, and $|\Cl_2^+(K)|$ for $\Disc K > 0$ is given by the same formula summed over $i \in \{0,2+,2-,2\#\}$.

### Imported results

We use the following.

},ref=\textup{[I\arabic*]}]

-  *Rational abc*~\cite{Alp26}. Put $\mathrm{tower}(0,x) = x$ and $\mathrm{tower}(h+1,x) = 2^{\mathrm{tower}(h,x)}$. For every $N \ge 0$ and coprime positive $a + b = c$, we have $c \le \mathrm{tower}(3,12N+90)\rad(abc)^{1 + 1/(N+1)}$.

-  *Uniform torsion and discriminant multiplicity*~\cite{Alp26}. There is $C\colon\mathbb{N}\to\mathbb{N}$ such that for $1 \le \ell \le g$ and $[K:\Q] \le g$, $\#\Cl(K)[\ell] \le C(g)|\Disc K|^{1/(g+1)}$, and the number of fields of degree $d \le g$ and discriminant $\pm D$ is at most $C(g)D^{1/(g+1)}$.

-  *Cusp count*~\cite[Thm.~1.2]{CK}. For $X \ge 1$, $Z \ge X^{2/3}$, and $\varepsilon > 0$, the number of $(c_4,c_6) \in \Z^2$ with $0 < |c_4^3 - c_6^2| \le 1728X$, $Z \le c_4 < 2Z$, and $c_6 \ge 0$ is $\ll_\varepsilon Z^\varepsilon(X^{2/3} + X^{1/6}Z^{1/4})$.

-  *Davenport's lemma*~\cite{Dav51}. For a bounded semialgebraic region $\mathcal{R} \subset \R^d$ of bounded complexity, $\#(\mathcal{R} \cap \Z^d) = \Vol(\mathcal{R}) + O(\max(\Vol(\bar{\mathcal{R}}),1))$, where $\Vol(\bar{\mathcal{R}})$ is the largest volume of a coordinate projection.

-  *Geometric sieve and overorder lifts*~\cite[Thms.~3.3, 3.5, \S4.2]{Bha14}. Let $Y \subset \mathbb{A}^d_\Z$ have codimension $k \ge 2$ with the projection hypotheses of~\cite[Thm.~3.5]{Bha14}. Then for skewed boxes $raB$, $a = \mathrm{diag}(t_1,\dots,t_d)$ with $rt_i \ge \kappa$ and $t_i \ge \kappa$ for $i > d-k$, the number of $v \in raB \cap \Z^d$ with $v \bmod p \in Y(\F_p)$ for some $p > M$ is $O(r^d/(M^{k-1}\log M) + r^{d-k+1})$. For $p > 3$, a nonmaximal cubic order that is weakly divisible by $p^2$ lifts to an index-$p$ overorder with fibres of size at most $3$, and the analogous lift for pairs $(Q,C)$ of quartic rings and cubic resolvents has fibres of size at most $6$.

-  *Bhargava--Hanke--Shankar*~\cite{BHS}: the parametrizations, reduction theory and fundamental sets (Constr.~4.8, Thm.~4.10), the count $\ll Y$ of cubic orders of discriminant at most $Y$ and its refinement Cor.~3.35, the Jacobian formulas (Prop.~4.27, Cor.~4.28), Hanke's identity (Lemma~4.30), the maximality criterion (Lemma~4.33), and the local densities (Prop.~4.34, Cor.~4.36); together with Wood's interpretation of binary quartic forms~\cite{Wood}.

## The cusp and the pair count

Throughout, $n \ge 1$ and the sign $\pm$ are fixed.

### Cusp bounds

Lemmas~(lem:hall) and~(lem:slice) adapt the Hall-type cusp and slicing bounds of our companion note~\cite{Le432}.

**Lemma.** 

-  For every $\varepsilon > 0$ there is $C_\varepsilon$ with $|x| \le C_\varepsilon|x^3 - y^2|^{2+\varepsilon}$ for all integers $x,y$ with $x^3 \ne y^2$.

-  For every $\varepsilon > 0$ and $Y \ge 1$,
\[
\mathcal{C}(Y) := \#\{(I,J) \in \Z^2 : 0 < |4I^3 - J^2| \le 27Y,\ I \ge \tfrac14 Y^{2/3}\} \ll_\varepsilon Y^{2/3+\varepsilon}.
\]

**Proof.** 
For~(hall1), put $D := |x^3 - y^2|$. If $x \le 0$, or $y = 0$, or $D \ge x^3$, then $|x| \le D$. Otherwise $x, |y| \ge 1$ and $y^2 < 2x^3$. Let $g := \gcd(x^3,y^2)$, and apply~(imp:abc) to the coprime triple $(x^3/g, y^2/g, D/g)$ with $N := \lceil 4 + 12/\varepsilon\rceil$ and $\delta := 1/(N+1)$. A prime-by-prime comparison of valuations shows $g\rad(x^3y^2D/g^3) \mid x|y|D$, so $x^3 \le K_N(x|y|D)^{1+\delta} < 2K_N x^{5(1+\delta)/2}D^{1+\delta}$ with $K_N := \mathrm{tower}(3,12N+90)$. Hence $x^{(1-5\delta)/2} < 2K_ND^{1+\delta}$, and $2(1+\delta)/(1-5\delta) = 2 + 12/(N-4) \le 2 + \varepsilon$.

For~(hall2), the map $(I,J) \mapsto (c_4,c_6) = (4I,4J)$ is injective with $c_4^3 - c_6^2 = 16(4I^3 - J^2)$. By~(hall1), $c_4 \le C_\varepsilon(432Y)^{2+\varepsilon}$. We cover $[Y^{2/3}, C_\varepsilon(432Y)^{2+\varepsilon}]$ by $O(\log 2Y)$ dyadic ranges $Z \ge Y^{2/3}$ and apply~(imp:CK) with exponent $\varepsilon/6$ on each.

Let $\varphi^\pm_Y(I) := \frac{1}{27}\operatorname{meas}\{J : 0 < \pm(4I^3 - J^2) \le 27Y\}$. A direct computation shows that $\varphi^\pm_Y$ is continuous and unimodal, bounded by $Y^{1/2}$, and bounded by $YI^{-3/2}$ for $I > 0$, so that
\begin{equation}
\int_Z^\infty \varphi^\pm_Y(I)\,dI \le 2YZ^{-1/2} \qquad (Z > 0).
\end{equation}
For $\kappa \ge 2$ write
\[
\Omega^\pm_{n,\kappa}(X) := \{(I,J) : |I| < \kappa n^{2/3}X^{1/3},\ 0 < \pm(4I^3 - J^2) \le 27n^2X\}.
\]

**Lemma.** 
Let $X \ge 2$ and $\kappa \ge 2$.

-  Every $F \in \mathfrak{M}_n$ with $0 < \pm\Disc(F) \le X$ has $I(F) > -2n^{2/3}X^{1/3}$, and $0 \le \Area(\Omega^\pm) - \Area(\Omega^\pm_{1,\kappa}(1)) \le 54\kappa^{-1/2}$.

-  The number of $F \in \mathfrak{M}_n$ with $0 < \pm\Disc(F) \le X$ and $I(F) \ge \kappa n^{2/3}X^{1/3}$ is at most $2n^{-1/3}\kappa^{-1/2}X^{5/6} + O_{n,\varepsilon}(X^{2/3+\varepsilon})$.

-  For every cubic field $K$, $|\Cl_2(K)| \le |\Cl_2^+(K)| \le 4|\Cl_2(K)| \ll_\varepsilon |\Disc K|^\varepsilon$. Consequently, for $\eta > 0$,
\[
\sum_{\substack{(K,\alpha) \in \mathcal{F}^{\mathrm{pairs},\pm}_T(n,X)\\ I(\alpha) \ge n^{2/3}X^{1/3+2\eta}}}|\Cl_2^+(K)| \ll_{n,\varepsilon} X^{5/6-\eta+\varepsilon} + X^{2/3+2\varepsilon},
\]
which is $O(X^{13/16+\varepsilon})$ for $\eta = 1/48$.

**Proof.** 
Part~(sl1) follows from~(eq:syzygy) and from~(eq:tail) with $Y = 1$. For~(sl2), fix $b$ and the integer $c$, so that $I = b^2 - 3nc$ is fixed. Then $J$ runs over one residue class modulo $27n^2$ inside a set of measure $27\varphi^\pm_{n^2X}(I)$, giving $\varphi^\pm_{n^2X}(I)/n^2 + O(1)$ values of $d$. Monotonicity of $\varphi$ in $c$ bounds the error of replacing the sum by an integral, and~(eq:tail) gives the main term on $I < \frac14(n^2X)^{2/3}$. The range $I \ge \frac14(n^2X)^{2/3}$ contributes at most $3n\,\mathcal{C}(n^2X)$ by Lemma~(lem:hall)(hall2).

For~(sl3), the kernel of $\Cl^+(K) \to \Cl(K)$ is $\{\pm1\}^{r_1}/\mathrm{sgn}(\OO_K^\times)$. It is trivial if $r_1 = 1$ and has order at most $4$ if $r_1 = 3$, because $\mathrm{sgn}(-1) \ne 1$. The bound $|\Cl_2(K)| \ll_\varepsilon |\Disc K|^\varepsilon$ is~(imp:tors) with $\ell = 2$ and $g = \max(3,\lceil 1/\varepsilon\rceil)$. The weighted estimate follows from~(sl2) with $\kappa = X^{2\eta}$.

### Two geometric tools

The next two lemmas (adapted from the Taylor-jet/Farey and root-line sector lemmas of~\cite{Le432}) are used for the nonmaximal tail of the pair sieve and again for multiple monogenizers. Both rest on one observation: a cubic whose invariant $I$ is large compared with its discriminant (Lemma~(lem:jet)), or an element $\alpha$ of an order $R'$ whose invariant $I(\alpha)$ is large compared with $(\mathrm{ind}(\alpha)|\Disc R'|^{1/2})^{2/3}$ (Lemma~(lem:sector)), has two roots that nearly collide. This pins the form to a rational approximation of a near-double root, or pins $\pi(\alpha)$ to a thin sector around a root line.

**Lemma.** 

-  Let $F = (a,b,c,d)$ with $a \ge 1$, let $m \ge 1$ and $\gcd(u_0,m) = 1$, and write $F(u_0S + W, mS) = a_0S^3 + a_1S^2W + a_2SW^2 + aW^3$. Then $(a,u_0,m,a_0,a_1,a_2)$ determines $(b,c,d)$, and
\begin{gather}
a_2^2 - 3aa_1 = m^2I(F), \qquad \Disc(a_0,a_1,a_2,a) = m^6\Disc(F), \notag\\
a_0 \equiv au_0^3 \!\!\pmod m, \quad u_0a_1 \equiv 2a_0 + au_0^3 \!\!\pmod{m^2}, \quad u_0^2a_2 \equiv au_0^3 + u_0a_1 - a_0 \!\!\pmod{m^3}. 
\end{gather}
Moreover $a_1^2 - 3a_0a_2 = m^2\mathcal{H}_F(u_0,m)$, where $\mathcal{H}_F$ is the Hessian of $F$.

-  For $Z \ge 1$, $Y > 0$, and $1 \le a \le Z^{3/4}$,
\[
\#\{F \in \mathfrak{M}_a : Z \le I(F) < 2Z,\ 0 < |\Disc F| \le Y\} \ll YZ^{-1/2} + Z^{3/4}.
\]

**Proof.** 
Part~(jet1) is direct expansion.

For~(jet2), put $s := \sqrt{I}$ and consider the two critical points $x_\sigma := (-b + \sigma s)/(3a)$ of $P(x) := F(x,1)$. Near $x_\sigma$ we have $P(x_\sigma + t) = -\delta_\sigma + \sigma st^2 + at^3$, where $\delta_+\delta_- = -\Disc(F)/(27a^2)$ and $\delta_+ - \delta_- = 4s^3/(27a^2)$. Choose $\sigma$ with $|\delta_\sigma| \le |\delta_{-\sigma}|$. Then $|\delta_{-\sigma}| \ge 2s^3/(27a^2)$, and so $|\delta_\sigma| \le |\Disc F|/(2s^3) \le YZ^{-3/2}/2$: the form has a near-double root at $x_\sigma$.

After translating so that $0 \le x_\sigma < 1$, Dirichlet's theorem with $N = \lceil Z^{1/4}\rceil$ gives a fraction $u_0/m$, $m \le N$, with $|\epsilon| < Z^{-1/4}$ for $\epsilon := u_0 - mx_\sigma$. Taylor expansion of $P$ at $u_0/m = x_\sigma + \epsilon/m$ gives the jets
\[
a_0 = -\delta_\sigma m^3 + \sigma sm\epsilon^2 + a\epsilon^3, \qquad a_1 = 2\sigma sm\epsilon + 3a\epsilon^2, \qquad a_2 = \sigma sm + 3a\epsilon.
\]
Since $a \le Z^{3/4}$ and $|\epsilon| < Z^{-1/4}$, we get $|a_0| \ll YZ^{-3/2}m^3 + m$, $|a_1| \ll Z^{1/4}m$, and $|a_2 - \sigma sm| \le 3Z^{1/2}$, so $a_2$ lies in a fixed interval of length $\ll Z^{1/2}m$. Counting $a_0 \bmod m$, $a_1 \bmod m^2$, and $a_2 \bmod m^3$ via~(eq:jet) gives $\ll (YZ^{-3/2}m^2 + 1)Z^{3/4}m^{-3}$ forms per $(u_0,m)$. Summing over $u_0$ and $m \le N$ gives the claim.

For an order $R'$ in a cubic field, the projection $\pi(x) = x - \frac13\mathrm{Tr}(x)$ maps $R'$ onto a rank-two lattice $\pi(R') \cong R'/\Z$ in the trace-zero plane of $R' \otimes \R$, with covolume $\sqrt{|\Disc R'|/3}$. Write $T_2(\alpha) := \|\pi\alpha\|^2$ and $\mathrm{ind}(\alpha) := [R':\Z[\alpha]]$.

**Lemma.** 
Let $D' := \Disc(R')$.

-  Distinct classes $\pm\bar\alpha$ of primitive elements have non-parallel projections, and $|I(\alpha)| \le \frac32T_2(\alpha)$, with equality if $D' > 0$.

-  The number of classes $\pm\bar\alpha$ with $T_2(\alpha) \le W$ is at most $1 + \pi\sqrt3\,W/\sqrt{|D'|}$.

-  If $M' \ge 1$ and $Z^3 \ge M'^2|D'|$, the number of classes $\pm\bar\alpha$ with $\mathrm{ind}(\alpha) < 2M'$ and $Z \le I(\alpha) < 2Z$ is $\ll 1 + M'Z^{-1/2}$.

**Proof.** 
In a planar lattice of covolume $V$, $k$ pairwise non-parallel vectors of length at most $R_0$ with polar angles in a sector of width $\psi$ satisfy $(k-1)V \le \psi R_0^2$, since consecutive vectors span a parallelogram of area at least $V$. Taking $\psi = \pi$ gives~(sec2).

For~(sec3), the identity $\prod_{i<j}|\alpha_i - \alpha_j| = \mathrm{ind}(\alpha)|D'|^{1/2}$ forces two conjugates of $\alpha$ to be close. If $D' > 0$, the smallest gap is $< 3M'\sqrt{D'}/Z$, so $\pi\alpha$ lies within angle $3M'\sqrt{D'}Z^{-3/2}$ of one of the three root lines $\{x_i = x_j\}$.

If $D' < 0$, the imaginary part $\beta$ of the complex pair satisfies $|\beta| < M'\sqrt{|D'|}/Z$, so $\pi\alpha$ lies within angle $\sqrt3M'\sqrt{|D'|}Z^{-3/2}$ of the real axis of $1^\perp$. Moreover $\beta^2 < M'^2|D'|/Z^2 \le Z$ by the hypothesis $Z^3 \ge M'^2|D'|$, so $T_2(\alpha) = \frac23I(\alpha) + 4\beta^2 < \frac{16}{3}Z$. In both cases the sector bound with $R_0^2 \ll Z$ gives $\ll 1 + M'Z^{-1/2}$.

### The pair count

**Proposition.** 
Fix $b \in [0,3n)$ and a large $\Sigma$. Let $S^{(b)}_p \subset U_{n,b}(\Z_p)$ be the translate of $\Sigma_p \cap U_{n,b \bmod p^{v_p(3n)}}(\Z_p)$. The number $D^\pm(b;X)$ of irreducible $f \in U_{n,b}(\Z)$ with $0 < \pm\Disc(f) \le X$ and $f \in S^{(b)}_p$ for all $p$ is
\[
D^\pm(b;X) = \frac{n^{-4/3}}{81}\Area(\Omega^\pm)\Bigl(\prod_p\Vol(S^{(b)}_p)\Bigr)X^{5/6} + O(E_b(X)),
\]
where $E_b(X) = X^{2/3+\varepsilon}$ if $\Sigma$ is clopen modulo $p^2$ and $E_b(X) = X^{5/6 - 1/(18r+3)+\varepsilon}$ if $\Sigma$ is clopen modulo $p^r$ with $r \ge 3$.

**Proof.** 
Choose $M_0 \ge 6n$ as in Definition~(def:large), and let $M_* = O_{n,\Sigma}(1)$ be a modulus that fixes all conditions at primes $p \le M_0$. For $p > M_0$, the complement of $S^{(b)}_p$ is the disjoint union of two sets. The first is the nonmaximal locus $\bar S^{\mathrm{nm}}_p$, which by~\cite[Lemma~4.33]{BHS} consists of the $f$ having a root $r_0 \bmod p$ with $p \mid f'(r_0,1)$ and $p^2 \mid f(r_0,1)$. The second is the totally ramified locus $\bar S^{\mathrm{tr}}_p$. Since $p > 3$, tame total ramification forces a triple root modulo $p$, so $\bar S^{\mathrm{tr}}_p \subseteq \{p \mid I,\ p \mid J\}$.

For squarefree $q_2$ coprime to $M_*$, the substitution $f(x + r_0y,y) = nx^3 + c_1x^2y + q_2uxy^2 + q_2^2vy^3$ gives a bijection
\begin{equation}
\textstyle\bigcap_{p \mid q_2}\bar S^{\mathrm{nm}}_p \xrightarrow{\ \sim\ } \{F = (q_2n,c_1,u,v) \in \mathfrak{M}_{q_2n} : c_1 \equiv b \bmod 3n\}
\end{equation}
preserving $I$ and $J$ and dividing $\Disc$ by $q_2^2$. Reducible forms number $O_n(X^{1/2}\log X)$: such a form has a rational root $r$, and writing $g(t + r) = t(t^2 + At + B)$ for $g(t) = t^3 + bt^2 + nct + n^2d$ forces $B^2|A^2 - 4B| \le n^2X$. Inclusion--exclusion in $q_1$ (totally ramified) and $q_2$ (nonmaximal) up to cut-offs $M_1, M_2$ is exact up to tails weighted by the divisor bound $X^{\varepsilon/2}$.

*Case $r = 2$.* This sieve argument adapts the direct binary-cubic-form sieve of~\cite{Le432}. Put $Z_0 := n^{2/3}X^{1/3}$. The range $I \ge \frac14(n^2X)^{2/3}$ costs $O(X^{2/3+\varepsilon})$ by Lemma~(lem:hall)(hall2). Split the rest into $\mathcal{I}_0 := [-2Z_0,Z_0)$ and $O(\log X)$ dyadic ranges $\mathcal{I}$ of values of $I$ with $I \asymp Z \ge Z_0$. On each range put $\Phi_{\mathcal{I}} := \sup_{\mathcal{I}}\varphi^\pm_{n^2X} \ll XZ^{-3/2}$, and note $\int_{\mathcal{I}}\varphi^\pm_{n^2X} \ll XZ^{-1/2}$. Take
\[
M_1 = M_2 := \max(1,n^{1/3}X^{1/3}Z^{-1/2}), \qquad Q'_{\mathcal{I}} := \min(n^{-1}Z^{3/4}, X^{1/3}Z^{-1/4}).
\]

*Main sieve term.* For $q_1 \le M_1$ and $q_2 \le M_2$, use~(eq:nm) and count residue classes of $(I,J)$ modulo $q_1^2$ along arithmetic progressions in $u$, using the unimodality of $\varphi$. For each pair $(q_1,q_2)$ this produces the expected local density times the volume, with error $O(Z + q_1q_2 + \Phi_{\mathcal{I}}/q_2)$. Summing over $q_1 \le M_1$ and $q_2 \le M_2$ gives total error
\[
O\bigl(M_1M_2Z + M_1^2M_2^2 + M_1\Phi_{\mathcal{I}}\log X\bigr) = O(X^{2/3}\log X),
\]
and completing the Euler products costs $O((M_1^{-1} + M_2^{-1})XZ^{-1/2}) = O(X^{2/3})$.

*Totally ramified tail.* For $q_1 > M_1$, the map $(c,d) \mapsto (I,J)$ is injective, there are at most $3Z/q_1$ multiples of $q_1$ in $\mathcal{I}$, and for each such $I$ there are $\ll \Phi_{\mathcal{I}}/q_1 + 1$ admissible values of the invariant $J$. Summing over $M_1 < q_1 \le 4Z$ gives $O(Z\Phi_{\mathcal{I}}M_1^{-1} + Z\log X) = O(X^{2/3}\log X)$.

*Nonmaximal tail on a dyadic range $\mathcal{I* \ne \mathcal{I}_0$, $M_2 < q_2 \le Q'_{\mathcal{I}}$.} Lemma~(lem:jet)(jet2) applied to~(eq:nm), with $Z \le I < 2Z$, $a = q_2n \le Z^{3/4}$, and discriminant bound $X/q_2^2$, gives $O(XM_2^{-1}Z^{-1/2} + Q'_{\mathcal{I}}Z^{3/4}) = O(X^{2/3})$.

*Nonmaximal tail on a dyadic range $\mathcal{I* \ne \mathcal{I}_0$, $q_2 \asymp M \ge \frac12Q'_{\mathcal{I}}$.} Here $(R(F),\pm\bar\omega)$ is an order $R'$ of discriminant $|D'| \le X/M^2$ with a primitive element of index $q_2n < 2Mn$ and $I(\omega) \in \mathcal{I}$. There are $\ll X/M^2$ such orders by~(imp:BHS), and Lemma~(lem:sector)(sec3) (whose hypothesis $Z^3 \ge n^2X \ge (Mn)^2|D'|$ holds) bounds the elements per order by $\ll 1 + M/\sqrt Z$. This gives $O(X/M^2 + X/(M\sqrt Z))$ per dyadic block, hence $O(X/Q_{\mathcal{I}}'^2 + X/(Q'_{\mathcal{I}}\sqrt Z)) = O(X^{2/3})$ in total.

*Nonmaximal tail on $\mathcal{I*_0$.} Here Lemma~(lem:jet)(jet2) does not apply, since $I$ may be small or negative, so we use the order count for every $q_2 \asymp M > M_2 = X^{1/6}$. As before, $\omega$ is a primitive element of an order $R'$ with $|D'| \le X/M^2$ and $\mathrm{ind}(\omega) < 2Mn$, and now $|I(\omega)| \ll Z_0$. In the real case $T_2(\omega) = \frac23I(\omega) \ll X^{1/3}$. In the complex case $4\beta^6 \le |\Disc\Z[\omega]| \le (2Mn)^2X/M^2$, so $\beta^2 \ll X^{1/3}$ and again $T_2(\omega) = \frac23I(\omega) + 4\beta^2 \ll X^{1/3}$. By Lemma~(lem:sector)(sec2), each order carries at most $1 + O(X^{1/3}/\sqrt{|D'|})$ such classes, and partial summation over the $\ll Y$ orders with $|D'| \le Y$ gives
\[
\ll \frac{X}{M^2} + X^{1/3}\Bigl(\frac{X}{M^2}\Bigr)^{1/2} = \frac{X}{M^2} + \frac{X^{5/6}}{M}
\]
per dyadic $M$. Summing over $M \ge M_2 = X^{1/6}$ gives $O(X^{2/3})$.

*Case $r \ge 3$.* Put $\theta := 1/(18r+3)$ and $K_1 := X^{2\theta}$. This $\theta$ is the balance point $(6r+1)\theta = 1/3$, at which the Davenport term $M_1^{r-1}M_2K_1^{3/2}X^{1/2} = X^{1/2+6r\theta}$ below equals the truncation cost $K_1^{-1/2}X^{5/6} = X^{5/6-\theta}$. We truncate to $\Omega^\pm_{n,K_1}(X)$ at cost $O(K_1^{-1/2}X^{5/6} + X^{2/3+\varepsilon}) = O(X^{5/6-\theta+\varepsilon})$ by Lemma~(lem:slice), and we sieve with $M_1 = X^{6\theta}$ and $M_2 = X^{3\theta}$. On this region $|c| \ll K_1X^{1/3}$ and $|d| \ll K_1^{3/2}X^{1/2}$. The set $\bigcap_{p\mid q_1}\bar S^{\mathrm{tr}}_p$ meets at most $q_1^{2r-2}$ classes modulo $q_1^r$, so two-dimensional Davenport on cosets of $(M_*q_1^rq_2^2)\Z^2$ gives error
\[
O\bigl(M_1^{2r-1}M_2^3 + M_1^{r-1}M_2K_1^{3/2}X^{1/2}\bigr) = O\bigl(X^{(12r+3)\theta} + X^{1/2+6r\theta}\bigr) = O(X^{5/6-\theta}),
\]
and completing the Euler products costs $O((M_1^{-1} + M_2^{-1})X^{5/6}) = O(X^{5/6-3\theta})$. For the tail $q_1 > M_1$, counting multiples of $q_1$ among $I$ and $J$ gives
\[
\sum_{M_1 < q_1 \ll X^{1/2}}\Bigl(\frac{K_1^{5/2}X^{5/6}}{q_1^2} + \frac{K_1^{3/2}X^{1/2}}{q_1}\Bigr) \ll K_1^{5/2}M_1^{-1}X^{5/6} + K_1^{3/2}X^{1/2}\log X \ll X^{5/6-\theta}.
\]
For the tail $q_2 > M_2$, iterating the index-$p$ overorder lift~(imp:geo) (fibres of size $\le 3^{\omega(q_2)}$) and applying~\cite[Cor.~3.35]{BHS} gives $O(K_1M_2^{-1}X^{5/6+\varepsilon}) = O(X^{5/6-\theta+\varepsilon})$.

## The bulk: cusp cut and Frobenius sieve

We now count $\SO_A(\Z)$-orbits on $V_{A,b}(\Z)$ whose invariants lie in the bulk $\Omega^\pm_{n,X^{1/24}}(X) = \{|I| < n^{2/3}X^{3/8}\}$. Partition the bulk into the core $S_0 := \Omega^\pm_{n,2}(X)$ and the dyadic slabs
\[
S_\ell := \{\kappa_{\ell}n^{2/3}X^{1/3} \le I < \min(2\kappa_\ell,X^{1/24})n^{2/3}X^{1/3},\ 0 < \pm(4I^3 - J^2) \le 27n^2X\},
\]
where $\kappa_\ell := 2^\ell$ for $\ell \ge 1$, and put $I_\ell := \kappa_{\ell}n^{2/3}X^{1/3}$; for the core put $\kappa_0 := 1$ and $I_0 := n^{2/3}X^{1/3}$. Then $\Area(S_\ell) \ll_n \kappa_\ell^{-1/2}X^{5/6}$, and the BHS height on $S_\ell$ is $\ll \kappa_\ell^3X$.

### Siegel coordinates and the curvature cut

Fix $A \in \mathcal{A}_n$ and a real type $i$. Let $R^{(i)}$ be the BHS fundamental set for $\SO_A(\R)$ on $V^{(i)}$, and let $G_0$ be the ball $\|g - 1\|_F < \frac13$ in $\SO_A(\R)$. Elements of $\mathrm{Stab}(r)$ have order dividing $4$, so they lie at distance at least $\sqrt2$ from the identity, and hence $G_0 \times R^{(i)} \to V$ is injective. Generic integral points have trivial stabilizer in $\SO_A(\Z)$ by~\cite[Thm.~2.17]{BHS}. Averaging over $G_0$ therefore gives the exact identity
\begin{equation}
\#\SO_A(\Z)\backslash\bigl(\mathcal{L}^{(i),\gen} \cap \{(I,J) \in S_\ell\}\bigr) = \frac{1}{m_i\Vol(G_0)}\int_{h \in \mathcal{F}}\#\bigl(hG_0R^{(i)}(S_\ell) \cap \mathcal{L}^{\gen}\bigr)\,dh
\end{equation}
for any subset $\mathcal{L} \subseteq V_{A,b}(\Z)$ invariant under $\SO_A(\Z)$, where $\mathcal{F}$ is a fundamental domain for $\SO_A(\Z)\backslash\SO_A(\R)$. By~\cite[Prop.~4.27]{BHS}, every translate $hG_0R^{(i)}(S_\ell)$ has volume
\[
\Vol\bigl(hG_0R^{(i)}(S_\ell)\bigr) = \frac{|\mathcal{J}|_\infty}{81n^3}\Vol(G_0)\Area(S_\ell).
\]

If $A$ is $\Q$-anisotropic, $\mathcal{F}$ is compact. If $A$ is $\Q$-isotropic, then $A \cong \mathbb{H} \perp \langle c'\rangle$ with $c' \in -n\Q^{\times2}$, so $g_AAg_A^t = A_n$ for some $g_A \in \SL_3(\Q)$, where
\[
A_n := \tfrac12\begin{pmatrix}0&0&1\\0&-2n&0\\1&0&0\end{pmatrix}.
\]
On $V_{A_n,b}$ the coordinates $y = (b_{11},b_{12},b_{13},b_{23},b_{33})$ identify $V_{A_n,b}(\Z)$ with $\Z^5$. Cover $\mathcal{F}$ by translates $g_j\mathcal{S}$ of a Siegel set $\mathcal{S} = \{n(u)a(t)k : |u| \le \frac12,\ t \ge \frac12\}$ with $a(t) = \mathrm{diag}(t^{-2},1,t^2)$ and measure $t^{-2}\,du\,d^\times t\,dk$. After clearing a fixed denominator $M_A$, the lattices $L_j \subseteq \Z^5$ have index $D_j$, and $n(u)a(t)kG_0R^{(i)}(S_\ell)$ becomes a region $\mathcal{B}_{u,t,k}(S_\ell)$ inside the box with half-sides
\begin{equation}
\Lambda_\ell\cdot(t^{-4},t^{-2},1,t^2,t^4), \qquad \Lambda_\ell \asymp I_\ell^{1/2}.
\end{equation}
A generic point has $y_1 \ne 0$, since $y_1 = 0$ produces a common rational zero of $A$ and $B$. In particular, no generic points occur for $t > t_{0,\ell} := \Lambda_\ell^{1/4}$.

For the core $S_0$ put $t_{1,0} := t_{0,0} = \Lambda_0^{1/4}$. No curvature cut is needed there, because generic points vanish for $t > t_{0,0}$. Since $\Lambda_0t_{1,0}^{-2} = \Lambda_0^{1/2} \asymp X^{1/12}$ and $\Lambda_0^4t_{1,0}^2 = \Lambda_0^{9/2} \asymp X^{3/4}$, Proposition~(prop:frob), Lemma~(lem:shear), and both sieves in Proposition~(prop:bulk) apply verbatim to $S_0$ with $\kappa_0 = 1$.

**Proposition.** 
Let $A$ be $\Q$-isotropic, $\ell \ge 1$, and $t_{1,\ell} := \max(1,X^{1/8}I_\ell^{-1/4})$. The part of the integral~(eq:avg) over $t > t_{1,\ell}$, with $\mathcal{L} = V_{A,b}(\Z)$, is
\begin{equation}
\ll_A \kappa_\ell^{3/2}X^{3/4}\log X + \kappa_\ell^2X^{2/3} \ll_A X^{13/16}\log X.
\end{equation}
Consequently, without any sieving, the number of generic orbits on $S_\ell$ is
\[
O_A\bigl(\kappa_\ell^{-1/2}X^{5/6} + \kappa_\ell^{3/2}X^{3/4}\log X\bigr).
\]

For each fixed $(y_1,\dots,y_4)$ with $|y_1| \asymp 1$, the naive bound counts every integer $y_5$ allowed by the window $I \in [I_\ell,2I_\ell)$, about $I_\ell/|y_1|$ values, against $X^{1/2}I_\ell^{-1/2}/|y_1|$ in the proof below. After integration over $t > t_{1,\ell}$ the naive bound therefore loses a factor of about $I_\ell^{3/2}X^{-1/2} \asymp \kappa_\ell^{3/2} = (I_\ell/(n^{2/3}X^{1/3}))^{3/2}$. The saving comes from the fact that, on a slab with $I \gg X^{1/3}$, the condition $|4I^3 - J^2| \le 27n^2X$ restricts the point $(I,J)$ to a thin neighbourhood of the curved branch $J = \pm 2I^{3/2}$. A line along which $(I,J)$ moves affinely can stay in this neighbourhood only for a short time.

**Proof.** 
Since $g_j$ fixes $A_n$, the point $y/M_A$ has the same invariants as the original pair. Expanding $4\det(A_nx - By)$ shows that both invariants are affine in $y_5$:
\begin{equation}
I = \frac{12n^2y_1}{M_A^2}y_5 + I^\circ(y_1,\dots,y_4), \qquad J = \frac{9n^2(8M_Aby_1 + 24ny_1y_3 - 3y_2^2)}{M_A^3}y_5 + J^\circ(y_1,\dots,y_4).
\end{equation}
Fix $(y_1,\dots,y_4)$ with $y_1 \ne 0$. Along the line, $J = \lambda I + \mu$ with $I \in [I_\ell,2I_\ell)$. Since $4I^3 \ge 32n^2X$ on this range, we have $|4I^3 - J^2| \ge 2I_\ell^{3/2}\,|2I^{3/2} - |J||$. Hence the discriminant condition forces
\[
|f_\sigma(I)| \le \varepsilon_* := \frac{27n^2X}{2I_\ell^{3/2}}, \qquad f_\sigma(I) := 2I^{3/2} - \sigma(\lambda I + \mu),
\]
for some $\sigma \in \{\pm\}$. Since $f_\sigma'' = \frac32I^{-1/2} \ge c_{\mathrm{curv}} \asymp I_\ell^{-1/2}$, the set where $|f_\sigma| \le \varepsilon_*$ has measure at most $4\sqrt{2\varepsilon_*/c_{\mathrm{curv}}} \ll_n X^{1/2}I_\ell^{-1/2}$. By~(eq:affine), $y_5$ therefore ranges over $\ll_A X^{1/2}I_\ell^{-1/2}|y_1|^{-1} + 1$ integers. Summing over the $\ll\Lambda_\ell^3$ triples $(y_2,y_3,y_4)$ and over $1 \le |y_1| \le \Lambda_{\ell}t^{-4}$ gives
\[
\ll_A I_{\ell}X^{1/2}\log X + I_\ell^2t^{-4}.
\]
Integrating against $t^{-3}\,dt$ over $t > t_{1,\ell}$ gives
\[
\ll_A I_{\ell}X^{1/2}t_{1,\ell}^{-2}\log X + I_\ell^2t_{1,\ell}^{-6} \ll X^{1/4}I_\ell^{3/2}\log X + I_\ell^2,
\]
which is~(eq:cuspcut). On $\frac12 \le t \le t_{1,\ell}$, five-dimensional Davenport gives the volume plus $O(\Lambda_\ell^4t^4)$, whose integral is $O(\kappa_\ell^{3/2}X^{3/4})$.

The threshold $t_{1,\ell}$ balances the two parts. Above it the curvature bound is used. Below it, every side of the box in~(eq:box) except the $y_1$-side (which Davenport's lemma does not need) is at least $\Lambda_{\ell}t^{-2} \ge \Lambda_{\ell}t_{1,\ell}^{-2} \asymp \kappa_{\ell}X^{1/12}$. This is the condition the Davenport and sheared-lattice counts require (moduli at most $\Lambda t^{-2}$, as in Proposition~(prop:frob) and Lemma~(lem:shear)(sh3)), and it leaves room for sieve moduli up to $X^{1/24}$ in Proposition~(prop:bulk).

### The Frobenius sieve

Bhargava's lemma~\cite[Lemma~14]{dodpf}, used as~\cite[Lemma~4.15]{BHS}, shows qualitatively that non-generic points are negligible in the main body of the fundamental domain. On a slab, both the main term and the domain change with the slab, so we need an explicit saving. A pair is generic as soon as two Frobenius classes certify the full group $S_4$.

**Proposition.** 
Let $P_* := 6nM_A\max_jD_j$ and $P_\ell := c_0\kappa_\ell^{-2/3}X^{1/36}(\log X)^{1/3}$ for a suitable constant $c_0 = c_0(A) > 0$, and assume $P_\ell \ge \max(2P_*,17)$ and $4P_\ell^2 \le \Lambda_{\ell}t_{1,\ell}^{-2}$. Then the integral $I_{\mathrm{ng}}(A;S_\ell)$ of the number of non-generic points of $V_{A,b}(\Z)$ in $hG_0R^{(i)}(S_\ell)$, over $\mathcal{F}$ in the anisotropic case or over $t \le t_{1,\ell}$ in the isotropic case, satisfies
\[
I_{\mathrm{ng}}(A;S_\ell) \ll_A \kappa_\ell^{1/6}X^{29/36}(\log X)^{2/3} \ll_A X^{13/16}(\log X)^{2/3}.
\]

**Proof.** 
For $p > 6n$ and $\tau \in \{(4),(13)\}$, let $\mathcal{U}^{(\tau)}_p \subset V_{A,b}(\F_p)$ be the set where the quartic algebra is \'etale of splitting type $\tau$. If $v \bmod p_1 \in \mathcal{U}^{(4)}_{p_1}$ and $v \bmod p_2 \in \mathcal{U}^{(13)}_{p_2}$, then $Q_v \otimes \Q$ is a quartic field whose Galois group contains a $4$-cycle and a $3$-cycle, hence equals $S_4$. So every non-generic $v$ lies in $\mathcal{N}^{(4)} \cup \mathcal{N}^{(13)}$, where $\mathcal{N}^{(\tau)}$ consists of the $v$ that avoid $\mathcal{U}^{(\tau)}_p$ for every $p > 6n$.

For $p > 6n$, $A \equiv A_n$ modulo $p$~\cite[Lemma~4.24]{BHS}, and an element of $G(\F_p)$ carries $(A_n,\bar B)$ to Wood's binary quartic
\[
b_{11}s^4 + b_{12}s^3t + (b + 3nb_{13})s^2t^2 + nb_{23}st^3 + n^2b_{33}t^4,
\]
an affine bijection of $\F_p^5$~\cite[Rem.~4.6]{BHS},~\cite{Wood}. Counting irreducible quartics and products of a linear and an irreducible cubic gives
\[
|\mathcal{U}^{(4)}_p| = \tfrac14p^2(p-1)^2(p+1), \qquad |\mathcal{U}^{(13)}_p| = \tfrac13p(p^2-1)^2,
\]
so the densities $\alpha^{(\tau)}_p$ are at least $\frac18$.

Let $\mathcal{P}$ be the primes in $(P_\ell,2P_\ell]$. For each modulus $d' \in \{1\} \cup \mathcal{P} \cup \{pq : p \ne q \in \mathcal{P}\}$, we have $d' \le 4P_\ell^2 \le \Lambda_{\ell}t^{-2}$, so Davenport's lemma on the cosets of $D_jd'\Z^5$ counts points with prescribed reductions with error $O(d'\Lambda_\ell^4t^4)$. On $\mathcal{N}^{(\tau)}$ the sum $\sum_{p \in \mathcal{P}}(\mathbf{1}_{\mathcal{U}_p} - \alpha_p)$ equals $-\sum_{p\in\mathcal{P}}\alpha_p \asymp -P_\ell/\log P_\ell$. Expanding the second moment cancels the off-diagonal main terms and gives
\[
\#\bigl(\mathcal{N}^{(\tau)} \cap \mathcal{B}_{u,t,k}(S_\ell)\bigr) \ll_A \frac{\log P_\ell}{P_\ell}\Vol(\mathcal{B}_{u,t,k}(S_\ell)) + P_\ell^2\Lambda_\ell^4t^4.
\]
Integrating over $\frac12 \le t \le t_{1,\ell}$ gives $\ll (\log X)P_\ell^{-1}\kappa_\ell^{-1/2}X^{5/6} + P_\ell^2\kappa_\ell^{3/2}X^{3/4}$. The choice of $P_\ell$ balances the two terms.

### Sheared sublattices

For a squarefree modulus $q$, the set of $y \bmod q^2$ whose resolvent lies outside $S^{(b)}_p$ for all $p \mid q$ is not a union of few cosets of $q^2\Z^5$. If it is treated as such, the Davenport error is multiplied by the number of cosets and the sieve level is lost. The remedy is to describe it as a union of affine sublattices that are sheared along the gradient of the discriminant.

**Lemma.** 
Let $\Sigma$ be clopen modulo $p^2$, let $p > M_0 \ge 6nM_A\max_jD_j$, and let $\Delta := 4I^3 - J^2$.

-  Let $Y_2 := \{\Delta = \partial_{y_5}\Delta = 0\}$. It satisfies the projection hypotheses of~(imp:geo) with $k = 2$, and $\#Y_2(\F_p) \le 19p^3$. If a generic $v$ has $p^2 \mid \Delta(v)$ but $\nabla\Delta(v) \not\equiv 0 \pmod p$, then $p$ divides both $[\OO_{K_4}:Q_v]$ and $[\OO_{K_3}:C_v]$, and $(Q_v,C_v)$ is weakly divisible by $p^2$ in the sense of~(imp:geo).

-  The set $\{y \bmod p^2 : \Res(y/M_A) \notin S^{(b)}_p\}$ is a disjoint union of at most: \textup{(I)} $4p^4$ classes of index $p^6$ sheared in $y_5$; \textup{(II)} $p^5$ classes of index $p^7$ sheared in $(y_4,y_5)$; \textup{(III)} $19p^3$ cosets of $p\Z^5$; \textup{(IV)} $2p^7$ cosets of $p^2\Z^5$; and \textup{(V)} $19p^6$ cosets of $p^2\Z^4 \times p\Z$.

-  Let $\mathcal{B}_q$ be the intersection over $p \mid q$ of these sets, for squarefree $q$ coprime to $M_*$. If $D_jM_*q^2 \le \Lambda t^{-2}$, then
\begin{equation}
\#\bigl(\mathcal{B}_{u,t,k}(S_\ell) \cap \Theta_j(S_{\le M_0} \cap \mathcal{B}_q)\bigr) = \nu(S_{\le M_0})\nu(\mathcal{B}_q)\frac{\Vol(\mathcal{B}_{u,t,k}(S_\ell))}{D_j} + O\Bigl(95^{\omega(q)}\Bigl(\frac{\Lambda^4t^4}{q} + \Lambda^4\Bigr)\Bigr).
\end{equation}

**Proof.** 
For~(sh1), $\Delta$ is cubic in $y_5$ with leading coefficient $6912n^6y_1^3$, and $\Res_{y_5}(\Delta,\partial_{y_5}\Delta)$ has degree $8$ in $y_4$ with leading coefficient $6^{24}n^{26}y_1^{13} \ne 0$. This verifies the projection hypotheses and gives $< 16p^3$ points with $y_1 \ne 0$, while the locus $y_1 = 0$ contributes $< 3p^3$ more. Over $\overline{\F}_p$, the binary quartics of types $(1^31)$, $(1^4)$, $(1^21^2)$, $(2^2)$, and $0$ are equivalent to $s^3(c_4s + c_3t)$ or $c_2s^2t^2$, and $\nabla\Delta = 0$ in both cases. For $p > 3$, a maximal quartic order with $p^2 \mid \Disc$ has one of these types. Hence $\nabla\Delta \not\equiv 0$ together with $p^2 \mid \Delta$ forces a nonmaximal order of type $(1^211)$ or $(1^22)$.

For~(sh2), write $y = v_0 + pw$ with $\Delta(v_0) \equiv 0$. If $p \nmid I(v_0)$, the reduction has a double but not triple root, and Hensel's lemma shows that the algebra is $\Q_p \times F$ with $v_p(\Disc) \le 1$. So $p^2 \mid \Delta$ forces non-maximality whatever $\Sigma_p$ is, and the condition becomes the linear congruence $\Delta(v_0)/p + \nabla\Delta(v_0)\cdot w \equiv 0$. When $\partial_{y_5}\Delta(v_0) \not\equiv 0$ this solves for $w_5$ (Type~I). Otherwise $v_0 \in Y_2(\F_p)$, and we get Type~III if $\nabla\Delta(v_0) \equiv 0$ and Type~V if not.

If $p \mid I(v_0)$, then $p \mid J(v_0)$. On the binary quartic side, the Jacobian determinant $\partial(I,J)/\partial(c_1,c_0)$ equals $81(8c_1c_4^2 - 4c_2c_3c_4 + c_3^3)$, and on $\{I = J = 0\}$ it vanishes at exactly $2p^2 - p$ points. These give Type~IV. At the remaining $< p^3$ points, each of the $\le p^2$ admissible pairs $(I,J) \bmod p^2$ determines $(w_4,w_5)$ linearly in $(w_1,w_2,w_3)$, which gives Type~II.

For~(sh3), fix one of the $\le 5^{\omega(q)}$ assignments of the primes of $q$ to the five types, writing $q = q_1\cdots q_5$, and fix one local class at each prime. By the Chinese remainder theorem, the intersection is the image of $\Z^5$ under a lower-triangular affine map
\begin{align*}
y_r &= y_{r,0} + M_{123}z_r \quad (r \le 3), \qquad y_4 = y_{4,0} + \textstyle\sum_{r\le3}B_r(y_r - y_{r,0}) + M_4z_4,\\
y_5 &= y_{5,0} + \textstyle\sum_{r\le3}C_r(y_r - y_{r,0}) + C_4(y_4 - y_{4,0}) + M_5z_5,
\end{align*}
with $M_{123} = D_jM_*q_1q_2q_3q_4^2q_5^2$, $M_4 = M_{123}q_2$, $M_5 = D_jM_*q_1^2q_2^2q_3q_4^2q_5$, $|B_r| \le q_2$, $|C_r| \le q_1q_2$, and $|C_4| \le q_1$. The pulled-back region has the same semialgebraic complexity and, up to translation, lies in the lower-triangular zonotope $\mathcal{Z}_L := \{G_Lx : x \in [-1,1]^5\}$. Here $(\lambda_1,\dots,\lambda_5) := \Lambda(t^{-4},t^{-2},1,t^2,t^4)$, the diagonal of $G_L$ is $(\lambda_1,\lambda_2,\lambda_3)/M_{123}$, $\lambda_4/M_4$, $\lambda_5/M_5$, and its sub-diagonal entries are $-B_r\lambda_r/M_4$, $(B_rC_4 - C_r)\lambda_r/M_5$, and $-C_4\lambda_4/M_5$.

*Projections.* Let $E \subset \{1,\dots,5\}$ be a set of coordinates with $|E| = d$, and let $\mathcal{C}$ range over sets of columns. Fixing the coordinates $x_r$ with $r \in E \cap \{1,2,3\}$ contributes the factor $\prod_{r \in E\cap\{1,2,3\}}2\lambda_r/M_{123}$, and by Fubini's theorem reduces $\pi_E(\mathcal{Z}_L)$ to a segment (if $|E \cap \{4,5\}| = 1$) or a centrally symmetric polygon (if $\{4,5\} \subseteq E$) in the remaining coordinates. The length of a segment and the area of such a polygon are bounded by sums of $1\times1$ and $2\times2$ minors, so
\[
\Vol_d\bigl(\pi_E(\mathcal{Z}_L)\bigr) \le 2^d\sum_{|\mathcal{C}| = d}\bigl|\det\bigl((G_L)_{E,\mathcal{C}}\bigr)\bigr|.
\]

*Minors.* The number of classes is $q_1^4q_2^5q_3^3q_4^7q_5^6$. For $d = 0$, it is at most $q^7 \ll \Lambda^{7/2}t^{-7} \ll \Lambda^4$ under $\Lambda \ge D_jM_*q^2t^2$. The binding case is $d = 4$ with $E = \{2,3,4,5\}$: multiplying the class count by
\[
\frac{\lambda_2\lambda_3}{M_{123}^2}\cdot\frac{\lambda_4\lambda_5 + q_2\lambda_1\lambda_5 + q_1q_2\lambda_1\lambda_4}{M_4M_5}
\]
gives $O\bigl(\Lambda^4t^4/q + \Lambda^4/(q_1q_3q_4q_5t^2) + \Lambda^4/(q_3q_4q_5t^4)\bigr)$. The remaining minors are smaller, so the total Davenport error is $\ll \Lambda^4t^4/q + \Lambda^4$. Summing over assignments and classes gives the factor $5 \cdot 19 = 95$ per prime.

### Bulk asymptotics

Let $\mathcal{F}^{\mathrm{pairs},\pm}_{\Sigma,S_3}(n,X)$ be the pairs in $\Fp(n,X)$ whose field is an $S_3$-cubic field.

**Proposition.** 
Let $w(K)$ be $|\Cl_2(K)|$ or $|\Cl_2^+(K)|$, with corresponding constant $C_{\mathrm{avg}}$ from~(eq:targets). Put $\kappa_{\mathrm{bulk}} := X^{1/24}$ if $\Sigma$ is clopen modulo $p^2$, and $\kappa_{\mathrm{bulk}} := X^{2\theta'}$ with $\theta' := 1/(12(r+6))$ if $\Sigma$ is clopen modulo $p^r$, $r \ge 3$. Then
\[
\sum_{\substack{(K,\alpha) \in \mathcal{F}^{\mathrm{pairs},\pm}_{\Sigma,S_3}(n,X)\\ (I,J) \in \Omega^\pm_{n,\kappa_{\mathrm{bulk}}}(X)}} w(K) = C_{\mathrm{avg}}\,c^\pm_{n,\Sigma}X^{5/6} + \begin{cases} O(X^{13/16+\varepsilon}) & (r = 2),\\ O(X^{5/6-\theta'+\varepsilon}) & (r \ge 3).\end{cases}
\]

**Proof.** 
*Case $r = 2$.* Fix $b$, $A$, and $i$, and choose small constants $c_{\mathrm{sv}}, c_{\mathrm{top}} > 0$ depending on $A$ and $\Sigma$. The top $O(1)$ slabs with $\kappa_\ell > c_{\mathrm{top}}X^{1/24}$ are bounded without sieving by Proposition~(prop:cusp), and they contribute $O(X^{13/16}\log X)$ to both the count and the main term. The remaining slabs, which include the core $\ell = 0$, are sieved.

Each sieve level below is the smallest one at which its tail drops to $X^{13/16}$. The overorder tail $\kappa_\ell M_2^{-1}X^{5/6}$ forces $M_{2,\ell} \asymp \kappa_\ell X^{1/48}$, and the prefix Davenport tail $M_1^{-1}\kappa_\ell^{-1/2}X^{5/6}$ forces $M_{1,\ell} \asymp \kappa_\ell^{-1/2}X^{1/48}$.

The choice $M'_{1,\ell} \asymp \kappa_\ell^{3/2}X^{1/16}$ makes the geometric-sieve tail $\kappa_\ell^{5/2}M'^{-1}_{1,\ell}X^{5/6}$ at most $X^{13/16}$ for every $\kappa_\ell \le X^{1/24}$. All three are capped by the box condition $Q_\ell^2,\ M_{1,\ell}M'_{1,\ell} \le \Lambda_\ell t_{1,\ell}^{-2}$. Set
\[
M_{1,\ell} := \sqrt{c_{\mathrm{sv}}}\kappa_\ell^{-1/2}X^{1/48}, \qquad M_{2,\ell} := \sqrt{c_{\mathrm{sv}}}\kappa_\ell X^{1/48}, \qquad Q_\ell := M_{1,\ell}M_{2,\ell} = c_{\mathrm{sv}}\kappa_\ell^{1/2}X^{1/24},
\]
and $M'_{1,\ell} := \sqrt{c_{\mathrm{sv}}}\kappa_\ell^{3/2}X^{1/16}$. With these choices, $Q_\ell^2 = c_{\mathrm{sv}}^2\kappa_{\ell}X^{1/12}$ and $M_{1,\ell}M'_{1,\ell} = c_{\mathrm{sv}}\kappa_{\ell}X^{1/12}$ are both at most $\Lambda_{\ell}t_{1,\ell}^{-2}/(D_jM_*)$. The cusp $t > t_{1,\ell}$ costs $O(X^{13/16}\log X)$ by Proposition~(prop:cusp), and restoring it in the main term costs $O(t_{1,\ell}^{-2}\Area(S_\ell)) = O(X^{3/4})$. On $t \le t_{1,\ell}$, non-generic points cost $O(X^{13/16+\varepsilon})$ by Proposition~(prop:frob). Inclusion--exclusion up to $Q_\ell$ with~(eq:shear) gives error
\[
\sum_{q \le Q_\ell}95^{\omega(q)}\Bigl(\frac{\kappa_\ell^{3/2}X^{3/4}}{q} + \kappa_\ell^2X^{2/3}\Bigr) \ll X^{\varepsilon}\bigl(\kappa_\ell^{3/2}X^{3/4} + \kappa_\ell^{5/2}X^{17/24}\bigr) \ll X^{13/16+\varepsilon},
\]
and completing the Euler product costs $O(Q_\ell^{-1+\varepsilon}\kappa_\ell^{-1/2}X^{5/6}) = O(X^{19/24+\varepsilon})$.

For the tail $q > Q_\ell$, write $q = q_1q_2$, where $q_1$ collects the primes $p$ with $\nabla\Delta \equiv 0 \pmod p$ and $q_2$ the rest; then $q_1 > M_{1,\ell}$ or $q_2 > M_{2,\ell}$.

If $q_2 > M_{2,\ell}$, iterated overorder lifts (Lemma~(lem:shear)(sh1) and~(imp:geo)) map the point to an index-$q_2$ overorder pair of discriminant $\le X/M_{2,\ell}^2$, recoverable from $[C_1:\Z[\alpha]] = q_2n$. By~\cite[Cor.~3.35]{BHS} the contribution is $O(\kappa_{\ell}M_{2,\ell}^{-1}X^{5/6+\varepsilon}) = O(c_{\mathrm{sv}}^{-1/2}X^{13/16+\varepsilon})$.

If $q_1 > M_{1,\ell}$ and some prime of $q_1$ exceeds $M'_{1,\ell}$, the geometric sieve~(imp:geo) on $Y_2$ gives $O(\kappa_\ell^{5/2}M_{1,\ell}'^{-1}X^{5/6+\varepsilon} + \kappa_\ell^2X^{2/3+\varepsilon}) = O(X^{13/16+\varepsilon})$.

Otherwise a prefix $q_1^*$ of $q_1$ satisfies $M_{1,\ell} < q_1^* \le M_{1,\ell}M'_{1,\ell}$. It occupies $\le 19^{\omega(q_1^*)}q_1^{*3}$ classes modulo $q_1^*$, and Davenport gives $O(M_{1,\ell}^{-1}\kappa_\ell^{-1/2}X^{5/6+\varepsilon} + \kappa_\ell^{3/2}X^{3/4+\varepsilon}) = O(X^{13/16+\varepsilon})$.

*Case $r \ge 3$.* Here $\theta' = 1/(12(r+6))$ is the balance point $(r+6)\theta' = 1/12$, at which the sieve error $X^{3/4+(r+5)\theta'}$ in~(eq:sieve3) below equals the target $X^{5/6-\theta'}$.

Use the same decomposition on $\Omega^\pm_{n,\kappa_{\mathrm{bulk}}}(X)$, including the core $\ell = 0$, with a small constant $c_{\mathrm{sv}} > 0$ depending on $A$ and $\Sigma$, $M_1 = c_{\mathrm{sv}}X^{\theta'}$, $M_2 = c_{\mathrm{sv}}X^{3\theta'}$, and the slab-dependent level $M'_{1,\ell} := c_{\mathrm{sv}}\kappa_\ell X^{1/12-\theta'}$.

Summing Propositions~(prop:cusp) and~(prop:frob) over the slabs bounds the Siegel cusps and the non-generic points by
\[
O\bigl(\kappa_{\mathrm{bulk}}^{3/2}X^{3/4}\log X\bigr) = O\bigl(X^{3/4+3\theta'}\log X\bigr) \qquad\text{and}\qquad O\bigl(\kappa_{\mathrm{bulk}}^{1/6}X^{29/36}\log X\bigr),
\]
respectively; both are $\ll X^{5/6-\theta'}$.

The sieve uses the decomposition into totally ramified and nonmaximal parts with $q_1 \le M_1$ and $q_2 \le M_2$. The totally ramified condition reduces modulo $p$ into $\{I = J = 0\} \subseteq Y_2(\F_p)$, giving $\le 19^{\omega(q_1)}q_1^{5r-2}$ cosets of $q_1^r\Z^5$, and the nonmaximal condition occupies $\le 23^{\omega(q_2)}q_2^8$ cosets of $q_2^2\Z^5$. Since $q_1^rq_2^2 \le M_1^rM_2^2 \le c_{\mathrm{sv}}^{r+2}X^{1/12}$, the box is large enough for Davenport on the cosets of $(D_jM_*q_1^rq_2^2)\Z^5$, with error $\ll 23^{\omega(q_1q_2)}q_1^{r-2}\kappa_{\mathrm{bulk}}^{3/2}X^{3/4}$ per pair. Summing over $q_1 \le M_1$ and $q_2 \le M_2$ gives
\begin{equation}
O\bigl(M_1^{r-1}M_2\kappa_{\mathrm{bulk}}^{3/2}X^{3/4+\varepsilon}\bigr) = O\bigl(X^{3/4+(r+5)\theta'+\varepsilon}\bigr) = O(X^{5/6-\theta'+\varepsilon}).
\end{equation}
The tails $q_1 > M_1$ and $q_2 > M_2$ are bounded as in the case $r = 2$. The required box conditions hold on every slab, since
\[
M_1^rM_2^2 = c_{\mathrm{sv}}^{r+2}X^{1/12} \qquad\text{and}\qquad M_1M'_{1,\ell} = c_{\mathrm{sv}}^2\kappa_\ell X^{1/12}
\]
are both at most $\Lambda_\ell t_{1,\ell}^{-2}/(D_jM_*) \asymp \kappa_\ell X^{1/12}$ for $c_{\mathrm{sv}}$ small. The overorder and prefix tails cost $O((M_1^{-1} + \kappa_{\mathrm{bulk}}M_2^{-1})X^{5/6+\varepsilon})$. The geometric-sieve tail costs $\sum_\ell\kappa_\ell^{5/2}M'^{-1}_{1,\ell}X^{5/6+\varepsilon} \ll \kappa_{\mathrm{bulk}}^{3/2}X^{3/4+\theta'+\varepsilon} = X^{3/4+4\theta'+\varepsilon}$. In total the tails give
\[
O\bigl((M_1^{-1} + \kappa_{\mathrm{bulk}}M_2^{-1})X^{5/6+\varepsilon} + \kappa_{\mathrm{bulk}}^{3/2}X^{3/4+\theta'+\varepsilon}\bigr) = O(X^{5/6-\theta'+\varepsilon}),
\]
using $5\theta' \le 1/12$.

*Local masses.* By~\cite[Prop.~4.27]{BHS}, the main term is $|\mathcal{J}|_\infty\Vol(\mathcal{F}_A)$ times the volume of the real resolvent region. That volume is $\frac{n^{-4/3}}{81}\Area(\Omega^\pm_{1,\kappa_{\mathrm{bulk}}}(1))X^{5/6}$, and by Lemma~(lem:slice)(sl1) replacing $\Omega^\pm_{1,\kappa_{\mathrm{bulk}}}(1)$ by $\Omega^\pm$ costs $O(\kappa_{\mathrm{bulk}}^{-1/2}X^{5/6})$. By~\cite[Cor.~4.28]{BHS}, the $p$-adic mass of $\Res^{-1}(S^{(b)}_p)$ is $|\mathcal{J}|_p\Vol(\SO_A(\Z_p))V_p(b)$, multiplied by $\frac12(1 + \chi_p(A)\rho^{(b)}_p)$ when $p \mid n$, where $V_p(b)$ and $\rho^{(b)}_p$ depend on $b$ only modulo $p^{v_p(3n)}$. The Chinese remainder theorem on $\Z/3n\Z \cong \prod_{p\mid 3n}\Z/p^{v_p(3n)}\Z$ gives
\begin{equation}
\sum_{b=0}^{3n-1}\prod_pV_p(b)\prod_{p\mid n}\frac{1 + \chi_p(A)\rho^{(b)}_p}{2} = 3n\prod_p\mut_p(\Sigma_p)\prod_{p\mid n}\frac{1 + \chi_p(A)\rho_p(\Sigma_p)}{2}.
\end{equation}
The sum must be taken before dividing: when $\Sigma_p$ is correlated with $b$, the average over $b$ of the per-$b$ ratios differs from the ratio of sums (already at $n = 6$). We have $|\mathcal{J}|_\infty\prod_p|\mathcal{J}|_p = 1$. Each good genus has Tamagawa mass $\tau(\SO_3) = 2$, the genera are indexed by sign vectors subject to Hilbert reciprocity, and Hanke's identity~\cite[Lemma~4.30]{BHS} turns the genus sum into $\frac12(1 + \chi_\infty\rho(\Sigma))$. Adding the trivial class from~(eq:param), whose count is $c^\pm_{n,\Sigma}X^{5/6}$ by Proposition~(prop:paircount), and using $m_1 = 2$ and $m_i = 4$ otherwise, we obtain
\[
1 + \tfrac24\cdot\tfrac{1+\rho}{2} = \tfrac54 + \tfrac{\rho}{4}, \qquad 1 + \tfrac22\cdot\tfrac{1+\rho}{2} = \tfrac32 + \tfrac{\rho}{2}, \qquad 1 + 3\cdot\tfrac24\cdot\tfrac{1+\rho}{2} + \tfrac24\cdot\tfrac{1-\rho}{2} = 2 + \tfrac{\rho}{2}.
\]
In the last formula, the types $0$, $2+$, and $2-$ have $\chi_\infty = +1$ and the type $2\#$ has $\chi_\infty = -1$.

## From pairs to fields

The following multiple-monogenizer bound adapts the corresponding estimate of~\cite{Le432} from monogenizers to $n$-monogenizers. For $n = 1$ it sharpens the bound $O(X^{5/6-\delta})$ of Swaminathan~\cite[Thm.~1.8]{Swa26} on fields with a generator not of the form $\pm\omega + j$ to an explicit $O(X^{2/3+\varepsilon})$.

**Proposition.** 
Let $m_n(\OO_K)$ be the number of classes $\pm\bar\alpha$ of $n$-monogenizers of $K$. For $\varepsilon > 0$,
\[
\sum_{0 < |\Disc K| \le X}\max(m_n(\OO_K) - 1, 0) \ll_{n,\varepsilon} X^{2/3+\varepsilon}.
\]

**Proof.** 
Fix a dyadic range $D_0 \le |\Disc K| < 2D_0$. Call a class *long* if $T_2(\alpha) \ge 4(n^2D_0)^{2/3}$ and *short* otherwise. A long class has $I(\alpha) > \frac14(2n^2D_0)^{2/3}$ by Lemma~(lem:sector)(sec1). In the complex case this uses $4\beta^6 \le n^2|\Disc K|$. Since $|\Aut K| \le 3$, Lemma~(lem:hall)(hall2) bounds long classes in total by $9n\,\mathcal{C}(2n^2D_0) \ll D_0^{2/3+\varepsilon}$.

For short classes, fix one short $\alpha_1$ with form $F_1 \in \mathfrak{M}_n$ and basis $(1,\alpha_1,\beta_1)$. Any other short class has a representative $\alpha_2 = u_0\alpha_1 + y\beta_1$ with $y \ge 1$, $\gcd(u_0,y) = 1$, and $F_1(u_0,y) = \pm n$. Hadamard's inequality in $\pi(\OO_K)$ gives $y \ll_n D_0^{1/6}$.

Applying Lemma~(lem:jet)(jet1) to $F_1$ at $(u_0,m) = (u_0,y)$, we use two identities. The identities $a_2^2 - 3na_1 = y^2I(F_1)$ and $a_1^2 - 3a_0a_2 = y^2\mathcal{H}_{F_1}(u_0,y) = y^2I(\alpha_2)$, together with $|I(\alpha_j)| \le \frac32T_2(\alpha_j) < 6(n^2D_0)^{2/3}$ from Lemma~(lem:sector)(sec1), bound $|a_1|$ and $|a_2|$, and the identity $\Disc(\pm n,a_1,a_2,n) = y^6\Disc K$ bounds their product:
\[
\max(|a_1|,|a_2|) \le A_y \ll_n yD_0^{1/3}, \qquad |a_1a_2| \le B_y \ll_n y^3D_0^{1/2}.
\]

It remains to count the data $(b_1,\pm,y,a_2,a_1)$. The data $(b_1,\pm,y,a_2,a_1)$ determine $\alpha_2$ and $F_1$, and for fixed $(b_1,\pm,y,a_2)$ the last congruence in~(eq:jet) confines $a_1$ to one class modulo $y^3$ inside $|a_1| \le \min(A_y,B_y/|a_2|)$ (and $|a_1| \le A_y$ if $a_2 = 0$). Summing over $a_2$ and $y$ gives
\[
\ll_n\sum_{y \ll D_0^{1/6}}\bigl(yD_0^{1/3} + D_0^{1/2}\log(2D_0)\bigr) \ll D_0^{2/3+\varepsilon},
\]
and summing over dyadic $D_0 \le X$ finishes the proof.

**Proposition.** 
We have $\sum|\Cl_2^+(K)| \ll_{n,\varepsilon} X^{2/3+2\varepsilon}$ over pairs $(K,\alpha) \in \mathcal{F}^{\mathrm{pairs},+}_T(n,X)$ with $K$ cyclic cubic.

**Proof.** 
A cyclic cubic field has square discriminant $\mathfrak{f}_K^2 \le X$, so by~(imp:tors) there are $\ll_\varepsilon X^{1/2+\varepsilon}$ of them. Each carries at most $2m_n(\OO_K)$ pair classes, and Proposition~(prop:multi) bounds the excess multiplicity. The weight costs $X^\varepsilon$ by Lemma~(lem:slice)(sl3).

**Lemma.** 
For every $n$-monogenized $(K,\alpha)$, the pair $(K,-\alpha)$ is not isomorphic to $(K,\alpha)$. If $K$ is an $S_3$-field, $K$ carries exactly $2m_n(\OO_K)$ pair classes.

**Proof.** 
Suppose $\sigma(\alpha) = -\alpha + m$ for some $\sigma \in \Aut(K)$ and $m \in \Z$. If $\sigma = 1$, then $2\alpha \in \Z$. If $\sigma$ has order $3$, then $\sigma^2(\alpha) = \alpha$, so $\alpha \in \Q$. Both are impossible.

**Proof (Proof of Theorems~(thm:A) and~(thm:B)).** 
*Pairs.* Summing Proposition~(prop:paircount) over $b$ by~(eq:crt) gives
\begin{equation}
\#\Fp(n,X) = c^\pm_{n,\Sigma}X^{5/6} + O(E_{\mathrm{cnt}}),
\end{equation}
where $c^\pm_{n,\Sigma} > 0$ because $\mut_p(\Sigma_p) \ge 1 - (2p-1)/p^3$ for $p > M_0$.

For $r = 2$, split the weighted sum into cyclic fields, the $S_3$ bulk, and the $S_3$ cusp:
\[
\sum_{\Fp(n,X)}w(K) = \underbrace{O(X^{2/3+2\varepsilon})}_{\text{Prop.~(prop:C3)}} + \underbrace{C_{\mathrm{avg}}c^\pm_{n,\Sigma}X^{5/6} + O(X^{13/16+\varepsilon})}_{|I| < n^{2/3}X^{3/8},\ \text{Prop.~(prop:bulk)}} + \underbrace{O(X^{13/16+\varepsilon})}_{I \ge n^{2/3}X^{3/8},\ \text{Lemma~(lem:slice)(sl3)}},
\]
where the cusp bound uses $\eta = 1/48$. Dividing by~(eq:pairs) gives the average with error $X^{-1/48+\varepsilon}$.

For $r \ge 3$, the slabs between $X^{2\theta'}$ and $X^{1/24}$ are bounded by Proposition~(prop:cusp), since $\theta' < 1/48$, so the weighted sum is $C_{\mathrm{avg}}c^\pm_{n,\Sigma}X^{5/6} + O(X^{5/6-\theta'+\varepsilon})$. Dividing by~(eq:pairs), whose error is $O(X^{5/6-1/(18r+3)+\varepsilon})$, gives the average with error $X^{-\min(\theta',1/(18r+3))+\varepsilon}$; this is $X^{-\theta'+\varepsilon}$ for $3 \le r \le 11$ and $X^{-1/(18r+3)+\varepsilon}$ for $r \ge 12$.

For a general measurable $\Sigma$, sandwich each $\Sigma_p$ with $p \le M$ between clopen sets differing in measure by less than $\delta$. For $p > M$, use $\{p^2 \nmid \Disc\} \subseteq \Sigma_p \subseteq T_p$. Since $w \ge 1$, applying the clopen case and letting $X \to \infty$, then $\delta \to 0$, then $M \to \infty$ proves~(B1).

*Fields.* By Propositions~(prop:multi) and~(prop:C3) and Lemma~(lem:slice)(sl3), the fields that are cyclic or have $m_n(\OO_K) \ge 2$ contribute $\sum m_n(\OO_K)w(K) \ll X^{2/3+2\varepsilon}$, which is absorbed in every error term. Every other field is an $S_3$-field with exactly the two pair classes $(K,\pm\alpha)$ by Lemma~(lem:neg). If $\Sigma$ is negation-invariant, both or neither of these lie in $\Fp(n,X)$, which gives~(B2). The specializations use $\rho_p(T_p) = 1/(p+1)$~\cite[Cor.~4.36]{BHS}, so that $\rho(T) = 1/\sigma(k)$, and $\rho_p = 0$ under $p \nmid \Disc$ for $p \mid k$. In general,
\[
2\cdot\mathbf{1}_{K \in \Ff} = \sum_{\pm\alpha}\bigl(\mathbf{1}_\Sigma + \mathbf{1}_{\iota\Sigma} - \mathbf{1}_{\Sigma'}\bigr),
\]
and $\iota\Sigma$ has the same counts as $\Sigma$.

If $\mut_p(\Sigma'_p) > 0$ for every $p$, then $\Sigma'$ is large, since for $p > M_0$ both $\Sigma_p$ and $\iota_p\Sigma_p$ contain all pairs that are not totally ramified, and~(B1) applies to it. If $\mut_p(\Sigma'_p) = 0$ for some $p$, the $\Sigma'$-pair count vanishes when $\Sigma$ is clopen (a clopen set of measure zero is empty), and is $o(X^{5/6})$ in general by covering $\Sigma'_p$ with clopen sets of arbitrarily small measure; this matches the convention $\mut(\Sigma') = \mut(\Sigma')\rho(\Sigma') = 0$. Applying~(B1) to $\Sigma$ and $\Sigma'$ gives~(B3).

Theorem~(thm:A) is the case $n = 1$: the product defining $\rho$ is empty, so $\rho = \rho_{\mathrm{fld}} = 1$. Moreover $\prod_p\mut_p(T_p) = 6/\pi^2$ by~\cite[Prop.~4.34]{BHS}, so $\frac12c^\pm_{1,T} = \Area(\Omega^\pm)/(9\pi^2)$, which is Theorem~(thm:A).

**Proposition.** 
Let $n = 3$ and $\Sigma_p = T_p$ for $p \ne 3$. At $p = 3$, let $A_0 \subset T_3$ be the unramified locus and $B_1 := \{3 \mid b,\ 3 \mid c,\ d \equiv 1 \bmod 3\}$, and put $\Sigma_3 := A_0 \cup B_1$. Then $\Sigma$ is clopen modulo $p^2$ and $\rho_{\mathrm{fld}}(\Sigma) > \rho(\Sigma)$, so the field-level and pair-level averages converge, at rate $X^{-1/48+\varepsilon}$, to different limits.

**Proof.** 
On $B := \{3 \mid b,\ 3 \mid c,\ 3 \nmid d\}$ the polynomial $f(1,y) = dy^3 + cy^2 + by + 3$ is $3$-Eisenstein, so $B \subset T_3^{\mathrm{sr}}$. The class $d \bmod 3$ is translation-invariant on $B$, and negation swaps $B_1$ with $B_2 := B \cap \{d \equiv 2\}$. Hence $\Sigma'_3 = A_0$ and $\rho_3(\Sigma'_3) = 0$. With $\mu_B := \mut_3(B)$ and $\mu_{A_0} := \mut_3(A_0)$,
\[
\rho(\Sigma) = \frac{\mu_B}{2\mu_{A_0} + \mu_B} < \frac{\mu_B}{\mu_{A_0} + \mu_B} = \rho_{\mathrm{fld}}(\Sigma). \qedhere
\]

**Remark.** 
A numerical census of all $44{,}982$ cubic fields with $|\Disc K| \le 2\cdot10^5$, computed with unconditional Thue solving for $n \in \{1,2,3,4,6\}$, shows that the number of complex monogenizer classes $\pm\alpha$, namely $\sum_K m_n(\OO_K)$, matches $\frac12c^-_{n,T}X^{5/6}$ to within $1.2\%$ for every $n$. The field counts themselves are still visibly smaller at this range (ratio $0.92$ for $n = 1$ and $0.85$ for $n = 6$), because the multiple-monogenizer term of Proposition~(prop:multi) has size about $X^{2/3}$. Convergence of the $2$-torsion averages is also slow: for complex monogenic fields the field-level average is $1.38$ (and $1.41$ over monogenized pairs) against the limit $2$, consistent with an error term that saves only $X^{1/48}$.

## Verification and Acknowledgments

The language models Gemini 4 Carbon, Claude Opus 5.5, and Gemini 4 Neon did the heavy lifting on both the proof and the prose; the author claims no mastery of the subject. The proof is not computer-checked; the exact symbolic and arithmetic checks of the local densities, resultant computations, and the numerical census are archived at <https://doi.org/10.5281/zenodo.25555542>.

## References

- **[Alp26]** L.~Alp\"oge, Anonymous, and Claude, *Formal proofs of $41$ statements in arithmetic geometry and number theory*, statements announced 7 December 2026, proofs released 12 December 2026, <https://alpo.ge/>; verification report and mirror by A.~V.~Sutherland at <https://math.mit.edu/~drew/alpoge-anon-claude/>.

- **[dodpf]** M.~Bhargava, *The density of discriminants of quintic rings and fields*, Ann. of Math. (2) **172** (2010), no.~3, 1559--1591.

- **[Bha14]** M.~Bhargava, *The geometric sieve and the density of squarefree values of invariant polynomials*, [arXiv:1402.0031](https://arxiv.org/abs/1402.0031), 2014.

- **[BHS]** M.~Bhargava, J.~Hanke, and A.~Shankar, *The mean number of $2$-torsion elements in the class groups of $n$-monogenized cubic fields*, [arXiv:2010.15744](https://arxiv.org/abs/2010.15744), 2020.

- **[BST3Z]** M.~Bhargava, A.~Shankar, T.~Taniguchi, F.~Thorne, J.~Tsimerman, and Y.~Zhao, *Bounds on $2$-torsion in class groups of number fields and integral points on elliptic curves*, J. Amer. Math. Soc. **33** (2020), no.~4, 1087--1099.

- **[BV]** M.~Bhargava and I.~Varma, *On the mean number of $2$-torsion elements in the class groups, narrow class groups, and ideal groups of cubic orders and fields*, Duke Math. J. **164** (2015), no.~10, 1911--1933.

- **[BSS]** M.~Bhargava, A.~Shankar, and A.~A.~Swaminathan, *The second moment of the size of the $2$-class group of monogenized cubic fields*, [arXiv:2506.05539](https://arxiv.org/abs/2506.05539), 2025.

- **[CK]** S.~Chan and P.~Koymans, *Counting elliptic curves by discriminant*, [arXiv:2611.31390](https://arxiv.org/abs/2611.31390), 2026.

- **[Dav51]** H.~Davenport, *On a principle of Lipschitz*, J. London Math. Soc. **26** (1951), 179--183; corrigendum, ibid. **39** (1964), 580.

- **[Le45]** L.~V.~H.~Le, *Exact asymptotics and the $100\%$ conjecture for Thue equations over $\Q$ and imaginary quadratic fields*, Hexagon preprint 2612.04126, Zenodo, 2026, <https://doi.org/10.5281/zenodo.25033790>.

- **[Le432]** L.~V.~H.~Le, *Monogenic cubic fields ordered by discriminant: density zero and the $c^\pm X^{5/6*$ law}, Hexagon preprint 2612.06259, Zenodo, 2026, <https://doi.org/10.5281/zenodo.25540910>.

- **[Le451]** L.~V.~H.~Le, *Binary and monogenic quartic fields ordered by discriminant: density zero, the $X^{5/6*$ and $X^{3/4}$ laws, and integral points on elliptic curves}, Hexagon preprint 2612.06273, Zenodo, 2026, <https://doi.org/10.5281/zenodo.25541027>.

- **[Siad]** A.~Siad, *Monogenicity and $2$-torsion in the class group of number fields of odd degree*, [arXiv:2011.08834](https://arxiv.org/abs/2011.08834), 2020.

- **[Swa26]** A.~A.~Swaminathan, *Counting integral binary forms by invariants and by discriminant*, Hexagon preprint 2612.05546v1, 21 December 2026, <https://hexagonmath.org/pdf/2612.05546>.

- **[Wood]** M.~M.~Wood, *Quartic rings associated to binary quartic forms*, Int. Math. Res. Not. IMRN **2012** (2012), no.~6, 1300--1320.
