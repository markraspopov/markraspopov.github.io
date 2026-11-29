---
layout: page
title: AI-Based Structural Representation Learning for Antimicrobial Peptide Discovery
description: Deep learning for peptide structure representation and antimicrobial discovery.
img: assets/img/umap.png
importance: 1
category: research
related_publications: true
---

## Overview

Antimicrobial resistance is a growing global health challenge, creating an urgent need for new antimicrobial agents. Antimicrobial peptides (AMPs) are promising candidates, but discovering new ones remains challenging due to the enormous peptide sequence space and the cost of experimental screening.

In this project, I developed a deep learning pipeline to learn compact representations of peptide structures. By combining predicted three-dimensional structures with deep learning, the approach aims to capture structural similarities between peptides and support computational antimicrobial peptide discovery.

## Methodology

### Structure Prediction and Contact Maps

I used ESMFold to predict the three-dimensional structures of peptides from their amino acid sequences. Each predicted structure was converted into a residue contact map, representing the spatial relationships between amino acids. Contact maps were resized to a standardized 64 × 64 representation to accommodate peptides of different lengths.

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        <img src="{{ '/assets/img/peptide_structure.png' | relative_url }}" alt="Predicted peptide structure" title="Predicted peptide structure" class="img-fluid rounded z-depth-1" style="max-width: 100%; height: auto;">
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        <img src="{{ '/assets/img/contact_map.png' | relative_url }}" alt="Peptide residue contact map" title="Peptide residue contact map" class="img-fluid rounded z-depth-1" style="max-width: 100%; height: auto;">
    </div>
</div>
<div class="caption">
    Three-dimensional peptide structures are converted into residue contact maps to represent spatial relationships between amino acids.
</div>

### Structural Feature Learning

I developed a residual convolutional neural network based on ContactGAN to extract structural features from peptide contact maps. The network uses residual connections to preserve information across layers and reconstructs its input maps to encourage the preservation of important structural information.

### Structural Fingerprints

The learned feature maps are converted into fixed-length representations using diagonal mean pooling and L2 normalization, following the DeepFold approach. This produces 32-dimensional structural fingerprints that allow peptides of different lengths to be compared in a shared embedding space.

### Similarity Learning

I used TM-align to calculate structural similarity scores between peptide pairs. These scores guided model training through a ranking loss, encouraging structurally similar peptides to have more similar fingerprints than structurally dissimilar peptides.

## Results

I evaluated the learned fingerprints through a structural retrieval experiment involving 6,316 validation peptides. The approach was compared against length-based retrieval and raw contact-map similarity.

| Retrieval Method | Median TM-score |
|:---|:---:|
| Length-based retrieval | 0.318 |
| Raw contact-map similarity | 0.675 |
| **Learned structural fingerprints** | **0.685** |

The learned fingerprints achieved a median TM-score of 0.685, showing a small observed improvement over raw contact-map similarity. They also reduced each peptide's representation from 4,096 contact-map values to just 32 numerical features.

### Structural Fingerprint Visualization

I used UMAP to project the learned fingerprints into two dimensions to explore their organization across antimicrobial and non-antimicrobial peptides.

<div class="row">
    <div class="col-sm-12 mt-3 mt-md-0">
        <img src="{{ '/assets/img/umap.png' | relative_url }}" alt="UMAP visualization of learned structural fingerprints" title="UMAP visualization of learned structural fingerprints" class="img-fluid rounded z-depth-1" style="max-width: 100%; height: auto;">
    </div>
</div>
<div class="caption">
    UMAP visualization of learned structural fingerprints across 31,580 peptides, colored by antimicrobial and non-antimicrobial labels.
</div>

### Structural Retrieval

To examine the learned representations, I compared retrieved peptide pairs using TM-align. The example below shows a query peptide and its nearest neighbor based on fingerprint similarity.

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        <img src="{{ '/assets/img/peptide_alignment.png' | relative_url }}" alt="Structural alignment of retrieved peptides" title="Structural alignment of retrieved peptides" class="img-fluid rounded z-depth-1" style="max-width: 100%; height: auto;">
    </div>
</div>
<div class="caption">
    Structural alignment of a query peptide (red) and its fingerprint-retrieved neighbor (blue). Both peptides contain 36 residues, with a fingerprint cosine similarity of 0.967 and a TM-score of 0.685.
</div>

## Future Work

Future work will focus on evaluating the fingerprints using an independent test set, improving structural retrieval across peptides of different lengths, and investigating their usefulness for antimicrobial peptide prediction and discovery.

## Publication

This work was accepted as a poster at the **2026 IEEE International Conference on Bioinformatics and Biomedicine (BIBM)** in Dallas, Texas, USA.

**M. Raspopov and J. A. Beltran**, "AI-Based Structural Representation Learning for Antimicrobial Peptide Discovery," accepted poster, 2026 IEEE International Conference on Bioinformatics and Biomedicine (BIBM), Dallas, TX, USA, December 1–4, 2026.

This material is based upon work supported by the National Science Foundation under Award No. 2553227.

