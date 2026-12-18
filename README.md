# CS34204 — Workshop บทที่ 4

Student Score Processing | W01–W16 | 120 นาที

## ผู้ส่งงาน
- ชื่อ-นามสกุล: สุรพัศ โพธิ์ศรีขาม
- รหัสนักศึกษา: 65040249140
- สภาพแวดล้อม: Windows 11, VS Code, .NET SDK 8.0.428

## ภาพหน้าจอการฝึกปฏิบัติ

| ขั้น | เนื้อหา | ภาพหน้าจอ |
|---|---|---|
| W01 | เปิด Starter และตรวจ `dotnet --version` | ![W01](screenshots/W01.png) |
| W02 | รัน Starter / แก้ข้อความ | ![W02](screenshots/W02.png) |
| W03 | Array และ for | ![W03](screenshots/W03.png) |
| W04 | แก้ไขและ foreach | ![W04](screenshots/W04.png) |
| W05 | Sum / Average | ![W05](screenshots/W05.png) |
| W06 | Max / Min | ![W06](screenshots/W06.png) |
| W07 | Linear Search / Clone / Sort | ![W07](screenshots/W07.png) |
| W08 | Two-dimensional Array | ![W08](screenshots/W08.png) |
| W09 | Jagged Array | ![W09](screenshots/W09.png) |
| W10 | Add / AddRange / Insert | ![W10](screenshots/W10.png) |
| W11 | Remove / Search / Sort | ![W11](screenshots/W11.png) |
| W12 | Array / List conversion | ![W12](screenshots/W12.png) |
| W13 | String normalization | ![W13](screenshots/W13.png) |
| W14 | Split / TryParse / Join | ![W14](screenshots/W14.png) |
| W15 | Completed (กรอก `75,82,abc,90,79`) | ![W15](screenshots/W15.png) |
| W16 | Case 01 `75,82,68,90,79` | ![W16 Case 01](screenshots/W16_case01.png) |
| W16 | Case 02 `80,90,abc,70` | ![W16 Case 02](screenshots/W16_case02.png) |
| W16 | Case 03 `100,105,-5,50` | ![W16 Case 03](screenshots/W16_case03.png) |
| W16 | Case 04 `0,100` | ![W16 Case 04](screenshots/W16_case04.png) |
| W16 | Case 05 `abc,xyz` | ![W16 Case 05](screenshots/W16_case05.png) |

## คำถามทบทวน (W16)
1. **เหตุใดจึงเลือก List สำหรับข้อมูลจำนวนไม่แน่นอน?**
   เพราะไม่รู้ล่วงหน้าว่าผู้ใช้จะกรอกคะแนนกี่ค่า และบางค่าอาจไม่ถูกต้อง จึงไม่รู้ว่าจะได้คะแนนที่ใช้ได้กี่ตัว `List<int>` ขยายขนาดเองทุกครั้งที่เรียก `Add()` ส่วน Array ต้องกำหนดขนาดตายตัวตั้งแต่ตอนสร้าง
2. **เหตุใดต้องแปลงข้อมูลหลัง Split()?**
   เพราะ `Split(',')` คืนค่าเป็น `string[]` ซึ่งยังเป็นข้อความ นำไปหาผลรวมหรือค่าเฉลี่ยไม่ได้ จึงต้อง `Trim()` แล้วแปลงเป็น `int` ด้วย `int.TryParse()` วิธีนี้ยังช่วยคัดข้อมูลที่ไม่ใช่ตัวเลข เช่น `abc` ออกได้โดยโปรแกรมไม่ error (ต่างจาก `int.Parse()` ที่จะเกิด FormatException) และตรวจช่วง 0–100 ต่อได้
3. **เหตุใดต้องตรวจ Count ก่อนอ่านสมาชิกตัวแรก?**
   เพราะถ้าข้อมูลไม่ถูกต้องทั้งหมด เช่น `abc,xyz` List จะว่าง (Count = 0) การอ่าน `scores[0]` เพื่อตั้งค่าเริ่มต้นของ Max/Min จะเกิด ArgumentOutOfRangeException และการหาค่าเฉลี่ยจะเป็นการหารด้วยศูนย์ จึงต้องตรวจ `scores.Count == 0` ก่อน แล้วแสดง `No valid scores.` และจบโปรแกรม
4. **การใช้ ToArray() ก่อนเรียงข้อมูลมีประโยชน์อย่างไร?**
   `ToArray()` สร้างสำเนาใหม่ในรูป Array แล้ว `Array.Sort()` จะเรียงเฉพาะสำเนานั้น List `scores` เดิมจึงยังเรียงตามลำดับที่ผู้ใช้กรอก ทำให้แสดงได้ทั้งบรรทัด Original (ลำดับเดิม) และ Sorted (เรียงแล้ว) ถ้าเรียง List โดยตรง ลำดับเดิมจะหายไป

---

# คู่มือโปรเจกต์ (จากผู้สอน)

## เตรียมเครื่อง
ติดตั้ง VS Code และ .NET SDK ที่รองรับ net8.0 (แนะนำ SDK 8.0) ตรวจด้วย `dotnet --list-sdks` และ `dotnet --version` ก่อนเริ่มกิจกรรม หากใช้ SDK รุ่นอื่นให้ตรวจว่ารองรับ target framework และมี targeting pack ที่จำเป็น

## เริ่มปฏิบัติ
1. แตก ZIP ก่อนเปิดโฟลเดอร์ใน VS Code
2. เปิด `01_Starter` ด้วย File > Open Folder
3. เปิด Terminal แล้วใช้ `dotnet run`
4. ทำกิจกรรมตาม W01–W16 โดยแต่ละ W02–W15 เป็นตัวอย่างอิสระ ให้แทนที่ Program.cs ทั้งไฟล์ด้วยโค้ดของขั้นตอนนั้นเมื่อเริ่มขั้นใหม่ ไม่วาง Main หลายชุดต่อท้ายกัน
5. หากตามไม่ทัน ให้เปิดโฟลเดอร์ `02_StageCode/Wxx` โดยตรง แล้วรัน `dotnet run` และอ่าน ExpectedOutput.txt
6. W15 เปิด `03_Completed` หรือ `02_StageCode/W15` แล้วกรอกคะแนนตามโจทย์ W16

## หมายเหตุ
- W01 เป็นการเตรียมเครื่องและเปิด Starter; W16 ใช้ Completed และกรณีทดสอบ จึงไม่มีโปรเจกต์ซ้ำสำหรับสองขั้นนี้
- W02 แสดงสถานะหลังแก้ข้อความแล้ว ส่วน Starter แสดงข้อความก่อนแก้
- โค้ดทั้งหมดใช้ Traditional Main ไม่ใช้ top-level statements, var หรือ LINQ
- ผลทศนิยมใน ExpectedOutput ใช้จุดตามตัวอย่างในร่าง; Culture ของเครื่องอาจแสดงผลต่างกัน
- ไฟล์ ExpectedOutput และ TestCases เป็นผลที่คาดหวัง ไม่ใช่ผลรันจริง
- การทดสอบอัตโนมัติบนเครื่องผู้สอน (ต้องมี Python 3 และ .NET SDK): `python 04_TestCases/verify.py` จากโฟลเดอร์หลัก โปรแกรมจะ build/run แต่ละโปรเจกต์และเขียน runtime_report.json
- ยังไม่ได้คอมไพล์ในสภาพแวดล้อมจัดทำไฟล์ เนื่องจากไม่มี .NET SDK

## แผนกิจกรรม
| ขั้น | เนื้อหา | นาที |
|---|---|---:|
| W01 | เปิด Starter | 5 |
| W02 | รัน Starter | 5 |
| W03 | Array และ for | 8 |
| W04 | แก้ไขและ foreach | 7 |
| W05 | Sum / Average | 10 |
| W06 | Max / Min | 10 |
| W07 | Linear Search / Clone / Sort | 8 |
| W08 | Two-dimensional Array | 10 |
| W09 | Jagged Array | 10 |
| W10 | Add / AddRange / Insert | 7 |
| W11 | Remove / Search / Sort | 8 |
| W12 | Array / List conversion | 6 |
| W13 | String normalization | 8 |
| W14 | Split / TryParse / Join | 8 |
| W15 | Completed | 5 |
| W16 | Test cases | 5 |
| รวม | | 120 |
