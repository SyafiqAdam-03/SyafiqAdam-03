# Hi there, I'm Muhamad Syafiq Adam 👋

🎓 **Bachelor of Technology in Industrial Electronic Automation (Hons)** @ Universiti Tun Hussein Onn Malaysia (UTHM)  
⚙️ **Focus:** Industrial Automation, PLC Programming, Embedded Systems, & Smart Manufacturing (IIoT)  
🚀 **Status:** Open to Work-Based Learning (WBL) Industrial Placement (March 2027 – January 2028)

---

### 🏭 Featured Project — Smart Factory Quality & Inventory Ecosystem

My final-year project: a working IIoT pipeline that takes storage drives from
delivery, through automated quality inspection, to cloud reporting. It runs on
an **IRIV PiControl CM4** at the edge and is split into five repositories.

| Repository | What it does | Stack |
|---|---|---|
| **[SmartFactory-NodeRed](https://github.com/SyafiqAdam-03/SmartFactory-NodeRed)** | Simulates the factory floor — deliveries, production output and inventory levels pushed on demand | Node-RED |
| **[SmartFactory-Local](https://github.com/SyafiqAdam-03/SmartFactory-Local)** | The **source of truth**: REST API, JWT auth, role-based quality gate and audit trail on the device | Express, MongoDB, JWT |
| **[SmartFactory-Cloud](https://github.com/SyafiqAdam-03/SmartFactory-Cloud)** | Read-only cloud mirror of the production data, plus the rebuild runbook | Supabase, PostgreSQL |
| **[smart-factory-app](https://github.com/SyafiqAdam-03/smart-factory-app)** | Mobile client for operators and inspectors — QC entry, defect photos, batch lookup | Flutter, Dart |
| **[smart-factory-web-based-app](https://github.com/SyafiqAdam-03/smart-factory-web-based-app)** | Management dashboard for live production, yield and vendor quality | React |

```text
Node-RED  ->  Express API (:4000)  ->  MongoDB  ->  Supabase mirror
                    ^                      |
          mobile app / dashboard  ---------+
```

**Engineering highlights**

- Quality gate decided **server-side**, never by the client: HDDs are quarantined on any bad sector, SSDs on thermal throttling or excessive peak temperature.
- **Append-only audit log** — Mongoose blocks every update and delete on the audit collection, so sign-offs cannot be rewritten.
- **Offline-tolerant cloud sync**: if Supabase is unreachable the record stays `synced:false` and is retried later, instead of failing the write.
- Documented honestly, including the parts that are not hardened yet.

---

### 📌 Other Projects

* **[FactoryIO-Sorting-Projects](https://github.com/SyafiqAdam-03/FactoryIO-Sorting-Projects)**  
  Automated industrial sorting station simulation integrating **Siemens TIA Portal** PLC logic with **Factory I/O** 3D virtual plant environments.
* **[Custom BCD-to-7-Segment Decoder (IC 4511 Equivalent)](https://github.com/SyafiqAdam-03/Custom-BCD-to-7-Segment-Decoder-IC-CD4511-)**  
  Digital logic circuit designed from scratch using basic logic gates in **Logisim v2.7.1**.

---

### 🛠️ Tech Stack & Engineering Tools

**Industrial Automation & Simulation**
* **PLC & HMI:** Siemens TIA Portal, Factory I/O, LabVIEW, Blynk
* **Robotics & Control:** Dobot Pulsa, Pneumatic Systems, RS485 Serial Communication

**Embedded Systems & IoT**
* **Microcontrollers:** ESP32, ESP8266, Arduino, Raspberry Pi 4 / Pico, IRIV PiControl CM4
* **IIoT & Edge Workflows:** Node-RED, Express API, MySQL, MongoDB, Supabase

**Programming & Circuit Design**
* **Languages:** C++, Python, Ladder Logic (LAD), Structured Text
* **Simulation & CAD:** Proteus 8, Logisim, Cisco Packet Tracer

---

### 📜 Certifications & Training

* **Festo Certified:** Industrial Automation with AI in Manufacturing *(IKTISASS)*
* **Cisco Networking:** Networking Essentials & Packet Tracer Certification
* **SKM Level 3:** Electronic Technology *(Kolej Vokasional Kuala Klawang)*

---

### 📫 Connect With Me

* **Email:** syafiq.adam1321@gmail.com
* **LinkedIn:** [linkedin.com/in/syafiqadam](https://www.linkedin.com)
* **GitHub:** [@SyafiqAdam-03](https://github.com/SyafiqAdam-03)
