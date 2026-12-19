# Invoice Studio

ระบบออกใบแจ้งหนี้ / ใบเสร็จรับเงิน แบบไฟล์ HTML ไฟล์เดียว

- ข้อมูลเก็บใน IndexedDB ของเบราว์เซอร์ (ไม่ติดเพดาน 5 MB แบบ localStorage) และซิงก์ขึ้น Google Drive ของผู้ใช้ได้ (ไฟล์ `invoice-studio-data.json`)
- ตั้งค่าลูกค้า / ผู้ออกเอกสาร / สินค้า-บริการ แล้วกดเลือกใส่ในใบได้
- พิมพ์หรือบันทึกเป็น PDF ขนาด A4 หน้าเดียว
- สำรองและนำเข้าข้อมูลเป็นไฟล์ `.json`

## เปิดซิงก์ Google Drive

1. เข้า [Google Cloud Console](https://console.cloud.google.com/) สร้างโปรเจกต์ใหม่
2. **APIs & Services > Library** ค้นหา **Google Drive API** แล้วกด Enable
3. **Google Auth Platform > Branding** (หรือ OAuth consent screen) ตั้งชื่อแอป เลือก External แล้วใส่อีเมลติดต่อ
4. **Audience** เพิ่มอีเมล Google ของตัวเองใน Test users (หรือกด Publish app)
5. **Data access** เพิ่ม scope `https://www.googleapis.com/auth/drive.file`
6. **Clients > Create client** เลือก Web application และใส่ Authorized JavaScript origins เป็น `https://hbgstudioth.github.io`
7. คัดลอก Client ID มาใส่ใน `google-config.js`

แอปขอสิทธิ์ `drive.file` เท่านั้น จึงเห็นได้แค่ไฟล์ที่แอปสร้างเอง ไม่เห็นไฟล์อื่นใน Drive
