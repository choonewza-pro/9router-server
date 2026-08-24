# 9Router Server

โปรเจกต์นี้ใช้ Docker Compose สำหรับรัน [9router](https://github.com/decolua/9router) และเก็บข้อมูลถาวรไว้ใน Docker volume ชื่อ `9router-data`

## สิ่งที่ต้องเตรียม

- ติดตั้ง Docker Desktop และเปิด Docker Engine ไว้
- สร้างไฟล์ `.env` ในโฟลเดอร์เดียวกับไฟล์ Compose
- ใส่ environment variables ที่ 9router ต้องใช้ลงใน `.env`

ตัวอย่างการสร้างไฟล์บน Windows PowerShell:

```powershell
New-Item -ItemType File .env
```

## รัน 9router

เปิด PowerShell หรือ Command Prompt ที่โฟลเดอร์โปรเจกต์ แล้วรัน:

```powershell
docker compose up -d
```

เข้าใช้งานได้ที่:

```text
http://localhost:20128
```

ตรวจสอบสถานะ container:

```powershell
docker compose ps
```

ดู log แบบต่อเนื่อง:

```powershell
docker compose logs -f 9router
```

## รันพร้อม Headroom

โหมดนี้จะรันทั้ง `9router` และ `headroom` โดยให้ 9router เรียก Headroom ผ่าน service name ภายใน Docker network:

```powershell
docker compose -f docker-compose-with-headroom.yml up -d
```

ตรวจสอบ log ของทั้งสอง service:

```powershell
docker compose -f docker-compose-with-headroom.yml logs -f
```

ในโหมดนี้:

- 9router: `http://localhost:20128`
- Headroom: `http://localhost:8787`

## คำสั่งที่ใช้บ่อย

หยุดและลบ container ของโหมดปัจจุบัน:

```powershell
docker compose down
```

หยุดโหมด Headroom:

```powershell
docker compose -f docker-compose-with-headroom.yml down
```

อัปเดต image แล้วรันใหม่:

```powershell
docker compose pull
docker compose up -d
```

ตรวจสอบ configuration ก่อนรัน:

```powershell
docker compose config
```

ข้อมูลของ 9router จะยังอยู่ใน volume `9router-data` แม้จะสั่ง `docker compose down` แล้วก็ตาม

## การลบข้อมูลถาวร

คำสั่งนี้จะลบ volume และข้อมูลของ 9router อย่างถาวร:

```powershell
docker volume rm 9router-data
```

ควรใช้เมื่อแน่ใจว่าต้องการลบข้อมูลทั้งหมดเท่านั้น
