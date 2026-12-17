# From samples to a playable model

At 48 kHz, one channel is 48,000 numbers per second. Mixing three waves means adding three numbers at each sample index. If two push in opposite directions they partially cancel. Leave output headroom.

## A reversible experiment

The demo makes 480 samples of a synthetic 200 Hz tone with up to eight harmonics. A 10 ms window has 100 Hz Fourier bin spacing. Our tones land exactly on even bins. For each candidate frequency, multiply the samples by a reference sine and average. A matching oscillation accumulates, while other whole cycles cancel. Repeat with cosine to catch a match that starts a quarter cycle away. With our nonzero frequencies below Nyquist, doubling each average gives its synthesis coefficient.

The length of this pair of coefficients gives the bar height. Its angle encodes phase. Add the weighted sines and cosines back together to recover the samples. The demo directly evaluates eight selected DFT bins. An FFT is a fast algorithm for computing the discrete Fourier transform. It reuses intermediate sums.

A pure sine needs one bin here. Hollow reed uses only odd harmonics. Flipping the third harmonic changes the waveform even though all magnitudes stay fixed. Perceived differences may be subtle.

## Recordings

A real attack or vibrato will rarely repeat exactly inside one frame. Analyze overlapping tapered frames, estimate peaks between bins and link plausible continuations across time. A spectrogram shows how energy moves across frequencies. Tracking turns some of those ridges into oscillator instructions. A peak can split, disappear or be noise. Keep the residual left after subtracting the synthesized tracks and listen to it for bow friction, breath and attacks.

Start with a steady vowel and cello on the same pitch. Align their attacks and match harmonics by number. Blend amplitudes while integrating frequency into continuous playback phase. For metal, allow unmatched inharmonic peaks to fade in separately. Triangle weights can steer three sources. Compare with a plain audio crossfade at matched loudness.

- **Time** moves the read position through the tracks. Freeze the envelopes while oscillator phases keep advancing.
- **Coherence** can scale shared vibrato versus independent frequency drift. Measure a common pitch curve first.
- **Material** can steer measured departures from harmonic tuning and high-frequency decay. This is a designed control. Many combinations of object, microphone and gesture can produce similar spectra.

One recording captures a gesture. It cannot tell us how the same player responds to every bow pressure or pitch. Collect several dynamics before trying a learned mapping. A useful AI test would be whether a model trained on some notes predicts held-out envelopes better than interpolation.

Further reading — [The DSP Guide, DFT terminology](https://www.dspguide.com/ch8/2.htm).
