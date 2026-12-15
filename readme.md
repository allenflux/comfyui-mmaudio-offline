# MMAudio

简体中文 · [English](README.en.md)

## 简介

用 MMAudio 根据提示词生成音效，也可以输入视频帧，让声音跟随画面事件。

**主要功能**

- 支持纯文本音效生成和视频画面引导
- 可分别设置音效时长、负向提示词和采样步数
- 音频输出可直接接入后续混音节点

<details>
<summary>常用参数的可选值</summary>

- [MMAudio FeatureUtilsLoader](docs-cn/ports-01.md#node-1) · `mode`  
  `16k` · `44k`
- [MMAudio FeatureUtilsLoader](docs-cn/ports-01.md#node-1) · `precision`  
  `fp16` · `fp32` · `bf16`
- [MMAudio ModelLoader](docs-cn/ports-01.md#node-2) · `base_precision`  
  `fp16` · `fp32` · `bf16`

</details>

<a name="catalog"></a>

[查看全部 4 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>按画面节奏生成音效</summary>

相关节点　[MMAudio FeatureUtilsLoader](docs-cn/ports-01.md#node-1) · [MMAudio ModelLoader](docs-cn/ports-01.md#node-2) · [MMAudio Sampler](docs-cn/ports-01.md#node-3)

![按画面节奏生成音效](docs-cn/art/workflow.svg)

![MMAudio FeatureUtilsLoader 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [MMAudio FeatureUtilsLoader](docs-cn/ports-01.md#node-1)。

用提示词描述环境声或动作音效，并接入视频帧作为时间参考。按片段长度设置采样时长，生成的音轨可以送去混音或与视频一起封装。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-mmaudio-offline@1.0.9 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `MMAudio Sampler`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-mmaudio-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-MMAudio](https://github.com/kijai/ComfyUI-MMAudio.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `5` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
