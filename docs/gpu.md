# Who is my neighbor?

Each invocation gets an index i. The index addresses memory. Physical placement on the GPU is irrelevant. In a ring, compute the left and right indices. In a graph with four edges per node, read four u32 IDs starting at neighbors[4*i]. Then gather their phases from a separate array. This resembles graph message passing with a hand-written update rule.

The interactive example smooths small phase offsets about a shared rotating reference. It assumes no angle wrapping. Here is the corresponding WGSL sketch for two distinct storage buffers of six floats.

```wgsl
@group(0) @binding(0) var<storage, read> a: array<f32>;
@group(0) @binding(1) var<storage, read_write> b: array<f32>;

@compute @workgroup_size(64)
fn step(@builtin(global_invocation_id) id: vec3u) {
  let i = id.x;
  if (i >= 6u) { return; }
  b[i] = 0.5 * a[i] + 0.25 * (a[(i+5u)%6u] + a[(i+1u)%6u]);
}
```

Dispatch once, then reverse bindings for the next dispatch. No CPU readback is needed between steps. In-place writes would race with neighboring reads. A workgroup barrier cannot synchronize separate workgroups. See [WGSL synchronization](https://www.w3.org/TR/WGSL/#sync-builtin-functions).

For arbitrary phases, 359° and 1° are close. Ordinary averaging gives 180°. Instead, nudge angular speed by the mean sine of neighbor phase differences times a coupling strength. Integrate in radians using elapsed seconds. Couple oscillators near the same pitch first. Pulling every harmonic toward one frequency can destroy the note.

## What to measure

Try flat arrays of phase, frequency and amplitude so adjacent invocations read adjacent floats of the same field. Compare with one packed record per oscillator when each thread needs all fields. Compare ring and shuffled neighbors at equal degree to isolate memory locality.

A fully coupled step per audio sample requires 512 dependent steps per 512-frame block for a graph spanning workgroups. First try updating coupling every 32 samples, holding the speed correction constant between updates. Compare against a per-sample CPU reference for audible stepping and stability. At 48 kHz that is 1,500 graph updates per second. Benchmark before assuming feasibility.

For independent oscillators, render tiles and reduce partial sums on the GPU. Materializing 65,536 × 512 mono floats would cost 128 MiB per block before mixing. Keep a single final PCM readback and test phase continuity across blocks.
