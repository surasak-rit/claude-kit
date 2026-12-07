# แผนการดำเนินงานการบริหารจัดการข้อมูลองค์กรด้วย OpenMetadata

> **สถานะ:** ร่างฉบับที่ 1 (ธันวาคม 2569) · **ระยะเวลาแผน:** มกราคม – ธันวาคม 2570 (12 เดือน)
> **อ้างอิงข้อมูลตั้งต้น:** ชีต *Data Inventory* (Data Pipeline, Data Lake, MU Analytic, MU Data Platform) และชีต *Data Governance DGSI* (Data Governance Implement Plan ตามกรอบ DAMA-DMBOK)

---

## 1. บทสรุปผู้บริหาร

องค์กรมีงานด้านข้อมูลที่เดินหน้าไปแล้วหลายส่วน ได้แก่ Data Pipeline, Data Lake, MU Analytic และ MU Data Platform แต่ **metadata ยังกระจายอยู่ในสเปรดชีต** คุณภาพข้อมูลยังไม่ถูกวัดอย่างเป็นระบบ และหลายองค์ความรู้ตาม DAMA-DMBOK ยังไม่มีเครื่องมือรองรับ (Metadata, Data Governance, Data Architecture, Data Quality)

แผนนี้เสนอให้ใช้ **OpenMetadata** (โอเพนซอร์ส) เป็น **ศูนย์กลาง metadata ขององค์กร** โดยทำหน้าที่เป็น
1. **Online Data Catalog** — ค้นหา/ทำความเข้าใจชุดข้อมูลได้ในที่เดียว
2. **Business Glossary & Classification** — นิยามคำศัพท์ทางธุรกิจ และจัดชั้นความลับ/ข้อมูลส่วนบุคคล (PDPA)
3. **Data Quality & Observability** — ทดสอบคุณภาพข้อมูลอัตโนมัติและแจ้งเตือน
4. **Data Lineage** — เห็นเส้นทางข้อมูลจากระบบต้นทาง → Data Lake → รายงาน/แดชบอร์ด
5. **Governance Workflow** — กำหนดเจ้าของ ผู้ดูแล การขออนุมัติ และวัดผลด้วย Data Insights

ดำเนินการ 5 ระยะใน 12 เดือน เริ่มจาก **โดเมน Education (SmartEdu)** เป็นโครงการนำร่อง เพราะมีชุดข้อมูลมากที่สุดและ pipeline รายวันพร้อมแล้ว จากนั้นจึงขยายไปยัง Finance, Research, HR และโดเมนอื่น

**เป้าหมายสิ้นปี 2570:** ชุดข้อมูลใน Data Lake มีเจ้าของและคำอธิบายครบ ≥ 90% · ชุดข้อมูล Tier 1–2 มี data quality test ≥ 80% · ทุกคอลัมน์ที่เป็นข้อมูลส่วนบุคคลถูกติดแท็ก PII 100%

---

## 2. สถานะปัจจุบัน (As-Is)

### 2.1 ภาพรวมทรัพย์สินข้อมูล (จาก Data Inventory)

| ชีต | จำนวนรายการ (โดยประมาณ) | ลักษณะ | ระบบต้นทางหลัก |
|---|---|---|---|
| Data Pipeline | ~674 ชุดข้อมูล | ตารางที่ดึงจากระบบงาน (Master / Reference / Transaction) | SmartEdu (หลายโมดูล), ERP, GR (ระบบการศึกษาระดับส่วนงาน), MOU |
| Data Lake | ~252 ตาราง | ตาราง/วิวใน Data Lake แยก schema `edu`, `dbo`, `account`, `dim` | SmartEdu, ERP |
| MU Analytic | 55 รายงาน | รายงาน/ตัวชี้วัด 7 โดเมน (Education 30, HR 7, Research 5, Training 5, Finance 4, Risk 3, Admin 1) | ERP, SciVal, กองบริหารงานวิจัย ฯลฯ |
| MU Data Platform | 36 ชุดข้อมูล | ชุดข้อมูลเผยแพร่ 10 โดเมน (Student, Curriculum, Research, Admission ฯลฯ) | SmartEdu, MUREX |

ความคืบหน้า pipeline ตาม Pivot Table 1: โดเมน Education 82 ชุด (Master 10 / Reference 10 / Transaction 62) และ Financial 5 ชุด

### 2.2 ช่องว่างตามกรอบ DAMA-DMBOK (จาก Data Governance DGSI)

| องค์ความรู้ (Knowledge Area) | ครอบคลุมแล้วโดย | ช่องว่าง | บทบาทของ OpenMetadata |
|---|---|---|---|
| Data Integration & Interoperability | Data Pipeline | — | ดึง lineage จาก pipeline |
| Data Storage & Operations | Data Pipeline | — | Usage / profiler ติดตามการใช้งาน |
| Data Modeling & Design | Data Pipeline | ยังไม่มีเอกสาร schema กลาง | Schema catalog, ER/คำอธิบายคอลัมน์ |
| Data Security | Data Provider Gateway, MU Data Portability | ยังไม่มีการจัดชั้นข้อมูล | **Classification / PII tags, Policies** |
| Data Architecture | ❌ | ไม่มีภาพสถาปัตยกรรมข้อมูล | **Domains, Data Products, Lineage** |
| Metadata | Online Data Catalog (แผน) | ยังเป็นสเปรดชีต | **แกนหลักของ OpenMetadata** |
| Data Quality | Data Management Tools (แผน) | ยังไม่วัดผล | **Profiler + Test Suites + Alerts** |
| Data Governance | ❌ | ยังไม่มีบทบาท/กระบวนการบนเครื่องมือ | **Owners, Teams, Roles, Tasks, Data Insights** |
| Documents & Contents | ❌ | — | (นอกขอบเขต — ลิงก์เอกสารผ่าน custom property) |
| Reference & Master Data | Data Management Tools (แผน) | ยังไม่ระบุ golden source | Tag `DatasetType.Master/Reference` + Glossary |
| Data Warehousing / BI | Data Pipeline, MU Analytic | ไม่รู้ว่ารายงานใช้ตารางใด | **Dashboard connectors + lineage** |
| Data Analytic & Big Data | ❌ | — | (ระยะถัดไป) |

### 2.3 ปัญหาที่พบในข้อมูลตั้งต้น
- คอลัมน์ **Retention** ว่างเกือบทั้งหมด → ยังไม่มีนโยบายการเก็บรักษาข้อมูล
- ชื่อระบบต้นทางสะกดไม่สม่ำเสมอ (เช่น "ระบบ SmartEdu" กับ "ระบบหลักสูตร (SmartEdu)", "ภาอังกฤษ")
- เจ้าของข้อมูลระบุเป็นระดับกอง แต่ยังไม่ระบุ **ผู้ดูแลข้อมูล (Data Steward) รายบุคคล**
- MU Analytic / MU Data Platform ยังไม่มีชื่อตารางต้นทาง → ตรวจย้อนกลับ (lineage) ไม่ได้
- ระบบ ERP จะเปลี่ยนเป็น SAP S/4HANA (ประมาณตุลาคม 2570) → metadata ฝั่ง Finance ต้องรองรับการย้ายระบบ

---

## 3. เป้าหมาย ขอบเขต และตัวชี้วัด

### 3.1 วัตถุประสงค์
1. มี **แหล่งเดียว (single source of truth)** สำหรับ metadata ทั้งเชิงเทคนิคและเชิงธุรกิจ
2. ทุกชุดข้อมูลสำคัญมี **เจ้าของ ผู้ดูแล คำอธิบาย ชั้นความลับ และนโยบายการเก็บรักษา**
3. **วัดและติดตามคุณภาพข้อมูล** อัตโนมัติ พร้อมกระบวนการแก้ไขเมื่อพบปัญหา
4. ปฏิบัติตาม **PDPA** ได้ โดยรู้ว่าข้อมูลส่วนบุคคลอยู่ที่ใดและไหลไปที่ใด
5. ผู้ใช้ข้อมูล **ค้นหาและขอใช้ข้อมูลได้ด้วยตนเอง (self-service)**

### 3.2 ขอบเขต
| อยู่ในขอบเขต | นอกขอบเขต (ระยะนี้) |
|---|---|
| Data Lake ทุก schema, ฐานข้อมูลต้นทาง SmartEdu/ERP/MUREX (เฉพาะ metadata), pipeline (Airflow/SSIS/สคริปต์), BI (MU Analytic), ชุดข้อมูลเผยแพร่ (MU Data Platform) | การย้ายหรือแก้ไขตัวข้อมูลจริง, Document management, Big Data/ML platform, ข้อมูลระดับส่วนงานย่อยที่ไม่ผ่าน Data Lake |

### 3.3 ตัวชี้วัดความสำเร็จ (KPI)

| KPI | วิธีวัดใน OpenMetadata | Q1 | Q2 | Q3 | Q4 |
|---|---|---|---|---|---|
| % ตารางที่มีเจ้าของ (Owner) | Data Insights → Ownership | 30% | 60% | 80% | ≥ 90% |
| % ตารางที่มีคำอธิบาย | Data Insights → Description coverage | 20% | 50% | 75% | ≥ 90% |
| % คอลัมน์ PII ที่ติดแท็ก | Classification report + การสุ่มตรวจ | — | 70% | 90% | 100% |
| % ตาราง Tier 1–2 ที่มี DQ test | Data Quality dashboard | — | 30% | 60% | ≥ 80% |
| อัตราผ่าน DQ test (Tier 1) | Test case results | — | ≥ 90% | ≥ 95% | ≥ 98% |
| คำศัพท์ใน Glossary ที่อนุมัติแล้ว | Glossary (status = Approved) | 30 | 80 | 150 | ≥ 200 |
| ผู้ใช้งานรายเดือน (MAU) | Data Insights → Active users | 20 | 60 | 120 | ≥ 200 |
| % รายงาน MU Analytic ที่มี lineage ถึงตารางต้นทาง | Lineage | — | 30% | 60% | ≥ 80% |

---

## 4. โครงสร้างธรรมาภิบาลข้อมูลและการแมปบทบาทใน OpenMetadata

### 4.1 บทบาท

| บทบาทองค์กร | หน้าที่ | การตั้งค่าใน OpenMetadata |
|---|---|---|
| **คณะกรรมการธรรมาภิบาลข้อมูล** (Data Governance Committee) | อนุมัตินโยบาย ชั้นความลับ Tier และคำศัพท์กลาง | Team `DG-Committee` · Role `GovernanceReviewer` · เป็น Reviewer ของ Glossary กลาง |
| **สำนักงานธรรมาภิบาลข้อมูล** (Data Governance Office: DGSI) | ดูแลแพลตฟอร์ม มาตรฐาน และวัดผล KPI | Team `DGO` · Role `DataSteward` + ผู้ดูแลระบบ (Admin) 2 คน |
| **เจ้าของข้อมูล** (Data Owner) — ระดับกอง เช่น กองบริหารการศึกษา กองคลัง กองบริหารงานวิจัย | รับผิดชอบความถูกต้องและอนุมัติการเข้าถึง | Team ตามกอง (เช่น `EDU-Admin`, `Finance`) ตั้งเป็น **Owner** ของ Domain/ตาราง |
| **ผู้ดูแลข้อมูล** (Data Steward) — ตัวแทนกองละ 1–2 คน | เขียนคำอธิบาย ติดแท็ก ตอบคำถาม และตรวจผล DQ | Role `DataSteward` (แก้ไข description/tags/glossary ในโดเมนตน) ได้รับ Task |
| **ผู้ดูแลระบบข้อมูล** (Data Custodian) — ทีม IT/Data Engineer | ดูแล connector, ingestion, pipeline และแก้ไข DQ เชิงเทคนิค | Team `Data-Engineering` · Role `DataEngineer` (จัดการ ingestion/test suite) |
| **ผู้ใช้ข้อมูล** (Data Consumer) | ค้นหา ใช้ และร้องขอข้อมูล | Role `DataConsumer` (ค่าเริ่มต้น: อ่าน, แสดงความเห็น, ขอแก้ไขคำอธิบาย) |
| **เจ้าหน้าที่คุ้มครองข้อมูลส่วนบุคคล** (DPO / ศูนย์อำนวยการด้านข้อมูลส่วนบุคคล) | ตรวจสอบการจัดชั้น PII | Reviewer ของ Classification `PII` และ `DataSensitivity` |

### 4.2 นโยบายการเข้าถึง (Policies) ที่ต้องสร้าง
- **ViewAll** — ทุกคนอ่าน metadata ได้ (ไม่ใช่ตัวข้อมูล) ยกเว้น Sample Data ของตารางที่ติดแท็ก `PII.Sensitive` หรือ `DataSensitivity.Restricted`
- **DomainEdit** — Steward แก้ไข metadata ได้เฉพาะ asset ใน Domain ของตน (เงื่อนไข `hasDomain()`)
- **OwnerEdit** — Owner แก้ไขทุกอย่างใน asset ที่ตนเป็นเจ้าของ
- **DenySampleDataForPII** — ปิดการแสดง sample data/profiler sample ของคอลัมน์ PII
- **IngestionAdmin** — เฉพาะ Data Engineering/DGO จัดการ connector และ secret

---

## 5. สถาปัตยกรรมของ OpenMetadata

```mermaid
flowchart LR
  subgraph SRC[ระบบต้นทาง]
    SE[(SmartEdu DB)]
    ERP[(ERP / SAP S/4HANA)]
    MX[(MUREX)]
    GR[(ระบบ GR ส่วนงาน)]
  end
  subgraph PLT[MU Data Platform]
    PL[Data Pipeline<br/>Airflow / SSIS / Scripts]
    DL[(Data Lake<br/>schema edu, dbo, account, dim)]
    GW[Data Provider Gateway / API]
  end
  subgraph BI[การใช้งาน]
    AN[MU Analytic<br/>Dashboards]
    PO[MU Data Portability /<br/>ชุดข้อมูลเผยแพร่]
  end
  subgraph OM[OpenMetadata]
    UI[Web UI + Search]
    SRV[OpenMetadata Server API]
    ING[Ingestion Framework<br/>Airflow ภายใน]
    DB[(MySQL / PostgreSQL)]
    ES[(OpenSearch)]
  end
  SE --> PL --> DL --> AN
  ERP --> PL
  MX --> PL
  GR --> PL
  DL --> GW --> PO
  ING -. metadata, profiler, lineage .-> SE & ERP & MX & DL & PL & AN
  ING --> SRV --> DB
  SRV --> ES
  UI --> SRV
  SSO[SSO: Azure AD / Google Workspace] --> UI
```

### 5.1 องค์ประกอบและขนาดที่แนะนำ

| องค์ประกอบ | สภาพแวดล้อมทดสอบ (Dev/PoC) | สภาพแวดล้อมใช้งานจริง (Prod) |
|---|---|---|
| OpenMetadata Server | Docker Compose, 4 vCPU / 16 GB | Kubernetes (Helm chart) 2 replicas, 4 vCPU / 8 GB ต่อ pod |
| Metadata DB | MySQL ใน compose | MySQL 8 หรือ PostgreSQL แบบ managed/HA + สำรองรายวัน |
| Search | OpenSearch 1 node | OpenSearch 3 nodes, 8 GB heap |
| Ingestion (Airflow) | ใน compose | Airflow แยก (หรือใช้ Airflow เดิมของ Data Pipeline) พร้อม worker 2+ |
| การยืนยันตัวตน | Basic auth | SSO (Azure AD / Google Workspace ตามที่องค์กรใช้) + กลุ่มผู้ใช้จากไดเรกทอรี |
| เครือข่าย | — | อยู่ในเครือข่ายภายใน เข้าถึง DB ต้นทางด้วยบัญชี **read-only** ผ่าน secret manager |

**หลักการด้านความปลอดภัย:** connector ใช้บัญชีอ่านอย่างเดียวที่เห็นเฉพาะ metadata/สถิติ · ปิด sample data เป็นค่าเริ่มต้นสำหรับ schema ที่มีข้อมูลบุคคล · เก็บ credential ใน secret manager ไม่ใช่ในไฟล์ YAML · บันทึก audit log

### 5.2 Connector ที่ต้องเปิดใช้
| แหล่ง | ประเภท Connector | งาน ingestion |
|---|---|---|
| Data Lake | Database (ตามเทคโนโลยีจริง เช่น MSSQL/PostgreSQL) | Metadata (รายวัน), Usage + Lineage จาก query log (รายวัน), Profiler (รายสัปดาห์), Data Quality (ตามรอบ pipeline) |
| SmartEdu, MUREX, GR | Database | Metadata (รายสัปดาห์), Profiler (รายเดือน, sample) |
| ERP → SAP S/4HANA | Database / SAP connector (ตรวจสอบตามเวอร์ชันที่ติดตั้ง) | Metadata — วางแผน re-point เมื่อขึ้นระบบใหม่ |
| Data Pipeline | Pipeline (Airflow / dbt / อื่นตามจริง) | Pipeline status + lineage |
| MU Analytic | Dashboard (Power BI / Tableau / Superset / Metabase ตามที่ใช้) | Dashboards, Charts, Lineage ไปยังตาราง |
| MU Data Platform API | API / custom ผ่าน OpenMetadata API หรือ CSV import | ลงทะเบียนเป็น Data Product |

> หมายเหตุ: ต้องยืนยันเทคโนโลยีจริงของ Data Lake, pipeline และ BI ในระยะที่ 0 (schema `dbo` บ่งชี้ว่าอาจเป็น SQL Server)

---

## 6. การออกแบบ Metadata Model ใน OpenMetadata

### 6.1 Domains และ Data Products
ใช้โครงสร้างโดเมนจาก Data Inventory ให้สอดคล้องกันทุกชีต

| Domain (OM) | รวมโดเมนจาก Inventory | Owner | ตัวอย่าง Data Product |
|---|---|---|---|
| Education | Education, Curriculum, Academic Reference | กองบริหารการศึกษา | หลักสูตรปัจจุบัน, โครงสร้างหลักสูตร |
| Student | Student, Admission, Activities Student, Exchange, Graduate, Scholarship | กองบริหารการศึกษา / บัณฑิตวิทยาลัย / กองกิจการนักศึกษา | ผู้สนใจเข้าศึกษา, นักศึกษาผู้ได้รับทุน |
| Finance | Financial, Finance and Budget | กองคลัง | งบแสดงฐานะการเงิน, ค่าธรรมเนียมการศึกษา |
| Research | Research | กองบริหารงานวิจัย | ข้อมูลนักวิจัย (MUREX), Research Performance |
| Human Resource | Human Resource, Training | กองทรัพยากรบุคคล / กองพัฒนาคุณภาพ | PDPA Awareness |
| Administration & Risk | General Administration, Risk Management | กองยุทธศาสตร์ / หน่วยบริหารความเสี่ยง | — |
| Environment | Air Quality Health Index | หน่วยงานที่รับผิดชอบ | AQHI |
| Shared / Dimension | Dimension | DGO | `Dim_Date` |

### 6.2 Classification (Tag) ที่ต้องสร้าง

| Classification | Tags | ใช้ทำอะไร |
|---|---|---|
| `DataSensitivity` (ชั้นความลับ) | `Public`, `Internal`, `Confidential`, `Restricted` | ควบคุมการเผยแพร่/การเข้าถึง ใช้กับทุกตาราง |
| `PII` (มีอยู่แล้วใน OM) | `Sensitive`, `NonSensitive` | ข้อมูลส่วนบุคคลระดับคอลัมน์ เปิด auto-classification ช่วยติดแท็ก แล้วให้ Steward ยืนยัน |
| `PDPA` | `GeneralPersonalData`, `SensitivePersonalData` (ม.26 เช่น สุขภาพ ศาสนา), `StudentRecord`, `StaffRecord` | สนับสนุนการทำ RoPA |
| `Tier` (มีอยู่แล้ว) | Tier1 (ใช้ตัดสินใจระดับมหาวิทยาลัย/รายงานภายนอก) … Tier5 (ทดลอง/ชั่วคราว) | กำหนดระดับ SLA และ DQ |
| `DatasetType` | `Master`, `Reference`, `Transaction`, `Aggregate` | มาจากคอลัมน์ Type Of Dataset |
| `Certification` | `Gold`, `Silver`, `Bronze` | รับรองชุดข้อมูลที่ผ่านเกณฑ์ (Gold = มีเจ้าของ, คำอธิบาย, DQ ผ่าน, lineage ครบ) |

### 6.3 Custom Properties (ย้ายคอลัมน์จาก Data Inventory)

| คอลัมน์ใน Data Inventory | ที่เก็บใน OpenMetadata |
|---|---|
| Domain | Domain ของ asset |
| Dataset (ชื่อภาษาไทย) | Display Name |
| Frequency | Custom property `refreshFrequency` (enum: Realtime/Daily/Weekly/Biweekly/Monthly/Quarterly/Manual/Once) |
| Retention | Custom property `retentionPeriod` (เช่น `P5Y`) + `retentionBasis` (กฎหมาย/ระเบียบที่อ้างอิง) |
| System of Record | Custom property `systemOfRecord` (enum ที่ปรับชื่อให้เป็นมาตรฐานแล้ว) + lineage จากตารางต้นทาง |
| Owner | Owner (Team ของกอง) |
| Type Of Dataset | Tag `DatasetType.*` |
| Ref Table / Table Name + Schema | Fully Qualified Name ของตาราง (ใช้จับคู่ตอนนำเข้า) |
| Remark | Description หรือ Conversation |
| คอลัมน์ TRUE/FALSE (สถานะ pipeline) | Custom property `pipelineStatus` (Done/In progress/Not started) |

### 6.4 Business Glossary
- **Glossary กลาง `MU Glossary`** — คำที่ใช้ข้ามโดเมน เช่น "นักศึกษาปัจจุบัน", "ปีการศึกษา", "ส่วนงาน", "บุคลากรสายวิชาการ"
- **Glossary รายโดเมน** — เช่น `Education Glossary` (มคอ.2, ประเภทการรับเข้า), `Finance Glossary` (รายได้ดำเนินงาน, Current Ratio)
- แต่ละคำต้องมี: นิยาม, สูตรคำนวณ (ถ้าเป็นตัวชี้วัด), แหล่งอ้างอิง/ระเบียบ, คำพ้อง, Owner, Reviewer และผูกกับคอลัมน์ที่เกี่ยวข้อง
- ใช้ workflow อนุมัติ: Draft → In Review (Reviewer = Steward ของโดเมน + DG-Committee สำหรับคำกลาง) → Approved

### 6.5 มาตรฐานการเขียนคำอธิบาย (Description Standard)
ตารางทุกตารางต้องมีอย่างน้อย: **วัตถุประสงค์ · ความหมายของ 1 แถว (grain) · ระบบต้นทาง · รอบการปรับปรุง · ข้อควรระวังในการใช้** ส่วนคอลัมน์ Tier 1–2 ต้องมีคำอธิบายครบทุกคอลัมน์ และผูก Glossary term ในคอลัมน์ที่เป็นตัวชี้วัด

---

## 7. แผนการดำเนินงานรายระยะ

```mermaid
gantt
  title แผนดำเนินงาน OpenMetadata ปี 2570
  dateFormat YYYY-MM-DD
  axisFormat %b
  section ระยะ 0 เตรียมการ
  ตั้งทีม/นโยบาย/สำรวจเทคโนโลยี     :p0, 2027-01-04, 4w
  section ระยะ 1 ฐานรากและนำร่อง
  ติดตั้ง Dev+Prod, SSO, Policies    :p1a, after p0, 3w
  Ingest Data Lake + SmartEdu        :p1b, after p1a, 3w
  นำเข้า Data Inventory, Domain Education :p1c, after p1b, 2w
  section ระยะ 2 คุณภาพและ Lineage
  Profiler + DQ tests (Education)    :p2a, 2027-04-01, 6w
  Lineage pipeline + MU Analytic     :p2b, 2027-04-15, 6w
  Glossary/PII รอบแรก                :p2c, 2027-04-01, 8w
  section ระยะ 3 ขยายโดเมน
  Finance (+เตรียม S/4HANA)          :p3a, 2027-06-01, 8w
  Research, HR, Student              :p3b, 2027-06-15, 10w
  section ระยะ 4 ใช้งานจริงและยั่งยืน
  Self-service, Certification, Data Contracts :p4a, 2027-09-01, 10w
  Re-point ERP → S/4HANA             :crit, p4b, 2027-10-01, 4w
  ทบทวนผลและแผนปีถัดไป                :p4c, 2027-11-15, 5w
```

### ระยะที่ 0 — เตรียมการ (ม.ค. 2570, 4 สัปดาห์)
| กิจกรรม | ผู้รับผิดชอบ | ผลลัพธ์ |
|---|---|---|
| แต่งตั้งคณะกรรมการ DG, DGO และ Data Steward กองละ 1–2 คน | ผู้บริหาร / DGO | คำสั่งแต่งตั้ง, RACI |
| ยืนยันเทคโนโลยีของ Data Lake, pipeline, BI, IdP (SSO) | Data Engineering | รายการ connector ที่ต้องใช้ |
| ร่างนโยบาย: ชั้นความลับข้อมูล, Tier, Retention, มาตรฐานคำอธิบาย | DGO + DPO | นโยบายฉบับร่างเข้าคณะกรรมการ |
| ทำความสะอาด Data Inventory: ปรับชื่อระบบต้นทางให้เป็นมาตรฐาน, ระบุ Steward | DGO + Steward | Inventory พร้อมนำเข้า |
| จัดหาโครงสร้างพื้นฐาน (VM/K8s, DB, OpenSearch) และบัญชี read-only | IT Infra | ทรัพยากรพร้อม |

**เกณฑ์ผ่านระยะ:** คณะกรรมการรับรองนโยบายฉบับร่าง · มีทรัพยากรและบัญชีครบ

### ระยะที่ 1 — ฐานรากและโครงการนำร่อง Education (ก.พ. – มี.ค. 2570, 8 สัปดาห์)
| กิจกรรม | ผลลัพธ์ |
|---|---|
| ติดตั้ง OpenMetadata (Dev + Prod) เชื่อม SSO สร้าง Teams/Roles/Policies ตามข้อ 4 | แพลตฟอร์มพร้อมใช้ |
| สร้าง Domains, Classifications, Custom Properties ตามข้อ 6 (ทำเป็นสคริปต์/IaC เพื่อทำซ้ำได้) | Metadata model |
| Ingest metadata ของ Data Lake (ทุก schema) และ SmartEdu | ตาราง ~250+ ใน catalog |
| นำเข้า Data Inventory ด้วย CSV bulk import/API → Owner, Display Name, custom properties, tags | ข้อมูลจากสเปรดชีตเข้าระบบ |
| Steward โดเมน Education เขียนคำอธิบายตาราง Master/Reference ทั้งหมด (~20 ตาราง) | ต้นแบบคำอธิบายที่ดี |
| อบรม Steward รุ่นที่ 1 (ครึ่งวัน) | Steward ใช้งานได้ |

**เกณฑ์ผ่านระยะ:** ตารางในโดเมน Education มี Owner 100% และคำอธิบาย ≥ 60% · Steward ใช้ระบบได้จริง · **ยกเลิกการแก้ไข metadata ในสเปรดชีต** (ให้ OpenMetadata เป็นแหล่งหลัก)

### ระยะที่ 2 — คุณภาพข้อมูล Lineage และ PII (เม.ย. – พ.ค. 2570, 8 สัปดาห์)
| กิจกรรม | ผลลัพธ์ |
|---|---|
| กำหนด Tier ให้ตาราง Education ทั้งหมด | Tier ครบ |
| ตั้ง Profiler รายสัปดาห์ และ DQ Test Suite สำหรับ Tier 1–2 (ดูข้อ 9) | Data Quality dashboard |
| ตั้ง Alerts: DQ ล้มเหลว → อีเมล/แชตของ Steward + Data Engineering, pipeline ล้มเหลว → Data Engineering | การแจ้งเตือนอัตโนมัติ |
| เก็บ lineage จาก query log, pipeline และ dashboard connector (MU Analytic) | เห็นเส้นทาง ต้นทาง → รายงาน |
| เปิด auto-classification PII แล้วให้ Steward + DPO ยืนยันผล | คอลัมน์ PII ถูกติดแท็ก |
| สร้าง Glossary กลาง + Education (≥ 80 คำ) | Glossary รุ่นแรก |

**เกณฑ์ผ่านระยะ:** Tier 1 ของ Education มี DQ test ครบ · รายงาน Education ใน MU Analytic มี lineage ≥ 50% · DPO รับรองผล PII ของโดเมน Education

### ระยะที่ 3 — ขยายโดเมน (มิ.ย. – ส.ค. 2570, 12 สัปดาห์)
- ทำซ้ำ playbook ของระยะ 1–2 กับ **Finance → Research → HR → Student/อื่น ๆ** โดยใช้คู่มือและเทมเพลตที่ได้จากนำร่อง
- **Finance:** บันทึก metadata ของ ERP เดิม และ **ทำ mapping ตาราง ERP เดิม → SAP S/4HANA** ไว้ล่วงหน้าเป็น Glossary/lineage เพื่อให้รายงานการเงินต่อเนื่องหลังย้ายระบบ
- **Research:** เชื่อม MUREX และลงทะเบียนข้อมูล SciVal เป็น external source
- อบรม Steward รุ่นที่ 2 และอบรมผู้ใช้ทั่วไป (ออนไลน์ 1 ชม.)

**เกณฑ์ผ่านระยะ:** ทุกโดเมนมี Owner/Steward · ภาพรวม Owner ≥ 80%, คำอธิบาย ≥ 75%

### ระยะที่ 4 — ใช้งานจริงอย่างยั่งยืน (ก.ย. – ธ.ค. 2570, 16 สัปดาห์)
- ลงทะเบียนชุดข้อมูลของ **MU Data Platform / MU Data Portability เป็น Data Products** พร้อม **Data Contract** (schema, SLA ความสดใหม่, DQ ขั้นต่ำ)
- เริ่มโปรแกรม **Certification (Gold/Silver/Bronze)** ให้ผู้ใช้เลือกชุดข้อมูลที่เชื่อถือได้
- **Re-point connector ERP → SAP S/4HANA** (ประมาณ ต.ค. 2570) ตรวจ lineage และ DQ หลังย้ายระบบ
- ส่งต่อการดูแลเข้างานประจำ (BAU) ดูข้อ 8 และทำ **รายงาน KPI รายไตรมาส** เข้าคณะกรรมการ
- ทบทวนผลทั้งปี และวางแผนปี 2571 (เช่น ML/Big Data assets, data marketplace, ขยายไปยังระบบระดับส่วนงาน)

**เกณฑ์ผ่านระยะ:** บรรลุ KPI Q4 ในข้อ 3.3 · มีกระบวนการ BAU ที่ทำงานโดยไม่ต้องพึ่งทีมโครงการ

---

## 8. กระบวนการปฏิบัติงานประจำ (Operating Processes)

### 8.1 RACI

| กระบวนการ | DG-Committee | DGO | Data Owner | Data Steward | Data Engineering | DPO | Consumer |
|---|---|---|---|---|---|---|---|
| ลงทะเบียนชุดข้อมูลใหม่ | I | A | C | R | R | C | — |
| กำหนด/เปลี่ยน Tier และชั้นความลับ | A (Tier 1) | C | A (Tier 2–5) | R | I | C | — |
| อนุมัติ Glossary term | A (คำกลาง) | C | A (คำในโดเมน) | R | — | — | C |
| ติดแท็กและทบทวน PII | I | C | A | R | C | A | — |
| แก้ไขปัญหาคุณภาพข้อมูล | I | C | A | R | R | — | I |
| ขอเข้าถึงข้อมูล | — | C | A | R | R (ให้สิทธิ์) | C (ถ้าเป็น PII) | R (ยื่นคำขอ) |
| ดูแลแพลตฟอร์ม/connector | — | A | — | — | R | — | — |
| รายงาน KPI | I | R/A | I | C | C | I | — |

R = ผู้ปฏิบัติ · A = ผู้อนุมัติ · C = ผู้ให้คำปรึกษา · I = ผู้รับทราบ

### 8.2 กระบวนการลงทะเบียนชุดข้อมูลใหม่ (Dataset Onboarding)

```mermaid
flowchart TD
  A[Data Engineering สร้างตาราง/pipeline ใหม่] --> B[Ingestion รอบถัดไปพบ asset ใหม่]
  B --> C[ระบบสร้าง Task ให้ Steward ของ Domain]
  C --> D[Steward: คำอธิบาย, Owner, Tier, DatasetType, custom properties]
  D --> E{มีคอลัมน์ PII?}
  E -- ใช่ --> F[ยืนยันแท็ก PII/PDPA → DPO ทบทวน]
  E -- ไม่ --> G
  F --> G{Tier 1–2?}
  G -- ใช่ --> H[Data Engineering สร้าง DQ test ขั้นต่ำ + Alert]
  G -- ไม่ --> I
  H --> I[Data Owner อนุมัติ → Certification Bronze]
  I --> J["ประกาศให้ผู้ใช้ทราบ (Announcement)"]
```

**SLA:** asset ใหม่ต้องมีเมทาดาทาขั้นต่ำภายใน **10 วันทำการ** (Tier 1–2 ภายใน 5 วัน)

### 8.3 กระบวนการจัดการปัญหาคุณภาพข้อมูล (DQ Incident)
1. Test ล้มเหลว → OpenMetadata สร้าง **Incident** และแจ้งเตือน Steward + Data Engineering
2. Data Engineering ตรวจสาเหตุเชิงเทคนิคภายใน 1 วันทำการ (Tier 1) / 3 วัน (Tier 2) และใช้ lineage ดูรายงานที่ได้รับผลกระทบ
3. ถ้าต้นเหตุอยู่ที่ระบบต้นทาง → Steward ประสาน Data Owner ให้แก้ที่ต้นทาง
4. ประกาศ (Announcement) บน asset ที่ได้รับผลกระทบจนกว่าจะแก้เสร็จ
5. ปิด Incident พร้อมบันทึกสาเหตุ (root cause) → ทบทวนรายเดือนที่ DGO

### 8.4 จังหวะการทำงาน (Cadence)
| รอบ | กิจกรรม |
|---|---|
| รายสัปดาห์ | Steward เคลียร์ Task/คำถามค้าง · Data Engineering ดู ingestion ที่ล้มเหลว |
| รายเดือน | DGO ประชุม Steward ทบทวน DQ incident, Glossary ใหม่ และ KPI รายโดเมน |
| รายไตรมาส | รายงานคณะกรรมการ DG · ทบทวน Tier/ชั้นความลับ · สุ่มตรวจ PII |
| รายปี | ทบทวนนโยบาย Retention และสิทธิ์ผู้ใช้ · อัปเกรดเวอร์ชัน OpenMetadata ตามรอบ LTS |

---

## 9. กรอบคุณภาพข้อมูล (Data Quality Framework)

| มิติ | ตัวอย่าง Test ใน OpenMetadata | ใช้กับ |
|---|---|---|
| ความครบถ้วน (Completeness) | `columnValuesToBeNotNull`, `tableRowCountToBeBetween` | คีย์หลัก, คอลัมน์บังคับ |
| ความเป็นเอกลักษณ์ (Uniqueness) | `columnValuesToBeUnique`, `tableColumnCountToEqual` | รหัสนักศึกษา, รหัสหลักสูตร |
| ความถูกต้อง (Validity) | `columnValuesToBeInSet`, `columnValuesToMatchRegex`, `columnValuesToBeBetween` | รหัสคณะ, เกรด, ปีการศึกษา |
| ความสอดคล้อง (Consistency) | `tableDiff` (เทียบต้นทาง–Data Lake), custom SQL test | Master data ระหว่าง SmartEdu กับ Data Lake |
| ความสดใหม่ (Timeliness) | custom SQL: `max(updated_at) ≥ now() - 1 day` + pipeline status | ตาราง Daily |
| ความถูกต้องเชิงธุรกิจ | custom SQL test ตามกฎของ Steward | เช่น ผลรวมงบการเงินต้องสมดุล |

**ชุดทดสอบขั้นต่ำตาม Tier**

| Tier | Test ขั้นต่ำ | รอบรัน | เกณฑ์ผ่าน |
|---|---|---|---|
| Tier 1 | not null + unique บนคีย์, row count, freshness, ≥ 2 business rules | ทุกรอบ pipeline | 100% ของ test critical |
| Tier 2 | not null + unique บนคีย์, row count, freshness | รายวัน | ≥ 95% |
| Tier 3 | row count + freshness | รายสัปดาห์ | ≥ 90% |
| Tier 4–5 | Profiler อย่างเดียว | รายเดือน | — |

---

## 10. การย้ายข้อมูลจาก Data Inventory เข้าสู่ OpenMetadata

1. **ทำความสะอาด** (ระยะ 0): ปรับชื่อระบบต้นทางให้เป็นค่ามาตรฐาน, แก้คำสะกด, เติม Schema/Table Name ที่ขาด, ระบุ Steward
2. **Ingest metadata เชิงเทคนิคก่อน** เพื่อให้มีตารางจริงอยู่ในระบบ
3. **จับคู่** แต่ละแถวใน Inventory กับ FQN ของตาราง (`<service>.<database>.<schema>.<table>`) โดยใช้ Schema + Ref Table/Table Name
4. **นำเข้า** ด้วย CSV import ของ OpenMetadata (ระดับ Database/Schema) หรือสคริปต์ Python SDK ที่อ่านจากชีต → อัปเดต displayName, owner, domain, tags, custom properties
5. **รายงานแถวที่จับคู่ไม่ได้** (เช่น รายงาน MU Analytic ที่ยังไม่มีตาราง) → ลงทะเบียนเป็น Dashboard/Data Product และมอบ Task ให้ Steward หาต้นทาง
6. **ประกาศ freeze สเปรดชีต** ตั้งเป็นแบบอ่านอย่างเดียวพร้อมลิงก์ไปยัง OpenMetadata

> ควรเก็บสคริปต์นำเข้าและไฟล์นิยาม metadata model (domains, classifications, custom properties, policies) ไว้ใน repository นี้ เพื่อทำซ้ำได้และตรวจสอบย้อนหลังได้

---

## 11. ทรัพยากรที่ต้องใช้

| บทบาท | จำนวน | ภาระงาน |
|---|---|---|
| Project Lead / Data Governance Lead (DGO) | 1 | 100% ตลอดโครงการ |
| Platform/Data Engineer | 2 | 100% ระยะ 1–2, 50% หลังจากนั้น |
| Data Steward (กองละ 1–2 คน) | ~10–14 | 10–20% ของเวลาในช่วงที่โดเมนตนเข้าระบบ, 5–10% ช่วง BAU |
| DPO / ฝ่ายกฎหมาย | 1 | ทบทวน PII รายไตรมาส |
| IT Infrastructure | 1 | ช่วงติดตั้ง และดูแลประจำ |

**งบประมาณโดยสังเขป:** ซอฟต์แวร์ไม่มีค่าไลเซนส์ (โอเพนซอร์ส Apache 2.0) ต้นทุนหลักคือโครงสร้างพื้นฐาน (เซิร์ฟเวอร์/คลัสเตอร์, DB, OpenSearch, สำรองข้อมูล) และเวลาของบุคลากร ทางเลือกคือบริการแบบ managed (Collate) หากต้องการลดภาระดูแลระบบ ซึ่งควรเปรียบเทียบต้นทุนในระยะที่ 0

---

## 12. ความเสี่ยงและแนวทางลดความเสี่ยง

| ความเสี่ยง | โอกาส | ผลกระทบ | แนวทางลดความเสี่ยง |
|---|---|---|---|
| Steward ไม่มีเวลา ทำให้คำอธิบายไม่ครบ | สูง | สูง | ผู้บริหารกำหนดเป็นภาระงาน/KPI ของกอง, ใช้ AI ช่วยร่างคำอธิบายแล้วให้ Steward รับรอง, เริ่มเฉพาะ Tier 1–2 |
| ผู้ใช้ยังกลับไปใช้สเปรดชีต | กลาง | สูง | Freeze สเปรดชีต, ลิงก์จาก MU Analytic ไปยัง catalog, อบรม |
| เปิดเผยข้อมูลส่วนบุคคลผ่าน sample data/profiler | กลาง | สูง | ปิด sample data เป็นค่าเริ่มต้น, Policy `DenySampleDataForPII`, บัญชี read-only แบบ metadata-only |
| ERP เปลี่ยนเป็น S/4HANA ทำให้ lineage ขาด | สูง | กลาง | ทำ mapping ล่วงหน้าในระยะ 3, re-point ตามแผนในระยะ 4 |
| Connector ไม่รองรับบางระบบ (เช่น GR ของส่วนงาน) | กลาง | กลาง | ใช้ OpenMetadata API/SDK หรือ CSV import ลงทะเบียนเอง |
| ภาระดูแลแพลตฟอร์ม/อัปเกรดเวอร์ชัน | กลาง | กลาง | ติดตั้งด้วย Helm/IaC, มีสภาพแวดล้อม Dev ทดสอบก่อนอัปเกรด, พิจารณา managed service |
| ขอบเขตบานปลาย | กลาง | กลาง | ยึดเกณฑ์ผ่านแต่ละระยะ, เลื่อนสิ่งนอกขอบเขตไปแผนปีถัดไป |

---

## 13. สิ่งที่ต้องตัดสินใจ / ขั้นตอนถัดไป

1. **ยืนยันเทคโนโลยี** ของ Data Lake, เครื่องมือ pipeline, เครื่องมือ BI ของ MU Analytic และ IdP สำหรับ SSO
2. **เลือกรูปแบบติดตั้ง:** self-hosted (Kubernetes/Docker) หรือ managed service
3. **อนุมัติโครงสร้างบทบาท** และรายชื่อ Data Steward รายกอง
4. **อนุมัตินโยบาย** ชั้นความลับข้อมูล, Tier และ Retention (ฉบับร่างในระยะ 0)
5. ยืนยัน **โดเมน Education เป็นโครงการนำร่อง** และวันเริ่มโครงการ (เสนอ 4 ม.ค. 2570)
