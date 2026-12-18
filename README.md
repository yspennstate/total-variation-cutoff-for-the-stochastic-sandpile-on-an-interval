# Total variation cutoff for the stochastic sandpile on an interval

**Yitzchak Shmalo**

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [Notation](main.pdf#page=17)

How long does a sandpile take to forget its starting configuration? In the driven, dissipative model on an interval, add a particle at a uniformly chosen site, including the two endpoints, and let the system stabilize. A particle reaching either endpoint is absorbed immediately. At each toppling, the two departing particles jump independently.

The stationary fraction of occupied sites converges to a constant ρ between 3/4 and 1. For every fixed tolerance between zero and one, the worst-case total variation mixing time divided by the length of the interval converges to the same ρ. This gives cutoff and answers Conjectures 5.1, 5.3 and 5.4 of [Campailla, Kaiser, Sava-Huss and Überbacher](https://arxiv.org/abs/2612.07571).

Section 9 gives the coupling argument. Appendix A bounds the separation mixing time at fixed tolerance by the length of the interval plus a term of order its square root. The value of ρ is open.

## Reading and building the paper

The last table gives a meaning for each symbol in context. Follow the section number for the start of that argument or the page number for the introducing passage.

Compile `main.tex` with pdfLaTeX until the cross-references and table widths stabilize. The metadata in `main.notation.json` refers to the supplied PDF. A local build may differ at the byte level.
