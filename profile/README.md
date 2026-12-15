# NeuroPulse

**Neuro-inspired continual learning.** This is a final-year research project at the Department of Computer Science and Engineering, University of Moratuwa.

A neural network that learns tasks one after another usually forgets the earlier ones, a problem called *catastrophic forgetting*. We began with a brain-inspired pruning method, Artificial Structure Function Search (ASF-S), and asked whether keeping the parts of a network that matter for how it *functions* could protect old tasks. We tested that idea and the ones that grew from it in fourteen studies. Most of them did not go the way we hoped, and we publish those results with the same care as the positive ones. They led us to our current question: **can a small device keep learning from what it sees, without labels and without a server, and know when its own learning is making it worse?**

📖 **The story so far:** [What fourteen studies taught us, and where we go next](https://github.com/NeuroPulse-Co/Edge-CL/blob/main/showcase/posts/2026-12-12-what-fourteen-studies-taught-us.md) · **Site:** [neuropulse-co.github.io](https://neuropulse-co.github.io)

## How the project fits together

```mermaid
flowchart LR
    W0["W0 · Foundations"] --> W1["W1 · Reproducing ASF-S"]
    W1 --> W2["W2 · AFC pruning protocol"]
    W2 --> W3["W3 · Hard freezing"]
    W2 --> W4["W4 · Metaplastic consolidation"]
    W3 --> W5["W5 · Benchmarking and thesis"]
    W4 --> W5
    W2 --> W6["W6 · Effective AFC"]
    W6 --> W7["W7 · Excitability and use"]
    W7 --> W8["W8 · Learning in the wild"]
```

W3 to W5 follow the original proposal. W6 to W8 are an exploration track that tests the ideas underneath it.

| Workstream | Question | Where it stands (December 2026) |
|---|---|---|
| **W0** Foundations | What problem are we solving, and what do we propose? | Proposal submitted in August 2026. |
| **W1** Reproducing ASF-S | Can we reproduce the published pruning results? | Closed. Steps 0 to 7 of the CIFAR-10 method match the paper. The final recovery step does not: retraining only the last layer loses 10.5 accuracy points, against the paper's 3.78. |
| **W2** AFC pruning protocol | Does preserving Artificial Functional Connectivity (AFC) select better filters than simple scores? | Closed, negative. Corrected PGI loses to simple scores, preserves connectivity no better than random filters, and AFC adds nothing beyond the network's outputs. |
| **W3** Hard freezing | Can freezing each task's most important units let one network learn a sequence of tasks? | Proposal track. |
| **W4** Metaplastic consolidation | Can slowing learning on important weights replace freezing them? | Proposal track. |
| **W5** Benchmarking and thesis | How does our framework compare with PackNet, WSN and EWC? | Planned for February to March 2027. |
| **W6** Effective AFC | Can a brain-grade connectivity measure guide what to keep? | Closed, negative. Reliable and descriptive, but it fails lesion tests. |
| **W7** Excitability and use | Can a per-unit use or excitability state protect what a network needs? | Reopened for x5. A use trace protects old tasks in small networks, but it is weak in a pretrained language model, where forgetting turned out to be mostly a shallow readout loss. x5 (planned) tests whether it carries over to convolutional networks. |
| **W8** Learning in the wild | Can a device keep learning on its own, and know when it is getting worse? | **Current main path.** First study being designed. |

## Repositories

| Repository | What is in it |
|---|---|
| [Edge-CL](https://github.com/NeuroPulse-Co/Edge-CL) | **Current work:** learning in the wild (W8) |
| [Excitability-CL](https://github.com/NeuroPulse-Co/Excitability-CL) | Use traces, excitability, and where forgetting lives in a language model (W7; studies x1 to x4, x5 planned) |
| [eAFC](https://github.com/NeuroPulse-Co/eAFC) | Effective AFC and its lesion tests (W6; studies e1, e1b) |
| [AFC-Prune](https://github.com/NeuroPulse-Co/AFC-Prune) | The AFC pruning protocol and the go/no-go tests (W2; studies s0, s1, r0, s2) |
| [ASF-S](https://github.com/NeuroPulse-Co/ASF-S) | Reproducing ASF-S on MNIST, CIFAR-10, CIFAR-100 and BERT (W1) |
| [ASF-S_Hard_Freezing](https://github.com/NeuroPulse-Co/ASF-S_Hard_Freezing) | Continual learning with hard freezing (W3) |
| [NeuroPulse-Co.github.io](https://github.com/NeuroPulse-Co/NeuroPulse-Co.github.io) | The project website |
| [research-template](https://github.com/NeuroPulse-Co/research-template) | The starting point for every new research repository |
| [.github](https://github.com/NeuroPulse-Co/.github) | Our [record standard](https://github.com/NeuroPulse-Co/.github/blob/main/standards/RECORDS.md), [writing guide](https://github.com/NeuroPulse-Co/.github/blob/main/standards/STYLE.md) and shared tools |

## How we work

Every experiment belongs to a *study* with a question, a hypothesis and a success criterion that we write down before running it. Every run records its code version, seed and environment. Every result says whether it comes from validation or test data. Before each study we write our prediction and what we would report under either outcome, and we read the closest prior work in full. We publish negative results with the same care as positive ones. The details are in our [record standard](https://github.com/NeuroPulse-Co/.github/blob/main/standards/RECORDS.md).

## Team

**Students:** D.M.N.S. Gunarathna · W.B.S.S. Harinakshi · K.W.M.R.S.B. Wanigasooriya · S.W.G.M.Y.G.D.M. Wijekoon
**Supervisors:** Dr. Charith Chitraranjan (internal) · Prof. Varuna de Silva (external, Aston University)
