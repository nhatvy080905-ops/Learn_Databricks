# Online Retail II: Sales & Customer Analytics trên Databricks

## 1. Giới thiệu
Pipeline xử lý và phân tích dữ liệu bán lẻ (UCI Online Retail II, khoảng 1,07 triệu giao dịch,
12/2009 - 12/2011) theo kiến trúc Medallion trên Databricks, Delta Lake và Unity Catalog.

## 2. Kiến trúc
File Excel -> Volume -> Bronze -> Silver -> Gold -> Dashboard / ML

## 3. Các bảng chính
| Tầng | Bảng | Mô tả |
|---|---|---|
| Bronze | online_retail_raw | Dữ liệu thô, mọi cột là string |
| Silver | transactions, sales, returns, excluded | Đã làm sạch và gắn cờ |
| Gold | fact_sales, dim_product, dim_customer, dim_date | Lược đồ sao |
| Gold | monthly_revenue, country_revenue, ... | Bảng tổng hợp cho dashboard |
| Gold | customer_rfm, cohort_retention, association_rules | Phân tích khách hàng |
| Gold | churn_scores, customer_clusters, clv_scores | Kết quả học máy |

## 4. Quy tắc làm sạch
- Hóa đơn bắt đầu bằng C: đơn hủy, tách sang returns
- Mã POST, D, M, BANK CHARGES...: không phải sản phẩm
- Loại dòng trùng; giữ dòng không có customer_id cho phân tích doanh thu

## 5. Cách chạy
1. Tạo catalog `retail` và các schema bronze, silver, gold
2. Tải online_retail_II.xlsx (UCI) và upload vào volume retail.bronze.raw_files
3. Chạy job `retail_daily_pipeline` (6 task: bronze, silver, gold, analytics, quality_checks, ml)

## 6. Kết quả chính
- Doanh thu 19,64 triệu GBP, 39,52 nghìn đơn, 5.852 khách có mã, giá trị đơn trung bình 497,1 GBP
- Champions: 22,06% số khách, 68,3% doanh thu khách có mã
- At Risk + Lost: 40,02% số khách có mã
- Nhóm rủi ro churn cao: 2207 khách, chi tiêu lịch sử 1.720.661 GBP
- (thêm các insight còn lại và ảnh dashboard)

## 8. Mô hình ML
Mốc cutoff cách ngày cuối dữ liệu 90 ngày để tránh rò rỉ dữ liệu. AUC: 0.812.

## 9. Hạn chế
- Dữ liệu 2009-2011 của một cửa hàng ở Anh
- Doanh thu là gộp (chưa trừ hàng trả)
- Dữ liệu tĩnh nên lịch chạy chỉ minh họa quy trình
- Mô hình huấn luyện trên một mốc thời gian

## 10. Công nghệ
Databricks (Unity Catalog, Delta Lake, Lakeflow Jobs, AI/BI Dashboard), PySpark, SQL, scikit-learn, MLflow
