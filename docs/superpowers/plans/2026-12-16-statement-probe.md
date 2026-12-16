# Statement Layout Probe (ขั้น 1) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** หน้าเจ้าของที่เปิด PDF Statement (มีรหัสผ่านได้) ในเครื่อง แล้วแสดงโครงสร้างหน้าแบบปิดบังข้อมูลทั้งหมด ให้เจ้าของตรวจเองก่อนคัดลอกส่งผู้สร้าง

**Architecture:** `pdfText.ts` ห่อ PDF.js (lazy import, worker จาก origin เดียวกัน) คืน text item + ตำแหน่ง · `layoutProbe.ts` เป็นฟังก์ชันล้วน ปิดบังข้อความและจัดรายงาน · หน้า `StatementProbe.tsx` ไม่เรียก Supabase เลย

**Tech Stack:** React 19 + Vite 8 + TypeScript · `pdfjs-dist` 6.x (Apache-2.0) · vitest

**Spec:** `docs/superpowers/specs/2026-12-16-statement-reconciliation-design.md` (repo GAME) §5.1, §5.7, §7 — โค้ดอยู่ใน repo `staff-manager` branch `claude/beautiful-brown-cziy1h`

## Global Constraints

- ไฟล์และข้อความที่ถอดได้ห้ามออกจากแท็บ: ไม่มี fetch/supabase/console.log ข้อมูลแถว/localStorage/sessionStorage/IndexedDB
- รหัสผ่าน: `type="password"` `autoComplete="off"` · ไม่เก็บใน state หลังใช้ · ไม่ใส่ใน URL
- PDF.js: `disableFontFace: true`, `enableXfa: false` (v6 ไม่มี `isEvalSupported` แล้ว), worker = `pdfjs-dist/build/pdf.worker.min.mjs?url` · ไม่ใช้ CDN
- chunk ของ PDF.js และ worker ต้องไม่อยู่ใน PWA precache (`globIgnores` แบบ `human.esm`)
- หน้าเจ้าของเท่านั้น (`RequireOwner`) · ภาษาไทย · มือถือ 360px · ปุ่มสูง ≥ 44px (`min-h-11`)
- ข้อความ error เป็นรหัส/ข้อความทั่วไป ไม่มีเนื้อหาจากไฟล์
- ไม่แก้ SQL · ไม่แก้สูตร/หน้าเดิม ยกเว้นเพิ่มลิงก์ 1 จุดในศูนย์ควบคุมเงิน + route

## Review Focus

1. ไฟล์มีรหัสผ่าน: ใส่ผิด → บอก "รหัสผ่านไม่ถูก" ให้ใส่ใหม่ได้ (ผิด 3 ครั้ง = เลือกไฟล์ใหม่) — เทสต์ใน Task 2 (loader จำลอง)
2. PDF สแกน (ไม่มีข้อความ) → รายงานบอก "หน้า N ไม่มีข้อความ (อาจเป็นไฟล์สแกน)" ไม่ใช่รายงานว่างเปล่า — เทสต์ Task 1
3. ตัวเลขไทย (๐–๙), เลขบัญชีมีขีด (`123-4-56789-0`), ชื่ออังกฤษตัวใหญ่ ต้องถูกปิดหมด — เทสต์ Task 1
4. คำหัวตารางที่ติดกับข้อมูลใน item เดียว (เช่น `ยอดยกมา 12,345.00`) → เก็บคำหัว ปิดตัวเลข — เทสต์ Task 1
5. ไฟล์ไม่ใช่ PDF / PDF เสีย → ข้อความทั่วไป "เปิดไฟล์นี้ไม่ได้" — เทสต์ Task 2

---

### Task 1: ฟังก์ชันปิดบังและรายงาน (`layoutProbe.ts`)

**Files:**
- Create: `src/lib/statement/layoutProbe.ts`
- Test: `tests/statementProbe.test.ts`

**Interfaces:**
- Produces:
  - `type PdfItem = { str: string; x: number; y: number; w: number; h: number }`
  - `type PdfPage = { page: number; width: number; height: number; items: PdfItem[] }`
  - `HEADER_WORDS: readonly string[]` (วันที่, เวลา, รายการ, ถอน, ฝาก, ถอนเงิน, ฝากเงิน, คงเหลือ, ยอดคงเหลือ, ยอดยกมา, ยกมา, ยกไป, ช่องทาง, รายละเอียด, หน้า, จำนวนเงิน, เลขที่บัญชี, ชื่อบัญชี, สาขา, รวม, ทั้งหมด, งวด, ถึง, Date, Time, Description, Withdrawal, Deposit, Balance, Channel, Details, Page, Total, Account, Branch, Period, Brought, Forward, Carried)
  - `maskText(s: string): string`
  - `probeReport(pages: PdfPage[], meta: { pages: number }): string`

- [ ] **Step 1: เขียนเทสต์ที่ล้ม**

```ts
describe("maskText", () => {
  it("ปิดตัวเลขทุกแบบแต่คงรูปแบบ", () => {
    expect(maskText("1,234.56")).toBe("9,999.99");
    expect(maskText("01/12/69")).toBe("99/99/99");
    expect(maskText("๑๒๓")).toBe("999");
    expect(maskText("123-4-56789-0")).toBe("999-9-99999-9");
  });
  it("ปิดอักษรอังกฤษ/ไทย คงความยาว", () => {
    expect(maskText("SOMCHAI Shop")).toBe("xxxxxxx xxxx");
    expect(maskText("นายสมชาย")).toBe("กกกกกกกก");
  });
  it("เก็บคำหัวตารางทั้งคำ ปิดส่วนอื่นใน item เดียวกัน", () => {
    expect(maskText("ยอดยกมา 12,345.00")).toBe("ยอดยกมา 99,999.99");
    expect(maskText("Balance")).toBe("Balance");
    expect(maskText("วันที่/Date")).toBe("วันที่/Date");
    expect(maskText("ฝากเงินสด")).toBe("กกกกกกกก"); // ไม่ตรงทั้งคำ = ปิด
  });
});
describe("probeReport", () => {
  it("เรียงบนลงล่าง ซ้ายไปขวา + พิกัดปัดเป็นจำนวนเต็ม + ไม่มีข้อความจริงหลุด", () => {
    const r = probeReport([{ page: 1, width: 595.3, height: 841.9, items: [
      { str: "1,000.00", x: 400.4, y: 700.2, w: 40.1, h: 9 },
      { str: "วันที่", x: 30, y: 720, w: 20, h: 9 },
      { str: "SOMCHAI", x: 100.6, y: 700.2, w: 50, h: 9 },
    ] }], { pages: 1 });
    expect(r).not.toMatch(/SOMCHAI|1,000/);
    expect(r.indexOf("วันที่")).toBeLessThan(r.indexOf("9,999.99"));
    expect(r).toContain("x=101 y=700 w=50 h=9 | xxxxxxx");
  });
  it("หน้าไม่มีข้อความ = บอกว่าอาจเป็นไฟล์สแกน", () => {
    expect(probeReport([{ page: 2, width: 595, height: 842, items: [] }], { pages: 1 })).toContain("หน้า 2 ไม่มีข้อความ (อาจเป็นไฟล์สแกน)");
  });
});
```

- [ ] **Step 2:** `npx vitest run tests/statementProbe.test.ts` → FAIL (module not found)
- [ ] **Step 3: เขียน `maskText` / `probeReport`**
  - `maskText`: แยก token ด้วย regex `/([\s/|:()\-]+)/` (เก็บตัวคั่น) · token ที่ตรง `HEADER_WORDS` ทั้งคำ (ไม่สนตัวพิมพ์เล็ก/ใหญ่สำหรับอังกฤษ) = คงไว้ · อื่น ๆ: `[0-9๐-๙]→9`, `[A-Za-z]→x`, `[฀-๿]` (ไม่ใช่เลขไทย) `→ก` · ตัวคั่นที่เป็นตัวเลขไม่ได้อยู่ใน token จึงต้องปิดตัวคั่นด้วยกติกาเดียวกัน (ตัวคั่นไม่มีตัวอักษร จึงไม่เปลี่ยน)
  - `probeReport`: หัวรายงาน (จำนวนหน้า, คำเตือน "ตรวจก่อนส่ง: ต้องไม่มีชื่อ/เลขบัญชี/ยอดจริง") · ต่อหน้า: `=== หน้า N (กว้าง W × สูง H) — M ข้อความ ===` แล้วบรรทัดละ item เรียง y มาก→น้อย (ปัด), x น้อย→มาก: `x=.. y=.. w=.. h=.. | <masked>` · items ว่าง → `หน้า N ไม่มีข้อความ (อาจเป็นไฟล์สแกน)`
- [ ] **Step 4:** รันเทสต์ → PASS
- [ ] **Step 5:** commit `statement: ฟังก์ชันปิดบังข้อมูล + รายงานโครงสร้าง (ขั้น 1)`

### Task 2: ตัวอ่าน PDF (`pdfText.ts`) + dependency

**Files:**
- Modify: `package.json` / `package-lock.json` (`npm i pdfjs-dist@6.5.438 --save-exact`)
- Modify: `vite.config.ts` (`globIgnores` เพิ่ม `"**/pdf.worker.min-*.mjs"`, `"**/pdf-*.js"` — ตรวจชื่อจริงหลัง build ใน Task 3)
- Create: `src/lib/statement/pdfText.ts`
- Test: `tests/statementPdfText.test.ts`

**Interfaces:**
- Consumes: `PdfPage`, `PdfItem` (Task 1)
- Produces:
  - `type PdfLib = { getDocument(src: { data: Uint8Array; password?: string; isEvalSupported: false; disableFontFace: true }): { promise: Promise<PdfDoc> } }` (ส่วนที่ใช้จริงของ PDF.js — ให้ส่ง lib จำลองในเทสต์ได้)
  - `class StatementFileError extends Error { code: "NOT_PDF" | "PASSWORD_REQUIRED" | "PASSWORD_WRONG" | "PASSWORD_GIVEUP" | "OPEN_FAIL" }`
  - `readPdfPages(data: ArrayBuffer, askPassword: (wrong: boolean) => Promise<string | null>, lib?: PdfLib): Promise<PdfPage[]>`

- [ ] **Step 1: เทสต์ที่ล้ม** (ใช้ lib จำลอง ไม่ต้องมี PDF จริง)
  - `ไม่มีรหัส → คืนหน้า/ข้อความ/พิกัด`: lib จำลองคืน doc 1 หน้า viewport 595×842, item `transform [9,0,0,9,30,720]` str "วันที่" width 20 height 9 → `[{page:1,width:595,height:842,items:[{str:"วันที่",x:30,y:720,w:20,h:9}]}]`
  - `ข้าม item ว่าง/ช่องว่างล้วน`
  - `ต้องใช้รหัส → เรียก askPassword(false) แล้วเปิดด้วยรหัสนั้น`: lib โยน `{ name: "PasswordException", code: 1 }` ครั้งแรก รับเมื่อ password === "01011990"
  - `รหัสผิด 3 ครั้ง → PASSWORD_GIVEUP` และ askPassword ถูกเรียกด้วย `wrong=true` ครั้งที่ 2–3
  - `askPassword คืน null → PASSWORD_REQUIRED`
  - `ไฟล์ไม่ขึ้นต้นด้วย %PDF → NOT_PDF` (ไม่เรียก lib)
  - `lib โยน error อื่น → OPEN_FAIL และ message ไม่มีข้อความของ error เดิม`
  - `แต่ละครั้งส่งสำเนา Uint8Array ใหม่` (PDF.js ย้าย buffer ไป worker)
- [ ] **Step 2:** รัน → FAIL
- [ ] **Step 3: เขียน `readPdfPages`**
  - ถ้าไม่ได้ส่ง `lib`: `const pdfjs = await import("pdfjs-dist")` + `workerSrc` จาก `import("pdfjs-dist/build/pdf.worker.min.mjs?url")` (ตั้งครั้งเดียว)
  - วนเปิด สูงสุด 3 ครั้งที่ใส่รหัส · password exception code 1 = ต้องใช้รหัส, 2 = รหัสผิด
  - ต่อหน้า: `page.getViewport({ scale: 1 })` → width/height · `page.getTextContent()` → items: x = `transform[4]`, y = `transform[5]`, w = `width`, h = `height` (ปัดทศนิยม 1 ตำแหน่ง) · ข้าม `str.trim() === ""`
  - ปิด doc (`doc.destroy()`) ใน finally · ห้าม console.log
- [ ] **Step 4:** รัน → PASS · `npx tsc --noEmit` ผ่าน
- [ ] **Step 5:** commit `statement: ตัวอ่าน PDF ในเครื่อง (pdfjs-dist lazy, รองรับรหัสผ่าน)`

### Task 3: หน้า "ตรวจโครงสร้างไฟล์ Statement"

**Files:**
- Create: `src/pages/owner/StatementProbe.tsx`
- Modify: `src/App.tsx` (lazy import + `<Route path="owner/statement-probe" element={<RequireOwner>{lazyPage(<StatementProbePage />)}</RequireOwner>} />`)
- Modify: `src/pages/owner/FinancialControl.tsx` (ลิงก์ 1 บรรทัดท้ายหน้า → `/owner/statement-probe` ข้อความ "ตรวจโครงสร้างไฟล์ Statement (ปิดบังข้อมูล)")

**Interfaces:**
- Consumes: `readPdfPages`, `StatementFileError` (Task 2), `probeReport` (Task 1)

- [ ] **Step 1: เขียนหน้า** — ลำดับบนจอ:
  1. คำอธิบายสั้น: "ไฟล์อ่านในเครื่องนี้เท่านั้น ไม่ถูกส่งไปไหน · ตัวเลข/ชื่อ/เลขบัญชีถูกปิดหมด · ตรวจผลด้วยตาก่อนคัดลอกส่ง"
  2. ปุ่มเลือกไฟล์ (`accept="application/pdf"`)
  3. ถ้าต้องใช้รหัส: ช่องรหัส (`type="password" autoComplete="off"`) + ปุ่ม "เปิดไฟล์" · resolve promise ของ `askPassword` แล้วล้างช่องทันที · `wrong` = แสดง "รหัสผ่านไม่ถูก ลองใหม่"
  4. ผล: `<pre>` (ตัวอักษรเล็ก เลื่อนแนวนอนได้) + ปุ่ม "คัดลอกผล" (`navigator.clipboard.writeText`) + ปุ่ม "ล้าง" (เคลียร์ state ทั้งหมด)
  - ข้อความ error ตามรหัส: NOT_PDF "ไฟล์นี้ไม่ใช่ PDF" · PASSWORD_REQUIRED/GIVEUP "ยกเลิกแล้ว — เลือกไฟล์ใหม่" · OPEN_FAIL "เปิดไฟล์นี้ไม่ได้"
  - ไม่ import `supabase` ในไฟล์นี้
- [ ] **Step 2:** `npx tsc --noEmit` ผ่าน · `npm test` ทั้งชุดผ่าน (ไม่ทำเทสต์อื่นพัง)
- [ ] **Step 3:** `npx vite build` → ตรวจ `dist/`: มี chunk ของ pdfjs + worker แยก · ไม่อยู่ใน `dist/sw.js` precache list (`grep -c pdf dist/sw.js` = 0) · ขนาด entry chunk ไม่เพิ่ม (เทียบกับ build ก่อนแก้) · แก้ globIgnores ให้ตรงชื่อจริงถ้าจำเป็น
- [ ] **Step 4:** ทดสอบในเบราว์เซอร์ด้วย Playwright (dev server + PDF จำลองที่สร้างเองชั่วคราวใน scratchpad มีรหัสผ่าน) → เห็นรายงานปิดบัง · ตรวจ network ระหว่างเปิดไฟล์: ไม่มี request ออกนอก origin, ไม่มี request ที่มีข้อความจากไฟล์ — ถ้าล็อกอินเจ้าของในเครื่องทดสอบไม่ได้ ให้ render component ตรงผ่านหน้าทดสอบชั่วคราว (ไม่ commit)
- [ ] **Step 5:** commit `statement: หน้าตรวจโครงสร้างไฟล์ Statement (เจ้าของ · ปิดบังข้อมูล)` แล้ว push branch

### หลังจบ (ไม่ใช่งานโค้ด)
- รายงานเจ้าของ: วิธีใช้ทีละขั้น + ขออนุมัติ deploy (ตามกฎโปรเจกต์ ห้าม deploy เอง)
