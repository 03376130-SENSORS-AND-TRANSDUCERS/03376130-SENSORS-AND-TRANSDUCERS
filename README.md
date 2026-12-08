# -03376130-SENSORS-AND-TRANSDUCERS


### Course Description

ศึกษาและปฏิบัติในหัวข้อ ชนิดและคุณสมบัติของเซนเซอร์และทรานสดิวเซอร์ การวัดและการเชื่อมต่อ การแก้ปัญหา ความแม่นยำในการวัด สัญญาณรบกวน A/D D/A การประยุกต์ใช้งานผ่านการทำโครงงาน

Study and practice in types and characteristics of sensors and transducers, measurement and interfacing, troubleshooting, measurement accuracy, noise and interference, A/D and D/A conversion, and project-based applications.

---

###### Course Learning Outcomes (CLOs)

Upon completion of this course, students are expected to be able to

| CLO ID | CLO Description |
| ------ | --------------- |
| CLO-1  | อธิบายกลไกเชิงกายภาพของวัสดุ ชนิด คุณสมบัติ หลักการทำงานของเซนเซอร์ ทรานสดิวเซอร์ และการแปลงสัญญาณ (A/D, D/A) เพื่อเลือกใช้งานได้อย่างถูกต้อง |
| CLO-2  | เชื่อมต่อเซนเซอร์ ทรานสดิวเซอร์ วงจรปรับสภาพสัญญาณ และวงจรขับโหลดเข้ากับระบบควบคุม พร้อมตรวจวัดและบันทึกค่าการทำงานด้วยเครื่องมือวัดทางไฟฟ้าได้อย่างถูกต้อง |
| CLO-3  | วิเคราะห์สาเหตุของความคลาดเคลื่อน สัญญาณรบกวน ดำเนินการสอบเทียบ (Calibration) และแก้ไขปัญหาการใช้งานเซนเซอร์และทรานสดิวเซอร์ให้ทำงานได้ตามเกณฑ์ที่กำหนด |
| CLO-4  | ออกแบบและประยุกต์ใช้เซนเซอร์และทรานสดิวเซอร์ร่วมกับระบบควบคุม เพื่อจัดทำโครงงานรายวิชาที่ผ่านการทดสอบความแม่นยำได้อย่างเป็นระบบ |

###### Note to Instructors

- รายวิชานี้จัดการเรียนการสอนให้แก่นักศึกษาสาขาเทคโนโลยีคอมพิวเตอร์ โดยเน้นการสร้างสะพานเชื่อมระหว่างโลกกายภาพและโลกดิจิทัล (**Physical →  Cyber Bridge**) เพื่อเตรียมความพร้อมสู่รายวิชา IoT และระบบสมองกลฝังตัว
- **แนวทางเครื่องมือและฮาร์ดแวร์ปฏิบัติการ (2/2569):**
  1. **ดิจิทัลมัลติมิเตอร์ (Digital Multimeter — DMM):** ยืมใช้จากหลักสูตรเพื่อกระตุ้นให้นักศึกษาสายคอมพิวเตอร์ได้ฝึกทักษะการใช้เครื่องมือวัดทางไฟฟ้าจริง (วัดแรงดัน กระแส ความต้านทาน ความต่อเนื่อง และตรวจสอบระดับแรงดัน 3.3V ก่อนเชื่อมต่อขาไมโครคอนโทรลเลอร์)
  2. **บอร์ดไมโครคอนโทรลเลอร์หลัก:** ใช้ **ESP32-C6 SuperMini** (ให้ยืมใช้งานตลอดภาคเรียน — 32-bit RISC-V, 12-bit ADC, USB-C Native Serial/JTAG, Onboard RGB LED, รองรับ Wi-Fi 6 / BLE 5) ควบคู่กับการเปรียบเทียบเชิงเทคนิคกับบอร์ด **Arduino** ที่มีอยู่เดิมในห้องปฏิบัติการ (เช่น เทียบระบบ 5V vs 3.3V และความละเอียด 10-bit vs 12-bit ADC)
  3. **ข้อควรระวังด้านฮาร์ดแวร์ ESP32-C6:** ชิป ESP32-C6 ทำงานที่ระดับแรงดัน **3.3V Logic** (ห้ามป้อน 5V เข้าขา GPIO/ADC โดยตรง) และไม่มีภาค DAC ภายในตัว จึงออกแบบแล็บ D/A ด้วย **LEDC PWM + RC Low-Pass Filter** ควบคู่กับ **External I2C DAC (เช่น MCP4725)**
 
- 
###### Study Plan

**Session 1 โลกกายภาพสู่โลกไซเบอร์ 6 โดเมนพลังงาน และเครื่องมือวัดพื้นฐาน**

- **บรรยายแนะนำรายวิชา** แนวทางการวัดผล และโครงงานประจำวิชา  
    - นิยามและความแตกต่างของ Sensor, Transducer และ Actuator
    - ภาพรวมการแปลงพลังงานข้าม 6 โดเมน (Mechanical, Thermal, Optical, Electrical, Magnetic, Chemical) ทั้งทิศทางรับสัญญาณและส่งกำลัง
    - โครงสร้างวัสดุและกลไกพื้นฐานที่ตอบสนองต่อสิ่งเร้าทางกายภาพ
    - รู้จักเครื่องมือวัดทางไฟฟ้าพื้นฐาน (Digital Multimeter) และสถาปัตยกรรมบอร์ด ESP32-C6 SuperMini เทียบกับบอร์ด Arduino
- **ปฏิบัติการทดลองฝึกใช้งาน** ดิจิทัลมัลติมิเตอร์ (DMM)
    - วัดความต่อเนื่อง (Continuity), วัดความต้านทาน (R), วัดแรงดันไฟตรง (VDC 3.3V และ 5V) และข้อควรระวังในการตั้งย่านวัด
    - เตรียมสภาพแวดล้อมการพัฒนา (USB-C Native Serial) บนบอร์ด ESP32-C6 SuperMini ทดสอบส่งข้อความ Serial Monitor และควบคุม RGB LED บนบอร์ด
    - สำรวจชิ้นส่วนเซนเซอร์และทรานสดิวเซอร์สำหรับแปลงพลังงานในโดเมนต่าง ๆ

**Session 2 วิทยาการการวัดและคุณลักษณะของเซนเซอร์และเครื่องมือวัด** 

- บรรยาย
    - คุณลักษณะเชิงสถิต (Static Characteristics) Accuracy vs Precision, Resolution, Sensitivity, Range/Span, Linearity, Hysteresis และ Drift
    - คุณลักษณะเชิงพลวัต (Dynamic Characteristics) Response Time (Time Constant), Bandwidth และความเฉื่อยของระบบวัด
    - ความต้านทานอินพุต (Input Impedance) และปรากฏการณ์โหลด (Loading Effect)
    - การอ่านเอกสารข้อมูลจำเพาะ (Datasheet Reading) และการแปลงระดับแรงดัน 5V เป็น 3.3V อย่างปลอดภัยด้วยวงจรแบ่งแรงดัน
- ปฏิบัติการทดลอง 1
    - ต่อวงจรแบ่งแรงดัน (Voltage Divider) ที่ระดับความต้านทานต่ำ–สูง แล้วใช้ ดิจิทัลมัลติมิเตอร์ วัดแรงดันเทียบกับค่าคำนวณทางทฤษฎี
    - ออกแบบและทดสอบวงจรลดแรงดันจากแหล่งจ่าย 5V ลงไม่เกิน 3.3V พร้อมใช้ DMM ยืนยันความปลอดภัยก่อนป้อนเข้าขาอินพุต ESP32-C6
    - บันทึกความคลาดเคลื่อนและคำนวณเปอร์เซ็นต์ความผิดพลาด (% Error)


**Session 3 การแปลงสัญญาณแอนะล็อกเป็นดิจิทัล**

- บรรยาย
    - กระบวนการแปลงสัญญาณแอนะล็อกเป็นดิจิทัล Sampling, Quantization, Bit-Depth (10-bit บน Arduino vs 12-bit บน ESP32-C6 vs 24-bit External AFE) และแรงดันอ้างอิง (Vref)
    - โครงสร้างขา ADC ของ ESP32-C6 (GPIO0–GPIO6), การตั้งค่า Attenuation และข้อจำกัดช่วงเชิงเส้นของ SAR ADC
    - วงจรปรับสภาพสัญญาณพื้นฐานด้วยออปแอมป์ Voltage Divider, Wheatstone Bridge, Op-Amp (Buffer / Non-Inverting Gain) และชิป AFE เฉพาะทาง
- ปฏิบัติการทดลอง 2
    - อ่านค่าแรงดันแอนะล็อกจากตัวต้านทานปรับค่าได้ผ่าน 12-bit ADC ของ ESP32-C6 SuperMini เทียบกับค่าที่วัดได้จริงจาก ดิจิทัลมัลติมิเตอร์ การคำนวณเพื่อสอบเทียบ (Calibration) โดยใช้ Excel
    - ทดลองวงจร Op-Amp Buffer/Gain และสังเกตกราฟสัญญาณแบบเรียลไทม์ผ่าน Serial Plotter / Data Logger

---

Teaching methods

บรรยาย ถามตอบ ปฏิบัติการทดลอง ค้นคว้า มอบหมายแบบฝึกหัด

---

Instruction mode

On-campus (240 mins)

---

CLOs

CLO-1

CLO-2

---

Instructors

KOSON TRACHU

---

Remarks

บรรยาย 120 นาที ปฏิบัติ 120 นาที

[Session 4](https://syllabus.kmitl.ac.th/course-syllabus/03376130#unit4)

Topics

**การแปลงสัญญาณดิจิทัลเป็นแอนะล็อก (D/A Conversion) และวงจรขับทรานสดิวเซอร์ขาออก (Output Driving)**

- บรรยาย
    - หลักการแปลงสัญญาณดิจิทัลเป็นแอนะล็อก
    - R-2R Ladder / External I2C DAC (MCP4725) เทียบกับเทคนิค PWM + RC Low-Pass Filter (กรณีไมโครคอนโทรลเลอร์ที่ไม่มี DAC ในตัวอย่าง ESP32-C6)
    - ข้อจำกัดด้านกระแสและแรงดันของขา GPIO (3.3V) — เหตุใดจึงขับโหลดกำลังสูงโดยตรงไม่ได้
    - วงจรขับทรานสดิวเซอร์ขาออก: BJT / Logic-Level MOSFET Switch, Optocoupler Isolation และ Flyback Diode ป้องกันแรงดันกระชากย้อนกลับ
- ปฏิบัติการทดลอง 3 
    - สร้างสัญญาณแอนะล็อกด้วย LEDC PWM + RC Low-Pass Filter บน ESP32-C6 SuperMini
    - การใช้ดิจิทัลมัลติมิเตอร์ วัดค่าแรงดัน DC เฉลี่ยตาม Duty Cycle (0–100%) 
    - การใช้วงจร R-2R Ladder ขนาด 4 บิต เพื่อแปลงสัญญาณ DAC

---

Teaching methods

บรรยาย ถามตอบ ปฏิบัติการทดลอง มอบหมายแบบฝึกหัด

---

Instruction mode

On-campus (240 mins)

---

CLOs

CLO-1

CLO-2

---

Instructors

KOSON TRACHU

---

Remarks

บรรยาย 120 นาที ปฏิบัติ 120 นาที

[Session 5](https://syllabus.kmitl.ac.th/course-syllabus/03376130#unit5)

Topics

**เซนเซอร์และทรานสดิวเซอร์โดเมนแสงและออปโตอิเล็กทรอนิกส์**

- บรรยาย
    - กลไกโฟตอน–อิเล็กตรอนในสารกึ่งตัวนำ Photoconductive (LDR), Photovoltaic/Photodiode, Phototransistor และ Electroluminescence (LED/IR)
    - เซนเซอร์วัดแสงดิจิทัล (I2C Lux/Color Sensor) และหลักการวัดระยะทางด้วยแสง (IR Proximity & Time-of-Flight)
    - การแยกสัญญาณทางไฟฟ้าด้วยแสง (Optocoupler)
- ปฏิบัติการทดลอง 4
    - ใช้ดิจิทัลมัลติมิเตอร์ วัดความต้านทานของ LDR ในสภาพแสงต่าง ๆ เทียบกับการอ่านผ่าน ADC ของ ESP32-C6
    - เปรียบเทียบเวลาตอบสนอง (Response Time) ระหว่าง LDR กับ Photodiode บน Serial Plotter และทดลองใช้ LED รับแสงแบบกลับทาง / วงจร Optocoupler

---

Teaching methods

บรรยาย ถามตอบ ปฏิบัติการทดลอง ค้นคว้า

---

Instruction mode

On-campus (240 mins)

---

CLOs

CLO-1

CLO-2

---

Instructors

KOSON TRACHU

---

Remarks

บรรยาย 120 นาที ปฏิบัติ 120 นาที

[Session 6](https://syllabus.kmitl.ac.th/course-syllabus/03376130#unit6)

Topics

**เซนเซอร์และทรานสดิวเซอร์โดเมนความร้อนและเทอร์โมอิเล็กทริก (Thermal & Thermoelectric)**

- บรรยาย
    - ฟิสิกส์ความร้อนในวัสดุ โลหะต้านทานความร้อน (RTD), สารกึ่งตัวนำเทอร์มิสเตอร์ (NTC/PTC และสมการ Steinhart-Hart / Beta), เซนเซอร์อุณหภูมิวงจรรวม (LM35/DS18B20)
    - ปรากฏการณ์ Seebeck Effect (Thermocouple) และ Peltier Effect (Thermoelectric Cooler — TEC) การแปลงพลังงานความร้อน–ไฟฟ้าแบบสองทิศทาง
    - ปัญหา Self-Heating และเวลาคงที่ทางความร้อน (Thermal Time Constant)
- ปฏิบัติการทดลอง 5
    - วัดความต้านทานและแรงดันของ NTC / LM35 ด้วย ดิจิทัลมัลติมิเตอร์ ควบคู่กับการเก็บกราฟการตอบสนองความร้อนบน ESP32-C6 SuperMini
    - ทดลองแผ่น Peltier (TEC) สองทิศทาง  วัดแรงดัน Seebeck จากความต่างอุณหภูมิด้วย DMM ย่าน mV และจ่ายไฟสังเกตด้านร้อน–เย็น

---

Teaching methods

บรรยาย ถามตอบ ปฏิบัติการทดลอง ค้นคว้า

---

Instruction mode

On-campus (240 mins)

---

CLOs

CLO-1

CLO-2

---

Instructors

KOSON TRACHU

---

Remarks

บรรยาย 120 นาที ปฏิบัติ 120 นาที

[Session 7](https://syllabus.kmitl.ac.th/course-syllabus/03376130#unit7)

Topics

**เซนเซอร์และทรานสดิวเซอร์โดเมนกลศาสตร์และเพียโซอิเล็กทริก**

- บรรยาย
    - ปรากฏการณ์ Piezoresistive, Strain Gauge, โครงสร้าง Load Cell แบบ Wheatstone Bridge และการใช้ชิป AFE ความละเอียดสูง 24-bit (HX711)
    - ปรากฏการณ์ Direct & Converse Piezoelectric Effect ในผลึก PZT (ใช้เป็นทั้งตัวรับแรงสั่นสะเทือนและตัวกำเนิดเสียง/คลื่นอัลตราโซนิก 40 kHz)
    - หลักการวัดระยะทางด้วยคลื่นเสียงอัลตราโซนิก (Time-of-Flight) และข้อจำกัดจากอุณหภูมิ/มุมสะท้อน
- ปฏิบัติการทดลอง 6
    - ทดลอง Piezo Disc สองโหมด — เคาะจับสัญญาณแรงสั่นสะเทือน (พร้อมวงจรป้องกันแรงดันเกิน 3.3V) และป้อนสัญญาณ PWM จาก ESP32-C6 ขับเสียงความถี่ต่าง ๆ
    - เชื่อมต่อ Load Cell + HX711 (หรือ Ultrasonic Sensor) เข้ากับ ESP32-C6 SuperMini อ่านค่าดิบและตรวจเช็กแรงดันเลี้ยงวงจรด้วย DMM

---

Teaching methods

บรรยาย ถามตอบ ปฏิบัติการทดลอง ค้นคว้า

---

Instruction mode

On-campus (240 mins)

---

CLOs

CLO-1

CLO-2

---

Instructors

KOSON TRACHU

---

Remarks

บรรยาย 120 นาที ปฏิบัติ 120 นาที

[Session 8](https://syllabus.kmitl.ac.th/course-syllabus/03376130#unit8)

Topics

การประเมินผลกลางภาค (Midterm Evaluation)

สอบกลางภาค (Midterm Assessment) ประเมิน CLO-1 และ CLO-2 พร้อมส่งหัวข้อแนวคิดโครงงานรายวิชา

---

Teaching methods

สอบกลางภาค

---

Instruction mode

On-campus (180 mins)

---

CLOs

CLO-1

CLO-2

---

Instructors

KOSON TRACHU

---

Remarks

สอบกลางภาค 180 นาที

[Session 9](https://syllabus.kmitl.ac.th/course-syllabus/03376130#unit9)

Topics

**โดเมนแม่เหล็กไฟฟ้า (Electromagnetic)** 

- บรรยาย
    - ปรากฏการณ์ Hall Effect (สวิตช์แม่เหล็กและเซนเซอร์วัดกระแสไม่สัมผัส เช่น ACS712) และการเหนี่ยวนำแม่เหล็กไฟฟ้าของฟาราเดย์ (Back-EMF)
    - ทรานสดิวเซอร์ขาออกเชิงแม่เหล็กไฟฟ้า: DC Motor, Servo Motor, Relay, Solenoid และ Speaker
- ปฏิบัติการทดลอง 7
    - ทดสอบ Hall Effect Sensor กับแม่เหล็กถาวร
    - หมุนแกน DC Motor วัดแรงดันเหนี่ยวนำ (Back-EMF) ด้วย ดิจิทัลมัลติมิเตอร์

---

Teaching methods

บรรยาย ถามตอบ ปฏิบัติการทดลอง ค้นคว้า

---

Instruction mode

On-campus (240 mins)

---

CLOs

CLO-1

CLO-2

---

Instructors

KOSON TRACHU

---

Remarks

บรรยาย 120 นาที ปฏิบัติ 120 นาที

[Session 10](https://syllabus.kmitl.ac.th/course-syllabus/03376130#unit10)

Topics

**โดเมนเคมี/สิ่งแวดล้อม และข้อจำกัดเชิงวัสดุ (Chemical, Environmental & Drift)**

- บรรยาย
    - หลักการทำงานของเซนเซอร์ก๊าซโลหะออกไซด์ (MOX / SnO2 เช่นตระกูล MQ) เหตุใดต้องอุ่นฮีตเตอร์ (Preheat), การใช้พลังงาน และอาการค่าลอย (Drift)
    - เซนเซอร์ความชื้นและสิ่งแวดล้อม เปรียบเทียบหัววัดความชื้นดินแบบ Resistive vs Capacitive (ปัญหาการกัดกร่อนอิเล็กโทรดและค่า Dielectric ของน้ำ) และเซนเซอร์ดิจิทัล I2C (เช่น SHT/BME)
    - ข้อจำกัดอายุการใช้งานและสภาพแวดล้อมที่มีผลต่อความน่าเชื่อถือของเซนเซอร์
- ปฏิบัติการทดลอง 8
    - เก็บกราฟ Warm-up Curve และ Drift ของเซนเซอร์ก๊าซ
    - เทียบเสถียรภาพหัววัดความชื้นดินแบบ Resistive กับ Capacitive บน ESP32-C6 SuperMini พร้อมวัดกระแสที่วงจรใช้จริงด้วย ดิจิทัลมัลติมิเตอร์

---

Teaching methods

บรรยาย ถามตอบ ปฏิบัติการทดลอง วิเคราะห์ข้อมูล

---

Instruction mode

On-campus (240 mins)

---

CLOs

CLO-1

CLO-2

CLO-3

---

Instructors

KOSON TRACHU

---

Remarks

บรรยาย 120 นาที ปฏิบัติ 120 นาที

[Session 11](https://syllabus.kmitl.ac.th/course-syllabus/03376130#unit11)

Topics

**ความแม่นยำในการวัดและการสอบเทียบเซนเซอร์ (Measurement Accuracy & Calibration)**

- บรรยาย
    - การจำแนกความคลาดเคลื่อน Systematic Error (Offset / Gain Error) เทียบกับ Random Error (ค่าเฉลี่ย Mean และส่วนเบี่ยงเบนมาตรฐาน SD)
    - กระบวนการสอบเทียบ (Calibration) การสอบเทียบ 1 จุด, 2 จุด (Two-Point Linear Calibration), การฟิตเส้นโค้ง (Polynomial Curve Fitting) และตารางเปิดค่า (Look-Up Table — LUT) สำหรับเซนเซอร์ไม่เป็นเชิงเส้น (เช่น NTC)
    - การจัดเก็บค่าสัมประสิทธิ์การสอบเทียบในหน่วยความจำถาวรของไมโครคอนโทรลเลอร์ (NVS/EEPROM)
- ปฏิบัติการทดลอง 9
    - ดำเนินการสอบเทียบเซนเซอร์ (เช่น Load Cell / NTC / Ultrasonic หรือ ADC) เทียบกับค่าอ้างอิงมาตรฐานและดิจิทัลมัลติมิเตอร์ นำข้อมูล CSV มาคำนวณสมการ Gain/Offset และอัปโหลดกลับลง ESP32-C6 เพื่อพิสูจน์ว่าความคลาดเคลื่อนลดลงตามเกณฑ์

---

Teaching methods

บรรยาย ถามตอบ ปฏิบัติการทดลอง วิเคราะห์ข้อมูล

---

Instruction mode

On-campus (240 mins)

---

CLOs

CLO-2

CLO-3

---

Instructors

KOSON TRACHU

---

Remarks

บรรยาย 120 นาที ปฏิบัติ 120 นาที

[Session 12](https://syllabus.kmitl.ac.th/course-syllabus/03376130#unit12)

Topics

**สัญญาณรบกวน การรบกวนทางแม่เหล็กไฟฟ้า และการกรองสัญญาณ (Noise, EMI & Filtering)**

- บรรยาย
    - แหล่งกำเนิดสัญญาณรบกวนในระบบจริง 50 Hz Power-line Hum, Power Supply Ripple, Floating Pin, สายสัญญาณยาว และ EMI/Back-EMF จากโหลดขาออก (Relay/Motor/PWM) ที่ย้อนมากวนวงจรเซนเซอร์
    - การลดสัญญาณรบกวนฝั่งฮาร์ดแวร์ Decoupling/Bypass Capacitor, RC Low-Pass Filter, Pull-up/Pull-down และการจัดวางกราวด์ (Star Grounding)
    - การกรองสัญญาณฝั่งซอฟต์แวร์บนไมโครคอนโทรลเลอร์: Simple Moving Average (SMA), Median Filter (กำจัด Spike) และ Exponential Moving Average (EMA)
- ปฏิบัติการทดลอง 10
    - จำลองสถานการณ์รบกวน (เปิด/ปิด Relay หรือมอเตอร์ใกล้สายเซนเซอร์ / ปล่อยขาลอย) สังเกตค่า Noise และส่วนเบี่ยงเบนมาตรฐาน (SD) บน Serial Plotter ของ ESP32-C6 จากนั้นแก้ปัญหาทีละชั้น (Flyback Diode + Bypass Cap + RC Filter + Median/EMA) เปรียบเทียบกราฟก่อน–หลัง

---

Teaching methods

บรรยาย ถามตอบ ปฏิบัติการทดลอง วิเคราะห์ข้อมูล

---

Instruction mode

On-campus (240 mins)

---

CLOs

CLO-2

CLO-3

---

Instructors

KOSON TRACHU

---

Remarks

บรรยาย 120 นาที ปฏิบัติ 120 นาที

[Session 13](https://syllabus.kmitl.ac.th/course-syllabus/03376130#unit13)

Topics

**การตรวจวิเคราะห์และแก้ปัญหาอย่างเป็นระบบ**

- บรรยาย
    - ขั้นตอนการไล่หาจุดเสียแบบเป็นชั้น (Layered Fault-Finding): Physical/Sensor → Power & Wiring → Signal Conditioning (3.3V/5V) → A/D–D/A → Firmware/Protocol
    - เทคนิคการใช้ ดิจิทัลมัลติมิเตอร์ (Continuity, Voltage Rail Check, Open/Short Check) ร่วมกับ Serial Diagnostic บน ESP32-C6 เพื่อแยกแยะจุดเสียระหว่างฮาร์ดแวร์กับซอฟต์แวร์
- ปฏิบัติการทดลอง 11
    - (สอบปฏิบัติการ Troubleshooting): แก้โจทย์จำลองปัญหาหน้างาน (Fault Injection) ทั้งฝั่งเซนเซอร์ขาเข้าและทรานสดิวเซอร์ขาออก โดยใช้ DMM และเครื่องมือซอฟต์แวร์ตรวจวิเคราะห์และซ่อมแซมให้ระบบกลับมาทำงานตามสเปก

---

Teaching methods

บรรยาย ปฏิบัติการทดลอง สอบปฏิบัติแก้ปัญหา

---

Instruction mode

On-campus (240 mins)

---

CLOs

CLO-2

CLO-3

---

Instructors

KOSON TRACHU

---

Remarks

บรรยาย/สรุปแนวทาง 60 นาที สอบปฏิบัติ Troubleshooting 180 นาที

[Session 14](https://syllabus.kmitl.ac.th/course-syllabus/03376130#unit14)

Topics

**การออกแบบสถาปัตยกรรมโครงงานบูรณาการ (Project System Design)**

- บรรยาย / ให้คำปรึกษาทบทวนโครงสร้างระบบครบวงรอบ
    - Input Sensors (ตั้งแต่ 2 โดเมนพลังงานขึ้นไป) → Signal Conditioning & ESP32-C6 SuperMini → Output Transducer / การแสดงผล (สามารถต่อยอดสื่อสารไร้สาย Wi-Fi/BLE เพื่อเชื่อมสู่รายวิชา IoT ได้)
    - ตรวจแบบผังวงจร (Schematic), การจัดการแหล่งจ่ายไฟ 3.3V/5V และกำหนดเกณฑ์ความแม่นยำเป้าหมายของโครงงาน
- ปฏิบัติการทดลอง
    - ประกอบและทดสอบแยกทีละโมดูล (Unit Testing) 
    - ฝั่งเซนเซอร์และฝั่งขับโหลด พร้อมตรวจสอบแรงดัน/กระแสด้วยดิจิทัลมัลติมิเตอร์

---

Teaching methods

การเรียนรู้โดยใช้โครงงานเป็นฐาน (Project-Based Learning) ให้คำปรึกษาเป็นรายกลุ่ม

---

Instruction mode

On-campus (240 mins)

---

CLOs

CLO-3

CLO-4

---

Instructors

KOSON TRACHU

---

Remarks

ให้คำปรึกษา 60 นาที ปฏิบัติการโครงงาน 180 นาที

[Session 15](https://syllabus.kmitl.ac.th/course-syllabus/03376130#unit15)

Topics

การบูรณาการระบบโครงงาน การสอบเทียบ และการจัดการสัญญาณรบกวน

- บรรยาย
    - ให้คำปรึกษาตรวจความก้าวหน้าการรวมระบบ (Hardware + Firmware Integration)
    - ให้คำปรึกษาการแก้ปัญหาหน้างานจริง: แรงดันไฟตกเมื่อขับโหลด, EMI จากมอเตอร์/รีเลย์กวนขา ADC และอาการค่าเซนเซอร์แกว่ง
- ปฏิบัติการทดลอง
    - รวมวงจรและเฟิร์มแวร์ทั้งหมดเข้าด้วยกัน ดำเนินการสอบเทียบ (Calibration) และติดตั้งวงจร/อัลกอริทึมกรองสัญญาณ พร้อมเก็บหลักฐานกราฟเปรียบเทียบก่อน–หลัง

---

Teaching methods

การเรียนรู้โดยใช้โครงงานเป็นฐาน (Project-Based Learning) ให้คำปรึกษาเป็นรายกลุ่ม

---

Instruction mode

On-campus (240 mins)

---

CLOs

CLO-3

CLO-4

---

Instructors

KOSON TRACHU

---

Remarks

ให้คำปรึกษาและตรวจรายงาน 120 นาที ปฏิบัติการทดสอบ 120 นาที

[Session 16](https://syllabus.kmitl.ac.th/course-syllabus/03376130#unit16)

Topics

**การนำเสนอโครงงานและประเมินผลปลายภาค (Project Demonstration & Final Evaluation)**

- กิจกรรมประเมินผลสอบข้อเขียนปลายภาค
    - ประเมินความเข้าใจกลไกเชิงกายภาพ การเลือกใช้เซนเซอร์ การคำนวณ A/D–D/A การสอบเทียบ และการวิเคราะห์ปัญหาสัญญาณรบกวน
    - นำเสนอและสาธิตการทำงานจริงของโครงงาน พร้อมแสดงหลักฐานกราฟข้อมูลการสอบเทียบ/การกรองสัญญาณ และตอบคำถามเชิงเทคนิค
    - ส่งมอบรายงานโครงงาน ซอร์สโค้ด
- ส่งคืนอุปกรณ์ยืม (บอร์ด ESP32-C6 SuperMini และดิจิทัลมัลติมิเตอร์)

---

Teaching methods

นำเสนอผลงาน สาธิตการทำงานจริง สอบปลายภาค

---

Instruction mode

On-campus (240 mins)

---

CLOs

CLO-1

CLO-2

CLO-3

CLO-4

---

Instructors

KOSON TRACHU

---

Remarks

สอบข้อเขียน 120 นาที สาธิตและนำเสนอโครงงาน 120 นาที

---

###### Assessment Plan

| Assessment Activity                                                            | Weeks       | CLOs                                         | Percent (%) |
| ------------------------------------------------------------------------------ | ----------- | -------------------------------------------- | ----------- |
| การมีส่วนร่วมในชั้นเรียน & แบบทดสอบย่อย (Concept Check-in)                     | 1–15        | CLO-1                                        | 10 %        |
| ปฏิบัติการทดลองและบันทึกข้อมูลการวัดรายสัปดาห์ (Lab & Data Log)                | 1–7, 9–12   | CLO-1<br><br>CLO-2<br><br>CLO-3              | 30 %        |
| สอบปฏิบัติการตรวจวิเคราะห์และแก้ปัญหา (Troubleshooting Lab Exam)               | 13          | CLO-2<br><br>CLO-3                           | 15 %        |
| สอบข้อเขียนกลางภาคและปลายภาค (Midterm & Final Exam)                            | 8, 16       | CLO-1<br><br>CLO-3                           | 20 %        |
| โครงงานบูรณาการรายวิชา (Final Project: Proposal, Prototype, Validation & Demo) | 8, 14–16    | CLO-1<br><br>CLO-2<br><br>CLO-3<br><br>CLO-4 | 25 %        |

---

###### Course Policies

Class policy

- ผู้เรียนต้องเข้าเรียนภาคบรรยายและปฏิบัติการทดลองไม่น้อยกว่าร้อยละ 80 ของเวลาเรียนทั้งหมดจึงจะมีสิทธิ์สอบปลายภาค
- งานปฏิบัติการทดลองในแต่ละสัปดาห์ควรทำให้เสร็จและบันทึกผลการวัดภายในคาบเรียน หากไม่สามารถเข้าเรียนได้ให้แจ้งผู้สอนล่วงหน้า
- ผู้เรียนต้องดูแลรักษาอุปกรณ์ที่ยืมใช้งาน (**ดิจิทัลมัลติมิเตอร์** และ **บอร์ด ESP32-C6 SuperMini**) ด้วยความระมัดระวัง ปฏิบัติตามข้อควรระวังเรื่องแรงดัน 3.3V และส่งคืนครบถ้วนในสัปดาห์ที่ 16

---

Grading policy

คะแนนในรายวิชาทั้งหมดคิดเป็น 100 คะแนน ประกอบด้วย

1. การมีส่วนร่วมในชั้นเรียนและแบบทดสอบย่อย (Concept Check-in) คิดเป็น 10 คะแนน
2. ปฏิบัติการทดลองและบันทึกข้อมูลการวัดรายสัปดาห์ (10 ปฏิบัติการ) คิดเป็น 30 คะแนน
3. สอบปฏิบัติการตรวจวิเคราะห์และแก้ปัญหา (สัปดาห์ที่ 13) คิดเป็น 15 คะแนน
4. สอบข้อเขียนกลางภาค (10 คะแนน) และสอบปลายภาค (10 คะแนน) คิดเป็น 20 คะแนน
5. โครงงานบูรณาการรายวิชา (ข้อเสนอ 5% + ต้นแบบและผลสอบเทียบ 15% + รายงานและการสาธิต 5%) คิดเป็น 25 คะแนน

การกำหนดช่วงคะแนนสำหรับการตัดเกรด (อิงเกณฑ์)

- ช่วงคะแนน 80–100 ได้ผลการเรียน A
- ช่วงคะแนน 75–79 ได้ผลการเรียน B+
- ช่วงคะแนน 70–74 ได้ผลการเรียน B
- ช่วงคะแนน 65–69 ได้ผลการเรียน C+
- ช่วงคะแนน 60–64 ได้ผลการเรียน C
- ช่วงคะแนน 55–59 ได้ผลการเรียน D+
- ช่วงคะแนน 50–54 ได้ผลการเรียน D
- ช่วงคะแนน 0–49 ได้ผลการเรียน F
