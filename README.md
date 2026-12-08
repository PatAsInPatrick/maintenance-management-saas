# เสี่ยซ่อมให้ (Sia Sorm Hai)

> แจ้งปุ๊บ เสี่ยจัดช่างให้ปั๊บ

หน้าเว็บสรุปโปรเจกต์ **เสี่ยซ่อมให้** — Maintenance Management SaaS ระบบบริหารงานซ่อมบำรุง (CMMS) บนคลาวด์ ที่เก็บค่าบริการแบบ subscription

🔗 **ดูหน้าเว็บ:** https://patasinpatrick.github.io/maintenance-management-saas/

## Description

เสี่ยซ่อมให้ (Sia Sorm Hai) คือ Maintenance Management SaaS ระบบบริหารงานซ่อมบำรุงบนคลาวด์สำหรับโรงงาน SME อาคาร โรงแรม และองค์กรที่มีเครื่องจักรหรืออุปกรณ์ต้องดูแล ผู้ใช้แจ้งซ่อมผ่าน QR code หรือ LINE แล้วระบบจะสร้าง work order และส่งให้ช่างผ่าน mobile app ช่างอัปเดตสถานะ แนบรูป และบันทึกอะไหล่ที่ใช้ ระบบตั้งรอบ PM ให้อัตโนมัติ ตัดสต็อกอะไหล่ และสรุป KPI เช่น downtime, MTTR, MTBF ให้ผู้บริหาร รายได้มาจากค่าสมาชิกรายเดือนตามแพ็กเกจ ค่า setup และ add-on คาดว่าจะคืนทุนภายในประมาณ 1.5–3 ปี

## ระบบทำงานอย่างไร

1. **แจ้งซ่อม:** สแกน QR ที่ตัวเครื่อง หรือแจ้งผ่าน LINE หรือเว็บ
2. **สร้าง work order:** ระบบจัดลำดับความสำคัญ แล้วหัวหน้ามอบงานให้ช่าง
3. **ช่างลงมือ:** รับงานบน app ถ่ายรูป เบิกอะไหล่ และบันทึกเวลา
4. **ปิดงาน:** ผู้แจ้งยืนยัน แล้วระบบเก็บประวัติไว้กับ asset
5. **วิเคราะห์:** ดู dashboard ค่าใช้จ่าย, downtime, MTTR และ MTBF

นอกจากนี้ระบบจะสร้างงาน Preventive Maintenance (PM) ล่วงหน้าตามรอบเวลา หรือตามชั่วโมงการใช้งาน

## หัวข้อในหน้าเว็บ

| หัวข้อ | เนื้อหา |
|---|---|
| คืออะไร | นิยาม CMMS แบบ SaaS และ flow การทำงาน 5 ขั้น |
| เพื่อใคร | ปัญหาที่ทีมซ่อมบำรุงเจอ: งานหลุด, เครื่องเสียกะทันหัน, อะไหล่ขาดหรือล้น, ไม่มีข้อมูลไว้ตัดสินใจ |
| กลุ่มเป้าหมาย | โรงงาน SME, อาคาร/คอนโด, โรงแรม, โรงพยาบาล, สถานศึกษา, ร้านค้าแบบเครือข่าย |
| Modules | 11 modules แบ่งเป็น Core, Pro และ Add-on |
| Business Model | Business Model Canvas ครบ 9 ช่อง |
| รายได้ | แพ็กเกจ Starter / Pro / Enterprise และรายได้เสริม |
| ต้นทุน | เงินลงทุนเริ่มต้นและค่าดำเนินงานรายเดือน |
| คืนทุน | ตัวคำนวณระยะคืนทุนแบบปรับค่าได้ พร้อมกราฟเงินสดสะสม 60 เดือน |
| คุ้มไหม | ข้อสรุป ความเสี่ยง และตัวชี้วัดที่ต้องติดตาม (MRR, churn, CAC, LTV) |

## Modules

| Module | ระดับ |
|---|---|
| Asset Management | Core |
| Work Order | Core |
| Maintenance Request (QR / LINE) | Core |
| Preventive Maintenance | Core |
| Mobile App (ช่าง) | Core |
| Notification | Core |
| Admin & Billing (multi-tenant, RBAC) | Core |
| Inventory / Spare Parts | Pro |
| Vendor & Contractor | Pro |
| Reports & Dashboard | Pro |
| IoT & Predictive Maintenance | Add-on |

## สรุปตัวเลข (สมมติฐาน)

| รายการ | ค่า |
|---|---|
| เงินลงทุนเริ่มต้น | ~1,200,000 บาท |
| ค่าดำเนินงาน | ~150,000 บาท/เดือน |
| ราคาแพ็กเกจ | 1,490 / 3,990 / 12,000+ บาท/เดือน |
| คืนทุน กรณีปกติ (ลูกค้าใหม่ 8 ราย/เดือน) | ~17 เดือน |
| คืนทุน กรณีระวัง (ลูกค้าใหม่ 4 ราย/เดือน) | ~33–40 เดือน |

> ตัวเลขทางการเงินทั้งหมดเป็นสมมติฐานเพื่อประกอบการศึกษา ไม่ใช่ราคาตลาดจริง ตัวคำนวณใช้แบบจำลองอย่างง่าย คือถือว่าค่าดำเนินงานคงที่

## Tech

- ไฟล์เดียว `index.html` (HTML + CSS + JavaScript) ไม่มี build step และไม่ใช้ framework
- Font: Chakra Petch และ IBM Plex Sans Thai จาก Google Fonts
- ธีมดำแดง, responsive, มี animation (เฟือง ประแจ เส้นสแกน QR) และปิดได้ตาม prefers-reduced-motion
- QR code ในหน้าแรกสแกนได้จริง ลิงก์ไปยังหน้า GitHub Pages นี้
- Deploy ด้วย GitHub Pages จาก branch `main`

## รันบนเครื่อง

```bash
git clone https://github.com/PatAsInPatrick/maintenance-management-saas.git
cd maintenance-management-saas
# เปิด index.html ใน browser ได้เลย หรือ
python3 -m http.server 8000
```

---

จัดทำประกอบวิชา Software Engineering, Computer Engineering, Khon Kaen University
