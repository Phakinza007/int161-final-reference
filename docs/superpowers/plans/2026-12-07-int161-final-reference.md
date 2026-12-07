# INT161 Final Reference Implementation Plan (Updated)

**Goal** — ชุดอ้างอิงออฟไลน์ภาษาไทยสำหรับสอบปลายภาค INT161 ที่ค้นเจอภายใน 5 วินาทีเมื่อเปิดครึ่งจอคู่ WebStorm

**Architecture** — ยุบคู่มือภาคปฏิบัติทั้งหมดลงใน `index.html` ไฟล์เดียว (Single-file Offline Cockpit) แทนการแยกไฟล์ `.md` หลายไฟล์เพื่อลดเวลาสลับหน้าต่างในห้องสอบ พร้อม Postman collection สำหรับ smoke test และแยก `theory-cram.html` สำหรับอ่านทวนข้อกา Closed Book ก่อนเข้าสอบ

**Tech Stack** — Standalone HTML/CSS/JS (Zero CDN), Express 5, Prisma 7 (`@prisma/adapter-mariadb`), MySQL, Zod v4, Postman v2.1

## รายการงานและสถานะ

1. [x] รวมคู่มือภาคปฏิบัติทั้งหมดลง [`index.html`](../../../index.html) ครบ P0 + P1:
   - Exam-Day 10-Min Launch Checklist (ติ๊กจำสถานะได้)
   - Error Triage 14 อาการเสียจริง (BigInt, `snake_case`/`@map`, `include` vs `select`, ลืม `...paginationFields`, `priceSchema` string-only, ลืม `app.use(errorHandler)`, สลับ argument `AppError`, `size` vs `limit`, `hasNextPage`, `415`, `DB_RSA_PUBLIC_KEY`/pool timeout)
   - `app-for-*.js` + DB/Prisma 7 setup + สูตร `@map`
   - Zod v4 Cookbook ครบทุก helper ใน `common-schema.js`, `brand-schema.js`, `product-schema.js` (รวม `.refine()`/`.transform()` และเตือน Zod v4 ไม่มี `.deepPartial()`)
   - Complete CRUD (`GET /`, `GET /:id`, `POST /`, `PUT /:id`, `PATCH /:id`, `DELETE /:id`) ทั้ง route และ service ครบทุก import
   - Filtering (`where` operators, `OR`/`NOT`), Dynamic `orderBy`, `$transaction([findMany, count])`, `select` DTO + Flatten relation (`.map(...)`)
   - Exception Contract Matrix (`400`, `404`, `409`, `415`, `500`, `P2002`, `P2003`, `P2025`)
   - Recipe-level live search (`/` / `⌘K` / `Esc`), Category filter chips, Auto-reset copy button, JS/Prisma/JSON/Shell highlighter, Split-screen (~700px) และ Print CSS
2. [x] สร้าง [`postman/INT161-Practice.postman_collection.json`](../../../postman/INT161-Practice.postman_collection.json) 17 เคสพร้อม assertions ครบ `200/201/204/400/404/409/415`
3. [x] สร้าง [`theory-cram.html`](../../../theory-cram.html) ชีตทวนข้อกา 60 ข้อ (Closed Book — อ่านก่อนเข้าสอบ) ครบ 4 บทหลัง Midterm + 15 Flashcards
4. [x] ซิงก์ [`README.md`](../../../README.md) ให้ตรงไฟล์และโครงสร้างล่าสุด
