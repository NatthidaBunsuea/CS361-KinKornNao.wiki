# Welcome to the CS361-KinKornNao wiki!
# Project Proposal: CS361 KinKornNao

## ข้อมูลทีม
- **ชื่อโปรเจกต์:** KinKornNao (กินก่อนเน่า)  
- **สมาชิกทีม:** 6 คน  

1. 6609650350 ณัฐธิดา บุญเสือ / NatthidaBunsuea  
2. 6609650491 ปิยธิดา ฤกษ์ดี / Muayminly  
3. 6609650335 ณัฏฐ์ เพิ่มกิตติกุล / NatPemkittikul-6609650335  
4. 6609650756 อานุภาพ อนุรักษ์สยาม / ArnuparpAnuraksiam  
5. 6609650137 กชพร หาวิรส  
6. 6609650574 ภูมิภัทร แสนทองแก้ว  

---

## Problem Statement
ในชีวิตประจำวัน หลายครัวเรือนประสบปัญหาการจัดเก็บและติดตามวัตถุดิบ เช่น ลืมว่าวัตถุดิบใดมีอยู่แล้ว ซื้อซ้ำโดยไม่จำเป็น หรือลืมใช้จนหมดอายุ ส่งผลให้เกิดความสิ้นเปลือง ค่าใช้จ่ายเพิ่ม และก่อให้เกิด **Food Waste** ซึ่งเป็นปัญหาสำคัญทั้งระดับครัวเรือนและสังคม

---

## ผู้ใช้และผู้มีส่วนเกี่ยวข้อง (Stakeholders)
- **ผู้ใช้ทั่วไป/เจ้าของบ้าน (Primary Users):** ต้องการระบบที่ช่วยจัดการวัตถุดิบในบ้านและลดการสูญเสีย  
- **สมาชิกครอบครัว (Household Members):** ต้องการใช้งานระบบร่วมกัน (เพิ่ม/ลบ/แก้ไข, ดูรายการ, รับแจ้งเตือน)  
- **ผู้พัฒนาและดูแลระบบ (Developers/Operators):** ต้องการระบบที่ปลอดภัย ขยายได้ง่าย  

---

## Objectives
### สำหรับผู้ใช้ทั่วไป / เจ้าของบัญชี
1. สมัครสมาชิกและเข้าสู่ระบบ (Login/Logout)  
2. จัดการวัตถุดิบ (เพิ่ม, แก้ไข, ลบ)  
3. ดูรายละเอียด (ปริมาณ, หน่วย, วันหมดอายุ)  
4. ระบบแจ้งเตือนทางอีเมลเมื่อใกล้หมดอายุภายใน 3 วัน หรือหมดอายุแล้ว (เวลา 7:00 น.)  
5. ค้นหาและจัดเรียงวัตถุดิบ  

### สำหรับสมาชิกครอบครัว
1. เข้าถึงรายการวัตถุดิบที่แชร์  
2. เพิ่ม/ลบ/แก้ไขวัตถุดิบตามสิทธิ์  
3. รับอีเมลแจ้งเตือนร่วมกัน  

### สำหรับผู้ดูแลระบบ
1. ดูแลความปลอดภัยและสิทธิ์การเข้าถึง  
2. ตรวจสอบและปรับปรุงประสิทธิภาพ  
3. พัฒนาและขยายระบบให้รองรับผู้ใช้มากขึ้น  

---

## Initial Architecture Diagram
![Final-Architecture-Diagram.png](https://github.com/NatthidaBunsuea/CS361-KinKornNao/blob/main/images/Final-Architecture-Diagram.png)
## Final Architecture Diagram
![Initial-Architecture-Diagram.png](https://github.com/NatthidaBunsuea/CS361-KinKornNao/blob/main/images/Initial-Architecture-Diagram.png)

## Final Architecture Diagram (Detailed Explanation)

Final Architecture Diagram ของพวกเราได้มีการปรับปรุงและขยายจาก Initial Architecture Diagram ตามนี้  

### Lambda Functions
ใน Initial Architecture Diagram ระบบมีเพียงสองฟังก์ชันหลัก ได้แก่ **InventoryHandlerFunction** สำหรับการทำงานด้าน CRUD (Create, Read, Update, Delete) กับข้อมูลวัตถุดิบใน DynamoDB และ **ExpiryCheckFunction** สำหรับตรวจสอบวันหมดอายุของวัตถุดิบเพื่อนำไปสู่การแจ้งเตือนอัตโนมัติผ่านอีเมล ขณะที่ใน Final Architecture Diagram ได้มีการเพิ่มอีกสามฟังก์ชันใหม่เพื่อให้ระบบรองรับความต้องการตาม proposal ได้ครบถ้วน ได้แก่ **SuggestMenuFunction** สำหรับการประมวลผลและแนะนำเมนูจากวัตถุดิบที่มีอยู่ในฐานข้อมูล **ShareInventoryFunction** สำหรับการแชร์รายการวัตถุดิบกับสมาชิกครอบครัวหรือผู้ใช้รายอื่นที่ได้รับสิทธิ์ และ **AnalyticsFunction** สำหรับวิเคราะห์ข้อมูลการใช้วัตถุดิบในเชิงสถิติและแนวโน้มการใช้งาน  

### การเชื่อมต่อ Notification
Initial Architecture Diagram มีเส้นทางการแจ้งเตือนที่ค่อนข้างเรียบง่าย โดย **ExpiryCheckFunction** จะส่งผลลัพธ์เข้าสู่ SNS และกระจายออกไปยังอีเมลผู้ใช้โดยตรง ซึ่งแม้จะใช้งานได้ แต่ยังขาดกลไกจัดคิวและการ retry หากเกิดความล้มเหลว ใน Final Architecture Diagram ได้มีการปรับปรุงโฟลว์โดยเพิ่ม **EventBridge** เข้ามาเป็นตัวตั้งเวลาสำหรับการเรียกใช้งาน ExpiryCheckFunction และเสริม **SQS** เข้ามาเป็นตัวกลางในการจัดคิวข้อความก่อนที่จะเข้าสู่ Lambda จากนั้นจึงส่งต่อไปยัง SNS และอีเมล วิธีการนี้ช่วยให้ระบบมีความทนทานต่อความผิดพลาดมากขึ้น รองรับการ retry และสามารถขยายการทำงานได้ดีกว่าเดิม  

### การวิเคราะห์ข้อมูล
ใน Initial Architecture Diagram ระบบยังไม่มีองค์ประกอบสำหรับการวิเคราะห์ข้อมูลเชิงลึก ผู้ใช้จึงยังไม่สามารถดูสถิติการใช้งานหรือแนวโน้มได้ ส่วนใน Final Architecture Diagram ได้เพิ่ม **Amazon Athena** เข้ามาเป็นเครื่องมือหลักสำหรับการ query และวิเคราะห์ข้อมูล โดย Athena จะทำงานร่วมกับข้อมูลที่จัดเก็บไว้ใน S3 ทำให้สามารถสร้างรายงานและสรุปผลเชิงสถิติ เช่น วัตถุดิบที่หมดอายุบ่อยที่สุด วัตถุดิบที่ใช้มากที่สุด และกราฟแนวโน้มการใช้ในแต่ละเดือน ส่งผลให้ผู้ใช้สามารถนำข้อมูลไปปรับปรุงการจัดการวัตถุดิบในบ้านได้จริง  

### Database
ทั้งสองเวอร์ชันใช้ **DynamoDB** เป็นฐานข้อมูลหลักสำหรับเก็บข้อมูลวัตถุดิบ และมี **S3** สำหรับเก็บ log อยู่แล้ว อย่างไรก็ตาม Final Architecture Diagram ได้ขยายขีดความสามารถโดยการเชื่อม Athena เข้ากับ S3 เพื่อใช้สำหรับการประมวลผลและวิเคราะห์ข้อมูลย้อนหลัง ไม่เพียงแต่จัดเก็บ แต่ยังสามารถนำข้อมูลไปใช้ในการวิเคราะห์และทำ Dashboard ได้อีกด้วย  

### Tracking & Access
Initial Architecture Diagram แยก **CloudWatch** และ **IAM** ออกมาในส่วนของ Tracking & Access เพื่อดูแลการตรวจสอบและกำหนดสิทธิ์การเข้าถึงของระบบ แต่ยังคงมีข้อจำกัดเรื่องความชัดเจนและการเชื่อมโยง ใน Final Architecture Diagram ยังคงใช้ CloudWatch และ IAM เช่นเดิม แต่ได้มีการจัดโครงสร้างและเชื่อมโยงให้ชัดเจนขึ้น CloudWatch สามารถติดตาม log และ metric ของ Lambda ทุกตัวได้ละเอียดกว่าเดิม และ IAM ได้มีการปรับให้เป็น **least-privilege** ตามหน้าที่ของแต่ละฟังก์ชัน เพื่อเพิ่มความปลอดภัยในการเข้าถึงข้อมูล  

### โฟลว์การทำงาน
Initial Architecture Diagram มีเพียงโครงสร้างพื้นฐานสำหรับการทำงานหลัก ได้แก่ การ Login การจัดการข้อมูลวัตถุดิบ และการแจ้งเตือนอีเมล ขณะที่ Final Architecture Diagram ได้ยกระดับการทำงานให้ครอบคลุม feature ตามที่ระบุไว้ใน proposal อย่างครบถ้วน ไม่ว่าจะเป็นการแนะนำเมนู การแชร์ inventory ระหว่างผู้ใช้หลายคน และการทำ analytics เพื่อแสดงผลเป็น dashboard หรือรายงานสรุป ทำให้ Final Architecture Diagram สอดคล้องกับเป้าหมายของ Final milestone ที่ระบบจะต้องมีฟังก์ชันครบถ้วนและพร้อมใช้งานจริง  

---

## Assumptions
* ผู้ใช้ทุกคนมีอีเมลที่ยืนยัน (verified) สำหรับรับอีเมลแจ้งเตือน
* ระบบจะโฮสต์ทั้งหมดใน us-east-1 (region เดียว) เพื่อความเรียบง่าย
* ปริมาณผู้ใช้ในระยะเริ่มต้น < 1,000 ผู้ใช้ และไม่จำเป็นต้องการ multi-region replication ตอนแรก
* ผู้ใช้ล็อกอินผ่าน Cognito (no social login in v1)
* Frontend เป็น static SPA โฮสต์บน S3/CloudFront

---

## Constraints
* งบประมาณจำกัด เลือกบริการ managed เพื่อเลี่ยงต้นทุนการดูแลโครงข่ายมากเกินไป
* DynamoDB design constraints ต้องออกแบบ partition key ให้เหมาะสม (userId partition) เพื่อหลีกเลี่ยง hotspot
* CORS & browser security API ต้องตอบ preflight (OPTIONS) และตั้ง header ให้ถูกต้อง
* Latency expectation API response < 500ms สำหรับคำขอ CRUD ปกติ
* Privacy / Data retention เก็บข้อมูลผู้ใช้ตามนโยบาย (ไม่เก็บ sensitive data เกินจำเป็น)
* Third-party limits SNS/SES rate limits, Cognito token expiry

---

## Well-Architected Analysis
### สภาพปัจจุบัน:  
ระบบประกอบด้วย **S3** สำหรับ Frontend Hosting, **API Gateway + Cognito** สำหรับการจัดการสิทธิ์ผู้ใช้, **Lambda Functions** หลายตัวสำหรับการประมวลผล (InventoryHandler, ExpiryCheck, SuggestMenu, ShareInventory, Analytics), **DynamoDB** สำหรับฐานข้อมูลหลัก, **S3 Log Bucket + Athena** สำหรับเก็บและวิเคราะห์ข้อมูลย้อนหลัง, **EventBridge + SQS** สำหรับการตั้งเวลาและจัดคิวแจ้งเตือน, **SNS** สำหรับส่งอีเมล และใช้ **CloudWatch + IAM** สำหรับการติดตามและควบคุมสิทธิ์  

1. **Operational Excellence (ประสิทธิภาพในการดำเนินงาน)**  
* **จุดแข็ง:**  
  * ระบบแยกเป็น Lambda หลายฟังก์ชันตามหน้าที่ → ง่ายต่อการดูแลและขยาย  
  * มี **CloudWatch Logs** สำหรับตรวจสอบการทำงานของแต่ละ Lambda  
  * การ Deploy บน Serverless ทำให้ปรับปรุงระบบได้รวดเร็ว  

* **จุดอ่อน:**  
  * ยังไม่มี Runbook/Playbook สำหรับการแก้ไขปัญหา  
  * ระบบ CI/CD ยังไม่ถูกระบุชัดเจน  
  * ยังไม่มี Health Check/Status Page ให้ผู้ใช้ตรวจสอบสถานะระบบ  

* **แนวทางปรับปรุง:**  
  * ใช้ **GitHub Actions** หรือ Pipeline สำหรับ lint, test, deploy → Prod  
  * เก็บ Logs แบบ Structured พร้อม Correlation ID  
  * เพิ่ม Health Check API / Status Dashboard  
  * จัดทำ Runbook สำหรับ Incident Response  

2. **Security (ความปลอดภัย)**  
* **จุดแข็ง:**  
  * ใช้ **Cognito** สำหรับ Authentication (JWT token)  
  * API Gateway + Authorizer ช่วยกรองการเข้าถึง  
  * IAM แยกการใช้งาน + CloudWatch ติดตาม  

* **จุดอ่อน:**  
  * สิทธิ์ IAM อาจยังกว้างเกิน (บาง Lambda อาจเข้าถึงได้มากกว่าที่จำเป็น)  
  * ยังไม่มีการจัดการ Secrets/Parameters ที่ชัดเจน  
  * CORS อาจยังเปิดกว้างเกินไป  

* **แนวทางปรับปรุง:**  
  * ปรับ IAM เป็น **Least-Privilege per Lambda**  
  * เก็บ Secrets/Config ใน **SSM Parameter Store / Secrets Manager**  
  * ตั้งค่า CORS ให้เฉพาะ Origin ที่อนุญาต  
  * Refresh token flow ให้รองรับ Session หมดอายุ  

3. **Reliability (ความเสถียร)**  
* **จุดแข็ง:**  
  * ใช้ **EventBridge + SQS** ช่วยให้ระบบแจ้งเตือนทนทานและรองรับ Retry  
  * Lambda Stateless ทำให้ scale ได้อัตโนมัติ  
  * Multi-AZ โดย AWS  

* **จุดอ่อน:**  
  * บาง Lambda ยังไม่ได้ออกแบบ Idempotency Key → เสี่ยงต่อการเขียนข้อมูลซ้ำ  
  * ยังไม่มี SLA Alarm สำหรับ Latency หรือ Error Rate  
  * ระบบ Backup ของ DynamoDB/S3 ยังไม่ถูกระบุ  

* **แนวทางปรับปรุง:**  
  * ตั้ง **DLQ** สำหรับ Lambda และ SQS  
  * เพิ่ม **Idempotency Key** สำหรับการเขียนข้อมูล  
  * ทำ **CloudWatch Alarm** สำหรับ 5xx, Latency, Throttling  
  * ใช้ DynamoDB Backup + S3 Versioning  

4. **Performance Efficiency (ประสิทธิภาพ)**  
* **จุดแข็ง:**  
  * **DynamoDB** ตอบสนองเร็ว และ scale อัตโนมัติ  
  * Lambda สามารถแยกการทำงานเป็นหลาย function ลดภาระงานเดี่ยว  
  * ใช้ **Athena** สำหรับ Query ข้อมูลย้อนหลัง → ไม่ต้องทำ Data Pipeline เอง  

* **จุดอ่อน:**  
  * Query บางกรณีอาจช้า ถ้า Schema/Index ไม่ออกแบบตาม Use case  
  * ไม่มี Caching layer สำหรับ Query ที่ถูกเรียกซ้ำบ่อย  
  * Cold start Lambda อาจส่งผลต่อ Latency  

* **แนวทางปรับปรุง:**  
  * ออกแบบ Partition Key + Sort Key ให้เหมาะสมกับ Query หลัก  
  * เพิ่ม GSI สำหรับ Query หลายมิติ  
  * ใช้ Caching (เช่น DAX หรือ CloudFront) สำหรับ Query บ่อย  
  * ปรับ Memory + Runtime ของ Lambda ให้เหมาะสม  

5. **Cost Optimization (การใช้ค่าใช้จ่ายอย่างเหมาะสม)**  
* **จุดแข็ง:**  
  * ใช้ **Serverless** → จ่ายตามการใช้งานจริง  
  * ไม่มีค่าใช้จ่ายสำหรับเซิร์ฟเวอร์ Idle  

* **จุดอ่อน:**  
  * ยังไม่มี **Budget Alarm** เพื่อตรวจสอบค่าใช้จ่าย  
  * DynamoDB Scan/Batch อาจใช้ต้นทุนสูงถ้าออกแบบไม่ดี  
  * การใช้ Athena แบบ Query ใหญ่ ๆ อาจสิ้นเปลือง  

* **แนวทางปรับปรุง:**  
  * ตั้ง **AWS Budgets + Cost Anomaly Detection**  
  * ปรับเป็น **On-Demand / Provisioned Capacity** ให้เหมาะสม  
  * ลด Full Scan ด้วย Index และ Query optimization  
  * Optimize Athena Query โดย Partition S3 Data  

6. **Sustainability (ความยั่งยืน)**  
* **จุดแข็ง:**  
  * ใช้ Serverless → ใช้ทรัพยากรเท่าที่จำเป็น  
  * ไม่มี EC2 หรือเครื่องที่รันต่อเนื่อง  

* **จุดอ่อน:**  
  * ไม่มีนโยบายลบข้อมูล Log ที่หมดอายุ  
  * ยังไม่มีระบบ TTL สำหรับข้อมูลที่ไม่จำเป็น  

* **แนวทางปรับปรุง:**  
  * ตั้ง TTL บน DynamoDB เพื่อลบข้อมูลที่ไม่ใช้  
  * กำหนด **Log Retention Policy** ใน CloudWatch  
  * ปิด Resource Dev/Testing ที่ไม่ได้ใช้งาน  


---

# Development / Improvement Plan

## Checkpoint #1 (สัปดาห์ที่ 5–6)  
**ช่วงเวลา:** หลังส่ง Proposal ก่อนสัปดาห์ 6  

### Frontend  
- สร้างโครงร่างหน้าเว็บเบื้องต้น (Login ปรับปรุง, Dashboard แสดงรายการวัตถุดิบ และสรุปผลรายสัปดาห์)  
- เพิ่ม UI สำหรับดูรายละเอียดสินค้า + วันหมดอายุ  
- เชื่อมต่อ API Gateway แบบ mock / Lambda stub เพื่อลอง flow  

### Backend  
- ออกแบบ **DynamoDB Schema**  
  - `userId`, `itemId`, `expiryDate`  
- พัฒนา Lambda สำหรับ **CRUD** (เพิ่ม/ลบ/แก้ไข/ดึงรายการวัตถุดิบ)  

### Cloud / Infra  
- ตั้งค่า **Cognito User Pool** (สมัครสมาชิก/ล็อกอิน)  
- สร้าง **API Gateway (HTTP API)** และเชื่อมกับ Lambda  
- ตั้งค่า **S3 Hosting** สำหรับ Frontend (Dev environment)  

**เป้าหมาย:**  
ระบบสามารถ Login และจัดการข้อมูลใน DynamoDB ผ่าน API ได้ (ฟังก์ชันหลัก ≥ 30%)  

---

## Checkpoint #2 (สัปดาห์ที่ 10–11)  
**ช่วงเวลา:** หลังส่งงาน #1 ก่อนสัปดาห์ 11  

### Frontend  
- เพิ่มการแสดงผลแจ้งเตือน (Warning: ใกล้หมดอายุ / Expired)  

### Backend  
- ใช้ **Lambda Schedule (EventBridge)** ตรวจสอบสินค้าใกล้หมดอายุ (3 วัน) และ expired  
- ส่งแจ้งเตือนผ่าน **SNS/SES** ไปยัง Email ผู้ใช้  

### Cloud / Infra  
- เพิ่ม **CI/CD Pipeline** (GitHub Actions → S3 + Lambda deploy)  
- Monitor ผ่าน **CloudWatch** (Logs, Metrics, Alarms)  

**เป้าหมาย:**  
ระบบแจ้งเตือนทำงานจริง รองรับผู้ใช้หลายคน ฟังก์ชันครบ ≥ 70%  

---

## Final (สัปดาห์ที่ 15)  
**ช่วงเวลา:** หลังส่งงาน #2 สัปดาห์ 15  

### Frontend  
- UI สมบูรณ์และ Responsive  

### Backend  
- ปรับปรุง Query (เช่น **DynamoDB Index**) ให้ทำงานเร็วขึ้น  
- เพิ่มฟังก์ชันเสริม เช่น  
  - แนะนำเมนูจากวัตถุดิบที่มี  
  - แชร์รายการกับเพื่อน/คนในบ้าน  

### Cloud / Infra  
- Optimize Security (CORS allow เฉพาะ Domain จริง, SES ออกจาก Sandbox)  
- Load Testing + Tuning (DynamoDB, Lambda Timeout)  

**เป้าหมาย:**  
Demo ระบบครบ 100% ตาม Objectives + วิเคราะห์ตาม Well-Architected Framework  

---

# Success Criteria  

## Functional Success  
- ผู้ใช้สามารถ Login/Logout ได้ Token ถูกต้อง, Session ทำงาน  
- สามารถเพิ่ม/ลบ/แก้ไข วัตถุดิบ → ข้อมูลเก็บใน DynamoDB ถูกต้อง  
- ดูรายการวัตถุดิบ + วันหมดอายุ แสดงตรงกับ DB  
- ระบบส่ง Email แจ้งเตือน วัตถุดิบใกล้หมดอายุ/หมดอายุ (เวลา 07:00 น.)  
- ระบบสามารถแนะนำเมนูจากวัตถุดิบที่มี  
- ระบบสามารถดูหน้า Dashboard สรุปผลรายสัปดาห์  
- ระบบสามารถแชร์วัตถุดิบร่วมกันระหว่างคนในครอบครัวได้  

## Technical Success  
- Uptime ≥ 99% (ตาม CloudWatch Logs)  
- Response Time ของ API (CRUD) ≤ 500ms เฉลี่ย  
- DynamoDB Query Latency ≤ 50ms ต่อ Request  

## Team/Process Success  
- สมาชิกทุกคนมี Contribution ใน GitHub (Commits, Issues, PR)  
- ใช้ Wiki อัปเดต Progress ชัดเจนในแต่ละ Checkpoint  
- ระบบพัฒนาเสร็จ ≥ 90% ของ Objectives ที่ตั้งไว้  

## Well-Architected Alignment  
- **Security:** Authentication ผ่าน Cognito + IAM roles จำกัดสิทธิ  
- **Reliability:** Lambda Stateless, Retry Mechanism, Error Logs  
- **Performance Efficiency:** DynamoDB Keys ถูกต้อง, On-demand Scaling  
- **Operational Excellence:** Monitoring ผ่าน CloudWatch + CI/CD Pipeline  
- **Cost Optimization:** ใช้ Serverless (จ่ายตามใช้จริง ไม่ต้องมี EC2)  
