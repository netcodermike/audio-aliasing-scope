# Audio Aliasing Scope

Explore how undersampling a tone produces a lower apparent frequency on an interactive oscilloscope.

![Running demo](docs/demo.webp)

[Open the browser app](https://surfingcoder.com/apps/audio-aliasing-scope/)

## Run locally

Run the following command in this repository and open [localhost:8000](http://localhost:8000).

    python -m http.server 8000

For a sinusoid sampled at rate R, frequencies separated by an integer multiple of R produce the same sample sequence. The plot uses a signed frequency in the Nyquist interval to preserve sample phase. The playback uses the absolute pitch and generates audio only when requested.

Use the two playback buttons to compare the source pitch with the reconstructed pitch at the current sample rate. A zero-frequency reconstruction is silent.

## Verify

Run the following command with Node.js 22 or newer.

    node --test

## Sampling margin (browser)

Compare headroom below the Nyquist limit. Negative values indicate folding.

Choose **Capture A** below the workspace, adjust the controls, then choose **Capture B**. The two snapshots stay fixed while you experiment. Replace B to try another variation. A new A starts a fresh pair. Clear pair discards both without changing the current view. Captures are local to this page and disappear on reload.

![Two captured browser results](docs/comparison.webp)
