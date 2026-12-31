# Production Loop

Use this to turn repeated image work into a growing ecommerce visual knowledge base.

## Project Lifecycle

### 1. Intake Record

Capture:
- Product/category.
- Brand and packaging facts.
- Platform/use.
- Target audience.
- Required image count and ratios.
- User preferences and disliked styles.
- Source image paths.

### 2. Reference Study

Do:
- Search or inspect references when current style matters.
- Extract reusable patterns.
- Separate market pattern from copyable design.
- Note source and date in `source-log.md` when the reference meaningfully changes the skill.

### 2A. Placement And Market Gate

Classify every deliverable before choosing a style:
- Marketplace PDP/listing image.
- Paid or organic social creative.
- Short-video or livestream cover.
- In-video or in-livestream visual.
- Storefront, banner, or independent-site module.

Record the exact market or seller region when platform rules differ. Do not transfer a high-conversion ad style directly into a strict listing slot. A platform may allow bold text and generated scenes in promotional creative while requiring a plain physical product photo for the PDP main image.

### 2B. Brand System And Scale Gate

Before a high-volume AI batch or cross-channel campaign, define a small approved brand system rather than letting each prompt rediscover the look:

- Lock the canonical product photos, logo files, color values, typefaces, copy tone, product-to-frame range, lighting and material treatment, prop boundaries, and channel-specific exceptions.
- Create approved templates for repeated roles such as listing hero, proof card, lifestyle scene, social cover, and promotion; connect each template to the exact SKU/copy manifest and shared asset library.
- Render a deliberately mixed representative batch across products, variants, placements, and aspect ratios. Review product truth and brand distinctiveness together, then freeze the approved template/style version before scaling.
- Audit live derivatives for generic AI sameness as well as ordinary drift. Human or handcrafted cues are not permission to invent a maker, process, provenance, or imperfection; use real source material and test the direction against a cleaner control.

Canva's December 2026 Canva/Harris Poll study is directional evidence for this gate: its 2,827-person, seven-market survey reports strong consumer sensitivity to visual consistency, overly AI-generated content, and handcrafted/human presentation. It is not platform- or category-specific conversion proof, so use the findings to justify governance and A/B testing rather than a universal aesthetic rule.

### 3. Image Map

Build before generation:

```text
Image 01: role, ratio, style, product preservation, core copy.
Image 02: role, ratio, style, proof point, core copy.
Image 03: role, ratio, style, scene/use, core copy.
```

For batches of 6+ images, use an experiment matrix before prompting:
- Role: main image, detail first screen, proof, scene, trust, variant, promo, cover.
- Style territory: no adjacent images should share the same composition, background, prop system, headline rhythm, and color story.
- Product lock: choose the strongest source photo for brand/packaging identity, then add secondary references only for shape, back label, variants, or scene cues.
- Copy plan: one headline, one subhead, up to three labels; make each image own a different selling angle.
- Fatigue check: flag repeated wood tables, warm side light, sticker badges, macro piles, or identical claims before generation.
- QA cadence: inspect every 1-3 generations; repair drift before continuing the batch.

### 3A. Claim Confidence

Assign every claim a confidence level before it appears in a prompt or final note:
- Source-visible: directly visible in supplied product images.
- User-provided: explicitly provided by the user.
- Verified external: confirmed from a current source and logged when needed.
- Inferred: reasonable visual/category inference; mark as draft-only.
- Speculative: do not use unless the user approves or evidence is found.

Never treat AI-generated labels, barcodes, nutrition tables, certifications, rankings, medical/health benefits, origin, factory-direct wording, or price/discount text as verified.

### 3B. Demonstration Physics And Timing Gate

For AI-assisted images, covers, and image-to-video that show a product working, verify the mechanism as well as the depicted result. Use the PDP and real SKU to record the input material, product configuration, required parts or hardware, hand position or operating method, effort or resistance, number of steps, contact or curing time, supported conditions, and realistic output range. A correct packshot does not make an impossible demonstration compliant.

Reject instant, fictional, or exaggerated effects and demonstrations that hide necessary setup, charging, curing, waiting, or manual action. Do not use jump cuts, prop swaps, scale changes, impossible blade or part geometry, one-wipe transformations, synthetic ice/fog/glow, animated static patterns, or small disclaimers to create a stronger overall impression than the product evidence supports. When a claim boundary is unclear, remove the effect until it is verified. Preserve these conditions in the storyboard and final QA so later motion generation or platform automation cannot silently strengthen the claim.

### 3C. Platform Badge And Packaging Authorization Gate

Before adding a platform badge, trust mark, certification, or program logo to a main image, livestream cover, detail module, package, or shipping material:

- Record the issuing platform, exact authorized mark file, covered seller/store, SKU or category, channel, order scope, start date, expiry or removal condition, and required size/color/material/placement rules.
- Keep the issued artwork as a protected deterministic layer. Do not regenerate, redraw, recolor, distort, split, obscure, or let an image model imitate it.
- Separate what the mark actually means from nearby copy. Reject language that turns eligibility or service status into an unsupported product-quality, safety, freshness, efficacy, testing, or platform-guarantee claim.
- Recheck authorization at export and campaign refresh. If eligibility ends, remove the mark from reusable templates, scheduled creative, listing images, livestream assets, and unsent packaging; preserve the approval and removal record.

### 3D. Unique-Item Condition Evidence Gate

For secondhand, repaired, open-box, damaged-stock, collectible, and other condition-specific inventory, build the image map from the exact sellable unit rather than from a reusable model-level packshot:

- Assign a unique inventory or listing ID and capture dated front, back, side, serial or identity detail where permitted, packaging, included accessories, and every material defect or wear area.
- Keep grade, defects, function, warranty, repair history, packaging, accessories, title, detail copy, video, livestream presentation, and fulfillment record aligned to that unit. A cleaner item of the same model is not evidence for the listed unit.
- Keep evidence photos ungenerated and materially unretouched. Cosmetic cleanup may normalize exposure or crop only when it does not hide scratches, oxidation, discoloration, paint loss, deformation, repair traces, missing parts, or scale.
- Archive the approved evidence set with the listing ID and prevent reuse after the unit sells or the condition changes. If an AI lifestyle or promotional derivative is allowed, label it as a separate derivative and never use it to prove condition, authenticity, included items, or inspection findings.

### 3E. Regulated Industrial Product Sales-Page Gate

For a product sold online in China, check the current `网络销售重点工业产品清单` before prompt writing or page layout. If the exact SKU is in scope:

- Record the product name, producer name and address, model/specification, executed standard number, necessary warnings, platform leaf category, and whether the qualification route is production license, CCC, or mandatory-standard inspection report.
- Preserve the source document, document number, covered model/configuration, issuing body, validity state, inspection basis/result where applicable, verification link, and named approver in the SKU manifest. Do not let a family-level document silently cover an unlisted voltage, size, material, factory, or variant.
- Keep structured fields and platform verification links canonical. Use real captures or deterministic editable text for any supporting image module; never ask an image model to recreate a certificate, report, warning, producer address, or official number from memory or visual resemblance.
- Compare title, attributes, visible image text, physical label, document scope, links, claims, and fulfillment SKU before release. Treat a certificate/report change, model change, recall, expiry, or list/category update as a re-approval trigger for every affected listing and derivative.
- Do not convert this disclosure duty into a universal crowded-main-image template. Route mandatory information to the platform's actual fields and detail-page evidence, then apply separate category-specific main-image slots where they exist.

### 3F. Packaging And Formula Changes

For TikTok Shop Philippines, review each affected SKU before refreshing its listing:

1. Confirm the version being shipped against stock and dated photos of the old and current packaging. If both versions are in stock, resolve which version buyers will receive before approving the images. Route a different product or variant to a new SKU or listing.
2. Replace outdated sales images. Build the comparison from verified photos with editable labels for the previous and current versions. For a formula change with identical packaging, identify the confirmed difference using the two label records. Keep the description consistent with the comparison.
3. Preview each selectable SKU on mobile. Check that the current version is clear, the comparison reads as a change rather than a two-pack, and the description matches the physical product. Save the approved photos and listing screenshots. Recheck reused covers and ads for stale packaging.

### 4. Generation Notes

For each generated image, record:
- Prompt summary.
- Reference images used.
- Model/tool used.
- Output path.
- What worked.
- What failed.
- Whether text is final or needs compositing.
- Claim confidence notes.
- Recommended use: main image, detail module, livestream cover, carousel, ad test, or experiment only.

### 4A. Editable-Master Handoff

When the tool supports structured or layered output, preserve a reusable campaign master instead of keeping only a flattened AI image:

- Keep the verified product photo or product lock separate from generated background, lighting, props, text, badges, and legal copy.
- Keep headlines, prices, claims, specifications, and logos as editable objects so they can be corrected or localized without regenerating the product.
- Export platform-ready raster files from the approved master, but archive the layered source, source product photos, font information, and copy version together.
- Nano Banana 3 can now produce a native RGBA cutout, a raster stack with one inpainted background plus multiple aligned transparent foreground layers, or a self-contained layered SVG with live text and embedded raster layers. Choose the deliverable before generation, archive every returned layer and its order, and rebuild the verified product, logo, price, claim, specification, and legal copy from canonical assets. Inspect alpha edges, regenerated occluded areas, z-order, layer alignment, text, and the final flattened derivative; layer separation is an editable handoff, not proof that product pixels or hidden content are accurate.
- Canva now says Magic Layers is available to all users through its ChatGPT and Gemini connections and can convert a flat AI image into live text and selectable objects. Use it as an editable-master handoff when available, but inspect layer boundaries, background regeneration, product edges, packaging, and copy; availability does not make the decomposed result accurate or listing-ready.
- Canva's current MCP/API route can also generate images, remove backgrounds, convert a flat result into Magic Layers, resize, export, and Autofill templates, with service accounts for higher-volume workflows. Lock every Autofill field to the approved SKU/copy manifest, render a representative batch before scaling, and require human review plus final-file readback for product identity, variant mapping, text overflow, crop, offer dates, rights, disclosure, and metadata. An editable result or successful API call is not publish approval.
- Seedream 5.5's current API can split one image into a background plus as many as 99 layers and return rich-text OCR for regular text layers. Use it as another editable-master candidate, but reconcile every returned layer against the flat source, inspect masks, gaps, z-order, transparency, OCR characters, and font substitution, and replace product, logo, price, claim, and legal-copy layers with canonical assets before export.

### 4A.1 Whole-Project Creative-Agent Gate

When an agent can turn one brief into a multi-format campaign project, govern the project graph rather than approving only its most polished page:

- Freeze a deliverable matrix before the run: channel, audience, SKU or variant, asset role, dimensions, approved copy and claims, source rights, disclosure, approver, and export target. Keep product identity and verified copy as canonical inputs outside the agent's project.
- Record every connected source and its permission scope. Brand kits, websites, PDFs, email, chat, meeting context, and older designs can guide the project, but they can also contain stale drafts or unapproved facts; trace material decisions back to an authoritative source.
- Add review checkpoints after the campaign map, first representative artifact, and cross-format adaptation. Approve the structure before the agent expands the set, and branch from approved masters instead of letting one unreviewed derivative become the source for every channel.
- After any background run, reconcile the actual project against the deliverable matrix and inspect every exported file for exact SKU, variant, product geometry, logo and packaging, price and offer dates, claims, rights, crop, text overflow, font/color, disclosure, links, metadata, and channel rules. A completed job, editable project, or automatically applied brand is not publish approval.

Canva Cora is a current example: it can build editable multi-format projects in Canva Design Format, use Brand Kit and connected-app context, ask for input, and continue in the background. Record the Canva workspace, Cora tier, brief and Brand Kit versions, connected sources, project identifier, checkpoints, export hashes, and reviewers; verify live plan availability before scheduling production.

### 4A.2 Multi-Model Comparison And Recipe Gate

When one creative surface can send the same concept through several providers, treat it as a benchmark harness rather than letting the most attractive first result choose the production model:

- Freeze one comparison brief with exact SKU, reference roles, output role and dimensions, protected product/copy regions, approved claims, rights, disclosure, and pass/fail checks. Give each candidate a named test role and keep generation, editing, and video routes separate.
- Record the surface, displayed provider/model name, take ID, prompt, references, exposed settings, output hash, credits, latency, and parent-child relationship. Recheck the selected provider's current documentation before production because an aggregator may expose an older model generation or a narrower control set than the direct route.
- Compare candidates against canonical product sources, not against each other. Score product geometry, packaging and text, color/material, reference adherence, local-edit drift, crop, output size, cost, and latency; keep the approved parent and rerun final-file QA after layers, resize, or export.
- Treat a saved recipe as versioned lineage, not a platform endorsement or reusable approval. Replace template inputs, verify the actual model-specific controls, and review every output when the recipe is adapted to another SKU, market, language, or channel.

Canva Dream Lab is a current example: its December 16 release places more than 15 image, video, and audio models in one picker, can compare takes side by side, saves each take and settings, and offers recipes that bundle prompt, model, and settings. Canva also says reference and output controls vary by chosen model, so its advertised up-to-16-reference workflow ceiling must not be copied into every route's contract.

Ideogram's December 18 unified v2 API is another current example: one broker key and common request/response conventions can reach Ideogram plus selected OpenAI and Google image routes, while the model remains explicit in the endpoint path and model-specific fields still differ. Pin the broker endpoint rather than `auto` for repeatable production, re-read the live v2 model guide instead of relying on an abbreviated launch table, and keep direct-provider model IDs and contracts separate. Use `dry_run=true` to validate and quote every distinct request before scaling, but do not treat a quote as a balance, rate-limit, safety, or final-charge check; reconcile completed usage and download expiring results into the campaign archive.

### 4B. Revision Lineage And Recipe Reuse

When a generation is close to approval, continue from that asset and its exact recipe instead of rebuilding the concept from a fresh prompt:

- Save the parent output, full prompt and negative prompt, model and version, reference files and their roles, aspect ratio, resolution, seed or other exposed settings, and the specific edit request. A prompt summary alone is not enough to reproduce a packaging-sensitive result.
- Change one deliberate variable per revision when diagnosing product drift, layout changes, or style changes. Link every child output to its parent so the approved product lock and the cause of regressions remain visible.
- For a prompt comparison on a route that exposes seeds, run both versions on the same small set of seeds (for example, four). Hold the model, prompt expansion setting, reference order, dimensions and quality fixed. Compare each pair for SKU accuracy, copy errors and crop safety. Record the pass count for each version before choosing a batch recipe.
- For a colorway edit, align the result with the approved parent and inspect the silhouette, product orientation, logo, label, hardware and background outside the intended change. Check the new color against the variant photo. Reject a shifted pose or altered packaging even when the overall composition looks similar.
- Separate creation from finalization. Record the approved generation before upscaling, cropping, format conversion, metadata insertion, or export, then run product, text, claim, and metadata QA on the final delivery derivative.
- Prefer tools that expose the recipe behind a selected image and can reuse it for a new generation. Recraft Studio's August 2026 interface surfaces the prompt, model, and settings through Modify, copies them through Reuse, and separates upscaling/export under Finalize. Treat this as a convenient implementation of the lineage rule, not a substitute for an external campaign manifest.

### 4B.1 Conversational Adobe Batch-Finishing Handoff

Adobe's September 2026 Gemini and Claude integrations add a guarded finishing route after the product identity and copy are approved:

- Use Adobe in Gemini to normalize lighting, color, and crop across a rights-cleared product-photo set, then derive storefront, website, and social-channel variants from the approved master. Do not ask the connector to invent missing pack views, labels, accessories, or SKU facts.
- Use the Adobe for Claude layer-based Express editor when a channel variant needs direct control over images, copy, colors, or fonts without regenerating the entire design. Keep the canonical packshot and approved copy version linked to every derivative.
- Firefly AI Assistant can now extract colors, guidelines, and logos from a brand-guideline PDF, generate against the saved brand, and suggest fixes after a brand check. The assistant and brand workflow are beta: review the extracted profile against the PDF, record its version and approver, and treat validation suggestions as advisory rather than brand, legal, or channel approval.
- For narrow Firefly finishing, route only clear horizontal Latin display copy of similar length through `Edit text`; rebuild packaging, claim, price, legal, non-Latin, rotated, or overlapping copy as deterministic editable type. Download accepted text edits immediately because Adobe says undownloaded results are not kept in Generation history.
- Use `Relight` only from the approved packshot, with a recorded recipe for up to three point/directional lights and retained original lighting. Use beta object rotation only for concepts or a secondary angle that can be reconciled with real multi-angle photography, an approved 3D/digital twin, or the physical sample; never use it to invent condition, defects, included items, hidden packaging panels, or unique-item evidence.
- Treat conversational orchestration as a production convenience, not an approval step. Record the Adobe surface, connected account, source assets, requested operations, output dimensions, and derivative lineage; then rerun product, text, claim, crop, color, and metadata QA on every exported channel file.
- Verify live setup, entitlement, compatibility, and availability before scheduling a batch. Adobe says both integrations began a global rollout on September 24, but compatibility and availability can vary.

### 4B.2 Provider Asset-Registry Handoff

When a generation provider exposes a reusable asset registry, link it to the campaign manifest instead of replacing the campaign archive with it:

- Record provider, workspace, asset ID, model, source SKU, prompt/parameter record, rights basis, approval state, and file hash. Reusing an ID is an input convenience, not evidence that the asset is correct or approved.
- Confirm that the output exists in the correct provider region and workspace before another job depends on it. Alibaba Cloud's official Chinese and English Asset Center pages currently describe different rollout states and model lists: the Chinese deployment is documented as open to all users with Qwen Image 3.0/3.0 Pro coverage, while the English page updated October 11 still describes an invite-only beta with a narrower list. Record region and documentation locale, and treat the live console as the final coverage check.
- Do not assume a newly released route is captured. The current Asset Center list does not name `qwen-image-2.1-pro` or `qwen-image-2.1-turbo`; for those routes, download the 24-hour result URL immediately, hash and archive the file, and retain the references, prompt, parameters, model, region, workspace, rights basis, and approval in the external manifest until live coverage is explicitly confirmed.
- Separate read/delete access from transfer administration. Alibaba's current Reader role can browse, inspect, and delete assets, while the Admin role additionally controls OSS transfer; grant the narrowest role that fits the operator and record who can release or permanently delete campaign assets.
- For automatic provider-to-object-storage transfer, include the workspace in the destination path, review failures and retries, and verify the destination object before releasing the provider copy. Alibaba's OSS transfer setting is global across workspaces even though Asset Center browsing is workspace-scoped.
- Keep the original product source, approved editable master, final delivery derivative, and disclosure/provenance metadata under the campaign's own retention policy. Platform storage is currently limited and may become billable above the advertised 5 GB free allowance; recycle-bin items remain stored for 30 days and are not the rollback plan.

### 4B.3 Batch-Cost Circuit Breaker

Before a large image-generation or editing run, make the cost behavior explicit:

- Record provider region, model ID, planned requests, outputs per request, retry ceiling, account quota, list price, and hard budget. Do not extrapolate a mainland price or free quota to an international deployment.
- In Alibaba Cloud regions where **Free Quota Only** is available, use it only for a deliberately interruptible trial. The service returns `403 AllocationQuota.FreeTierOnly` when the free quota is exhausted, and the current documentation says the switch cannot be disabled until that quota is fully consumed. Treat this as a planned stop state, not a transient request failure to retry.
- For production batches that must continue, keep the stop switch off, set a cost alert, and enforce the campaign's own spend and retry limits. Alibaba bills image generation by successfully generated image, while console usage and quota views can lag; reconcile the campaign manifest with the bill rather than relying on a live dashboard alone.
- Keep regional telemetry assumptions separate. The October 11 English usage page documents the console view for Singapore, while the Chinese console documentation describes workspace-level visual-model usage with delayed data and a 30-day window. Verify the target account's actual reporting surface before promising a real-time budget monitor.

### 4B.4 Multi-Output Submission And Partial-Failure Gate

Before using an image endpoint that can return several outputs in one request:

- Record the request ID, model/version, references and their order, prompt plus any provider-revised prompt, expected output count, output indexes, per-item status, generated-image usage, and accepted file hashes. An HTTP success can still contain withheld or failed items.
- Treat generation and editing as non-idempotent unless the provider explicitly documents otherwise. Disable automatic SDK retries, set a hard retry and spend ceiling, and never replay the whole request merely because one output failed; a replay can create duplicate assets and charges.
- Preserve successful outputs before deciding whether to retry failed indexes. Submit any retry as a new child request with its own lineage and approval, then compare it with the original batch instead of pretending it is the missing deterministic result.
- When streaming returns images in completion order, reconstruct the requested order from the provider's output index. Do not let arrival order silently change a planned carousel, SKU sequence, or variant mapping.

MiniMax H3-Image is a current example: its API can return HTTP 200 when at least one requested image succeeds, exposes per-item errors plus `usage.generated_images`, and documents generation as non-idempotent. Apply this gate generically rather than assuming every provider shares the same error schema.

### 4C. Style-Locked Batch And Protected Local Edit

When a campaign needs a stable visual system across different products or placements, maintain two independent locks:

- Product lock: real SKU photos and verified copy control package geometry, logo, label, colorway, included items, and claims.
- When a tool can save a reusable product asset, build it from one exact SKU or a documented compatible variant family, keep the strongest real front view plus only useful back/side/detail references, and use a factual versioned description. Archive source-file hashes, SKU scope, asset ID or name, compatible model, and approver; revalidate or rebuild it after packaging, formula, colorway, included-item, or model-route changes.
- Style lock: rights-cleared references control rendering technique, palette, texture, composition, and lighting. For Recraft V4 Styles, begin with one clean reference; add similar references to narrow the look or diverse references to widen it, then save the `style_id`, compatible model, and `precise` or `flexible` match mode.
- Gemini app custom styles are another candidate style lock: save the exact reference set, rights, colors, fonts, owner/share scope, and style version before invoking the style by name. Keep the real SKU references and verified copy separate, and do not infer an API parameter from the app feature. When the app returns four candidates at once, or ten on eligible Pro/Ultra plans, assign each candidate a deliberate composition/angle role and preserve its lineage; do not accept near-duplicates as meaningful batch diversity.
- Batch gate: generate a small set with deliberately different compositions before scaling. Reject the style route if it preserves the look but weakens SKU identity, text accuracy, category proof, or placement diversity.
- Repair gate: once a product asset is approved, edit only the intended region. A masked instruction or visual markup should leave verified logos, faces, packaging, and legal copy outside the mask; keep the edit as a separate layer and inspect mask edges plus the final flattened derivative before export. When a route promises exact copying outside the edited area, such as Ideogram 4.6 Precise Edit, archive the source, mask, and resolved context window, compare the protected region pixel by pixel, and separately inspect fine detail. For a source above the full-frame pixel ceiling, require a bounded context window that preserves the master canvas instead of accepting an implicit whole-image downscale.

### 4D. Shopify Agentic Storefront Syndication Gate

When a Shopify store is eligible for Agentic Storefronts, treat the product-media library as a multi-channel feed rather than a theme-only gallery:

- Record the Shopify product, variant or option mapping, source image ID, rights basis, approved claims, alt text, and channel availability for every syndicated image. Shopify Catalog can send product images together with structured product data to supported AI shopping channels, so a correct storefront crop is not proof that the image is mapped or presented correctly elsewhere.
- Use Shopify's channel-mapping page as a controlled publish layer, not a one-time setup screen. The current feature can map images and other product fields by sales channel, apply a changed default to every product on that channel, and override a field per product and channel. Before changing a default image source, export or record the current mapping, affected channels, coverage percentage, variant scope, and approved rollback; then inspect representative products before applying it broadly.
- Use the channel preview to verify the exact image and accompanying title, category, color, price, and variant data that will leave Shopify. Fix missing coverage deliberately, but do not raise a coverage percentage by mapping one generic image across incompatible SKUs or colorways.
- Preview the product card or conversational result in each available channel when possible. Check exact SKU, selected color or size, product identity, crop, stale price/offer text baked into the image, and whether an image intended only for a secondary explanation is being promoted as the lead visual.
- Keep visibility governance separate from image editing. Turning off Shopify Catalog access for a channel does not prevent public web crawling or other external feeds from discovering the product. If the product or its images must be hidden, escalate the product-status and indexing decision; do not represent a Catalog toggle as universal removal.

### 4E. Feed Image Migration And Session-Bound Evidence

- For Google Merchant Center image replacements, publish the approved file at a new direct URL and verify crawler access, a clean response, format/MIME agreement, final metadata, and the submitted thumbnail. Keep the old approved asset and product attributes compatible during Google's transition because the old image may continue serving for up to 30 days; record the old/new URLs, submission time, crawl status, affected variants, and rollback decision.
- For every Merchant Center `image_link`, `additional_image_link`, and `lifestyle_image_link`, create a public-delivery derivative instead of exposing the unrestricted editable master. Inventory the embedded metadata in the source, approve an explicit public set, preserve required AI provenance/disclosure fields, remove other unapproved EXIF, device, creator/copyright, or workflow data, and read the file back after export, CDN processing, and format conversion. Apply the same gate to existing catalog images, not only new uploads.
- Fix metadata at every reachable origin. Google says the downloadable file may come from a feed, direct Merchant Center upload, or a crawl of the merchant website, so a sanitized upload does not protect an unsanitized product-page/CDN copy. Archive source and delivery hashes plus the metadata readback; when a live download route is available, sample the downloaded file too, but do not treat the absence of a visible download control as proof that the original cannot be exposed.
- Check Google Merchant Center scene exports separately by `lifestyle_image_link`. Count the submitted URLs and inspect the delivered pixels after CDN resizing. A 1080 x 1920 cover falls outside the allowed ratio. Reframe to 1080 x 1620 or shoot a wider scene if the crop would cut off the product. Remove promotional overlays and verify the final AI provenance metadata when applicable.
- Before January 31, 2027, export the Merchant Center `Image too small for upcoming enforcement` inventory and replace every affected `image_link` and `additional_image_link` with an exact-SKU source at or above 500 x 500 px. Use 1500 x 1500 px or larger where zoom and Store Badges matter. If Google has auto-optimized a sub-500 px file, still replace the feed source and verify the final crawled image, warning state, and AI provenance metadata instead of treating platform optimization as the campaign master.
- Before January 14, 2027, search every Merchant Center administrator inbox and account notification for Google's December 14 automatic-upscaling notice. For each standalone account, multi-client parent, and custom sub-account, record whether the notice applies, the live `Automatic image improvements` state, whether the sub-account inherits the parent, the chosen on/off decision, reviewer, timestamp, and screenshot. The general help page says the setting is off by default, but the December 22 Google employee guide says eligible notified accounts are scheduled to turn on unless they opt out; use the account-specific notice and live control as the source of truth.
- If automatic upscaling runs, sample both high-revenue and packaging-, label-, texture-, color-, or variant-sensitive SKUs. Compare the served derivative with the approved source for geometry, small text, logos, material, color, quantity, crop, and required AI provenance; archive the warning/history state and replace any unacceptable result with a compliant source file. Recheck the toggle and inherited child-account state after January 14, and do not treat the platform quality check or a permanent opt-out record as proof that every derivative or account is correct.
- For Xiaohongshu `闪拍`, create the main image from the actual live-session screenshot and bind it to the exact item, sale unit, color, specification, visible defects, host description, and session. Archive the screenshot timestamp and listing/session IDs, then remove the session-bound listing/image after the live ends instead of recycling it into another channel's catalog or evidence set.
- For Xiaohongshu fresh food, a three-image plan can use the complete front, a second angle showing the outer packaging, and a close-up of the actual label. Add separate views within slots 2–5 if the packaging or label is unclear. Check the exported main images and detail page against the selected SKU at mobile size and full resolution. If text is cut off or illegible, reshoot the label or adjust the crop from the original photograph. Keep generated lettering out of the evidence images.

### 4F. Jewelry Color And Condition Evidence

- Before generating or retouching a jewelry scene, capture the exact sellable item under neutral, documented lighting with a color reference when practical. Record material composition, main and secondary stones, artificial or synthetic components, treatment or optimization method, color, size, weight, setting, hallmark, certificate, and every value-affecting defect.
- Keep two linked asset classes: actual-item evidence and campaign creative. The evidence set must remain unfiltered, unobstructed, traceable to the item, and sufficient to support the listing; generated stages, relighting, background replacement, or polished lifestyle imagery cannot replace it.
- Compare every creative derivative against the evidence set for hue, saturation, translucency, luster, inclusions, surface texture, proportions, stone count, setting, wear, and defects. Reject the derivative if a filter, abnormal-color light, excessive retouch, crop, reflection, prop, hand, or overlay changes the buyer's likely judgment.
- Show certificates and grading reports without blocked information, preserve their exact wording and item mapping, and prevent AI or layout tools from reconstructing numbers, seals, grades, origin, treatment, or conclusions. If the creative cannot retain those facts exactly, use the original evidence capture or verified typesetting instead.

### 4G. Performance Max Landing-Page Image Extraction Gate

For every new Google Performance Max campaign, make image extraction an explicit release decision rather than inheriting or assuming an account default:

1. Record the campaign ID, creation surface, landing-page domains, intended `GENERATE_IMAGE_EXTRACTION` status, account-level Dynamic images status, reviewer, and approval date. From December 4, 2026, new campaigns default to campaign-level `OPTED_IN` even when the account-level control is off.
2. If extraction is enabled, inventory the high-resolution landing-page images that Google can reach and approve them as a paid-media source pool. Check exact SKU and variant, rights, people and brands, current offers, claims, AI provenance and disclosure, and whether the image remains truthful when separated from its page context and cropped across Search, YouTube, Display, Discover, Gmail, and Maps.
3. If extraction is not approved, set campaign-level `GENERATE_IMAGE_EXTRACTION=OPTED_OUT` explicitly before launch. In API updates, read the existing repeated `asset_automation_settings` array and send back every intended entry because replacing one setting replaces the whole array rather than merging it.
4. After launch and after any landing-page, catalog, promotion, rights, or automation-setting change, compare the approved source pool with the Asset report and representative served creatives. Remove or disable any derivative with a wrong product, stale offer, unsupported claim, unsafe crop, missing label, unclear rights, or unapproved visual source.

### 5. QA Score

Score from 1-5:
- Product identity.
- Platform fit.
- Style freshness.
- Mobile readability.
- Claim safety.
- Conversion clarity.

Keep images scoring below 3 as experiments unless the user explicitly accepts them.

### 5A. Text And Label Handling

For listing-ready ecommerce assets, prefer one of two paths:
- Minimal generated text: let the model create the scene and reserve clean negative space, then composite final text manually.
- Draft generated text: allow large, simple Chinese text for exploration, but mark all text as needing final human/post-production review.

For regulated or label-heavy categories such as food, supplements, beauty, baby, electronics, and appliances, small generated text should never be used as the final legal label.

### 5B. AI Disclosure And Product-Truth Gate

For Google Merchant Center and Google advertising derivatives, retain the required AI provenance on the final file. Use IPTC `DigitalSourceType=TrainedAlgorithmicMedia` for output created with a trained generative model, `CompositeSynthetic` for a composite that includes synthetic elements, and `AlgorithmicMedia` only for imagery created purely by an algorithm that is not based on sampled training data. Choose from the real creation path instead of treating the values as interchangeable. Verify the field after every resize, compression, format conversion, DAM, or CDN step. This requirement and any visible AI label are separate checks; neither removes the need for an accurate, unobstructed product image.

For hosted model dependencies, add lifecycle status to the production manifest beside model ID, region, and snapshot. Block new recurring catalog work on deprecated endpoints even before their retirement date when the provider withdraws normal availability coverage; Alibaba Cloud's Model Inference Service SLA amendment effective September 28, 2026 excludes errors caused by officially deprecated models from the SLA calculation. Move the job to a supported route only after representative-SKU regression for package geometry, text, color, material, edit drift, batch consistency, latency, and cost.

For self-hosted or downloadable models, keep the code license, weight license, accepted license version, commercial-use basis, revenue or entity test, client/employer scope, hosted-service restrictions, weight hash, quantization, runtime revision, prompt-rewrite behavior, and hardware in the same production manifest. Re-run both license review and representative-SKU regression when the client, controlling entity, revenue band, deployment surface, weight package, quantization, or wrapper changes. A route that keeps files local can improve data control, but it does not inherit a hosted model's exact-edit guarantees or remove product-truth, rights, disclosure, and final-file QA.

For Google advertising delivery, also record the AI-label decision per campaign, asset, and target geography. Google exposes a platform AI-label setting across Google Ads, Search Ads 360, Display & Video 360, Campaign Manager 360, Merchant Center, and Google Ads Editor; designated assets appear in the global `How this ad was made` panel, and ads targeting the European Union, India, New York, California, South Korea, or Vietnam can receive a visible overlay. Build a geography-by-asset disclosure matrix before launch, because mixed-region campaigns and reused assets can require different visible outcomes. If the label is composited into the creative, keep it clear of responsive-crop edges and turn off enhancement options that can crop it. Verify the final label status in the live asset library or report because the setting, visible overlay, SynthID/C2PA, and Merchant Center IPTC provenance are distinct controls.

For Google Ads creative automation, record whether each campaign uses Suggested assets review, individual asset-optimization controls, or full automation. Review Suggested assets before adding them, but do not assume that review tab is a universal approval queue: enabled text customization or image-enhancement controls can add derivatives directly to campaigns. Save Google AI source and lineage before accepting a suggestion because an accepted asset is subsequently reported as advertiser-created. Audit the live Asset report and responsive placements after launch, including exact SKU, copy, claims, crop, disclosure, and brand consistency.

For TikTok Automated Creative, freeze the selected optimization features in the campaign manifest before publishing because the platform says they cannot be changed afterward. Treat upscaling, full-width image resizing, and TikTok Ad Network's black-edge or Gaussian-blur fills as new delivery derivatives; preview each real placement and create native-ratio source assets when automation weakens product prominence, text safety, disclosure, or brand quality.

For TikTok Smart+ Catalog Ads, separate manually uploaded catalog creative from assets sourced by Catalog Image & Video Auto-Crawl. Enabling Auto-Crawl allows TikTok to scan public landing pages, filter for product-relevant media, and make eligible images or videos available for delivery; public availability is not a rights, freshness, or SKU-accuracy approval. Archive the allowed domains and source URLs, crawl time, asset IDs or hashes, linked SKUs, ownership or license evidence, claim/disclosure status, and the accepted launch pool. Creative Upgrades can rank historical, trending, and AI-generated assets for setup review, and auto-add can introduce fresh creative after launch, so record that toggle and run a scheduled served-asset audit instead of treating launch approval as final. Exclude or disable any asset with stale offers, wrong variants, unsupported claims, unclear rights, missing disclosure, unsafe crops, or brand-fit failure.

For TikTok Smart+ Recommended Creatives, use a separate manifest from Catalog Auto-Crawl. The current Ads Manager workflow is limited to Smart+ web and lead-generation objectives, accepts one valid single-product destination URL, can draw product facts and images from that page plus URL-linked historical Creative Library assets, and may need about 24 hours to pre-generate assets for a new URL. Before launch, snapshot the landing-page product name, price, description, use scenario, images, linked historical assets, rights, claims, and approved SKU. Keep multi-product pages out of this route. If auto-add is enabled, also enable per-creative approval when available, review the daily pending batch, and audit every delivered derivative for product truth, copy, rights, crop, AI labeling, invisible or visible watermark behavior, and regional compliance; AI grounding and platform labeling are not advertiser approval.

For TikTok's November 2026 unified Smart+ Creative Selection, manage each Recommended Group as an evolving approval object rather than a fixed launch bundle. Record the objective, promoted URL or products, initial members and sources, SKU/offer mapping, rights and claims review, and whether that group uses `Auto-add`, `Review before adding`, or `Don't add`. Preserve notification and approval evidence for review-gated groups, and run a scheduled live-campaign audit for auto-added or manually added mid-flight assets. The unified flow is currently described as global across App, Lead, Sales, Traffic, and named Brand Auction objectives, but creative sources vary by objective; do not silently apply the older single-product URL assumptions to every Recommended Group.

For an organic photo post published to an owned TikTok account through Business API, make the AIGC decision an explicit release field. TikTok added `is_ai_generated` to `/business/photo/publish/` on November 27, 2026; set it from the approved asset manifest when the post qualifies for disclosure, and archive the request value, final asset hash, account, post ID, reviewer, and observed live-label outcome. Keep this route separate from the non-Spark paid-ad `aigc_disclosure_type` control and from Spark Ads' organic-post disclosure rules. C2PA, platform detection, or a label on an earlier derivative does not populate or prove the photo-publish request, and disclosure still does not cure an inaccurate SKU or unsupported claim.

For TikTok Shop US Auto-post, create a publication-control record before enabling any photo or video type. Record seller eligibility, source product set, selected accounts, content routes, preview-window setting, named reviewer, escalation deadline, disclosure route, and the first expected generation date. Use a nonzero review window for regulated, packaging-heavy, multi-SKU, or claim-sensitive catalogs; immediate posting should require an explicitly accepted risk tier. Review the exact linked product and scheduled preview, then save the approve/cancel decision. Changes apply only to newly generated content from the next day, and disabling the feature removes scheduled unpublished items but does not retract published posts, so maintain a separate live-post inventory and deletion audit.

For TikTok Shop `AI Photo Maker`, keep the generated Shoppable Carousel route separate from US Auto-post, European Creative Management, the Business API photo-publish field, and paid-ad disclosure controls. TikTok's December 8 guide names US, UK, and EU seller availability; verify the live market/account entry rather than treating that region list as universal access. Before generation, record the linked product, source listing images, style template, prompt, reference photos or named-handle inspiration, and rights basis. A public handle is inspiration, not a license to imitate a creator's distinctive identity, composition, copy, or music. For every repeated or brush-selected edit, save the parent image, selected region, instruction, reference, output, and exact-SKU review; the tool's claim that it preserves everything outside the selection is not a product lock. Generated and edited images persist in Seller Center's content library, so identify the approved version explicitly and select at least two reviewed images before publication. In European Creative Management, separately record whether the upload is an independent `Photo` that may be recombined or an ordered `Photo set`, plus availability and review status; deleting a library asset removes it from distribution. Before posting, approve final images, SKU match, generated copy, hashtags, music, and AI-label decision together, then retain the post ID and Carousel Details separately from blended GMV Max Product Card reporting.

For TikTok Shop US `AI Workbench`, keep the conversation-and-canvas photo route separate from AI Photo Maker, Auto-post, European Creative Management, and Business API publishing. First record shop/account eligibility, Seller Center role permission, daily generation availability, the starting request, prefilled product and template, canonical SKU/listing version, and every generated candidate. For each selected-area or conversational revision, retain the parent, selection, instruction, output, and exact-SKU review. Before the seller confirms publication or scheduling, approve the final image order, caption, hashtags, music, linked product, destination account, time, disclosure decision, rights, and claims as one release object; archive the confirmation, final asset hashes, post ID, and observed live result. Then close the loop with Photo GMV, Photo views, click-to-order conversion rate, and Photo GPM over a consistent comparison window and against a documented peer or prior baseline. Platform-attributed performance is a learning signal, not proof that the Workbench recommendation or one visual change caused the outcome.

For TikTok Shop Philippines and Vietnam creator content, the November 26 policy reminder routes product-photo posts to Shoppable Photo as the recommended alternative to using still images, screenshots, slideshows, looping GIFs/videos, or static scenes as primary content. Use clear, original, product-relevant photos and retain the exact linked SKU. The format does not cure repetitive, unrelated, low-information, or otherwise non-interactive content, and the cited update is not a global TikTok Shop rule; verify the posting market before applying it elsewhere.

For the same Philippines and Vietnam local markets, block AI-generated authority figures from promotional content. TikTok Shop's December 10 reminder names medical or health experts, politicians, government officials, police officers, military figures, and religious figures; examples include police officers promoting products and monks or nuns promoting religious products. Treat this as a subject-level prohibition, not a disclosure choice: adding an AI-generated-content label does not make the creative allowed. Record the posting market and subject-screen result, and do not generalize this named-market reminder to every TikTok Shop region without checking the live local policy.

Keep merchant-uploaded Auto-post assets in a separate manifest from PDP, enhanced, and AI-generated routes. For every single photo or ordered 4-5-image set, record the linked product, sequence, source file or campaign, production method, rights, exact-SKU check, style/source tag, end date, review status, live date, and removal status. Use a real expiration date for promotions or seasonal visuals and reserve `no expiration` for evergreen, claim-stable creative. Because Live assets become eligible inputs rather than fixed posts, audit the assembled dynamic carousel and performance view after launch instead of treating asset approval as final composition approval.

Manage dynamic and scheduled Auto-post carousels as two approval objects. Dynamic carousels are assembled from eligible library creatives when TikTok sees product growth potential and enough assets; review each product's active singles or 2-10-photo groups by source, remove a photo or group that is wrong, and record the reason, expiry, and removal result. Scheduled carousels are prepared single-item posts; review creative, caption, music, linked SKU, and publication window together. Unremoved generated creative or scheduled content can go live after the review window, so assign separate SLAs. After launch, inspect the product-level Live/Performance view and Analytics > Channel Analytics > Carousel Details; record the top creatives used, exposure frequency, clicks or product views, and downstream conversion before extending a visual pattern. Do not infer that the visible top 10 is a complete export of every served combination.

For Amazon Ads Responsive eCommerce Creative, treat the setup as an automated derivative system rather than a single approved banner. Snapshot the ASIN pool, PDP image/data sources, uploaded square/tall/wide masters, headlines, logo, disclaimer, AI-enhancement toggle, target locales, and placement policy. Preview representative responsive sizes and keep the product clear without baking copy or CTA into responsive custom images. After launch, sample actually served combinations for exact ASIN, product truth, generated context, title/headline drift, live price/badge accuracy, crop, AI-person metadata, and rights. Re-audit whenever the PDP, promotion, inventory, ASIN pool, or enhancement setting changes; continuous optimization and out-of-stock skipping can change what shoppers see after initial approval.

For Amazon listing images, treat Seller Central's compliance feedback as a detector-and-derivative gate, not an approval system. Ahead of the announced January 19, 2027 expansion, map which marketplaces and accounts expose real-time feedback in Manage Your Inventory, Image Manager, List Your Product, and other listing tools. For every flagged main image, archive the tool, ASIN/SKU, issue text, source hash, offered AI-corrected file, reviewer, decision, and replacement upload. Compare any correction with the canonical product for silhouette, scale, count, color, logo, label, included parts, edge quality, white background, crop, and metadata; reject it when cleanup changes product truth. After processing, verify both the live detail-page image and search eligibility rather than treating acceptance of the correction or absence of a warning in one entry point as final compliance.

Before publishing AI-assisted ecommerce creative:
- Check whether the specific platform, market, and placement requires AI disclosure or automatic labeling.
- Check whether disclosure is carried in visible copy, an upload control, or embedded file metadata. Record the required field and value in the export manifest instead of treating a visual label as a universal solution.
- Preserve the physical product's size, color, shape, features, contents, and realistic result. Do not let a generated scene turn into a product-not-as-described claim.
- Treat lighting, cleanup, noise reduction, restrained color correction, and background changes as lower-risk only when they do not change product information.
- For TikTok Shop United States promotional content, disclose fully generated or significantly AI-altered content using the platform setting or an in-content notice. Do not create fake experts, endorsements, or unrealistic effects.
- TikTok's September 2026 AIGC guidance says official TikTok AI effects may be labeled automatically, but third-party AI tools still require a disclosure decision. Technical metadata may trigger a platform label, yet the absence of an automatic label does not remove the creator's duty to self-disclose when required. Do not mark non-AI content as AI-generated merely to be safe: false disclosure is also a violation. Record the generation/editing source, disclosure route, posting surface, and visible/automatic label outcome for the final asset.
- For TikTok Shop US video, image, and cover promotion, compare the depicted physical SKU with the PDP and reliable evidence: size, material, color, quantity, accessories, compatibility, installation, safety, and result claims. Product-realism QA is distinct from disclosure; a correctly labeled AI visual can still violate the product-truth rule.
- For TikTok Shop US listing images, run a separate September 24 AIGC preflight against the exact selected SKU. Compare the final image with the real product and PDP for geometry, scale, thickness, material, color, count, bundle contents, included parts, installation position, compatibility, supported environments, and performance. Reject false 3D relief on flat goods, perspective or reference-object tricks that distort size, a person or animal substituted for the sold item, duplicated units, unsupported accessories, and glow/motion/special effects that imply functions the product lacks.
- For all Amazon buyer-facing media in worldwide stores, tag a final export containing a photorealistic person generated entirely by AI with `contains-synthetic-performer` in the `dc:subject` XMP field. Include partially visible people when the depicted person is still photorealistic and entirely AI-generated. Read the metadata back after resize, compression, or conversion and before upload; keep the verified tagged derivative distinct from the editable master.
- Route Amazon disclosure by placement. A+ Content can use the tagged file or the `AI-generated people` checkbox in A+ Content Manager Creative Assets, and A+ Creative Studio output is tagged automatically. For non-A+ product-listing, Store, and advertising media, tag the delivery file before upload. Do not assume that a visible label or an A+ upload control carries across tools.
- Add a retroactive Amazon audit to asset maintenance: inventory affected buyer-facing media published before June 6, 2026, update and verify the final derivative, re-upload it through the relevant placement tool, and record asset ID, ASIN or campaign, surface, tagging route, verification result, and replacement date.
- Keep the real product visible in promotional video. A cover or PDP screenshot does not satisfy in-video or LIVE requirements, and current TikTok Shop US guidance restricts static/PDP-image-heavy LIVE content.

#### TikTok Shop US Original Main-Image Rights Gate

For sellers eligible for TikTok Shop US Originality Protection, treat first publication as part of the asset-release plan rather than an afterthought:

- Protect only seller-created, rights-cleared main product images; competitor images may inform pattern research but must never become production references to copy or upload. TikTok Shop US explicitly treats an AI-modified version of another seller's original product image as unauthorized use when written permission is absent, so do not treat cropping, background replacement, retouching, style transfer, or generative restaging as rights clearance.
- When third-party imagery is legitimately licensed, archive the image owner, written authorization or license, authorized seller/account, permitted market and surfaces, validity period, and source file before generation or upload. If those terms are unclear, extract only abstract visual attributes and rebuild from the seller's own rights-cleared SKU photos.
- Before first publication, archive the source capture, layered master, final export hash, photographer or creator rights, product ID, and planned publication time. Keep authorized reuse evidence when an agency, distributor, or affiliate also receives the asset.
- Publish the intended canonical main image from the owning shop first, then confirm the weekly Seller Center summary or IPPC asset record when the account is enrolled. TikTok says qualifying images must be main product images, first published on TikTok Shop, and clear enough for verification; secondary images, detail shots, and videos are not covered, and protection lasts one year.
- Treat enrollment as eligibility-based and recheck the live account. A failed verification does not remove the listing and is not appealable, while a recall for alleged unauthorized use can be appealed with ownership or authorization evidence.

### 5C. Photo-Commerce Measurement Loop

For placements with photo-level analytics, connect visual decisions to performance instead of treating a carousel as one undifferentiated asset:

1. Record the placement, linked product or shop, opening-image hook, slide roles, style territory, and publication date for each variant.
2. Compare views and product impressions first, then CTR, SKU orders or CTOR, GMV, and product-level sales. Do not call a visual style successful from views alone.
3. Use product-level detail to identify which pictured SKU actually converted; do not attribute a multi-product post's result equally to every slide.
4. Compare photo and video formats over matched windows, and preserve the platform's timezone and attribution definitions in the experiment note.

TikTok Shop US currently exposes these metrics in Shoppable Photo Analytics for selected beta sellers. Its navigation is in transition and the beta currently reports timing in UTC, so verify account access and the current interface before building an automated reporting flow.

### 5D. PDP-To-Image-Ad Handoff

Treat product-listing images as possible paid-media source assets, not an isolated gallery. TikTok's current global Image Ads material says VSA Carousel can use catalog images and Product Shopping Ads can automatically use PDP images plus Seller Center information as ad creative.

Before enabling or scaling catalog-driven image ads:
- Record whether Catalog Image & Video Auto-Crawl and Creative Upgrades auto-add are enabled. Audit the public landing-page source pool before launch, save the approved asset set, and compare it with actually served assets after launch so automatic ingestion or refresh cannot silently introduce a stale SKU, expired promotion, unsupported claim, rights problem, or unapproved visual.
- In TikTok Ads Manager's updated Smart+ Sales catalog flow, treat campaign-level catalog selection, `Catalog Creative > Image`, and ad-level `Catalog Display Settings` or `Automatic Enhancements > Product Display Settings` as separate controls. Carousel is enabled by default, and product-card styles are enabled by default for video ads; turning off catalog at campaign level or image in only one location does not necessarily suppress every product-derived presentation. Before publishing, save screenshots of every relevant toggle, preview the actual carousel and product-card styles, and verify both image locations are off when the approved plan excludes Carousel. If no catalog exists and TikTok creates one automatically, inspect the generated catalog, exact-SKU mapping, image source, title, price, availability, rights, and offer before delivery.
- For API-managed Upgraded Smart+ E-commerce Catalog Ads, persist the submitted `catalog_carousel_settings` value and read it back through `/smart_plus/ad/get/` after every create or update. The December 4 API contract uses this field for Collage Carousel and catalog single-image formats; reconcile the readback with the Ads Manager controls and the real placement preview rather than treating an HTTP success or one UI toggle as proof of the served format. Keep the separately announced Streaming Ads catalog image carousel under its own campaign-format record because the changelog does not establish that it shares this setting or the other carousel limits.
- Record the exact catalog format and campaign objective before choosing asset count. For TikTok's Image Catalog Carousel in the upgraded Smart+ Traffic flow, QA a 2-10-card eligible catalog pool; do not substitute the 2-20-card VSA specification or assume the format is available in every account.
- Check whether Collage Carousel is enabled before approving an upgraded Smart+ Catalog Sales campaign. TikTok says the enhancement is on by default for newly created and duplicated campaigns and can show one main image plus three supporting images; preview the real four-image combination, SKU links, crop, text density, color/variant consistency, and product hierarchy, then disable it when the grouped view creates ambiguity or clutter.
- Keep the PDP first image clean and listing-compliant, then give each additional image one distinct benefit, proof, angle, bundle, or use-context job so an automated carousel does not become a repetitive gallery.
- Verify the Seller Center title, attributes, price, offer, variant mapping, and linked SKU against the same physical product shown in the images; automation can amplify stale or mismatched data.
- Preview the actual ad placement for crop, safe zones, sequence, mobile readability, product prominence, and claim context. Listing compliance does not guarantee ad effectiveness, and a persuasive feed image is not automatically suitable as a PDP main image.
- Build a TikTok-first vertical variant rather than relying on automatic conversion of square PDP assets. Keep the opening hook, product, verified offer, and CTA context in the safe zone; attach cleared music because the current Standard and VSA Carousel playbook requires it.
- Keep format limits distinct: Standard Carousel accepts 2-35 uploaded images, while catalog-driven VSA Carousel displays 2-20. Use the playbook's 3 or 7-9 image recommendation as an experiment starting point, not a fixed rule.
- When the account exposes Smart Order, test it against a controlled manual sequence. Save the original order and resulting metrics so automated reordering does not hide which opening image or evidence sequence actually worked.
- Record market, ad format, catalog/PDP source, image order, linked SKU, creative ID, eligibility, and measurement window. Evaluate CTR, conversion, orders, and GMV by image role instead of assuming that automatic reuse saves production without a performance cost.
- Treat TikTok's human-model, customer-POV, promotion, and before/after suggestions as optional creative guidance. Apply category and claims rules first; do not use restricted before/after or synthetic efficacy proof for health, beauty, body, baby, pet, or medical-adjacent products.

### 5E. Product-Image-To-Video Handoff

When a platform can turn PDP images into shoppable or carousel video, treat still-image production as an upstream video input rather than a separate endpoint:

1. Keep a clean, centered, high-resolution product view plus alternate angles and real use/detail shots in the source library. Do not rely on a typography-heavy cover as the only usable product asset.
2. Preserve exact PDP attributes and descriptions. An automatic video may derive rotation, zoom, pan, overlay text, narration, or category styling from those fields, so a source-data error can spread into motion output.
3. For controllable generation, review the script, overlay text, product truth, promotion dates, voiceover, and first-frame crop before publishing; save the source stills and prompt with the video record.
4. For automatic generation that cannot be previewed or edited, audit the live PDP and account enrollment, then use the platform's product-level or account-level opt-out path when the result creates brand, claim, or accuracy risk.
5. Keep platform-generated video distinct from seller-uploaded video and from feed creative. Record its placement, AI label, aspect ratio, moderation status, and whether it appears early in the PDP carousel.

TikTok Shop US currently documents both a Seller Center AI Video Maker, which can use synced product images and lets sellers review or edit generated scripts, and a separate select-seller Auto-Generated Product Video feature that can publish from PDP images, attributes, and descriptions without pre-publication review. Verify account availability because both features are still account- and product-dependent.

### 6. Knowledge Update

Update:
- `pattern-library.md` for visual patterns.
- `model-capabilities.md` for model/tool behavior.
- `category-playbook.md` for category-specific discoveries.
- `image-specs.md` for platform/spec findings.
- `source-log.md` for external references.

## Update Discipline

Only add concise, reusable lessons. Avoid storing one-off project details unless they reveal a general rule.

## Autonomous Maintenance

For this user's ecommerce visual work, Codex is responsible for judging when the skill should be improved. Do not wait for the user to supervise every update.

After each relevant product-image, prompt-engineering, market-reference, QA, or generation task:
- Decide whether the work produced a reusable lesson, not just a one-off result.
- Update the local skill when a new pattern, category rule, platform rule, compliance risk, model behavior, or workflow improvement is likely to help future projects.
- Sync the repository copy and push to GitHub when the user has asked for GitHub-backed continuity or when the change materially improves the shared skill.
- Keep updates concise and evidence-based; do not add private product details unless they teach a general rule.
- Mention in the final response whether the skill was updated and whether it was synced to GitHub.

## Daily Trend Radar

The user expects this skill to keep learning from frontier image-generation models and current ecommerce visual practice. A recurring radar should monitor:
- New or materially changed image models: product identity preservation, multi-reference fusion, local editing, text rendering, batch consistency, upscaling, transparent background, and image-to-video/product-video handoff.
- Ecommerce style shifts: platform-native main images, detail-page modules, live-shopping covers, short-video thumbnails, UGC/product hybrid scenes, AI studio photography, surreal product worlds, and category-specific proof patterns.
- Platform and compliance changes: image size/crop, prohibited claims, label accuracy, before-after restrictions, health/efficacy risk, origin/factory wording, sale/ranking claims, and legal label handling.

Write updates only when they are reusable:
- Model behavior -> `references/model-capabilities.md`.
- Visual/style pattern -> `references/trend-watch.md` or `references/pattern-library.md`.
- Workflow/process improvement -> `references/production-loop.md`.
- Category-specific rule -> `references/category-playbook.md`.
- Platform/spec change -> `references/image-specs.md`.
- External source trail -> `references/source-log.md`.

Do not update the skill for hype, one-off examples, unverified social posts, or copied brand layouts. Prefer official model releases, platform documentation, credible ecommerce/design analysis, and repeated cross-source patterns.

Useful update examples:
- "For transparent pouches, identity lock works better when front and back packaging photos are both provided."
- "For skincare, request texture swatch separately from product packshot to avoid distorted labels."
- "For Douyin snack covers, sticker labels work best when limited to 3 short phrases."

Bad update examples:
- Long diary entries.
- Exact private product copy.
- Unverified claims.
- Entire prompts that only work for one SKU.

## Periodic Refresh

When the user asks for latest/current/hot styles:
1. Browse current sources.
2. Update `trend-watch.md` or `source-log.md` only if a reusable pattern is found.
3. Mention whether the answer is refreshed live or based on local knowledge.

For scheduled radar runs, use the same rule: no meaningful reusable change means no commit.

## Suggested Future Additions

- Platform-specific exact export presets when verified.
- Category-specific compliance notes.
- Before/after prompt repair examples.
- Brand-kit ingestion workflow.
- Text-compositing templates for final copy accuracy.
- A/B variant naming and scoring system.
