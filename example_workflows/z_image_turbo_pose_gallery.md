# Z-Image-Turbo · Pose Gallery Depth Control Test

Adapted from the [original workflow comment](https://github.com/wangweihong/comfyui-pose-gallery/issues/2#issuecomment-6554955537) in [issue #2](https://github.com/wangweihong/comfyui-pose-gallery/issues/2). Four test runs were executed on the local ComfyUI on 2026-11-02.

**The local machine does not have the Union v1 from the original post, so this test uses Union 2.1 2602 8steps. It is therefore a version-adaptation test, not a strict same-weight reproduction.** All models are existing local files. No new models were downloaded, and no same-condition MOSS comparison was made.

## Import and Dependencies

- [01 · Original sampling parameters, control strength 0.8](01_ZImageTurbo_PoseGallery_Union21_原参数8步.json) ([API](01_ZImageTurbo_PoseGallery_Union21_原参数8步.api.json)). The default pose is `full_single_P024_front`. This setup produces blank faces. It is kept for reviewing the result with the original parameters.
- [02 · Control strength 0.65 comparison](02_ZImageTurbo_PoseGallery_Union21_强度065对照8步.json) ([API](02_ZImageTurbo_PoseGallery_Union21_强度065对照8步.api.json)). It improves the person's texture, but leg movement is followed less closely.

Install this gallery and [comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux), and prepare `depth_anything_v2_vitl.pth` for Depth Anything V2 Large. ComfyUI must support the native `ModelPatchLoader`, `ZImageFunControlnet`, `ModelSamplingAuraFlow` and related nodes. Models are not distributed with the repository. After import, reselect the local paths in each loader:

| Model | Loader path used in the local test |
| --- | --- |
| Z-Image-Turbo BF16 (diffusion_models) | `text2image/z_image_turbo/z_image_turbo_bf16.safetensors` |
| Qwen3 4B (text_encoders) | `text2image/qwen_3_4b.safetensors` |
| AE (vae) | `zimage-turbo/split_files/vae/ae.safetensors` |
| Fun ControlNet (model_patches) | `Z-Image-Turbo-Fun-Controlnet-Union-2.1-2602-8steps.safetensors` |

The CLIP type is `lumina2`. For control weight versions, see the [author's model notes](https://huggingface.co/alibaba-pai/Z-Image-Turbo-Fun-Controlnet-Union-2.1). The regular 2.1 release and the 2602 eight-step distilled version should be told apart.

Chain: Pose Gallery → Depth Anything V2 Large (preprocessing resolution 512) → proportional scaling to 1 MP → Fun ControlNet → ZIT. The depth map's width and height are passed to the latent automatically. The measured output is 896×1184.

The original workflow's prompt and sampling are kept: 8 steps, CFG 1, `res_multistep` / `simple`, shift 3, seed 20261102, denoise 1, control range 0–1. The original positive prompt is:

```text
best quality,masterpiece,realistic,absurdres,realistic,Highly detailed,simple background,(Denim_jacket:1.4),(High-waisted_shorts:1.3),(Sneakers:1.2),
```

Choose a pose in the gallery and run manually. The original pose image, the actual depth condition and the results are saved to ComfyUI `output/images/z-image-turbo/pose-gallery-issue2/`. 02 uses a separate strength-comparison subfolder. Both files were checked through actual UI import and `graphToPrompt` serialization, and the execution inputs match the corresponding API files.

## Four Actual Results

| Test | Pose ID / strength | Time | Visual result |
| --- | --- | --- | --- |
| Original standing | `full_single_P024_front` / 0.8 | 87.95 seconds, including first cold load | Raised-hands and single-leg-back outline are followed, but the face is blank and the image looks flat and doll-like. |
| Single-knee kneel | `full_single_P033_front` / 0.8 | 8.18 seconds | The single-knee kneel and front knee raise are generally followed, and the costume could be generated. Both hands were placed behind the body, not on the knees. |
| Control off | `full_single_P024_front` / 0 | 5.82 seconds | The same prompt and seed produced a normal standing pose. It no longer follows the raised hands or raised back leg, and the top of the head is cropped. |
| Lower strength | `full_single_P024_front` / 0.65 | 4.72 seconds | Face and photographic texture recovered. A single hand touching the head is followed. The raised back leg became crossed legs. |

Timing is affected by model loading and depth caching, so it is not suitable for a direct speed comparison. All four backend runs executed successfully. The quality ratings come from manual visual review and do not mean all four are acceptable images. Full parameters, task IDs and conclusions are in the [structured test record](pose_gallery_z_image_turbo_validation.json).

| Reference pose | Actual depth condition | Strength 0.8 result |
| --- | --- | --- |
| ![Standing reference](../library/img/full_single_P024_front.png) | ![Standing depth](../docs/images/z_image_turbo/standing_depth.png) | ![Standing blank-face result](../docs/images/z_image_turbo/standing_result.png) |
| ![Single-knee kneel reference](../library/img/full_single_P033_front.png) | ![Kneeling depth](../docs/images/z_image_turbo/kneeling_depth.png) | ![Kneeling hand deviation](../docs/images/z_image_turbo/kneeling_result.png) |

| Same standing pose, prompt and seed: control off | Same standing pose, prompt and seed: strength 0.65 |
| --- | --- |
| ![Control-off result](../docs/images/z_image_turbo/no_control_result.png) | ![Lower-strength result](../docs/images/z_image_turbo/standing_strength065_result.png) |

The control chain works, but there is a trade-off between pose accuracy and person quality. These results are not enough to judge whether ZIT or MOSS is better. After changing poses, limbs, hands and face still need checking.

## English

Adapted from the workflow in [issue #2](https://github.com/wangweihong/comfyui-pose-gallery/issues/2#issuecomment-6554955537). The original Union v1 weight was unavailable locally; these tests use **Union 2.1 2602 8steps**. This is not a same-weight reproduction. Model weights are not bundled. Re-select local paths in the loaders and install `comfyui_controlnet_aux` with Depth Anything V2 Large.

Import workflow 01 for strength 0.8, or workflow 02 for the 0.65 comparison; matching API files are linked above. Both keep the original prompt and sampling: 8 steps, CFG 1, res_multistep/simple, shift 3, seed 20261102 and control range 0–1. Actual output is 896×1184. UI import and API serialization were checked for both files.

All four runs executed successfully. Visual review found a faceless mannequin-like result for standing at 0.8; the kneeling result followed the legs but placed the hands behind the body. With control disabled, the standing reference was no longer followed. Strength 0.65 restored realistic facial detail but changed the bent-back leg into crossed legs. Images above include these failures. The first run took 87.95 seconds including cold loading; subsequent runs took 4.72–8.18 seconds with differing cache reuse, so these timings are not a controlled speed comparison. No matched MOSS comparison was performed.
