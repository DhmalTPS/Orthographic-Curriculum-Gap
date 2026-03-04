# SCRIPT BARRIER — ORTHOGRAPHIC DISCONNECT

## Overview

This report analyzes the failure modes of adapting an English-centric decoder-only LLM to a low-resource, non-Latin script language.

It identifies two core structural problems:

1. **Orthographic Barrier** (tokenization + embedding failures)
2. **Integration Dilemma** (optimization + training instability)

The work frames cross-lingual adaptation as a **constrained manifold alignment problem under data scarcity**.

---

## Core Limitations Identified

### Orthographic Barrier
- Subword vocabulary mismatch
- Embedding space discontinuity
- Lack of shared subword units

### Integration Dilemma
- Catastrophic forgetting
- Gradient interference
- Signal dilution from dataset imbalance
- Representation collapse risk
- Overfitting under low-resource conditions

---

## Proposed Solution Pipeline

### Phase 1 — Orthographic Bridging
- Vocabulary augmentation (preserve English merges)
- Transliteration-based embedding initialization
- Controlled tokenizer expansion

### Phase 2 — Geometric Alignment
- Frozen backbone
- Adapter-based projection layers
- Contrastive cross-lingual alignment (InfoNCE)

### Phase 3 — Constrained Optimization
- Multi-objective loss:
  - English preservation
  - Translation loss
  - Alignment loss
  - Elastic Weight Consolidation (EWC)
- Gradient orthogonalization (conflict projection)

### Phase 4 — Curriculum Scheduling
- Temperature-based sampling
- Gradual loss ramp-up
- English rehearsal to prevent forgetting

### Data Scarcity Mitigation
- Back-translation
- Noise regularization
- Variance preservation penalties
- Retrieval-augmented alignment

---

## Theoretical Framing

Let the pretrained model define:

f_θ : X_e → ℝ^d

The English representation manifold ℳ_e must be preserved while projecting the target language manifold ℳ_t into it.

This is treated as:

Constrained manifold alignment with trust-region optimization.

Adapters parameterize the mapping.
EWC constrains drift.
Contrastive loss enforces local isometry.

---

## Central Claim

Cross-lingual transfer in low-resource settings should not be framed as retraining.

It is a geometric expansion problem:

Preserve the reasoning manifold.
Embed the new script into it.
Constrain optimization.
Control gradient conflict.

The geometry remains.
Only the coordinate system expands.