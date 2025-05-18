Welcome to the smart-data-assistant-project wiki!

✅ Phase 1: Data Pipeline (ง่ายและเร็วสุด)
* เตรียม mock dataset (เช่น sales_data.csv)
* เขียน Python script โหลดเข้า DuckDB
* ทดสอบ query ข้อมูล → ใช้งานได้

✅ Phase 2: Metadata Catalog (DataHub)
* รัน Docker Compose สำหรับ DataHub
* ลงทะเบียน dataset ที่ ingest ไป
* ใส่ metadata เช่น description, tags, owner
* ใช้ lineage explorer ใน UI

✅ Phase 3: AI Assistant (LangChain + Streamlit)
* สร้างหน้า UI ให้ user พิมพ์คำถาม
* เขียน prompt + LangChain ใช้ LLM แปลงเป็น SQL
* Query DuckDB → ตอบคำถาม → แสดงผล
* Bonus: ดึง metadata จาก DataHub มาช่วย context ใน prompt

⏩ Phase 4 (Optional Advanced):
* เพิ่ม Airflow เพื่อ schedule pipeline
* เพิ่ม GitHub Actions เพื่อ run CI/CD เช่น test DAG หรือ deploy model
* เพิ่ม Smart Question Suggestion โดยใช้ lineage API ของ DataHub