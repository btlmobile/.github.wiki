# System Architecture – SeaWhisper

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
        ↓
Database: Redis
```