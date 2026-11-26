# ARCHITECTURE — F GAME

## 1. Stack
| ส่วน | เลือก | เหตุผล |
|---|---|---|
| ภาษา | TypeScript ทั้งหมด | แชร์ type/sim ระหว่าง client–server |
| Client | Vite + React (เฉพาะเมนู/HUD) + Three.js (เกม) | React ไม่แตะ render loop ของเกม เพื่อประสิทธิภาพ |
| Server | Node.js + Socket.IO | room/reconnect มีให้, fallback เมื่อเน็ตแปลกๆ; ข้อมูลเกมส่งแบบ binary ขนาดเล็ก |
| Shared | ฟิสิกส์, กติกา, protocol, AI | pure functions, deterministic, test ง่าย |
| Test | Vitest (unit/sim), Playwright (UI + 4‑client) | |
| Monorepo | npm workspaces | ไม่ต้องติดตั้งเครื่องมือเพิ่ม |

## 2. โครงโฟลเดอร์ (แผน)
```
apps/
  client/            Vite + React + Three.js
    src/game/        render, camera, characters (procedural), effects
    src/input/       joystick, gestures, buffering, haptics
    src/net/         socket, prediction, interpolation, clock sync
    src/ui/          screens, HUD, i18n (th/en)
    src/audio/       WebAudio synth + mixer
  server/            Node + Socket.IO
    src/rooms/       room code, lobby, teams, ready, rematch, reconnect
    src/match/       authoritative loop, hit validation, bot fill-in
packages/
  shared/
    src/physics/     ball, bounce, net, surfaces
    src/rules/       scoring, serve order, faults, sides
    src/sim/         match state machine (ใช้ทั้ง offline และ server)
    src/shots/       shot model: input → ball velocity/spin
    src/ai/          bot controller (ออก input แบบเดียวกับคน)
    src/protocol/    message types + encode/decode
tests/
  e2e/               Playwright
  netsim/            4 client + latency/packet loss จำลอง
docs/                ADR (บันทึกการตัดสินใจ)
```

## 3. หัวใจ: Simulation เดียว ใช้ได้ทุกที่
`packages/shared/sim` คือ "เกม" จริง — รับ input ของผู้เล่นแต่ละคนต่อ tick แล้วอัปเดตสถานะ
- **โหมดเล่นกับบอท (เฟส 1):** sim รันใน browser
- **ออนไลน์ (เฟส 2):** sim รันบน server (authoritative), client รันสำเนาเพื่อทำนาย
ผล: เฟส 1 ไม่ต้องรื้อตอนทำเฟส 2

## 4. Network model
- server tick 60 Hz (benchmark กับ 30 Hz ในเฟส 2), ฟิสิกส์ภายใน 240 Hz
- **ผู้เล่นตัวเอง:** client‑side prediction + reconciliation ด้วย input sequence number
- **ผู้เล่นคนอื่น:** interpolation ย้อนหลัง ~100 ms
- **ลูก:** ระหว่างการตีแต่ละครั้ง วิถีลูกกำหนดได้ 100% → server ส่ง **hit event** (tick, ตำแหน่ง, ความเร็ว, spin) แล้วทุกเครื่องจำลองต่อเองแบบ deterministic → ลูกตรงกันทุกเครื่อง, ใช้แบนด์วิดท์น้อย; snapshot เป็นระยะเพื่อแก้ drift
- **การตี:** client ส่ง "ฉันกด HIT ที่ tick X" → server ย้อนเวลา (จำกัด ≤ 150 ms) ตรวจระยะผู้เล่น–ลูก, ตรวจว่าเป็นตาตีของทีมนั้น, กันตีซ้ำ (ลูกหนึ่งช่วง = ตีได้ครั้งเดียว)
- **คะแนน:** server เท่านั้นที่ตัดสิน
- clock sync ด้วย ping/pong, แสดง ping ใน HUD
- reconnect: token ใน localStorage, ห้องค้างที่นั่งไว้ 60 วิ, ระหว่างนั้นบอทเล่นแทน
- anti‑cheat พื้นฐาน: จำกัดความเร็ววิ่ง, validate input, rate limit, ไม่เชื่อตำแหน่งจาก client

## 5. Rendering (มือถือ)
- PBR (MeshStandardMaterial), directional light + shadow map เดียว ครอบเฉพาะสนาม, contact shadow ใต้ตัวละคร/ลูก
- texture สร้างด้วยโค้ด/canvas (เส้นสนาม, โลโก้ sponsor สมมติ) → โหลดเร็ว ไม่มีปัญหาลิขสิทธิ์
- คนดูใช้ InstancedMesh, LOD, merge geometry ลด draw call
- quality preset (Low/Med/High) + ปรับ resolution อัตโนมัติตาม FPS
- post‑processing (bloom/color grading) เฉพาะ High

## 6. ตัวละครแบบ procedural
- สร้าง SkinnedMesh จากโค้ด (Lathe/Tube geometry → รวมเป็น mesh เดียว + skeleton)
- แอนิเมชัน = pose keyframes + blending + IK (แขน/เท้า)
- interface `CharacterModel` แยกไว้ → เปลี่ยนเป็น glTF (เช่น Mixamo) ภายหลังได้โดยไม่แตะ gameplay

## 7. Deployment (รองรับทุกแบบ)
server process เดียว เสิร์ฟทั้งไฟล์ client และ WebSocket บน port เดียว
| แบบ | วิธี |
|---|---|
| วง Wi‑Fi เดียวกัน | `npm start` → แสดง URL + QR code ของ IP ในวง ให้เพื่อนสแกน |
| บริการฟรี (Render / Fly.io / Railway) | Dockerfile + ไฟล์ config ตัวอย่าง (ผู้ใช้ deploy เองด้วยบัญชีตัวเอง) |
| VPS / Docker | `docker compose up` + คู่มือ HTTPS (Caddy) |
ไม่มีฐานข้อมูลในเวอร์ชันแรก (ห้องอยู่ใน memory)

## 8. การทดสอบ
- unit: ฟิสิกส์ (วิถี, การเด้ง, เน็ต), กติกา (ทุกกรณีคะแนน, ลำดับเสิร์ฟคู่, เปลี่ยนฝั่ง)
- sim: บอท 4 ตัวเล่นกันเองหลายร้อยแมตช์แบบ headless → ตรวจไม่มี state ค้าง/ผิดกติกา
- netsim: 4 client จริงผ่าน Socket.IO + latency/loss จำลอง → ตรวจคะแนนและลูกตรงกัน
- e2e: Playwright จำลองมือถือ (touch, แนวนอน, viewport iPhone/Android) + screenshot
- performance: วัด FPS/frame time ใน Chromium (ระบุว่าเป็นการจำลอง ไม่ใช่เครื่องจริง)

## 9. ADR
บันทึกการตัดสินใจสำคัญใน `docs/adr/NNN-title.md`
