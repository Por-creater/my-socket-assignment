# รายงานแบบฝึกหัด Socket API & Docker (Assignment 1 & 2)

**ข้อมูลผู้จัดทำ**
* ชื่อ-นามสกุล: นัฐวุฒิ สุนทโรวิทย์
* รหัสนักศึกษา: 6714951007
* เซค 1
* สาขา: วิศวกรรมคอมพิวเตอร์ คณะวิศวกรรมศาสตร์และเทคโนโลยีอุตสาหกรรม

---

## 🛠 แบบฝึกหัดที่ 1: ระบบ Chat ด้วย Docker (2 Clients & 1 Server)

### คำอธิบายการทำงาน
ระบบแชทนี้ประยุกต์ใช้ Socket API แบบ TCP ในการส่งข้อมูลระหว่าง Client 2 ตัว ผ่าน Server กลาง
โดย Server ทำหน้าที่รับข้อความจาก Client หนึ่ง แล้วกระจาย (broadcast) ไปให้ Client อีกฝั่งหนึ่ง
ทุกส่วนรันอยู่ใน Docker Container ที่สื่อสารกันผ่าน Docker network เดียวกัน

### ขั้นตอนการเริ่มทำงาน (How to run)
1. เปิด Terminal และเข้าไปที่โฟลเดอร์แบบฝึกหัดที่ 1:
   ```bash
   cd exercise-1
   ```
2. สั่งรันคอนเทนเนอร์ทั้งหมดผ่าน Docker Compose:
   ```bash
   docker compose up --build
   ```
3. การเข้าใช้งาน Client (เปิด Terminal ใหม่แยกแต่ละอัน):
   ```bash
   docker exec -it chat_client1 python client.py
   ```
   ```bash
   docker exec -it chat_client2 python client.py
   ```
4. พิมพ์ข้อความใน Client 1 หรือ Client 2 แล้วกด Enter เพื่อส่งข้อความ
   ข้อความจะถูกส่งผ่าน Server ไปแสดงผลอีกฝั่งหนึ่ง

### หยุดการทำงาน
```bash
docker compose down
```

---

## 🌐 แบบฝึกหัดที่ 2: เว็บแอปพลิเคชัน Flask และ Socket Server

### คำอธิบายการทำงาน
แอปพลิเคชันหน้าเว็บพัฒนาด้วย Flask รับข้อความผ่านฟอร์ม (POST Method) จากนั้น Flask
จะทำหน้าที่เป็น Client ส่งข้อความนั้นต่อไปยัง Socket Server เพื่อทำการสะท้อนข้อมูลกลับ (Echo)
และแสดงผลบนหน้าเว็บ

### ขั้นตอนการเริ่มทำงาน (How to run)
1. เปิด Terminal และเข้าไปที่โฟลเดอร์แบบฝึกหัดที่ 2:
   ```bash
   cd exercise-2
   ```
2. สั่งรัน Docker Compose:
   ```bash
   docker compose up --build
   ```
3. เปิดเว็บเบราว์เซอร์ไปที่: http://localhost:5000 เพื่อทดสอบส่งข้อความ

### หยุดการทำงาน
```bash
docker compose down
```

---

## หมายเหตุ
- ถ้าเครื่องใช้ `docker-compose` แบบเก่า (มี `-`) ให้ใช้คำสั่ง `docker-compose up --build` แทน `docker compose up --build` ได้เช่นกัน
- ตรวจสอบ log ของแต่ละ container ด้วย:
  ```bash
  docker compose logs <service_name>
  ```

  <img width="1177" height="601" alt="Screenshot 2026-11-27 140151" src="https://github.com/user-attachments/assets/3e27e959-ed1d-4777-9fc6-2daa0c1afb5f" />
<img width="1919" height="1079" alt="Screenshot 2026-11-27 141512" src="https://github.com/user-attachments/assets/ba504bb1-924e-4755-ac24-6fe5424c8653" />
<img width="1156" height="720" alt="Screenshot 2026-11-27 141302" src="https://github.com/user-attachments/assets/9f263876-b529-48ef-b19e-b3539c765f4e" />

