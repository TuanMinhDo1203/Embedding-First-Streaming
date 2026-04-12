# Comparison Tables — Bonus Material

> Bảng so sánh nhanh để Ben tham khảo. Không nằm trong output format chính nhưng hỗ trợ decision-making.

---

## Model Comparison Table

| Model | Type | Year | Approach | Params (typical) | Embed. Dim | Pretrain Data | I2I Retrieval | T2I Retrieval | System Efficiency |
|-------|------|------|----------|-------------------|------------|---------------|---------------|---------------|-------------------|
| **DINOv2** | Vision-only | 2023 | Self-supervised (contrastive + distillation) | 86M–1.1B | 384–1536 | LVD-142M (curated) | ★★★★★ | ✗ | ★★★ |
| **ViT-MAE** | Vision-only | 2022 | Self-supervised (reconstruction) | 86M–632M | 768–1280 | ImageNet-1K | ★★★ | ✗ | ★★★★ |
| **DeiT** | Vision-only | 2021 | Supervised + Distillation | 5M–86M | 192–768 | ImageNet-1K | ★★ | ✗ | ★★★★★ |
| **OpenCLIP** | Multimodal | 2023 | Contrastive (InfoNCE) | 149M–2.5B | 512–1280 | LAION-2B | ★★★★ | ★★★★ | ★★ |
| **SigLIP2** | Multimodal | 2025 | Contrastive (Sigmoid) + Multi-task | 86M–1.4B | — `[⚠️]` | WebLI (internal) | ★★★★ | ★★★★★ | ★★ |
| **Jina CLIP v2** | Multimodal | 2024 | Contrastive (Multi-stage) | — `[⚠️]` | 64–1024 (Matryoshka) | Multi-source | ★★★★ | ★★★★ | ★★★★ |

**Chú thích:**
- ★ ratings là ước lượng tương đối dựa trên đặc tính model, **không phải benchmark results** `[⚠️]`
- I2I = Image-to-Image retrieval, T2I = Text-to-Image retrieval
- ✗ = Không hỗ trợ native (cần thêm module)
- Jina CLIP v2 efficiency cao hơn nhờ Matryoshka (truncate embedding xuống 64-dim)

---

## Dataset Comparison Table

| Thuộc tính | UAV RGB Vineyard | GrapeMOTS |
|------------|-----------------|-----------|
| **Paper** | Ariza-Sentís et al., 2023 | Ariza-Sentís et al., 2024 |
| **Journal** | Data in Brief | Data in Brief |
| **DOI** | 10.1016/j.dib.2022.108848 | 10.1016/j.dib.2024.110432 |
| **Zenodo** | 10.5281/zenodo.7330951 | 10.5281/zenodo.10625595 |
| **Số video** | ~40 | 11 (annotated) |
| **Frames có nhãn** | — `[⚠️]` | 5,958 |
| **Resolution** | — `[⚠️]` | 1920×1080 & 3840×2160 |
| **FPS** | — `[⚠️]` | 29.97–30.00 |
| **Kích thước** | — `[⚠️]` | ~78.8 GB |
| **Annotation type** | Binary mask (visible bunches) | MOTS (tracking ID + segmentation mask) |
| **Tool annotation** | — `[⚠️]` | CVAT |
| **Giống nho** | — `[⚠️]` | Loureiro (*V. vinifera*) |
| **Location** | Northern Spain | Tomiño, Spain |
| **Giai đoạn** | BBCH75–BBCH79 | Harvest (Sep 2023) |
| **UAV** | — `[⚠️]` | DJI Phantom4 RTK |
| **Multi-perspective** | Không | Có (multiple viewpoints) |
| **Tracking** | Không | Có (track IDs across frames) |

**Nhận xét:**
- GrapeMOTS mạnh hơn đáng kể về annotation quality (MOTS > binary mask) và multi-perspective coverage
- UAV RGB vineyard dataset có ưu thế về số lượng video (~40 vs 11)
- Cả hai đều cùng nhóm tác giả (Wageningen University & Research)
- `[⚠️]` = Thông tin chưa tìm được từ search — cần đọc trực tiếp paper gốc hoặc download dataset để xác nhận

---

## Pipeline Comparison Framework

> Bảng khung so sánh 3 pipeline strategies trong proposal. **Chỉ là framework — Ben sẽ điền benchmark results.**

| Dimension | (i) Raw-media | (ii) Vision-only Embedding | (iii) Multimodal Embedding-first |
|-----------|---------------|---------------------------|----------------------------------|
| **Data representation** | Raw image/video files | Dense feature vectors (vision) | Joint image-text vectors |
| **Storage footprint** | ★ (rất lớn) | ★★★★ (nhỏ) | ★★★★ (nhỏ, Matryoshka có thể nhỏ hơn) |
| **Bandwidth** | ★ (tốn) | ★★★★★ (tiết kiệm) | ★★★★★ (tiết kiệm) |
| **I2I Retrieval** | ★★ (pixel matching) | ★★★★★ (semantic) | ★★★★ (semantic) |
| **T2I Retrieval** | ✗ | ✗ | ★★★★★ |
| **Compute (inference)** | ★★★★★ (không cần encode) | ★★★ (encode 1 lần) | ★★ (encode phức tạp hơn) |
| **Flexibility** | ★ (rigid) | ★★★ (search by example) | ★★★★★ (search by text or image) |
| **Models** | N/A | DINOv2, ViT-MAE, DeiT | OpenCLIP, SigLIP2, Jina CLIP v2 |
