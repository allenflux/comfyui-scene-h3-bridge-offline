# comfyui scene h3 bridge

按场景 JSON 中的镜头编号从整批视频帧中截取片段，并按帧率同步切分可选音轨。输出包含帧数、时长和文件名前缀，便于逐镜头处理。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/086-scene-slice.json)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["输入整段视频帧与音轨"] --> B["接入镜头列表"] --> C["指定镜头编号与帧率"] --> D["取出同步切分的音视频"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.4**　·　**1** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-scene-h3-bridge-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **SceneDetect → 完整镜头裁切（H3）**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SceneDetect → 完整镜头裁切（H3）](#node-1) | `SceneH3Slice` | 4 / 1 | `IMAGE` · `AUDIO` · `INT` … |

<a name="node-1"></a>

### SceneDetect → 完整镜头裁切（H3）

工作流标识 `SceneH3Slice`　·　菜单 `video/SceneDetect H3 Bridge`

```mermaid
flowchart LR
    N["SceneDetect   完整镜头裁切 H3"]
    A["images · IMAGE<br/>scenes_json · STRING<br/>scene_index · INT<br/>fps · FLOAT"] -->|必填| N
    B["audio · AUDIO"] -->|可选| N
    N -->|输出| Z["frames · IMAGE<br/>audio · AUDIO<br/>frame_count · INT<br/>duration · FLOAT<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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
