# INT161 Final Reference Implementation Plan

> **For agentic workers:** ใช้ `superpowers:executing-plans` เมื่อลงมือทำรายการที่เหลือ

**Goal** — ทำ repo อ้างอิงภาษาไทยสำหรับซ้อมและค้นคำสั่งภาคปฏิบัติ INT161 ได้เร็ว

**Architecture** — ใช้ README เป็นหน้าค้นตามงานและชื่อไฟล์ คู่มือกับชุดทดสอบใช้โจทย์ `/brands` เดิมและข้อมูลฝึก การเปรียบเทียบกับเทมเพลตสอบอ้างจากไฟล์ที่ผู้เรียนได้รับ

**Tech Stack** — Markdown, Express, Prisma, MySQL, Zod และ Postman

**Spec** — [README](../../../README.md) และหัวข้อภาคปฏิบัติที่ประกาศ ได้แก่ Pagination, Data Filtering, Relations, Input Validations และ Exception Handler

## ขอบเขต

- ใช้ข้อมูลตัวอย่างกับฐานฝึก แยกออกจากข้อมูลเชื่อมต่อและไฟล์แจกประจำตัว
- โค้ดตัวอย่างในคู่มือระบุไฟล์และฟังก์ชันปลายทางทุกครั้ง
- คู่มือระบุเงื่อนไขสอบตามประกาศ โดยข้อกาเป็น Close Book

## งานและเกณฑ์ผ่าน

1. [x] สร้าง `README.md` เป็นหน้าเปิดเร็ว มีผังไฟล์ DB, Zod, Prisma, response และตารางเทส
2. [ ] ทำ `guides/01-db-setup.md` ให้ตรวจ CLI กับ runtime แยกกัน ระบุขั้นตรวจ model และ generated client เทสกับ MySQL ฐานฝึกโดยเรียก endpoint รายการแล้วได้ 200
3. [ ] ทำ `guides/02-get-list.md` ให้เดินจาก query ผ่าน `where`, `findMany`, `count`, `include/select` ไปถึง `apiResponse` เทสหน้า 1 และ 2 ได้คนละชุด ผลนับตรงกับตัวกรอง และ metadata สื่อว่ามีหน้าถัดไปเฉพาะเมื่อหน้าปัจจุบันยังไม่ถึงหน้าสุดท้าย
4. [ ] ทำ `guides/03-validation-errors.md` ให้เห็นโค้ดตรง route และ service ของ GET รายตัวกับ POST เทส ID ผิดรูปแบบได้ 400, ID ถูกแต่หาไม่เจอได้ 404, ID ที่มีอยู่ได้ 200 และ POST body ไม่ครบได้ 400
5. [ ] เพิ่ม `postman/INT161-Practice.postman_collection.json` ใช้ `base_url` สำหรับฐานฝึก ตั้ง assertion ให้ตรวจสถานะและฟิลด์สำคัญของผลลัพธ์ นำเข้า Postman ได้ และทดสอบทั้งกรณีสำเร็จกับผิดรูปแบบ
6. [ ] เพิ่ม `practice/01-brands.md` เป็นโจทย์รวมที่ให้เติมเอง มีไฟล์เป้าหมายและผลคาดหวังครบ ตั้งแต่ DB/Prisma readiness ไปจนถึง `400` และ `404`
