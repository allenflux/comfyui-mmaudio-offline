# MMAudio · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [MMAudio FeatureUtilsLoader](#node-1) | `MMAudioFeatureUtilsLoader` | 3 / 3 | `MMAUDIO_FEATUREUTILS` |
| [MMAudio ModelLoader](#node-2) | `MMAudioModelLoader` | 2 / 0 | `MMAUDIO_MODEL` |
| [MMAudio Sampler](#node-3) | `MMAudioSampler` | 10 / 1 | `AUDIO` |
| [MMAudio VoCoderLoader](#node-4) | `MMAudioVoCoderLoader` | 1 / 0 | `VOCODER_MODEL` |

<a name="node-1"></a>

### MMAudio FeatureUtilsLoader

Workflow ID `MMAudioFeatureUtilsLoader` · Menu `MMAudio`

![MMAudio FeatureUtilsLoader · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip_model` | `COMBO` | Dropdown |
| Required | `synchformer_model` | `COMBO` | Dropdown |
| Required | `vae_model` | `COMBO` | Dropdown |
| Optional | `bigvgan_vocoder_model` | `VOCODER_MODEL` | — |
| Optional | `mode` | `COMBO` | `16k` / `44k` |
| Optional | `precision` | `COMBO` | `fp16` / `fp32` / `bf16` |
| Output 1 | `mmaudio_featureutils` | `MMAUDIO_FEATUREUTILS` | — |

<a name="node-2"></a>

### MMAudio ModelLoader

Workflow ID `MMAudioModelLoader` · Menu `MMAudio`

![MMAudio ModelLoader · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `base_precision` | `COMBO` | Dropdown |
| Required | `mmaudio_model` | `COMBO` | Dropdown |
| Output 1 | `mmaudio_model` | `MMAUDIO_MODEL` | — |

<a name="node-3"></a>

### MMAudio Sampler

Workflow ID `MMAudioSampler` · Menu `MMAudio`

![MMAudio Sampler · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `cfg` | `FLOAT` | Float |
| Required | `duration` | `FLOAT` | Float |
| Required | `feature_utils` | `MMAUDIO_FEATUREUTILS` | — |
| Required | `force_offload` | `BOOLEAN` | Boolean |
| Required | `mask_away_clip` | `BOOLEAN` | Boolean |
| Required | `mmaudio_model` | `MMAUDIO_MODEL` | — |
| Required | `negative_prompt` | `STRING` | Text |
| Required | `prompt` | `STRING` | Text |
| Required | `seed` | `INT` | Integer |
| Required | `steps` | `INT` | Integer |
| Optional | `images` | `IMAGE` | Image batch |
| Output 1 | `audio` | `AUDIO` | Audio |

<a name="node-4"></a>

### MMAudio VoCoderLoader

Workflow ID `MMAudioVoCoderLoader` · Menu `MMAudio`

![MMAudio VoCoderLoader · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `vocoder_model` | `COMBO` | Dropdown |
| Output 1 | `mmaudio_vocoder` | `VOCODER_MODEL` | — |

[Node index](nodes.md)
