# IN GLOBE ERP — Claude Project Rules

## 🚀 Auto-Deploy Rule (ALWAYS APPLY)

**ทุกครั้งที่แก้ไขไฟล์ให้ deploy ขึ้น Vercel production อัตโนมัติเสมอ**

### ขั้นตอนหลังแก้ไขทุกครั้ง:
1. แก้ไข `inglobe_erp_v4.html`
2. Sync ไปยัง `index.html`:
   ```powershell
   Copy-Item inglobe_erp_v4.html index.html -Force
   ```
3. Deploy ขึ้น Vercel production:
   ```powershell
   cd "C:\Users\Admin\Desktop\IGL ERP Project 2026"
   vercel --yes --prod
   ```

### Production URL:
- **https://inglobe-erp-2026.vercel.app**

---

## 📁 Project Info

- **Main file:** `inglobe_erp_v4.html` — Single-file PWA (HTML/CSS/JS)
- **Served file:** `index.html` — Must always be a copy of v4
- **Local server:** `npx http-server . -p 7788 --cors -c-1`

## 🎨 Brand Colors
- Navy: `#01428D`
- Sky Blue: `#41B0FF`
- Orange: `#F27121`
- Dark BG: `#010e1f`
