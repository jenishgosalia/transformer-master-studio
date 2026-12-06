# Transformer Master Studio

An interactive, single-page walkthrough of how a transformer language model works, built around a live toy model that predicts the next token after "The class was about ___".

**Open it:** https://jenishgosalia.github.io/transformer-master-studio/

## What it covers

13 steps: why attention, the stack, input and embeddings, attention, multi-head attention, the feed-forward block, the LM head, how the parts become a transformer (with a comparison of published architectures), sampling, why it won, training, generation with the KV cache, and linear attention.

## Credits

- Paper: Vaswani et al., "Attention Is All You Need" (2017), https://arxiv.org/abs/1706.03762
- Course: Stanford CS329Z, Lecture 2, https://cs329z.stanford.edu/ . The order of explanation and the example sentence follow this lecture.

## Running locally

Open `index.html` in a browser. It is one file with no dependencies and no build step.
