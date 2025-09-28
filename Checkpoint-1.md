## Checkpoint #1

**ช่วงเวลาดำเนินการ:** 5 กันยายน 2568 - 28 กันยายน 2568  

![Issues-1](https://github.com/NatthidaBunsuea/CS361-KinKornNao/blob/main/images/Issues-1.jpg)


![Issues-2](https://github.com/NatthidaBunsuea/CS361-KinKornNao/blob/main/images/Issues-2.jpg)


---

### สิ่งที่ทำสำเร็จในรอบนี้

1. **DynamoDB Table**
   - **IngredientUserTable**
     - เก็บกลุ่มของวัตถุดิบ  
     - ใช้ `GROUP#` เป็น PK, `INGREDIENT#` เป็น SK  
     - เก็บรายละเอียด เช่น ผู้เพิ่ม (AddedBy), วันหมดอายุ, ปริมาณ, หน่วย
   - **IngredientUserTable**
     - เก็บวัตถุดิบที่ผู้ใช้มีอยู่ในสต๊อก  
     - ใช้ `USER#` เป็น PK, `INGREDIENT#` เป็น SK  
     - มีรายละเอียด เช่น IngredientName, Quantity, Unit, ExpiryDate
   - **RecommendedMenuTable**
     - เก็บเมนูแนะนำสำหรับผู้ใช้  
     - ใช้ `USER#` เป็น PK, `MENU#` เป็น SK  
     - เก็บข้อมูลโภชนาการ (Calories, Protein, Fat, Carb) และส่วนผสม (Ingredients)
   - **UsageStatsTable**
     - เก็บประวัติการใช้งาน เช่น ADD, UPDATE, DELETE  
     - ใช้ `USER#` เป็น PK, `USAGE#<timestamp>` เป็น SK  
     - เก็บ Action, IngredientID, IngredientName

2. **UI หน้าเว็บเบื้องต้น**
เสร็จครบถ้วน พร้อมเชื่อม API มีทั้งหมด 6 หน้า ได้แก่
Login, เพิ่มวัตถุดิบ, รายการในตู้เย็น, แนะนำเมนู, Weekly Dashboard และ Profile and Family
* **Login**
สามารถใช้อีเมลอะไรก็ได้และเข้าสู่ระบบได้เลย
แต่จะยังไม่สามารถ Register ได้ในขณะนี้
* **เพิ่มวัตถุดิบ**
สามารถใส่รายละเอียดของวัตถุดิบที่ต้องการลงในฟอร์มที่ออกแบบมาให้
เมื่อกด "เพิ่ม", วัตถุดิบจะไปแสดงที่หน้า รายการในตู้เย็น
ข้อมูลจะถูกเชื่อมไปยังหน้า แนะนำเมนู และ Weekly Dashboard
* **รายการในตู้เย็น**
แสดงรายการวัตถุดิบทั้งหมดในระบบพร้อมรายละเอียด:
ชื่อวัตถุดิบ
จำนวน
วันหมดอายุ
สถานะ
สามารถ แก้ไข แต่ละรายการได้
* **แนะนำเมนู**
นำข้อมูลวัตถุดิบในระบบมาแนะนำเมนูอาหาร
พร้อม สูตรอาหาร และ เวลาในการทำโดยประมาณ
* **Weekly Dashboard**
รวบรวมข้อมูลวัตถุดิบที่มีและวัตถุดิบที่หมดอายุ
แสดงในรูปแบบเชิงสถิติในช่วงเวลา 7 วัน
* **Profile and Family**
เป็นหน้าข้อมูลส่วนตัวของผู้ใช้
ผู้ใช้สามารถ Create Household และใส่ Invite Code (ระบบสร้างให้อัตโนมัติ) เพื่อใช้งานร่วมกับผู้อื่นได้
ฟีเจอร์นี้ยังไม่สามารถใช้งานได้ในปัจจุบัน
มีปุ่ม Log Out เพื่อทำการออกจากระบบ

3. **เปิดใช้งาน Service หลัก**: S3, API Gateway, Cognito พร้อมเชื่อมต่อ Frontend

---

### Progress Report

**🔎 GitHub Repo Status**  
- Issues ทั้งหมด: 17 → เสร็จแล้ว 6  
  - Bug: 0  
  - Enhancement: 6 (ปิดแล้ว 3, กำลังทำ 3)  

---

### Situation

เริ่มจาก mockup และ requirement ของผู้ใช้ ยังไม่มีระบบจริง  
Pain Points ที่พบ:  
- ผู้ใช้ยังไม่สามารถล็อกอิน/ผูกบัญชีด้วยCognitoได้  
- ไม่มีการบันทึก/อัปเดตสต๊อกที่เชื่อถือได้  
- UI ยังไม่เชื่อมต่อ backend  

---

### Task

- สร้างระบบฐานข้อมูล DynamoDB (วัตถุดิบ, เมนู, ประวัติการใช้งาน)  
- พัฒนา Frontend 6 หน้า และเชื่อม API  
- ทำ Authentication/Authorization ด้วย Cognito  
- **KPI:**  
  - เพิ่ม/แก้ไขวัตถุดิบแล้วเห็นผลบน dashboard ทันที (latency < 2s)  
  - Authentication ผ่านทุก test case (login/logout)  
  - ความก้าวหน้าโครงการเพิ่มขึ้นอย่างน้อย 30%  

---

### Action

1. **Database Layer**  
   - ออกแบบและสร้าง DynamoDB 4 ตาราง  
   - กำหนด PK/SK และ schema รองรับ query เร็ว  

2. **Authentication**  
   - ใช้ Amazon Cognito ในการตั้งค่า User Pool, App Client  
   - Verify JWT Token ใน API Gateway  

3. **API Layer**  
   - REST API ผ่าน API Gateway  
   - CRUD วัตถุดิบ, ดึงเมนูแนะนำ, สถิติ  
   - เชื่อม S3 สำหรับเก็บ static assets  

4. **Frontend**  
   - พัฒนา 6 หน้า (Login, เพิ่มวัตถุดิบ, รายการในตู้เย็น, เมนูแนะนำ, Weekly Dashboard, Profile & Family)  
   - เชื่อม API Gateway ข้อมูลถูกส่ง DynamoDB และแสดง real-time  

5. **แก้ปัญหา**  
   - Token refresh ไม่ทำงาน : ปรับ config Cognito + middleware  
   - Query DynamoDB ซ้ำซ้อน : ปรับ schema  

---

### Result 

- Frontend 6 หน้าเสร็จและเชื่อม API ได้จริง  
- DynamoDB 4 ตารางพร้อมใช้งาน (latency <200ms/req)  
- Cognito + API Gateway ทำงานร่วมกันได้ 100% test case  
- Weekly Dashboard ใช้งานได้ตาม requirement  
- ความก้าวหน้าโครงการ: **35% → 75% (+40%)**  
- ระบบดีขึ้นตาม AWS Well-Architected Pillars:  
  - **Security:** Cognito ยืนยันตัวตน/ควบคุมสิทธิ์  
  - **Reliability:** DynamoDB ทนทานและ scale ได้  
  - **Performance Efficiency:** Query <200ms, response <2s  

---

# คุณลักษณะตาม Well-Architected Pillars

## Frontend – โครงสร้างหน้าเว็บ (Login + Dashboard)
- **Operational Excellence:** แยกหน้าจอและคอมโพเนนต์ชัดเจน ดูแลง่าย เตรียมทางสำหรับ CI/CD และการเทสต์อัตโนมัติ  
- **Performance Efficiency:** เสิร์ฟเป็น static asset (S3 hosting) โหลดเร็ว เหมาะกับ Single Page Application (SPA)  
- **Cost Optimization:** ไม่มีเซิร์ฟเวอร์ถาวร จ่ายตาม storage และ traffic เท่านั้น  

---

## DynamoDB Table
- **Performance Efficiency:** ใช้ NoSQL ที่เหมาะกับ query แบบ key-value อ่าน/เขียนเร็ว latency ต่ำ  
- **Reliability:** DynamoDB เป็น managed service, multi-AZ ลดจุดล้มเหลวของระบบ  
- **Cost Optimization:** Serverless pay-per-request เหมาะกับ traffic ที่ยังไม่คงที่  

---

## S3 (Static Hosting)
- **Performance Efficiency:** เสิร์ฟไฟล์ static (HTML, CSS, JS) latency ต่ำ ตอบโจทย์ SPA  
- **Cost Optimization:** จ่ายตาม storage/traffic ไม่มีค่าใช้จ่ายจากการรันเซิร์ฟเวอร์ถาวร  
- **Reliability:** Managed service redundancy หลาย AZ ข้อมูลทนทาน ไม่สูญหายง่าย  

---

## API Gateway
- **Security:** ใช้ JWT Authorizer/Cognito Authorizer ตรวจสอบสิทธิ์ก่อนถึง Lambda  
- **Operational Excellence:** แยกเส้นทาง (path), stage, version ทดสอบและ debug ได้ง่าย  
- **Cost Optimization:** คิดเงินตามจำนวน request เหมาะกับโหลดที่ไม่คงที่  

---

## Cognito (Authentication/Authorization)
- **Security:** รองรับ OIDC/JWT, Password Policy, MFA มาตรฐานสูงด้านความปลอดภัย  
- **Reliability:** User Pool เป็น managed multi-AZ ให้บริการต่อเนื่องแม้บาง AZ มีปัญหา  
- **Operational Excellence:** แยกการจัดการ Auth ออกจากแอป ลดภาระการเขียนโค้ด auth เอง  

---
