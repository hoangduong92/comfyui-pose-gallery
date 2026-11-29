# comfyui-pose-gallery

[English](README.en.md)

Supports both the classic canvas and **Nodes 2.0** (tested on ComfyUI frontend 1.57.4), including browsing and picking images, preview, the dice and lock. After updating, force-refresh the page to load the new frontend scripts.

A local Chinese pose gallery node for ComfyUI. Based on and adapted from the gallery interface of [ai-pose-gallery-zh](https://github.com/wangweihong/ai-pose-gallery-zh): 1,439 original images, 288 pose groups, up to 5 angles per pose.



## Random on Every Run: Standalone Node

Add **image → Pose Gallery → Random Pose Gallery**, and connect `image` to later workflow steps or to Preview Image. Each run draws a new original image at random, with no need to click the dice button. `origin` can be `all`, `builtin`, or `user` (custom). Poses are sampled as individual angle records; other angles are not generated or fabricated automatically.

The original **PoseGallery** keeps its existing required inputs, fixed image selection, 5 outputs and wiring, and adds an optional `language` input (old workflows default to `zh`). Both nodes append a sixth output, `action`, after the original five. It contains only the action names, separated by English commas, for example `Deep kneeling backbend,Holding both heels`. All data corresponds to the same asset that was actually drawn. After execution, the ID and preview are shown. The `language` setting of both nodes controls the interface, the `description` and the `action` output together: `en` outputs the English system, categories, pose names and angles, while `zh` keeps the Chinese descriptions. The other outputs are unchanged.

Click **🎲 Random** on the node to draw and preview a pose using the node's source, system and angle filters, without running the workflow. When there are several candidates, clicking the dice avoids the current pose. With **🔒 Lock Random** turned on, the dice is disabled and later runs always output the image, description and actions for the current `pose_id`. The lock state and pose ID are saved with the workflow. Click the dice or run once to get a pose first, then lock. After locking, changing filters does not change the current pose. If the original image has been deleted or cleaned up, an explicit error is raised. The node never quietly draws a different image instead.

After unlocking, each run goes back to automatic random drawing. A run can still repeat by chance. Random drawing is not affected by the filters on the browse page. Missing originals are skipped, and if no image is available, an explicit error is raised. When not locked, the preview ID does not fix the next run's draw. The node itself does not start or queue any tasks.

Import the [random pose preview example](example_workflows/random_pose_preview.json). A same-named API workflow is included.

Random pose adds optional `pose_system` (system) and `angle` inputs. Random portrait adds `section` (`face` / `styling` / `custom`). These filters default to `all`, so the behavior of old random workflows is unchanged.

![Standalone random pose node test](docs/random-node.png)


## Upload a Single Custom Pose

1. Click **Upload Pose** at the top of the standalone gallery or the gallery embedded in the node.
2. Select one ready reference image, check the preview, and fill in the name. The name in the other language is optional. If it is left blank, the existing name is used and nothing is translated automatically. The **中文 / English** toggle at the top switches the whole gallery: systems, action categories, angles, the names of the 288 pose groups, details, help text and upload controls. Switching keeps the filters, the current pose and the angle. The language choice is restored the next time the gallery opens.
3. Click **Save to Gallery**. After success, the view switches to the "Custom" source, clears the category and search filters, and opens the full-size view of the new asset.
4. In the full-size view, click **Use This Pose → ComfyUI** to write the pose back to the current node. Uploading and selecting never run or queue anything automatically.

Built-in multi-angle groups stay unchanged. An uploaded single image forms its own group, and no other angles are fabricated. Categories and angles are optional and default to uncategorized.

Supports static PNG, JPEG and WebP, one file at a time, with a limit of **20 MiB and 32 million pixels**. The server checks the actual content and rejects animations, corrupted images and out-of-bounds paths. The full image is converted to PNG and keeps its size and transparency. A WebP preview within 800×1000 and a WebP thumbnail within 400×500 are generated. Transparent areas in the node's IMAGE output are composited onto white. Upload only imports the image. It does **not automatically extract, cut out, remove the background, or modify the person**. Custom upload currently has no batch import, editing or deletion. Built-in assets can be cleaned up or replaced in the asset management section below.

Custom data is stored in **`ComfyUI/user/pose_gallery/`**, separate from the node code and built-in assets. Upgrading the code does not overwrite it:

- `data/custom.json`: stable `u-` + UUID IDs, Chinese and English names, categories, original file name, dimensions, upload time and checksums.
- img/ (PNG), preview/ (WebP), thumbs/ (WebP): the full image, preview and thumbnail, matched by the same ID.
- When backing up, back up this user directory separately. Clients of the local ComfyUI service share this library. There are no accounts and no multi-user permission isolation.
- `COMFYUI_POSE_GALLERY_USER_LIBRARY` can point to another persistent, writable directory that is visible inside the container.

Adds the **All sources / Built-in / Custom** filter with separate counts. Uploading and using custom assets still works when the built-in index is missing. The existing **5 outputs**, old IDs and wiring stay compatible. Custom IDs are used for `pose_id`, the `source_id` metadata is empty, and no original-site ID is borrowed.

API: `POST /pose_gallery/upload`, with multipart fields `image` and `name`, and optional `other_name`, `language` (zh/en), `category`, and `angle` (unknown/front/top/bottom/side/diagonal). On success it returns 201 with `record`, and `catalog` containing `records` and `meta`. On failure it returns an error code. The index is locked and replaced atomically, and a failed upload rolls back its new files. `GET /pose_gallery/catalog` keeps the array format and adds `origin=builtin/user`. `GET /pose_gallery/meta` provides counts and missing status. Image endpoints only read files registered in the index.

![Custom upload preview and name form](docs/custom-upload-form.png)

![Custom asset full-size view](docs/custom-upload-selected.png)

## Edit, Delete and Replace Built-in Poses

- **Delete a whole group**: click **Edit** at the top of the gallery, tick the pose cards directly, then click **Delete Selected Poses**. This deletes the whole group and all of its angles. You can narrow the scope first with the gallery's search, system and category filters, or select all current results. Click **Done** to exit editing.
- **A single angle**: open the pose full-size view and select an angle, then click **Delete** or **Replace** below **Open in New Window**. Delete only affects the current angle. For a replacement, choose one valid PNG/JPEG/WebP (up to 20 MiB and 32 million pixels) and confirm. The original ID and the other angles stay unchanged.
- Deletion removes all image files of that asset and frees the space. Deleted assets no longer appear in the gallery or the random pool. The scope of the change is confirmed before deletion.

The **Manage Built-in Assets** button at the top is for unified handling after a plugin update. It does not show an image list and does not require ticking assets again:

| Option | Action taken before | Use the updated built-in asset |
| --- | --- | --- |
| Previously deleted poses | Delete again | Keep them, and stop deleting these assets |
| Previously replaced poses | Use my replacement image again | Use the built-in image, and stop replacing these assets |

The two options are chosen independently. After clicking **Run**, the counts of deleted, replaced, kept and failed items are shown. This only handles files that already exist locally and does not download any assets. If Keep is selected while the files have not been restored, the item is reported as failed and its operation record is kept, so it can be retried after the update.

Plugin startup, browsing and updates never clean up or replace anything automatically. Operation records are saved in `ComfyUI/user/pose_gallery/data/builtin_changes.json`, and replacement source files are saved in `ComfyUI/user/pose_gallery/replacements/<id>/<revision>/`. Both are saved together when backing up, and clients of the same service share this data. Replacement sources and history versions are kept. The base index is not modified. File operations only allow registered built-in IDs, and out-of-bounds paths and symbolic links are rejected. Deleting images from the working directory does not clean up Git history objects.

Developer API: `GET /pose_gallery/manage/summary` returns the number of delete and replace records. `POST /pose_gallery/manage/plan` accepts `{choices: {deleted: "delete" / "keep", replaced: "replace" / "keep"}}` for unified planning, or `{ids, mode}` to plan specified assets. `POST /pose_gallery/manage/apply` accepts the `{request, token}` returned by planning and executes it. `POST /pose_gallery/manage/replacement` accepts multipart `id` and `image`, validates the image and prepares the replacement source. The interface merges internal planning and execution into one user action. A running old service can perform the same operations through the compatibility endpoints, so tasks do not need to be interrupted for an interface update.


## Usage

Add **image → Pose Gallery → Pose Gallery**, click "Browse Pose Gallery", search by Chinese or English keyword, number or ID, and filter by system, action and angle. Click a card to open the full-size view, switch angles, and click "Use This Pose → ComfyUI". The selected ID is saved in the node and the workflow, and the node shows the current original image.

Outputs: `image` (RGB, 900×1200), `width`, `height`, `pose_id`, `description`, `action`. `action` keeps only the pose names and replaces the `·` / `・` separators with English commas. It does not add the system, category or angle, and it follows the `language` setting. The language input of the fixed-selection node syncs with the gallery's language selection and is saved with the workflow. After switching language, run again so that `description` updates. Custom assets use the name filled in for the matching language. Custom text without a translation keeps its original wording. The `image` output can connect to Depth Anything, image preview and other image nodes. It is not queued automatically. The user clicks ComfyUI "Run" to start generation.

## Workflow Selection

| Workflow | Inputs and purpose | Local test |
| --- | --- | --- |
| [MOSS depth control reference version](example_workflows/pose_gallery_moss_sft50_reference.json) | Gallery pose → Depth Anything depth map → character generated from text | SFT 50 steps, ER-SDE, 896×1184, about 46.4 seconds |
| [Anima anime pose generation](example_workflows/pose_gallery_anima_lllite_v2.json) | Gallery line art + text → Anima LLLite v2 generates an anime character | Miaomiao Harem Anima 1.1, action keyword linking, 30 steps, CFG 4 |
| [Qwen Image 2.1 two-stage face and outfit swap with pose edit](example_workflows/01_QwenImage2.1_换脸换装与姿态编辑_两阶段.json) | Person, costume and portrait are replaced first, then edited to the gallery pose | 25 steps per stage; stage 2 uses PoseStudio V2, 896×1184 |
| [Qwen Image 2.1 two-person pose edit](example_workflows/02_QwenImage2.1_PoseGallery_双人姿态编辑实测.json) | Two-person pose + two person references. Includes the locally saved configuration; [input order and usage](example_workflows/qwen21_pair_pose_gallery.md) | 25 steps, Euler/simple. This inclusion only validated structure and assets |
| [Z-Image-Turbo depth control test](example_workflows/z_image_turbo_pose_gallery.md) | Gallery pose → Depth Anything V2 → Union 2.1 2602 8-step control | 8 steps, CFG 1. Four result sets include blank faces and action deviations, with a 0.65-strength comparison attached. The Union version differs from the issue's original Union v1 |
| [Krea2 depth control](example_workflows/pose_gallery_krea2_depth.json) | Gallery pose → Depth Anything V2 → Krea2 Turbo depth-controlled text-to-image | 8 steps, ER-SDE, 896×1184, about 9.4 seconds with the model already loaded |

Actual ComfyUI screenshots and pose-to-result comparisons are provided below. Run times depend on hardware, model loading and caching.

## Installation

Run this in the `ComfyUI/custom_nodes` directory:

```bash
git clone https://github.com/wangweihong/comfyui-pose-gallery.git
```

Restart ComfyUI and refresh the browser. The repository already includes **1,439 original PNGs at full size, 1,439 JPG thumbnails, and the Chinese index**. After cloning you can browse and preview the original images offline, and send the selected pose to the workflow. No extra asset download script is needed. The full asset set is about 660 MB.

```text
comfyui-pose-gallery/
└── library/
    ├── data/       # Chinese pose index and categories
    ├── img/        # 1,439 original PNGs, 900×1200
    ├── thumbs/     # 1,439 thumbnail JPGs, 300×400
    └── SOURCE.json # asset source and version
```

### Old Installs: Fill In Original Images

Older repository versions only included thumbnails. This could cause "the gallery browses, but the node shows no image after Use This Pose". Update inside the node directory:

```bash
cd ComfyUI/custom_nodes/comfyui-pose-gallery
git pull
```

After updating, restart ComfyUI and force-refresh the browser (Ctrl+Shift+R). If the update tool does not fill in the assets, confirm that `library/img/` exists in the current install directory. Do not copy only `web/` or the thumbnail directory.

If an original image fails to load, the node shows the image path and an update hint instead of a blank. When using `COMFYUI_POSE_GALLERY_LIBRARY`, that custom directory must also contain the complete `data/`, `img/` and `thumbs/`.

`scripts/install_library.py` is kept for manual repair, or for copying assets from an existing Git clone of the original image library. Normal installation does not need it.

Node dependencies all use Pillow, NumPy, PyTorch and aiohttp, which ComfyUI already has.

Advanced: `COMFYUI_POSE_GALLERY_LIBRARY` can point to a complete existing gallery root on the server (containing data, img and thumbs). The default is this plugin's `library/`. The browser can only read images that the metadata allows. Path traversal and symbolic links to external files are rejected.

## Depth Anything → MOSS SFT 50 Steps

Import `example_workflows/pose_gallery_moss_sft50.json`. `.api.json` is the server API format.

Chain: Pose Gallery → Depth Anything V2 Large → proportional scaling to 1056×1408 → MOSS-Image Color/Depth Control → MOSS SFT → Save.

Workflow dependencies:

- ComfyUI 0.43.0 (tested locally), including the native MOSSImageControl and MOSS model support.
- `comfyui_controlnet_aux`, and the Depth Anything V2 Large weights.
- `models/diffusion_models/moss/moss_image_sft_bf16.safetensors`
- `models/text_encoders/moss/qwen3.5_9b_int8_convrot.safetensors`
- `models/vae/moss/flux2-vae.safetensors`
- `models/loras/moss/moss_image_color_depth_control.safetensors`, from [Comfy-Org/MOSS-Image](https://huggingface.co/Comfy-Org/MOSS-Image). Adapter author: [darask0](https://huggingface.co/darask0/MOSS-Image-color-depth-control).

50 steps, CFG 3, Euler, sgm_uniform, Shift 5, and negative skips single-stream layer 22. Control LoRA strength 1.0. Depth strength 0.75, start 0, end 0.5. Ending depth control early reduces the bare-body appearance. The depth input is a grayscale image with near areas white and far areas black.

When switching poses, also adjust the actions in the positive prompt. Describe the costume, face, environment and lighting. The depth map constrains the outline and front-to-back relationships. Fingers and face are still generated by the model. When changing the resolution, change both the depth scaling and the Empty Flux 2 Latent size. For stricter constraint, raise depth strength / end_percent step by step.

Save paths for runs are relative to **ComfyUI output**:

- `images/moss/pose/depth/pose_depth_*.png`
- `images/moss/pose/result/moss_sft50_pose_*.png`

PNGs contain the actual API parameters and an importable workflow. The development workspace's `images/moss/pose/` also keeps the test files, history and interface evidence. These local files are not included in this source repository.

## Reference Simplified ER-SDE Workflow

Import `example_workflows/pose_gallery_moss_sft50_reference.json` to use the reference version. The matching `.api.json` can be run through the ComfyUI API. This version uses the sampling configuration of `moss_image_control_depth_simple.json`, connects Pose Gallery and Depth Anything, and uses standard SFT 50 steps.

- Node 101 of the reference file uses `moss_image_color_depth_control.safetensors`, which corresponds locally to `moss/moss_image_color_depth_control.safetensors`.
- The [Comfy-Org file](https://huggingface.co/Comfy-Org/MOSS-Image/blob/main/loras/moss_image_color_depth_control.safetensors) and the author's [moss-control.safetensors](https://huggingface.co/darask0/MOSS-Image-color-depth-control/blob/main/moss-control.safetensors) are byte-identical. Both have SHA-256 `e5c0c3efd05e4269207a39de6005798f14c90c6687c89c54eaffe4b76c43a763`.
- Reference parameters adopted: ER-SDE, simple, TSR 0.95 / sigma 1, CFG 3, Shift 5, depth strength 0.5, control range 0–0.6.
- The reference file's SLG title says layer 22, but the actual `single_layers` value is `24`. This version explicitly uses the actual value 24.
- The reference file's outer loop is 24 steps. This version keeps the 50 steps the user requested. The main model is the local SFT BF16. Turbo LoRA is not enabled.
- The depth map is scaled proportionally to about 1 MP. GetImageSize connects the latent width and height automatically. The MOSS-compatible EmptyFlux2LatentImage is used.
- Results are saved as `images/moss/pose/depth/reference_depth_*.png` and `images/moss/pose/result/reference_ersde_sft50_*.png` (relative to ComfyUI output).

### MOSS Steps and Example

1. Install `comfyui_controlnet_aux` and prepare the models above. Import the [ER-SDE reference workflow](example_workflows/pose_gallery_moss_sft50_reference.json), then select the local weights in the model nodes.
2. Browse the gallery in Pose Gallery and click "Use This Pose → ComfyUI". Check that the node shows the original image.
3. Edit the person, costume, scene and action in the positive prompt, then run. Depth Anything generates the depth map from the gallery line art automatically, and MOSS generates the image from the depth and text.
4. Check the depth map and the result under `output/images/moss/pose/depth/` and `output/images/moss/pose/result/`.

Below are actual run screenshots of the reference ER-SDE 50-step workflow. Depth strength is 0.5 and the control range is 0–0.6. Full parameters are listed above. The screenshot shows the sampling and output areas. Import the JSON to see the full wiring.

![MOSS ER-SDE 50-step workflow test screenshot](docs/images/moss_ersde_workflow.png)

| Gallery original: P031 front | Depth Anything depth map | MOSS generated result |
| --- | --- | --- |
| ![P031 kneeling original](library/img/full_sexy_P031_front.png) | ![P031 depth map](docs/images/moss_reference_depth.png) | ![MOSS kneeling result](docs/images/moss_reference_result.png) |

Pose ID: `full_sexy_P031_front`. The example person wears a green top and beige long pants, in a kneeling pose with both hands behind the head. The depth map constrains the overall outline. The person's details and the background are generated from the prompt.

## Qwen Image 2.1 · Face and Outfit Swap with Pose Edit

The old workflow has been replaced directly and renamed to match its actual function. The incorrect MOSS name is no longer used.

| Workflow | Visual JSON | API JSON | Role |
| --- | --- | --- | --- |
| 01 two-stage face and outfit swap with pose edit | [Import](example_workflows/01_QwenImage2.1_换脸换装与姿态编辑_两阶段.json) | [API](example_workflows/01_QwenImage2.1_换脸换装与姿态编辑_两阶段.api.json) | Stage 1 swaps face and outfit. Stage 2 transfers the pose through PoseStudio V2 |

Requires the pose, portrait and costume galleries to be installed together. First copy the [bundled original person image](example_workflows/assets/h3_bfs_original_teal_character_20261014.png) to `ComfyUI/input/`, or choose your own reference image in Load Image. For model paths, reference roles and test scope, see the [full guide](example_workflows/qwen21_gallery_workflows.md).

01 keeps the stage 1 configuration that already worked. Stage 2 uses **image 1 = gallery pose line art, image 2 = the stage 1 decoded result**. Only the stage 2 model branch loads the QI2.1 PoseStudio V2 LoRA (strength 1). 25 steps, CFG 1, Euler/simple, fixed seed 2026103002. The full chain has been tested. The stage 1 output has RGB pixels identical to the result before the fix. P003's back-facing turn, looking back and hand on the waist are followed. Other poses, fingers and back costume details still need checking.

![Stage 1 person and costume replacement](docs/images/qwen21_gallery/stage1.png)

![Stage 2 pose edit](docs/images/qwen21_gallery/stage2.png)

## Krea2 · Pose Gallery Depth Control

Import the [Krea2 depth workflow](example_workflows/pose_gallery_krea2_depth.json), or use the [P002 standing-pose comparison version](example_workflows/pose_gallery_krea2_depth_standing.json). Both workflows have a same-named `.api.json`. The chain is Pose Gallery → Depth Anything V2 Large → Krea2 Control Image Encode / Apply → Krea2 Turbo. For specific dependencies, model paths and steps, see the [full usage guide](example_workflows/krea2_pose_gallery.md).

In local tests with the same prompt and seed, changing only the gallery pose produced the matching kneeling and standing poses. The prompt only describes the person, costume, scene and art style. No fixed action needs to be filled in. 896×1184, 8 steps, CFG 1, ER-SDE/simple, depth control strength 1. The first run included a model cold load of about 67.8 seconds. After the model was loaded, it took about 9.4 seconds. This is a text-to-image flow: the person is generated from text, and there is no person identity reference image input.

| Gallery original | Krea2 result |
| --- | --- |
| ![P031 kneeling original](library/img/full_sexy_P031_front.png) | ![Krea2 kneeling result](example_workflows/assets/krea2_p031_result.png) |
| ![P002 standing original](library/img/full_sexy_P002_front.png) | ![Krea2 standing result](example_workflows/assets/krea2_p002_result.png) |

The original, depth and result images are saved in `output/images/krea2/pose_gallery/poses/`, `depth/` and `results/`. Only the two sets above have been verified so far. Hand and foot details and exact joint angles may still deviate from the reference. For detailed records, see the [test summary](example_workflows/pose_gallery_krea2_validation.json).

## Anima · Gallery Pose and Action Keyword Linking

Import the [Anima LLLite v2 workflow](example_workflows/pose_gallery_anima_lllite_v2.json). Prepare the main model, encoder, VAE and LLLite v2 control weights following the [dependency and operation guide](example_workflows/anima_pose_gallery.md). The example has been replaced with the saved version of local workflow `7e7b00cd-133b-4b2f-8212-1ee3d87338ea`: Miaomiao Harem Anima 1.1, gallery line art controls the pose, and `action → Show Text → Concatenate Text` appends the action keywords to the positive prompt. The original prompt, wiring and bypass state keep the source configuration. See the guide for details.

The new default is 30 steps, CFG 4, ER-SDE/simple, control strength 1, range 0–0.9, with proportional scaling to about 1 MP. The 8 sets of results below belong to the old Anima Base v1 balanced workflow (strength 0.75). At that time, the average was about 9.4 seconds per image with the model loaded. Main actions are followed. For single-knee kneeling and prone poses, the shoulder structure lines turn into costume or decoration. The crouching head angle is offset. Other poses and random seeds still need separate evaluation.

![Old Anima Base v1 workflow historical test screenshot](docs/images/anima/workflow.png)

The left side of each set is the gallery pose, and the right side is the actual Anima result:

![Anima 8-pose comparison: pose and result](docs/images/anima/comparison.png)

[Per-set original, result and evaluation](example_workflows/anima_pose_gallery.md) · [JSON test record](example_workflows/pose_gallery_anima_validation.json).

## Assets and License

Node code and the adapted gallery page follow MIT. Upstream notices are kept; see LICENSE and NOTICE.md. The images and original data belong to the original artist ギア, and the Chinese data was compiled by Anhao. The code's MIT license does not apply to them. The repository's `library/img/`, `library/thumbs/` and `library/data/` contain full-size images, thumbnails and the Chinese index from the original gallery. Their asset source and upstream license notices are kept, and these assets are not covered by the node code's MIT license. Original site links and source notes are kept. The upstream statistics script has been removed.

## Verification

`python -m unittest discover -s tests -v` checks directory boundaries, invalid IDs, missing files and symlink escapes. This round also verified ComfyUI registration, the gallery endpoints, browser search and angle switching, selection write-back, and a full SFT 50-step generation.

```bash
node --test tests/test_random_frontend.cjs
```
