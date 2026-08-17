# Module 4 — Electronic Fundamentals (CAT-B2) Study Hub

เว็บไซต์อ่านสอบ EASA Part-66 Module 4 (Electronic Fundamentals) แบ่งเป็นแผนอ่าน 5 วัน
พร้อมแปลไทย + คำอธิบายเพิ่มเติม + รูปภาพจากต้นฉบับ + Mock Test แบบสุ่มข้อ (ภาษาอังกฤษ)

## สถานะเนื้อหา — ครบสมบูรณ์ ✅
- ✅ **Day 1** — 4.1.1–4.1.2 พื้นฐานสารกึ่งตัวนำ/ไดโอด (18 หัวข้อ, หน้า 9–47)
- ✅ **Day 2** — 4.1.3.1–4.1.3.12 ทรานซิสเตอร์และวงจรขยาย (12 หัวข้อ, หน้า 53–101)
- ✅ **Day 3** — 4.1.3.13–4.1.3.16 Oscillator, Multivibrator, FET/MOSFET (หน้า 102–134)
- ✅ **Day 4** — 4.1.4 วงจรรวม / Op-Amp ครบทุกหัวข้อ (หน้า 135–192)
- ✅ **Day 5** — 4.2–4.3 แผ่นวงจรพิมพ์ + เซอร์โวกลไกครบทุกหัวข้อ (หน้า 193–260)
- ✅ **Mock Test** — ธนาคารข้อสอบ 122 ข้อ ครอบคลุมทั้งโมดูล พร้อมสุ่มคำถาม/ตัวเลือกทุกครั้ง (เลือกได้ 10/25/50/122 ข้อ)

## โครงสร้างไฟล์
```
module4-site/
├── index.html               หน้าแรก / แผนอ่าน 5 วัน
├── css/style.css            ธีม dark cockpit (ชุดเดียวกับ Module 9/11)
├── pages/day1.html ... day5.html   เนื้อหาแต่ละวัน (ครบทั้งหมด)
├── images/day1/ ... day5/    รูปภาพจากต้นฉบับ (344 ไฟล์)
├── data/questions.json       ธนาคารข้อสอบ 122 ข้อ
└── exam/mocktest.html        หน้า Mock Test (ภาษาอังกฤษ)
```

## วิธี Deploy ขึ้น GitHub Pages

1. สร้าง repository ใหม่บน GitHub (เช่น `Module4`)
2. ใน terminal เครื่องตัวเอง:
   ```bash
   cd module4-site
   git init
   git add .
   git commit -m "Module 4 study site — complete"
   git branch -M main
   git remote add origin https://github.com/<username>/Module4.git
   git push -u origin main
   ```
3. ไปที่ repo → Settings → Pages → Source: เลือก branch `main`, folder `/ (root)` → Save
4. รอ 1-2 นาที เว็บจะขึ้นที่ `https://<username>.github.io/Module4/`

## หมายเหตุ
- เนื้อหาภาษาอังกฤษในเว็บนี้เป็นการสรุป/เรียบเรียงใหม่จากต้นฉบับ AERO-Bildungs GmbH ไม่ใช่การคัดลอกคำต่อคำ เพื่อการอ่านทบทวนส่วนตัวเท่านั้น
- รูปภาพ (วงจร/กราฟ) ดึงมาจาก PDF ต้นฉบับโดยตรงเพื่อความแม่นยำทางเทคนิค
- คำถาม Mock Test เขียนขึ้นจากเนื้อหาต้นฉบับเพื่อการฝึกฝนส่วนตัว ไม่ใช่ข้อสอบจริงของ EASA

