# Dự đoán giá nhà tại California

Đây là dự án học máy hoàn chỉnh nhằm dự đoán giá nhà trung vị tại các khu vực thuộc bang California bằng các mô hình hồi quy nâng cao, tối ưu siêu tham số, giải thích mô hình và giao diện dự đoán bằng Gradio.

## Tổng quan đề tài

Mục tiêu của đề tài là xây dựng mô hình học máy có khả năng dự đoán biến:

```text
median_house_value
```

Đây là giá nhà trung vị của một khu vực tại California.

Dự án thực hiện đầy đủ các bước:

* Khảo sát dữ liệu ban đầu
* Kiểm tra dữ liệu thiếu và dữ liệu trùng
* Làm sạch dữ liệu
* Phân tích khám phá dữ liệu
* Xử lý ngoại lai
* Tạo đặc trưng mới
* Mã hóa biến phân loại
* Chia tập train, validation và test
* Huấn luyện và so sánh nhiều mô hình hồi quy
* Tối ưu siêu tham số bằng Optuna
* Kiểm tra overfitting
* Phân tích residual
* Giải thích mô hình bằng Permutation Importance và SHAP
* Xây dựng giao diện dự đoán bằng Gradio

## Bộ dữ liệu

Dự án sử dụng bộ dữ liệu California Housing được lưu trong file:

```text
housing.csv
```

Biến mục tiêu:

```text
median_house_value
```

### Các thuộc tính chính

| Thuộc tính           | Ý nghĩa                                      |
| -------------------- | -------------------------------------------- |
| `longitude`          | Kinh độ của khu vực                          |
| `latitude`           | Vĩ độ của khu vực                            |
| `housing_median_age` | Tuổi trung vị của nhà ở trong khu vực        |
| `total_rooms`        | Tổng số phòng trong khu vực                  |
| `total_bedrooms`     | Tổng số phòng ngủ trong khu vực              |
| `population`         | Dân số của khu vực                           |
| `households`         | Số hộ gia đình trong khu vực                 |
| `median_income`      | Thu nhập trung vị của khu vực                |
| `ocean_proximity`    | Mức độ gần biển của khu vực                  |
| `median_house_value` | Giá nhà trung vị, đồng thời là biến mục tiêu |

## Quy trình thực hiện

Quy trình chính của dự án:

1. Đọc và kiểm tra dữ liệu ban đầu
2. Kiểm tra kiểu dữ liệu, missing value và duplicate
3. Phân tích sơ bộ dữ liệu gốc
4. Làm sạch dữ liệu theo các quy tắc cố định
5. Chia dữ liệu thành train, validation và test
6. Fit các bước tiền xử lý chỉ trên tập train
7. Tạo thêm các đặc trưng tỷ lệ
8. So sánh target gốc và target log-transform
9. So sánh không clipping và quantile clipping
10. Huấn luyện và so sánh các mô hình nâng cao
11. Tối ưu XGBoost và LightGBM bằng Optuna
12. Chọn mô hình tốt nhất trên tập validation
13. Huấn luyện lại mô hình bằng train và validation
14. Đánh giá cuối cùng trên tập test
15. Phân tích residual và sai số theo từng nhóm
16. Giải thích mô hình bằng SHAP và Permutation Importance
17. Xây dựng giao diện dự đoán bằng Gradio

## Phòng tránh rò rỉ dữ liệu

Các bước tiền xử lý có học từ dữ liệu được đặt trong Pipeline, bao gồm:

* Điền missing value bằng median
* Tạo biến đánh dấu dữ liệu thiếu
* Quantile clipping
* One-Hot Encoding
* Ổn định tên đặc trưng cho LightGBM

Các bước này chỉ được fit trên tập train. Tập validation và test chỉ được transform bằng những thông số đã học từ train.

Cách làm này giúp hạn chế hiện tượng data leakage và bảo đảm kết quả đánh giá khách quan hơn.

## Tạo đặc trưng mới

Dự án tạo thêm các đặc trưng:

```text
rooms_per_household
bedrooms_per_room
population_per_household
rooms_per_person
```

Ý nghĩa:

* `rooms_per_household`: số phòng trung bình trên mỗi hộ
* `bedrooms_per_room`: tỷ lệ phòng ngủ trên tổng số phòng
* `population_per_household`: số người trung bình trên mỗi hộ
* `rooms_per_person`: số phòng trung bình trên mỗi người

Các biến này phản ánh mật độ dân cư và điều kiện nhà ở tốt hơn so với chỉ sử dụng các giá trị tổng.

## Thí nghiệm tiền xử lý

Notebook so sánh bốn cấu hình:

| Biến mục tiêu | Xử lý ngoại lai   |
| ------------- | ----------------- |
| Target gốc    | Không clipping    |
| Target gốc    | Quantile clipping |
| Log target    | Không clipping    |
| Log target    | Quantile clipping |

Cấu hình cuối cùng được chọn dựa trên RMSE của tập validation, thay vì mặc định rằng log-transform hoặc clipping luôn tốt.

## Các mô hình được sử dụng

Các mô hình được huấn luyện và so sánh gồm:

* Random Forest Regressor
* Extra Trees Regressor
* HistGradientBoosting Regressor
* XGBoost Regressor
* LightGBM Regressor
* Stacking Regressor
* XGBoost sau khi tối ưu bằng Optuna
* LightGBM sau khi tối ưu bằng Optuna

## Tối ưu siêu tham số bằng Optuna

Optuna được sử dụng để tối ưu siêu tham số cho XGBoost và LightGBM.

Quá trình tối ưu sử dụng Cross-validation trên tập train và tìm bộ tham số có RMSE trung bình thấp nhất.

Một số tham số được tối ưu:

* `n_estimators`
* `learning_rate`
* `max_depth`
* `num_leaves`
* `min_child_samples`
* `subsample`
* `colsample_bytree`
* `reg_alpha`
* `reg_lambda`

Tập test không được sử dụng trong quá trình tuning hoặc chọn mô hình.

## Các chỉ số đánh giá

Các mô hình được đánh giá bằng:

* MAE — Sai số tuyệt đối trung bình
* RMSE — Căn bậc hai sai số bình phương trung bình
* R² — Hệ số xác định
* MAPE — Sai số phần trăm tuyệt đối trung bình

Notebook còn bổ sung:

* Khoảng cách RMSE giữa train và validation
* Khoảng cách R² giữa train và validation
* Khoảng tin cậy bootstrap 95% cho RMSE trên test
* Biểu đồ Actual và Predicted
* Phân tích residual
* Phân tích sai số theo nhóm giá
* Phân tích sai số theo mức độ gần biển

## Giải thích mô hình

Dự án sử dụng hai phương pháp giải thích mô hình.

### Permutation Importance

Permutation Importance đo mức độ suy giảm hiệu quả mô hình khi giá trị của một đặc trưng bị xáo trộn.

Phương pháp này giúp xác định những đặc trưng có ảnh hưởng lớn nhất đến kết quả dự đoán.

### SHAP

SHAP được sử dụng để:

* Phân tích tầm quan trọng tổng thể của các đặc trưng
* Xác định đặc trưng làm tăng hoặc giảm giá dự đoán
* Giải thích từng trường hợp dự đoán cụ thể
* Tạo biểu đồ SHAP waterfall

## Giao diện Gradio

Notebook cung cấp giao diện Gradio cho phép nhập thông tin của một khu vực và nhận kết quả dự đoán.

Giao diện hiển thị:

* Giá nhà trung vị được dự đoán
* Khoảng dự đoán thực nghiệm
* Tên mô hình cuối cùng
* MAE, RMSE, R² và MAPE trên tập test
* Khoảng tin cậy bootstrap của RMSE
* So sánh input với phạm vi dữ liệu train
* Cảnh báo khi input nằm ngoài miền dữ liệu mô hình đã học
* Các khu vực tương tự trong dữ liệu
* Giá thực tế trung bình của các khu vực tương tự
* Các đặc trưng quan trọng hỗ trợ dự đoán

Lưu ý: mô hình dự đoán giá nhà trung vị của một khu vực, không phải giá bán chính xác của một căn nhà riêng lẻ.

## Cấu trúc dự án

```text
california-housing-price-prediction/
│
├── California_Housing_Price_Prediction.ipynb
├── housing.csv
├── README.md
└── .gitignore
```

## Cài đặt thư viện

Cài đặt các thư viện cần thiết:

```bash
pip install numpy pandas matplotlib scikit-learn xgboost lightgbm optuna shap gradio cloudpickle
```

## Cách chạy trên Google Colab

1. Tải notebook lên Google Colab
2. Tải file `housing.csv` vào môi trường Colab
3. Chọn:

```text
Runtime → Run all
```

4. Chờ quá trình huấn luyện và tối ưu Optuna hoàn thành
5. Chạy cell Gradio cuối cùng để mở giao diện dự đoán

## Cách chạy trên máy cá nhân

Clone repository:

```bash
git clone https://github.com/YOUR_USERNAME/california-housing-price-prediction.git
```

Di chuyển vào thư mục dự án:

```bash
cd california-housing-price-prediction
```

Cài đặt thư viện:

```bash
pip install numpy pandas matplotlib scikit-learn xgboost lightgbm optuna shap gradio cloudpickle
```

Mở Jupyter Notebook:

```bash
jupyter notebook
```

Sau đó mở file:

```text
California_Housing_Price_Prediction.ipynb
```

## Lưu ý

* Kết quả có thể chênh lệch nhẹ tùy phiên bản thư viện và môi trường chạy.
* Thời gian chạy Optuna phụ thuộc vào số lượng trial và cấu hình máy.
* Bộ dữ liệu sử dụng thông tin tổng hợp của từng khu vực.
* Mô hình không thay thế cho hệ thống định giá bất động sản chuyên nghiệp.
* Các dự đoán nằm ngoài phạm vi dữ liệu train cần được xem xét cẩn thận.

## Công nghệ sử dụng

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* XGBoost
* LightGBM
* Optuna
* SHAP
* Gradio
* Google Colab
* GitHub

## Thông tin sinh viên

**Họ và tên:** Nguyễn Xuân Sáng
**Môn học:** Machine Learning