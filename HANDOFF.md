# HANDOFF — ระบบติดตาม PR/PO (ทำต่อบนคอม)

วันที่: 30 พ.ย. 2569

## โปรเจคนี้คืออะไร
ระบบติดตามสถานะ PR/PO ประกอบด้วย **หน้าแดชบอร์ด** ให้คนทั้งบริษัทเปิดดูจากมือถือว่าของที่ตัวเองขอถึงขั้นไหนแล้ว และ **หน้าบันทึก** ให้คนเปิด PR/PO อัปเดตสถานะของแต่ละเลขได้ง่าย
เก็บข้อมูลใน Google Sheets ผ่าน Google Apps Script (GAS) และฝากหน้าเว็บบน Cloudflare Pages

## สถานะตอนนี้
- สเปคเฟส 1 **อนุมัติแล้ว** (ดู spec.md)
- ธีม UI อิงเว็บ Ewebot **ยืนยันแล้ว**
- สัญญากลางทางเทคนิค **เขียนเสร็จแล้ว** (docs/CONTRACT.md)
- **ยังไม่มีโค้ดเลย** — เคยสั่งสร้างแล้ว แต่เดย์สั่งหยุดก่อนมีไฟล์โค้ดใดๆ จึงย้ายมาทำต่อบนคอม
- ฟังก์ชันแจ้งเตือน LINE **ตัดออกถาวร** ตามคำสั่งเดย์ (ไม่ต้องทำในเฟสใดๆ)

## เตรียมคอม (ครั้งเดียว)
1. ติดตั้ง **Git**, **Node.js LTS** (ใช้รัน test) และ **Claude Code**
2. ดึงโปรเจคลงเครื่อง
   ```
   git clone https://github.com/warawootkhatsongkram-lang/PR-PO.git
   cd PR-PO
   git checkout claude/brave-dirac-dqsvcz
   ```
3. เปิด terminal ในโฟลเดอร์ `PR-PO` แล้วพิมพ์ `claude`
4. ฐานสินค้าต้องใช้ repo Layout-itail (ดึงไว้ข้างๆ โฟลเดอร์ PR-PO)
   ```
   git clone https://github.com/warawootkhatsongkram-lang/Layout-itail.git
   cd Layout-itail
   git checkout claude/quirky-mayer-38nugd
   ```
   - ไฟล์ `LAY_OUT_02.xlsx` ชีต "สินค้า" คอลัมน์ MATERIAL CODE / DESCRIPTION / UNIT มี 2,814 แถว
   - มีแถว Grand Total ท้ายไฟล์ที่ต้องตัดทิ้ง
   - มี 1 แถวที่ชื่อว่าง และ 2 แถวที่หน่วยว่าง

## ไฟล์สำคัญ
| ไฟล์ | ใช้ทำอะไร |
|---|---|
| CLAUDE.md | กฎการทำงาน |
| MEMORY.md | ความจำของโปรเจค |
| spec.md | สถานะโปรเจค + สเปคเฟส 1 |
| docs/CONTRACT.md | สัญญาเทคนิค (API / สถานะ / ล่าช้า / ธีม) ยึดตรงตัวอักษร |
| HANDOFF.md | ไฟล์นี้ — สรุปส่งต่อ + prompt เริ่มงาน |

## งานที่ต้องสร้าง (3 ก้อน แยกไฟล์กัน ทำขนานได้)

### ก้อน A — backend
- `gas/Code.gs`
  - `doGet` ส่งข้อมูลแดชบอร์ด / `doPost` รองรับทุก action ตาม CONTRACT
  - `setup()` สร้าง 6 ชีต เรียกซ้ำได้โดยไม่ทับข้อมูล
  - ใช้ LockService, timezone Asia/Bangkok, ตั้งคอลัมน์เป็น text format, มี `console.log` สำหรับ debug
- `web/data/products_layout.csv`
  - คอลัมน์ `code,name,unit` เข้ารหัส UTF-8 BOM
  - ตัดแถว Grand Total และแถวที่ชื่อว่างออก
- `SETUP.md` คู่มือ deploy ภาษาไทยทีละขั้น
  1. สร้าง Google Sheet
  2. เปิด Apps Script
  3. รัน `setup()` + อนุญาตสิทธิ์ (หน้าจอ unverified app)
  4. ใส่ PIN ในชีตตั้งค่า
  5. Deploy เป็น Web app: Execute as Me / Who has access: Anyone
  6. เอา URL ที่ได้ไปใส่ `web/config.js`
  7. Cloudflare Pages: อัปโหลดโฟลเดอร์ `web`
  8. เปิด `record.html` ใส่ PIN
  9. นำเข้าสินค้าจาก Layout
  - หมายเหตุ: แก้ `Code.gs` ทุกครั้งต้อง Manage deployments > Edit > New version
- `tests/gas_test.js` รันด้วย node + mock SpreadsheetApp ทดสอบ
  - login, createJob, transition ทุกเส้น
  - PO บังคับ, reason บังคับ, undo
  - PIN อ่านอย่างเดียว (read-only)
  - importProducts, addProduct (ได้ TMP-0001)
  - กรองงานที่จบเกิน 62 วัน
  - เลข 0 นำหน้าไม่หาย

### ก้อน B — แดชบอร์ด `web/index.html` (สาธารณะ)
- หัว blob สีคราม ขอบคลื่น ป้าย "PR / PO STATUS" หัวข้อ "ติดตามคำขอซื้อ" + ลิงก์ไปหน้าเจ้าหน้าที่
- การ์ด blob ส้มแดง "มี N งานล่าช้า" (ซ่อนเมื่อ 0)
- ตัวเลขสรุป 4 ช่อง: กำลังดำเนินการ / ล่าช้า / รอของ / ปิดแล้วเดือนนี้
- ค้นหาช่องเดียว + dropdown แผนก
- แท็บ pill: ทั้งหมด / ล่าช้า / รอของ / ปิดแล้ว (30 วัน)
- การ์ดงาน เรียงล่าช้าก่อน แล้วตาม needDate มีไอคอนสถานะ แถบ "ขั้น x/6" ป้ายล่าช้า + เหตุผล
- แตะกางแบบ FAQ เห็นรายการสินค้า + timeline
- cache ใน localStorage คีย์ `prpo.dash.v1`
- รีเฟรชอัตโนมัติทุก 5 นาที
- `?mock=1` (ข้อมูลจำลอง) และ `?debug=1`

### ก้อน C — หน้าบันทึก `web/record.html` + `web/config.js`
- หน้า PIN (เก็บใน sessionStorage คีย์ `prpo.session.v1`) — PIN อ่านอย่างเดียว = ปุ่มแก้ไข disabled
- รายการงานแบบพับ/กาง + ค้นหา + แท็บ ต้องทำ / ล่าช้า / ปิดแล้ว / ทั้งหมด
- ปุ่ม "ขั้นถัดไป →" (ถ้าถัดไปคือ PO_OPEN → ขึ้นฟอร์ม PO บังคับกรอก)
- ปุ่ม ของเข้าบางส่วน / ไม่อนุมัติ / ยกเลิก / ย้อนกลับ — เหตุผลบังคับ ใช้กล่องยืนยันของหน้าเว็บเอง **ห้ามใช้ alert/confirm**
- ฟอร์มสร้าง/แก้งาน: ค้นสินค้าจากรหัส/ชื่อ (ไม่เกิน 20 ตัวเลือก), ไม่เจอ → เพิ่มสินค้าใหม่, ปุ่ม + เพิ่มแผนก, datalist ชื่อผู้ขอ
- เมนูเครื่องมือ
  - นำเข้าสินค้าจาก Layout (CSV ในเว็บ)
  - นำเข้าจากไฟล์ Excel (SheetJS) ทีละ 500 แถว
  - Export CSV UTF-8 BOM — 1 แถวต่อ 1 รายการสินค้า
- `?mock=1` (PIN จำลอง: แก้ไข 1234 / อ่านอย่างเดียว 0000) และ `?debug=1`

## เกณฑ์ตรวจรับ (ถือว่าเสร็จเมื่อ)
- `node tests/gas_test.js` ผ่านหมด
- เปิด `index.html?mock=1` และ `record.html?mock=1` บนจอมือถือกว้าง 390px แล้วไม่มี error ไม่ล้นจอ ภาษาไทยไม่เพี้ยน
- เดินสถานะครบ 6 ขั้นในโหมด mock ได้
- ถ้ายังไม่ตั้ง config → ขึ้นกล่องแนะนำ ไม่พัง

## prompt สำหรับสั่ง Claude Code บนคอม
คัดลอกข้อความนี้ไปวางหลังพิมพ์ `claude`

```
อ่าน CLAUDE.md, MEMORY.md, spec.md, HANDOFF.md และ docs/CONTRACT.md ให้ครบ แล้วสร้างระบบ PR/PO เฟส 1 ตาม HANDOFF.md หัวข้อ "งานที่ต้องสร้าง" ทีละก้อน (A → C → B) ยึด docs/CONTRACT.md ตรงตัวอักษร ตรวจตามเกณฑ์ตรวจรับก่อนบอกว่าเสร็จ แล้วอัปเดต spec.md
```

หมายเหตุ: ถ้าใช้ `/ราคาถูก` ให้ Sonnet ทำ 3 ก้อนพร้อมกันได้ เพราะแต่ละก้อนไม่แตะไฟล์เดียวกัน

## สิ่งที่ยังค้างจากเดย์
- ตัวอย่างไฟล์ Excel ที่ใช้ติดตาม PR/PO อยู่ตอนนี้ 5–10 แถว เพื่อทำหน้า Import งานเก่า (ยังไม่อยู่ในงาน 3 ก้อนข้างบน)

## หลัง deploy เสร็จ
อัปความคืบหน้ากลับ repo
```
git add -A
git commit -m "..."
git push
```
