
## Mô tả 
xây dựng pipeline xử lý dữ liệu giá Bitcoin realtime, chuyển đổi dữ liệu tick-level thành nến 1 phút (OHLCV), sau đó tạo đặc trưng tài chính phục vụ cho phân tích và mô hình học máy (Machine Learning).

triển khai bằng Apache Spark (PySpark) và lưu trữ dữ liệu ở định dạng Parquet để tối ưu cho Big Data.

---

## Kiến trúc tổng quát

Tick CSV (Realtime)
        ↓
 Làm sạch dữ liệu (Bronze)
        ↓
 Resample → Nến 1 phút (OHLCV)
        ↓
 Feature Engineering (Return, MA, Volatility)
        ↓
 Parquet / CSV (dùng cho ML & báo cáo)

---

## Cấu trúc thư mục

realtime-trading-advisor/
├── data/
│   ├── raw/
│   │   └── bitcoin_realtime_data.csv
│   └── processed/
│       ├── btc_ticks_bronze_spark.parquet
│       ├── btc_1m_ohlcv_spark.parquet
│       ├── btc_1m_features_spark.parquet
│       ├── btc_1m_ohlcv.csv
│       └── btc_1m_features.csv
├── spark/
│   └── tick_to_1m.py
└── README.md

---

## Dữ liệu đầu vào (Input)

CSV tick realtime gồm các cột:
- capture_time: thời điểm ghi nhận
- symbol: mã giao dịch (BTCUSDT)
- price: giá
- volume: khối lượng
- event_time: thời gian sự kiện (epoch ms)

---

## Các bước xử lý chính

### Làm sạch dữ liệu 
- Chuẩn hóa kiểu dữ liệu
- Loại bỏ giá trị null, giá ≤ 0, volume âm
- Lưu Parquet: btc_ticks_bronze_spark.parquet

### Resample Tick → 1 phút (OHLCV)
- open, high, low, close
- volume, tick_count
- Lưu Parquet & CSV

### Feature Engineering 
- return_1m
- ma_5, ma_10
- volatility_5
- label_up_1m

---

## Cách chạy

Yêu cầu:
- Linux
- Java 8+
- Apache Spark 3.x
- Python 3

Chạy:
spark-submit spark/tick_to_1m.py

---

## Kết quả
- Pipeline xử lý dữ liệu realtime hoàn chỉnh
- Dữ liệu tối ưu cho Spark & ML
- Sẵn sàng cho mô hình dự đoán


