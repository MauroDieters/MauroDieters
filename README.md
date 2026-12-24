# Mauro Dieters

I’m an MSc Artificial Intelligence student at the University of Amsterdam. I build and evaluate vision and language models. One question keeps coming up in my work: **when is extra computation worth it?**

In January 2027, I’ll start my MSc thesis at Elsevier, comparing two ways to find academic reviewers: searching author embeddings directly or finding relevant papers first and then ranking their authors.

[LinkedIn](https://linkedin.com/in/maurodieters) · [Email](mailto:Maurodieters2@gmail.com) · Almere, Netherlands · Open to relocation · Available from 23 August 2027

## Selected research

### [RapidYOLO-Small](https://github.com/MauroDieters/RapidYolo-Small-Final) · How small can a nuclei segmentation model be?

For my bachelor’s thesis, I designed and trained a lightweight PyTorch model to separate cell nuclei in pathology images. I gave the model three prediction tasks so it could learn where nuclei touch as well as which pixels belong to them.

```mermaid
flowchart LR
    A[Pathology image] --> B[Shared CNN features]
    B --> C[Nucleus mask]
    B --> D[Boundaries]
    B --> E[Distance map]
```

I compared backbone and decoder variants and tuned the loss weights with Optuna. Across five folds on 665 NuInsSeg images, excluding ambiguous regions, the final model achieved **0.777 Dice versus 0.678 for U-Net**.

The model used **95.6% fewer parameters** (1.38M vs 31.04M), yet both models processed about 42 images per second. I’d next profile individual layers to understand where inference time goes.

[Read the thesis](https://github.com/MauroDieters/RapidYolo-Small-Final/blob/main/thesis/Efficient_Nuclei_Segmentation_Thesis_Dieters_2025.pdf) · The public repository contains selected architecture details and partial code.

### CVIR · When should a vision-language model revise its answer?

In a two-person study, I designed and implemented a pipeline that samples three reasoning plans, selects a majority answer, checks individual steps and revises the reasoning. I ran batched inference and ablations with vLLM on Snellius.

On 200 EXAMS-V visual questions per model, verification helped the smaller Qwen model and hurt the larger one.

| Accuracy | Zero-shot | Chain-of-thought | Our method |
| --- | ---: | ---: | ---: |
| Qwen 4B | 46.0% | 67.0% | **78.5%** |
| Qwen 8B | 59.5% | **78.0%** | 72.5% |

I’d next test whether disagreement between the initial answers can predict when revision will help.

### [CapCal](https://github.com/ipantelidis/capcal-repro) · How much does passage order influence an LLM reranker?

I built passage-order experiments and SLURM job arrays for three Qwen models across ten retrieval datasets. I also wrote analysis scripts and helped document [how we checked the results](https://github.com/ipantelidis/capcal-repro/blob/main/results/VERIFICATION.md).

In one Qwen3-0.6B comparison, our team found nearly identical mean nDCG@10 scores for CapCal and permutation self-consistency (**0.4479 vs 0.4475**) with **two vs ten decoding passes**. Changing the retrieval and scoring setup reduced the gains, which made the evaluation protocol central to our conclusions.

### [TowerInstruct-7B](https://github.com/DaanHuisman/Tower-gec) · Can a translation model learn grammatical error correction?

Our five-person team fine-tuned all model parameters on four H100 GPUs using FSDP. We kept 30,000 replay examples fixed across runs to isolate the effect of adding Italian or Chinese corrections. I contributed the evaluation results for the joint Italian–Chinese run.

Compared with replay alone, the separate language runs improved Italian F0.5 from **43.79 to 56.36** and Chinese from **23.45 to 27.90**. The Chinese model became more precise but missed more errors.

### Understanding vision-language embeddings

- **[HIVE-C](https://github.com/MauroDieters/MMA-Hyperbolic-Structure-Visualization)** — I added UMAP projections to HIVE and implemented [a nearest-neighbor Recall@k measure](https://github.com/MauroDieters/MMA-Hyperbolic-Structure-Visualization/commit/e5e26d3ac332c9070fd09650bf5878db987c144f) to evaluate how well the 2D view preserves hierarchy when hyperbolic cones are undefined.
- **CLIP interpretability** — In a sparse autoencoder reproducibility study, I built tools to extract CLIP features and reconstructions, measure sparsity and analyze how the choice of vocabulary affects the concepts assigned to individual neurons.

## Applied AI

At **InDomo (WPP)**, I built agents in WPP Open that used brand guidelines to turn campaign briefs into HTML newsletters. On a separate assignment, I used an LLM judge to compare synthetic feedback with interview responses from app users. I also led live client demonstrations and helped teams learn to use the tools.

Through **MyJobbing**, my independent consultancy, I delivered a paid AI workshop for about 12 sales professionals and developed a website policy review prototype. It links findings to annotated screenshots and flags uncertain cases for human review.

One test exposed a gap in the prototype. A claim passed validation because it cited a real evidence ID, even though the source didn’t support it. That’s the next check I’d add to the review workflow.

Outside of AI, I’m a former competitive triathlete who enjoys padel, cooking and robotics.
