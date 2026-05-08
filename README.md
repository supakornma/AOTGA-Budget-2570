# AOTGA Budget Dashboard 2569

ระบบ Dashboard งบประมาณ AOTGA ปีงบประมาณ 2569 — Deploy บน GitHub Pages

## 🚀 วิธี Deploy บน GitHub Pages

### ขั้นตอนที่ 1: สร้าง Repository
1. ไปที่ [github.com](https://github.com) → คลิก **New repository**
2. ตั้งชื่อ: `aotga-budget` (หรือชื่ออื่นตามต้องการ)
3. ตั้งเป็น **Public**
4. คลิก **Create repository**

### ขั้นตอนที่ 2: อัปโหลดไฟล์
1. ในหน้า Repository ที่เพิ่งสร้าง คลิก **"uploading an existing file"**
2. ลากไฟล์ทั้งหมดใน folder นี้มาวาง (`index.html`, `README.md`)
3. คลิก **Commit changes**

### ขั้นตอนที่ 3: เปิด GitHub Pages
1. ไปที่ **Settings** → **Pages** (เมนูซ้าย)
2. Source: เลือก **Deploy from a branch**
3. Branch: **main** → folder: **/ (root)**
4. คลิก **Save**
5. รอ 1–2 นาที → URL จะปรากฏ:
   ```
   https://[username].github.io/aotga-budget/
   ```

---

## ⚙️ การตั้งค่าหลัง Deploy

### สร้าง Google API Key
1. ไปที่ [console.cloud.google.com](https://console.cloud.google.com)
2. สร้าง Project → เปิดใช้ **Google Sheets API**
3. **Credentials** → **Create API Key**
4. Restrict Key → HTTP referrers → ใส่ URL ของ GitHub Pages
5. API restrictions → เลือก **Google Sheets API**

### ตั้งค่าใน Dashboard
1. เปิดเว็บ Dashboard → คลิก **⚙️ ตั้งค่า API**
2. ใส่ Google API Key
3. ใส่ Spreadsheet ID ของแต่ละ Form (งบทำการ / ลงทุน / โครงการ / HR Opex)
4. คลิก **เชื่อมต่อและโหลดข้อมูล**

> **หมายเหตุ:** Config จะถูกบันทึกใน localStorage ของเบราว์เซอร์ ไม่มีการส่งข้อมูลออกไปนอกเครื่อง

---

## 📊 หน้าที่มีใน Dashboard

| หน้า | เนื้อหา |
|------|---------|
| 📊 ภาพรวม | KPI รวมทั้งบริษัท + กราฟแยก Branch + Breakdown |
| 💼 งบทำการ | Top 10 รายจ่าย + ตารางแยก Branch + Filter |
| 🏗️ งบลงทุน | กราฟ Asset Type + กราฟ Branch + ตาราง |
| 🚀 งบโครงการ | รายการโครงการ + Capital vs OPEX |
| 👥 HR Opex | ค่าใช้จ่ายพนักงานจาก HR + กราฟ + ตาราง |
| ⚙️ ตั้งค่า API | เชื่อมต่อ Google Sheets |

---

## 📁 โครงสร้างไฟล์

```
aotga-budget/
├── index.html      ← Dashboard หลัก (ไฟล์เดียวจบ)
└── README.md       ← คู่มือนี้
```

---

## 🔗 Google Form Scripts (แยกต่างหาก)

รัน Scripts เหล่านี้ใน [Google Apps Script](https://script.google.com) เพื่อสร้าง Form:

| ไฟล์ | Form |
|------|------|
| `01_create_form_งบทำการ.gs` | งบทำการ (Operating Budget) |
| `02_create_form_งบลงทุน.gs` | งบลงทุน (Capital Budget) |
| `03_create_form_งบโครงการ.gs` | งบโครงการ (Project Budget) |
| `04_create_form_HR_Opex.gs` | ค่าใช้จ่ายพนักงาน (HR Opex) |
