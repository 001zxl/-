# Model Capabilities Playbook

Use this before choosing how to generate, edit, resize, or repair ecommerce visuals.

## Principle

Do not bind the skill to one image model. Borrow capabilities and workflows from strong tools, then choose the available tool that best fits the task.

## Capability Matrix

### Product Identity Preservation

Goal: keep brand, packaging, material, shape, color, and visible product texture.

Use when: real product photos are supplied; user says "保留实物"; packaging accuracy matters.

Prompt tactic:
- Put preservation first: "Use the reference product as the real product identity source."
- Specify what may change: background, lighting, props, text layout.
- Specify what must not change: logo, package shape, SKU color, material, product contents.

QA:
- Compare against original product photo before delivery.
- Treat tiny generated label text as draft unless composited from real source.

### Multi-Reference Fusion

Goal: combine product photo, style reference, layout reference, and ingredient/scene reference.

Use when: user provides multiple images or wants to borrow market style while preserving own brand.

Prompt tactic:
- Assign roles to each reference: "Image 1 locks product", "Image 2 informs style", "Image 3 informs layout".
- Never let style references overwrite brand identity.

### Template-To-Product Adaptation

Goal: adapt an excellent ecommerce layout to a new product/category.

Use when: user shares a competitor/Picell/layout reference.

Prompt tactic:
- Extract layout logic rather than copying: title zone, product scale, callout style, proof module, crop.
- Apply the logic to the user's brand, category, proof needs, and platform.

### Local Object Editing

Goal: fix one part without changing the whole image.

Use when: background is wrong, text is wrong, product needs repositioning, prop is unwanted, label needs cleanup.

Workflow:
1. Identify exact region/object to change.
2. Preserve everything else.
3. Use short edit instruction.
4. Re-QA product identity.

### Size/Ratio Transformation

Goal: convert one approved visual into multiple platform ratios.

Use when: one image must become 1:1, 3:4, 4:5, 9:16, or banner.

Workflow:
1. Lock product and important text.
2. Expand or crop background first.
3. Reposition text for safe zones.
4. Export target ratios.

### Upscale And Sharpen

Goal: improve final listing clarity.

Use when: output is good but not sharp enough or platform requires higher resolution.

Workflow:
1. Upscale after composition and final crop.
2. Preserve product texture and text edges.
3. Avoid inventing small label/legal text.

### Batch Consistency

Goal: make a campaign/set feel unified while each image has a distinct purpose.

Use when: generating main image + detail images + covers.

Workflow:
1. Define brand anchors: product scale, palette, type, recurring shape/icon.
2. Rotate style territories: loud hook, clean trust, macro proof, lifestyle, comparison.
3. Keep one visual language thread across the set.

### AI Asset Provenance For Commerce Feeds

Goal: keep an AI-assisted asset publishable where a commerce feed requires provenance or AI disclosure.

Use when: exporting AI-generated or materially AI-edited product images to Google Merchant Center, Google Ads, or another channel with an equivalent disclosure rule.

Workflow:
1. Keep the source product image and the final delivery derivative separate; do not confuse a working canvas with the uploaded file.
2. Preserve or add the platform-required provenance field at the final export stage. For Google Merchant Center, generative images require IPTC `DigitalSourceType` metadata (for example, `TrainedAlgorithmicMedia`; composites may use `CompositeSynthetic`).
3. Read the final compressed/resized file back before upload: conversion, export optimization, and some DAM/CDN paths can strip metadata.
4. Save the asset ID, destination, metadata value, export date, and source-product reference in the delivery manifest.

QA: confirm that metadata survives the actual listing derivative; separately confirm that the image still accurately depicts the sold SKU. Metadata is not a substitute for product truth.

## Verified Model Notes (Checked through 2026-12-21)

Treat these as capability-routing notes, not guarantees of packaging fidelity. Re-check the live model documentation before production because model IDs, limits, and availability can change.

### GPT Image 2.6: Complexity, Markup, SVG, And GIF Routes

- Use `gpt-image-2.6-flare` for fast draft and interactive editing candidates; use `gpt-image-2.6-sunburst` for detail-sensitive generation and edit-consistency candidates. OpenAI describes Flare as the fast route and Sunburst as the higher-detail route, but benchmark both on a real representative SKU before replacing an approved catalog workflow.
- Separate `complexity` from render `quality`. The 2.6 routes accept `low`, `medium`, or `high` complexity and default to `high`. Start focused background, sign, or prop edits at low complexity; try medium or high for dense layouts and multi-object relationships. Higher complexity can increase latency and introduce unwanted changes, so compare product geometry, packaging, text, and protected regions rather than assuming more planning is always safer.
- Use Image API markup when a non-destructive annotation communicates the edit better than text alone. Keep the original as the first input and send a separate transparent PNG of circles, arrows, or sketches at the same oriented dimensions; additional inputs are references. Archive the source, markup, prompt, and output, and inspect both the marked region and everything that should remain unchanged. Markup cannot be combined with a mask.
- Route simple icons, logos, and flat campaign graphics to the new SVG output only as a vector draft. SVG generation requires `n=1`, does not support editing, streaming, partial images, compression, external resources, scripts, or embedded raster images. Inspect paths, lettering, brand ownership, and print behavior; do not use a generated SVG as proof that a trademark, package, certification, or regulated mark is accurate or authorized.
- Route short looping social or display experiments to GIF output only when the placement accepts GIF. The Image API supports 2-16 frames and 20-2000 ms per frame; frame count, dimensions, and number of outputs share a total pixel budget. Review every frame for product identity, motion physics, label stability, loop seam, disclosure, and platform support, then convert to a native video format when the target placement requires video rather than GIF.
- The current guide prices image output at USD 30 per million billable output tokens and lists `low`, `medium`, `high`, `xhigh`, and `max` quality for both 2.6 routes. Record model, complexity, quality, size, input count, output token use, latency, and final accepted derivative; equal token rates do not guarantee equal per-image cost or ecommerce fidelity.

### Meta Muse Image 2 Controlled Product And Ad-Creative Route

- Use Muse Image 2 as a candidate for product and poster generation, iterative image editing, and Meta-bound ad-creative exploration. Meta's December 16 release says the model powers improved product, poster, portrait, place, and illustration generation/editing in Muse and Meta AI, is available through Meta Model API and Muse Code, and will power image generation in Meta Advantage+ creative. Treat those as separate product surfaces rather than one interchangeable contract.
- Freeze the surface, model/version shown, prompt, source-product references and roles, output dimensions, output hash, placement, and acceptance result. The launch announcement does not publish a universal reference-image count, size/format envelope, API price, or identity-preservation guarantee, so verify the live endpoint or UI controls before each production batch and do not import limits from third-party wrappers.
- Keep canonical packshots, logos, packaging copy, prices, claims, ingredients, warnings, barcodes, and legal text outside the generated result. Meta describes improved realism, precise edits, and crisp text for product posters, but these are route-selection signals rather than proof that an exact SKU, label, color, material, included item, or claim survived generation.
- Separate generation provenance from channel approval. Meta explicitly says images and videos generated in Muse or Meta AI carry its invisible Content Seal when shared on Meta apps; the same announcement does not make that exact promise for Meta Model API, Muse Code, Advantage+ creative, or exported files. Read back the delivered asset where possible, record the actual surface and disclosure state, and follow the destination's current AIGC rules instead of assuming Content Seal survives every download, edit, upload, or ad workflow.
- Benchmark the model on representative packaging-heavy SKUs before using it for catalog scale or Meta ad automation. Compare product geometry, logo and small copy, material and color, reference adherence, unchanged-region drift, crop, output size, latency, cost, disclosure behavior, and accepted-output rate against an approved route; an Advantage+ suggestion or publishable ad candidate is not product-truth approval.

### GPT Image 2.5: Fast Concepts Versus Precise Edits

- OpenAI's September 8 release exposes `gpt-image-2.5-flare` and `gpt-image-2.5-sunburst` in the Image API and Responses API image-generation tool. Use Flare for fast, everyday concept or batch-variant exploration; reserve Sunburst for detail-sensitive editing and final-candidate comparison. This is a routing hypothesis to benchmark on the actual SKU, not a measured guarantee of package or text fidelity.
- Both accept text and image inputs for generation/editing and add `xhigh` and `max` to the usual quality choices. Start with a lower-cost/latency setting for composition experiments, then test a higher setting only where it changes observable product, material, or display-type quality. Do not assume a higher setting repairs wrong packaging or legal text.
- The current Image API supports custom `WIDTHxHEIGHT` sizes with both dimensions divisible by 16 and aspect ratios from 1:3 to 3:1; sizes above 2560 x 1440 are experimental and the documented maximum is 3840 x 2160, subject to pixel/edge limits. Use a final platform crop and pixel check rather than assuming an arbitrary request is accepted or delivered exactly.
- Both routes support transparent background with PNG or WebP output. Inspect cutout edges, translucency, shadows, package text, and the final composited delivery file; transparent output is not an identity lock. OpenAI describes improved edit consistency and infographic layout, but verify every brand mark, SKU, claim, and tiny label from the physical source.
- Pin a dated model snapshot when reproducibility matters, and compare Flare/Sunburst against one approved packshot and a small representative SKU set before switching a production catalog. ChatGPT's template, sketch, and comment interfaces are product features; do not imply that they are separate Image API parameters.

### Microsoft MAI Image 2.7 And Flash Controlled Product Route

- Use `MAI-Image-2.7` as a candidate for detail-sensitive product and brand imagery, controlled image edits, text-bearing layout exploration, and transparent product assets. Use `MAI-Image-2.7-Flash` as the speed and cost candidate, then compare both on the same representative SKUs instead of treating the vendor's benchmark rankings or production-ready wording as proof of package, logo, text, color, material, or geometry fidelity.
- Keep the Microsoft Foundry route explicit. Its image-generation and image-edit endpoints return PNG, and the edit route accepts up to five JPEG or PNG references. Assign every input one role, keep the canonical packshot first, and reject outputs that merge SKUs, invent included items, alter labels, or borrow incompatible colorways. The model card documents a 4,194,304-pixel output ceiling, equivalent to 2048 x 2048, while allowing either side to exceed 2048 if the total stays within the ceiling; check the delivered dimensions rather than inferring a square-only limit.
- Treat prompt enhancement as part of the route. Microsoft's model card says additional models modify prompts before MAI Image 2.7 receives them, so archive the original prompt, deployment name and version, reference order and hashes, request fields, output hash, and acceptance result. Do not assume the original prompt alone fully reproduces a derivative or that a successful request proves the product identity was preserved.
- Treat transparent background as a production intermediate. Inspect alpha edges, semitransparent materials, glass, reflections, shadows, holes, hair or fur, fine appendages, and the final composite on light and dark backgrounds. Rebuild packaging copy, prices, claims, ingredients, warnings, barcodes, and legal text from verified source data even when the model renders short text cleanly.
- Keep preview, price, and wrapper contracts separate. Microsoft announced both 2.7 routes in public preview on Foundry at approximate launch prices of USD 35 and USD 10 per 1,000 images; verify the live region, quota, version, price, data terms, and service status before a catalog batch. Adobe's December 16 partner-model matrix lists MAI Image 2.7 and Flash only for Text to Image in Firefly, even though the direct model supports editing. Record the actual surface and do not transfer Foundry edit, reference, transparency, output, or price assumptions into Adobe unless that live Adobe workflow exposes them.

### OpenAI Legacy GPT Image Retirement Gate

- Treat `gpt-image-1` as shut down: OpenAI stopped standard API requests on October 23, 2026. Block saved jobs that still name it instead of retrying or silently substituting another route.
- Treat `gpt-image-1.5`, its `gpt-image-1.5-2025-12-16` snapshot, `gpt-image-1-mini`, and `chatgpt-image-latest` as shut down. OpenAI moved them to its past-deprecations table and the individual model pages now say they stopped accepting standard API requests on December 1, 2026. Block saved work that names any of them and migrate explicitly to `gpt-image-2.6-sunburst` or `gpt-image-2.6-flare`; do not treat a stale API schema entry or the former ChatGPT-facing alias as live availability.
- Treat `gpt-image-2` and `gpt-image-2-2026-04-21` as migration-only for recurring work as well. OpenAI now schedules them to shut down on February 10, 2027 and recommends the 2.6 routes. Keep an existing approved job only long enough to complete an explicit regression-gated migration.
- Before changing a recurring ecommerce pipeline, run a representative-SKU regression on the exact replacement and quality setting. Compare package geometry, logo and label text, colorway, material, transparent edges, mask behavior, multi-reference fidelity, output dimensions, latency, and cost.
- Fail fast when a saved manifest names a retired route. Preserve the requested model ID and source assets, then require an explicit replacement chosen from the approved migration matrix; do not silently switch models inside a catalog batch because a replacement can change composition, identity fidelity, typography, and edit behavior.

### Wan 2.7 Image Pro

- Prefer `wan2.7-image-pro` when a task needs multi-reference editing, bounded local edits, brand-color control, or a coherent image set.
- The official Model Studio guide supports up to 9 input reference images for editing, bounding-box edits, and character-consistent multi-image generation.
- Text-to-image can reach 4096 x 4096. Editing is limited to 2048 x 2048.
- Sequential image-set mode can request up to 12 coherent outputs, but it cannot be combined with thinking mode or custom color palettes.
- For ecommerce batches, assign each reference a role before upload and still compare every package, label, colorway, and included item against the real product photos.

### Qwen Image 3.0 And 3.0 Pro

- Alibaba Cloud's current model selector now says to start with `qwen-image-3.0-pro` for image generation and editing. Use Pro for complex layouts and typography; use `qwen-image-3.0` when the same generation/editing workflow needs faster output.
- Both routes support generation and editing, 1-3 input references, negative prompts, up to 6 outputs per call, and a documented maximum of 2048 x 2048. Availability can still differ by region or account, so confirm the live console before promising delivery.
- Route complex ecommerce layouts, multilingual display-type exploration, dense comparison cards, menu-like modules, and storyboard sheets to this family. The official release note advertises prompts up to 4.5k tokens, 10 px small-text rendering, 12-language typography, and realistic fine detail.
- The API reference documents PNG output with total pixels between 512 x 512 and 2048 x 2048. Upscale or composite into the exact platform master rather than assuming a 4K final.
- Stronger small-text rendering is a layout capability, not a compliance guarantee. Rebuild packaging copy, prices, claims, ingredients, warnings, barcodes, and legal text from verified source data.
- Run a representative-SKU regression before replacing Qwen Image 2.0 in a catalog workflow: compare package geometry, logo spelling, colorway, multilingual type, material detail, local-edit drift, and batch consistency.
- Plan batch throughput by route instead of assuming Pro and fast aliases share the same capacity. Alibaba Cloud's current public default limit table lists 5 task submissions per minute for `qwen-image-3.0-pro` and 20 per minute for `qwen-image-3.0`, with 10 asynchronous tasks processing concurrently in Beijing, Singapore, Frankfurt, and Tokyo. Treat these as planning ceilings, not guaranteed account entitlement; re-check the live quota before a catalog run.

### Qwen Image 2.1 Pro And Turbo Reference-Heavy Route

- Use `qwen-image-2.1-pro` or `qwen-image-2.1-turbo` as candidates when a product workflow needs more references or an editable transparent result. Alibaba Cloud's October 10 API reference documents generation and editing with up to 10 input images for the 2.1 family, versus 1-3 for Qwen Image 3.0; the model pages also describe prompt-driven opaque/RGBA output, transparent-layer editing, subject extraction, local control, and product/character preservation.
- Assign every input one explicit role, start with the smallest sufficient reference set, and keep the strongest real packshot first. A 10-image allowance is not an identity guarantee: reject outputs that merge SKUs, borrow packaging text, alter geometry, or mix incompatible colorways and accessories.
- Treat transparent output as a production intermediate. Inspect the alpha channel, semitransparent product materials, edge halos, shadows, reflections, fine appendages, and holes at both light and dark backdrops before using a cutout in a main image or batch template. Keep verified logos, labels, legal copy, and barcodes as deterministic layers.
- The shared API currently supports 1-6 PNG outputs, total output pixels from 512 x 512 through 2048 x 2048, aspect ratios from 1:8 through 8:1, and input images up to 8000 px per side, 10 MB each, and 10:1 long-to-short ratio. It recommends 384-2048 px inputs for best results. Treat these as API bounds rather than proof that extreme banners or oversized references preserve small packaging detail.
- The 2.1 routes do not support the `negative_prompt` field that is available on Qwen Image 3.0. Put hard product-preservation and exclusion instructions in the positive prompt, then compare a representative SKU against 3.0 before changing an established catalog route.
- Use Pro as the quality comparison and Turbo as the high-throughput/cost candidate rather than accepting the vendor labels as measured ecommerce performance. The current public tables list 20 requests per minute for Pro and 120 for Turbo, up to 10 asynchronous tasks concurrently, with list prices of CNY 0.25 and CNY 0.10 per image in mainland regions; verify live region, account quota, and price before a batch.
- The current Asset Center support list does not yet name either Qwen Image 2.1 route. Until the live console explicitly includes them, download the 24-hour result URL immediately, hash the file, and store source references, prompt, parameters, model, region, workspace, approval, and rights data in the external campaign manifest instead of assuming automatic provider-side capture or `asset_id` reuse.

### MiniMax H3-Image Reference-Heavy 4K Route

- Use `MiniMax-H3-Image` as a candidate when a generation or edit needs many product, layout, style, or environment references, high-area output, or several variants in one request. Use `MiniMax-H3-Image-Highspeed` as the speed candidate with the same documented parameters and limits, then compare it with Standard on representative packaging, material, text, and local-edit tasks before scaling.
- The official API supports text-to-image plus editing with 1-16 references, 1-10 outputs, JPEG/PNG/WebP, 1K/2K/4K area levels, custom dimensions from 655,360 through 20,000,000 pixels, and aspect ratios from 1:3 through 3:1. Assign every reference one role and keep the strongest real SKU photo first; a 16-reference allowance can also amplify conflicting packaging, variants, accessories, or style cues.
- Treat the advertised 4K speed, prompt adherence, realism, and short-text rendering as vendor claims to benchmark, not proof of exact product identity. Verify logo, label, colorway, quantity, included parts, reflections, material texture, and every generated caption; keep long copy, ingredients, warnings, prices, and legal text as deterministic layers.
- H3-Image does not currently support masks or transparent backgrounds. Do not route a precision-mask repair or alpha-cutout deliverable to it merely because it accepts image edits. Use a model with the required control or composite the verified product separately.
- Prompt enhancement is on by default for generation and always on for edits; each result returns the revised prompt. Save that revised prompt in the recipe, and disable enhancement only for a controlled text-to-image comparison with an explicit size or aspect ratio. Do not assume the user's original wording is the complete reproducible instruction.
- The endpoints are not idempotent. Disable automatic retries, set a campaign retry ceiling, and reconcile output indexes and charges. A multi-output request can return HTTP 200 when only some images succeed; inspect every item, `usage.generated_images`, safety failures, and final files rather than treating request success as batch success. Streaming events arrive in completion order, so use `image_index` to restore the requested order.

### Seedream 5.5 Multi-Turn, RGBA, And Layer-Decomposition Route

- Use `doubao-seedream-5-5-261028` as a candidate when an ecommerce master needs repeated narrow edits, reusable transparent assets, or a layered post-production handoff. ByteDance's November 9 release describes pixel-level preservation in unedited regions across chained edits, native full or partial RGBA transparency, more natural lighting and materials, and improved dense Chinese/English text; treat the 100-round demo and vendor evaluations as benchmark claims, not an approval guarantee.
- The current Volcengine image-generation API supports text-to-image and image-to-image generation at 1K, 1.5K, or 2K, plus exact sizes from 921,600 through 4,624,220 total pixels and aspect ratios from 1:16 through 16:1. A multi-reference single-image request accepts up to ten references. Assign every input one role, keep the strongest real SKU source first, and inspect extreme ratios, packaging geometry, color, material, and small details before production use.
- Use native RGBA output as a compositing intermediate, then inspect the actual alpha channel against light and dark backgrounds. Check translucent materials, glass, smoke, hair/fur, fine product edges, interior holes, reflections, and contact shadows; a checkerboard preview or clean demo is not evidence that the downloaded file has production-safe transparency.
- Use layer decomposition when a flat campaign concept needs an editable master. The current API describes one background plus up to 99 output layers and can return rich-text OCR for regular text layers, including font, color, emphasis, underline, strike-through, shadow, and opacity. Rebuild the verified packshot, logo, price, claim, specifications, and legal copy as canonical layers, and inspect masks, regenerated gaps, z-order, OCR text, font substitution, and flattened output before localization or batch adaptation.
- Treat improved text rendering as a layout aid. Verify every character, digit, unit, price, SKU, and claim against the approved copy, and keep packaging labels, ingredients, warnings, certifications, and legal text deterministic. Record the model snapshot, source order, edit chain, alpha/layer settings, output size, accepted layer manifest, latency, and cost before migrating a recurring job.
- Re-plan batch throughput after the December 5, 2026 Volcengine limit change. The current Ark model list caps `doubao-seedream-5-5-261028` at a non-guaranteed maximum of 50 image requests per minute for both newly and previously enabled accounts, while the listed Seedream 5.0 Pro, 5.0 Flash, and 4.0 routes remain at 500 IPM. Put the resolved account limit, queueing, backoff, retry, and completion audit in the batch plan; do not silently fall back to an older model when a 5.5 job is throttled.

### FLUX 3.1 Image Controlled Catalog Route

- Use Black Forest Labs' `flux-3.1-image` as a candidate for high-volume ecommerce generation or local editing when the workflow benefits from up to ten references, painted masks, normalized bounding boxes, exact color instructions, or repeated product placement. Treat the vendor's product-fidelity, speed, ranking, and untouched-region claims as benchmark targets until the real SKU passes packaging, logo, text, color, geometry, material, included-item, and edit-drift checks.
- Route previews and large exploratory batches to `fast`; route typography, fine detail, multi-reference consistency, and high-resolution finals to `quality`, which is the API default. Both modes expose the same controls, but price and latency vary by resolution. Record the endpoint, mode, source order and roles, mask or boxes, output size, cost, and accepted derivative instead of mixing modes inside an untracked catalog batch.
- Start with the smallest sufficient reference set even though the API accepts up to ten images at 20 MB each. Keep one exact-SKU identity hierarchy separate from scene, pose, palette, texture, or style references. A multi-reference composite is not an approved digital twin, and product labels, claims, ingredients, warnings, barcodes, prices, and legal copy still require deterministic reconstruction and final-file QA.
- Use a painted mask for narrow repairs and `bounding_boxes` for explicit layout, movement, replacement, or removal. The API accepts 1-32 normalized boxes and supports exact pixel dimensions from 0.25 to 16.82 megapixels, a minimum side of 177 px, and aspect ratios within 8:1 without a divisible-by-16 requirement. Match the first image for conservative edits where possible, then inspect the full derivative and every mask boundary rather than assuming protected content stayed exact.
- Treat 1K-4K presets and native 16.82 MP output as delivery options, not automatic sharpness or product truth. Inspect fine textures, transparent or reflective materials, small packaging type, and platform crops at final resolution. Download the signed result promptly because the documented URL expires after one hour, then preserve the file hash and campaign lineage outside the provider.
- Keep web grounding off for canonical product work unless a named public landmark, species, or other current real-world subject is intentionally needed. Grounding can improve public-reference context, but it is not a source of truth for a seller's exact SKU, packaging, rights, claims, or inventory. Recraft Studio also exposes FLUX 3.1 Image with Fast/Quality, 1K/2K/4K, and up to ten references on plans that include external models; verify the live wrapper settings separately from the BFL API contract.

### Ideogram 4.0 Structured Layout Route

- Use Ideogram 4.0 as a candidate for typography-heavy campaign concepts, comparison cards, posters, and other layouts that benefit from explicit spatial control. Its hosted API accepts either a natural-language prompt or a structured JSON prompt, supports 1K and 2K generation, and exposes transparent-background, remix, and advertisement-resizing routes.
- The structured prompt can assign bounding boxes, literal text elements, element descriptions, and color palettes. Use those controls to lock hierarchy and reserve a verified product zone instead of asking a single prose prompt to infer the entire layout.
- Treat the model as a layout and display-type route, not proof that packaging or regulated copy is correct. Keep the approved packshot separate, compare product geometry and color against the real SKU, and rebuild logos, prices, claims, ingredients, warnings, and legal text from verified sources.
- Choose the license path before production: hosted API use includes commercial production rights, while the freely downloadable quantized weights are research/prototyping only unless a self-serve commercial or enterprise license is obtained. Do not describe the open-weight download as unrestricted commercial open source.

### Ideogram 4.6 Native-4K And Context-Window Precise Edit

- For hosted Generate, save the returned integer `seed` (0–2147483647) with each result. For a text-only replay, copy the full prompt from image details, pin the model, size and quality, and set `magic_prompt=off` to avoid another rewrite. The default `auto` expands natural-language prompts. Save the recipe separately because Ideogram's tested downloads lacked the prompt and seed.
- Ideogram's December 23 teapot test reproduced one frame pixel for pixel with the same full prompt and settings. Changing only the color word with the same seed reversed the teapot's orientation. Treat this as a vendor example. For an approved color variant, start with the approved image, mask the material in Precise Edit and verify the result against the actual SKU.
- Use `ideogram-4-6` as a candidate when an approved ecommerce asset needs several narrow revisions without re-generating the whole frame: colorway or material changes, lighting cleanup, packaging-detail repair, background changes, localization drafts, and other product-photo edits where cumulative drift matters. Its November 19 release adds Generate and Precise Edit API routes, 2K/4K output, and `very_low`, `low`, `medium`, and `high` quality modes.
- The dedicated Precise Edit route returns the edited image at the source width and height and says pixels not meaningfully changed are copied exactly from the input. Use a mask when the change can be bounded; black marks the edit area and white marks protected content. Archive the source, mask, prompt, seed, quality, context window, and output, then compare the untouched area and mask boundary pixel by pixel rather than trusting appearance alone.
- Full-frame editing is bounded by 16,777,216 pixels, the area of 4096 x 4096; a larger source is scaled down unless `context_window` confines the edit. For a 4K/8K master, use a mask with `context_window=auto` or name an explicit `y_min,x_min,y_max,x_max` region. The bounded region must be at least 256 px on each side, no wider than 6:1, and within the pixel ceiling; only that region changes and the full source canvas is retained. Verify the resolved window and final detail instead of treating the route as unrestricted native-resolution editing.
- Generate accepts up to five source images, treats the first as the edited image, and uses the rest as references; a mask leaves room for at most three additional references. Exact output sizes must use 32-pixel increments, stay at or above 256 px, keep each side at or below 8192 px, remain within a 4096 x 4096 total-pixel envelope, and use an aspect ratio no wider than 6:1. Transparent output is available, but alpha edges, reflections, fine appendages, and the final composite still need QA.
- Keep critical logos, package geometry, labels, claims, prices, ingredients, warnings, barcodes, and legal copy outside the edit region when possible. Even with exact-copy behavior outside the intended change, compare the full derivative with the approved packshot and rebuild regulated copy from verified source data.
- Treat 4.6 as a regression candidate, not a silent replacement for an approved 4.5 pipeline. Compare both on representative SKUs, the same edit sequence, protected-region drift, output dimensions, quality/latency/cost, and acceptance rate before migrating recurring work; `high` quality renders several candidates internally and returns the selected result, while `very_low` is limited to the smaller 2K-area envelope.

### Ideogram 4.6 Dev Self-Hosted Route

- Keep the December 9 open-weight `Ideogram 4.6 Dev` route separate from hosted `ideogram-4-6`. The 9.3B model can generate or edit locally, accepts several references within a combined 20,480-reference-token budget, and supports up to 4096 x 4096 output, side lengths from 256 through 8192 in 16-pixel increments, and aspect ratios up to 6:1. These are request ceilings, not proof of exact SKU, packaging, or text fidelity.
- Do not transfer the hosted Precise Edit contract to the open release. Ideogram says the hosted route adds systems that are not in 4.6 Dev, so benchmark protected-region drift, mask or bounding-box behavior, multi-turn accumulation, product identity, typography, latency, and accepted-output rate on the exact local stack before using it for catalog repair. Record the repository revision, weight file and hash, quantization, inference flags, prompt-rewrite setting, reference order, seed, and hardware with every accepted derivative.
- Choose weights deliberately: the official page lists 38 GB bf16 weights as the highest-quality and only Diffusers-compatible package, plus 21 GB fp8 and 14 GB nf4 packages that fit with the model on a 24 GB GPU at some quality cost. Treat quantization as a model-route change and regression-test fine packaging text, logos, material texture, color, and edit boundaries rather than assuming a smaller download is visually equivalent.
- Do not call the weights unrestricted open source. The inference code is Apache-2.0, but the weights use Ideogram's 4.6 Non-Commercial Model Agreement. Commercial use is allowed only while annual gross revenue is below USD 1 million under the agreement's combined-affiliate definition; employer or client deployment can bring that entity's revenue into the test, and commercial model/API/hosting service access requires a separate written agreement. Snapshot the accepted license and revenue/client basis before production, recheck them when ownership, client, deployment, or revenue changes, and prefer the hosted API or a negotiated license when the route is not clearly eligible.

### Ideogram Unified Multi-Provider API Route (Checked 2026-12-19)

- Treat Ideogram's v2 API as a brokered comparison and production surface, not as proof that a third-party model has the same identifier, controls, availability, region, policy, price, or behavior as its direct provider route. The December 18 launch page says one Ideogram API key can call Ideogram image models plus selected OpenAI and Google image models and other media providers; the v2 endpoint names the broker model in its path.
- Pin the explicit broker endpoint and model string for a reproducible ecommerce test. Avoid `auto` for an approved recurring job because it delegates model choice instead of fixing the route, which makes later comparisons unsafe as the available set evolves. Re-read the live v2 model guide before every benchmark: the launch-page table is abbreviated and dated, while the API reference can expose newer or additional routes. Do not transfer a direct-provider reference limit, mask contract, output size, residency promise, or model nickname into the broker request unless the live Ideogram endpoint documents it.
- Use one frozen brief and canonical SKU sources, then record the broker account, endpoint, model string, request fields, prompt, references and roles, output size, latency, returned seed and prompt, output hash, and accepted result. Shared authentication, headers, or response shape do not make model-specific fields interchangeable; compare product geometry, packaging text, color, material, local-edit drift, crop, and acceptance rate instead of choosing by one attractive sample.
- Use `dry_run=true` to validate and price each distinct planned request before a large batch. The quote generates, stores, and bills nothing and performs no safety review; it also does not check balance or in-flight limits, and the real charge can change if prices change before submission. Save `qualifier`, quoted `usd_micros` and any upper bound, then reconcile completed usage cost and account spend. Download accepted results promptly because returned URLs expire, and keep the files and hashes in the campaign archive outside the broker.

### Alibaba Cloud Image-Model Retirement Gate

- Treat `qwen-image`, `qwen-image-edit`, `qwen-image-edit-max`, `qwen-image-edit-plus`, `qwen-image-max`, `qwen-image-plus`, their listed historical snapshots, and the other legacy image utilities in Alibaba Cloud's October 10, 2026 retirement batch as retired, not fallback routes. The official notice set the cutoff at 00:00 Beijing time, and the lifecycle policy says inference stops from the formal retirement date.
- The official retirement table routes the retiring Qwen image family to `qwen-image-2.0` and older background/editing utilities to `wan2.7-image`. Prefer the newer Qwen Image 3.0 family for a new complex-layout workflow, but benchmark it against the official replacement and the current production model rather than treating “newer” as automatic product-fidelity improvement.
- Fail fast when a job manifest still names a retired endpoint: block submission, preserve the failed model ID and request context, and route only to a replacement that has passed representative-SKU regression for package geometry, text, color, material, local-edit drift, batch consistency, latency, and cost. Do not silently substitute a model inside a catalog batch.
- Treat a model's deprecation state as a reliability gate before its retirement date. Alibaba Cloud's Model Inference Service SLA amendment effective September 28, 2026 excludes errors caused by officially deprecated models from the service-availability calculation, so an endpoint may still respond while no longer carrying the normal availability commitment. Record the live lifecycle state with every production model ID, migrate recurring catalog jobs off deprecated routes, and do not use the SLA to justify continued production dependence on them.

### Alibaba Cloud Asset Center Lineage Gate

- Treat Model Studio's Asset Center as an optional provider-side asset registry, not the sole campaign archive. Do not generalize availability or model coverage across regions: the current Chinese documentation says the service is open to all users and includes Qwen Image 3.0/3.0 Pro, while the English documentation updated October 11 still describes an invite-only beta and lists a narrower set led by dated Qwen Image 2.0 Pro, Z-Image, and Wan 2.7 routes. Resolve the target region, documentation locale, workspace, and live console before relying on it.
- Use `asset_id` to reduce expiring-URL and repeated-upload friction for approved references, but preserve the original SKU photo, approved derivative, prompt, parameters, rights record, and file hash in the external campaign manifest. An asset ID identifies the provider object; it does not prove product fidelity, approval, ownership, or final-delivery metadata.
- Verify collection before relying on the registry. Record region, workspace, model, documentation locale, and collection result with every asset ID instead of assuming a model supported in one deployment is captured in another. Newly released Qwen Image 2.1 routes still require manual archival until the target console explicitly shows coverage.
- Treat provider storage as a cache with region-specific terms and explicit retention and access controls. The Chinese page advertises 5 GB free platform storage and future CNY 0.15/GB/month overage, while the English page still describes free beta storage; both describe a 30-day recycle bin. Confirm live pricing and roles in the target account, verify restoration and deletion procedures, and do not confuse a provider recycle bin with the campaign archive.
- When using automatic OSS transfer, keep the workspace in the object path, review transfer logs and retries, and confirm the object in OSS before releasing platform storage. The transfer configuration is global across workspaces, while the Asset Center view is workspace-scoped; a successful provider-side transfer is not a substitute for campaign-level access, retention, and rollback checks.

### ViduQ3 Fast Reference-To-Image

- Use `vidu/viduq3-fast_reference2image` as a candidate when a concept needs many product, scene, or style references at lower cost. Alibaba Cloud documents text-to-image, image editing, and reference-image generation with up to 14 references, 1K/2K/4K output, and one PNG result per task.
- Assign references by role and remove conflicts before upload. A 14-image allowance does not mean that 14 equally weighted references improve product identity.
- The current API guide is limited to the China (Beijing) region and requires model activation. Verify region, service access, pricing, and watermark settings before choosing it for a production batch.
- Benchmark against the real SKU and a smaller-reference baseline. Treat product labels and embedded text as draft until deterministic compositing and QA are complete.

### Vidu Image Pro And Lite Reference-To-Image

- Alibaba Cloud's August 24 China (Beijing) release adds `vidu/vidu-image-pro_reference2image` and `vidu/vidu-image-lite_reference2image`. Both accept text or up to 14 reference images for text-to-image, reference-to-image, and editing, and the current API guide lists one PNG output at 1K, 2K, or 4K.
- Treat the pair as a benchmark route for reference-heavy ecommerce posters, information cards, and bilingual display-type concepts. The official description highlights Chinese/English text plus UI/chart detail, but this is not proof that packaging, prices, ingredients, claims, warnings, barcodes, or legal copy are accurate; rebuild critical copy from verified source data.
- Use Lite as the cost-sensitive batch candidate and include Pro as the quality-ceiling comparison rather than assuming the model names establish product-fidelity performance. The published Beijing list price is time-specific and materially different: Lite is CNY 0.3125/0.34375/0.40625 per 1K/2K/4K image, while Pro is CNY 1.6875/3.1875/5.125. Re-check the live console and run a representative-SKU A/B before selecting either route.
- Assign every reference a role and start with the smallest sufficient set. The API accepts PNG, JPG, or WEBP inputs from 1:4 to 4:1, with all reference files totaling no more than 50 MB; a 14-image allowance does not make conflicting packaging, style, and layout references safe.
- The current route is asynchronous, limited to China (Beijing), requires model activation and a regional API key, and shares a five-task processing-concurrency pool across the Vidu reference-image family. Verify live access, price, quota, seed behavior, watermark setting, output size, and the 24-hour download-link window before a catalog batch.

### Kling V3 Image And Omni Sequence Route

- Use `kling/kling-v3-image-generation` as a China (Beijing) candidate for text-to-image or a single-reference concept when 1K/2K output and up to 9 independent variants are sufficient. Use `kling/kling-v3-omni-image-generation` when the task needs multiple references, 4K output, or a 2-9-image storyboard with narrative and visual continuity.
- Route coherent campaign sequences to Omni's `series` mode only after defining each frame's job and shared product anchors. The API distinguishes independent `single` outputs, which are only style-similar, from `series` outputs intended to preserve scene and narrative continuity; neither mode guarantees exact packaging or SKU consistency.
- The current operational API overview limits the standard model's reference-image route to one input, while the broader lifecycle description advertises up to 10 references. For production, follow the live API/console contract and use Omni for multi-reference work; the total of Omni reference images plus saved subject IDs must not exceed 10.
- Both routes are asynchronous and require Beijing-region activation. Verify account access, reference count, aspect ratio, resolution, watermark setting, price, and the shared Kling image/video concurrency pool before a batch, then compare every logo, label, colorway, included item, and frame against the real product source.

### Wan 3.0 Approved-Still-To-Video Handoff

- Treat `wan3.0-video` as a candidate for turning an approved ecommerce still, first/last-frame pair, or product reference into motion. Alibaba Cloud's current lifecycle page lists it in China (Beijing) as an all-in-one text-to-video, image-to-video, and reference-to-video model with output up to 30 seconds.
- Do not treat the 30-second allowance as a reason to skip shot-level control. For packaging-critical work, start from clean approved product views, prototype short shots first, and inspect logo, label, color, shape, included items, camera continuity, and every frame that carries a claim before assembly.
- Verify the live console, region, API route, resolution, reference limits, price, watermark, and audio behavior before committing a production job. The lifecycle listing can precede full synchronization across overview and API pages.

### PixVerse V6 R2V Omni Mixed-Reference Handoff

- Treat `pixverse/pixverse-v6-r2v-omni` as a guarded China-mainland candidate when an approved ecommerce still must be combined with motion or scene cues from reference video. Alibaba Cloud's August 13 lifecycle entry says the route accepts mixed image and video references and fuses multiple subjects with motion information across multiple resolutions and aspect ratios.
- Assign each still or clip one role: product identity, hand interaction, camera move, environment, or performance cue. Never let a motion reference replace verified packaging geometry, color, label, included items, or real product behavior.
- Keep this route experimental until its dedicated API and pricing documentation is synchronized. Verify access, input counts and durations, output length, resolution, audio, watermark, price, and region before spending on a production task.

### Qwen Image 2.0 Pro And Z-Image Turbo

- Use `qwen-image-2.0-pro` when negative prompts or up to 6 variants per request are more useful than Wan's sequential set workflow. Its documented maximum is 2048 x 2048 for generation and editing.
- Pin `qwen-image-2.0-pro-2026-06-22` when a production campaign needs repeatable model behavior. Alibaba's June 25 release note says this snapshot improves text rendering, supports instructions up to 1k tokens, and improves photorealistic detail and semantic adherence over the April 22 snapshot.
- Before moving a catalog from the rolling `qwen-image-2.0-pro` alias to the pinned snapshot, regression-test real packaging, Chinese/English display text, material texture, and local edits on representative SKUs. Better text rendering does not make labels, claims, prices, or legal copy final.
- Use `z-image-turbo` only for fast, low-cost generation such as early product-photo concepts; the official capability table does not support editing.
- Do not choose a fast generation-only model for a workflow that depends on local repair or repeated identity-preserving edits.

## Shopify Native Media Editing (Checked 2026-08-10)

- Use Shopify's built-in AI media generation for quick background, lighting, or scene variations inside the merchant workflow, not as the only high-resolution production master.
- The current help guide says generated edits default to about 1 megapixel: larger inputs are scaled down and smaller inputs are scaled up. Re-check final pixel dimensions and product detail before storefront use, especially when zoom or packaging text matters.
- The editor produces one AI-generated scene at a time. Save promising variants before closing because unused scenes can be discarded.
- Modified images keep the original format; save transparent-background outputs as PNG. Shopify applies a non-removable invisible watermark to generated images, although the guide says it does not restrict commercial use.
- Keep the original product photo and an editable master outside the generated scene. Composite exact packaging, labels, prices, and legal copy deterministically when the native edit cannot preserve them.

## Canva Magic Layers And Automation Handoff (Checked 2026-11-25)

- Canva says Magic Layers is now available to all users inside ChatGPT and Gemini through the Canva connection. It can turn a flat AI-generated image into a Canva design with live-editable text and separately selectable objects, then support repositioning, background repair, translation, resizing, and team handoff.
- Canva's November 23 release also exposes image generation, background removal, Magic Layers, resizing, export, and template Autofill through its current MCP/API surface, with service-account support for higher-volume workflows. Treat this as an editable production route, not evidence that an automated output is product-accurate or publishable.
- Use it after concept approval to recover an editable campaign master, localize copy, and adapt ratios without regenerating the entire product scene. Keep the original SKU photo and verified copy beside the layered file.
- Layer extraction is an editing aid, not a fidelity guarantee. Inspect masks, regenerated gaps, product edges, logos, packaging text, color, and legal copy before export; rebuild critical product and claim layers from verified sources when decomposition is imperfect.
- For template Autofill, bind fields to a locked SKU-and-copy manifest, render a small representative set first, and inspect overflow, font substitution, image crop, variant mapping, offer dates, and metadata on the exported derivative before allowing a batch to publish.

## Canva Craft Multi-Reference Design Route (Checked 2026-12-04)

- Use Canva Craft as a candidate when one composition must combine a real product, person, sketch or layout, and palette or texture references. Canva now documents up to 12 reference images per prompt in Dream Lab and its public API, with global availability.
- Assign every reference one explicit role before upload and keep the strongest exact-SKU photo first in the product-identity hierarchy. Start with the smallest sufficient set; a 12-image allowance can also merge incompatible variants, packaging, props, people, or style cues.
- Canva describes a plan-first route that resolves layout, hierarchy, text, source elements, and whether each part is kept, edited, or removed before rendering. Use that structure for poster, ad, and social variants, but treat the claimed exact-product retention and unchanged regions as vendor-described behavior until a representative SKU passes packaging, logo, text, color, geometry, and local-edit regression.
- Use Magic Layers after the direction is accepted so text and elements can be corrected or repositioned. Archive the source references and their roles beside the layered master, replace critical product/copy layers with canonical assets when needed, and run final-file QA; editability is not evidence of product truth or publish readiness.

## Canva Cora Whole-Project Campaign Route (Checked 2026-12-13)

- Use Cora as a candidate campaign orchestrator when one approved brief must become a linked set of editable Canva artifacts such as a strategy board, presentation, social posts, email, website, or other channel variants. Canva's December 8 announcement says Cora works directly in Canva Design Format, can combine multiple formats in one design, use Brand Kit and connected-app context, ask for input during the job, and continue working in the background.
- Start from a locked campaign map rather than an open-ended request. Give every deliverable a channel, audience, SKU or variant, asset role, dimensions, approved copy/claims, rights-cleared source files, disclosure needs, approver, and export target. Keep canonical product photography and copy outside the generated project and link them to every relevant page or asset.
- Treat automatic brand application and editable output as workflow conveniences, not approval. Review any Brand Kit created from a website, PDF, or prior design against the authoritative brand source; inspect every product, logo, label, price, offer, claim, crop, font, color, disclosure, and link in every format before export.
- Connected Slack, Gmail, Zoom, or other work context can contain stale drafts, private discussion, or unapproved claims. Record which sources were made available, use the narrowest sufficient access, and preserve source-to-output lineage rather than treating retrieved context as permission or fact.
- Record the account, workspace, Cora tier, input brief version, Brand Kit version, connected sources, checkpoints, generated project URL or ID, export hashes, and reviewer decisions. Background completion is not publication; reopen the finished project, compare the actual artifact set with the requested map, and approve each final file separately. Verify live plan availability because Canva describes a rollout across Free and Pro while its launch summary also references Business access.

## Canva Dream Lab Multi-Model Comparison Route (Checked 2026-12-17)

- Use Dream Lab as a controlled model-comparison surface when one approved keyframe or product concept needs to be tried across several image routes without repeated export and re-upload. Canva's December 16 launch says the new Dream Lab combines more than 15 image, video, and audio models, can compare takes side by side, saves every take and its settings, and opens selected results in Canva for editing and publication.
- Record the Canva workspace, selected provider and displayed model name, take ID, prompt, references and their roles, exposed settings, output hash, credits or plan, and test role for every candidate. The aggregator's picker is not a promise of the provider's newest route: its launch list includes mixed model generations, and Canva says controls such as reference count, quality, resolution, aspect ratio, style, and length vary by selected model.
- Treat Canva's "up to 16 reference images" as a Dream Lab workflow ceiling, not a universal per-model contract. Use the smallest sufficient exact-SKU and rights-cleared set, verify the live controls for the chosen route, and compare candidates on the same locked brief for product geometry, packaging text, color, local-edit drift, crop, cost, and latency before selecting a parent.
- Recipes for unboxing, virtual try-on, brand mockups, and similar formats preserve a prompt, model, and settings as a starting point. Version the recipe, replace example inputs with canonical product sources, and rerun product, claim, rights, disclosure, and final-file QA; a saved take, recipe, local background edit, or Magic Layers handoff is not approval.

## Recraft V4 Styles Routing (Checked 2026-08-28)

- Use Recraft V4 Styles as a candidate when a campaign needs repeatable art direction across many different compositions. The current API documentation supports one to ten style-reference images and dedicated raster/vector, standard/Pro routes; a saved `style_id` or references attached directly to a generation can carry the style into later requests.
- Choose `precise` when rendering technique, palette, composition, and lighting should stay tightly aligned; choose `flexible` when the campaign needs more variation around the same mood. Start with one clean, rights-cleared reference, then add similar references to sharpen the match or deliberately diverse references to widen its range.
- Keep style consistency separate from product identity. A style reference may govern lighting, texture, color, and composition, but the real SKU photos still govern package shape, logo, label, colorway, included items, and claims. Benchmark both locks together before scaling a catalog batch.
- Record the resolved `style_id`, compatible model, match mode, reference files, and rights status in the campaign manifest. The API rejects simultaneous `style_id` and inline style references, and a custom style must be reused with a compatible model.

## Recraft Saved Product Assets (Checked 2026-12-04)

- Use Recraft Studio's Asset Library as a candidate identity input for a recurring product or character across a series. A saved Product or Character can contain up to 10 images plus a description of up to 300 characters, can be called by name in Create or Chat, and can be combined with other saved assets in one prompt.
- Build one saved product asset from one exact SKU or a deliberately documented compatible variant family. Use real front, back, side, closure, material, and detail views; keep the description factual and exclude invented claims, offers, certifications, ingredients, or features. Record the asset name, source-file hashes, SKU/variant scope, description version, and approver.
- Verify the selected model before production. Recraft says assets work with its default Create/Chat model and other models that edit images, while Styles and some models do not use them. A visible asset attachment is therefore not proof that the chosen route honored it.
- Treat the saved asset as a reusable reference bundle, not an approved digital twin. Compare every output with the canonical product sources for geometry, logo, label, colorway, material, included items, and packaging text, and rebuild or version the asset when the physical SKU or packaging changes.

## Recraft V4.1 Flash V2 Draft-To-Refine Route (Checked 2026-11-20)

- Use Recraft V4.1 Flash V2 as a candidate for high-volume composition, mood, prop, packaging-headline, and product-shot exploration when iteration speed matters. Recraft says V2 replaces the first Flash model in its picker, improves image text, fine-detail retention, and photographic realism, and keeps the same per-image price. Treat the advertised 1.1-second generation time and quality gains as vendor claims to benchmark in the real account.
- Pin the API model ID `recraftv4_1_flash_v2`; do not assume a saved API job using the original Flash identifier is automatically upgraded just because Studio replaces the picker entry. Run a representative-SKU comparison for packaging text, logo, small details, product material, scene realism, latency, price, and output dimensions before migrating a catalog batch.
- When a direction is approved, use the Studio `Refine` handoff to Recraft V4.1 Pro at 2048 x 2048 instead of regenerating the brief from scratch. Choose Subtle when noise and contrast cleanup should stay close to the draft, or Moderate when small details can be rebuilt more actively. Treat the claimed composition and lighting preservation as vendor-described behavior and compare the refined derivative with the approved draft.
- Recraft Studio's November 18 Font Library can attach a searched or uploaded typeface to Create or Edit requests. Use it for short display-type concepts such as a name, headline, or slogan; archive the font file or exact family, license, literal copy, and output. The library guides generated lettering but does not make spelling, glyph shape, kerning, line breaks, packaging copy, or legal text deterministic, and it is a Studio feature rather than a documented Flash V2 API parameter.
- Do not use Flash speed, the vendor's exact-count examples, or Refine as proof of SKU fidelity. Benchmark a real representative product for package geometry, logo, label, colorway, included items, display text, edge detail, and edit drift; composite packaging and regulated copy from verified source data.
- Recraft's published latency comparison is its own September 21 test under default settings and selected providers. Record actual end-to-end latency, queueing, download time, output size, and cost in the production environment before routing a catalog workload.

## Adobe Photoshop Protected Local Editing (Checked 2026-08-28)

- Use Photoshop's Firefly Image 5 `Instruct Edit with Masks` as a candidate for narrow production repairs when approved faces, logos, or brand assets outside the change region must remain untouched. Keep those verified elements unmasked, describe one precise change, and preserve the result as a separate generative layer.
- Use Markup when text alone is ambiguous: point to the exact recolor, move, addition, or removal with a region, arrow, or rough shape. This is especially useful for background and prop repair around a locked product.
- Treat protected-area behavior as an editing control, not proof of SKU fidelity. Compare the final derivative with the original packshot at pixel level around mask edges, packaging text, logo, color, and product geometry; retain the original and layered master for rollback.
- Verify the live Photoshop surface and entitlement before committing a production job. Adobe labels the AI Assisted Editor as beta and Firefly Image 5 as Preview in the August 27 announcement, so availability and behavior can change.

## Adobe Firefly Controlled Finishing (Checked 2026-11-22)

- Use Firefly `Edit text` only as a guarded display-copy repair on a flattened concept. Adobe currently supports clear horizontal Latin text, edits one detected line at a time, centers the replacement inside a fixed bounding box, and recommends replacement copy of similar length. Treat the matched font/style and minimally changed composition as generated output to inspect, not as deterministic typesetting; rebuild packaging, price, claim, legal, non-Latin, rotated, 3D, or overlapping text from verified editable copy.
- Download each accepted text derivative immediately and link it to the parent file. Adobe says an undownloaded edit is not added to Firefly Generation history. Compare the product, logo, surrounding pixels, spelling, glyphs, spacing, alignment, line breaks, and crop against the approved master before export.
- Use `Relight` as a candidate for matching real product photos to a campaign lighting system without reshooting. It supports up to three independently controlled point or directional lights plus an original-lighting control. Preserve the original packshot, log every light's type, color, intensity, position/direction, spread/angle, and retained-original-light setting, then recheck packaging color, reflective material, shadows, label legibility, edges, and any transparency after applying the generated result.
- Treat `Edit object > Rotate object` as a beta concept and secondary-angle aid, never as evidence of an unseen product side, included accessory, condition, defect, packaging panel, or unique-item truth. It works best on one non-overlapping object, may fail to detect objects, is desktop-only, cannot rotate a background, and limits rotation and tilt to 90 degrees. Accept a new angle for production only when it is reconciled with real multi-angle photography, an approved 3D/digital-twin source, or the physical sample.
- Keep these controls in the finishing stage after SKU identity and copy approval. A familiar editing UI, preserved-looking composition, or controllable light/angle does not eliminate generation drift; retain the canonical source and run product, text, claim, color, geometry, crop, and metadata QA on every derivative.

## Google Gemini Image Routing (Checked 2026-12-10)

Use the exact model route instead of treating every Nano Banana workflow as equivalent. These are official capability limits, not guarantees that generated packaging, labels, or claims are accurate.

### Nano Banana 3 Precision-Edit And Layered-Master Route

- Use `gemini-nano-banana-3` as the first benchmark when a catalog or campaign workflow needs an editable master rather than only a flattened render. The GA route supports generation, multi-turn editing, up to 14 recommended image references, binary-mask editing, native RGBA cutouts, raster layer decomposition, editable layered SVG output, and direct upsampling. Keep the real SKU packshot and verified copy above model output in the identity hierarchy; vendor claims about product consistency and crisp packaging text are benchmark hypotheses, not approval.
- Choose the output contract deliberately. Normal generation supports 1K, 2K, 4K, and 8K presets; API/SDK requests can also use custom dimensions from roughly 512 x 512 through 2048 x 2048 with aspect ratios from 1:8 through 8:1. Omitting `imageSize` defaults to a 1K ceiling, while Google recommends 2K for dense text or fine texture. Save the requested and returned dimensions and inspect actual pixels, crop, packaging, material, and text before treating an upscale as new source detail.
- Use binary masks for tightly bounded product retouching only at 2K or below. The opaque base image and lossless black/white PNG mask must have identical oriented dimensions; output stays at the exact base-image dimensions. Masking strongly preserves unmasked areas but is not pixel-for-pixel identity, uses a soft boundary blend, and does not update shadows outside the mask unless they are included. Compare protected packaging, logo, color, fine edges, and the mask transition against the canonical source.
- Route clean cutouts to native RGBA PNG and photo composites to raster layer decomposition. A decomposed scene normally returns one inpainted opaque background plus 3-6 aligned transparent foreground layers, each billed as a separate image. Inspect alpha edges on light and dark backgrounds, regenerated gaps, alignment, z-order, contact shadows, and semi-transparent glass, smoke, water, fur, or fine appendages; Google explicitly says transparent output is not a pixel-exact segmentation or physically accurate relighting result.
- Use `SVG_LAYERING` for posters, ad banners, slides, and localization masters that benefit from live text and named layers. The result includes a self-contained layered SVG plus a flattened PNG preview, but embedded raster layers are capped at 2K even when the preview is requested at 4K or 8K. Replace packaging, prices, claims, ingredients, warnings, barcodes, certifications, and legal copy with canonical editable assets and compare the SVG render with the approved flat master before export.
- Plan for the serving contract. Nano Banana 3 is GA only on the `global` endpoint; regional and multi-region endpoints return 404, and data residency plus CMEK are not supported at launch. Full 8K RGBA files can reach roughly 80-155 MB and time out in unary calls, so send large or multi-layer outputs directly to Cloud Storage or use a stored background Interactions API job. Keep every multi-turn session on Nano Banana 3 and preserve returned thought signatures because its history is not cross-model compatible.
- Every generated or edited output carries SynthID and C2PA Content Credentials. Preserve and read back the final delivery file, but keep platform-specific disclosure and Merchant Center IPTC decisions separate; provenance does not prove SKU truth, rights, claim support, or approval.
- Treat Gemini app custom styles as a reusable **style lock**, not a product lock or an API contract. The redesigned app can build and save a style from a few reference images plus favorite colors and fonts, invoke it by `@style` or `@brand`, and share it with collaborators; the same surface can generate up to four candidates at once, or up to ten for Google AI Pro and Ultra subscribers. Archive the style name/version, reference files and rights, literal color/font choices, owner/share scope, entitlement, prompt, and accepted output. Use the parallel candidates to compare deliberately different layouts or angles, then reject any sibling that drifts in SKU, packaging, copy, category proof, or crop; a saved or shared style is not approval and the app behavior should not be assumed available through `gemini-nano-banana-3` API parameters.

### Nano Banana 2.1 And Pro

- Use `gemini-nano-banana-2.1` as the primary high-efficiency route for new ecommerce generation and conversational editing that needs multiple product/style references, multi-turn consistency, display-text exploration, 1K-4K output, or a speed/quality balance. Google positions it as the successor to `gemini-3.1-flash-image`, not as a replacement for the heavier Pro route.
- The October update specifically fixes tiling artifacts on 1:4, 4:1, 1:8, and 8:1 output at 2K and 4K and improves visual quality, realism, prompt adherence, text, and infographic layout. Use it as the first benchmark for wide store banners, shelf strips, and long detail modules, then inspect repeated texture, seams, edge continuity, crop safety, legibility, and the exact delivery pixels rather than treating the fix as a blanket guarantee.
- The model accepts up to 10 high-fidelity object references plus up to 4 character references within the 14-image limit. Assign each reference a role, keep the real SKU packshot first in the identity hierarchy, and start with the smallest sufficient set; the published allowance does not guarantee packaging, logo, or colorway fidelity.
- `gemini-nano-banana-2.1` can use Google Web Search and Image Search together, with retrieved web images passed as visual context. Use this as a research-grounded route for current category, ingredient, location, or scene context; do not let search results replace the real SKU as the product-identity source or silently import a competitor's packaging, logo, protected design, or unlicensed person.
- Preserve the returned citations and attribution metadata and display Google's required search suggestions in any user-facing grounded result. Google's current guide says real-world images of people from web search are not supported in this image-generation route, so supply properly authorized person references directly when a human likeness matters.
- Use `gemini-3-pro-image` for the most complex professional assets when brand consistency, localization, search grounding, and precise creative control matter more than speed. It supports up to 6 object references, 5 character references, and 3 style references within the 14-image limit.
- Assign every reference a role before generation. More references can improve coverage, but irrelevant or conflicting references can weaken the product lock.
- Treat model-rendered marketing text as a layout draft until spelling, claims, prices, and legal copy are verified and composited deterministically.

### Nano Banana 2 Lite And Previous Routes

- Use `gemini-3.1-flash-lite-image` for low-cost, high-volume ideation and simple single-step variations. Although the guide lists up to 14 high-fidelity object references and the model card describes fast local edits, Google's updated image-generation guide explicitly says Lite is **not optimized for multiple reference inputs or multi-turn sequential editing**. Route reference-heavy product locks and chained repair to Flash Image or a benchmarked alternative; do not treat a supported input count as recommended production behavior.
- Lite only outputs 1K, has no separate character- or style-reference allocation in the official 14-reference table, and does not support Google Search grounding. Benchmark identity drift on representative SKUs and upscale or composite into the exact delivery master rather than treating 1K output as final.
- Treat `gemini-3.1-flash-image` as the previous high-efficiency workhorse. Keep it only when a tested production workflow needs continuity or its 0.5K draft output; route new projects to Nano Banana 2.1 and run a representative-SKU regression before migrating an established catalog pipeline.
- Treat `gemini-2.5-flash-image` as a legacy 1024 px route. Google recommends moving workloads to the Nano Banana 2 family.
- Do not start or continue Gemini API production on Imagen. Google's image-generation guide, last updated September 23, now states that Imagen models are shut down and no longer available through the Gemini API; route generation and editing to the Nano Banana family and regression-test real SKUs before switching.
- All Nano Banana outputs include a SynthID watermark; do not promise a watermark-free master without checking the actual delivery route and platform requirements.

### Video-To-Cover Handoff

- `gemini-3.1-flash-image` can use a video as context to generate a thumbnail, poster, or summary image. Use this when a short-video or livestream cover should reflect the actual footage rather than a disconnected prompt.
- Still compare the generated cover against the real SKU, on-screen claims, featured people, and footage. Video context reduces creative drift but does not make product details or claims automatically final.

## Picell-Inspired Workflow

Borrow this sequence from product-image platforms:

1. Upload or identify product references.
2. Parse product/category/platform requirements.
3. Generate a visual blueprint before image generation.
4. Choose a template/style direction.
5. Generate.
6. Inspect and iterate.
7. Export in platform-ready ratios.

Key lesson: separate "demand understanding" from "image generation".

## Nano Banana-Inspired Workflow

Borrow these capability assumptions when a Nano Banana-like model/tool is available:

1. Identity lock: use reference images to preserve product/person/object consistency.
2. Multi-image composition: combine product with scene/style/layout references.
3. Precise edit: modify background, props, text space, or lighting without replacing product.
4. Style transfer: change visual style while retaining the product.
5. Ratio and resize: generate alternate crops after a good master image.
6. Upscale: create higher-resolution export for listing use.

Use this as a workflow pattern even if the actual tool is GPT Image 2 or another image model.

## Tool Selection Heuristics

- Use GPT Image 2 when the user explicitly asks for it or when local Codex image generation is available.
- Use a Nano Banana-like workflow when identity consistency, editing, multi-reference composition, resizing, or upscaling is central.
- Use deterministic post-production tools when text must be exact, dimensions must be exact, or product photos must remain pixel-faithful.
- Use manual compositing after image generation when legal labels, barcodes, QR codes, precise specs, or final ad copy must be accurate.

## Failure Modes

- Product logo changes: strengthen identity lock or composite original packshot.
- Tiny text gibberish: reserve text area and add text later.
- Style overwhelms product: reduce style reference priority and increase product scale.
- Set looks repetitive: rotate style territory and purpose per image.
- Image looks fake: add real product photo reference and ask for product photography realism.
- Platform crop breaks layout: regenerate from approved master ratio or extend background.
