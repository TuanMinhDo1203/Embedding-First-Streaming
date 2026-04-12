# Related Work Draft — UAV Vineyard Embedding-First Streaming

> **Mục đích:** Tài liệu này chứa toàn bộ chất liệu paper survey, dataset survey, related work support, Gemma 4 support, và references — sẵn sàng để nhét vào proposal.
>
> **Quy ước:**
> - `[⚠️ chưa xác nhận]` = thông tin chưa verify trực tiếp từ paper gốc, cần double-check
> - Mọi arXiv/DOI đều dẫn nguồn chính thống

---

## 1. Model Papers

### 1.1 DINOv2

- **Paper:** "DINOv2: Learning Robust Visual Features without Supervision"
- **Tác giả:** Oquab, M., Darcet, T., Moutakanni, T., et al. (Meta AI)
- **Nguồn:** [arXiv:2304.07193](https://arxiv.org/abs/2304.07193) | [GitHub](https://github.com/facebookresearch/dinov2)
- **Năm:** 2023

1. **Model là gì:** Foundation model dạng Vision Transformer (ViT), pretrained hoàn toàn bằng self-supervised learning trên 142 triệu ảnh curated (LVD-142M).
2. **Vision-only hay multimodal:** Vision-only.
3. **Ý tưởng chính:** Kết hợp self-distillation (DINO) với masked image modeling trên quy mô dữ liệu lớn, tạo ra visual features có tính tổng quát cao mà không cần bất kỳ label nào.
4. **Điểm mạnh:** Embeddings chứa cực kỳ nhiều thông tin cả global lẫn dense local (per-pixel). Hoạt động tốt zero-shot trên nhiều downstream tasks (classification, segmentation, depth estimation, retrieval) mà không cần fine-tune.
5. **Hạn chế:** Hoàn toàn không có khả năng text alignment — không thể thực hiện text-to-image retrieval trực tiếp nếu không gắn thêm module bên ngoài.
6. **Phù hợp proposal vì:** Đại diện mạnh nhất cho nhánh *vision-only embedding pipeline*. Dùng làm upper-bound đánh giá sức mạnh biểu diễn thuần ảnh, đặc biệt cho image-to-image retrieval.

**Thông số kỹ thuật:**

| Variant | Params | Embedding Dim | Patch Size |
|---------|--------|---------------|------------|
| ViT-S/14 | 21M | 384 | 14×14 |
| ViT-B/14 | 86M | 768 | 14×14 |
| ViT-L/14 | 300M | 1024 | 14×14 |
| ViT-g/14 | 1.1B | 1536 | 14×14 |

---

### 1.2 ViT-MAE (Masked Autoencoders)

- **Paper:** "Masked Autoencoders Are Scalable Vision Learners"
- **Tác giả:** He, K., Chen, X., Xie, S., Li, Y., Dollár, P., Girshick, R. (FAIR)
- **Nguồn:** [arXiv:2111.06377](https://arxiv.org/abs/2111.06377) | CVPR 2022
- **Năm:** 2022

1. **Model là gì:** Self-supervised Vision Transformer sử dụng masked image reconstruction làm pretext task.
2. **Vision-only hay multimodal:** Vision-only.
3. **Ý tưởng chính:** Che đi 75% patches ngẫu nhiên của ảnh input, dùng kiến trúc encoder-decoder bất đối xứng (asymmetric) để reconstruct lại phần bị che. Encoder chỉ xử lý 25% patches còn lại → cực kỳ tiết kiệm compute khi pretrain.
4. **Điểm mạnh:** Pretrain nhanh và hiệu quả. Scale tốt lên model rất lớn (ViT-Huge). Nắm bắt cấu trúc tổng thể (holistic structure) của scene.
5. **Hạn chế:** Embedding có xu hướng thiên về biểu diễn tần số thấp (low-frequency) do objective là reconstructing pixels. Trong retrieval trực tiếp (zero-shot, không fine-tune), thường thua contrastive models (DINOv2, CLIP) vì representation space không được tối ưu cho similarity search.
6. **Phù hợp proposal vì:** Đại diện cho phương pháp *reconstruction-based* self-supervised learning — khác biệt bản chất so với contrastive learning (DINOv2). Cho phép so sánh 2 paradigm khác nhau trong cùng nhánh vision-only, và đánh giá tradeoff giữa compute efficiency (pretrain) và retrieval quality.

**Thông số kỹ thuật:**

| Variant | Params | Embedding Dim |
|---------|--------|---------------|
| ViT-B/16 | 86M | 768 |
| ViT-L/16 | 304M | 1024 |
| ViT-H/14 | 632M | 1280 |

---

### 1.3 DeiT (Data-efficient Image Transformers)

- **Paper:** "Training data-efficient image transformers & distillation through attention"
- **Tác giả:** Touvron, H., Cord, M., Douze, M., Massa, F., Sablayrolles, A., Jégou, H. (Facebook AI / Sorbonne University)
- **Nguồn:** [arXiv:2012.12877](https://arxiv.org/abs/2012.12877) | ICML 2021
- **Năm:** 2021

1. **Model là gì:** Vision Transformer tối ưu huấn luyện với lượng dữ liệu nhỏ (ImageNet-1K ~1.2M ảnh), dùng distillation từ CNN teacher.
2. **Vision-only hay multimodal:** Vision-only.
3. **Ý tưởng chính:** Giới thiệu *distillation token* — một token đặc biệt trong kiến trúc Transformer cho phép student ViT "bắt chước" CNN teacher (ví dụ RegNet) thông qua attention mechanism, thay vì soft-label distillation thông thường.
4. **Điểm mạnh:** Chỉ cần 1 server + ImageNet-1K mà đạt kết quả cạnh tranh với các ViT được pretrain trên hàng trăm triệu ảnh. Inference nhẹ, phù hợp triển khai trên edge/UAV.
5. **Hạn chế:** Phụ thuộc vào chất lượng CNN teacher. Thiếu khả năng tổng quát hóa cross-domain so với các model self-supervised mới hơn (DINOv2). Không có dense features mạnh.
6. **Phù hợp proposal vì:** Đại diện cho điểm cực trị *system efficiency* trong nhánh vision-only: model nhẹ nhất, train ít data nhất. Tạo đối trọng rõ ràng trên cán cân "efficiency vs. retrieval quality".

**Thông số kỹ thuật:**

| Variant | Params | Embedding Dim |
|---------|--------|---------------|
| DeiT-Ti | 5M | 192 |
| DeiT-S | 22M | 384 |
| DeiT-B | 86M | 768 |

---

### 1.4 OpenCLIP / CLIP

- **Paper gốc (CLIP):** "Learning Transferable Visual Models From Natural Language Supervision"
- **Tác giả (CLIP):** Radford, A., Kim, J.W., Hallacy, C., et al. (OpenAI)
- **Nguồn (CLIP):** [arXiv:2103.00020](https://arxiv.org/abs/2103.00020) | ICML 2021

- **Paper (OpenCLIP):** "Reproducible scaling laws for contrastive language-image learning"
- **Tác giả (OpenCLIP):** Cherti, M., Beaumont, R., Wightman, R., et al.
- **Nguồn (OpenCLIP):** [arXiv:2212.07143](https://arxiv.org/abs/2212.07143) | CVPR 2023 | [GitHub](https://github.com/mlfoundations/open_clip)
- **Năm:** 2021 (CLIP) / 2023 (OpenCLIP)

1. **Model là gì:** CLIP là mô hình nền tảng contrastive language-image pre-training của OpenAI; OpenCLIP là phiên bản open-source reproduce + nghiên cứu scaling laws trên dữ liệu công khai (LAION-2B).
2. **Vision-only hay multimodal:** Multimodal (image + text).
3. **Ý tưởng chính:** Dùng dual-encoder (image encoder + text encoder) và contrastive loss (InfoNCE) để kéo embeddings của cặp ảnh-text phù hợp về gần nhau trong shared embedding space. Train trên 400M cặp ảnh-text (CLIP gốc) hoặc tới 2B cặp (OpenCLIP).
4. **Điểm mạnh:** Zero-shot transfer xuất sắc. Hỗ trợ cả image-to-image và text-to-image retrieval. Cộng đồng open-source cực lớn, nhiều pretrained checkpoints đa dạng.
5. **Hạn chế:** Yếu ở fine-grained/local details (đếm objects, nhận diện vật nhỏ). Global representation bias — dễ bỏ qua chi tiết cục bộ trong ảnh phức tạp (ví dụ: chùm nho bị lá che).
6. **Phù hợp proposal vì:** Baseline bắt buộc cho nhánh *multimodal embedding-first pipeline*. Là chuẩn mực (gold standard) để so sánh mọi multimodal model khác.

**Thông số kỹ thuật (OpenCLIP):** `[⚠️ chưa xác nhận — giá trị có thể thay đổi tùy checkpoint]`

| Variant | Vision Params | Text Params | Embedding Dim |
|---------|--------------|-------------|---------------|
| ViT-B/32 | 86M | 63M | 512 |
| ViT-L/14 | 304M | 124M | 768 |
| ViT-H/14 | 632M | 354M | 1024 |
| ViT-G/14 | 1.8B | 695M | 1280 |

---

### 1.5 SigLIP2

- **Paper:** "SigLIP 2: Multilingual Vision-Language Encoders with Improved Semantic Understanding, Localization, and Dense Features"
- **Tác giả:** Tschannen, M., Gritsenko, A., Wang, X., Naeem, M.F., Alabdulmohsin, I., et al. (Google DeepMind)
- **Nguồn:** [arXiv:2502.14786](https://arxiv.org/abs/2502.14786)
- **Năm:** 2025 `[⚠️ preprint, chưa có peer-reviewed publication chính thức]`

1. **Model là gì:** Phiên bản nâng cấp của SigLIP — contrastive vision-language model dùng sigmoid loss thay vì softmax-based InfoNCE.
2. **Vision-only hay multimodal:** Multimodal (image + text).
3. **Ý tưởng chính:** Sử dụng *sigmoid loss* để xét matching từng cặp ảnh-text riêng lẻ (binary classification), thay vì yêu cầu so sánh toàn bộ batch như softmax. Kết hợp thêm multi-task objectives: captioning (LocCa decoder), self-distillation, và masked prediction → cải thiện đồng thời semantic understanding, localization, và dense features.
4. **Điểm mạnh:** Vượt trội về *localization* và *dense feature extraction* so với CLIP/SigLIP gốc. Hỗ trợ NaFlex (native aspect ratio + flexible resolution). Multilingual (tokenizer Gemma 256k vocab). Có 4 kích thước model (86M → 1B params).
5. **Hạn chế:** Pipeline training rất phức tạp (multi-task, multi-stage). Chưa có peer-reviewed publication. Yêu cầu compute đáng kể để deploy model lớn (1B). `[⚠️ benchmark trên agricultural/vineyard domain chưa được report trong paper gốc]`
6. **Phù hợp proposal vì:** Khả năng localization + dense features là chìa khóa cho bài toán vineyard: chùm nho thường nhỏ, chi chít, bị lá che khuất. SigLIP2 có tiềm năng xử lý điểm yếu lớn nhất của CLIP gốc trong domain này.

**Thông số kỹ thuật:**

| Variant | Params | Embedding Dim |
|---------|--------|---------------|
| ViT-B | 86M | — |
| ViT-L | 303M | — |
| So400m | 400M | — |
| ViT-g | 1B (vision) + 400M (text) | — |

`[⚠️ embedding dimensions cụ thể chưa xác nhận — cần check model card trên HuggingFace]`

---

### 1.6 Jina CLIP v2

- **Paper:** "jina-clip-v2: Multilingual Multimodal Embeddings for Text and Images"
- **Tác giả:** Koukounas, A., et al. (Jina AI)
- **Nguồn:** [arXiv:2412.08802](https://arxiv.org/abs/2412.08802) | [HuggingFace](https://huggingface.co/jinaai/jina-clip-v2) | [Jina AI Blog](https://jina.ai/news/jina-clip-v2)
- **Năm:** 2024

1. **Model là gì:** Contrastive multimodal embedding model thế hệ mới từ Jina AI, tối ưu cho retrieval đa ngôn ngữ.
2. **Vision-only hay multimodal:** Multimodal (image + text).
3. **Ý tưởng chính:** Dual-encoder architecture với multi-task, multi-stage contrastive learning. Hỗ trợ *Matryoshka Representations* — cho phép truncate embedding dimension (1024 → 64) mà vẫn giữ retrieval quality chấp nhận được. Input ảnh 512×512.
4. **Điểm mạnh:** Matryoshka representations giúp linh hoạt điều chỉnh tradeoff storage/bandwidth vs. quality — cực kỳ relevant cho UAV pipeline. 89 ngôn ngữ. Xử lý tốt cả text-only retrieval lẫn cross-modal retrieval.
5. **Hạn chế:** Focus chính vào document understanding / multilingual text → zero-shot trên agricultural scenes (không nằm trong training distribution) có thể thua các model train trên ảnh tự nhiên nhiều hơn. `[⚠️ chưa có benchmark công khai trên vineyard/agriculture domain]`
6. **Phù hợp proposal vì:** Mảnh ghép hoàn hảo cho khía cạnh *system efficiency* trong multimodal pipeline. Cho phép phân tích tradeoff embedding size vs. retrieval performance — một dimension so sánh mà CLIP/SigLIP2 không có.

**Thông số kỹ thuật:**

| Thuộc tính | Giá trị |
|------------|---------|
| Max Embedding Dim | 1024 |
| Matryoshka Dims | 1024, 512, 256, 128, 64 |
| Image Resolution | 512×512 |
| Languages | 89 |

---

## 2. Dataset Papers

### 2.1 UAV RGB Vineyard Video Dataset with Grape Bunch Labels

- **Paper:** "Dataset on UAV RGB videos acquired over a vineyard including bunch labels for object detection and tracking"
- **Tác giả:** Ariza-Sentís, M., Vélez, S., Valente, J.
- **Nguồn:** *Data in Brief*, Vol. 46, Feb. 2023, Article 108848
- **DOI:** [10.1016/j.dib.2022.108848](https://doi.org/10.1016/j.dib.2022.108848)
- **Zenodo:** [10.5281/zenodo.7330951](https://doi.org/10.5281/zenodo.7330951)

1. **Dataset gồm những gì:** Khoảng 40 video RGB từ UAV bay dọc các hàng nho, kèm mask labels (ground truth) cho các chùm nho nhìn thấy được.
2. **Bối cảnh thu thập:** Vườn nho thương mại tại miền Bắc Tây Ban Nha. Giai đoạn sinh trưởng BBCH75–BBCH79 (nho đã có chùm nhưng chưa chín). Đặc trưng bởi tình trạng lá cây che khuất tự nhiên (natural leaf occlusion).
3. **Annotation/metadata có sẵn:** Binary mask labels cho grape bunches visible từ góc quay. `[⚠️ số lượng annotation instances cụ thể cần xác nhận từ paper gốc]`
4. **Điểm mạnh:** Video liên tục cung cấp frame sequence cho temporal analysis. Bối cảnh occlusion thực tế tạo benchmark khó, sát real-world. Đã được peer-reviewed và public trên Zenodo.
5. **Điểm hạn chế:** Chỉ phủ 1 giống nho, 1 giai đoạn vụ mùa. Chỉ có RGB (không multispectral/thermal). Label phụ thuộc vào "nhìn thấy được" từ góc camera → có thể miss bunches bị che hoàn toàn. `[⚠️ resolution, FPS cụ thể cần xác nhận từ paper gốc — search không trả về số liệu cứng cho dataset này]`

---

### 2.2 GrapeMOTS Dataset

- **Paper:** "GrapeMOTS: UAV vineyard dataset with MOTS grape bunch annotations recorded from multiple perspectives for enhanced object detection and tracking"
- **Tác giả:** Ariza-Sentís, M., et al. (Wageningen University & Research / FlexiGroBots project)
- **Nguồn:** *Data in Brief*, 2024, Article 110432
- **DOI:** [10.1016/j.dib.2024.110432](https://doi.org/10.1016/j.dib.2024.110432)
- **Zenodo:** [10.5281/zenodo.10625595](https://doi.org/10.5281/zenodo.10625595)

1. **Dataset gồm những gì:** 11 video UAV RGB annotated, 5,958 frames có nhãn, ~78.8 GB (excluding raw videos). Format MP4 (video) + PNG (frames/annotations).
2. **Bối cảnh thu thập:** Tháng 9/2023, vườn nho thương mại 1.06 ha tại Tomiño, Tây Ban Nha. Giống nho *Vitis vinifera* cv. Loureiro. UAV: DJI Phantom4 RTK. Quay từ nhiều góc (multiple perspectives) để giảm occlusion.
3. **Annotation/metadata có sẵn:** MOTS format (Multi-Object Tracking and Segmentation) — mỗi grape bunch có: tracking ID xuyên frames + segmentation mask. Tool annotation: CVAT.
4. **Điểm mạnh:** Multi-perspective → giảm thiểu double counting và occlusion. Tracking IDs xuyên frames → nền tảng xuất sắc cho image-to-image retrieval (tìm cùng một chùm nho ở frame/góc khác). Resolution đa dạng: 1920×1080 và 3840×2160. FPS: 29.97–30.00.
5. **Điểm hạn chế:** Dữ liệu MOTS phức tạp để process (tracklet-based, không phải frame-independent). Kích thước lớn (~78.8 GB) gây khó khăn cho download/storage. Chỉ phủ 1 giống nho, 1 location, 1 mùa thu hoạch.

**Thống kê:**

| Thuộc tính | Giá trị |
|------------|---------|
| Số video annotated | 11 |
| Tổng frames có nhãn | 5,958 |
| Resolution | 1920×1080 và 3840×2160 |
| FPS | 29.97 – 30.00 |
| Kích thước | ~78.8 GB |
| UAV | DJI Phantom4 RTK |
| Giống nho | Loureiro (*V. vinifera*) |
| Location | Tomiño, Spain |
| Thời gian | Sep 2023 |

---

## 3. Related Works Gần Đề Tài

### 3.1 UAV / Vineyard / Precision Agriculture

**[R1]** "Transforming Farming: A Review of AI-Powered UAV Technologies in Precision Agriculture" (2024, MDPI)
- Tổng quan diện rộng về tích hợp AI + UAV trong nông nghiệp chính xác. Cover đa dạng sensor (RGB, multispectral, thermal) và deep learning methods. **Dùng để:** mở đầu related work, giới thiệu lý do dùng UAV analytics.

**[R2]** Ariza-Sentís, M. et al. — "GrapeMOTS" (2024, *Data in Brief*)
- Data article mô tả chi tiết dataset GrapeMOTS. **Dùng để:** dataset background section.

**[R3]** Ariza-Sentís, M. et al. — "Dataset on UAV RGB videos acquired over a vineyard..." (2023, *Data in Brief*)
- Data article mô tả chi tiết dataset UAV RGB vineyard đầu tiên. **Dùng để:** dataset background section.

**[R4]** "Multi-Temporal Vineyard Monitoring through UAV-Based RGB Imagery" (2018, MDPI *Remote Sensing*)  `[⚠️ tác giả cần xác nhận]`
- Nghiên cứu multi-temporal dùng drone thương mại giá rẻ monitor canopy size, shape, vigor qua chu kỳ sinh trưởng. **Dùng để:** chứng minh UAV RGB imaging đã được dùng rộng rãi trong vineyard monitoring.

### 3.2 Embedding-based Retrieval / Multimodal Retrieval

**[R5]** Cao, M. et al. — "Image-text Retrieval: A Survey on Recent Research and Development" (2022, IJCAI) | [arXiv:2203.14713](https://arxiv.org/abs/2203.14713)
- Survey nền tảng về bài toán image-text retrieval. Phân loại các approach: feature extraction, feature alignment, cross-modal pre-training. **Dùng để:** giới thiệu kiến trúc dual-encoder và các retrieval paradigm trong related work.

**[R6]** Radford, A. et al. — "Learning Transferable Visual Models From Natural Language Supervision" (CLIP, 2021, ICML) | [arXiv:2103.00020](https://arxiv.org/abs/2103.00020)
- Paper gốc giới thiệu CLIP. Contrastive pre-training trên 400M cặp ảnh-text. Zero-shot transfer. **Dùng để:** mốc lịch sử bắt buộc cho mọi discussion về multimodal embedding.

**[R7]** Cherti, M. et al. — "Reproducible scaling laws for contrastive language-image learning" (OpenCLIP, 2023, CVPR) | [arXiv:2212.07143](https://arxiv.org/abs/2212.07143)
- Nghiên cứu scaling laws cho CLIP-style training trên dữ liệu công khai. Chỉ ra rằng data distribution ảnh hưởng mạnh đến scaling behavior. **Dùng để:** justify việc chọn OpenCLIP làm baseline có kiểm soát (reproducible).

**[R8]** Li, Y. et al. — "A Survey of Multimodal Composite Editing and Retrieval" (2024) | [arXiv:2409.05405](https://arxiv.org/abs/2409.05405)
- Survey phạm vi rộng hơn về multimodal retrieval trong kỷ nguyên foundation model. **Dùng để:** bổ sung context cho phần related work về xu hướng mới nhất trong multimodal retrieval.

### 3.3 System / Pipeline / Efficient Analytics

**[R9]** "Matchable image retrieval for large-scale UAV images: an evaluation of SfM-based reconstruction" (2024, *Taylor & Francis*) `[⚠️ tác giả cần xác nhận]`
- Đánh giá các phương pháp image retrieval (VLAD, BoW, SIFT) để tối ưu hiệu quả pipeline xử lý ảnh UAV quy mô lớn. **Dùng để:** support phần system efficiency comparison, chứng minh image retrieval là bottleneck thực tế trong UAV pipeline.

**[R10]** "Rapid retrieval system of UAV image based on deep learning" (2023, SPIE) `[⚠️ tác giả cần xác nhận]`
- Hệ thống retrieval dùng VGG16 cho UAV imagery. **Dùng để:** ví dụ về existing system-oriented approach cho UAV image retrieval, contrast với embedding-first approach của proposal.

### 3.4 DINO vs. CLIP trong Remote Sensing / Agriculture

**[R11]** Các nghiên cứu so sánh DINO/DINOv2 vs. CLIP cho image retrieval trong remote sensing `[⚠️ chưa tìm được paper peer-reviewed cụ thể — chỉ có blog posts và technical reports]`
- **Quan sát chung:** DINO/DINOv2 vượt trội ở fine-grained visual similarity (structural patterns, textures). CLIP vượt trội ở global semantic retrieval (concept-driven queries). Điều này trực tiếp support hypothesis của proposal: vision-only embeddings (DINOv2) có thể đánh bại multimodal embeddings (CLIP) ở image-to-image retrieval, nhưng thua ở text-to-image retrieval.
- **Dùng để:** motivation cho việc so sánh cả hai nhánh pipeline.

---

## 4. Gemma 4

- **Nguồn:** [Google AI for Developers](https://ai.google.dev/gemma) | [HuggingFace](https://huggingface.co/collections/google/gemma-4-release) | [Google Blog](https://blog.google/technology/developers/gemma-4/)
- **Năm:** April 2026 (Apache 2.0 License)

### Summary

Gemma 4 là dòng mô hình AI nguồn mở (open-weights) thế hệ mới nhất của Google DeepMind. Hỗ trợ natively multimodal (text + image; E2B/E4B còn hỗ trợ audio). 4 kích thước:

| Variant | Type | Total Params | Active Params | Context | Modalities |
|---------|------|-------------|---------------|---------|------------|
| E2B | Dense (PLE) | 2B | 2B | 128K | Text, Image, Audio |
| E4B | Dense (PLE) | 4B | 4B | 128K | Text, Image, Audio |
| 26B A4B | MoE | 26B | 4B | 256K | Text, Image |
| 31B | Dense | 31B | 31B | 256K | Text, Image |

**Kiến trúc:** Hybrid attention (local sliding-window + full global). Native "thinking" mode (multi-step reasoning). Native function-calling + JSON output.

**Multimodal:** Có. Xử lý text + ảnh natively (variable aspect ratio/resolution). E2B/E4B còn xử lý audio.

**Mạnh ở hướng nào:** Reasoning nhiều bước, agentic workflows (function-calling, tool use), content generation, và multimodal understanding.

### Vai trò phù hợp trong proposal

> **KHÔNG phải core embedding model.** Gemma 4 là generative model, không phải contrastive embedding model → không tạo ra embedding vector trực tiếp comparable với CLIP/DINOv2 trên cùng metric space.

Vai trò extension/support module:

1. **Semantic Query Enhancer:** Biến query thô ("grape hidden under leaf") thành dense caption đa chiều để cải thiện text-to-image search qua CLIP/SigLIP2.
2. **Pseudo-label Generator:** Soi frame → sinh tự động caption/label cho metadata table chưa hoàn chỉnh → enrich dữ liệu cho retrieval evaluation.
3. **Metadata Enrichment:** Phân tích frame và bổ sung metadata (grape maturity stage, occlusion level, vine health) mà annotation gốc không có.
4. **Re-ranker:** Sau khi multimodal embedding trả về Top-K candidates, dùng Gemma 4 vision + reasoning để verify/re-rank kết quả, giảm false positives.

---

## 5. References List

> Format: chuẩn bị cho IEEE. Một số entry còn thiếu thông tin (volume, pages) — đánh dấu `[⚠️]`.

### Model Papers

[1] M. Oquab, T. Darcet, T. Moutakanni, et al., "DINOv2: Learning Robust Visual Features without Supervision," *Trans. Machine Learning Research*, 2023. [arXiv:2304.07193]

[2] K. He, X. Chen, S. Xie, Y. Li, P. Dollár, and R. Girshick, "Masked Autoencoders Are Scalable Vision Learners," in *Proc. IEEE/CVF CVPR*, 2022, pp. 16000–16009. [arXiv:2111.06377]

[3] H. Touvron, M. Cord, M. Douze, F. Massa, A. Sablayrolles, and H. Jégou, "Training data-efficient image transformers & distillation through attention," in *Proc. ICML*, 2021. [arXiv:2012.12877]

[4] A. Radford, J. W. Kim, C. Hallacy, et al., "Learning Transferable Visual Models From Natural Language Supervision," in *Proc. ICML*, 2021. [arXiv:2103.00020]

[5] M. Cherti, R. Beaumont, R. Wightman, et al., "Reproducible scaling laws for contrastive language-image learning," in *Proc. IEEE/CVF CVPR*, 2023. [arXiv:2212.07143]

[6] M. Tschannen, A. Gritsenko, X. Wang, M. F. Naeem, I. Alabdulmohsin, et al., "SigLIP 2: Multilingual Vision-Language Encoders with Improved Semantic Understanding, Localization, and Dense Features," *arXiv preprint*, 2025. [arXiv:2502.14786] `[⚠️ preprint — chưa peer-reviewed]`

[7] A. Koukounas, et al., "jina-clip-v2: Multilingual Multimodal Embeddings for Text and Images," *arXiv preprint*, 2024. [arXiv:2412.08802] `[⚠️ tác giả đầy đủ cần xác nhận từ paper gốc]`

### Dataset Papers

[8] M. Ariza-Sentís, S. Vélez, and J. Valente, "Dataset on UAV RGB videos acquired over a vineyard including bunch labels for object detection and tracking," *Data in Brief*, vol. 46, art. 108848, Feb. 2023. DOI: [10.1016/j.dib.2022.108848](https://doi.org/10.1016/j.dib.2022.108848)

[9] M. Ariza-Sentís, et al., "GrapeMOTS: UAV vineyard dataset with MOTS grape bunch annotations recorded from multiple perspectives for enhanced object detection and tracking," *Data in Brief*, art. 110432, 2024. DOI: [10.1016/j.dib.2024.110432](https://doi.org/10.1016/j.dib.2024.110432) `[⚠️ volume/pages cần xác nhận]`

### UAV / Agriculture Papers

[10] "Transforming Farming: A Review of AI-Powered UAV Technologies in Precision Agriculture," *MDPI*, 2024. `[⚠️ tác giả, journal cụ thể, DOI cần xác nhận]`

[11] "Multi-Temporal Vineyard Monitoring through UAV-Based RGB Imagery," *Remote Sensing* (MDPI), 2018. `[⚠️ tác giả, volume, DOI cần xác nhận]`

### Retrieval / Multimodal Papers

[12] M. Cao, et al., "Image-text Retrieval: A Survey on Recent Research and Development," in *Proc. IJCAI*, 2022. [arXiv:2203.14713]

[13] Y. Li, et al., "A Survey of Multimodal Composite Editing and Retrieval," *arXiv preprint*, 2024. [arXiv:2409.05405]

### System / Pipeline Papers

[14] "Matchable image retrieval for large-scale UAV images: an evaluation of SfM-based reconstruction," *Taylor & Francis*, 2024. `[⚠️ tác giả, DOI cần xác nhận]`

[15] "Rapid retrieval system of UAV image based on deep learning," *SPIE*, 2023. `[⚠️ tác giả, DOI cần xác nhận]`

### Gemma 4

[16] Google DeepMind, "Gemma 4: Open Multimodal Models," 2026. Available: https://ai.google.dev/gemma `[⚠️ chưa có formal technical report/paper — đây là product documentation]`
