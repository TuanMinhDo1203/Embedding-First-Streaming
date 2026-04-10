Dô, tao gửi lại context dự án và phần việc tao muốn mày support.

**1. Context dự án**

Bọn tao đang làm một proposal research về **UAV vineyard analytics**.

Bài toán gốc là:

* UAV quay video/ảnh trong **vineyard**
* nếu giữ cách truyền thống là truyền/lưu **raw image/video** thì rất nặng:

  * tốn bandwidth
  * tốn storage
  * tốn compute
  * khó làm retrieval/search linh hoạt

Hướng nghiên cứu của bọn tao là so sánh **3 chiến lược biểu diễn dữ liệu** cho pipeline UAV:

**(i) Raw-media pipeline**

* dùng ảnh/video gốc làm dữ liệu trung tâm

**(ii) Vision-only embedding pipeline**

* biến frame thành embedding thuần ảnh
* model đang xét:

  * DINOv2
  * ViT-MAE
  * DeiT

**(iii) Multimodal embedding-first pipeline**

* biến frame thành embedding ảnh-văn bản
* model đang xét:

  * OpenCLIP
  * SigLIP2
  * Jina CLIP v2

Bài toán nghiên cứu chính là:

* so sánh raw vs vision-only embeddings vs multimodal embeddings
* xem hướng nào cân bằng tốt hơn giữa:

  * hiệu quả hệ thống
  * khả năng retrieval/search

**Task đánh giá chính**

* image-to-image retrieval
* text-to-image retrieval
* system efficiency comparison

**Dataset dự kiến**
Bọn tao đang bám vào 2 bộ UAV vineyard datasets:

1. UAV RGB vineyard video dataset with grape bunch labels
2. GrapeMOTS dataset

Vì 2 bộ này không phải retrieval benchmark gốc, nên bọn tao sẽ phải:

* sampling frame từ video
* tạo metadata table cho frame
* suy relevance labels từ annotation/metadata

Core setup hiện tại đang nghiêng về:

* **pretrained inference-only benchmarking**
* chưa lấy training/fine-tuning làm phần lõi của proposal

Ngoài ra tao vẫn muốn giữ **Gemma 4** như một hướng mở rộng, nhưng chỉ ở vai trò:

* semantic query generation
* pseudo-labeling
* metadata enrichment
* reranking
  chứ không phải core embedding model.

---

**2. Việc tao muốn mày làm**

Tao cần mày support phần **tìm paper, đọc paper, và tóm tắt để fill vào related work**.
Phần benchmark design, logic bài toán, method cuối, và cách build label thì **tao sẽ tự làm**.

## A. Tìm paper cho 6 model

Tìm paper / model card / nguồn chính thống cho 6 model này:

* DINOv2
* ViT-MAE
* DeiT
* OpenCLIP / CLIP
* SigLIP2
* Jina CLIP v2

Với mỗi model, ghi giúp tao ngắn gọn:

1. model là gì
2. vision-only hay multimodal
3. ý tưởng chính
4. điểm mạnh
5. hạn chế
6. vì sao model này phù hợp để đưa vào proposal của bọn tao

Tao cần kiểu tóm tắt gọn, sạch, dễ nhét vào **related work**.

---

## B. Tìm paper / tài liệu cho 2 dataset vineyard

Đọc kỹ 2 paper / source của 2 dataset này:

1. UAV RGB vineyard video dataset with grape bunch labels
2. GrapeMOTS dataset

Ghi giúp tao:

1. dataset gồm những gì
2. được thu trong bối cảnh nào
3. annotation/metadata nào có sẵn
4. điểm mạnh của dataset
5. điểm hạn chế của dataset

Mục tiêu là để tao có chất liệu viết **dataset background** và **related work/data source discussion**.

---

## C. Tìm related works gần đề tài

Giúp tao tìm thêm các paper liên quan đến mấy hướng này:

* UAV analytics trong nông nghiệp / vineyard
* embedding-based retrieval cho ảnh
* multimodal retrieval / image-text retrieval
* pipeline hoặc system-oriented work liên quan đến efficient image/video analytics

Không cần tìm quá nhiều. Tao cần khoảng:

* vài paper nền
* vài paper sát đề tài
* ưu tiên paper có thể dùng để viết **literature review / related work**

---

## D. Tìm tài liệu về Gemma 4

Giúp tao tìm tài liệu chính thức / paper / docs cho Gemma 4 và trả lời:

1. Gemma 4 là gì
2. có multimodal không
3. mạnh ở hướng nào
4. nếu đưa vào proposal thì nên đặt nó ở vai trò gì

Nhưng nhớ:

* **không coi Gemma 4 là core embedding model**
* chỉ xem nó như **extension / support module**

---

## E. Gom references

Gom giúp tao danh sách references thô:

* model papers
* dataset papers
* UAV/agriculture papers
* multimodal retrieval papers

Chỉ cần đủ thông tin để tao format lại IEEE.

---

**3. Cách làm tao muốn**

* ưu tiên nguồn chính thống: paper gốc, arXiv chính thức, repo/model card chính thức
* cái gì chưa chắc thì ghi rõ là chưa chắc
* đừng tự ý đổi core bài toán
* benchmark design, label design, method cuối **để tao làm**

---

**4. Output tao muốn**
Trả cho tao theo format:

### 1. Model papers

* DINOv2
* ViT-MAE
* DeiT
* OpenCLIP / CLIP
* SigLIP2
* Jina CLIP v2

### 2. Dataset papers

* dataset 1
* dataset 2

### 3. Related works gần đề tài

* UAV/vineyard
* retrieval/multimodal
* system/pipeline-related

### 4. Gemma 4

* summary
* vai trò phù hợp trong proposal

### 5. References list

---

**5. Phần tao giữ**
Tao sẽ tự làm:

* benchmark design
* retrieval label design
* problem statement
* method
* final model selection
* final wording proposal

Mày tập trung giúp tao phần:

* paper survey
* dataset survey
* related work support
* Gemma 4 support
* references
