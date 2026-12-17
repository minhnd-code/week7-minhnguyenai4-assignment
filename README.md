# week7-minhnguyenai4-assignment
K71A-AI4 UET - VNU
# UET.AI2010 — Buổi 8: Mã nguồn và dữ liệu kèm theo (bản hoàn thiện)

14 thí nghiệm Python chạy **độc lập**, đánh số theo thứ tự slide: từ hồi quy tuyến tính, k-NN, cây, K-means,
Q-learning, perceptron, lan truyền ngược, MLP, đến tích chập và điều chuẩn hóa.

## Cấu trúc thư mục

```
.
├── data/                  iris.csv · diem_thi.csv · khach_hang.csv
├── code/                  01_linreg.py … 14_regularization.py   (14 tệp, chạy độc lập)
├── gen_data.py            sinh lại 2 bộ dữ liệu tự tạo (seed cố định)
├── run_all.py             chạy cả 14 bài + bảng tóm tắt + so sánh với kết quả mẫu
├── expected_output/       kết quả mẫu (đầu ra thật của từng bài) để đối chiếu
├── output/                hình PNG và nhật ký (log) được tạo ra khi chạy
├── requirements.txt
└── README.md
```

## Cài đặt (một lần)

Cần Python 3 và 4 thư viện: numpy, pandas, scikit-learn, matplotlib.

```bash
pip install -r requirements.txt
```

## Chạy một bài

Chạy từ thư mục gốc (thư mục chứa `code/`, `data/`) — hoặc từ bất kỳ thư mục nào, vì mỗi tệp tự tìm đường dẫn:

```bash
python code/01_linreg.py
```

Mỗi bài in kết quả ra màn hình (phần đầu khớp slide, phần sau dòng `--- Mở rộng ---` là thí nghiệm thêm)
và lưu hình vào `output/`. Thêm `--show` nếu muốn mở cửa sổ hình:

```bash
python code/08_perceptron.py --show
```

Trên Windows nếu lệnh `python` không chạy, thử `py code/01_linreg.py`.

## Chạy tất cả / đối chiếu

```bash
python run_all.py                 # chạy 14 bài, in bảng tóm tắt (OK / LỖI)
python run_all.py 01 05 12        # chỉ chạy bài 01, 05, 12
python run_all.py -v              # in đầy đủ đầu ra từng bài
python run_all.py --compare       # so với expected_output/ (cho phép lệch nhẹ về số)
```

## Danh sách thí nghiệm

| Bài | Tệp | Nội dung | Dữ liệu |
|---|---|---|---|
| 01 | `01_linreg 1.py` | Hồi quy tuyến tính (scikit-learn) | diem_thi |
| 02 | `02_gradient_descent 1.py` | Hạ gradient tự cài, thử tốc độ học | diem_thi |
| 03 | `03_logistic 1.py` | Hồi quy logistic: đậu / trượt | diem_thi |
| 04 | `04_knn_scratch 1.py` | k-NN tự cài bằng numpy | iris |
| 05 | `05_tree 1.py` | Cây quyết định, luật NẾU–THÌ | iris |
| 06 | `06_kmeans_scratch 1.py` | K-means tự cài, chọn k | khach_hang |
| 07 | `07_qlearning.py` | Q-learning trên lưới 4×4 | — |
| 08 | `08_perceptron.py` | Perceptron: AND, OR, XOR | — |
| 09 | `09_forward_backward.py` | Lan truyền tới/ngược + kiểm tra gradient | — |
| 10 | `10_mlp_scratch.py` | MLP tự cài giải XOR | — |
| 11 | `11_moons.py` | So sánh 4 mô hình trên dữ liệu "vầng trăng" | sinh bằng sklearn |
| 12 | `12_digits.py` | Nhận dạng chữ số viết tay bằng MLP | sklearn digits |
| 13 | `13_conv.py` | Tích chập 2D, bộ lọc Sobel | sklearn digits |
| 14 | `14_regularization.py` | Quá khớp, weight decay, early stopping | sinh bằng sklearn |

## Sinh lại dữ liệu

```bash
python gen_data.py          # ghi lại diem_thi.csv và khach_hang.csv (seed = 7)
python gen_data.py --iris   # ghi thêm iris.csv (lấy từ scikit-learn)
```

Seed cố định nên file sinh ra giống hệt file có sẵn trong `data/`.

## Lưu ý

- **Kết quả có thể lệch nhẹ** nếu phiên bản thư viện khác (đặc biệt bài 11, 12, 14 dùng MLP của scikit-learn).
  Dùng `python run_all.py --compare` để xem lệch ở dòng nào và có nằm trong dung sai không.
- **Máy không có màn hình / chạy từ xa:** không sao, hình luôn được lưu thành file PNG trong `output/`.
- **Tiếng Việt bị lỗi font trong terminal:** các tệp đã ép đầu ra UTF-8; nếu terminal vẫn hiện sai, đổi font
  terminal sang font có hỗ trợ tiếng Việt hoặc xem log trong `output/logs/`.
- Phần `--- Mở rộng ---` của mỗi bài không thuộc slide; nó chỉ thêm thí nghiệm để hiểu sâu hơn và không thay đổi
  các con số ở phần đầu.
