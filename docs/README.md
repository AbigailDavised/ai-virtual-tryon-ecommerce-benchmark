# 2026 E-Commerce Apparel Image Compliance, 3D Hollow Collar Reconstruction, and 3:4 Gallery Benchmarks

Merchandising teams running multi-channel clothing catalogs across Amazon Seller Central, Shopify Online Store 2.0 themes, and social commerce feeds face incompatible primary image constraints. A raw overhead flat-lay or wire-hanger photograph taken on a warehouse table triggers main-image suppression on Amazon when background luminance drifts below pure white RGB (`255, 255, 255`), yet a static cutout alone underperforms on direct-to-consumer product cards where shoppers expect full-body fabric drape across vertical `3:4` mobile viewports.

This engineering note documents the quantitative image thresholds, neck-joint retouching cost distributions, and multi-angle pose taxonomy archived under CC BY 4.0 in Zenodo record `10.5281/zenodo.25036465` and maintained by TryOnPic Commerce Lab at [TryOnPic](https://tryonpic.com/).

## 1. Marketplace Primary Image Thresholds: Amazon vs. Shopify Online Store 2.0

Cross-listing a single apparel SKU without re-shooting requires aligning source aspect ratios, background hex values, and mannequin visibility rules before export. The table below summarizes the verified platform thresholds audited on `2026-11-30`:

| Specification Dimension | Amazon Apparel Main Slot | Shopify Online Store 2.0 Apparel | Operational Verification Source |
| :--- | :--- | :--- | :--- |
| Primary Background Color | Pure white RGB (`255, 255, 255` / `#FFFFFF`) | Uniform neutral studio backdrop or `#FFFFFF` | Seller Central Style Guide |
| Minimum Garment Frame Fill | `85%` of longest pixel edge | `75%–88%` consistent vertical padding | Storefront Grid Audit |
| Recommended Export Pixels | `1600 px` to `3000 px` longest edge (zoom) | `1500 × 2000 px` (`3:4`) or `2048 × 2048 px` (`1:1`) | High-DPI Mobile LCP Test |
| Hard Upload Pixel Boundaries | `500 px` minimum to `10000 px` maximum | Up to `5000 × 5000 px` (`25 MP`, `20 MB` ceiling) | Platform Ingestion Rules |
| Adult Garment Mannequin Rule | `0` visible plastic dummies or hangers allowed | Standardized 3D hollow slot + hover live model | Category Suppression Rules |
| Kids & Infant Garment Rule | Off-model flat-lay or invisible hollow cutout | Flat-lay or 3D hollow cutout on clean canvas | Child Category Policy |

For Shopify clothing themes, locking every collection card to a `3:4` vertical portrait container (`1500 × 2000 px` or `1024 × 1536 px`) prevents Cumulative Layout Shift (`CLS < 0.01`) when shoppers hover from Thumbnail 1 (a standardized 3D hollow garment view) to Thumbnail 2 (a matching on-model pose). Full cropping math and responsive `srcset` ratios are detailed in [https://tryonpic.com/guides/shopify-product-image-size-guide](https://tryonpic.com/guides/shopify-product-image-size-guide).

## 2. Two-Shot Manual Neck-Joint Compositing vs. Single-Photo 3D Hollow Synthesis

Traditional invisible-mannequin production requires two separate studio exposures per garment:

1. **Exterior Modular Dummy Shot**: The sample is steamed and pinned onto a matte white mannequin with removable chest and neck plates under dual strip softboxes (`f/8` to `f/11`, ISO `100`, `50mm–85mm` prime lens) to eliminate barrel distortion.
2. **Interior Collar & Label Plate**: The garment is turned inside-out or mounted on a foam board so the back neckband, size woven label, and inner yoke seam receive even fill light.

An external post-production retoucher then draws vector pen paths around the collar opening, composites the interior neck plate, and paints a soft contact drop shadow beneath the Rear Collar Band to simulate hollow chest volume. Across commercial retouching agencies, manual neck-joint compositing costs `1.50 to 5.00 USD` per image with a `24 to 72 hour` FTP turnaround—on top of `150 to 500 USD` per SKU when booking physical studio time and modular dummies. Complete lighting setups and manual vs. automated workflows are compared in [https://tryonpic.com/guides/ghost-mannequin-photography](https://tryonpic.com/guides/ghost-mannequin-photography).

### Single-Input Multimodal Reconstruction Architecture

Browser-based multimodal synthesis pipelines replace the second interior exposure by inferring collar curvature, twill or knit weave continuity, and inner-yoke shading directly from a single flat-lay, hanger, or raw mannequin upload (`JPEG`, `PNG`, or `WebP` up to `10 MB`). At [https://tryonpic.com/ghost-mannequin](https://tryonpic.com/ghost-mannequin), the dual-mode pipeline outputs two deterministic catalog assets from the same source upload in `15 to 30 seconds`:

- **Mode B (3D Hollow Invisible Mannequin)**: Strips visible wire hangers, clips, or plastic neckpieces, reconstructs the occluded inner collar lining, and isolates the garment on pure white `#FFFFFF` at `1024 × 1536 px` (`3:4` watermark-free PNG).
- **Mode A (On-Model Studio Drape & 2-Piece Pairing)**: Warps single garments or paired top-and-bottom combinations onto `1,599` CC0 1.0 public-domain model portraits across `73` standard commercial pose groups (`288` pose combinations and `365` calibrated 5-angle reference frames spanning Front, 3/4, Side, High, and Low camera angles).

## 3. Evaluating Free Verification Quotas and Per-Render Unit Economics

When benchmarking self-serve apparel synthesis tools for small catalog drops (`10` to `150` SKUs), per-image credit multipliers often obscure real unit cost. Tools that charge `3` to `5` credits for `2K` or `Pro` garment passes inflate effective SKU pricing fivefold compared to flat `1 image = 1 credit` accounting.

| Operational Metric | Outsourced Retouching Agency | Self-Serve Browser Synthesis (`tryonpic.com`) |
| :--- | :--- | :--- |
| Anonymous Verification Tier | None (requires quote or sample batch) | `1` free `800 × 1200 px` preview per day per IP (no login) |
| Registered Zero-Cost Tier | None | `2` signup bonus HD renders + `1` free `1024 × 1536` PNG/day |
| Small-Batch Entry Cost | `50–150 USD` minimum invoice | `1.00 USD` one-time pack for `4` commercial HD PNGs |
| High-Volume Catalog Cost | `1.50–5.00 USD` per image (`24–72h`) | `0.06 USD` per HD image (`29.90 USD/mo` for `500` renders) |
| Failed Job Protection | Manual revision ticket via email/FTP | Automatic instant credit refund on technical failure |

Individual shoppers and indie designers testing single-photo outfit swaps or two-piece top-and-bottom combinations without creating an account can run daily verification renders directly at [https://tryonpic.com/free](https://tryonpic.com/free).

## 4. Open Benchmark Dataset & Reproducibility

All 25 marketplace pixel rules, cost ranges, and pose-by-angle catalog counts cited in this technical note are archived in CSV and interactive lookup form under CC BY 4.0:

- **Zenodo Archival DOI**: `https://doi.org/10.5281/zenodo.25036465`
- **Hugging Face Dataset**: `https://huggingface.co/datasets/gamny/ecommerce-apparel-image-pose-taxonomy-2026`
- **Interactive Lookup Space**: `https://huggingface.co/spaces/gamny/ecommerce-apparel-image-pose-taxonomy-2026`
