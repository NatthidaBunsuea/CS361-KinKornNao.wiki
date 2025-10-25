## Checkpoint #2
ช่วงเวลาดำเนินการ: 5 กันยายน 2568 - 28 ตุลาคม 2568

สิ่งที่ทำสำเร็จในรอบนี้

1. Event Handler System
      * เขียน Script สำหรับ EventHandler เพื่อรองรับการทำงานของระบบที่ต้องตอบสนองต่อเหตุการณ์ (Events) ต่าง ๆ
      * ระบบสามารถรับ Event จากหลายแหล่ง เช่น Lambda หรือ API Gateway และ Trigger ให้โมดูลอื่นทำงานต่อได้อัตโนมัติ
      * มีการทดสอบ EventFlow ครบทั้ง input/output เพื่อให้แน่ใจว่ากระบวนการเชื่อมต่อระหว่าง Services ทำงานได้จริง

2. Notification System
      * พัฒนา Code Script Notification สำหรับแจ้งเตือนผู้ใช้เมื่อเกิดเหตุการณ์สำคัญ เช่น วัตถุดิบใกล้หมดอายุ หรือระบบอัปเดตข้อมูล
      * เชื่อมต่อกับ AWS SNS เพื่อส่งข้อความอัตโนมัติ
      * มีระบบ logging การแจ้งเตือนและ retry mechanism กรณีส่งไม่สำเร็จ

3. CloudWatch Monitoring
      * ตั้งค่า AWS CloudWatch เพื่อเก็บ Log ของ EventHandler และ Notification System
      * เพิ่ม Metrics สำคัญ เช่น ErrorRate, Latency, และ InvocationCount
      * ตั้ง Alarm เพื่อแจ้งเตือนผ่าน SNS หากเกิดความผิดปกติ เช่น Lambda Error หรือ Timeout
      * Dashboard สำหรับติดตามประสิทธิภาพของระบบแบบเรียลไทม์

4. วางแผนจัดการ Feature ที่เหลือ
      * รวบรวมรายการ Feature ที่ยังไม่สมบูรณ์จาก Checkpoint ก่อนหน้า
      * จัดลำดับความสำคัญของ Feature และกำหนดผู้รับผิดชอบแต่ละส่วน
      * วางแผนการทำงาน Checkpoint 3 โดยแยกออกเป็น 3 กลุ่มหลัก: System Integration, Testing, และ Final Optimization
