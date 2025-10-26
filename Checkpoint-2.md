# Checkpoint #2

**ช่วงเวลาดำเนินการ:** 29 กันยายน 2568 - 20 ตุลาคม 2568  

![taskboard-1](https://github.com/NatthidaBunsuea/CS361-KinKornNao/blob/main/images/taskboard-1.png)


![taskboard-2](https://github.com/NatthidaBunsuea/CS361-KinKornNao/blob/main/images/taskboard-2.png)

---

### สิ่งที่ทำสำเร็จในรอบนี้

1. **Code Script EventHandler (Lambda Event Handler)**
   - พัฒนา EventHandler สำหรับจัดการเหตุการณ์ (Events) ภายในระบบ เช่น การเพิ่ม/แก้ไข/ลบวัตถุดิบ  
   - รองรับการ Trigger จาก AWS Lambda และ API Gateway  
   - เขียน Script เพื่อประมวลผลเหตุการณ์แบบอัตโนมัติ เช่น การอัปเดตรายการวัตถุดิบ หรือแจ้งเตือนหมดอายุ  
   - ทดสอบ Event Flow และ Integration ระหว่าง Service สำเร็จครบวงจร  

2. **Code Script Notification (Email Notification via SNS/SES)**
   - พัฒนา Notification System เชื่อมต่อกับ AWS SNS สำหรับส่งการแจ้งเตือนอัตโนมัติไปยังอีเมลผู้ใช้
   - ออกแบบฟังก์ชันรองรับการแจ้งเตือนของวัตถุดิบใน DynamoDB ที่จะหมดอายุใน 3 วัน และหมดอายุแล้ว
   - ออกแบบฟังก์ชันแนะนำเมนูใช้ข้อมูลหมวดหมู่ของวัตถุดิบเพื่อเลือกเมนูแนะนำ → สร้างเมนูรายการวัตถุดิบ → เพิ่มคอลัมน์ “เมนูแนะนำ” → ตรวจสอบว่าเมนูแสดงถูกต้องและสัมพันธ์กับประเภทอาหาร
   - ใช้ EventBridge Schedule เรียกใช้งานทุกวันเวลา 07:00 น. 
   - มีระบบ Logging และ Retry กรณีส่งไม่สำเร็จ  
   - ทดสอบการทำงานร่วมกับ EventHandler และ CloudWatch เรียบร้อย  

3. **CloudWatch Monitoring**
   - เปิดใช้งาน Amazon CloudWatch สำหรับเก็บ Log และ Metric จาก Lambda Function  
   - เพิ่ม Metrics สำคัญ เช่น `InvocationCount`, `ErrorRate`, `Duration`  
   - ตั้งค่า CloudWatch Alarm แจ้งเตือนผ่าน SNS เมื่อระบบมี Error หรือ Timeout  
   - สร้าง Dashboard เพื่อดูสถานะและประสิทธิภาพระบบแบบเรียลไทม์  

4. **วางแผนจัดการ Feature ที่เหลือ**
   - วิเคราะห์และจัดลำดับความสำคัญของ Feature ที่ยังไม่สมบูรณ์  
   - แบ่ง Feature ตามหมวด เช่น Integration, Optimization, Analytics  
   - จัดทำแผนการพัฒนาใน Final พร้อมกำหนด Timeline และผู้รับผิดชอบ  

5. **เปิดใช้งาน Service หลัก:** Lambda, SNS, CloudWatch, IAM Roles & Policies  

---

### Progress Report

**🔎 GitHub Repo Status**  
- Issues ทั้งหมด: 17 → เสร็จแล้ว 11  
  - Bug: 1 (แก้ไขแล้ว)  
  - Enhancement: 8 (ปิดแล้ว 5, กำลังทำ 3)  

---

### Situation

หลังจาก Checkpoint 1 ระบบหลักทำงานได้ครบในส่วนของฐานข้อมูลและ UX/UI  
แต่ยังไม่มีระบบตรวจสอบสถานะหรือแจ้งเตือนวัตถุดิบหมดอายุอัตโนมัติ  

**Pain Points ที่พบ:**  
- ขาดระบบแจ้งเตือนเมื่อเกิด Error หรือ Event ผิดพลาด  
- ไม่มีเครื่องมือมอนิเตอร์และดู Log แบบรวมศูนย์  
- ระบบ Event ยังต้อง Trigger ด้วยมือ  

---

### Task

- พัฒนา Script สำหรับ EventHandler และ Notification  
- เปิดใช้งาน CloudWatch สำหรับเก็บ Log และ Metrics  
- ตั้งค่า Alarm และ SNS สำหรับแจ้งเตือนอัตโนมัติ  
- วางแผน Feature ที่เหลือสำหรับ Final  
- **KPI:**  
  - Event Trigger latency < 1.5s  
  - Notification success rate ≥ 98%  
  - CloudWatch Monitoring uptime 100%  
  - ความก้าวหน้าโครงการเพิ่มขึ้นอย่างน้อย 15%  

---

### Action

1. **EventHandler**
   - เขียน Script สำหรับ Trigger Event และจัดการ flow อัตโนมัติ  
   - ทดสอบการเชื่อมโยงกับ Lambda และ API Gateway  
   - เพิ่มระบบ logging สำหรับแต่ละ Event  

2. **Notification**
   - ใช้ AWS SNS สำหรับส่งข้อความแจ้งเตือนผ่านอีเมล  
   - เพิ่ม retry mechanism กรณีส่งไม่สำเร็จ  
   - ทดสอบระบบ end-to-end ระหว่าง Event → SNS → User  

3. **CloudWatch Monitoring**
   - เปิดใช้ Log Group และ Metric Filter สำหรับ Lambda  
   - ตั้ง Alarm แจ้งเตือนผ่าน SNS  
   - จัดทำ Dashboard สำหรับติดตามการทำงานของระบบ  

4. **Feature Planning**
   - สรุป Feature ที่เหลือและจัดลำดับ Priority  
   - แบ่งกลุ่มงานใน Final (Integration, Testing, Optimization)  
   - กำหนดผู้รับผิดชอบในแต่ละกลุ่มงาน  

---

### Result

- EventHandler และ Notification ทำงานครบวงจร  
- CloudWatch Monitoring พร้อมใช้งานและแจ้งเตือนอัตโนมัติ  
- ระบบสามารถตรวจจับ Error และแจ้งเตือนได้แบบเรียลไทม์  
- ได้แผนการพัฒนา Final ที่ชัดเจน  
- ความก้าวหน้าโครงการ: **75% → 90% (+15%)**  
- ระบบมีความพร้อมตามแนวทาง AWS Well-Architected Pillars:  
  - **Security:** ใช้ IAM แยกสิทธิ์เฉพาะ Service  
  - **Reliability:** CloudWatch ตรวจจับเหตุขัดข้องได้ทันที  
  - **Performance Efficiency:** Latency ต่ำกว่า 1.5 วินาทีต่อ Event  

---

# คุณลักษณะตาม Well-Architected Pillars

## EventHandler System
- **Operational Excellence:** แยก Logic ของ Event ชัดเจน ดูแลแก้ไขง่าย  
- **Reliability:** Event-driven ทำงานอัตโนมัติ ลด human error  
- **Performance Efficiency:** Trigger ภายใน <1.5 วินาที  

---

## Notification System
- **Security:** ใช้ IAM จำกัดสิทธิ์เฉพาะ SNS Topic ที่จำเป็น  
- **Operational Excellence:** มีระบบ Logging และ Retry ช่วยลดการส่งล้มเหลว  
- **Reliability:** แจ้งเตือนอัตโนมัติผ่าน SNS, รองรับกรณีระบบบางส่วนล้มเหลว  

---

## CloudWatch Monitoring
- **Operational Excellence:** ใช้ Dashboard และ Alarm ตรวจสอบระบบได้แบบเรียลไทม์  
- **Reliability:** มีการเก็บ Log ครบทุก Lambda Function  
- **Performance Efficiency:** ตรวจจับความผิดพลาดได้รวดเร็ว ลดเวลาแก้ไขปัญหา  

---

## IAM (Security Configuration)
- **Security:** แยก Role ของ Lambda, SNS, CloudWatch อย่างเหมาะสม  
- **Operational Excellence:** ลดความซับซ้อนในการกำหนดสิทธิ์  
- **Cost Optimization:** จำกัด Scope ของ Policy เฉพาะที่จำเป็น  

---

## AWS SNS (Notification Channel)
- **Performance Efficiency:** ส่งข้อความทันทีเมื่อเกิด Event สำคัญ  
- **Reliability:** รองรับการส่งซ้ำอัตโนมัติเมื่อส่งไม่สำเร็จ  
- **Cost Optimization:** คิดค่าใช้จ่ายตามจำนวนข้อความเท่านั้น  

---