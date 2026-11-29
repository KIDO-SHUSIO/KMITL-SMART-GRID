# KMITL Smart Grid & AI Energy Guardian (K-SES)

ระบบเฝ้าระวังการใช้พลังงานไฟฟ้าในห้องเรียนแบบ real-time ตรวจจับ **Energy Waste** (เปิดไฟ/แอร์ทิ้งไว้ทั้งที่ไม่มีคนอยู่) จากค่ากระแสไฟและเซนเซอร์ตรวจจับการเคลื่อนไหว แล้วแจ้งเตือนผ่าน Dashboard เสียง และ LINE พร้อมประเมินค่าไฟและคาร์บอนที่สูญเสียไป

> **Fork จาก:** [KIDO-SHUSIO/KMITL-SMART-GRID](https://github.com/KIDO-SHUSIO/KMITL-SMART-GRID) · **เว็บต้นฉบับ:** <https://kido-shusio.github.io/KMITL-SMART-GRID/>
> 
> **APP Downlod:** <https://www.mediafire.com/file/77jhl2gkx46dmt9/kmitl-smart-grid-debug.apk/file> (APK File Android Only)
>
> พัฒนาเพื่อโรงเรียนพระปฐมวิทยาลัย ร่วมกับ สจล. (King Mongkut's Institute of Technology Ladkrabang)

---

## สารบัญ

1. [ปัญหาและแนวคิด](#1-ปัญหาและแนวคิด)
2. [วิธีใช้งานเว็บ Dashboard](#2-วิธีใช้งานเว็บ-dashboard)
3. [สถาปัตยกรรมของระบบ](#3-สถาปัตยกรรมของระบบ)
4. [Decision Engine: ระบบตัดสินใจ](#4-decision-engine-ระบบตัดสินใจ)
5. [API Contract](#5-api-contract)
6. [ฮาร์ดแวร์ ESP32](#6-ฮาร์ดแวร์-esp32)
7. [โครงสร้างโฟลเดอร์](#7-โครงสร้างโฟลเดอร์)
8. [การติดตั้งและรันในเครื่อง](#8-การติดตั้งและรันในเครื่อง)
9. [ตัวแปรสภาพแวดล้อม](#9-ตัวแปรสภาพแวดล้อม)
10. [Deploy และ CI](#10-deploy-และ-ci)
11. [ข้อจำกัดและข้อควรระวัง](#11-ข้อจำกัดและข้อควรระวัง)
12. [เอกสารอื่นในโปรเจกต์](#12-เอกสารอื่นในโปรเจกต์)

---

## 1. ปัญหาและแนวคิด

ห้องเรียนมักถูกเปิดไฟและแอร์ทิ้งไว้หลังเลิกเรียน ระบบนี้แก้ปัญหาโดย

| ขั้นตอน | สิ่งที่เกิดขึ้น |
| --- | --- |
| 1. วัด | เซนเซอร์วัดกระแสไฟ (A) และ PIR ตรวจว่ามีคนอยู่หรือไม่ |
| 2. ส่ง | บอร์ด ESP32 หรือ Simulator บนเว็บส่งค่าเข้าระบบ |
| 3. วิเคราะห์ | Decision Engine ตัดสินว่า `Normal` หรือ `Energy Waste` พร้อมเหตุผล |
| 4. แสดงผล | Dashboard อัปเดตสถานะห้อง กราฟ และ log |
| 5. แจ้งเตือน | เสียงเตือนบนเว็บ + ข้อความเข้า LINE |

หลักการสำคัญคือ **อธิบายเหตุผลได้** ทุกการแจ้งเตือนมีข้อความระบุว่าทำไมจึงถูกตัดสินว่าเป็น Energy Waste

---

## 2. วิธีใช้งานเว็บ Dashboard

เปิดหน้าเว็บแล้วจะเห็นส่วนต่างๆ เรียงจากบนลงล่างดังนี้

### 2.1 แถบหัว (Header)

- แสดงสถานะการเชื่อมต่อ `CONNECTING` / `ONLINE` / `OFFLINE` และโหมดที่ใช้งาน (`MODE: LOCAL`, `API`, หรือ `DB`)
- **ปุ่มสลับธีม Light/Dark** มุมขวาบน (ค่าเริ่มต้นตามเครื่อง ปรับเองได้)
- **ปุ่มเสียงแจ้งเตือน** เปิด/ปิดเสียง และเลือกพรีเซ็ตได้ 3 แบบ (`Red Alert`, `Cockpit Warning`, `Soft Chime`) พร้อมปุ่มทดสอบเสียง

### 2.2 การ์ดสรุป (Metric Cards)

| การ์ด | ความหมาย |
| --- | --- |
| Potential Cost Savings | ค่าไฟที่จะประหยัดได้ต่อเดือน (บาท) ถ้าปิดทุกห้องที่ถูกแจ้งว่าเปลือง |
| CO₂ Reduction | คาร์บอนที่ลดได้ต่อเดือน (kg CO₂e) |
| Critical Rooms Active | จำนวนห้องที่เป็น Energy Waste ขณะนี้ |
| System Uptime | เวลาทำงานของระบบ |
| Rooms Monitored | จำนวนห้องที่เฝ้าระวัง |

แตะหรือชี้ที่การ์ดบางใบเพื่อดู **สูตรคำนวณ** ได้

### 2.3 System Beacon

ไฟสถานะขนาดใหญ่แสดงผลวิเคราะห์ล่าสุดของ AI: `STANDBY` (รอสัญญาณ) → `NORMAL` (เขียว) หรือ `ENERGY WASTE` (แดง) พร้อมรายละเอียดห้องและกระแส

### 2.4 Auto Simulation

เลือกสถานการณ์แล้วกดปุ่ม Play ระบบจะสุ่มห้องและส่งค่าจำลองทุก 2.5 วินาที

| สถานการณ์ | โอกาสมีคน | ช่วงกระแส |
| --- | --- | --- |
| ชั่วโมงเรียน 10:30 | 90% | 1.5–6 A |
| หลังเลิกเรียน 16:30 | 15% | 6–16 A |

### 2.5 Room Grid

การ์ดของแต่ละห้อง แสดงกระแส (A), สถานะ motion, สถานะ Normal/Energy Waste, เวลาที่อัปเดตล่าสุด และเมื่อเป็น Energy Waste จะแสดงประมาณการ kWh, บาท และคาร์บอนที่สูญเสียต่อเดือน

- **ห้องที่แจ้งเตือนล่าสุดจะถูกจัดขึ้นอันดับแรก** พร้อมป้าย `#1 PRIORITY`
- มีปุ่มลบห้องออกจากการเฝ้าระวัง

### 2.6 Energy Chart

กราฟกำลังไฟ (kW) ของค่าที่ส่งเข้ามาล่าสุด พร้อมค่า Avg / Peak / Samples

### 2.7 Telemetry Simulator (ฟอร์มด้านขวา)

ส่งค่าจำลองด้วยมือเพื่อทดสอบ

| ช่อง | ความหมาย | ช่วงที่ยอมรับ |
| --- | --- | --- |
| Building / Room | อาคารและหมายเลขห้อง | ห้องต้องไม่ว่าง |
| Current | กระแสไฟ (A) | 0–100 |
| Voltage | แรงดัน (V) | 0–500 |
| Motion Sensor | มีคนอยู่หรือไม่ | เปิด/ปิด |

**ลองดู:** ตั้ง Current = 12 A และปิด Motion Sensor แล้วกดส่ง จะได้ `ENERGY WASTE` ทันที ถ้ากรอกค่าผิดช่วง ระบบจะปฏิเสธและแสดงเหตุผลใน log โดยไม่ล่ม

### 2.8 System Live Logs

คอนโซลแสดงเหตุการณ์ทั้งหมด (`[MESH]` การรับ telemetry, `[AI]` ผลวิเคราะห์, `[VALID]` การปฏิเสธข้อมูล, `[DB]`, `[SYS]`) กดปุ่ม Clear เพื่อล้าง

### 2.9 เมื่อระบบมีปัญหา

| เหตุการณ์ | สิ่งที่เห็น |
| --- | --- |
| Backend ไม่ตอบ | แสดง `OFFLINE` แล้ววิเคราะห์ในเบราว์เซอร์ต่อ (local fallback) เดโมไม่ล่ม |
| Backend ปฏิเสธข้อมูล (HTTP 4xx) | Toast แสดงข้อความ error จาก backend |
| คอมโพเนนต์ UI พัง | Error Boundary แสดงปุ่ม `RECOVER` |
| Storage ของเบราว์เซอร์เต็ม | ทำงานต่อในหน่วยความจำ |

---

## 3. สถาปัตยกรรมของระบบ

ระบบรองรับ **3 โหมดการทำงาน** เลือกด้วยตัวแปรสภาพแวดล้อมตอน build/start (ดูหัวข้อ 9)

| โหมด | ข้อมูลอยู่ที่ไหน | เหมาะกับ |
| --- | --- | --- |
| **Local** | หน่วยความจำ + `localStorage` ของเบราว์เซอร์ | เดโมหน้าจอเดียว ไม่ต้องมี backend (เวอร์ชันที่ deploy บน GitHub Pages) |
| **Express API** | SQLite บน server (`node:sqlite`) | พัฒนา/ทดสอบ backend และ AI ฝั่ง server (มี L3 baseline) |
| **Supabase** | Postgres + Realtime ของ Supabase | ใช้งานจริงกับบอร์ด ESP32 หลายห้อง และแชร์ข้อมูลระหว่างผู้ใช้ |

### 3.1 ภาพรวม

```mermaid
flowchart LR
    subgraph Edge["ฝั่งอุปกรณ์"]
        ESP["ESP32<br/>ตัวต้านทานปรับค่า (จำลองกระแส) + PIR + OLED"]
        SIMW["Simulator บนเว็บ<br/>(ฟอร์ม + Auto Simulation)"]
        SIMC["scripts/simulator.ts<br/>(CLI)"]
    end

    subgraph Back["ฝั่ง Backend (เลือกได้)"]
        EXP["Express API<br/>project/server"]
        SQLITE[("SQLite")]
        SB[("Supabase<br/>Postgres + Realtime")]
    end

    subgraph FE["Frontend: React + Vite"]
        DASH["Dashboard<br/>project/src"]
        ENG["Decision Engine<br/>src/engine/energy.ts"]
    end

    LINE["LINE Messaging API"]

    ESP -->|REST upsert rooms| SB
    ESP -->|แจ้งเตือน| LINE
    SIMC -->|POST /api/telemetry| EXP
    SIMW -->|POST /api/telemetry| EXP
    SIMW -->|upsert| SB
    EXP --> SQLITE
    EXP -->|แจ้งเตือน| LINE
    EXP -. import ใช้ engine เดียวกัน .-> ENG
    DASH -->|poll ทุก 2 วินาที| EXP
    SB -->|Realtime subscribe| DASH
    DASH -. fallback เมื่อ API ล่ม .-> ENG
```

### 3.2 ลำดับการทำงานเมื่อส่ง telemetry 1 ครั้ง (โหมด Express API)

```mermaid
sequenceDiagram
    participant S as Sensor / Simulator
    participant A as Express API
    participant V as Validation
    participant E as Decision Engine
    participant D as SQLite
    participant U as Dashboard

    S->>A: POST /api/telemetry (building, roomNumber, current, voltage, motion)
    A->>V: ตรวจรูปแบบและช่วงค่า
    alt ข้อมูลไม่ถูกต้อง
        V-->>S: 400 + errors[]
        V->>D: บันทึก event REJECTED
    else ข้อมูลถูกต้อง
        V->>E: reading
        E->>D: ดึงประวัติ 20 ค่าล่าสุดของห้อง
        E->>E: L1 rule และ L2 z-score
        E->>E: L3 baseline ตามชั่วโมงของสัปดาห์
        E->>D: บันทึก room + reading (append-only)
        E-->>S: 200 status + reasons + monthly
        opt เป็น Energy Waste
            E->>E: ส่งแจ้งเตือน LINE (มี cooldown ต่อห้อง)
        end
    end
    loop ทุก 2 วินาที
        U->>A: GET /api/rooms และ GET /api/readings
        A-->>U: สถานะห้องและค่าล่าสุด
    end
```

### 3.3 เลเยอร์ของซอร์สโค้ด

| เลเยอร์ | ไฟล์สำคัญ | หน้าที่ |
| --- | --- | --- |
| UI | `project/src/App.tsx`, `src/components/*` | แสดงผลและรับ input |
| Data access | `project/src/lib/api.ts` | เลือกแหล่งข้อมูลตามโหมด (API → Supabase → local) |
| ตั้งค่า | `src/lib/config.ts`, `src/lib/supabase.ts` | กำหนดโหมดจาก `VITE_*` |
| Engine (shared) | `project/src/engine/energy.ts` | ฟังก์ชันบริสุทธิ์ที่ **ทั้ง frontend และ server import ร่วมกัน** (ตรรกะมีนิยามเดียว) |
| HTTP | `project/server/app.ts` | routing, CORS, จำกัดขนาด body, แปลง error |
| Validation | `project/server/validate.ts` | ตรวจ payload |
| วิเคราะห์ | `project/server/analyze.ts`, `baseline.ts` | L1 + L2 + L3 แล้วบันทึกผล |
| Storage | `project/server/store.ts`, `db.ts` | prepared statements เท่านั้น, `readings` เพิ่มได้อย่างเดียว |
| แจ้งเตือน | `project/server/notify.ts` | LINE Messaging API พร้อม cooldown |
| ตั้งค่า server | `project/server/config.ts` | ค่า threshold/limit ทั้งหมดอ่านจาก env |

### 3.4 โมเดลข้อมูล

ฝั่ง Supabase (ดู `project/supabase/migrations/`)

| ตาราง | เก็บอะไร |
| --- | --- |
| `rooms` | สถานะล่าสุดของแต่ละห้อง (`current`, `motion`, `status`, `zone`, `last_updated`) |
| `energy_readings` | ประวัติค่าสำหรับกราฟ (`current`, `power`, `status`, `ts`) |
| `logs` | log ที่แสดงใน Live Logs |

Trigger `tr_record_energy_reading` บันทึก `energy_readings` อัตโนมัติทุกครั้งที่ `rooms` ถูก insert/update ทำให้ ESP32 ส่ง request เดียวก็ได้ทั้งสถานะห้องและประวัติกราฟ

ฝั่ง Express ใช้ SQLite มีตาราง rooms, readings และ events (บันทึกทุกการปฏิเสธ/ข้ามพร้อมเหตุผล ไม่เงียบหาย)

---

## 4. Decision Engine: ระบบตัดสินใจ

ระบบนี้เป็น **rule-based + statistical anomaly detection** ยังไม่ใช่ machine learning (L4 ยังไม่ได้ทำ)

| ระดับ | วิธี | เงื่อนไข | อยู่ที่ |
| --- | --- | --- | --- |
| L1 | Rule-based | ไม่มีคน **และ** กระแส ≥ 7 A | `src/engine/energy.ts` |
| L2 | z-score เทียบประวัติห้อง | มีประวัติ ≥ 5 ค่า, z > 2.5 และไม่มีคน | `src/engine/energy.ts` |
| L3 | Baseline ตามช่วงเวลา (EWMA แยกห้องและชั่วโมงของสัปดาห์) | เฉพาะ server; จับความสิ้นเปลืองที่ **ต่ำกว่า 7 A** ได้ | `server/baseline.ts` |
| L4 | ML (Isolation Forest ฯลฯ) | 🔲 ยังไม่ทำ | — |

**ตัวเลขประหยัดพลังงาน (เป็นค่าสมมติ ไม่ใช่ค่าวัดจริง)**

```
P (kW)      = กระแส × แรงดัน / 1000
kWh/เดือน   = P × (14 ชม./วัน × 22 วัน) = P × 308
ค่าไฟ (บาท) = kWh × 4.2
CO₂ (kg)    = kWh × 0.5
```

**ผลประเมินบนข้อมูลสังเคราะห์** (4 สัปดาห์, 6 ห้อง, 16,128 readings, seed 42)

| ชุดตรวจจับ | Precision | Recall | F1 |
| --- | --- | --- | --- |
| L1 | 100.0% | 53.5% | 69.7% |
| L1 + L2 | 90.1% | 66.9% | 76.8% |
| L1 + L2 + L3 | 90.5% | 74.5% | 81.7% |

> ข้อมูลที่ใช้ประเมินเป็นข้อมูล **สังเคราะห์** ไม่ใช่ข้อมูลจริงของ สจล. รายละเอียดอยู่ใน [`project/EVALUATION.md`](project/EVALUATION.md) รันซ้ำได้ด้วย `npm run evaluate`

---

## 5. API Contract

Base URL (ค่าเริ่มต้น): `http://localhost:8787` · JSON ทั้งหมด · body สูงสุด 10 KB

| Method | Path | หน้าที่ |
| --- | --- | --- |
| POST | `/api/telemetry` | รับค่าจากเซนเซอร์ คืนผลวิเคราะห์ |
| GET | `/api/rooms` | สถานะล่าสุดของทุกห้อง |
| GET | `/api/readings?roomId=&limit=` | ประวัติค่าสำหรับกราฟ (limit 1–500) |
| GET | `/api/health` | ตรวจสถานะเซิร์ฟเวอร์ |

ตัวอย่าง

```bash
curl -X POST http://localhost:8787/api/telemetry \
  -H 'Content-Type: application/json' \
  -d '{"building":"ECC Building","roomNumber":"402","current":20,"voltage":220,"motion":false}'
```

ผลลัพธ์: `status` เป็น `"Energy Waste"` พร้อม `reasons[]` (ภาษาไทย) และ `monthly` (kWh/บาท/CO₂) ถ้าข้อมูลผิดจะได้ `400` พร้อม `errors[]` และเซิร์ฟเวอร์ยังทำงานต่อ

สัญญาฉบับเต็ม: [`project/API_CONTRACT.md`](project/API_CONTRACT.md) (ห้ามเปลี่ยนโดยไม่ตกลงร่วมกันก่อน)

---

## 6. ฮาร์ดแวร์ ESP32

ไฟล์: [`esp32_watt-watch.ino`](esp32_watt-watch.ino)

| อุปกรณ์ | หน้าที่ |
| --- | --- |
| ESP32 | ควบคุมหลัก ต่อ WiFi ส่งข้อมูลเข้า Supabase |
| ตัวต้านทานปรับค่าได้ (POT, GPIO 34) | จำลองกระแสไฟ 0–20 A |
| PIR (GPIO 4) | ตรวจจับคน (ตรึงสถานะ "มีคน" ไว้ 5 วินาทีกันกระพริบ) |
| จอ OLED SSD1306 128×64 | แสดงค่าแบบ real-time |
| LED 6 ดวง | หนึ่งดวงต่อห้อง (ความสว่างตามกระแส) |
| ปุ่มเลือกห้อง / ส่งข้อมูล / สวิตช์โหลด | ควบคุมการสาธิต |

**ตรรกะแจ้งเตือน LINE ในตัวบอร์ด** (State machine: `NORMAL → PENDING_WASTE → WASTE_ALERTED`)

- ต้องไม่มีคนและกระแสเกินเกณฑ์ **ต่อเนื่อง 5 วินาที** ก่อนแจ้งเตือน
- ส่งแจ้งเตือน **ครั้งเดียวต่อเหตุการณ์** (edge-triggered)
- ต้องมีคนอยู่ต่อเนื่อง **10 วินาที** จึงเคลียร์เหตุการณ์ (กัน PIR กระพริบ)
- มี cooldown ระหว่างการแจ้งซ้ำ

ห้องที่ผูกกับบอร์ด: `ecc-402`, `ecc-403`, `it-105`, `it-204`, `ee-lab-1`, `me-301`

---

## 7. โครงสร้างโฟลเดอร์

```
.
├── README.md                    # เอกสารหลัก (ไฟล์นี้)
├── AGENTS.md                    # กติกาการทำงานของทีม backend/AI และ AI agent
├── DEPLOY.md                    # คู่มือ deploy API (Docker/Render) และตรวจหลัง deploy
├── FRONTEND_DEPLOY.md           # คู่มือเชื่อม frontend กับ backend และ deploy บน Vercel
├── FRONTEND_TEST_REPORT.md      # ผลทดสอบฝั่ง frontend
├── esp32_watt-watch.ino         # เฟิร์มแวร์ ESP32
├── index.html, assets/, 404.html, og-cover.*
│                                # ผล build ที่เสิร์ฟผ่าน GitHub Pages (ไฟล์ที่ generate แล้ว ไม่ต้องแก้ด้วยมือ)
├── dashboard.html               # หน้า dashboard แบบ single-file
├── .github/workflows/
│   ├── ci.yml                   # typecheck → lint → test → build ทุก push/PR
│   └── deploy-pages.yml         # deploy ขึ้น GitHub Pages เมื่อ push เข้า main
└── project/                     # ซอร์สโค้ดหลัก (มี package.json อยู่ที่นี่)
    ├── ARCHITECTURE.md          # สถาปัตยกรรม, milestones, Definition of Done
    ├── API_CONTRACT.md          # สัญญา API ที่ตกลงกับฝั่ง frontend
    ├── EVALUATION.md            # รายงานการประเมิน Precision/Recall/F1
    ├── Dockerfile               # image ของ API
    ├── .env.example             # ตัวอย่างตัวแปรสภาพแวดล้อม (ไม่มีค่าจริง)
    ├── src/                     # Frontend (React + TypeScript + Tailwind)
    │   ├── App.tsx              # ประกอบหน้า + จัดการ state/polling/realtime
    │   ├── components/          # Header, MetricCards, RoomGrid, EnergyChart,
    │   │                        # SimulatorForm, AutoSim, LiveLogs, SystemBeacon,
    │   │                        # SoundToggle, ThemeToggle, Toasts, ErrorBoundary
    │   ├── engine/energy.ts     # Decision Engine (shared กับ server) + เทสต์
    │   ├── data/rooms.ts        # 6 ห้องตั้งต้น และตัวคำนวณประหยัดพลังงาน
    │   ├── lib/                 # api.ts (data access), config.ts, supabase.ts
    │   └── utils/               # sound.ts (เสียงเตือน), logs.ts
    ├── server/                  # Backend (Express 5 + node:sqlite)
    │   ├── index.ts, app.ts     # จุดเริ่มและ HTTP layer
    │   ├── validate.ts, analyze.ts, baseline.ts
    │   ├── store.ts, db.ts, config.ts, errors.ts, contract.ts, notify.ts
    │   ├── mock-api.ts          # mock API ตามสัญญา
    │   └── *.test.ts            # integration/unit tests (Vitest)
    ├── scripts/                 # simulator.ts, evaluate.ts, deploy-gh-pages.js
    └── supabase/migrations/     # SQL migrations ของฐานข้อมูล Supabase
```

---

## 8. การติดตั้งและรันในเครื่อง

**ต้องมี:** Node.js **≥ 22.5** (backend ใช้ `node:sqlite` ซึ่งยังเป็น Experimental จึงมี `ExperimentalWarning` ตอนรันเทสต์ ถือเป็นเรื่องปกติ)

```bash
cd project
npm ci
```

### แบบที่ 1: Local mode (ไม่ต้องมี backend)

```bash
echo 'VITE_API_URL=' > .env.local
npm run dev
```

เปิด <http://localhost:5173> ข้อมูลทั้งหมดอยู่ในเบราว์เซอร์

### แบบที่ 2: Dashboard + Express API

เปิด 2 terminal

```bash
# Terminal 1: Backend
cd project
npm run server
```

```bash
# Terminal 2: Dashboard
cd project
echo 'VITE_API_URL=http://localhost:8787' > .env.local
npm run dev
```

เปิด <http://localhost:5173> (ต้องเป็น `localhost` ไม่ใช่ `127.0.0.1` เพราะ CORS ตรวจ origin) จากนั้นจำลองบอร์ด IoT ด้วย CLI ได้

```bash
npm run simulate -- after    # หลังเลิกเรียน: มักเกิด Energy Waste
npm run simulate -- class    # ชั่วโมงเรียน: มักปกติ
```

### แบบที่ 3: Supabase

ตั้ง `VITE_LOCAL_MODE=false`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` ใน `project/.env.local` และรัน migrations ใน `project/supabase/migrations/` ตามลำดับ

### คำสั่งที่ใช้บ่อย

| คำสั่ง | หน้าที่ |
| --- | --- |
| `npm run dev` | รัน Dashboard (Vite) |
| `npm run server` | รัน Express API |
| `npm run mock-api` | รัน mock API ตามสัญญา |
| `npm run simulate -- after\|class` | จำลองบอร์ด IoT ส่งข้อมูลเข้า API |
| `npm run evaluate` | ประเมิน Precision/Recall/F1 บนข้อมูลสังเคราะห์ |
| `npm run typecheck` | ตรวจ TypeScript |
| `npm run lint` | ESLint |
| `npm test` | Vitest |
| `npm run build` | build ลง `project/dist/` |

**Gate ก่อนถือว่างานเสร็จ** (ตรงกับ CI)

```bash
npm ci && npm run typecheck && npm run lint && npm test && npm run build
```

---

## 9. ตัวแปรสภาพแวดล้อม

ตัวอย่างอยู่ที่ [`project/.env.example`](project/.env.example) **ห้าม commit ไฟล์ `.env` และห้ามใส่ค่า secret จริงลงใน repository**

### Frontend (`VITE_*` ถูกฝังตอน build แก้แล้วต้อง build/restart ใหม่)

| ตัวแปร | ความหมาย |
| --- | --- |
| `VITE_API_URL` | URL ของ Express API · **ตั้งเป็นค่าว่าง = Local mode** · ไม่ตั้งเลยและไม่มี Supabase = ชี้ `http://localhost:8787` |
| `VITE_LOCAL_MODE` | `false` เพื่อเปิดใช้ Supabase |
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | การเชื่อมต่อ Supabase |

### Backend

| ตัวแปร | ค่าเริ่มต้น | ความหมาย |
| --- | --- | --- |
| `PORT` | `8787` | พอร์ต |
| `DB_FILE` | `server/data/k-ses.db` | ที่เก็บ SQLite (`:memory:` สำหรับเทสต์) |
| `CORS_ORIGINS` | ว่าง | allow-list คั่นด้วยจุลภาค (ว่าง = ยอมทุก origin เฉพาะตอนพัฒนา) |
| `MAX_BODY_BYTES` | `10000` | ขีดจำกัด body |
| `HISTORY_WINDOW` | `20` | จำนวนค่าล่าสุดที่ใช้คำนวณ z-score |
| `READINGS_MAX_LIMIT` | `500` | จำนวน readings สูงสุดต่อคำขอ |
| `BASELINE_ALPHA`, `BASELINE_K`, `BASELINE_MIN_SAMPLES`, `BASELINE_SD_FLOOR` | `0.3`, `6`, `5`, `0.05` | พารามิเตอร์ของ L3 |
| `LINE_CHANNEL_ACCESS_TOKEN` | ว่าง | โทเคน LINE Messaging API (ว่าง = ปิดการแจ้งเตือน) |
| `LINE_TO_USER_OR_GROUP` | ว่าง | ผู้รับ (ว่าง = broadcast ถึงผู้ติดตามทั้งหมด) |
| `LINE_COOLDOWN_MS` | `300000` | เวลาห่างระหว่างการแจ้งซ้ำต่อห้อง (5 นาที) |

---

## 10. Deploy และ CI

### Deploy

| ส่วน | วิธี | เอกสาร |
| --- | --- | --- |
| Dashboard | GitHub Pages อัตโนมัติเมื่อ push เข้า `main` (หรือ Vercel/Netlify) | [`FRONTEND_DEPLOY.md`](FRONTEND_DEPLOY.md) |
| API | Docker (`project/Dockerfile`) บน Render / Railway / Fly.io / VPS | [`DEPLOY.md`](DEPLOY.md) |

ลำดับที่ถูกต้อง: deploy **API** ก่อน → build **dashboard** โดยกำหนด `VITE_API_URL` → ตั้ง `CORS_ORIGINS` ของ API เป็น origin ของ dashboard แล้ว redeploy API (ถ้าเว็บเป็น HTTPS API ต้องเป็น HTTPS ด้วย)

### CI (GitHub Actions)

- `ci.yml`: ทุก push/PR รัน `npm ci` → typecheck → lint → test → build บน Node 22
- `deploy-pages.yml`: เมื่อ push เข้า `main` ผ่านขั้นตอนข้างต้นแล้ว deploy `project/dist` ขึ้น GitHub Pages (ตอนนี้ build เป็น Local mode เพราะ `VITE_API_URL` เป็นค่าว่าง)

---

## 11. ข้อจำกัดและข้อควรระวัง

**ข้อจำกัดของระบบ**

- เซนเซอร์เป็นการ **จำลอง** (POT แทนเซนเซอร์กระแสจริง) ตัวเลขค่าไฟ/คาร์บอน/ชั่วโมงว่างเป็น **ข้อสมมติ** ไม่ใช่ค่าวัดจริงของ สจล.
- ข้อมูลที่ใช้ประเมินเป็นข้อมูลสังเคราะห์ ถ้าไม่มี L4 ห้ามเรียกระบบว่า machine learning
- เกณฑ์ 7 A เป็นค่าตั้งต้น ควรปรับตามขนาดห้องและอุปกรณ์จริง
- ระบบ **รายงานเท่านั้น ไม่ควบคุมอุปกรณ์** (ไม่มี endpoint สั่งตัดไฟ)
- Express API ใช้ polling ทุก 2 วินาที จึงช้าได้ประมาณ 2 วินาที
- API บน Render free tier: SQLite หายเมื่อ restart และมี cold start ~1 นาที (Dashboard จะขึ้น `OFFLINE` ชั่วคราว)

**ข้อควรระวังด้านความปลอดภัย (ต้องจัดการ)**

- ต้องย้าย secret (รหัสผ่านและโทเคนของบริการภายนอก) ออกจากซอร์สโค้ดทั้งหมด แล้วอ่านจากไฟล์หรือตัวแปรสภาพแวดล้อมที่ไม่ถูก commit แทน (เช่น `.env`) และต้อง **เพิกถอน (revoke) ค่าเดิมที่เคยอยู่ใน git แล้วออกใหม่** เพราะการลบออกจากไฟล์ไม่ลบออกจากประวัติ git รายละเอียดว่าอยู่ตรงไหนให้ทีมตรวจและคุยกันภายใน ไม่ระบุในเอกสารสาธารณะ
- Migration `20261029093000_tighten_rls_anon_read_only.sql` จำกัดสิทธิ์ `anon` เป็นอ่านอย่างเดียว แต่เฟิร์มแวร์ ESP32 เขียนตาราง `rooms` ผ่าน anon key ต้องตรวจว่านโยบาย RLS จริงบน Supabase ตรงกับที่ตั้งใจ (เขียนได้เฉพาะที่จำเป็น)

**ความไม่สอดคล้องของเอกสารเดิม**

`project/ARCHITECTURE.md` และ `DEPLOY.md` อธิบายสถาปัตยกรรมแบบ Express + SQLite เป็นหลัก ส่วน Supabase, ESP32 และ LINE ถูกเพิ่มเข้ามาภายหลังและยังไม่ได้ปรับเอกสารเหล่านั้น README ฉบับนี้สรุปสถานะตามโค้ดล่าสุด

---

## 12. เอกสารอื่นในโปรเจกต์

| ไฟล์ | เนื้อหา |
| --- | --- |
| [`project/ARCHITECTURE.md`](project/ARCHITECTURE.md) | สถาปัตยกรรมละเอียด, milestones M0–M5, Definition of Done |
| [`project/API_CONTRACT.md`](project/API_CONTRACT.md) | สัญญา API (ห้ามแก้โดยไม่ตกลงกัน) |
| [`project/EVALUATION.md`](project/EVALUATION.md) | รายงานประเมินผลการตรวจจับ |
| [`AGENTS.md`](AGENTS.md) | กติกาการทำงาน ขอบเขตงาน และข้อกำหนดด้านความปลอดภัย (OWASP) |
| [`DEPLOY.md`](DEPLOY.md) | คู่มือ deploy API และขั้นตอนตรวจหลัง deploy |
| [`FRONTEND_DEPLOY.md`](FRONTEND_DEPLOY.md) | คู่มือเชื่อม/deploy ฝั่ง Dashboard |
| [`FRONTEND_TEST_REPORT.md`](FRONTEND_TEST_REPORT.md) | ผลทดสอบฝั่ง Dashboard |

### การทำงานร่วมกับ repository ต้นฉบับ

```bash
git remote -v                 # origin = fork ของเรา, upstream = KIDO-SHUSIO/KMITL-SMART-GRID
git fetch upstream            # ดึงการเปลี่ยนแปลงล่าสุดจากต้นฉบับ
git merge upstream/main       # รวมเข้ามา (ทำบน branch ไม่ใช่ main โดยตรง)
```
