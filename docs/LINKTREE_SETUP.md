# ย้ายไป Linktree — ค่าที่ใช้ตั้งค่า และวิธีกลับไปใช้เว็บเดิม

## 0. Backup เว็บเดิม (ทำแล้ว ห้ามลบ)

- เว็บเดิมยัง **ออนไลน์อยู่**: https://b1zyyy.github.io/rapid-layers-links/ (ไม่ได้ปิดอะไรทั้งสิ้น)
- โค้ดเวอร์ชันนี้ถูกล็อกไว้ที่ tag `v1-github-pages` และ branch `backup/github-pages-site` บน GitHub
- **กลับไปใช้เว็บเดิมทันที:** เปลี่ยนลิงก์ใน Bio (IG/FB/TikTok/LINE) กลับเป็น URL ด้านบน เสร็จ ไม่ต้อง deploy ใหม่
- ถ้าวันหลัง main ถูกแก้จนเว็บเปลี่ยน: `git checkout v1-github-pages` แล้ว push ไปที่ main (หรือ revert) เว็บจะกลับมาเหมือนเดิม

## 1. Profile

| ช่อง | ค่า |
|---|---|
| Username (URL) | `rapidlayers` (ถ้าถูกใช้แล้ว: `rapid.layers` หรือ `rapidlayers.th`) |
| Profile title | Rapid Layers |
| Bio | รับปริ้น 3D · ส่งไฟล์ประเมินราคา · กรุงเทพฯ |
| Profile image | `brand/rapid-layers-logo-original.jpg` (1600×1600) |

## 2. Links (ลำดับเดียวกับเว็บเดิม)

| # | Title | URL | หมายเหตุ |
|---|---|---|---|
| 1 | เว็บไซต์ Rapid Layers — ส่งไฟล์ประมาณราคา | `https://rapid-layers.com/` | ลิงก์หน้าแรก (Linktree ต่อ UTM ให้อัตโนมัติตอนคลิก) |
| 2 | LINE Official — ออกแบบ / แจ้งปัญหา | `https://lin.ee/PcYmKD6` | ตั้งเป็น **Featured / Highlight** เพราะเป็นช่องทางหลัก |
| 3 | Facebook — เพจร้าน | `https://www.facebook.com/profile.php?id=61589890161692` | |

Social icons (แถบไอคอนเล็ก): LINE, Facebook, Website

## 3. Appearance (ให้ใกล้เว็บเดิมที่สุด)

| ส่วน | ค่า |
|---|---|
| Background | Solid `#FFFBEB` (ครีมเหลือง) |
| Button style | Hard shadow / Fill, มุมโค้ง (rounded) |
| Button color | `#FFFFFF` |
| Button font color | `#0F1B3D` |
| Shadow / outline | `#0F1B3D` (เลียนแบบ "ชั้น" ใต้การ์ด) |
| Font | Inter (ถ้ามี) |
| Text color (ชื่อ/bio) | `#0F1B3D` |
| Accent (ถ้ามีให้เลือก) | `#F97316` |
| Hide Linktree logo | ได้เฉพาะแผนเสียเงิน |

## 4. Analytics — ตั้งให้ได้ข้อมูลมากที่สุด

| ฟีเจอร์ | แผนที่ต้องใช้* | ใช้ทำอะไร |
|---|---|---|
| Views / clicks / CTR รายลิงก์ | Free | ดูว่าลูกค้าเลือก LINE หรือเว็บมากกว่า |
| ช่วงเวลา, ประเทศ/เมือง, อุปกรณ์, แหล่งที่มา (referrer) | Starter/Pro | รู้ว่าลูกค้ามาจาก IG/FB/TikTok ไหน และเวลาไหนคนเข้าเยอะ |
| UTM อัตโนมัติ | Pro | ไม่ต้องใส่ UTM เอง |
| Google Analytics 4 integration | Pro | รวมข้อมูล Linktree กับเว็บร้าน |
| Meta Pixel / Conversions | Pro | ใช้ยิงโฆษณา Facebook/IG retarget คนที่เข้า Linktree |
| Email/SMS sign-up | Free/Starter | เก็บรายชื่อลูกค้าไว้ส่งโปรโมชัน |

\* ตรวจที่หน้า Pricing ของ Linktree ก่อนตัดสินใจ แผนและราคาเปลี่ยนบ่อย

ค่าที่ต้องขอจากร้าน (ถ้าจะเปิด): GA4 Measurement ID (`G-XXXXXXX`), Meta Pixel ID

## 5. สถานะ (24 พ.ย. 2026) — Claude ตั้งค่าให้แล้วผ่าน Chrome

- ✅ เพิ่ม 3 ลิงก์ (เว็บไซต์ + UTM, LINE, Facebook) เรียงตามเว็บเดิม
- ✅ Header: ชื่อ Rapid Layers, bio, โลโก้
- ✅ Design: พื้น `#FFFBEB`, ปุ่มขาว Hard shadow สี `#0F1B3D`, ตัวอักษร `#0F1B3D`
- ✅ Settings › Analytics: เปิด UTM อัตโนมัติ (medium=social, source=linktree)
- ✅ Settings › Discoverability: "About this account" (ไทย + อังกฤษ)
- ✅ Username เปลี่ยนเป็น `rapidlayers` และ Publish แล้ว: **https://linktr.ee/rapidlayers**
- ✅ ยกเลิก Pro trial แล้ว (ไม่ถูกตัดเงิน) — Pro ใช้ได้ถึง 1 ธ.ค. 2026 จากนั้นเป็น Free อัตโนมัติ ค่าที่ตั้งไว้ทั้งหมดเป็นฟีเจอร์ของ Free จึงยังอยู่ครบ
