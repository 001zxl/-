# Image Specs And Quality

Always verify exact platform requirements when the task is listing-ready. Platform rules can change. Use these as working defaults.

## Common Aspect Ratios

- **1:1 square**: marketplace main image, product carousel, store thumbnails.
- **3:4 portrait**: detail modules, mobile ecommerce browsing, product proof cards.
- **4:5 portrait**: social feed and paid/social commerce creatives.
- **9:16 vertical**: livestream cover, short-video cover, story/reel/ad creative.
- **16:9 horizontal**: banner, store header, desktop landing module.
- **2:3 or 3:2**: editorial/lifestyle variants when platform permits.

## Resolution Defaults

- Main image: at least 1500 x 1500 px; prefer 2000 x 2000 px or higher for clean crops.
- Detail image: at least 1200 px wide; prefer 1600-2000 px wide for sharp mobile viewing.
- Short-video/livestream cover: 1080 x 1920 px minimum.
- Social feed portrait: 1080 x 1350 px minimum.
- Banner: define platform size before design; keep product and text within mobile crop safe zones.

## Clarity Rules

- Product edges must be sharp and not hidden by background.
- Logo, product name, SKU/flavor, and main packaging shape should be readable in the target crop.
- Use the highest-quality source product photo available. Avoid using screenshots or compressed social images as the only identity reference when exact packaging matters.
- For final listing images, prefer lossless or high-quality export and avoid repeated compression.
- Avoid asking image generation to reproduce tiny legal copy, barcode, nutrition tables, QR codes, or certificates.
- If text must be final, generate a clean background/space and composite text afterward.
- Use high contrast for mobile text: white/black/gold/red depending on background.
- Keep headline short enough to read at thumbnail size.

## Platform-Specific Working Notes

- **Douyin/TikTok Shop**: prioritize mobile-first crops, strong hook text, product scale, and 1:1 or 3:4/4:5 creatives depending on placement. Verify seller center rules before final upload.
- **Taobao/Tmall/JD**: square main images and long/mobile detail modules are common. Keep first screen clear and trust-oriented. Verify category-specific size limits.
- **Xiaohongshu**: 3:4 or 4:5 portrait works well for feed-style content; softer lifestyle imagery often performs better than hard-sell layouts.
- **Amazon**: main image commonly requires clean white background and high-resolution product clarity. Verify marketplace rules before final export.
- **Shopify/Independent sites**: match theme layout; prepare square product cards, portrait detail blocks, and horizontal hero/banner variants as needed.

## Verified Marketplace And Paid-Image Notes (Checked through 2026-12-01)

Keep marketplace listing assets separate from feed posts, ads, livestream covers, and other promotional creative. The rules below are placement- and market-specific.

### China Online Priority Industrial Product Sales Pages

- From December 1, 2026, an in-scope product on the current national `网络销售重点工业产品清单` must have true, accurate, clear sales-page disclosure of its product name, producer name and address, model or specification, executed standard number, and necessary warnings.
- For production-license or CCC products, expose the applicable production-license number, CCC certificate number, or supported certificate link identifier. For listed products governed instead by a mandatory national standard, expose the applicable inspection report or link identifier, with product information, inspection basis, and inspection result covered by the report.
- Treat structured product fields and platform verification links as canonical data, not copy to be guessed by an image model. If the image set includes a label, certificate, warning, or report module, capture the exact SKU or compose from verified source text and preserve the full scope; do not generate a plausible-looking credential or crop away qualifiers.
- Run a cross-surface consistency check across title, attributes, main images, detail images, certificate/report links, physical label, and fulfillment SKU. A visually polished evidence card cannot cure a mismatched model, expired or unrelated document, missing warning, or false performance claim.
- The national list can change and platforms map it to their own categories and publication forms. Verify the current list, exact leaf category, required fields, and platform enforcement state before upload; this gate adds no universal image dimension or slot order.

### Douyin Mall Product Images

- For products entering Douyin Mall recommendation surfaces, keep the main image and detail page clear and undistorted. The current Douyin Mall rule lists heavy watermarks, text that obscures the product, stitched/collage images, compression distortion, and other low-quality or misleading presentation as image-quality failures.
- Treat this as a listing-surface gate, not a ban on bold typography in every Douyin placement. Produce a clean recommendation-eligible main-image version separately from livestream covers, short-video thumbnails, and promotional graphics.
- For the separate Douyin Mall `Guess You Like` high-quality-main-image program, reject obvious AI or cutout artifacts, deformed products or people, cluttered backgrounds, frames, and incomplete subjects. Its current quality guide flags 3 or more text clusters, more than 60 characters of copy, colored copy/sticker blocks covering more than 30% of the image, click-bait prompts such as urgent-buy language, and grids containing more than 3 images.
- Treat those numeric thresholds as recommendation-quality gates for that program, not universal upload limits for every Douyin image. For apparel, its guide favors real scenes and natural, complete on-body presentation, but category-specific rules still override that preference.
- Verify the live category rules before using a human model. In Douyin Mall's Guess You Like module, the current underwear-category rule prohibits a real person wearing the product in the first image.
- For branded apparel, shoes, bags, and accessories, keep the actual brand name, trademark, and logo unobscured across the main image, main-image video, SKU images, detail-page long images, short video, and livestream presentation. Douyin's July 24, 2026 governance notice prohibits covering or erasing those identifiers with props, stickers, limbs, cropping, grinding, retouching, or similar treatment; use only brand signals that belong to the delivered product and authorization.
- For Douyin's Apparel, Shoes, Bags, and Accessories category, export PNG/JPG/JPEG main images at 600 x 600 px or larger and prefer 1:1. Use slot 1 for the complete front view; use later slots for other angles, scenes, and details. If underwear, sports underwear, or swimwear is shown on-body in slot 1, retain the required body range: top garments from head to waist, bottoms from waist to feet or head to legs, and sets from head to feet or head to legs. The dedicated underwear-image rule and recommendation-surface restrictions still override this general category baseline.
- Prepare a brand-consistency QA gate for Douyin product assets, but do not treat it as a final rule until the live policy is rechecked. An official consultation closing August 25 proposes a September 2, 2026 revision to the `Brand` badge rules: the brand should be explicit in prominent product information such as the title and main image, multiple brand signals must not conflict, and the displayed brand must match the physical product and authorization.
- Keep this pending badge rule distinct from adding an arbitrary overlay logo. Prefer the real on-pack brand mark or verified brand copy, compare title, main image, SKU packaging, store authorization, and delivered product, and recheck the final published rule on or after September 2 before claiming badge eligibility.
- For Douyin's 3C digital-products category, the rule revised effective September 16, 2026 requires five main images, each at least 600 x 600 px, and recommends 1:1. Slot 1 should show the complete physical product from the front; if compulsory CCC certification applies, slot 3 must show the CCC mark; if an energy-efficiency label is required, slot 4 must show it. Use actual-SKU evidence for those fixed slots and verify the live subcategory, certification, and label obligations before upload rather than inventing or recreating compliance marks with AI.
- For Douyin's Pet Life category, use at least three real-photography main images at 600 x 600 px or larger and prefer 1:1. Put the complete physical front view first, then use real angles, outer packaging, and readable label evidence; domestic goods need the complete Chinese label and imports need the complete simplified-Chinese label. Keep test reports, formulas, feeding or dosage instructions, cautions, risk notices, live-animal measurements, and after-sales terms as verified detail-page evidence rather than AI-generated decoration, and recheck the exact pet subcategory before upload.
- For Douyin's Agriculture and Gardening category, use at least three clear main images at 600 x 600 px or larger and prefer 1:1. Do not alter the evidence image, add a watermark, obscure the product name, or introduce unrelated brands or content.
- Follow the live subcategory's evidence order rather than applying one generic gardening template: flower and potted-plant listings lead with the real item and shipping state; agricultural packaged goods lead with the actual front package and applicable label; seed listings lead with the front package, then back/manufacturer information, then the unpacked real seed. Pesticide and veterinary non-prescription products also route required certificates to later main-image evidence.
- For Douyin's secondhand-luxury `潮奢` category, export five PNG/JPG/JPEG main images at 600 x 600 px or larger, prefer 1:1, and keep each file at or below 1 MB. Slot 1 must be a real photo of the exact item with its packaging; slot 2 is its front white-background view; slots 3-5 cover the item's front and back, outer packaging, and condition. Except for `准新` items, at least one of those later images must clearly show actual wear or abrasion. Use the detail page to make the exact item's grade, visible defects, functional defects, warranty, repair history, packaging, and included or missing accessories prominent and consistent. Do not clone a cleaner same-model item, remove evidence, or generate a substitute condition photo.
- For Douyin Beauty, use 3-5 PNG/JPG/JPEG main images at 600 x 600 px or larger and prefer 1:1. Put the complete actual front view or actual outer packaging in slot 1, a readable actual package-label view in slot 2 where applicable, and use later slots for other real package or inner-package sides. Keep the image clear, complete, unaltered, and free of watermarks, unrelated brands, and unrelated information; do not regenerate or beautify the label evidence.
- Apply Douyin's final brand-confusion rule across main images, SKU images, detail-page graphics, short-video or livestream covers, backgrounds, and props. Reject multiple conflicting brand signals, another brand's logo or near-copy, altered or homophonic brand wording, comparisons that imply affiliation, a promoted component brand that could be mistaken for the whole-product brand, or any brand that does not match the physical SKU and current authorization.
- Keep plant variety, color, growth/opening state, measured size, seed contents, package labels, toxicity marks, registration/license numbers, formula, dosage, and manufacturer information tied to the actual sellable SKU. Do not use AI to create a nonexistent flower color or to support guaranteed germination, survival, or yield claims; place required care, planting-condition, and risk information in the verified detail-page modules.

### TikTok Shop United States Product Detail Page

- The technical upload floor is 1 image, but TikTok Shop's current listing course recommends at least 5 high-resolution images for a strong listing; upload no more than 9 square images. All images must be at least 600 x 600 px.
- Do not use another seller's original product image, or an AI-modified version of it, in a listing without written authorization. Cropping, background replacement, retouching, style transfer, and generative restaging do not convert a competitor image into a rights-cleared asset. Use competitor imagery only to extract non-copying patterns; build production assets from seller-owned or explicitly licensed product photography and retain the written authorization with the asset record.
- Use a front physical view of the product on a pure white background as the main image.
- Do not add overlay logos, text, borders, watermarks, or graphics to listing images. Preserve the real brand marks printed on the physical product.
- Show only what the customer receives. Placeholders and digital renderings are not allowed as product-listing images.
- Build the recommended 5-image baseline around distinct evidence roles: front, back, another physical angle, feature/detail, and included accessories or use/scale context. Use remaining slots for variations or additional proof; do not repeat the same angle.
- Show realistic product proportions and avoid backgrounds or compositions that exaggerate size, especially for home decor, toys, and festive or party supplies. Do not use generated or rendered dimensional, visual, or material effects that the physical product does not have.
- TikTok Shop US's September 24, 2026 listing-image AIGC rule allows generated or edited visuals only when they accurately represent the delivered product. Reject an AI-assisted listing image if it changes the product's size, color, material, shape, features, performance, quantity, bundle contents, included accessories, installation position, or supported compatibility.
- Add a geometry-and-scene gate before upload: do not turn a flat print, sticker, poster, acrylic item, wall art, banner, or decorative painting into a raised, carved, layered, embossed, wood-grain, rotating, or otherwise false 3D object. Do not use people, furniture, vehicles, walls, lighting, shadows, arrows, or perspective to create a false sense of scale or thickness.
- Keep the sold product as the unmistakable main subject. Do not replace a toy or plush product with a real animal, hide the product behind a more attractive lifestyle subject, duplicate units to inflate count, show a bundle sold separately, or reuse one SKU image for another variation.
- Match every AI-assisted image to the selected SKU's title, description, category, attributes, and delivery contents. Material, dimensions, volume, density, specifications, compatible devices/vehicles/surfaces/parts, accessories, effects, animation, and performance must be supported by product data or real evidence; special effects must not imply a function the physical product lacks.
- For new Food & Beverage listings, the complete ingredient list must also appear as clear PDP text, in descending order by weight, and match the physical label. An ingredient photo or generated ingredient graphic does not replace this structured disclosure.

This does not prohibit bold text, stickers, generated scenes, or creator-style hooks in separate promotional placements when those placements allow them. Never reuse a promotional cover as a PDP main image without a fresh compliance check.

### TikTok Image Ads Carousels

Keep these paid-media specifications separate from TikTok Shop PDP requirements. Verify the live Ads Manager account and market before export because format availability can vary.

- Standard Carousel accepts 2-35 JPG/JPEG or PNG images. TikTok's current playbook lists 1200 x 628 px horizontal, 640 x 640 px square, and 720 x 1280 px vertical assets; a file size of 100 KB or less is suggested rather than stated as a universal hard upload limit.
- VSA Carousel displays 2-20 catalog-driven product images. It uses one caption and one call to action for the carousel, while each product image can lead to its own catalog product link.
- TikTok's September 2026 Carousel Ads overview lists Traffic, Web Conversions, App promotion, Lead generation, Product sales–Catalogue, and Brand auction reach among supported ad types, with automatic or TikTok-only placement. Standard Carousel can run as Spark or Non-Spark; VSA Carousel is Non-Spark only. Record the selected objective, identity mode, placement, and per-card link behavior before repurposing PDP or social-feed assets. Confirm live account/market eligibility rather than assuming every format is available in every campaign.
- TikTok's August 2026 Catalog Ads overview separately lists **Image Catalog Carousel**: it automatically pulls 2-10 cards from the product catalog and is available for the Traffic objective in the upgraded Smart+ experience. Do not apply the VSA 2-20 range or objective assumptions to this placement; name the exact format and campaign objective in the export brief and verify availability in the live Ads Manager account.
- TikTok's **Collage Carousel** is a separate automatic enhancement for upgraded Smart+ Catalog campaigns using the Sales objective. It can place one main catalog image plus three smaller supporting product images on the same scrollable screen, with each image linking to its product detail page. Treat the four-image composition as a placement preview requirement rather than a license to bake a collage into each source asset; keep every catalog image independently clear, correctly linked, and truthful to its SKU.
- Both formats require music in the cited playbook. Record the audio source and rights with the creative even though the visual team may hand off still images separately.
- Prefer vertical 9:16 and at least 720p for TikTok-first delivery. Keep the product, verified copy, offer, and other critical elements inside the placement safe zone; horizontal or square sources can show black cut-off areas in feed.
- Treat 3 or 7-9 images per carousel as TikTok's current performance-oriented best practice, not an upload rule. Test the count, order, and opening image against the specific product and objective.

### TikTok Automated Creative And Placement Resizing

- TikTok's September 2026 Automated Creative workflow can upscale uploaded creative and resize images to full-screen width. It is available only for supported objectives, placements, and ad types; the selected optimization features cannot be changed after the campaign is published. Record the enabled feature set before launch and create a new campaign when a different automation policy is required.
- Treat automatic resizing as a derivative that needs product, text, logo, disclosure, safe-zone, and image-quality QA. For TikTok Ad Network (formerly Pangle), the separate intelligent image-size optimizer fills vacant areas with black edges or Gaussian blur rather than cropping the source; preview the actual square and vertical placements and supply native-ratio variants when those fills weaken brand quality or product prominence.
- For TikTok Ad Network delivery, keep a placement-specific export set rather than relying only on the resizer. The September 2026 specification lists 1200 x 628, 640 x 640, and 720 x 1280 px for image ads and carousels; it also lists 600 x 500, 640 x 200, and 640 x 100 px for network-exclusive banner images. JPG/JPEG/PNG files may be up to 100 MB, and a carousel can contain up to 50 images. These are TikTok Ad Network asset specifications, not TikTok Shop PDP or standard TikTok in-feed carousel rules; verify the selected placement before applying them.

### TikTok Smart+ Catalog Source Expansion

- TikTok's Q3 2026 Smart+ Catalog Ads update adds **Catalog Image & Video Auto-Crawl**. When enabled, it finds eligible product images and videos on the advertiser's public landing pages, applies built-in product-relevance filters, and makes the resulting assets available for delivery without a manual upload. Do not assume that “public” or “eligible” proves current SKU accuracy, usage rights, claim support, or brand approval.
- Treat Auto-Crawl as a separate ingestion source in the campaign brief. Before enabling it, audit the canonical landing-page domain and media ownership; remove stale variants, expired offers, unsupported claims, unlicensed people or creator media, and images that do not match the catalog SKU. Record the source URL, crawl date, asset hash or ID, linked SKU, rights basis, and disclosure status for each accepted asset.
- The same Smart+ update says Creative Upgrades lets advertisers review predicted-performance-ranked historical, trending, and AI-generated assets and exclude unwanted items during setup, while optional auto-add can introduce fresh creative after launch. Record whether auto-add is enabled, preserve the approved launch pool, and audit newly served assets after launch for product truth, rights, claims, crop, disclosure, and brand fit; setup review is not a permanent approval boundary.

### TikTok Smart+ Creative Selection

- TikTok's November 2026 unified **Creative Selection** flow is available globally for Smart+ campaigns and currently spans App, Lead, Sales, and Traffic objectives plus Brand Auction Reach, Video views, Community interaction, and Brand consideration. Keep this campaign-level route separate from TikTok Shop Auto-post, Catalog Auto-Crawl, and the single-URL Recommended Creatives workflow because its source mix varies by objective and its Recommended Groups can continue changing during delivery.
- Each Recommended Group is a dynamic package selected for the advertiser and business category. Before launch, record the campaign objective, destination URL or promoted products, group name, every preselected asset, visible source, exact SKU or offer, rights, claims, disclosure status, and the per-group automation choice: `Auto-add`, `Review before adding`, or `Don't add`.
- `Auto-add` can introduce new recommended assets while the campaign runs; `Review before adding` sends email and Ads Manager inbox notices and adds only approved assets; `Don't add` blocks future additions from that group. Treat these settings as separate approval contracts, preserve the initial asset pool, and audit every mid-flight addition and actually served derivative for product truth, crop, text, rights, offer freshness, AI labeling, and brand fit.

### TikTok Shop US Auto-Post Photos

- TikTok Shop's November 12, 2026 Auto-post workflow is available only to selected sellers and can publish eligible live, in-stock products daily to the For You feed. Depending on account access, photo routes include direct PDP photos, PDP photos with automated cleanup and gradient backdrops, and AI-generated product scenes; keep each route distinct in the asset record because a source listing image and a generated scene do not share the same approval history.
- Auto-post content is hidden from the TikTok profile by default but still reaches shoppers in feed. The seller can choose immediate publication or a 1-, 2-, 3-, or 7-day preview window; if no one acts before the deadline, the item publishes automatically. Treat the selected window as a real approval SLA, not as evidence that a reviewer saw the asset.
- Before enabling a photo route, verify the source PDP, exact SKU, stock status, rights, packaging text, claims, disclosure, and destination account. Use a nonzero preview window for packaging-heavy, regulated, multi-variant, or claim-sensitive products, assign a named reviewer, and archive the scheduled preview plus linked product before approval or cancellation.
- Turning Auto-post off stops new generation and removes scheduled unpublished items, but previously published posts require separate deletion in the TikTok app. Record the disable time, scheduled-item result, published-post IDs, and deletion status; a platform account-health exemption for removed Auto-post content is not a product-truth or brand-approval exemption.
- Selected sellers can also add merchant-owned JPG or PNG assets to the Auto-post library after Auto-post is enabled. Use single photos only when each image communicates independently; use a photo set when sequence carries the story. TikTok currently recommends 4-5 images with one consistent style for a set and vertical 9:16 for the best carousel experience.
- Do not re-upload PDP photos into this merchant library. Prefer additional angles, model or use-scene photography, and coherent story sets. Attach an end date to seasonal or offer-bound creative, select `no expiration` only for evergreen assets, and tag the source or production route such as in-house photography, Meta Ads, or in-house AIGC so performance and rights can be traced.
- An uploaded asset moves through Under review, Not approved, and Live states before becoming eligible for Auto-post. Archive the submitted file or ordered set, linked product, source/style tag, rights basis, end date, review outcome, and live status; upload does not equal approval or publication.
- Auto-post uses both dynamic and scheduled carousel formats. Dynamic carousels are assembled from the active asset library when TikTok identifies product growth potential and enough creatives; scheduled carousels are prepared single-item posts with creative, caption, and music that can be previewed as a unit. Do not use one approval record for both formats.
- In the dynamic product view, assets can appear as single photos or 2-10-photo groups and show AI, enhanced, or original source plus New or Expire soon status. Review by exact product ID, source, date, expiry, and group sequence; when removing one photo from a group, retain at least two, and archive whether a single asset or the whole group was removed.
- The Carousel Performance view currently exposes the top 10 creatives used in dynamic Auto-post, while product-level Live/Performance and Analytics > Channel Analytics > Carousel Details provide additional reporting. Log which creative was eligible and shown, its exposure frequency, clicks or product views, and conversion outcome; a top-10 view is not proof that every served combination was reviewed or exported.

### TikTok Shop European Shoppable Photo AI Maker Beta

- TikTok Shop's November 3, 2026 Shoppable Photo guide is scoped to the named Ireland, Germany, France, Italy, Spain, Poland, Netherlands, Belgium, Czech Republic, Austria, Greece, Portugal, and Hungary local markets and says the feature is still in testing rather than generally available. Verify the posting market and live Seller Center access before planning around it; do not apply this route to TikTok Shop US, Philippines, Vietnam, or a global account by analogy.
- In eligible Seller Center accounts, `AI Photo Maker` can start from a selected product, style preferences, and an optional prompt. It can use a named TikTok handle as style inspiration or learn from the seller's own style, then automatically generate the post description, hashtags, and music. Treat the handle as a pattern reference, not permission to clone a creator's distinctive expression, identity, product presentation, copyrighted assets, or music. Record the inspiration source and rights decision, and review the final image, exact SKU, copy, hashtags, and audio before publication.
- The workflow lets the seller choose whether to enable the AI-generated-content label. The same regional guide says its separate Auto-post route leaves AI-generated-media labels off by default. Treat either default as an unset compliance decision: record the actual route, production method, market, label setting, reviewer, and observed live label instead of assuming that platform generation or a default-off toggle satisfies disclosure duties.
- Shoppable Photos can feed GMV Max carousel ads, but the guide says Product Card reporting then combines product-card and Shoppable Photo results. Keep organic Carousel Details, post IDs, and creative-level records alongside GMV Max reporting; do not attribute a blended Product Card result to the AI-made photo alone.

### Google Merchant Center Product Portfolio

- Treat Google product imagery as a portfolio rather than one all-purpose square. For the primary `image_link`, use a sharp, complete hero at a recognizable front or three-quarter angle; aim for 1500 x 1500 px or larger and roughly 75%-90% product occupancy without cutting the silhouette.
- Keep at least one white or light-neutral solid-background product image in the submitted portfolio. Where catalog depth justifies it, target five or more additional images across alternate clean angles, authentic use context, close details, packaging, and included accessories instead of repeating the same hero treatment.
- Map the asset to the correct feed role: `image_link` is the default product image, `additional_image_link` accepts up to 10 supplementary views, and `lifestyle_image_link` carries authentic staged or in-use context. A lifestyle primary can be eligible, but it is not a substitute for an unobstructed exact-SKU view or the clean-background asset in the portfolio.
- Keep promotional text, watermarks, borders, added retailer logos, unrelated products, and generic stand-ins out of the main product image. Preserve a unique image for every materially different variant, and keep all source URLs stable, public, and crawlable.
- Treat an image replacement as a staged feed migration. Publish the approved derivative at a new direct image URL, verify a clean `200 OK`, matching extension/MIME type, Googlebot access, and the submitted thumbnail, then monitor `Products > Needs attention`, history, and the product detail page. Reusing the old URL can delay detection for up to 6 weeks; a new URL normally prompts a 24-72-hour recrawl.
- Google can keep serving the previously approved image for up to 30 days while a replacement is reviewed. During that window, do not change color, pattern, bundle, count, packaging, or other attributes in a way that conflicts with the fallback image. If the mismatch is material, revert the attribute change or use a new item ID rather than knowingly serving an old visual against new product data.

### Google Advertising AI Labels

- For Merchant Center product images created with a trained generative model, preserve IPTC `DigitalSourceType=TrainedAlgorithmicMedia`; use `CompositeSynthetic` when the delivery file is a composite that includes synthetic elements. Google's current specification also lists `AlgorithmicMedia` for imagery created purely by an algorithm that is not based on sampled training data. Select the value from the actual creation process rather than treating the three codes as interchangeable or labeling trained-model output as purely algorithmic.
- Preserve the selected field through every derivative for `image_link`, `additional_image_link`, and `lifestyle_image_link`, then read it back from the final upload file. A visible AI label or Google-applied SynthID/C2PA does not replace this Merchant Center file-metadata requirement.
- For Google Ads, Search Ads 360, Display & Video 360, Campaign Manager 360, Merchant Center, and Google Ads Editor assets, make a separate AI-label decision from the Merchant Center IPTC provenance check. Use the platform AI-label setting or a compliant label applied in the creative when the targeted market or applicable law requires disclosure.
- Google currently says designated AI-created or AI-edited assets are disclosed in the global `How this ad was made` panel. Campaigns targeting the European Union, India, New York, California, South Korea, or Vietnam can also receive a visible overlay. Treat this as a geography-by-asset matrix rather than a single campaign-wide assumption, confirm the live target locations and final label status before launch, and do not treat use of the Google setting as proof of legal compliance.
- If applying a visible label in the creative, keep it away from corners and edges, preview every responsive crop, and disable image-enhancement options that could crop the label. Record the final label route and status with each derivative rather than assuming one source file covers every placement.
- Keep disclosure separate from asset truth and provenance: a label does not cure an inaccurate SKU, and Google-applied SynthID/C2PA or Merchant Center IPTC `DigitalSourceType` does not replace a required visible or platform-controlled disclosure.

### Google Ads Suggested Assets And Demand Gen Images

- Google Ads Suggested assets are available to advertisers by default when Google AI has a suggestion. Keep the review-only path separate from asset optimization: suggestions can be reviewed and added or dismissed, but enabled optimization controls such as text customization or image enhancements can add derivatives directly to campaigns without passing through the Suggested assets review tab.
- Before adding a suggested image, preserve its source, prompt or landing-page/feed lineage, preview, and approval record. Once added through the Suggested assets tab, Google treats it as advertiser-created in reporting, counts it against the asset-group limit, and shows `Advertiser` as its source; do not rely on the later source column to reconstruct AI provenance.
- Audit automated results in the Asset report for exact SKU, logo, copy, claim, crop, disclosure, and policy compliance. Google may suggest landing-page-derived images, resized versions, removal of text overlays, or new generated images; advertiser ownership and an `Advertiser` report label do not replace creative QA.
- For Demand Gen image ads on YouTube Shorts, export and preview a dedicated 9:16 full-bleed asset for the current one-click landing-page experience. Keep this paid-placement derivative separate from square PDP imagery and do not treat Google's reported Gmail performance average as a guaranteed result for a specific account or category.

### Xiaohongshu Merchant Product Images

- The current Xiaohongshu Open Platform product API documentation accepts 800 x 800 or 750 x 1000 product images in JPG, PNG, or JPEG, corresponding to 1:1 and 3:4.
- Product-detail images must be 750-1242 px wide, no more than 1546 px high, and no more than 2 MB each.
- Treat these as merchant product-listing specifications, not Xiaohongshu feed-post creative guidance.
- For Xiaohongshu `闪拍` listings, the current November rules require the main image to be a screenshot from the live session that fully shows the exact item without unrelated products or hidden details. Match the visible unit count, color, and specification to the sale unit and the host's explanation, and disclose material attributes, defects, packaging, fulfillment, and included items consistently in the detail page.
- Treat a `闪拍` screenshot as session-bound evidence, not a reusable catalog asset. After the live session ends, do not use that flash-sale product or its image for sales through another channel; archive the session, listing ID, screenshot timestamp, exact item/SKU, and teardown status.
- For Xiaohongshu jewelry and gemstone listings, use neutral, color-accurate actual-item photography for the buyer-decision views. The current category rule prohibits beauty or color filters, abnormal-color lighting, excessive retouching, and partial concealment in main images, detail pages, and promotional content when those treatments can affect judgment.
- Keep the jewelry centered and unobstructed. Show the real material composition, main and secondary stones, named artificial gemstones, color, size, weight, treatment or optimization method, craftsmanship, and value-affecting defects consistently across title, images, details, note, livestream, and delivered item. Do not use an AI-generated, relit, or filtered derivative as the only evidence for those attributes.
- If a certificate or grading report appears, show it without blocked information and preserve its exact scope. Keep actual hallmark, label, measurement, defect, and certificate captures as a separate evidence set even when a polished AI-assisted lifestyle or campaign image is also used.

### Amazon Product Images

- Current public Amazon seller guidance requires at least 1 product image and recommends at least 6; the listing workflow supports up to 9 photos.
- Keep the longest side between 500 and 10,000 px. Accepted public-guidance formats are JPEG, TIFF, PNG, and non-animated GIF.
- Use clear, unpixelated product views without jagged edges. Verify the current marketplace, category, and main-image background/content rules in Seller Central before upload because the public guidance is not a complete category policy.
- For any buyer-facing image or video in Amazon's worldwide stores that contains a photorealistic person generated entirely by AI, add the exact keyword `contains-synthetic-performer` to the `dc:subject` XMP field. Amazon's official clarification says the scope includes product listings, A+ Content, Brand Story, Store media, product and A+ videos, Store videos, and advertising videos.
- Treat a partially visible person as in scope when the visible human is still photorealistic and entirely AI-generated. This exact metadata requirement does not apply when the media only shows real people, even if AI-altered, characters from expressive works, no people, or no photorealistic people. Do not generalize those exceptions beyond this tag; image accuracy, rights, advertising, and other disclosure rules still apply.
- For A+ Content, either embed the XMP keyword before upload or use the `AI-generated people` checkbox in A+ Content Manager Creative Assets; Amazon says that checkbox applies the metadata, and its A+ Creative Studio-generated images are tagged automatically. For non-A+ product-listing, Store, and advertising media, tag the delivery file before upload rather than assuming an upload control will do it.
- Amazon's official forum clarification says compliance has been mandatory since June 6, 2026 and recommends retroactively updating older affected media. Inventory existing buyer-facing assets, preserve the original-to-derivative mapping, and re-upload the tagged derivative through the relevant tool; do not limit the check to newly produced files.
- Verify the metadata on the final exported file after resizing, optimization, or format conversion, because those steps can strip XMP. Upload that verified derivative rather than assuming the layered master and delivery file carry the same metadata.

### Amazon Ads Responsive eCommerce Creative

- Keep Responsive eCommerce Creative (REC) separate from Amazon listing-image rules. REC can combine PDP data, custom uploads, or AI-generated images/video with live price, deal, coupon, rating, and Prime elements, then produce responsive display placements across Amazon, third-party sites, and Amazon devices. A listing-approved main image is therefore only one possible input, not a preview of the served ad.
- For responsive custom-image control, Amazon currently recommends three clean source assets: 1200 x 1200 px or 1:1, 900 x 1600 px or 9:16, and 1200 x 628 px or 1.91:1. The in-form cropper accepts a high-quality source of at least 600 x 600 px and at most 5 MB. Amazon states that these responsive images have no safe zone, so keep the subject and essential product evidence comfortably inside every native crop.
- Responsive custom images may be product or lifestyle images but should not contain added text, logos, CTA, pricing/savings claims, white or transparent backgrounds, letterboxing, or crowded/poorly cropped elements. Put approved headline, logo, and required disclaimer in the dedicated components; keep naturally printed package text readable and verify that every pictured product matches the landing page.
- One REC can rotate up to 20 ASINs, skip out-of-stock products, and continuously test combinations. When AI enhancement is enabled, Amazon may also select from PDP and campaign sources, generate backgrounds or contexts, modify headlines and product titles, and vary layouts; even with AI enhancement disabled, resizing can still occur. Record the ASIN pool, source assets, enhancement toggle, markets, placements, and actually served derivatives instead of approving only the setup screen.

### Shopify Product And Collection Images

- Product and collection images can be up to 5000 x 5000 px or 25 megapixels and must be smaller than 20 MB.
- Prefer PNG, followed by JPEG, for most product images. Shopify also accepts PSD, TIFF, BMP, GIF, SVG, HEIC, and WebP, including animated GIF/WebP where appropriate.
- Use 2048 x 2048 px as the usual square product-image target and keep featured images at a consistent aspect ratio so collection grids align.
- Shopify creates multiple delivery sizes and the active theme controls display behavior. Check the theme crop, focal point, zoom, and mobile layout instead of exporting one universal storefront crop.
- Eligible Shopify stores can expose products to AI shopping channels through Agentic Storefronts, which Shopify says is active by default for eligible stores. Shopify Catalog can syndicate the product title, description, options, images, price, availability, and other mapped attributes to ChatGPT, Google AI Mode and Gemini, Microsoft Copilot, or Meta depending on channel eligibility and merchant settings. Treat each product and variant image as a cross-channel source asset: map it to the exact option/SKU, remove stale offers and unsupported claims, use descriptive alt text, and inspect available AI-channel cards separately from the online-store theme crop.
- A Shopify Catalog opt-out does not guarantee that a public product image disappears from AI discovery because normal web crawling and external feeds can still surface it. If an image or product must not be discoverable, escalate the storefront-status decision instead of promising that a visual-only or Catalog-only change will hide it; Shopify documents `Unlisted` as the broader product-status control, with corresponding effects on sitemaps, search engines, and online-store search.

## Export Checklist

Before final delivery, report:

- Output path.
- Intended platform/use.
- Aspect ratio.
- Approximate resolution.
- Whether text is final or should be post-edited.
- Any product/label detail that needs manual verification.
- Whether exact platform upload specs were verified this turn or only default working specs were used.
