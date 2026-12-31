Code accompanying A gauge-invariant clustering coefficient for complex-weighted bipartite networks (arXiv:2610.11929).


Code_Complex_Bipartite_Networks.ipynb contains network generation, the clustering coefficient and its two factors (Proposition 3.8), the open-path visibility, the hop-count and apparent distances, the experiments, and Figures 3–6.

## Use

```bash
pip install -r requirements.txt
jupyter notebook Code_Complex_Bipartite_Networks.ipynb
```

Notebook contains:
1. Core functions used by the later sections
2. Experiments, data for figure 3-5
3. Figures 3–5, and numerical results quoted in Section 5 of the paper
4. Heterogeneous strengths, the check of Appendix C.5
5. Figure 6 and the checks of Appendix C.3

All seeds are fixed. Figures are written to `figures/` as PDF and PNG, and the experiment data to `data/`.
