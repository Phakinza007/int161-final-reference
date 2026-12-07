# INT161 Final Reference (Offline Exam Cockpit)

ชุดคู่มือออฟไลน์สำหรับสอบปลายภาค INT161 Basic Backend Development (Express 5 · Prisma 7 · MySQL · Zod v4 · Error Handler · Postman)

## ไฟล์ทั้งหมดในชุดนี้

| ไฟล์ | ใช้ทำอะไร | เปิดในห้องสอบได้ไหม |
| --- | --- | --- |
| [`index.html`](index.html) | **คู่มือภาคปฏิบัติไฟล์เดียวจบ (Offline 100%)** ดับเบิลคลิกเปิดในเบราว์เซอร์ได้ทันที มี Search คีย์ลัด `/`, Category Chips, 10-Step Checklist, Error Triage, สูตร `@map` แก้ `snake_case`, Zod v4 Cookbook, CRUD ครบ 6 endpoints, `$transaction` + DTO flatten และ Copy-Ready code | เปิดใช้ใน **ภาคปฏิบัติ** (ช่วงโหลดข้อมูล 15 นาทีแรกตามกติกาอาจารย์) |
| [`postman/INT161-Practice.postman_collection.json`](postman/INT161-Practice.postman_collection.json) | ชุดทดสอบ Postman 17 เคสครบทุกสถานะ (`200`, `201`, `204`, `400`, `404`, `409`, `415`) ใช้ตัวแปร `{{base_url}}` และ `{{resource}}` | Import เข้า Postman เพื่อ Smoke Test |
| [`theory-cram.html`](theory-cram.html) | **ชีตทวนข้อกา 60 ข้อ** (Prisma ORM, JWT/JWKS Auth & RBAC/PBAC/ABAC, Zod Validation, Offset vs Cursor Pagination + 15 Flashcards) | **อ่านทวนก่อนเข้าสอบเท่านั้น** (ข้อกาเป็น **Close Book** ห้ามเปิดในห้องสอบ) |

## จุดสำคัญที่ต้องเช็กใน 10 นาทีแรกของภาคปฏิบัติ

1. ตั้งค่า credentials DB ให้ครบ **ทั้ง 2 จุด**: `DATABASE_URL` + `DB_*` (รวม `DB_RSA_PUBLIC_KEY` ถ้าฐานสอบใช้) ใน `.env` และเช็ก fallback ใน `src/configs/prisma-client.js`
2. รัน `npx prisma db pull --config prisma7.config.ts` แล้วเปิด `prisma/schema.prisma` เช็กว่าฟิลด์เป็น `snake_case` หรือไม่ — ถ้าโจทย์ใช้ `camelCase` ให้เติม `@map("...")` และตั้งชื่อ relation ให้ตรง แล้วรัน `npx prisma generate --config prisma7.config.ts`
3. ตรวจ `src/app-for-*.js`: ต้องมี `app.use(express.json())`, `app.set("json replacer", ...)` สำหรับ `BigInt`, mount route ตาม path ในโจทย์ และวาง `app.use(errorHandler)` **หลังทุก route**
4. ตรวจ `src/routes/api-response.js`: `paginate()` รับ `{ size, page, totalItems }` (ส่ง `size: query.limit`) และเช็ก `hasNextPage` ว่าโจทย์ต้องการ `page < totalPages` หรือไม่ (ในเทมเพลตเดิมเขียน `page >= totalPages`)
5. ตรวจ Zod Schema: เทมเพลตใช้ **Zod v4** (`z.strictObject`, `z.iso.date()`, `z.url()`), อย่าลืม `...paginationFields` ใน Query Schema, และระวัง `priceSchema` ใน `common-schema.js` รับเฉพาะ `string` (ส่ง number จะได้ 400)

[บันทึกแผนและการอัปเกรด](docs/superpowers/plans/2026-12-07-int161-final-reference.md)
