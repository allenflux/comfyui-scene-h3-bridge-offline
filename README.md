<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Scene H3 Bridge · 按镜头编号同步截取视频帧和音轨"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/086-scene-slice.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

按场景 JSON 中的镜头编号从整批视频帧中截取片段，并按帧率同步切分可选音轨。输出包含帧数、时长和文件名前缀，便于逐镜头处理。

## 使用示例

![输入整段视频帧与音轨 → 接入镜头列表 → 指定镜头编号与帧率 → 取出同步切分的音视频](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.4**　·　**1** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-scene-h3-bridge-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **SceneDetect → 完整镜头裁切（H3）**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SceneDetect → 完整镜头裁切（H3）](#node-1) | `SceneH3Slice` | 4 / 1 | `IMAGE` · `AUDIO` · `INT` … |

<a name="node-1"></a>

### SceneDetect → 完整镜头裁切（H3）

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

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
