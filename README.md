🏥 AI Medical Assistant API
ระบบผู้ช่วยแพทย์อัจฉริยะด้วย FastAPI + Gemini API + YOLO
รองรับการวิเคราะห์ภาพทางการแพทย์, ระบบแชทให้คำปรึกษา, และฐานข้อมูลผู้ป่วย

📌 ฟีเจอร์หลัก
1. 🔍 วิเคราะห์ภาพทางการแพทย์ (YOLO)

วิเคราะห์ X-ray ด้วย YOLO classification

วิเคราะห์ ภาพเลือด (Blood Cells) ด้วย YOLO detection

ส่งคืนจำนวนเซลล์, ชนิดของเซลล์, และผลทำนายพร้อมความมั่นใจ

2. 🤖 แชทบอทปรึกษาการแพทย์ (Gemini API)

ใช้โมเดล gemini-2.0-flash-exp

บทสนทนาเป็นภาษาไทย

ให้ข้อมูลสุขภาพพื้นฐาน

จำกัดความยาวคำตอบเพื่อให้อ่านง่าย
รองรับ session chat

3. 🧬 จัดการข้อมูลผู้ป่วย (CSV Database)
แสดงสถิติผู้ป่วย (อายุเฉลี่ย, โรค, กรุ๊ปเลือด, เพศ)

ค้นหาผู้ป่วย:
ชื่อ
โรค
หมู่เลือด

4. 🧪 ระบบ API พร้อมใช้งานทันที
ใช้ FastAPI
เปิด CORS สำหรับ development

พร้อมหน้า docs:
👉 http://localhost:8000/docs

🚀 การติดตั้งและรันเซิร์ฟเวอร์
1) Clone โปรเจกต์
git clone <your-repo>
cd <project-folder>

2) ติดตั้ง Dependencies
pip install -r requirements.txt

3) ตั้งค่า Environment Variables
สร้างไฟล์ .env
GEMINI_API_KEY=YOUR_API_KEY

4) รันเซิร์ฟเวอร์
python backend_simple.py

ระบบจะรันที่
👉 http://localhost:8000
เอกสาร API
👉 http://localhost:8000/docs

🔌 รายการ API ทั้งหมด
1. ตรวจสอบเซิร์ฟเวอร์
GET /

2. วิเคราะห์ภาพ
POST /analyze
Parameters
ชื่อประเภทรายละเอียดfileUploadFileรูปภาพ X-ray หรือเลือดimage_typestring"xray" หรือ "blood"
ตัวอย่าง Response (X-ray)
{
  "success": true,
  "type": "xray",
  "result": "Pneumonia",
  "confidence": "92.4%"
}

3. แชทกับ AI
POST /chat
ชื่อประเภทรายละเอียดmessagestringข้อความจากผู้ใช้session_idstringตั้งชื่อ session

4. ลบประวัติแชท
GET /chat/clear/{session_id}

5. สถิติผู้ป่วย
GET /patient/stats

6. ค้นหาผู้ป่วย
POST /patient/search
ชื่อประเภทรายละเอียดsearch_querystringสิ่งที่ต้องการค้นหาsearch_typestring"name", "condition", "blood_type"

📁 โครงสร้างโปรเจกต์ที่แนะนำ
project/
│── backend_simple.py
│── models/
│     ├── xray_best.pt
│     ├── blood_best.pt
│── healthcare_dataset.csv
│── requirements.txt
│── .env
└── README.md

⚠️ หมายเหตุทางการแพทย์

ระบบนี้ทำเพื่อการศึกษา ไม่สามารถใช้แทนแพทย์จริงได้

ผลลัพธ์จาก AI อาจไม่แม่นยำ 100%

แนะนำให้ผู้ใช้พบแพทย์เพื่อวินิจฉัยจริงเสมอ
