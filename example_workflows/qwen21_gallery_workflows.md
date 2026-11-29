# Qwen Image 2.1 Gallery Examples

## Workflows and Repository Scope

| Example | Visual JSON | API JSON | Content |
| --- | --- | --- | --- |
| 01 two-stage face and outfit swap with pose edit | [Import workflow](01_QwenImage2.1_换脸换装与姿态编辑_两阶段.json) | [API](01_QwenImage2.1_换脸换装与姿态编辑_两阶段.api.json) | Replace the person and costume first, then edit the pose with PoseStudio |

01 replaces the old pre-fix example. Source workflow ID: `d4063c2c-fcb7-4a51-acbe-13ca5a7d9a10`. The 02 three-image face and outfit swap workflow is published only in the portrait and costume repositories.

## Installation and Use

1. Install [comfyui-pose-gallery](https://github.com/wangweihong/comfyui-pose-gallery), [comfyui-portrait-gallery](https://github.com/wangweihong/comfyui-portrait-gallery) and [comfyui-costume-gallery](https://github.com/wangweihong/comfyui-costume-gallery). 01 needs all three galleries. 02 only needs portrait and costume.
2. Copy [`assets/h3_bfs_original_teal_character_20261014.png`](assets/h3_bfs_original_teal_character_20261014.png) to `ComfyUI/input/`, or choose your own original person image in Load Image. This PNG is included with this repository.
3. Import the JSON, and reselect the weights in the loaders using your local paths. Switch the target face in Portrait Gallery and the target costume in Costume Gallery.
4. When using 01, select the target pose in Pose Gallery and then run. Stage 2 is fixed to image 1 = pose reference and image 2 = stage 1 result. Keep the separate LoRA model branch for stage 2.
5. Both workflows keep the tested sampling settings: 25 steps, CFG 1, Euler/simple, denoise 1, fixed seed 2026103002, encoder resolution 1024. 01 samples twice; 02 samples once.

## Reference Image Roles

- 01 stage 1: image 1 is the original person, image 2 is the costume, image 3 is the target portrait. Stage 2: image 1 is the pose gallery line art, image 2 is the stage 1 VAE-decoded image.
- 02: image 1 is the original person, image 2 is the costume, image 3 is the target portrait. It does not include the MOSS, depth estimation or pose editing stages.
- The image numbers are determined by the wiring. Do not connect the pose line art and the person photo the wrong way round.

## Models

All paths are relative to `ComfyUI/models/`. Weights are not distributed with this repository.

| Type | Local path |
| --- | --- |
| Qwen Image 2.1 BF16 | `diffusion_models/image2image/qwen_image_2.1_bf16.safetensors` |
| Qwen3-VL 8B | `text_encoders/text_encoders/qwen3vl_8b_bf16.safetensors` |
| Qwen Image 2.1 VAE | `vae/vae/qwen_image_2.1_vae_bf16.safetensors` |
| Only 01 stage 2: PoseStudio QI2.1 v2 | `loras/qwen2.1/动作编辑VNCCS_QI2_PoseStudioV2_3294845.safetensors` |

The PoseStudio LoRA in 01 has strength 1 and is attached only to stage 2. Stage 1 continues to use the base model. Do not use the QIE2511 pose LoRA in place of the QI2.1 version.

## Tests

01 ran to completion. The back-facing turn, looking back and hand on the waist for pose `full_sexy_P003_front` took effect. The stage 1 result has RGB pixels exactly identical to the earlier successful image from before the fix. In a base-model control where only the prompt was strengthened, the front-facing standing pose was still kept. That is why the pose adapter was added in stage 2. The output sizes are 832×1248 (stage 1) and 896×1184 (stage 2). 02 keeps the three-image inputs and prompt from the most recent successful run of its source workflow.

![Stage 1 face and outfit swap](../docs/images/qwen21_gallery/stage1.png)

![Stage 2 pose edit](../docs/images/qwen21_gallery/stage2.png)

After the UI was reloaded, the exported API inputs were checked item by item against the version that was executed. So far only the specified reference images, pose and fixed seed have been verified. Complex occlusion, fingers, back clothing and other poses still need visual inspection.

The outputs keep their original directories. Stage 1 and 02 write to `output/images/qwen/gallery/results/face_swap_*.png`. 01 stage 2 writes to `output/images/qwen/gallery/results/pose_swap_*.png`. The original workflow backups and historical examples can be recovered from Git history.
