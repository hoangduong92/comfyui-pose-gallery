# Pose Gallery + Krea2 Depth Control

Import [`pose_gallery_krea2_depth.json`](pose_gallery_krea2_depth.json) (default P031 kneeling pose). The standing comparison is [`pose_gallery_krea2_depth_standing.json`](pose_gallery_krea2_depth_standing.json). Both workflows include a same-named `.api.json`.

## Steps

1. Install the custom nodes and models listed below. Import the workflow, then reselect the weights in the model nodes using your local folders. The weights are not included in this repository.
2. Browse, search or filter poses in Pose Gallery, choose an angle, click "Use This Pose → ComfyUI", and check that the node shows the original image.
3. In CLIP Text Encode, describe the person, costume, background and art style. You do not need to write the specific action of the selected pose. The example prompt does not contain actions such as "standing", "kneeling" or "hands behind head".
4. Click Run. Depth Anything V2 converts the gallery line art into a depth map, with near areas white and far areas black. The Krea2-specific depth Control LoRA generates the image from the depth condition.
5. After switching poses, you can change the prefixes of the three Save Image nodes to tell the files apart. Resolution is controlled by Empty Latent Image, and the depth map automatically matches the latent size.

This is text-to-image with a depth condition, so the person's appearance is generated from text. No person identity reference image is connected. To keep an existing character identity, use the [Qwen two-image pose edit workflow](qwen21_pose_gallery.md) in this repository.

## Dependencies and Models

- ComfyUI that supports native Krea2 and the `krea2` encoder type (local version 0.43.0).
- This plugin, `comfyui-pose-gallery`.
- [comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux), which provides the Depth Anything V2 preprocessor.
- [comfyui-krea2-controlnet](https://github.com/facok/comfyui-krea2-controlnet), which provides Krea2 Control LoRA Loader, Krea2 Control Image Encode and Krea2 Control Apply.

The table below lists the values the workflow shows in the model dropdowns. Install locations on other machines can differ from the folders shown relative to each model-type folder.

| Model node | Value selected in workflow | Folder (relative to ComfyUI) |
| --- | --- | --- |
| Load Diffusion Model | `diffusion_models/krea2_turbo_bf16.safetensors` | `models/diffusion_models/` |
| Load CLIP | `qwen3vl_4b_fp8_scaled.safetensors`, type `krea2` | `models/text_encoders/` |
| Load VAE | `qwen_image_vae.safetensors` | `models/vae/` |
| Krea2 Control LoRA Loader | `text2image/krea2/depth-control-lora.safetensors` | `models/loras/` |
| Depth Anything V2 | `depth_anything_v2_vitl.pth` | `custom_nodes/comfyui_controlnet_aux/ckpts/depth-anything/Depth-Anything-V2-Large/` |

On the local machine the main model is under `models/diffusion_models/diffusion_models/`, and the LoRA is under `models/loras/text2image/krea2/`, so the selected values include these subfolders. For a standard install, use your own paths and reselect them after import.

Weight sources: [Krea2 model](https://huggingface.co/Comfy-Org/Krea-2), [Qwen3-VL encoder](https://huggingface.co/Comfy-Org/Qwen3-VL), [Qwen VAE](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI), [Krea2 depth control LoRA](https://huggingface.co/Patil/Krea-2-depth-controlnet).

Do not replace the control image that the depth LoRA receives with the raw line art. The current workflow converts it to a depth map first. Krea2 Control Apply must be connected after the control LoRA.

## Parameters and Save Locations

- Krea2 Turbo BF16, 896×1184, 8 steps, CFG 1, ER-SDE / simple, denoise 1, seed 20261029.
- Depth LoRA strength 1. Depth Anything V2 Large preprocessing resolution 768.
- Control encoding: match_latent_size, bicubic, center, rgb, per_image_minmax, invert=false, independent_images.
- Original image: `output/images/krea2/pose_gallery/poses/`.
- Actual encoded depth map: `output/images/krea2/pose_gallery/depth/`.
- Generated image: `output/images/krea2/pose_gallery/results/`.

## Local Tests

On 2026-10-29, two tests were run with the same person prompt and seed, changing only the gallery pose.

| Pose | Execution time (excluding queue wait) | Visual result |
| --- | ---: | --- |
| `full_sexy_P031_front` | 67.765 seconds (including model cold load) | The overall motion of kneeling on both knees with hands behind the head is followed. Foot positions differ |
| `full_sexy_P002_front` | 9.416 seconds (model already loaded) | The overall motion of standing with hands behind the head is followed. Slight differences in body angle |

| Gallery pose | Depth Anything depth map | Krea2 result |
| --- | --- | --- |
| ![P031 kneeling](../library/img/full_sexy_P031_front.png) | ![P031 depth map](assets/krea2_p031_depth.png) | ![Krea2 kneeling](assets/krea2_p031_result.png) |
| ![P002 standing](../library/img/full_sexy_P002_front.png) | ![P002 depth map](assets/krea2_p002_depth.png) | ![Krea2 standing](assets/krea2_p002_result.png) |

Execution summary: [`pose_gallery_krea2_validation.json`](pose_gallery_krea2_validation.json). These two sets verify that gallery poses can be used with Krea2 through depth control. The full gallery was not tested. Hand and foot details, occlusion and exact joint angles may still deviate. The sample images are generated locally by AI. For gallery image licenses, see the repository NOTICE.md.
