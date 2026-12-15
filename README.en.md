# Scene H3 Bridge

[简体中文](README.md) · English

## About

Extract a shot by its scene index and trim the optional audio to match. Get the frame count, duration, and filename prefix alongside the clip.

**Features**

- Select a shot from the scene list with `scene_index`
- Trim optional audio using the video frame rate
- Read frame count, duration, filename prefix, and shot details

<a name="catalog"></a>

[View parameters and wiring diagram](#ports)

## Examples

<details>
<summary>Extract a shot with synchronized audio</summary>

1. Connect video frames and audio.
2. Supply the shot list.
3. Select shot index and frame rate.
4. Retrieve synchronized video and audio.

Nodes · [SceneDetect → 完整镜头裁切（H3）](#node-1)

![Extract a shot with synchronized audio (Chinese diagram)](docs-cn/art/workflow.svg)

![SceneDetect → 完整镜头裁切（H3） wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Count frames in the second shot</summary>

Split five frames at index `2` and read `frame_count` for the second shot.

Example node · [SceneDetect → 完整镜头裁切（H3）](#node-1)

![Count frames in the second shot](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

[Count frames in the second shot · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/086-scene-slice.json)

The preview should contain `3`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-scene-h3-bridge-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `SceneDetect → 完整镜头裁切（H3）`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>SceneDetect → 完整镜头裁切（H3）</summary>

Workflow ID `SceneH3Slice` · Menu `video/SceneDetect H3 Bridge`

![SceneDetect → 完整镜头裁切（H3） · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `scenes_json` | `STRING` | Connected input |
| Required | `scene_index` | `INT` | Integer |
| Required | `fps` | `FLOAT` | Float |
| Optional | `audio` | `AUDIO` | Audio |
| Output 1 | `frames` | `IMAGE` | Image batch |
| Output 2 | `audio` | `AUDIO` | Audio |
| Output 3 | `frame_count` | `INT` | Integer |
| Output 4 | `duration` | `FLOAT` | Float |
| Output 5 | `filename_prefix` | `STRING` | Text |
| Output 6 | `scene_info` | `STRING` | Text |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
