# Antibody Developability Prediction on GDPa1
[Link to Kaggle Original Notebook](https://www.kaggle.com/code/a6du101/antibody-developability-model)
Sequence-based prediction of five antibody developability assays from paired heavy/light chains, on Ginkgo Datapoints' public **GDPa1** benchmark (~240 therapeutic IgGs): self-association (AC-SINS), polyreactivity (PR_CHO), hydrophobicity (HIC), thermostability (Tm2) and expression titer.

## Why I built this

I wanted a project that was a bit outside what I already knew.

Most of my work so far has been on familiar problems, where I knew the shape of the answer before I started. I wanted the opposite. I picked a field I had not worked in, so I would have to read, get confused, and figure things out.

I had some bioinformatics background, but antibodies were new to me. I did not know what developability meant when I started. I had to learn that an antibody has a heavy chain and a light chain, that only part of it is variable, and that drug companies care whether a molecule can actually be made at scale, not just whether it binds.

I chose this problem for three reasons.

**It is a real open problem.** The best public scores are low. In Ginkgo's open competition, the winning submission passed a Spearman of 0.4 on only one of the five assays, and the organisers' own write-up calls for better data rather than better models. So there is no tutorial answer to copy here, and a modest score is an honest result rather than a failure.

**The data is small, so the method matters more than compute.** There are only about 240 antibodies. With data this small it is easy to fool yourself with a lucky split. That forced me to think about leakage, folds, and how to tell a real gain from noise. I think those habits matter more than any single model.

**I wanted to implement a paper, not follow a notebook.** I had never done that before. Reading a paper and turning it into working code is a different skill from training a model someone else has already specified.

What I got out of it was not the scores. It was learning to ask what the model can actually see. The clearest example is Tm2 below: my models scored *worse than random* on it, and the reason turned out to be that the answer was not in the input at all. I would have called that a bug a week ago.

## Status

- [x] Evaluation harness on the dataset's precomputed `hierarchical_cluster_IgG_isotype_stratified_fold` column, via `sklearn.model_selection.PredefinedSplit`, so sequence-similar antibodies never straddle train and test
- [x] Baselines: isotype-only floor, amino-acid composition, mean-pooled p-IgGen embeddings with Ridge
- [ ] Reimplementation of the CrossAbSense cross-attention architecture (PyTorch) — in progress
- [ ] Ablations and error analysis

## Results

Spearman rho, mean +/- std across the five published folds.

| Assay | isotype_only | aa_composition | p-IgGen + Ridge | n |
|---|---|---|---|---|
| AC-SINS_pH7.4 | 0.165 +/- 0.165 | 0.139 +/- 0.101 | **0.395 +/- 0.210** | 242 |
| PR_CHO | 0.080 +/- 0.198 | 0.231 +/- 0.197 | **0.420 +/- 0.076** | 197 |
| HIC | 0.123 +/- 0.089 | **0.420 +/- 0.149** | 0.346 +/- 0.141 | 242 |
| Tm2 | **0.385 +/- 0.201** | -0.172 +/- 0.157 | -0.103 +/- 0.091 | 193 |
| Titer | 0.051 +/- 0.237 | 0.046 +/- 0.088 | **0.241 +/- 0.157** | 239 |

No representation wins across the board, so there is no single headline score.

**Polyreactivity is the most solid result.** p-IgGen reaches 0.420 +/- 0.076 on PR_CHO, the tightest fold-to-fold spread in the table, against 0.231 for composition. A 0.19 gap against a spread of 0.08 is not fold noise.

**The language model does not beat counting amino acids on hydrophobicity.** HIC: composition 0.420 +/- 0.149 against p-IgGen 0.346 +/- 0.141. The 0.074 gap is half of one std, so neither is the winner — but p-IgGen fails to beat a bag-of-residues baseline on the assay with the most published headroom. HIC separates by exposed hydrophobic surface, and residue content is most of that.

**Tm2 is not a sequence task given these inputs.** Both sequence models sit consistently below zero (p-IgGen -0.103 +/- 0.091, negative in nearly every fold) while isotype alone reaches 0.385. Tm2 measures CH2 domain melting, which lives in the constant region, but the only inputs are the variable domains (VH/VL). The constant-region identity is in `hc_subtype`, and the folds are already isotype-stratified.

**Per-fold and pooled rho disagree for the categorical model.** isotype_only's pooled scores collapse to roughly zero or negative on four of five assays (-0.019, -0.187, 0.040, 0.181, -0.088) while p-IgGen's pooled scores track its per-fold means closely. The categorical model emits only three distinct values per fold, refitted each time, so between-fold offsets destroy the pooled ranking even though within-fold ranking survives. The isotype floor is therefore fold-local rather than a true global baseline, which widens p-IgGen's real margins.

Models are compared by **paired per-fold differences**, not by overlapping error bars — every model ran on identical folds, so pairing is both valid and more powerful at n=5.

## Reproduce

1. Accept the terms at [huggingface.co/datasets/ginkgo-datapoints/GDPa1](https://huggingface.co/datasets/ginkgo-datapoints/GDPa1)
2. On Kaggle: add your HF read token as a Secret named `HF_TOKEN`, enable Internet and a GPU
3. Run `gdpa1_baselines.ipynb` top to bottom

## Notes on evaluation

Ginkgo's competition reported best **held-out** Spearman near 0.71 (HIC), 0.39 (Tm2), 0.36 (PR_CHO), 0.34 (AC-SINS) and 0.31 (Titer) on a separate blinded test set. Those are not comparable to cross-validation numbers in this repo and are quoted here only as context for what is achievable.

With ~240 antibodies, fold-to-fold variance is wide. Differences smaller than one standard deviation are not treated as real.

## References

- GDPa1 dataset and the PROPHET-Ab preprint (Ginkgo Datapoints)
- [How to Train an Antibody Developability Model](https://huggingface.co/blog/ginkgo-datapoints/making-antibody-embeddings-and-predictions) — dataset loading and CV protocol followed here
- Ginkgo AbDev competition outcomes (van Niekerk et al., 2026)
- CrossAbSense (ICLR 2026): frozen PLM encoders with bidirectional heavy/light cross-attention
