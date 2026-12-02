# Third-party notice

**unclear** เป็น fork ของ [blur](https://github.com/f0e/blur) โดย f0e —
โปรแกรมใส่ motion blur ให้วิดีโอผ่าน frame blending และ frame interpolation

- โค้ดต้นฉบับทั้งหมดจาก blur © f0e, licensed ภายใต้ **GNU GPL-3.0**
  (ดูไฟล์ `LICENSE`)
- fork นี้ (unclear) แก้ไขเฉพาะ branding: ชื่อ executable (`unclear-gui`,
  `unclear-cli`), window title, icon, installer — algorithm ทั้งหมดคงตาม
  upstream; แก้ไขโดย masuzu2, 2026
- ตัว installer ดาวน์โหลด runtime dependencies ตอนติดตั้ง/แพ็กเกจตามแบบ
  upstream โดยแต่ละตัวมี license และข้อกำหนดของผู้พัฒนาตนเอง ได้แก่
  VapourSynth, FFmpeg, SVPflow (closed-source freeware ของ SVP — ไม่ถูก
  redistribute ใน repo), RIFE-ncnn-Vulkan models และ plugins อื่นๆ
  (BestSource, MVTools, Akarin, Adjust)
- ผลงานแก้ไข (branding) ใน fork นี้เผยแพร่ภายใต้ GPL-3.0 เช่นกัน
  upstream original: https://github.com/f0e/blur
- หมายเหตุ: update-check ภายในแอปคงโค้ด upstream ไว้ (แก้เฉพาะ branding ตาม
  ขอบเขตที่ตั้งไว้) จึงยังชี้ไปที่ release ของ blur ต้นฉบับ — ผู้ใช้ unclear
  ไม่ควรใช้ปุ่ม update ในแอป
