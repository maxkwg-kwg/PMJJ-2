# Team Activity (ลิงก์ที่ 2)

ก๊อปจาก pmjj.vercel.app ใช้ฐานข้อมูล Supabase แยกของตัวเอง ข้อมูลไม่กระทบลิงก์เดิม

## ไฟล์
- `index.html` ตัวแอป (เวอร์ชันเดียวกับลิงก์เดิม)
- `config.js` ใส่ค่า Supabase project ใหม่
- `supabase/setup-new.sql` สร้างตาราง สิทธิ์ และระบบจัดการสมาชิกในไฟล์เดียว
- `supabase/schema.sql`, `supabase/admin.sql` ไฟล์ต้นฉบับ (ไม่ต้องรันแยก ถ้ารัน setup-new.sql แล้ว)

## ความปลอดภัย
- ใส่ได้เฉพาะ publishable key ใน config.js ห้ามใส่ service_role / secret key
- repo นี้ถ้าเป็น Public ห้ามอัปโหลดไฟล์ CSV ที่ export ข้อมูลลูกค้า
