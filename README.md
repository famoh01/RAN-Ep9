# RAN Game EP9

เอกสารและจุดเริ่มต้นสำหรับจัดการโปรเจกต์เกม RAN EP9

> **สถานะ:** ยังไม่ได้คอมไพล์เกม — ตอนนี้ใน workspace มีเพียง repository เปล่า ไม่มีซอร์สโค้ดหรือเครื่องมือ build ให้ตรวจสอบ ไฟล์ต้นฉบับอยู่ใน Google Drive และมีขนาดใหญ่เกินข้อจำกัดการดาวน์โหลด/อัปโหลดของสภาพแวดล้อมนี้ จึงไม่ได้อัปโหลดไฟล์ RAR หรือไบนารีลง GitHub

## ไฟล์ต้นฉบับ

ไฟล์แพ็กเกจทั้งสามอยู่ใน [โฟลเดอร์ Google Drive ของ RAN EP9](https://drive.google.com/drive/folders/1sUjgSWCrs5QSwEdaqR2F8L2S3Xs61igs) รายการและขนาดที่ Drive แสดง:

| ไฟล์ | ขนาดโดยประมาณ | ลิงก์ |
|---|---:|---|
| `RAN-GS_EP9.rar` | 194.9 MB | [เปิดใน Google Drive](https://drive.google.com/file/d/1KbzeG6uhe6omPzN1KBZmNczlpRpGWbeY/view) |
| `RanThirdParty.rar` | 1.37 GB | [เปิดใน Google Drive](https://drive.google.com/file/d/1uRtX-IwcutEfLONs2AhS92Zx1M_TFT-F/view) |
| `Client EP9.rar` | 1.81 GB | [เปิดใน Google Drive](https://drive.google.com/file/d/1exj-Gb_Nyzhb6RQUTCa2A1YI425TgMys/view) |

ผู้ใช้ต้องมีสิทธิ์เข้าถึงไฟล์ใน Drive ก่อนจึงจะดาวน์โหลดได้ รายละเอียดเพิ่มเติมและข้อจำกัดอยู่ใน [`SOURCE_ASSETS.md`](SOURCE_ASSETS.md)

## วิธีเริ่มต้น

1. ดาวน์โหลดไฟล์จาก Drive ลงเครื่องที่มีพื้นที่ว่างอย่างน้อยหลาย GB และแตกไฟล์ด้วย WinRAR หรือ 7-Zip
2. ตรวจดูไฟล์ README/คู่มือและไฟล์ solution หรือโปรเจกต์ที่มากับซอร์ส ก่อนเลือก build configuration และ dependency ให้ตรงกับชุดต้นฉบับ
3. อย่า commit ไฟล์ archive, dependency, executable หรือ build output ขนาดใหญ่ลง Git โดยตรง — GitHub จำกัดไฟล์ปกติไว้ที่ 100 MB ต่อไฟล์
4. เมื่อยืนยันซอร์สและเงื่อนไขการเผยแพร่แล้ว ให้นำเฉพาะซอร์สและเอกสารที่เผยแพร่ได้เข้ามาใน repository นี้ แล้วเพิ่มขั้นตอน build ที่ทดสอบจริง

ยังไม่ระบุคำสั่งคอมไพล์หรือสภาพแวดล้อม build ในเอกสารนี้ เพราะยังไม่สามารถตรวจสอบเนื้อหาภายในแพ็กเกจต้นฉบับได้
