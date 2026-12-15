# Scene H3 Bridge

简体中文 · [English](README.en.md)

## 简介

按场景 JSON 中的镜头编号从整批视频帧中截取片段，并按帧率同步切分可选音轨。

**主要功能**

- 通过 `scene_index` 从镜头列表选择片段
- 可根据视频帧率同步裁剪音轨
- 返回帧数、片段时长、文件名前缀和镜头信息

<a name="catalog"></a>

[查看参数与接线图](#ports)

## 示例

<details>
<summary>按镜头编号同步截取音视频</summary>

把整段视频帧与镜头列表一起接入，按镜头编号取出对应片段。接入音轨时，用视频帧率同步切分音频，并用返回的文件名前缀区分镜头。

相关节点　[SceneDetect → 完整镜头裁切（H3）](#node-1)

![按镜头编号同步截取音视频](docs-cn/art/workflow.svg)

![SceneDetect → 完整镜头裁切（H3） 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>读取第二个镜头的帧数</summary>

把五帧序列在帧索引 `2` 处分段，选择第二个镜头并读取 `frame_count`。

示例节点　[SceneDetect → 完整镜头裁切（H3）](#node-1)

![读取第二个镜头的帧数](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

[读取第二个镜头的帧数 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/086-scene-slice.json)

预览文本应包含 `3`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-scene-h3-bridge-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `SceneDetect → 完整镜头裁切（H3）`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>SceneDetect → 完整镜头裁切（H3）</summary>

工作流标识 `SceneH3Slice`　·　菜单 `video/SceneDetect H3 Bridge`

![SceneDetect → 完整镜头裁切（H3） · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `scenes_json` | `STRING` | 接线输入 |
| 必填 | `scene_index` | `INT` | 整数 |
| 必填 | `fps` | `FLOAT` | 浮点数 |
| 可选 | `audio` | `AUDIO` | 音频 |
| 输出 1 | `frames` | `IMAGE` | 图像批次 |
| 输出 2 | `audio` | `AUDIO` | 音频 |
| 输出 3 | `frame_count` | `INT` | 整数 |
| 输出 4 | `duration` | `FLOAT` | 浮点数 |
| 输出 5 | `filename_prefix` | `STRING` | 文本 |
| 输出 6 | `scene_info` | `STRING` | 文本 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-scene-h3-bridge-offline

Offline-ready, memory-guarded repackaging of [comfyui_scene_h3_bridge](https://github.com/lufei-monkey/comfyui_scene_h3_bridge.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
