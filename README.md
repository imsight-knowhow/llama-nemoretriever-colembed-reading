# llama-nemoretriever-colembed-reading

Sketch repo for reading and lightly experimenting with:

- Title: Llama Nemoretriever Colembed: Top-Performing Text-Image Retrieval Model
- arXiv: https://arxiv.org/abs/2507.05513
- PDF: https://arxiv.org/pdf/2507.05513v1
- Areas: text-image retrieval, late interaction, multimodal embeddings

## Overview (from paper, short)
A unified text-image retrieval model with 1B and 3B variants. The approach adapts NVIDIA Eagle2 VLM with bidirectional attention and a ColBERT-style late interaction mechanism to enable fine-grained multimodal retrieval in a shared embedding space. The 3B variant reports leading results (e.g., NDCG@5 91.0 on ViDoRe V1 and 63.5 on ViDoRe V2 as of 2025-06-27), with discussion of accuracy vs. storage/efficiency trade-offs and a two-stage training strategy.

## Goals
- Collect notes, links, and key takeaways from the paper
- Track related work and resources
- Add small, self-contained experiments or pointers (optional)

## Related Work (initial pointers)
- ColBERT / late interaction retrieval
- CLIP-style multimodal embedding models
- Vision-language models (e.g., BLIP-2, SigLIP, EVA-CLIP)

## Structure
- `/notes/` — personal notes, figures, pointers (to be added)
- `/experiments/` — quick throwaway scripts/notebooks (optional)

## Citation
If you use this repo for your notes, please cite the original paper. Example (fill in if needed):

```
@article{xu2025llama_nemoretriever_colembed,
  title   = {Llama Nemoretriever Colembed: Top-Performing Text-Image Retrieval Model},
  author  = {Mengyao Xu and Gabriel Moreira and Ronay Ak and Radek Osmulski and Yauhen Babakhin and Zhiding Yu and Benedikt Schifferer and Even Oldridge},
  journal = {arXiv preprint arXiv:2507.05513},
  year    = {2025}
}
```
