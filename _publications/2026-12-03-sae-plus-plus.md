---
title: "SAE++: Cascaded Sparse Autoencoders Learn Multi-Level Visual Concepts in Multimodal LLMs"
collection: publications
category: conferences
permalink: /publication/2026-sae-plus-plus
excerpt: "SAE++ trains a second-level sparse autoencoder on the decoder weights of a first-level one, learning hierarchical visual concepts in multimodal LLMs that support group-level steering."
date: 2026-12-03
venue: "Advances in Neural Information Processing Systems (NeurIPS)"
paperurl: 'https://arxiv.org/abs/2606.16193'
citation: '<b>Zhao, Y.</b><sup>*</sup>, Wang, H.<sup>*</sup>, Ganu, T., Nambi, A., Wang, H. (2026). &quot;SAE++: Cascaded Sparse Autoencoders Learn Multi-Level Visual Concepts in Multimodal LLMs.&quot; <i>Advances in Neural Information Processing Systems (NeurIPS)</i>. (<sup>*</sup>co-first author)'
authors: '<b>Yusong Zhao</b>*, Hengyi Wang*, Tanuja Ganu, Akshay Nambi, Hao Wang'
teaser_image: /images/publications/sae-plus-plus.png
codeurl: 'https://github.com/Wang-ML-Lab/sae-plus-plus'
---

SAE++ is a cascaded sparse autoencoder for learning hierarchical visual concepts in multimodal LLMs. Instead of nesting or stacking sparse codes, a second-level SAE is trained directly on the decoder weights of a first-level SAE. This yields more coherent concept hierarchies than SAE baselines on Qwen3-VL, Gemma-3, and LLaVA, and the learned concept groups support group-level steering interventions.

[Paper (arXiv)](https://arxiv.org/abs/2606.16193) | [Code](https://github.com/Wang-ML-Lab/sae-plus-plus)
