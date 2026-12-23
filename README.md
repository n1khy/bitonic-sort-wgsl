# bitonic-sort-wgsl

Parallel bitonic sort for `u32` arrays using a WebGPU compute shader (`src/bitonic_sort.wgsl`), with a TypeScript helper class and CPU reference implementation.

## Install

```bash
npm install bitonic-sort-wgsl
```

## API

### `BitonicSorter`

```ts
import { BitonicSorter } from 'bitonic-sort-wgsl';
import shaderCode from './node_modules/bitonic-sort-wgsl/src/bitonic_sort.wgsl?raw';

const sorter = new BitonicSorter(device);
await sorter.init(shaderCode);

// Pad an arbitrary Uint32Array to the next power of two
const { padded, originalLength } = BitonicSorter.padToPowerOfTwo(input);

// Reference CPU bitonic sort (length must be a power of 2)
const sorted = sorter.cpuSort(padded);

// Dispatch WebGPU compute passes (numElements must be a power of 2)
await sorter.sortGPU(gpuBuffer, padded.length);
```

- `new BitonicSorter(device?, options?)` — `options?: SorterOptions` (`{ workgroupSize?: number }`)
- `init(shaderCode: string): Promise<void>` — compiles the WGSL compute pipeline (`main` entry point) and allocates the 16-byte uniform buffer
- `BitonicSorter.padToPowerOfTwo(input: Uint32Array, sentinel?: number)` — returns `{ padded: Uint32Array; originalLength: number }`, defaulting `sentinel` to `0xFFFFFFFF`
- `cpuSort(array: Uint32Array): Uint32Array` — returns a sorted copy of a power-of-two `Uint32Array`
- `sortGPU(buffer: any, numElements: number): Promise<void>` — encodes and submits bitonic merge passes for `numElements` (must be a power of 2)

### Math & Types

- `SortStageParams` — `{ j: number; k: number; numElements: number }`
- `KeyValuePair<K, V>` — `{ key: K; value: V }`
- `nextPowerOfTwo(n: number): number` — rounds `n` up to the next power of 2 (`<= 1` returns `1`)
- `calculateBitonicStepCount(n: number): number` — returns $\log_2(N)(\log_2(N)+1)/2$ (`<= 1` returns `0`)

## Development

```bash
npm ci
npm run build
npm test
```

## Shader

`src/bitonic_sort.wgsl` defines `@compute @workgroup_size(256) fn main` with:

- `@group(0) @binding(0) var<storage, read_write> data: array<u32>`
- `@group(0) @binding(1) var<uniform> uniforms: SortUniforms` (`j`, `k`, `num_elements`, `pad`)

## License

Apache-2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
