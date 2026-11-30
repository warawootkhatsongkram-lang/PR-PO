# PR-PO เฟส 1 — สัญญากลาง (API / สถานะ / ล่าช้า / ธีม) — ยึดตรงตัวอักษร ห้ามเปลี่ยนเองโดยเดย์ไม่อนุมัติ

Repo: root ของโปรเจคนี้ (อ่าน spec.md ประกอบ — ถ้าขัดกับไฟล์นี้ ยึดไฟล์นี้)
ภาษา UI: ไทยทั้งหมด · ผู้ใช้หลักเปิดบนมือถือ (ทดสอบที่กว้าง 390px) · vanilla JS ไม่มี build step · comment ภาษาไทยสั้นๆ ตรงจุดซับซ้อน

## โครงไฟล์
```
gas/Code.gs                  ← backend (วางใน Apps Script ที่ผูกกับ Google Sheet)
web/index.html               ← แดชบอร์ด (สาธารณะ ไม่ต้อง PIN)
web/record.html              ← หน้าบันทึก (ต้อง PIN)
web/config.js                ← window.PRPO_CONFIG = { API_URL: 'วาง URL GAS web app ตรงนี้' };
web/data/products_layout.csv ← ฐานสินค้าจาก Layout-itail (code,name,unit) UTF-8 BOM
SETUP.md                     ← คู่มือ deploy ภาษาไทยทีละขั้น
tests/                       ← test ที่รันด้วย node ได้
```
Cloudflare Pages deploy เฉพาะโฟลเดอร์ `web/`

## สถานะ (key ใช้ในข้อมูล/โค้ด · label แสดงผล)
| key | label | ขั้น (step) |
|---|---|---|
| PR_OPEN | เปิด PR | 1 |
| PR_APPROVED | อนุมัติ PR | 2 |
| PO_OPEN | เปิด PO | 3 |
| WAITING | รอของ | 4 |
| PARTIAL | ของเข้าบางส่วน | 4 (แสดงแถบเท่าขั้น 4 + ป้าย "บางส่วน") |
| RECEIVED | ของเข้าคลัง | 5 |
| CLOSED | ปิดงาน | 6 |
| REJECTED | ไม่อนุมัติ | – (จบ) |
| CANCELLED | ยกเลิก | – (จบ) |

- ACTIVE = ทุกสถานะยกเว้น CLOSED, REJECTED, CANCELLED
- "ขั้นถัดไป": PR_OPEN→PR_APPROVED→PO_OPEN→WAITING→RECEIVED→CLOSED ; PARTIAL→RECEIVED
- PARTIAL: ไปได้จาก WAITING เท่านั้น (และจาก PARTIAL ไป PARTIAL ซ้ำได้เพื่ออัปเดตหมายเหตุ)
- REJECTED: ไปได้จาก PR_OPEN เท่านั้น
- CANCELLED: ไปได้จากทุกสถานะ ACTIVE
- PARTIAL / REJECTED / CANCELLED: ต้องมี reason (ไม่ว่าง) ไม่งั้น error
- ย้อนกลับ (action `undoStatus`): กลับไปสถานะ `from` ของแถวประวัติล่าสุดของงานนั้น (ใช้แก้กดพลาด) — ทำไม่ได้ถ้าไม่มีประวัติ
- เข้าสู่ PO_OPEN: ต้องมี poNo (ไม่ซ้ำกับงานอื่น), poDate, supplier, dueDate ครบ (ส่งมากับ setStatus ใน `fields` หรือมีอยู่แล้วในงาน) ไม่งั้น error

## วันที่
- เก็บ/ส่งเป็นสตริง `YYYY-MM-DD` (ค.ศ.) เวลา timestamp เป็น ISO string
- แสดงผลเป็น พ.ศ. รูปแบบ `30 พ.ย. 69` (ย่อ) — วันนี้คิดตามเวลาไทย Asia/Bangkok
- statusSince = `YYYY-MM-DD` วันที่เข้าสถานะปัจจุบัน

## ป้ายล่าช้า (ฟังก์ชันเดียวกันทั้ง 2 หน้า — คัดลอกให้ตรงกัน)
```js
// คืน [] ถ้าไม่ล่าช้า หรือรายการเหตุผลภาษาไทย
function lateReasons(job, today, staleDays) {   // today = 'YYYY-MM-DD'
  const ACTIVE = !['CLOSED','REJECTED','CANCELLED'].includes(job.status);
  if (!ACTIVE) return [];
  const r = [];
  const d = (a,b) => Math.round((Date.parse(b) - Date.parse(a)) / 86400000); // จำนวนวัน a→b
  if (job.needDate && today > job.needDate) r.push('เลยวันที่ต้องการใช้ ' + d(job.needDate, today) + ' วัน');
  if (job.dueDate && today > job.dueDate && job.status !== 'RECEIVED') r.push('เลยกำหนดส่ง ' + d(job.dueDate, today) + ' วัน');
  if (job.statusSince && d(job.statusSince, today) > staleDays) r.push('ค้างสถานะเดิม ' + d(job.statusSince, today) + ' วัน');
  return r;
}
```

## Google Sheets (GAS สร้างให้อัตโนมัติด้วยฟังก์ชัน `setup()`)
| ชีต | หัวคอลัมน์ (แถว 1 ตรงตัว) |
|---|---|
| งาน | id, prNo, prDate, requester, dept, needDate, note, poNo, poDate, supplier, dueDate, status, statusSince, statusReason, createdAt, updatedAt |
| รายการ | jobId, code, name, qty, unit |
| ประวัติ | at, jobId, from, to, note |
| สินค้า | code, name, unit, source |
| แผนก | name |
| ตั้งค่า | key, value  — แถว: editPin / readPin / staleDays(=7) |
- id งาน = `J` + yyyyMMddHHmmss + 3 หลักสุ่ม · source สินค้า = `Layout` หรือ `เพิ่มเอง`
- เก็บทุก cell ที่เป็นรหัส/เลขเอกสาร/วันที่ เป็นข้อความ (setNumberFormat('@') ทั้งคอลัมน์) กัน Sheets แปลงเลข 0 นำหน้าหาย/แปลงเป็นวันที่

## API (GAS web app, Execute as: Me, Who has access: Anyone)
### อ่านสาธารณะ: `GET {API_URL}?action=dashboard`
คืน `{ ok:true, serverToday:'YYYY-MM-DD', staleDays:7, depts:[...], jobs:[Job...] }`
- jobs = งาน ACTIVE ทั้งหมด + งานจบ (CLOSED/REJECTED/CANCELLED) ที่ statusSince ภายใน 62 วันล่าสุด
### อื่นๆ: `POST {API_URL}` body = JSON string, header `Content-Type: text/plain;charset=utf-8` (กัน CORS preflight)
ทุก request มี `{ action, pin, ... }` · ทุก response `{ ok:true, ... }` หรือ `{ ok:false, error:'ข้อความไทย' }` (HTTP 200 เสมอ)
| action | สิทธิ์ | input เพิ่ม | output |
|---|---|---|---|
| login | read/edit | – | role: 'edit' หรือ 'read' |
| listAll | read/edit | – | serverToday, staleDays, depts, jobs (ทั้งหมดไม่จำกัดวัน) |
| products | read/edit | – | products:[{code,name,unit,source}] |
| createJob | edit | job:{prNo,prDate,requester,dept,needDate,note,items:[{code,name,qty,unit}]} | job (สถานะเริ่ม PR_OPEN + ประวัติ from '' → PR_OPEN) |
| updateJob | edit | id, fields:{ฟิลด์งานใดก็ได้ ยกเว้น id/status/statusSince/createdAt}, items?:[...] (ถ้าส่ง = แทนที่รายการทั้งหมด) | job |
| setStatus | edit | id, status, reason?, fields? (เช่น ข้อมูล PO) | job |
| undoStatus | edit | id | job |
| addDept | edit | name | depts |
| addProduct | edit | code?, name, unit | product (code ว่าง → GAS ออกรหัส `TMP-0001` เรียงต่อ) |
| importProducts | edit | rows:[{code,name,unit}] (ส่งทีละ ≤500 แถว) | added, updated, skipped |
- Job (ทุกที่ที่คืนงาน) = ทุกคอลัมน์ชีตงาน + `items:[{code,name,qty,unit}]` + `history:[{at,from,to,note}]` (เรียงเก่า→ใหม่)
- PIN ผิด → `{ok:false,error:'PIN ไม่ถูกต้อง'}` · read PIN เรียก action ของ edit → `{ok:false,error:'PIN นี้อ่านได้อย่างเดียว'}` · ถ้า editPin/readPin ในชีตยังว่าง → `{ok:false,error:'ยังไม่ได้ตั้ง PIN ในชีต ตั้งค่า'}`
- createJob: prNo ซ้ำ → error · ต้องมี prNo, prDate, requester, dept, items ≥1 (แต่ละรายการ name ไม่ว่าง qty > 0)
- importProducts: code ที่มีอยู่แล้ว source=`เพิ่มเอง` → ข้าม (skipped) · มีอยู่ source=`Layout` → อัปเดตชื่อ/หน่วย (updated) · ไม่มี → เพิ่ม source=`Layout` (added) · แถวที่ code หรือ name ว่าง → skipped
- ทุก action ที่เขียน: ใช้ LockService.getScriptLock() + บันทึก updatedAt
- เปลี่ยนสถานะทุกครั้ง: เพิ่มแถวในชีตประวัติ + อัปเดต status, statusSince(=วันนี้ไทย), statusReason(=reason หรือ '')

## ธีม (ใช้ CSS variables ชื่อนี้ตรงตัวทั้ง 2 หน้า)
```css
:root{
  --navy:#2B2E5F; --indigo:#5B63B7; --orange:#E8692C; --late:#E4472F;
  --bg:#F7F7FC; --card:#FFFFFF; --line:#E6E6F0; --muted:#7A7C99;
  --mint:#BFE8DC; --peach:#F6C9A8; --lilac:#DCDDF5;
  --radius:16px; --shadow:0 8px 24px rgba(43,46,95,.08);
}
```
- ฟอนต์ Google Fonts: Prompt (600,700) หัวข้อ · Sarabun (400,600) เนื้อหา
- ป้ายเล็กเหนือหัวข้อ: ตัวพิมพ์ใหญ่/ตัวเล็ก 11–12px letter-spacing .12em สี --muted
- ปุ่มหลัก: พื้น --orange ตัวขาว มุม 10px **1 ปุ่มหลักต่อหน้าจอ** · ปุ่มรอง: ขอบบาง 1.5px --navy พื้นโปร่ง ตัวพิมพ์เล็ก
- ป้ายล่าช้า: แคปซูล พื้น --late ตัวขาว นำหน้าด้วย ⚠ (ต่างจากปุ่มด้วยทรงแคปซูล)
- แถบความคืบหน้า: เส้นบาง 4px พื้น --line ส่วนที่ผ่าน --orange + ตัวเลข "ขั้น x/6" ท้ายแถบ
- แท็บกรอง pill: ตัวที่เลือก = ป้ายพื้น --orange ตัวขาว · ที่ไม่เลือก = ตัวหนังสือ --muted
- รายการพับ-กาง (แบบ FAQ): เส้นคั่นบาง --line, ข้อที่กางหัวข้อเป็นสี --late, เครื่องหมาย + / –
- การ์ดหัวทรง blob สี --indigo ตัวขาว + ขอบล่างโค้งคลื่น (SVG) + ลายจุด/× ตกแต่งจางๆ เฉพาะส่วนหัว
- ไอคอนสถานะ: SVG เส้นบาง inline วางบนวง blob สีพาสเทล (--mint/--peach/--lilac)
- ปุ่ม/ช่องกรอกสูงอย่างน้อย 44px (นิ้วกดง่าย)
- ห้ามใช้ framework (React/Vue/Tailwind) · CDN ที่อนุญาต: Google Fonts, SheetJS `https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js` (เฉพาะหน้าบันทึก)

## การเชื่อม API ฝั่งหน้าเว็บ
- `<script src="config.js"></script>` แล้วใช้ `window.PRPO_CONFIG.API_URL`
- ถ้า API_URL ยังเป็นค่าเริ่มต้น/ว่าง → แสดงกล่องแนะนำ "ยังไม่ได้ตั้งค่า API_URL ใน config.js (ดู SETUP.md)" แทนการพัง
- โหมดทดสอบ: `?mock=1` → ไม่เรียก API จริง ใช้ข้อมูลสมมติในไฟล์ (≥8 งาน ครอบคลุมทุกสถานะ มีงานล่าช้าอย่างน้อย 2 แบบ) — ใช้ตอน demo/ทดสอบ
- `?debug=1` → แผง DEBUG มุมจอ (ซ่อน default) แสดง API_URL, request/response ล่าสุด, เวลาโหลด
- fetch error/timeout 30 วิ → ข้อความไทยบอกผู้ใช้ + ปุ่มลองใหม่ (ห้ามกลืน error เงียบ)
