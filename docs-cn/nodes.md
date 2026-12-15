# MMAudio · 节点索引

[返回项目首页](../readme.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### MMAudio

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [MMAudio FeatureUtilsLoader](ports-01.md#node-1) | `MMAudioFeatureUtilsLoader` | 3 / 3 | `MMAUDIO_FEATUREUTILS` |
| [MMAudio ModelLoader](ports-01.md#node-2) | `MMAudioModelLoader` | 2 / 0 | `MMAUDIO_MODEL` |
| [MMAudio Sampler](ports-01.md#node-3) | `MMAudioSampler` | 10 / 1 | `AUDIO` |
| [MMAudio VoCoderLoader](ports-01.md#node-4) | `MMAudioVoCoderLoader` | 1 / 0 | `VOCODER_MODEL` |
