# MMAudio · 接线图册

[返回节点索引](../readme.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [MMAudio FeatureUtilsLoader](#node-1) | `MMAudioFeatureUtilsLoader` | 3 / 3 | `MMAUDIO_FEATUREUTILS` |
| [MMAudio ModelLoader](#node-2) | `MMAudioModelLoader` | 2 / 0 | `MMAUDIO_MODEL` |
| [MMAudio Sampler](#node-3) | `MMAudioSampler` | 10 / 1 | `AUDIO` |
| [MMAudio VoCoderLoader](#node-4) | `MMAudioVoCoderLoader` | 1 / 0 | `VOCODER_MODEL` |

<a name="node-1"></a>

### MMAudio FeatureUtilsLoader

工作流标识 `MMAudioFeatureUtilsLoader`　·　菜单 `MMAudio`

![MMAudio FeatureUtilsLoader · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip_model` | `COMBO` | 下拉选项 |
| 必填 | `synchformer_model` | `COMBO` | 下拉选项 |
| 必填 | `vae_model` | `COMBO` | 下拉选项 |
| 可选 | `bigvgan_vocoder_model` | `VOCODER_MODEL` | — |
| 可选 | `mode` | `COMBO` | `16k` / `44k` |
| 可选 | `precision` | `COMBO` | `fp16` / `fp32` / `bf16` |
| 输出 1 | `mmaudio_featureutils` | `MMAUDIO_FEATUREUTILS` | — |

<a name="node-2"></a>

### MMAudio ModelLoader

工作流标识 `MMAudioModelLoader`　·　菜单 `MMAudio`

![MMAudio ModelLoader · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base_precision` | `COMBO` | 下拉选项 |
| 必填 | `mmaudio_model` | `COMBO` | 下拉选项 |
| 输出 1 | `mmaudio_model` | `MMAUDIO_MODEL` | — |

<a name="node-3"></a>

### MMAudio Sampler

工作流标识 `MMAudioSampler`　·　菜单 `MMAudio`

![MMAudio Sampler · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `cfg` | `FLOAT` | 浮点数 |
| 必填 | `duration` | `FLOAT` | 浮点数 |
| 必填 | `feature_utils` | `MMAUDIO_FEATUREUTILS` | — |
| 必填 | `force_offload` | `BOOLEAN` | 布尔值 |
| 必填 | `mask_away_clip` | `BOOLEAN` | 布尔值 |
| 必填 | `mmaudio_model` | `MMAUDIO_MODEL` | — |
| 必填 | `negative_prompt` | `STRING` | 文本 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 整数 |
| 可选 | `images` | `IMAGE` | 图像批次 |
| 输出 1 | `audio` | `AUDIO` | 音频 |

<a name="node-4"></a>

### MMAudio VoCoderLoader

工作流标识 `MMAudioVoCoderLoader`　·　菜单 `MMAudio`

![MMAudio VoCoderLoader · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vocoder_model` | `COMBO` | 下拉选项 |
| 输出 1 | `mmaudio_vocoder` | `VOCODER_MODEL` | — |

[返回节点索引](../readme.md#catalog)
