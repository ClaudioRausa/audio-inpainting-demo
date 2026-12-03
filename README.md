# audio-inpainting-demo

## 🎧 Interactive Audio Demo

**[Open the Audio Inpainting Demo](https://claudiorausa.github.io/audio-inpainting-demo/demo_page/)**

This page provides an interactive listening comparison of different
Packet Loss Concealment (PLC) approaches.

### What can you listen to?

The demo contains 9 selected audio recordings, evaluated under three
randomized packet-loss conditions:

- 10% packet loss
- 20% packet loss
- 30% packet loss

Each recording includes four audio versions:

| Version | Description |
| Clean | Original reference audio |
| Lossy | Audio with simulated packet losses |
| LPC | Reconstruction using the LPC baseline |
| GAN V3 | Reconstruction using the proposed GAN V3 model |

For each packet-loss condition, three examples are provided:
a representative sample, the sample with the largest improvement,
and the least favorable sample.

### Experimental Setup

| Parameter | Value |
| Sampling rate | 16 kHz |
| Packet size | 320 samples |
| Packet duration | 20 ms |
| Packet-loss patterns | Randomized |
| Speakers | p232, p257 |

### Dataset and Attribution

The speech recordings originate from the
[CSTR VCTK Corpus, version 0.92](https://doi.org/10.7488/ds/2645),
created by Junichi Yamagishi, Christophe Veaux, and Kirsten MacDonald,
University of Edinburgh, Centre for Speech Technology Research (CSTR).

The original dataset is distributed under the
[Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).

The audio used in this demonstration has been processed and adapted
for the PLC experiments, including resampling, simulated packet losses,
and audio reconstruction.

**Dataset citation:**

Yamagishi, J., Veaux, C., & MacDonald, K. (2019).
*CSTR VCTK Corpus: English Multi-speaker Corpus for CSTR Voice
Cloning Toolkit (version 0.92).* University of Edinburgh.
https://doi.org/10.7488/ds/2645
