# GPU Audio Lab

Can a playable note move continuously between a cello, a sung vowel and bowed metal? This is a notebook of listening experiments toward a TypeGPU instrument.

## Start here

Open [index.html](index.html) locally in a browser. Press Listen and sweep from one to eight harmonics. Try Hollow reed and predict what happens at four. Flip the phase at eight. The dashed line is the source, and you hear the solid line. RMS error measures the typical sample difference, in the model’s amplitude units.

Open [neighbors.html](neighbors.html) to trace the memory reads of one simulated thread. Predict which cells can feel the disturbance after one step, then swap the buffers. Try selecting thread zero to see the ring wrap around.

Both pages are standalone JavaScript teaching models. The first uses Web Audio for playback. Neither requires a GPU, a build step or a network connection.

## Research notes

- [From samples to a playable model](docs/resynthesis.md)
- [Memory layout and coupled oscillators](docs/gpu.md)

## First GPU milestone

Port the eight-partial reconstruction to TypeGPU and Vite. Compare the actual PCM against the CPU reference across block boundaries before scaling up. Sweep partial count, then test a real sustained note. Add a second source only once one note survives resynthesis.

Measure CPU synthesis, GPU compute, submission-to-readback latency and missed playback deadlines separately. Log the device, block size, queue depth, warmup and p50/p99 times. Compare equivalent quality and include an optimized CPU baseline before claiming a speedup. SIMD lets a CPU instruction apply the same arithmetic to several values at once, useful when updating adjacent oscillators.

Extract transport, event timing and reduction helpers into a toolkit once a second experiment needs them.
