# Local Validation Record

Date: 2026-10-28 (Asia/Shanghai).

- ComfyUI 0.43.0, NVIDIA GeForce RTX 5090 D.
- Pose Gallery registered. The full gallery has 1,439 original images and 1,439 thumbnails.
- Browser tests done: ID search, lightbox angle switching, writing the selected image back to the node, and ID persistence after saving the workflow.
- Depth Anything V2 Large generated the depth map, size 1056×1408.
- MOSS SFT BF16, 50 steps, CFG 3, Euler, sgm_uniform, Shift 5, negative skips layer 22.
- Depth control LoRA strength 1.0, depth strength 0.75, control range 0–0.5.
- The full API run succeeded in 90.107 seconds. Both the depth map and the generated image contain prompt/workflow PNG metadata.
- 4 unit tests for directory boundaries and missing files passed. The frontend JavaScript syntax check passed.

The repository contains 1,439 original PNGs at full size, 1,439 thumbnails and the matching Chinese index. Screenshots of the original-image UI, model weights and local run history are not included in this source repository.

## 2026-10-29 Original Image Fix for the Repository Release

- Original PNGs and thumbnails are each 1,439 files. Every file was verified with Pillow. Originals are 900×1200, thumbnails 300×400.
- A full-library integrity regression check was added, to prevent republishing a gallery that can be browsed but has no original images.
- Actionable error messages were added for missing original images. Frontend regression checks were added for preview failure, recovery, and isolation of errors from stale requests.
- This round did not run GPU generation and did not restart the shared ComfyUI. Image display and asset integrity do not depend on the GPU.
