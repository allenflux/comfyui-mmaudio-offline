# MMAudio · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### MMAudio

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [MMAudio FeatureUtilsLoader](ports-01.md#node-1) | `MMAudioFeatureUtilsLoader` | 3 / 3 | `MMAUDIO_FEATUREUTILS` |
| [MMAudio ModelLoader](ports-01.md#node-2) | `MMAudioModelLoader` | 2 / 0 | `MMAUDIO_MODEL` |
| [MMAudio Sampler](ports-01.md#node-3) | `MMAudioSampler` | 10 / 1 | `AUDIO` |
| [MMAudio VoCoderLoader](ports-01.md#node-4) | `MMAudioVoCoderLoader` | 1 / 0 | `VOCODER_MODEL` |
