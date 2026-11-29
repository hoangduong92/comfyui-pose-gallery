# Anima + Pose Gallery · Action Keyword Linking

Import [`pose_gallery_anima_lllite_v2.json`](pose_gallery_anima_lllite_v2.json). For the server, use the matching [`.api.json`](pose_gallery_anima_lllite_v2.api.json).

On 2026-11-02 this was replaced with the saved version of local workflow `7e7b00cd-133b-4b2f-8212-1ee3d87338ea`. The original model, prompts, wiring, layout, sampling parameters and bypass states are kept. The workflow contains 19 visual nodes. The API version contains the 16 nodes that take part in execution.

## Operation and Models

1. Prepare the weights in the table below, and update to a ComfyUI version that includes the native `ModelPatchLoader` and `AnimaLLLiteApply`.
2. Browse and filter poses in Pose Gallery. Select an angle, then click "Use This Pose → ComfyUI". Check that the node shows the original image.
3. Keep `language=en` in Pose Gallery. The sixth output, `action`, is previewed through `Show Text`, then appended to the positive prompt by `Concatenate Text`.
4. Edit the person, costume, scene and art style in `string_a` of `Concatenate Text`. The saved version keeps the fixed action fragment `Deep kneeling backbend,Holding both heels` from the user's original prompt. When switching poses, you can delete this fragment to avoid conflicting with the automatically appended action.
5. Click Run. The gallery line art is used directly as the LLLite condition. After scaling, the size is passed automatically to the 16-channel latent. This test used 896×1184, and Depth Anything is not needed.

| Weight | Example path relative to ComfyUI/models |
| --- | --- |
| Miaomiao Harem Anima 1.1 | `diffusion_models/anima/miaomiaoHarem_anima11.safetensors` |
| Qwen3 0.6B base | `text_encoders/qwen_3_06b_base.safetensors` |
| Qwen Image VAE | `vae/qwen_image_vae.safetensors` |
| Anima LLLite any-test-like v2 | `model_patches/anima-lllite-any-test-like-v2.safetensors` |

You need the `show_text_party` (Show Text) node provided by `comfyui_LLM_party`. `StringConcatenate` (Concatenate Text) is a native ComfyUI node. Use a version of this plugin that includes the `action` output.

[Anima base model information](https://huggingface.co/circlestone-labs/Anima) · [LLLite author and license](https://huggingface.co/kohya-ss/Anima-LLLite) · [Comfy-Org weights](https://huggingface.co/Comfy-Org/Anima-LLLite/blob/main/model_patches/anima-lllite-any-test-like-v2.safetensors). The weights are not distributed with this repository. Reselect the models using your local folders.

30 steps, CFG 4, ER-SDE/simple, seed 20261030. Control strength 1, range 0–0.9, with proportional scaling to about 1 MP. This is text plus line-art image generation. No reference image chain is included to keep the same character identity.

Default output: `output/images/anima/pose_gallery/results/` (the person). The `Random Pose Gallery` and control-image `Save Image` nodes keep the bypass state of the source workflow. The random node is only an alternative and is not connected to the current generation chain. To save the actual control image, enable the corresponding `Save Image`. Its save directory is `output/images/anima/pose_gallery/poses/`.

## Historical Test and Limits (old Anima Base v1 balanced workflow)

The screenshots, 8 sets of results and validation JSON below come from the Anima Base v1 workflow used before the replacement (control strength 0.75, range 0–0.85). They do not represent batch test results for the new Miaomiao Harem parameters. The valid inputs and wiring of the new API were checked item by item against the most recent successful execution record of the source workflow, and they match.

On 2026-10-30, 8 sets were added to the earlier standing and kneeling tests. The prompt, seed, sampling parameters and control strength were the same; only the pose ID was switched. All 8 tasks completed, averaging 9.4 seconds per image with the model loaded. The main body outlines were followed, but successful execution does not mean the images are flawless:

- Single-knee kneeling and prone: the shoulder joint circles were turned into costume openings or round decorations.
- Crouching: the head tilts up and deviates from the reference head angle.
- Costume style, accessories and face can change with the pose. Fingers need manual checking.
- Each set tested only one fixed seed. Success rates for multiple people, all angles and the full gallery were not verified.

![Anima workflow](../docs/images/anima/workflow.png)

![Eight-pose comparison](../docs/images/anima/comparison.png)

| Pose original | Generated result | Visual assessment |
| --- | --- | --- |
| ![Standing, both arms raised and stretched](../library/img/full_single_P019_side.png) | ![Anima result](../docs/images/anima/full_single_P019_side_result.png) | `full_single_P019_side` · 9.333 seconds. Side-facing direction, torso curve and raised-arm outline are followed. Overlapping arms and finger details still need manual checking. |
| ![Standing, single leg raised back](../library/img/full_single_P024_front.png) | ![Anima result](../docs/images/anima/full_single_P024_front_result.png) | `full_single_P024_front` · 9.334 seconds. The single raised leg, supporting leg and hand-to-head action are followed. This workflow does not guarantee a fixed character identity or costume style. |
| ![Reclined sit, one knee raised](../library/img/full_single_P001_front.png) | ![Anima result](../docs/images/anima/full_single_P001_front_result.png) | `full_single_P001_front` · 9.369 seconds. The reclined sit, raised knee and supporting hand position are followed. The trouser legs were generated as shorter or rolled-up styles. |
| ![Side sit, legs angled to the right](../library/img/full_single_P045_diag.png) | ![Anima result](../docs/images/anima/full_single_P045_diag_result.png) | `full_single_P045_diag` · 9.302 seconds. The diagonal side sit, leg-folding direction and supporting hand are followed. Shoulder straps and a necklace were added that the reference prompt did not ask for. |
| ![Single-knee kneel, hand on knee](../library/img/full_single_P033_front.png) | ![Anima result](../docs/images/anima/full_single_P033_front_result.png) | `full_single_P033_front` · 9.365 seconds. The single-knee kneel and two hands on the knee outline are followed. The shoulder joint circle was rendered as an off-shoulder opening, a costume deviation caused by leftover control lines. |
| ![Prone, legs raised](../library/img/full_single_P051_front.png) | ![Anima result](../docs/images/anima/full_single_P051_front_result.png) | `full_single_P051_front` · 9.546 seconds. The prone pose, elbow support and raised-legs outline are followed. The shoulder joint circle was rendered as a round decoration, so this should not be used directly as a flawless image. |
| ![Squat, hand on knee](../library/img/full_single_P061_side.png) | ![Anima result](../docs/images/anima/full_single_P061_side_result.png) | `full_single_P061_side` · 9.397 seconds. The side squat and hand on knee are followed. The head tilts clearly upward and deviates from the reference head angle. |
| ![Twist, standing with arms spread](../library/img/full_single_P077_front.png) | ![Anima result](../docs/images/anima/full_single_P077_front_result.png) | `full_single_P077_front` · 9.521 seconds. The torso twist, spread arms and overall leg positions are followed. The extent of the finger and torso rotation still needs manual checking. |

[Test parameters and task IDs](pose_gallery_anima_validation.json). The comparison images use real local generation results. For image rights notes, see the repository NOTICE.md.
