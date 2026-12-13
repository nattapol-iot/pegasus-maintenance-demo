# Workflow Documentation — PEGASUS Maintenance

> แผนผัง Mermaid ชุดเดียวกับหน้า **Demo Center → แผนผัง Workflow** (สร้างจาก `src/pages/insights/workflows.ts`)

## ภาพรวมทั้งระบบ (End-to-end overview)

ทุกโมดูลใช้ข้อมูลชุดเดียวกัน: เครื่องจักร ใบงาน อะไหล่ งบ ทักษะ เอกสาร

```mermaid
flowchart LR
  DC["Daily Check ก่อนผลิต"] -->|NG| F["Finding"]
  QR["แจ้งซ่อมผ่าน QR"] --> WR["Work Request"]
  F -->|Triage| WR
  WR -->|Triage / ตรวจซ้ำ| WO["Work Order"]
  PM["แผน PM"] --> OCC["PM Occurrence"] -->|ออกใบงาน| WO
  WO --> PLAN["Weekly Planning<br/>ทักษะ / ภาระงาน / ช่วงผลิต"]
  PLAN --> EXE["My Work: ทำงาน / Log / Checklist"]
  EXE -->|ขออะไหล่| SP["Spare Parts: จอง → เบิก → คืน"]
  SP -->|ขาด| PR["PR → อนุมัติ → PO → รับของ"]
  PR --> BG["Budget: Reserved → Commitment → Actual"]
  EXE -->|ข้ามกะ| HO["Shift Handover (ใบงานเดิม)"]
  HO --> EXE
  EXE --> VER["Verify → Close"]
  VER -->|เสียซ้ำ| PB["Problem / RCA"]
  PB --> KZ["Kaizen"]
  KZ -->|Verified| STD["SOP / PM V2 (Draft → Review → Publish)"]
  STD --> PM
  KZ --> TR["Training / OJT"] --> AS["Assessment → ยืนยันระดับทักษะ"]
  AS --> PLAN
```

หน้าที่เกี่ยวข้อง: `/dashboard`, `/work-orders`

## สถานะใบงาน (Work Order) (Work order states)

สถานะใบงานแยกจากสถานะเครื่อง สถานะความพร้อม และความครบของต้นทุน

```mermaid
stateDiagram-v2
  [*] --> New: Triage / สร้างเอง / PM / Finding
  New --> Assigned: มอบหมาย (ตรวจทักษะ ใบรับรอง ภาระงาน)
  Assigned --> InProgress: ช่างรับงาน + เริ่ม
  InProgress --> OnHold: พัก (รออะไหล่ / อนุมัติ / ช่วงผลิต / ผู้รับเหมา)
  OnHold --> InProgress: ทำต่อ
  InProgress --> PendingVerification: ส่งตรวจรับ
  PendingVerification --> Returned: ส่งกลับแก้ไข (ต้องมีเหตุผล)
  Returned --> InProgress
  PendingVerification --> Verified: ตรวจรับ (+ เครื่องกลับมาใช้งาน → ปิด Downtime)
  Verified --> Closed: ปิดงาน (ต้นทุนไม่ Unknown, ไม่มีอะไหล่ค้างจอง)
  Closed --> InProgress: เปิดซ้ำ (เหตุผล, ประวัติเดิมคงอยู่)
  New --> Cancelled: ยกเลิก (ปล่อยของจอง, เก็บรายการเคลื่อนไหว)
  Assigned --> Cancelled
  OnHold --> Cancelled
```

หน้าที่เกี่ยวข้อง: `/work-orders`

## Daily Check ก่อนผลิต (Pre-production Daily Check)

สร้างจากแผนผลิตเท่านั้น ปุ่มในระบบเพียงบันทึกผล ไม่สั่งเดินเครื่องหรือข้าม Interlock

```mermaid
flowchart TD
  P["แผนผลิตต่อกะ (Confirmed / Tentative / No Production / Exempt / Unknown)"] -->|Confirmed| C["Daily Check 1 ใบ ต่อ เครื่อง + กะ + Policy + รอบ"]
  P -->|Unknown| ATT["Attention บน Board (ไม่สร้างใบ, ไม่ถือว่าผ่าน)"]
  C --> D{"ตรวจครบทุกข้อบังคับ?"}
  D -->|ไม่ครบ| DR["บันทึก Draft ได้ ส่งไม่ได้"]
  D -->|ครบ| S["Submit → Timeliness: On Time / Late / Missed (ไม่เขียนทับ)"]
  S -->|OK ทั้งหมด| R["Readiness Review → Recorded Ready"]
  S -->|NG| FD["Finding"] --> TG{"Triage"}
  TG -->|สร้าง WR| WR["Work Request → Work Order → ซ่อม"]
  TG -->|ผูกใบงานเดิม| WO["Work Order เดิม"]
  TG -->|เฝ้าระวัง| MON["Monitor + มาตรการชั่วคราว"]
  WR --> RC["Recheck (บันทึกใหม่ ไม่แก้ผล NG เดิม)"]
  WO --> RC
  RC -->|OK| R
  FD -->|Critical NG ยังเปิด| HOLD["Hold / Restricted — ห้าม Ready"]
```

หน้าที่เกี่ยวข้อง: `/production/shift-readiness`, `/production/plan`

## อะไหล่และงบประมาณ (Spare parts & budget)

Reserve ลด Available ไม่ลด On-hand · Issue ลด On-hand และคิดต้นทุนเข้าใบงาน · Return กลับต้นทุนไม่เกินที่เบิกสุทธิ

```mermaid
flowchart LR
  REQ["ขออะไหล่จากใบงาน"] --> RES["Reserve: Available ↓ (On-hand เท่าเดิม)"]
  RES --> ISS["Issue: On-hand ↓, Reserved ↓, ต้นทุนใบงาน ↑"]
  ISS --> RET["Return สภาพดี: On-hand ↑, ต้นทุนใบงาน ↓ (≤ เบิกสุทธิ)"]
  ISS --> DEF["คืนของเสีย: Quarantine / Repair pending (ไม่นับ Available)"]
  RES --> REL["Release: Available ↑"]
  REQ -->|ไม่พอ| PR["Purchase Request"] --> AP{"อนุมัติ (เกินงบ → ผู้จัดการ)"}
  AP -->|อนุมัติ| PO["PO: Reserved → Commitment"]
  PO --> RCV["รับของบางส่วน/ครบ: Commitment → Actual"]
  RCV --> ST["เข้าคลัง (งบเติมคลัง แยกจากต้นทุนการใช้)"]
  subgraph BUD["สูตรงบ"]
    F1["Available = Approved − Actual − Commitment − Reserved"]
    F2["Forecast = Actual + Commitment + Remaining Estimate"]
  end
```

หน้าที่เกี่ยวข้อง: `/spares`, `/budget`

## Problem / RCA และ Kaizen (Problem / RCA to Kaizen)

Kaizen ที่ Verified สร้างร่าง SOP/PM V2 ที่ต้อง Review/Publish งานที่ออกไปแล้วยังใช้ V1

```mermaid
flowchart LR
  WO1["หลายใบงาน"] --> PB["Problem"]
  PB --> TM["มาตรการชั่วคราว (จำกัดการใช้เครื่อง)"]
  PB --> RCA["หาสาเหตุ → Confirmed cause"]
  RCA --> FIX["Permanent Fix WO"] --> MON["Monitoring"] --> CLS["ปิด Problem (ครบเงื่อนไข)"]
  PB --> KZ["Kaizen Draft"] --> RV{"Review / อนุมัติงบ"}
  RV --> TRI["Trial + วัดผล"] --> VF{"Verify (ไม่ใช่เจ้าของ)"}
  VF -->|ผ่าน| VD["Verified: Savings ที่ยืนยัน"]
  VD --> V2["Draft SOP/PM V2"] --> PUB["Review → Publish (วันมีผล)"]
  VD --> OJT["Training / OJT (ไม่เพิ่มระดับทักษะเอง)"]
  PUB --> STD["Standardized → Close"]
```

หน้าที่เกี่ยวข้อง: `/problems`, `/kaizen`

## ทักษะและการประเมิน (Skills & assessment)

ระดับทักษะเปลี่ยนได้ทางเดียว: แบบประเมินที่ผู้ประเมินยืนยัน

```mermaid
stateDiagram-v2
  [*] --> Draft: หัวหน้า/ช่างสร้างแบบประเมิน + หลักฐาน
  Draft --> Submitted: ส่ง
  Submitted --> Confirmed: ผู้ประเมินยืนยัน (ไม่ใช่ตัวเอง)
  Submitted --> Returned: ส่งกลับ (เหตุผล)
  Returned --> Submitted: แก้แล้วส่งใหม่
  Confirmed --> [*]: ระดับใหม่ + ประวัติ + วันทบทวน +12 เดือน
  note right of Draft
    การอบรมเสร็จ / ปิด Kaizen / ปิดใบงาน
    ไม่เปลี่ยนระดับทักษะ
  end note
```

หน้าที่เกี่ยวข้อง: `/skills`

## PM: วางแผนถึงทำจริง (PM: plan to completion)

Original Due ไม่เปลี่ยน · Defer เก็บประวัติแยก · Forecast ไม่ใช่ Actual/Commitment

```mermaid
flowchart LR
  PL["PM Plan: เวลา / มิเตอร์ / ทั้งสอง"] -->|Preview รอบถัดไป| GEN["สร้าง Occurrence (ไม่ซ้ำ)"]
  GEN --> FC["Forecast (ชั่วโมง/วัสดุ ประมาณการ)"]
  FC --> SCH["Scheduled (วัน/กะ)"]
  SCH --> ISS["ออกใบงาน PM (ผูก Checklist ฉบับที่มีผล)"]
  ISS --> DO["ทำ Checklist: Pass/Fail/ค่า+หน่วย/รูป"]
  DO -->|ผิดปกติ| CO["ใบงาน Corrective (สร้างครั้งเดียว)"]
  DO --> DONE["Completed → วัด On-time จาก Original Due + Grace"]
  SCH -->|Defer + เหตุผล| SCH
```

หน้าที่เกี่ยวข้อง: `/pm`

## ผู้รับผิดชอบตามบทบาท

| บทบาท | หน้าที่หลักใน Demo | หน้าแรก |
|---|---|---|
| Operator / ฝ่ายผลิต | แจ้งซ่อมผ่าน QR, ทำ Daily Check ก่อนผลิต, ตรวจซ้ำ | `/production/checks` |
| หัวหน้าฝ่ายผลิต (Prod Lead) | วางแผนผลิตต่อกะ, Triage Finding, บันทึกความพร้อมเครื่อง | `/production/shift-readiness` |
| ช่างซ่อมบำรุง | รับงาน ทำงาน บันทึก Work Log/Checklist, ขออะไหล่, ส่งมอบกะ, ส่งตรวจรับ | `/my-work` |
| หัวหน้างาน / Planner | Triage, จัดลำดับ, มอบหมาย/จัดแผน, ตรวจรับ/ปิดงาน, RCA, PM, Kaizen | `/dashboard` |
| คลังอะไหล่ (Store) | เบิก/คืน/รับ/นับ/ปรับสต็อก, Quarantine, ส่งซ่อม, PO รับของ | `/spares` |
| ผู้จัดการ / Finance Reviewer | อนุมัติ/ส่งกลับ/ไม่อนุมัติ, ปรับ/โอนงบ, ยืนยันผล Kaizen | `/approvals` |
| ผู้ประเมินทักษะ / Admin | ยืนยันผลประเมินทักษะ, ทบทวน/เผยแพร่เอกสาร, ตั้งค่าสมมติฐาน | `/skills` |

## กฎตรวจสอบ (Validation) ที่บังคับในคำสั่ง
- ปฏิเสธ / ส่งกลับ / เลื่อน / ยกเลิก / เปิดซ้ำ ต้องมีเหตุผลเสมอ
- มอบหมายงาน: ตรวจวันลา, ภาระงานต่อกะ (ชั่วโมงสุทธิ), ทักษะขั้นต่ำ, ใบรับรองที่ยังไม่หมดอายุ — Error บล็อก, Warning แจ้งเตือน; Duration ≠ Labor hours (= Duration × จำนวนช่าง)
- ปิดใบงาน: ต้องตรวจรับแล้ว ต้นทุนไม่เป็น Unknown และไม่มีอะไหล่ค้างจอง
- คืนอะไหล่ได้ไม่เกินจำนวนเบิกสุทธิของรายการเบิกนั้น
- Daily Check: ส่งไม่ได้ถ้าข้อบังคับไม่ครบ, NA ต้องมีเหตุผลและอนุญาตเฉพาะข้อที่กำหนด, Critical NG ห้ามบันทึก Ready
- ระดับทักษะเปลี่ยนได้เฉพาะผ่านการยืนยันของผู้ประเมิน (ผู้ประเมินยืนยันของตนเองไม่ได้)
- ผู้จัดทำเอกสารทบทวนฉบับของตนเองไม่ได้; ฉบับที่เผยแพร่แล้วแก้ไม่ได้ ต้องสร้างฉบับใหม่
- ผู้รับผิดชอบ Kaizen ยืนยันผล Kaizen ของตนเองไม่ได้
- กดซ้ำ (double submit) ไม่สร้างรายการซ้ำ; การสร้างจากแหล่งเดียวกัน (PM fail → Corrective, Finding → WR, Kaizen → Draft V2) เป็น Idempotent

## ผลกระทบข้ามโมดูล (Shared-state rules)
1. สถานะเครื่อง, สถานะใบงาน, ความพร้อม/Hold, สถานะปัญหา และความครบของต้นทุน แยกกัน
2. Downtime หนึ่งเหตุการณ์ผูกได้หลายใบงาน — นับเวลาครั้งเดียว
3. ส่งมอบข้ามกะไม่สร้างใบงาน/Downtime ใหม่ และไม่รีเซ็ตอายุงาน
4. PM ผิดปกติ → ใบงาน Corrective (ครั้งเดียวต่อข้อ)
5. Reserve ลด Available ไม่ลด On-hand · Issue ลด On-hand + ยอดจอง และเพิ่มต้นทุนใบงาน · Return กลับต้นทุนไม่เกินที่เบิกสุทธิ
6. ของเสีย/รอซ่อม/Quarantine ไม่นับเป็น Available
7. ซื้อเติมคลังกับต้นทุนการใช้ในงานซ่อมไม่นับซ้ำ
8. Available = Approved − Actual − Commitment − Reserved · Forecast = Actual + Commitment + Remaining Estimate
9. Reserved → Commitment → Actual เป็นยอดเดียวกันที่ย้ายขั้น
10. ข้อมูลต้นทุนไม่พร้อม → Unknown (ไม่ใช่ 0) และบล็อกการอนุมัติที่ต้องใช้ตัวเลข
11. Kaizen ที่ Verified สร้างร่าง PM/SOP V2 ที่ต้อง Review/Publish — งานที่ออกแล้วยังใช้ V1
12. ยกเลิก/เปิดซ้ำ เก็บประวัติ; ยกเลิกปล่อยของจองแต่เก็บรายการเคลื่อนไหวคลัง
13. Daily Check สร้างจากแผนผลิตเท่านั้น (Asset + ShiftInstance + Policy + Cycle ไม่ซ้ำ), Late/Missed ไม่ถูกเขียนทับ, Recheck เป็นบันทึกใหม่และไม่เพิ่ม Coverage
14. PM Forecast ไม่ใช่ Actual หรือ Commitment
