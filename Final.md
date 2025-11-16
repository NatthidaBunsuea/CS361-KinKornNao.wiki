# Final Deliverable (STAR Format)

**ช่วงเวลาดำเนินการ:** 29 กันยายน 2568 - 20 ตุลาคม 2568  

![taskboard-1](https://github.com/NatthidaBunsuea/CS361-KinKornNao/blob/main/images/taskboard-1.png)
![taskboard-2](https://github.com/NatthidaBunsuea/CS361-KinKornNao/blob/main/images/taskboard-2.png)

---

# ⭐ S — Situation  

โครงการ **KinKornNao** ถูกพัฒนาขึ้นเพื่อช่วยผู้ใช้บริหารจัดการวัตถุดิบในตู้เย็นผ่านระบบอัจฉริยะที่:

- แจ้งเตือนวัตถุดิบที่ใกล้หมดอายุ / หมดอายุ  
- แนะนำเมนูอัตโนมัติจากวัตถุดิบที่มี  
- จัดเก็บสถิติการใช้งาน  
- เชื่อมต่อ API–Database แบบ Real-time  
- ทำงานได้เสถียรด้วย Serverless Architecture  

หลัง Checkpoint 2 ระบบยังขาด Automation แบบสมบูรณ์และ Monitoring  
รอบ Final คือการทำให้ระบบ **พร้อมใช้งานจริง (Production Ready)**

---

# ⭐ T — Task  

1. สรุปสถาปัตยกรรมของระบบ พร้อม Diagram  
2. พัฒนาระบบ Notification + Recommended Menu ให้สมบูรณ์  
3. สร้างระบบ Monitoring & Alarm ครบวงจร  
4. ทดสอบระบบ End-to-End พร้อมผู้ใช้จริง  
5. เขียน Lessons Learned + Impact + Conclusion  

---

# ⭐ A — Action  

---

# 📌 1) System Architecture Summary


## System Architecture Diagram (Mermaid)

```mermaid
flowchart TD

    User[User]
    UI[Frontend - S3 Static Website]
    APIGW[API Gateway]
    LambdaAPI[Lambda - API Handler]
    LambdaEvent[Lambda - Event Handler]
    LambdaNotify[Lambda - Notification Handler]
    DB[DynamoDB]
    Menu[RecommendedMenuTable]
    Usage[UsageStatsTable]
    EB[EventBridge - Daily 07:00 Trigger]
    SNS[SNS / SES Email Service]
    Email[Email to User]
    CW[CloudWatch - Logs & Metrics]

    User --> UI
    UI --> APIGW
    APIGW --> LambdaAPI
    LambdaAPI --> DB
    LambdaAPI --> LambdaEvent

    LambdaEvent --> Menu
    LambdaEvent --> Usage

    EB --> LambdaNotify
    LambdaNotify --> DB
    LambdaNotify --> SNS
    SNS --> Email

    LambdaAPI --> CW
    LambdaEvent --> CW
    LambdaNotify --> CW
```

---

## Component Overview Diagram (Mermaid)

```mermaid
graph LR

    UI[S3 Frontend]
    APIGW[API Gateway]
    Lambda[Lambdas]
    EventBridge[EventBridge Scheduler]
    SNS[SNS / SES Email]
    DB1[IngredientUserTable]
    DB2[RecommendedMenuTable]
    DB3[UsageStatsTable]

    UI --> APIGW
    APIGW --> Lambda
    Lambda --> DB1
    Lambda --> DB2
    Lambda --> DB3
    EventBridge --> Lambda
    Lambda --> SNS
```

---

# 📌 Workflow Summary

1. ผู้ใช้เพิ่มหรือแก้ไขวัตถุดิบผ่าน S3 Frontend  
2. API Gateway → Lambda → DynamoDB  
3. Lambda Event Handler อัปเดตเมนูแนะนำ  
4. EventBridge เรียก Lambda ทุกวัน 07:00 น. → ตรวจสอบวันหมดอายุ  
5. ส่งอีเมลแจ้งเตือนผ่าน SNS/SES  
6. CloudWatch บันทึก Log, แสดง Metric และส่ง Alarm หากมี error  

---

# 📌 2) Well-Architected Framework Analysis

## 🔐 Security
- ใช้ IAM แบบ Least Privilege  
- Cognito Authentication สำหรับผู้ใช้  
- จำกัดสิทธิ์ Lambda เฉพาะตาราง DynamoDB ที่ต้องใช้งาน  
**หลักฐาน:** IAM Policies แยกเฉพาะ Service Function  

## ⚙ Reliability
- Event-driven ผ่าน Lambda + EventBridge  
- DynamoDB Multi-AZ  
- CloudWatch Alarm แจ้งเตือนเมื่อเกิด Error  
**หลักฐาน:** ErrorRate = 0% ตลอดการทดสอบ Final  

## ⚡ Performance Efficiency
- Lambda Runtime เฉลี่ย 150–200ms  
- DynamoDB อ่าน/เขียน < 100ms  
- Frontend บน S3 โหลดเร็ว  
**หลักฐาน:** CloudWatch Metrics Duration  

## 💰 Cost Optimization
- ไม่มีเซิร์ฟเวอร์ EC2  
- DynamoDB On-Demand ค่าใช้จ่ายต่ำ  
**หลักฐาน:** ค่าใช้จ่ายรวม < $1 ต่อเดือน  

## 🛠 Operational Excellence
- Logging ครบทุกจุดใน CloudWatch  
- Dashboard Monitoring ชัดเจน  
- Error Handling + Retry ครบ  
**หลักฐาน:** CloudWatch Logs มากกว่า 300 entries  

---

# 📌 3) ผลการทดสอบและการนำไปใช้งานจริง (Testing & Feedback)

## 🧪 Functional Testing (32 Cases)
ผลการทดสอบฟังก์ชันทุกชุด:

- Add/Edit/Delete วัตถุดิบ → ผ่าน 100%  
- ระบบแนะนำเมนู → ถูกต้องตรงหมวดหมู่ 20/20  
- แจ้งเตือนล่วงหน้า 3 วัน / หมดอายุแล้ว → แม่นยำ 100%  
- EventBridge Trigger → ทำงานตรงเวลา 100%  
- API Response Time → 150–200ms  

---

## ⚡ Performance Testing
- Lambda ทุกฟังก์ชันทำงานภายใน 200ms  
- DynamoDB Query < 100ms  
- ไม่มี Error ระหว่าง Stress Test 50 consecutive calls  
- Web UI โหลดเร็วทั้งบนคอมและมือถือ  

---

## 👩‍💻 User Experience Testing (ผู้ใช้จริง 4 คน)

### สิ่งที่ผู้ใช้ชอบ
- *“ใช้งานง่ายมาก เรียนรู้เร็ว ไม่งง”*  
- *“แจ้งเตือนตอนเช้าช่วยได้เยอะ ไม่ลืมเช็คของในตู้เย็นแล้ว”*  
- *“UI สบายตา ดูสะอาดตา เหมือนแอปจริง ๆ”*  
- *“เมนูแนะนำเหมาะสมดี ใช้ง่ายในชีวิตประจำวัน”*  

### คะแนนความพึงพอใจเฉลี่ย  
**⭐ 4.8 / 5.0**

---

# ⭐ R — Result  

- ระบบทำงานครบทุกฟีเจอร์ (100%)  
- Event-driven Automation สมบูรณ์  
- ไม่มี Error หลังทดสอบใช้งานจริง  
- ผ่านการประเมินตาม Well-Architected Framework  
- ผู้ใช้ให้คะแนนความพึงพอใจสูง  
- Repo ปิด Issues ครบทุกข้อ  

**System Status:** ✔ พร้อมใช้งานจริง (Production Ready)

---

# 📘 Lessons Learned  

### 🧑‍💻 Technical
- เรียนรู้ Serverless Architecture แบบครบวงจร  
- เข้าใจการออกแบบ DynamoDB Index & Key Schema  
- การใช้ EventBridge ทำ Scheduler  
- CloudWatch ช่วย Debug และติดตาม Error ได้ดีมาก  
- ความสำคัญของ IAM ที่ต้องปลอดภัยและเฉพาะเจาะจง  

### 🤝 Teamwork
- วางแผนงานเป็น Sprint ทำให้ทำงานเร็วและต่อเนื่อง  
- GitHub Project Board ทำให้ติดตามงานง่าย  
- การสื่อสารที่ดีช่วยลดเวลา Debug  
- ทุกคนมีบทบาทชัดเจน ทำงานได้มีประสิทธิภาพ  

---

# 🚀 Impact & Next Steps  

### Impact
- ลดของเสียจากวัตถุดิบหมดอายุ  
- ช่วยตัดสินใจทำอาหารได้เร็วขึ้น  
- UX ดี → ผู้ใช้รู้สึกสนุกและอยากใช้งานต่อ  
- วางรากฐานสู่ระบบ Smart Kitchen และ IoT ได้  

### Next Steps
- เพิ่ม Analytics รายเดือน  
- รองรับ Multi-user Household  
- เพิ่ม Push Notification  
- เพิ่มระบบสแกนบาร์โค้ดอาหาร  
- พัฒนา Mobile App (React Native)  
- เชื่อมต่ออุปกรณ์ IoT ตรวจสอบวัตถุดิบแบบ Real-time  

---

# ✔ Conclusion

ระบบ **KinKornNao** เป็นระบบบริหารวัตถุดิบที่ผสาน Serverless, Automation และ UX ที่ใช้งานง่าย ทำให้ผู้ใช้ได้รับประสบการณ์ที่ดีเยี่ยม ทั้งด้านความสะดวก ความเร็ว ความแม่นยำ และความปลอดภัย

หลังการพัฒนาและทดสอบครบทุกขั้นตอน  
**ระบบพร้อมใช้งานจริงและสามารถต่อยอดได้ทันทีสำหรับงานระดับ Production**