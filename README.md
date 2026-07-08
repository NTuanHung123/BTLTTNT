# Dự đoán khả năng mắc bệnh tim bằng mạng neuron

Đây là bài tập lớn học phần **Trí tuệ nhân tạo**, xây dựng mô hình mạng neuron nhân tạo để dự đoán khả năng mắc bệnh tim dựa trên các thuộc tính sức khỏe của một người.

Chương trình sử dụng mô hình **Multi-Layer Perceptron (MLP)** và có giao diện được xây dựng bằng **Streamlit**.

## Chức năng chính

- Đọc và xử lý tập dữ liệu bệnh tim.
- Xử lý dữ liệu thiếu.
- Chuẩn hóa dữ liệu số.
- Mã hóa dữ liệu phân loại.
- Chia dữ liệu thành tập Train, Validation và Test.
- Thử nghiệm 4 cấu hình mạng neuron.
- So sánh và lựa chọn mô hình tốt nhất.
- Lưu mô hình đã huấn luyện.
- Hiển thị các biểu đồ đánh giá.
- Dự đoán khả năng mắc bệnh tim trên giao diện.

## Cấu trúc project

```text
BTL-TTNT/
│
├── train.py
├── app.py
├── requirements.txt
│
├── data/
│   └── heart_disease_uci.csv
│
├── model/
│   └── mo_hinh_ann_benh_tim.joblib
│
└── results/
    ├── ket_qua_thu_nghiem.csv
    ├── ket_qua_test.csv
    ├── so_sanh_mo_hinh.png
    ├── ma_tran_nham_lan.png
    └── duong_loss.png
```

## Yêu cầu

Máy tính cần cài đặt:

- Python 3.10 trở lên.
- Git nếu tải project bằng lệnh `git clone`.

## Cách cài đặt và chạy chương trình

### Bước 1: Tải project

Có thể tải project bằng nút:

```text
Code → Download ZIP
```

trên GitHub.

Hoặc sử dụng lệnh:

```bash
git clone <duong-dan-repository>
```

Sau đó mở Terminal tại thư mục project.

### Bước 2: Tạo môi trường ảo

Trên Windows:

```bash
python -m venv .venv
```

### Bước 3: Cài đặt thư viện

```bash
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Chỉ cần thực hiện bước này trong lần chạy đầu tiên hoặc khi thư mục `.venv` đã bị xóa.

## Huấn luyện mô hình

Để huấn luyện lại mô hình, chạy:

```bash
.\.venv\Scripts\python.exe train.py
```

Chương trình sẽ tự động:

1. Đọc tập dữ liệu.
2. Xử lý dữ liệu thiếu.
3. Chuẩn hóa và mã hóa dữ liệu.
4. Chia dữ liệu thành Train, Validation và Test.
5. Huấn luyện 4 cấu hình mạng neuron.
6. Lưu kết quả từng lần thử nghiệm.
7. Lựa chọn mô hình tốt nhất.
8. Đánh giá mô hình trên tập Test.
9. Lưu mô hình và các biểu đồ kết quả.

Sau khi chạy thành công, mô hình được lưu tại:

```text
model/mo_hinh_ann_benh_tim.joblib
```

Các kết quả thử nghiệm được lưu trong thư mục:

```text
results/
```

## Chạy giao diện

Sau khi đã có mô hình, chạy lệnh:

```bash
.\.venv\Scripts\python.exe -m streamlit run app.py
```

Trình duyệt sẽ tự động mở giao diện chương trình.

Nếu trình duyệt không tự mở, truy cập địa chỉ được hiển thị trong Terminal, thường là:

```text
http://localhost:8501
```

## Cách sử dụng

Tại giao diện chương trình:

1. Nhập đầy đủ các thông tin sức khỏe.
2. Nhấn nút **DỰ ĐOÁN**.
3. Chương trình hiển thị kết quả dự đoán và xác suất thuộc lớp có bệnh tim.

Kết quả gồm hai trường hợp:

```text
KHÔNG CÓ DẤU HIỆU BỆNH TIM
```

hoặc:

```text
CÓ KHẢ NĂNG MẮC BỆNH TIM
```

## Khi nào cần huấn luyện lại mô hình?

Không cần chạy `train.py` mỗi lần sử dụng chương trình.

Chỉ cần huấn luyện lại khi:

- Thay đổi tập dữ liệu.
- Thay đổi cách tiền xử lý dữ liệu.
- Thay đổi cấu trúc mạng neuron.
- Thay đổi các tham số huấn luyện.
- File mô hình trong thư mục `model` bị xóa.

Nếu mô hình đã có sẵn, chỉ cần chạy:

```bash
.\.venv\Scripts\python.exe -m streamlit run app.py
```

## Dừng chương trình

Tại cửa sổ Terminal đang chạy Streamlit, nhấn:

```text
Ctrl + C
```

để dừng chương trình.

## Kết quả mô hình

Mô hình tốt nhất được lựa chọn là:

```text
ANN_2
Lớp ẩn: (32, 16)
Learning Rate: 0.001
Alpha: 0.0001
Hàm kích hoạt: ReLU
Thuật toán tối ưu: Adam
```

Kết quả đánh giá trên tập Test:

```text
Accuracy:  81.16%
Precision: 80.49%
Recall:    86.84%
F1-score:  83.54%
```

## Công nghệ sử dụng

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib
- Streamlit

## Lưu ý

Chương trình được xây dựng cho mục đích học tập và nghiên cứu trong học phần Trí tuệ nhân tạo.

Kết quả dự đoán của mô hình không phải là kết luận y khoa và không thể thay thế việc thăm khám hoặc chẩn đoán của bác sĩ.
