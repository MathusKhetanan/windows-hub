# ศูนย์รวมคำสั่ง Windows

เปิดเว็บ: https://mathuskhetanan.github.io/windows-hub/

เว็บรวมคำสั่ง PowerShell สำหรับล้างเครื่อง ซ่อม Windows และแก้ปัญหาตามอาการ แยกเป็นหมวด กดคัดลอกได้ทันที
พร้อมลิงก์ดาวน์โหลด Windows และเครื่องมือจากเว็บทางการ คู่มือลง Windows ใหม่ และปุ่มลัดที่ควรรู้

ทั้งเว็บเป็นไฟล์เดียว: `index.html`

## เสนอคำสั่งเพิ่มหรือแจ้งคำสั่งที่ใช้ไม่ได้

[เปิด Issue ใหม่](https://github.com/MathusKhetanan/windows-hub/issues/new/choose) แล้วเลือกฟอร์ม “เสนอคำสั่งใหม่” หรือ “แจ้งคำสั่งที่ใช้ไม่ได้”

ทุกคำสั่งจะถูกตรวจก่อนขึ้นเว็บ ไม่รับคำสั่งที่ดาวน์โหลดสคริปต์จากเว็บอื่นมารัน ตัวแครก หรือโปรแกรม Activate เถื่อน

## แก้ไขเอง

คำสั่งทั้งหมดอยู่ในอาร์เรย์ `const C=[...]` ใน `index.html` แต่ละรายการมี

| ช่อง | ความหมาย |
|---|---|
| `id` | ชื่อสั้นภาษาอังกฤษ ใช้ทำลิงก์ `#cmd-id` |
| `cat` | หมวด: `prep` `clean` `fix` `sec` `net` `speed` `tweak` `apps` `info` |
| `t` / `d` | ชื่อคำสั่ง / คำอธิบาย |
| `c` | ตัวคำสั่ง ขึ้นบรรทัดใหม่ด้วย `\n` |
| `a` | `1` = ต้องใช้ Admin |
| `r` | `1` = ต้องรีสตาร์ท |
| `solo` | `1` = ไม่ให้ใส่ลงสคริปต์รวม |
| `m` | `1` = ต้องแก้ข้อความหรือตอบคำถามเอง จะถูกใส่ `#` นำหน้าตอนคัดลอกทั้งหมวด |
| `w` | คำเตือนสีแดง (ไม่ใส่ก็ได้) |

## เปิดเว็บด้วย GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save
รอสักครู่ เว็บจะอยู่ที่ https://mathuskhetanan.github.io/windows-hub/

## ใช้ได้แม้ไม่มีเน็ต

`sw.js` เก็บหน้าเว็บไว้ในเครื่องหลังเปิดครั้งแรก ถ้าแก้ `sw.js` เมื่อไร ให้เปลี่ยนเลข `CACHE` (เช่น `winhub-v2`) ด้วย
ส่วนการแก้ `index.html` ไม่ต้องเปลี่ยนอะไร คนที่ต่อเน็ตอยู่จะได้เวอร์ชันใหม่ทันที

## ให้ Google ค้นเจอ

1. เข้า https://search.google.com/search-console แล้วเลือก **URL prefix** ใส่ `https://mathuskhetanan.github.io/windows-hub/`
2. วิธียืนยันให้เลือก **HTML tag** คัดลอกแท็ก `<meta name="google-site-verification" ...>` มาใส่ใน `<head>` ของ `index.html` แล้วกด Verify
3. เมนู **Sitemaps** ใส่ `sitemap.xml` แล้วกด Submit
4. เมนู **URL inspection** ใส่ลิงก์เว็บ แล้วกด **Request indexing** เพื่อให้ Google มาเก็บข้อมูลเร็วขึ้น

เมื่อแก้หน้าเว็บครั้งใหญ่ ให้เปลี่ยนวันที่ใน `<lastmod>` ของ `sitemap.xml` ด้วย
