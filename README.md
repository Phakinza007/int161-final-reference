# INT161 Final Reference

[เปิดคู่มือเว็บแบบออฟไลน์](index.html) โดยดับเบิลคลิก `index.html` จาก Finder ได้เลย

ชีตสรุปภาคปฏิบัติจากโครงเทมเพลตสอบและโจทย์ `/brands` ที่ฝึก ใช้ทวนก่อนสอบและเปิดในภาคปฏิบัติหากกติกาที่อาจารย์แจ้งอนุญาต ส่วนข้อกาเป็น Close Book ตามประกาศรายวิชา

## เปิดไฟล์ไหนก่อน

| งาน | ไฟล์ในเทมเพลต |
| --- | --- |
| ตั้งค่า DB และเตรียม model | `.env`, `prisma7.config.ts`, `src/configs/prisma-client.js`, `prisma/schema.prisma` |
| วางกฎ Zod | `src/schemas/common-schema.js`, `src/schemas/sample-zod-schema.js` |
| ต่อ validation และอ่านค่า | `src/routes/sample-route.js` |
| กรอง แบ่งหน้า และดึง relation | `src/services/example-service.js` |
| เช็ก response และ error | `src/routes/api-response.js`, `src/middlewares/error-handler.js` |
| mount route และ error handler | ไฟล์ `src/app-for-*.js` |

## 1. เชื่อม DB

- ใช้ค่าฐานข้อมูลที่โจทย์ให้ `prisma7.config.ts` ใช้ `DATABASE_URL` ส่วน runtime adapter ใน `src/configs/prisma-client.js` ใช้ `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` และ `DB_NAME`
- ถ้าโจทย์ให้ฐานที่มีตารางอยู่แล้ว ใช้ `npx prisma db pull --config prisma7.config.ts` แล้วตรวจชื่อ model, field และ relation ก่อนเขียน service
- หลังเตรียม schema ให้ generate client ด้วย `npx prisma generate --config prisma7.config.ts` และรันไฟล์ app ตามชื่อที่ได้

## 2. Zod และ Express

| ข้อมูลเข้า | คู่ที่ส่งให้ `validate()` | อ่านค่าที่ผ่านแล้ว |
| --- | --- | --- |
| `GET /items?page=2` | `query: itemQuerySchema` | `res.locals.input.query` |
| `GET /items/1` | `params: idParamsSchema` | `res.locals.input.params.id` |
| `POST /items` | `body: itemCreateSchema` | `res.locals.input.body` |

`PUT /items/:id` สามารถใส่ `params` และ `body` ใน `validate({ ... })` ครั้งเดียว ชื่อ `itemQuerySchema` และ `itemCreateSchema` เป็นชื่ออ้างอิง ให้ใช้ schema ที่ตรงโจทย์

## 3. Prisma และ Pagination

- สร้าง `where` จากตัวกรองที่มีค่า เช่น `where.name = { contains: name }`
- ใช้ `orderBy: { id: "asc" }`, `skip: (page - 1) * limit` และ `take: limit`
- ใช้ `count({ where })` ด้วยตัวกรองชุดเดียวกับ `findMany()` เพื่อได้จำนวนทั้งหมดก่อนแบ่งหน้า
- ดึง relation ด้วย `include` และใช้ `select` ด้านในเพื่อเลือกฟิลด์ เช่น `include: { products: { select: { id: true, name: true } } }` ชื่อ relation ต้องตรงกับ Prisma schema
- ในเทมเพลต `apiResponse(res, objects, { page, size: limit, totalItems })` ใช้ `size` คำนวณจำนวนหน้า
- เทมเพลตคำนวณ `hasNextPage` ด้วย `page >= totalPages` ให้เช็กสัญญา response ในโจทย์ ถ้าหมายถึงมีหน้าถัดไป เงื่อนไขคือ `page < totalPages`

## 4. เช็กผลใน Postman

| ลองอะไร | ผลจากโจทย์ซ้อม |
| --- | --- |
| `GET /brands?page=2&limit=5` | `200` รายการชุดที่ 2 เลข ID เรียงและมี relation ตามที่โจทย์ขอ |
| `GET /brands/abc` | `400` จาก Zod อ่าน top-level `code` เป็น `VALIDATION_FAILED` |
| `GET /brands/999999` | `404` จาก `AppError` เมื่อ `findUnique()` คืน `null` อ่าน `error.code` เป็น `NOT_FOUND` |
| `GET /brands/1` | `200` พร้อมข้อมูลแบรนด์ ใน service ต้อง `return row` หลังเช็ก `null` |
| `POST /brands` โดยขาดฟิลด์บังคับ | `400` ก่อนเรียก service |
| `POST /brands` โดยส่งข้อมูลครบและชื่อใหม่ | `201` และสร้างแถวในฐานฝึก |

ก่อนเช็ก exception ให้ mount route แล้วตามด้วย `app.use(errorHandler)` ในไฟล์ app

[แผนเติมคู่มือและชุดทดสอบ](docs/superpowers/plans/2026-12-07-int161-final-reference.md)
