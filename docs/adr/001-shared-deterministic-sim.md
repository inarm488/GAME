# ADR 001 — Simulation เดียวแบบ deterministic ใช้ทั้ง offline และ online

**สถานะ:** ยอมรับ (2026-11-26)

**บริบท:** ต้องมีบอทตั้งแต่เฟส 1 และต้องการให้ลูกตรงกันทุกเครื่องในเฟส 2

**ตัดสินใจ:** เขียนฟิสิกส์ + กติกา + match state เป็น pure TypeScript ใน `packages/shared` รันได้ทั้งใน browser และ Node, fixed timestep, ไม่ใช้ Math.random ใน sim (ใช้ seeded RNG ถ้าจำเป็น)

**ผล:** เฟส 1 ใช้ sim ใน browser, เฟส 2 ย้ายไป server โดยไม่ต้องเขียนใหม่; ลูกซิงก์ด้วย hit event; test แบบ headless ได้
