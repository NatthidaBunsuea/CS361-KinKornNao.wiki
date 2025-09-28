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
![Initial-Architecture-Diagram.png](https://github.com/NatthidaBunsuea/CS361-KinKornNao/blob/main/images/Initial-Architecture-Diagram.png)
## Final Architecture Diagram
![Final-Architecture-Diagram.png](https://github.com/NatthidaBunsuea/CS361-KinKornNao/blob/main/images/Final-Architecture-Diagram.png)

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
### สภาพปัจจุบัน: ระบบใช้ S3 สำหรับหน้าเว็บ, API Gateway + JWT/Cognito สำหรับจัดการสิทธิ์,Lambda สำหรับประมวลผล, DynamoDB เก็บข้อมูล, และ SNS ส่งอีเมลแจ้งเตือนเวลา 7:00 น
1. Operational Excellence (ประสิทธิภาพในการดำเนินงาน)
* **จุดแข็ง:**
* * โค้ดแยกเป็นฟังก์ชันชัดเจน
* * มี CloudWatch Logs ตรวจสอบการทำงาน
* * การอัพเดตระบบทำได้ง่าย
* **จุดอ่อน:**
* * ยังไม่มีเอกสารขั้นตอนแก้ปัญหา (Runbook/Playbook)
* * ระบบ CI/CD ยังไม่ครบวงจร
* **แนวทางปรับปรุง:**
* * ใช้ GitHub Actions ท า lint, test, และ deploy จาก dev → prod
* * จัดเก็บ Log เป็น structured พร้อมใส่รหัสติดตาม (Correlation ID)
* * ทำหน้า Health Check / Status Page
* * เขียน Runbook แก้ปัญหาต่าง ๆ
2. Security (ความปลอดภัย)
* **จุดแข็ง:** 
* * ใช้ Cognito + JWT ตรวจสอบผู้ใช้
* * API Gateway มี Authorizer
* * หน้าเว็บ S3 static hosting ปลอดภัย
* **จุดอ่อน:**
* * สิทธิ์IAM อาจกว้างเกิน ไม่ได้กำหนดเฉพาะเจาะจง
* * การจัดการ secret หรือ parameter ยังไม่ชัดเจน
* * การตั้ค่า CORS ผิดพลาด อาจทำให้เกิด 401
* **แนวทางปรับปรุง:**
* * กำหนด IAM แบบ least-privilege ให้ Lambda, DynamoDB, SNS
* * เก็บ secret/parameter ใน SSM Parameter Store
* * ควบคุม CORS ให้อนุญาตเฉพาะ origin ที่จำเป็น
* * จัดการ Token ฝั่งหน้าเว็บให้รองรับการหมดอายุและรีเฟรช
3. Reliability (ความเสถียร)
* **จุดแข็ง:**
* * ใช้ Serverless ลดจุดล้มเหลว
* * AWS ให้บริการ Multi-AZ อยู่แล้ว
* **จุดอ่อน:**
* * ระบบแจ้งเตือนยังไม่มี Retry/DLQ
* * การเขียนข้อมูลซ้ำายังไม่ได้ป้องกัน
* * ไม่มี Alarm ติดตาม SLA
* **แนวทางปรับปรุง:**
* * ตั้ง DLQ + Retry สำหรับ Lambda และ SNS
* * ใช้ Idempotency Key ป้องกันเขียนซ้ำ
* * ทำ CloudWatch Alarm สำหรับ 5xx, latency, throttling
* * Backup และ export ข้อมูลส าคัญเป็นประจำ
4. Performance Efficiency (ประสิทธิภาพ)
* **จุดแข็ง:**
* * DynamoDB ตอบสนองเร็ว
* * Lambda scale อัตโนมัติ
* **จุดอ่อน:**
* * Schema หรือIndex อาจยังไม่เหมาะกับ use case หลายมิติ
* * ไม่มี caching
* * Cold start ของ Lambda ยังไม่ได้คำนึงถึง
* **แนวทางปรับปรุง:**
* * ออกแบบ Primary Key หรือ Sort Key และ GSI ให้เหมาะกับ use case
* * Query เฉพาะ field ที่ต้องใช
* * เปิด short-lived cache สำหรับอ่านข้อมูลบ่อย
* * ปรับ Lambda memory และ Node version ให้เหมาะสม
5. Cost Optimization (การใช้ค่าใช้จ่ายอย่างเหมาะสม)
* **จุดแข็ง:**
* * จ่ายตามที่ใช้จริง ไม่มีเซิร์ฟเวอร์ค้าง
* **จุดอ่อน:**
* * ยังไม่มี Budget/Alert
* * Provisioned RCU/WCU ไม่ถูกคำนึงถึง
* * งาน Batch/Scan เสี่ยงค่าใช้จ่ายบานปลาย
* **แนวทางปรับปรุง:**
* * ตั้ง AWS Budgets + Alarm
* * ใช้ On-demand / ปรับ RCU/WCU ให้เหมาะสม
* * ลดการ Scan/Batch write-read ขนาดใหญ่
6. Sustainability (ความยั่งยืน)
* **จุดแข็ง:**
* * Serverless ใช้ทรัพยากรตามจำป็น
* **จุดอ่อน:**
* * ไม่มีการตรวจงานที่ซ้ำกัน
* * ไม่มีนโยบายล้างข้อมูลชั่วคราว
* **แนวทางปรับปรุง:**
* * ลบข้อมูลชั่วคราวด้วย TTL
* * ปิดทรัพยากร dev ที่ไม่ใช
* * รวม Log/Metric และตั้งนโยบาย retention