<div align="center">

# 👋 Hi, I'm Muhamad Syafiq Adam

**Industrial Automation · IIoT · Smart Manufacturing**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhamad-syafiq-adam-bin-shamsul-azuan-949b2b2a5)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:syafiq.adam1321@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SyafiqAdam-03)

Bachelor of Technology in Industrial Electronic Automation (Hons)  
Universiti Tun Hussein Onn Malaysia (UTHM)

🟢 **Open to Work-Based Learning placement** · March 2027 – January 2028

</div>

---

## 🏭 Featured Project — Smart Factory Quality & Inventory Ecosystem

A working IIoT pipeline that takes storage drives from delivery, through
automated quality inspection, to cloud reporting. It runs on an **IRIV
PiControl CM4** at the edge.

![System architecture](docs/workflow.svg)

<sub>Full workflow, quality gate and role matrix: [docs/WORKFLOW.md](https://github.com/SyafiqAdam-03/SmartFactory-Local/blob/main/docs/WORKFLOW.md)</sub>

| Repository | What it does | Built with |
| :--- | :--- | :--- |
| **[SmartFactory-NodeRed](https://github.com/SyafiqAdam-03/SmartFactory-NodeRed)** | Simulates the factory floor deliveries, production output and inventory levels pushed on demand | `Node-RED` |
| **[SmartFactory-Local](https://github.com/SyafiqAdam-03/SmartFactory-Local)** | The **source of truth** REST API, JWT auth, role-based quality gate and append-only audit trail | `Express` `MongoDB` `JWT` |
| **[SmartFactory-Cloud](https://github.com/SyafiqAdam-03/SmartFactory-Cloud)** | Read-only cloud mirror for reporting, plus the schema and rebuild runbook | `Supabase` `PostgreSQL` |

> **The interesting part:** the quality decision is made **server-side, never by
> the client** HDDs are quarantined on any bad sector, SSDs on thermal
> throttling. The audit log is append-only at the database layer, so sign-offs
> cannot be rewritten. If the cloud is unreachable, the write still succeeds and
> syncs later instead of failing.

---

## 📌 Other Projects

| Repository | What it does | Built with |
| :--- | :--- | :--- |
| **[FactoryIO-Distribution-Belt](https://github.com/SyafiqAdam-03/FactoryIO-Distribution-Belt)** | Distribution belt plant with three loading stations, batch counting, a 10 s timeout fault and a View of Things web interface (v1.0.0) | `TIA Portal` `Factory I/O` `S7-PLCSIM` |
| **[FactoryIO-Sorting-Projects](https://github.com/SyafiqAdam-03/FactoryIO-Sorting-Projects)** | Automated industrial sorting station integrating Siemens PLC logic with 3D virtual plant environments | `TIA Portal` `Factory I/O` |
| **[Custom BCD-to-7-Segment Decoder (IC 4511 Equivalent)](https://github.com/SyafiqAdam-03/Custom-BCD-to-7-Segment-Decoder-IC-CD4511-)** | BCD-to-7-segment decoder designed from scratch using basic logic gates, no dedicated IC | `Logisim` |

> **Latest release:** [FactoryIO-Distribution-Belt v1.0.0](https://github.com/SyafiqAdam-03/FactoryIO-Distribution-Belt/releases/tag/v1.0.0) — a demonstration video and project poster are planned for v1.1.

---

## 🛠️ Tech Stack

**Industrial Automation & Simulation**

![Siemens TIA Portal](https://img.shields.io/badge/TIA%20Portal-009999?style=flat-square)
![S7-PLCSIM](https://img.shields.io/badge/S7--PLCSIM-005B9F?style=flat-square)
![Factory I/O](https://img.shields.io/badge/Factory%20I%2FO-1F6FEB?style=flat-square)
![LabVIEW](https://img.shields.io/badge/LabVIEW-FFDB00?style=flat-square&logoColor=black)
![Blynk](https://img.shields.io/badge/Blynk-23C48E?style=flat-square)
![Pneumatics](https://img.shields.io/badge/Pneumatic%20Systems-6B7280?style=flat-square)
![RS485](https://img.shields.io/badge/RS485%20Serial-6B7280?style=flat-square)

**Embedded Systems & IoT**

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![IRIV PiControl](https://img.shields.io/badge/IRIV%20PiControl%20CM4-1F6FEB?style=flat-square)
![Node-RED](https://img.shields.io/badge/Node--RED-8F0000?style=flat-square&logo=nodered&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**Programming & Circuit Design**

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Ladder Logic](https://img.shields.io/badge/Ladder%20Logic%20(LAD)-6B7280?style=flat-square)
![Structured Text](https://img.shields.io/badge/Structured%20Text-6B7280?style=flat-square)
![Logisim](https://img.shields.io/badge/Logisim-4B5563?style=flat-square)
![Proteus](https://img.shields.io/badge/Proteus%208-1E4B8F?style=flat-square)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white)

---

## 📜 Certifications & Training

| Certification | Issuer |
| :--- | :--- |
| **Industrial Automation with AI in Manufacturing** | Festo · IKTISASS |
| **Networking Essentials & Packet Tracer** | Cisco Networking Academy |
| **Electronic Technology : SKM Level 3** | Kolej Vokasional Kuala Klawang |

---

<div align="center">

### 📫 Let's connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Muhamad%20Syafiq%20Adam-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhamad-syafiq-adam-bin-shamsul-azuan-949b2b2a5)
[![Email](https://img.shields.io/badge/syafiq.adam1321@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:syafiq.adam1321@gmail.com)

</div>
