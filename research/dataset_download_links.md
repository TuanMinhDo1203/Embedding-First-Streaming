# Dataset Download Links

> Hướng dẫn tải 2 datasets cho proposal. Ben quyết định tải hay không.

---

## 1. UAV RGB Vineyard Video Dataset

| Thuộc tính | Giá trị |
|------------|---------|
| **Tên** | Dataset on UAV RGB videos acquired over a vineyard including bunch labels |
| **Zenodo DOI** | [10.5281/zenodo.7330951](https://doi.org/10.5281/zenodo.7330951) |
| **Direct link** | https://zenodo.org/records/7330951 |
| **Paper DOI** | [10.1016/j.dib.2022.108848](https://doi.org/10.1016/j.dib.2022.108848) |
| **License** | CC BY 4.0 (cần xác nhận trên Zenodo) |

### Cách tải

**Option A — Browser:**
Truy cập https://zenodo.org/records/7330951 → Download files trực tiếp.

**Option B — Command line:**
```bash
# Tải toàn bộ dataset từ Zenodo (cần kiểm tra cụ thể tên file trên trang)
wget https://zenodo.org/records/7330951/files/<filename> -P ./datasets/uav_rgb_vineyard/
```

> ⚠️ **Lưu ý:** Kiểm tra kích thước file trước khi tải. Dataset có thể lớn (nhiều GB video).

---

## 2. GrapeMOTS Dataset

| Thuộc tính | Giá trị |
|------------|---------|
| **Tên** | GrapeMOTS: UAV vineyard dataset with MOTS grape bunch annotations |
| **Zenodo DOI** | [10.5281/zenodo.10625595](https://doi.org/10.5281/zenodo.10625595) |
| **Direct link** | https://zenodo.org/records/10625595 |
| **Paper DOI** | [10.1016/j.dib.2024.110432](https://doi.org/10.1016/j.dib.2024.110432) |
| **Kích thước** | ~78.8 GB (excluding original videos) |
| **License** | CC BY 4.0 (cần xác nhận trên Zenodo) |

### Cách tải

**Option A — Browser:**
Truy cập https://zenodo.org/records/10625595 → Download files trực tiếp.

**Option B — Command line:**
```bash
# Tải toàn bộ GrapeMOTS dataset
wget https://zenodo.org/records/10625595/files/<filename> -P ./datasets/grapemots/
```

> ⚠️ **Lưu ý:** Dataset GrapeMOTS rất lớn (~78.8 GB). Đảm bảo đủ dung lượng ổ cứng trước khi tải. Có thể cần tải từng phần (nếu Zenodo chia thành nhiều file zip).

---

## Ghi chú chung

- Cả 2 dataset đều public trên Zenodo, không cần đăng nhập để tải
- Cùng nhóm tác giả (Wageningen University & Research)
- Nên đọc paper gốc (Data in Brief) trước khi tải để hiểu cấu trúc folder/annotation format
- Nếu chỉ cần thử nghiệm nhanh, có thể tải 1-2 video mẫu thay vì toàn bộ dataset
