# TraCNN Architecture Overview

**TraCNN** (Transformer-assisted Convolutional Neural Network) is a hybrid AI architecture designed to process both spatial and temporal information through a modular fusion system. It combines:

- CNNs for spatial feature extraction from images
- Transformers for sequential reasoning over tabular time-series data
- A fusion layer that integrates both modalities into a joint representation for final classification

---

## Module Breakdown

### 1. CNN Backbone

- Input: Synthetic images with class-specific visual patterns (bars, diagonals, squares, etc.)
- Architecture: Shallow convolutional layers with ReLU activations
- Output: Fixed-size spatial embedding vector

Purpose: To capture class-relevant spatial features from noise-enhanced synthetic imagery.

---

### 2. Transformer Head

- Input: Synthetic tabular time-series of features (altitude, velocity, etc.)
- Positional encoding: Learned encodings for temporal order
- Architecture: Multi-head self-attention + feed-forward layers
- Output: Sequence of contextualized embeddings

Purpose: To model temporal dependencies and feature interactions across time.

---

### 3. Fusion Layer

- Inputs: 
  - `cnn_feat` → CNN output  
  - `trans_feat` → Mean-pooled Transformer output
- Mechanism:
  - Both vectors are projected into a shared latent space
  - A gating mechanism determines relative weighting
  - Final fused vector is classified via a linear head

Purpose: To combine both modalities into a unified reasoning path.

---

## Design Philosophy

- Modular: Each component can be trained or replaced independently
- Synthetic-first: Built on synthetic data to allow controlled experimentation
- Explainable: Embeddings, saliency maps, and attention layers are visualized throughout training
- Lightweight: No external dependencies beyond PyTorch ecosystem

---

## Future Extensions

TraCNN is the foundation of a larger multi-modal AI initiative. Upcoming directions include:

- Modality routing via context-aware switches
- Dynamic gating strategies
- Integration with the TENGRA cognitive framework

---

For details on training and visual analysis, refer to the [conclusion.md](https://github.com/alibeydilidev/tracnn/blob/main/conclusion.md).