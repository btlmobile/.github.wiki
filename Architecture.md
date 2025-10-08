# 🧩 System Architecture – SeaWhisper

## Tổng quan
SeaWhisper sử dụng kiến trúc **microservices** kết hợp **AI sentiment analysis** để kiểm duyệt nội dung.

---

## Mô hình hệ thống

```text
Mobile App (React Native)
        ↓
API Gateway (FastApi)
        ↓
 ├── Auth Service (ẩn danh hóa user)
 ├── Bottle Service (CRUD bottles)
 ├── Match Service (random pairing)
 ├── AI Filter Service (sentiment/toxicity)
        ↓
Database: MySQL
```