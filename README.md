# RAN Game EP9

เอกสารและจุดเริ่มต้นสำหรับจัดการโปรเจกต์เกม RAN EP9

> **สถานะ:** ยังไม่ได้ไฟล์ `.exe` — ดาวน์โหลดพาร์ตของ `RAN-GS_EP9.rar` จาก Drive มาประกอบและตรวจ archive ผ่านแล้ว ภายในพบ solution สำหรับ Visual Studio 2008 และโปรเจกต์เซิร์ฟเวอร์ แต่ workspace นี้เป็น Linux และไม่มี MSVC/MFC จึงยัง build ไฟล์ Windows `.exe` ไม่ได้ ไฟล์ต้นฉบับไม่ได้ถูก commit ลง GitHub

## ไฟล์ต้นฉบับ

ไฟล์แพ็กเกจทั้งสามอยู่ใน [โฟลเดอร์ Google Drive ของ RAN EP9](https://drive.google.com/drive/folders/1sUjgSWCrs5QSwEdaqR2F8L2S3Xs61igs) รายการและขนาดที่ Drive แสดง:

| ไฟล์ | ขนาดโดยประมาณ | ลิงก์ |
|---|---:|---|
| `RAN-GS_EP9.rar` | 194.9 MB | [เปิดใน Google Drive](https://drive.google.com/file/d/1KbzeG6uhe6omPzN1KBZmNczlpRpGWbeY/view) |
| `RanThirdParty.rar` | 1.37 GB | [เปิดใน Google Drive](https://drive.google.com/file/d/1uRtX-IwcutEfLONs2AhS92Zx1M_TFT-F/view) |
| `Client EP9.rar` | 1.81 GB | [เปิดใน Google Drive](https://drive.google.com/file/d/1exj-Gb_Nyzhb6RQUTCa2A1YI425TgMys/view) |

ผู้ใช้ต้องมีสิทธิ์เข้าถึงไฟล์ใน Drive ก่อนจึงจะดาวน์โหลดได้ รายละเอียดเพิ่มเติมและข้อจำกัดอยู่ใน [`SOURCE_ASSETS.md`](SOURCE_ASSETS.md)

## ผลตรวจสอบการ build

- Archive แตกได้และผ่านการทดสอบ CRC; พบ solution `Source/Smtm_2008.sln` ซึ่งระบุ Visual Studio 2008
- โปรเจกต์เซิร์ฟเวอร์เป็น Windows Win32/MFC เช่น `AgentServer_2008.vcproj` และกำหนด output เป็น `_bin/AgentServer.exe`
- เครื่องมือใน workspace มี GCC/G++ สำหรับ Linux แต่ไม่มี Visual Studio/MSBuild, MFC หรือ MinGW จึงยังสร้าง Windows `.exe` จากโปรเจกต์นี้ไม่ได้
- เก็บ archive และไฟล์ที่แตกไว้นอก Git เพื่อไม่เผยแพร่ซอร์ส/ไบนารีจำนวนมากโดยไม่ได้ตรวจสิทธิ์และความเหมาะสมก่อน

เมื่อต้องการ build ต่อ ให้ใช้เครื่อง Windows ที่ติดตั้ง toolchain ที่โปรเจกต์ต้องการ (Visual Studio 2008 และ dependencies ที่ตรงรุ่น) แล้วเริ่มจาก solution/โปรเจกต์เซิร์ฟเวอร์ที่ต้องการ
