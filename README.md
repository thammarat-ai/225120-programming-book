# 📘 225120 ระเบียบวิธีการเขียนโปรแกรม — หนังสือเรียนออนไลน์

หนังสือเรียนออนไลน์แบบ **Interactive** สำหรับรายวิชา **225120 ระเบียบวิธีการเขียนโปรแกรม**
สาขาวิชาวิทยาการคอมพิวเตอร์ มหาวิทยาลัยพะเยา สร้างด้วย **Quarto Book (`type: book`)**
และเขียนเป็น **Jupyter Notebook** ที่รันได้ทั้งบนเว็บไซต์และ **Google Colab**

🌐 เว็บไซต์: <https://thammarat-ai.github.io/225120-programming-book/>

---

## 📚 สารบัญ (เรียงตามสัปดาห์ของวิชา)

| สัปดาห์ | หัวข้อ | เนื้อหาหลัก | สถานะ |
|:--:|:--|:--|:--|
| **W1** | [กระบวนการทำงานของคอมพิวเตอร์ และทำไมต้องใช้ Python](chapters/w01-computer-process.ipynb) | 5-stage process · ผัง IPO · interpreter vs compiler · โปรแกรมแรก 2 โปรแกรม | ✅ |
| W2 | การวิเคราะห์ปัญหาและผังงาน | Problem Analysis · Flowchart | 🔜 |
| W3 | ติดตั้งเครื่องมือ Python | Conda · VS Code · Jupyter | 🔜 |
| W4 | ตัวแปรและชนิดข้อมูล | Variables · Data Types | 🔜 |
| W5 | ตัวดำเนินการและนิพจน์ | Operators · Expressions | 🔜 |

บทที่ยังไม่ถึงสัปดาห์นั้นอยู่ใน `chapters/_future/` (ยังไม่เผยแพร่)
ตัวอย่างทั้งหมดใช้ข้อมูลภาคเหนือ — พะเยา เชียงใหม่ เชียงราย ลำปาง แพร่ น่าน

---

## 🚀 เปิดใช้งาน

### อ่านบนเว็บไซต์
เปิด <https://thammarat-ai.github.io/225120-programming-book/> — ทุกบทเป็น notebook
ที่รันโค้ดจริงแล้ว ผลลัพธ์แสดงครบทุกเซลล์

### บน Google Colab (ไม่ต้องติดตั้งอะไร)
กดปุ่ม **Open in Colab** ที่ด้านบนของแต่ละบท แล้วเลือก `Runtime → Run all`
ไฟล์จะถูกเปิดจาก GitHub โดยตรง — นิสิตแก้โค้ดและส่งงานผ่าน Google Drive ได้ทันที

### รันในเครื่องตัวเอง

```powershell
# 1) ติดตั้ง Quarto (https://quarto.org/docs/get-started/)
quarto check

# 2) ติดตั้ง Jupyter สำหรับรันโค้ดใน notebook
pip install jupyter nbformat nbclient ipykernel

# 3) เรนเดอร์แบบดูสด
quarto preview
```

> หมายเหตุ: ใน `_quarto.yml` ต้องมี `execute: ipynb: true` ไม่งั้น Quarto จะไม่รันโค้ดในไฟล์ `.ipynb`

---

## 📁 โครงสร้างโปรเจกต์

```text
225120-programming-book/
├── _quarto.yml          # ตั้งค่าโปรเจกต์ (type: book)
├── _metadata.yml        # metadata ร่วมของทุกหน้า
├── index.qmd            # หน้าแรก / วิธีใช้หนังสือ
├── styles.css           # สไตล์ภาษาไทย + callout + rubric
├── .gitignore
├── .github/
│   └── workflows/
│       └── publish.yml  # เรนเดอร์ + เผยแพร่ GitHub Pages (ตรวจโค้ดทุกบท)
└── chapters/
    ├── w01-computer-process.ipynb
    └── _future/           # บทที่ยังไม่ถึงสัปดาห์นั้น (ยังไม่เผยแพร่)
```

---

## ⚙️ การเผยแพร่อัตโนมัติ

ทุกครั้งที่ push ไปยัง `main` ไฟล์ `.github/workflows/publish.yml` จะ:

1. ตรวจสอบว่าโค้ดในทุกบท **รันผ่าน** (job `validate` — ถ้ามี error จะไม่ publish)
2. เรนเดอร์หนังสือทั้งเล่มและเผยแพร่ขึ้น **GitHub Pages**

เปิดใช้งาน: `Settings → Pages → Source: GitHub Actions`

---

## 📄 สัญญาอนุญาต

เนื้อหาภายในจัดทำเพื่อการสอนรายวิชา 225120 เผยแพร่ภายใต้สัญญาอนุญาต
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

🐾 *สร้างด้วย Quarto + Jupyter · มหาวิทยาลัยพะเยา*
