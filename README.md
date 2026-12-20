# RAN Game EP9

เอกสารและจุดเริ่มต้นสำหรับจัดการโปรเจกต์เกม RAN EP9

> **สถานะ:** ยังไม่มีไฟล์ `.exe` ที่ build สำเร็จ — archive `RAN-GS_EP9.rar` ถูกตรวจสอบแล้วและแบ่งเป็นพาร์ตไว้ใน `github-source/` เพื่อให้ GitHub Actions ดึงไปทดลอง build บน Windows ได้ โค้ดต้นฉบับจึงอยู่ใน branch นี้แบบสาธารณะตามที่อนุญาต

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
- เครื่องมือใน workspace เป็น Linux จึงไม่ได้สร้าง Windows `.exe` โดยตรง
- Workflow [`.github/workflows/build-ran-gs.yml`](.github/workflows/build-ran-gs.yml) ใช้ Windows runner, ประกอบ archive, ทดลองแปลงโปรเจกต์ Visual C++ รุ่นเก่าและ build เป้าหมาย `AgentServer` แบบ Release Win32
- ดูผลและดาวน์โหลดไฟล์ (ถ้าสร้างสำเร็จ) จากแท็บ **Actions** ของ branch นี้ ไฟล์ output คาดว่าจะเป็น `_bin/AgentServer.exe`
