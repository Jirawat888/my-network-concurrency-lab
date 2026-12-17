# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย (Concurrent Network Programming)

รายวิชา: [์Network Programming]
เสนอ: [วสุพล เผือกนําผล]
จัดทำโดย: [นายจิรวัฒน์ ขมภู] รหัสนักศึกษา [6814952008]

---

## 📌 สรุปแบบฝึกหัด
Repository นี้จัดทำขึ้นเพื่อส่งแบบฝึกหัดเรื่อง Concurrency ในเครือข่ายคอมพิวเตอร์ ประกอบไปด้วย 2 ส่วนหลักคือ:
1. **Multithreading** - การดาวน์โหลดข้อมูลพร้อมกันด้วยการแบ่ง Thread
2. **Asynchronous Programming** - การใช้ `asyncio` และ `aiohttp` เพื่อดึงข้อมูลแบบไม่บล็อกการทำงาน (Non-blocking I/O)

---

## 📂 โครงสร้างโปรเจกต์
- [📁 Multithreading](./Multithreading) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 1
- [📁 Asynchronous](./Asynchronous) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 2

---

## ⚙️ วิธีการทดสอบและรันโปรแกรม

### 1. การติดตั้งไลบรารีที่จำเป็น
```bash
# ติดตั้งสำหรับการทดสอบ Multithreading
pip install requests

# ติดตั้งสำหรับการทดสอบ Asynchronous
pip install aiohttp
<img width="930" height="355" alt="mul" src="https://github.com/user-attachments/assets/6baf8594-3d89-4090-821e-32eea919edd1" />
<img width="1427" height="927" alt="3" src="https://github.com/user-attachments/assets/9f729329-6831-41eb-9f11-60c104f9b109" />
<img width="1321" height="208" alt="asy2" src="https://github.com/user-attachments/assets/f68a97ce-a50c-412e-8b77-c0868a96d0f0" />
