# AI Pose Gallery · Chinese Edition

> 288 groups / 1,439 AI human pose reference images. The Japanese data is fully translated into Chinese, with a deployable responsive static gallery.

![Gallery preview](docs/preview.jpg)

<details><summary>Mobile preview</summary>

![Mobile preview](docs/mobile.jpg)

</details>

**Online demo:** <https://ai-pose-gallery.anhao.app/>
**Original site:** <https://ai-pose-gallery.pages.dev/>
**Original author:** ギア (@giaaibusi)
**Chinese edition maintained by:** Anhao · [X @anhao_ai](https://x.com/anhao_ai)
**GitHub:** <https://github.com/anhao/ai-pose-gallery-zh>

---

## What This Is

The original site is a pose gallery for AI painting, 3D and photography reference. All of its metadata is in Japanese, and it does not offer bulk asset downloads. This repository does three things:

1. **Full mirror**: all 1,439 thumbnails (JPG 300×400) and 1,439 original images (PNG 900×1200) corresponding to the 1,439 records are stored locally, 2,878 files / 659.5 MB in total.
2. **Complete translation**: the Japanese fields are translated into Chinese item by item, covering 4 systems, 26 categories, 288 pose names and 5 angles, with nothing missed.
3. **A usable frontend**: a zero-dependency responsive gallery that fully implements the original site's category filters, multi-angle switching, group browsing, lightbox navigation and original-image download, with a layout redesigned for mobile.

## Page Features

- 4 system tabs, each showing the number of images and pose groups
- Search by pose name, number, ID or category keyword. `/` focuses the search quickly
- Filter by action category and a combination of 5 angles, with one-click reset
- **Group by pose / browse one by one** modes. Group cards show multi-angle thumbnails
- Hover or click a thumbnail to switch the main image's angle. Click a card to open the lightbox
- The lightbox shows the thumbnail first, then loads the 900×1200 original. It supports direct PNG download, copying the ID, and opening in a new window
- `← / →` switch angles, `↑ / ↓` switch poses, `Esc` closes. On mobile, swipe left and right
- Multi-column grid on PC, two-column grid on mobile. The mobile filter panel can be expanded and collapsed
- Usage guide and notes popup. The footer credits image sources and links to the maintainer

## SEO and Sharing

The page includes a complete SEO and social sharing setup:

- Keyword title: `AI 姿势参考库｜288 组人体姿势 · 1439 张多角度参考图` (roughly "AI Pose Reference Library | 288 human pose groups · 1,439 multi-angle reference images")
- Separate description, keywords, author, and `max-image-preview:large`
- `canonical` points to the official domain, to avoid duplicate indexing of the custom domain and the pages.dev domain
- Open Graph and Twitter Card use the 1200×630 `og-cover.jpg`
- JSON-LD structured data: `WebSite` + `ImageGallery`, declaring the language, description and main page image
- `robots.txt` allows the whole site and declares the sitemap. `sitemap.xml` points to the homepage
- Semantic structure: a single H1, sectioned H2s, and H3 for cards. Thumbnail `alt` text includes the pose name and angle, and images are lazy-loaded

All absolute addresses in the repository point to `https://ai-pose-gallery.anhao.app/`. If you fork and use another domain, you must also replace the address in the canonical, `og:*`, `twitter:*` and JSON-LD in `index.html`, and in `robots.txt` and `sitemap.xml`.

## Data Scale

| System | Records |
| --- | ---: |
| Full-body single person · standard | 365 |
| Full-body single person · sensual | 399 |
| Upper-body single person | 400 |
| Two-person intimate | 275 |
| **Total** | **1439** |

Each record corresponds to several of the 5 angles: front / oblique side / side / top-down / low angle.

## Directory Structure

```
.
├── index.html              # Single-page gallery (zero dependencies, open directly)
├── robots.txt              # Search engine crawling rules
├── sitemap.xml             # Site map
├── og-cover.jpg            # 1200×630 social sharing cover
├── data/
│   ├── pose.json           # Original Japanese data (1,439 records, unchanged)
│   ├── pose-zh.json        # Chinese data (read by the frontend, includes search fields)
│   ├── meta.json           # Original system categories
│   ├── meta-zh.json        # Chinese system categories
│   └── translations.csv    # Japanese⇄Chinese comparison table (323 entries, for proofreading)
├── thumbs/                 # 1,439 thumbnails, JPG 300×400 (22 MB)
├── img/                    # 1,439 original images, PNG 900×1200 (637 MB)
├── scripts/
│   ├── download.py         # Concurrent downloader (48 threads / resumable / automatic retry)
│   ├── i18n.py             # Japanese-to-Chinese dictionary (323 translations after deduplicating unique values)
│   ├── apply_translation.py# Writes translations back and generates the Chinese data
│   ├── verify.py           # Checks file integrity (existence / size / image header)
│   └── build.sh            # Generates the Cloudflare Pages release directory dist/
├── docs/                   # README page preview images
├── _headers                # Cloudflare Pages cache policy
├── LICENSE
└── README.md
```

## Data Structure

Field descriptions for `data/pose-zh.json`:

| Field | Original Japanese field | Example | Description |
| --- | --- | --- | --- |
| `id` | — | `full_sexy_P001_front` | Unique identifier |
| `体系` | `系統` | 全身单人・性感系 | 4 major systems |
| `姿势编号` | `ポーズ番号` | `P001` | 80 pose number groups |
| `分类` | `分類` | 站姿 | 26 action categories |
| `姿势名称` | `ポーズ名` | S形站姿・胯部侧顶 | 288 pose descriptions |
| `角度` | `アングル` | 正面 | 5 angles |
| `缩略图` | `サムネ` | `thumbs/…jpg` | Relative path |
| `原图` | `原寸` | `img/…png` | Relative path |
| `检索` | — | concatenated string | Concatenated string for frontend fuzzy search |

The original Japanese data in `data/pose.json` is kept as-is. Its field names match the site's interface, which makes comparison or re-import easy.

## Local Preview

The gallery reads the JSON with `fetch`, so it needs an HTTP environment. Double-clicking `index.html` is blocked by CORS:

```bash
python3 -m http.server 8000
# Open http://127.0.0.1:8000
```

The page supports combined filters for system, category and angle, keyword search, grouped and one-by-one browsing, multi-angle thumbnails, lazy loading, lightbox original download, and keyboard and touch navigation.

## Script Usage

```bash
# Re-fetch all images (existing files are skipped automatically, so this can be run repeatedly)
python3 scripts/download.py
WORKERS=64 python3 scripts/download.py   # Adjust concurrency

# After changing the translations in scripts/i18n.py, regenerate the Chinese data
python3 scripts/apply_translation.py

# Check that all 2,878 files are complete
python3 scripts/verify.py
```

## Deploy to Cloudflare Pages

The repository is a pure static site with no framework and no dependencies.

**Option 1: automatic deployment from GitHub (recommended)**

1. Log in to the Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
2. Select this repository → production branch `main`
3. Use these build settings:

   | Field | Value |
   | --- | --- |
   | Framework preset | `None` |
   | Build command | `bash scripts/build.sh` |
   | Build output directory | `dist` |

4. **Save and Deploy**. In about 2–5 minutes you get `https://<project>.pages.dev`
5. After that, every `git push` redeploys automatically

> ⚠️ **Do not** set the Build output directory to `/`. The repository root contains `.git` (hundreds of MB), and
> Cloudflare would scan it as static assets. A pack file over the 25 MiB single-file limit would make the build fail.
> `scripts/build.sh` only copies `index.html`, `_headers`, `data/`, `thumbs/` and `img/` to `dist/`.
> If you really want to use the root directory, the repository includes a `.assetsignore` as a fallback that excludes non-site files.

> Site limits: a single file must be ≤ 25 MiB, and each deployment ≤ 20,000 files. The largest file in this repository is 917 KB, and there are 2,883 files in total, all within the limits.

**Option 2: direct upload from the command line**

```bash
bash scripts/build.sh
npx wrangler pages deploy dist --project-name ai-pose-gallery-zh
```

`_headers` sets a one-year strong cache for `img/` and `thumbs/`, so images are not fetched from the origin again.

## Content Notice

The gallery contains adult-oriented pose references (some category names involve sexual terminology). It is for artistic creation, movement reference and front-end technical learning only. Do not use it for illegal purposes. Minors should not access it.

## Copyright and Acknowledgements

- **Copyright in the images and original data belongs to the original artist ギア.** The source address is at the top of the page.
- This repository is only an archive for personal study, translation and static-site practice. **It does not claim any rights to the images**, and it does not grant a license for commercial use of the original works.
- If the original author believes this repository infringes their rights, please contact us through an Issue. The relevant content will be removed immediately.
- The code in `scripts/` and `index.html` is open source under the MIT license (see [LICENSE](LICENSE)). This license **does not cover** the images and original data in `img/`, `thumbs/` and `data/`.
