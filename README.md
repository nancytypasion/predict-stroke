
# Predict Stroke — Dự án dự đoán nguy cơ đột quỵ

Một kho mã mẫu (Jupyter Notebooks) để khám phá dữ liệu, chuẩn hóa và thử nghiệm nhiều mô hình học máy nhằm dự đoán nguy cơ đột quỵ dựa trên dữ liệu y tế. Mục tiêu của repository là cung cấp pipeline nghiên cứu nhanh, dễ tái tạo và có thể mở rộng cho các thí nghiệm ML/Deep Learning cơ bản.

**Chức năng chính**
- Tiền xử lý và làm sạch dữ liệu mẫu.
- Phân tích khám phá dữ liệu (EDA) và trực quan hóa đặc trưng.
- Huấn luyện và đánh giá mô hình: Random Forest, Naive Bayes, Mạng nơ-ron (ANN).
- Hướng dẫn cơ bản để so sánh metric (accuracy, precision, recall, F1, AUC).

**Dữ liệu**
- Tập dữ liệu nguồn: `healthcare-dataset-stroke-data.csv` (đã có trong repo).
- Các notebook minh họa cách xử lý giá trị thiếu, mã hóa biến phân loại và chuẩn hóa đặc trưng.

**Công nghệ & thư viện chính**
- Ngôn ngữ: Python 3.8+
- Xử lý & phân tích: pandas, numpy
- Học máy: scikit-learn (preprocessing, model selection, Random Forest, Naive Bayes)
- Deep Learning (tùy chọn): TensorFlow / Keras (ANN)
- Trực quan hóa: matplotlib, seaborn
- Notebook: Jupyter Notebook / JupyterLab
- Xử lý mất cân bằng: imbalanced-learn (SMOTE, undersampling)

**Cài đặt nhanh**
Ví dụ thiết lập môi trường ảo và cài các gói chính (Windows):

```powershell
python -m venv venv
venv\Scripts\activate
python -m pip install --upgrade pip
pip install pandas numpy scikit-learn matplotlib seaborn jupyter imbalanced-learn
pip install tensorflow    # tùy chọn, chỉ khi chạy ANN
```

Hoặc tạo file `requirements.txt` và chạy `pip install -r requirements.txt`.

**Chạy**
- Khởi động Jupyter trong thư mục repo và mở các notebook tương ứng để thực thi từng bước:

```powershell
jupyter notebook
```

**Tổ chức notebook**
- ANN.ipynb — Huấn luyện Mạng nơ-ron nhân tạo (tùy chọn TensorFlow/Keras).
- RF.ipynb — Random Forest: tiền xử lý, huấn luyện, đánh giá.
- bayes.ipynb / bayes_chitiet.ipynb — Naive Bayes (cơ bản & chi tiết).

**Hướng phát triển tiếp theo (gợi ý)**
- Thêm script độc lập để huấn luyện/triển khai (ví dụ: `train.py`).
- Thực hiện cross-validation chặt chẽ và tuning tham số (Grid/Randomized Search).
- Thử các kỹ thuật cân bằng dữ liệu và pipelines tái sử dụng được.

**Đóng góp & License**
- Bạn có thể mở issue hoặc gửi pull request. Thêm file LICENSE nếu muốn chỉ định giấy phép cụ thể.




