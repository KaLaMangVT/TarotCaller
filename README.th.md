<p align="center"><img src="docs/images/logo.png" width="120" alt="โลโก้ TarotCaller"></p>

<h1 align="center">TarotCaller</h1>

<p align="center">ไพ่ทาโรต์สำหรับไลฟ์สตรีม — ลงไพ่พร้อมอนิเมชัน พลิก ขยาย สับสำรับจำลอง อ่านความหมายไพ่ และนำผู้ชมจากแชทขึ้นโต๊ะ แสดงผลใน OBS</p>

<p align="center"><a href="README.md">English</a> · <a href="docs/guide.th.md">คู่มือการใช้งาน</a> · <a href="https://github.com/KaLaMangVT/TarotCaller/issues">แจ้งปัญหา</a></p>

![การดูไพ่ 5 ใบบนไลฟ์](docs/images/01-reading.webp)

## ดาวน์โหลด

| | |
|---|---|
| **Microsoft Store** | [apps.microsoft.com/detail/9P9K4DPS6GVX](https://apps.microsoft.com/detail/9P9K4DPS6GVX) — ติดตั้งและอัปเดตอัตโนมัติ |
| **รุ่นทดลอง (Portable)** | `TarotCaller.exe` ในหน้า [Releases](https://github.com/KaLaMangVT/TarotCaller/releases) — ไม่ต้องติดตั้ง ข้อมูลทั้งหมดอยู่ในโฟลเดอร์ของโปรแกรม สำหรับลองใช้และส่งความเห็น |

ใช้กับ Windows 10 หรือ 11 แบบ 64 บิต

## ทำอะไรได้บ้าง

- **แคตตาล็อกไพ่ 78 ใบ** (มีไพ่ Rider–Waite ในตัว) ค้นหาได้ คลิกเพื่อลงไพ่ หรือลากไปวางบนโต๊ะเอง
- **อนิเมชันลงไพ่**: นุ่มนวล ตื่นเต้น ดุดัน แฟนตาซี สุ่ม หรือ *ตามดวงไพ่* — ไพ่ดีลงพร้อมแสงทอง ไพ่ร้ายมาพร้อมลางร้าย
- **รูปแบบการวางไพ่**: 1, 3, 5 ใบ, กากบาท, เกือกม้า, เซลติกครอส หรือจัดตำแหน่งเองทุกจุด
- **หน้าต่างโต๊ะไพ่**: ลาก พลิก หมุน ขยาย และทิ้งไพ่ลงถังขยะ
- **หน้าต่างแสดงผล** สำหรับ OBS — พื้นโปร่งใส หรือใช้เป็น Browser Source
- **สำรับจำลอง**: สับไพ่ 78 ใบจริง แล้วจั่วจากบนสุด หรือกางพัดที่มีเลขกำกับให้ผู้ชมบอก "ขอใบที่ 23"
- **ความหมายไพ่** (ไทยและอังกฤษ ทั้งตั้งตรงและกลับหัว) เห็นแค่คุณคนเดียว และเขียนความหมายในแบบของคุณเองได้
- **ผู้ชมจากแชทไลฟ์** YouTube, Twitch, Kick, TikTok หรือ Social Stream Ninja: วางรูปและชื่อผู้ชมไว้ข้างไพ่ของเขา
- ธีมไพ่ ฟอนต์ พื้นหลัง เอฟเฟกต์ และเสียงในแบบของคุณ ควบคุมจากมือถือในเครือข่ายเดียวกันได้
- ภาษาไทยและอังกฤษ

| | |
|---|---|
| ![Controller](docs/images/02-controller.webp) | ![ความหมายไพ่](docs/images/03-meaning.webp) |
| ![พัดไพ่ของสำรับจำลอง](docs/images/04-virtual-deck.webp) | ![หน้าต่างผู้ชม](docs/images/05-viewers.webp) |

## เริ่มใช้งาน

1. เปิด TarotCaller จะเจอหน้าต่าง **Launcher**
2. เปิด **Controller**, **Table** และ **Display**
3. ใน OBS เพิ่ม **Window Capture** ของ "TarotCaller Display" หรือ **Browser Source** ที่ `http://127.0.0.1:8790/display.html`
4. คลิกไพ่ใน Controller ไพ่จะลงบนโต๊ะและขึ้นใน OBS
5. ในหน้าต่าง Table ดับเบิลคลิกเพื่อพลิกไพ่ และคลิกขวาเพื่อขยาย

รายละเอียดทั้งหมดอยู่ใน [คู่มือการใช้งาน](docs/guide.th.md)

## แจ้งปัญหาและเสนอความเห็น

เจอบัคหรือมีไอเดีย [เปิด issue](https://github.com/KaLaMangVT/TarotCaller/issues/new/choose) แล้วเลือกแบบฟอร์ม ช่วยบอกข้อมูลเหล่านี้ด้วย

- เวอร์ชันของ TarotCaller (มุมขวาล่างของ Controller) และเป็นเวอร์ชัน Store หรือ Portable
- ทำอะไร คาดว่าจะเกิดอะไร และเกิดอะไรขึ้นจริง
- ภาพหน้าจอหรือวิดีโอสั้นๆ ถ้ามี

เขียนเป็นภาษาไทยได้เลย

## ความเป็นส่วนตัว

TarotCaller ไม่มีบัญชีผู้ใช้ ไม่มีโฆษณา ไม่ติดตามผู้ใช้ ข้อมูลทั้งหมดอยู่ในเครื่องของคุณ ดู [PRIVACY.md](PRIVACY.md)

## สัญญาอนุญาต

TarotCaller เป็นซอฟต์แวร์เชิงพาณิชย์ — ดู [LICENSE](LICENSE) ที่เก็บนี้มีไว้สำหรับคู่มือและรับแจ้งปัญหา ไม่ได้เปิดเผยซอร์สโค้ด

ภาพไพ่ Rider–Waite ในตัว (วาดโดย Pamela Colman Smith, ปี 1909) เป็นสาธารณสมบัติ

© 2026 KaLaMangVT · [YouTube](https://www.youtube.com/@KaLaMangVT) · [สนับสนุนผู้สร้าง](https://sociabuzz.com/kalamangvt/donate)
