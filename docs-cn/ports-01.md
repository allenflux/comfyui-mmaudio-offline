# ComfyUI-MMAudio · 接线图册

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

```mermaid
flowchart LR
    N["MMAudio FeatureUtilsLoader"]
    A["clip_model · COMBO<br/>synchformer_model · COMBO<br/>vae_model · COMBO"] -->|必填| N
    B["bigvgan_vocoder_model · VOCODER_MODEL<br/>mode · COMBO<br/>precision · COMBO"] -->|可选| N
    N -->|输出| Z["mmaudio_featureutils · MMAUDIO_FEATUREUTILS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["MMAudio ModelLoader"]
    A["base_precision · COMBO<br/>mmaudio_model · COMBO"] -->|必填| N
    N -->|输出| Z["mmaudio_model · MMAUDIO_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base_precision` | `COMBO` | 下拉选项 |
| 必填 | `mmaudio_model` | `COMBO` | 下拉选项 |
| 输出 1 | `mmaudio_model` | `MMAUDIO_MODEL` | — |

<a name="node-3"></a>

### MMAudio Sampler

工作流标识 `MMAudioSampler`　·　菜单 `MMAudio`

```mermaid
flowchart LR
    N["MMAudio Sampler"]
    A["cfg · FLOAT<br/>duration · FLOAT<br/>feature_utils · MMAUDIO_FEATUREUTILS<br/>force_offload · BOOLEAN<br/>另有 6 项"] -->|必填| N
    B["images · IMAGE"] -->|可选| N
    N -->|输出| Z["audio · AUDIO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["MMAudio VoCoderLoader"]
    A["vocoder_model · COMBO"] -->|必填| N
    N -->|输出| Z["mmaudio_vocoder · VOCODER_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vocoder_model` | `COMBO` | 下拉选项 |
| 输出 1 | `mmaudio_vocoder` | `VOCODER_MODEL` | — |

[返回节点索引](../readme.md#catalog)
