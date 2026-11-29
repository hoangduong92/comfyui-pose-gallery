# Qwen Image 2.1 · Two-Person Pose Edit

Import [`02_QwenImage2.1_PoseGallery_双人姿态编辑实测.json`](02_QwenImage2.1_PoseGallery_双人姿态编辑实测.json). The API format is the same-named `.api.json`. The canvas JSON is included exactly as saved locally. Prompts, parameters, nodes and wiring are unchanged.

## Usage

1. Copy [`qwen21_clay_adult_full_body_clothed.png`](assets/qwen21_clay_adult_full_body_clothed.png) and [`pose_gallery_person_reference.png`](assets/pose_gallery_person_reference.png) from `assets/` to `ComfyUI/input/`, or choose your own reference images in the two Load Image nodes.
2. In the model nodes, reselect Qwen Image 2.1, Qwen3-VL 8B, the Qwen Image 2.1 VAE and the **QI2.1 dedicated Pose Studio v2 LoRA** using your local paths. For paths and dependencies, see the [existing Qwen usage notes](qwen21_pose_gallery.md).
3. Pose Gallery selects `pair60_P050_front` by default. You can browse two-person poses and change the selection. This uses this repository's Pose Gallery and the native ComfyUI Qwen Image 2.1 nodes. The VNCCS 3D editing node is not required.
4. Check the image numbers in the prompt, then run manually. Results are saved to `ComfyUI/output/images/qwen2.1/pose_gallery/results/pose_edit_*.png`.

Actual image connection order:

| Encoder input | Source |
| --- | --- |
| `images.image_1` (image 1) | Pose Gallery two-person pose line art |
| `images.image_2` (image 2) | Load Image node 101: `qwen21_clay_adult_full_body_clothed.png` |
| `images.image_3` (image 3) | Load Image node 1: `pose_gallery_person_reference.png` |

The preserved prompt. It is kept in its saved Chinese form because it is the exact workflow input:

```text
用图2人物替换图1左边的模型，用图2的人物替换图1右边的模型
```

Both the left and right people in this prompt refer to image 2. Image 3 is connected, but the text does not assign it to anyone. To use two different reference people, change the right-hand instruction to refer to image 3 yourself. This repository keeps the configuration as you saved it.

25 steps, CFG 1, Euler/simple, denoise 1, seed 20261029. Pose Studio LoRA strength 1, encoder resolution 1024, empty negative prompt.

The MarkdownNote on the canvas was copied from the older single-person workflow notes. Its "two-image inputs", "two-person not covered" and the original single-person test records do not describe the validation of this two-person configuration. This inclusion only checked the JSON, the 14 links, the model nodes, the image order and the asset dependencies. It did not re-run generation. Two-person identity assignment, occlusion and contact-area results need to be checked in the actual output.

## English

Import the [saved UI workflow](02_QwenImage2.1_PoseGallery_双人姿态编辑实测.json), or use its matching `.api.json` with the ComfyUI API. The UI file is an unchanged copy of the locally saved workflow.

Copy both linked reference images from `assets/` into `ComfyUI/input/`, or select your own images in the two Load Image nodes. Reselect local model paths using the [existing model guide](qwen21_pose_gallery.md). This uses the gallery and native Qwen Image 2.1 nodes; VNCCS 3D editor nodes are not required.

Image 1 is the two-person pose (`pair60_P050_front`); image 2 comes from node 101; image 3 comes from node 1. The saved Chinese prompt explicitly assigns **image 2 to both people**. To assign separate references, edit the right-person instruction to refer to image 3 yourself. This repository preserves the original prompt and connections.

Settings: 25 steps, CFG 1, Euler/simple, denoise 1, seed 20261029, QI2.1 Pose Studio v2 LoRA strength 1, encoder resolution 1024. Output prefix: `images/qwen2.1/pose_gallery/results/pose_edit` under ComfyUI output.

The embedded note comes from an older single-person example. This addition validates file structure, all 14 links and input assets; it does not include a new generation test or establish two-person editing accuracy.
