# DGA Preprod Tester

รายงานผลทดสอบระบบ Municipal บนเว็บ Preprod ของ DGA

**เว็บที่ทดสอบ:** [preprod-localgov.egov.go.th/municipal](https://preprod-localgov.egov.go.th/municipal)
**ดูรายงาน:** [dga-os-update-preprod.vercel.app](https://dga-os-update-preprod.vercel.app)

## รายงาน

รายงานแยกเป็น 5 หน้า พร้อมเมนูด้านบนและภาพหลักฐาน:

- `index.html` — ผลตามเมนูเว็บ พร้อมตารางละเอียดและภาพหลักฐาน
- `qa.html` — QA Report และสรุป Flow
- `bug.html` — บั๊กที่เคยพบ พร้อมสถานะ Fixed และวิธีแก้
- `images.html` — ภาพหลักฐานที่ตรงกับเคส และภาพดิบทั้งหมดที่ถ่าย
- `detail.html` — รายละเอียดครบทุกเคส

## ผลล่าสุด

- เคสหลัก: 58 เคส ผ่านทั้งหมด
- Smoke test Module: 21 Module ผ่าน
- Smoke test เมนูย่อย: 51 เมนู ผ่าน
- ไม่ผ่าน: 0
- ผ่านบางส่วน: 0
- ออกใบอนุญาตจริง: 7 ใบ

การนับรายการละเอียดจะแสดงในหน้า `index.html` โดยแยกจากจำนวนเคส เพื่อไม่ให้สับสนระหว่างจำนวนขั้นตอนกับจำนวนเคส

## ขอบเขต

ทดสอบเฉพาะ Desktop ไม่รวม Mobile viewport ตามขอบเขตที่กำหนด

ใช้ข้อมูลทดสอบขึ้นต้นด้วย `AUTOTEST` และลบเฉพาะข้อมูลที่สร้างเอง
