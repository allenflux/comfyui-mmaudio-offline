# MMAudio

[简体中文](readme.md) · English

## About

Generate sound effects from text with MMAudio. Add video frames to synchronize effects with events on screen.

**Features**

- Generate effects from text alone or with video guidance
- Control sound duration, negative prompts, and sampling steps
- Route generated audio directly to a mixer

<details>
<summary>Supported options for common parameters</summary>

- [MMAudio FeatureUtilsLoader](docs-en/ports-01.md#node-1) · `mode`  
  `16k` · `44k`
- [MMAudio FeatureUtilsLoader](docs-en/ports-01.md#node-1) · `precision`  
  `fp16` · `fp32` · `bf16`
- [MMAudio ModelLoader](docs-en/ports-01.md#node-2) · `base_precision`  
  `fp16` · `fp32` · `bf16`

</details>

<a name="catalog"></a>

[Browse all 4 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Generate sound effects in sync with video</summary>

Nodes · [MMAudio FeatureUtilsLoader](docs-en/ports-01.md#node-1) · [MMAudio ModelLoader](docs-en/ports-01.md#node-2) · [MMAudio Sampler](docs-en/ports-01.md#node-3)

![Generate sound effects in sync with video (Chinese diagram)](docs-cn/art/workflow.svg)

![MMAudio FeatureUtilsLoader wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [MMAudio FeatureUtilsLoader](docs-en/ports-01.md#node-1).

1. Connect the video frames.
2. Describe the sounds in the scene.
3. Set duration and sample audio.
4. Send the track to the mixer.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-mmaudio-offline@1.0.9 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `MMAudio Sampler`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](readme.md#original)
