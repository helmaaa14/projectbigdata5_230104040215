# Praktikum 5 - Big Data Analytics & Use Case (Decision-Oriented System)

**Nama:** Helma Afifah
**NIM:** 230104040215
**Mata Kuliah:** Big Data Technology
**Dosen:** Muhayat, M.IT
**Tahun:** 2026

## Deskripsi
Implementasi Smart Transportation Pipeline menggunakan Spark Structured Streaming,
Analytics Engine, Alert System, dan Real-Time Dashboard Streamlit.

## Pipeline
Trip Generator → stream_data/transportation → Spark Streaming → Parquet → Dashboard

## Cara Menjalankan

### Terminal 1 - Spark Streaming
```bash
spark-submit scripts/transportation/streaming_trip_layer.py
```

### Terminal 2 - Trip Generator
```bash
python3 scripts/transportation/trip_generator.py
```

### Terminal 3 - Dashboard
```bash
streamlit run dashboard/dashboard_transportation.py
```

## Teknologi
- Apache Spark (PySpark) - Stream Processing
- Parquet - Data Lake Storage
- Streamlit - Real-Time Dashboard
- Python Analytics Engine
- Alert System
