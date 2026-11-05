# *VLAN Segmentation and Secure Network Design*
### (Project Cisco Packet Tracer Network For Portfolio)

<img width="1268" height="507" alt="image" src="https://github.com/user-attachments/assets/4211ffee-11b5-4b3e-a8ce-cb3f390230e2" />

---
>## 📌 Project Overview
โปรเจกต์นี้เป็นการออกแบบและจำลองระบบเครือข่ายองค์กรโดยใช้ Cisco Packet Tracer มีการแยกเครือข่ายด้วย VLAN (Virtual LAN) ใช้เทคนิค Router-on-a-Stick สำหรับ Inter-VLAN Routing และเชื่อมต่อเครือข่ายภายใน (LAN) กับเครือข่ายภายนอก (WAN) ระบบถูกออกแบบให้มี Server กลาง สำหรับให้บริการ Web, Mail, DNS และ DHCP พร้อมทั้งมีการนำแนวคิดด้าน Network Security เช่น ACL และ Port Security มาประยุกต์ใช้งานจริง โปรเจกต์นี้จัดทำขึ้นเพื่อใช้เป็น Network Portfolio สำหรับความสนใจสายงานด้าน Network / Cyber Security

---

>## 🎯 Purpose
**โปรเจกต์นี้จัดทำขึ้นเพื่อ:**

- ใช้เป็น Network Portfolio
- ฝึกการออกแบบ VLAN และ Routing
- เข้าใจแนวคิด Network Security เบื้องต้น
- เตรียมความพร้อมสำหรับสายงาน Network / Cyber Security

---

>## 🧩 Network Topology
โครงสร้างเครือข่ายถูกออกแบบให้ใกล้เคียงกับระบบองค์กรจริง โดยมีองค์ประกอบดังนี้
- แบ่งเครือข่ายออกเป็นหลาย VLAN เพื่อแยกกลุ่มผู้ใช้งาน
- ใช้ Switch Layer 2 เชื่อมต่ออุปกรณ์ภายใน
- ใช้ Router สำหรับทำ Inter-VLAN Routing
- มี Server กลางสำหรับ Network Services
- WAN เชื่อมต่อไปยัง Wireless Router (Internet Simulation)

---

>## 🏷️ VLAN Design
การออกแบบ VLAN มีวัตถุประสงค์เพื่อแยกกลุ่มผู้ใช้งาน และเพิ่มความปลอดภัยของระบบ
| VLAN ID | Name | Network |
|------|------|---------|
| 10 | Teacher VLAN | 192.168.10.0/24 |
| 20 | Student VLAN | 192.168.20.0/24 |
| 30 | Server VLAN | 192.168.30.0/24 |

---

>## 🌐 IP Addressing
### Router (Router-on-a-Stick)
Router ใช้ Sub-interface สำหรับแต่ละ VLAN ดังนี้
- VLAN 10 `(g0/0.10)` → 192.168.10.254/24
- VLAN 20 `(g0/0.20)` → 192.168.20.254/24
- VLAN 30 `(g0/0.30)` → 192.168.30.254/24

IP Address เหล่านี้ทำหน้าที่เป็น Default Gateway ของแต่ละ VLAN

---
### Server Configuration
- IP Address : `192.168.30.253/24`
- Default Gateway : `192.168.30.254`
- DNS Server : `192.168.30.253`
- VLAN : 30 (Server VLAN)

---

>## 🖥️ Network Services (Implemented)
### Server กลางให้บริการเครือข่ายดังต่อไปนี้

- **🌐 Web Server (HTTP)** – Intranet / Internal Website
- **📧 Mail Server** – Mail ภายในองค์กร
- **🌍 DNS Server** – Name Resolution
- **📡 DHCP Server** – แจก IP ให้ Client แต่ละ VLAN

DHCP ทำงานร่วมกับ `ip helper-address` บน Router

---

>## 🔁 Inter-VLAN Routing
ใช้เทคนิค **Router-on-a-Stick** ในการทำ Inter-VLAN Routing
- Switch ↔ Router เเละ Switch ↔ Switch เชื่อมต่อแบบ Trunk
- Router แยก Sub-interface ตาม VLAN ID
- อุปกรณ์ต่าง VLAN ติดต่อกันได้ผ่าน Router (ตาม Policy)

---

>## 🌍 WAN Connection
- เชื่อมต่อ Router ภายในองค์กรกับ Router ฝั่ง WAN
- ใช้ Subnet `/30` สำหรับลิงก์ WAN
- ปลายทางเป็น Wireless Router สำหรับจำลอง Internet / Home Network
- ฝั่ง Internet ไม่สามารถเข้าถึง Server ภายในได้โดยตรง

---

>## 🔐 Security & Access
### Access Control List (ACL)
มีการใช้ Extended ACL เพื่อควบคุมการเข้าถึง Server

**Security Policy :**
- VLAN 20 (Student) ไม่สามารถ ping ไปยัง Server VLAN
- VLAN 10 (Teacher) สามารถเข้าถึง Server ได้
- เครือข่ายฝั่ง Internet / Home Network ไม่สามารถเข้าถึง Server ได้

**ACL Configuration:**
```
access-list 101 deny icmp 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
access-list 101 permit ip any any

interface g0/0.20
ip access-group 101 in
```
ACL ถูกผูกกับ Interface ฝั่งต้นทาง (Inbound)
เพื่อกรองทราฟฟิกตั้งแต่ระดับ Network Layer

---
### Port Security

เปิดใช้งาน Port Security บน Switch
- จำกัดจำนวน MAC Address ต่อ Port
- หากมีอุปกรณ์อื่นมาเสียบโดยไม่ได้รับอนุญาต → Port จะถูก Shutdown ทันที
- ช่วยป้องกันการเสียบอุปกรณ์แปลกปลอมในระบบ

**Port Security Configuration:**
```
interface f0/x
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
```
**ตรวจสอบสถานะ :**
```
 show port-security interface f0/x
```


---

>## 🧪 Testing & Verification
**การทดสอบระบบที่ทำแล้ว :**
- VLAN 10
    - Ping Server ได้
    - เข้า Web Server ได้
    - ใช้งาน Mail Server ได้
- VLAN 20
    - Ping Server ไม่ได้
    - ไม่สามารถเข้าถึง Server โดยตรง
- Internet Network
    - ไม่สามารถเข้าถึง Server ภายใน

---
>## 🧠 Design Rationale
- แยก Server VLAN เพื่อป้องกันการเข้าถึงโดยไม่ได้รับอนุญาต
- ใช้ ACL ควบคุมการสื่อสารระหว่าง VLAN
- ใช้ Port Security ป้องกัน Physical Attack
- โครงสร้างเหมาะสำหรับองค์กรขนาดเล็กถึงกลาง

---

>## ⚠️ Known Limitations
- เป็นการจำลองใน Packet Tracer
- ยังไม่มี Firewall แบบ Stateful
- ACL ควบคุมเฉพาะบาง Protocol


---

>## 🚀 Future Improvements
- เพิ่ม Firewall หรือ Zone-Based Firewall
- เพิ่ม HTTPS และ Mail Security
- เพิ่ม Logging และ Monitoring
- ใช้ DHCP Relay แทน DHCP Server เดียว
- แยก Management VLAN

---
>## 📚 What I Learned
จากการทำโปรเจกต์ VLAN Segmentation and Secure Network Design
ผมได้เรียนรู้ทั้งในด้าน การออกแบบระบบเครือข่าย, การตั้งค่าอุปกรณ์ Cisco
และ แนวคิดด้านความปลอดภัยของระบบ Network ดังนี้

1. **Network Design & Planning**
    - เรียนรู้การวางโครงสร้างเครือข่ายให้เหมาะสมกับการใช้งานจริง
    - เข้าใจเหตุผลของการแยกเครือข่ายด้วย VLAN เพื่อลด Broadcast และเพิ่มความปลอดภัย
    - สามารถออกแบบ Network Topology ที่ใกล้เคียงระบบองค์กรจริง
2. **VLAN & Switch Configuration**
    - เข้าใจการทำงานของ VLAN ในระดับ Layer 2
    - สามารถตั้งค่า Access Port และ Trunk Port ได้ถูกต้อง
    - เรียนรู้การเชื่อมต่อ Switch หลายตัวด้วย Trunk Link
    - เข้าใจปัญหาที่เกิดจาก VLAN mismatch และวิธีแก้ไข
3. **Inter-VLAN Routing (Router-on-a-Stick)**
    - Inter-VLAN Routing (Router-on-a-Stick)
    - สามารถสร้าง Sub-interface และกำหนด `encapsulation dot1Q`
    - เข้าใจบทบาทของ Default Gateway ในแต่ละ VLAN
    - แก้ไขปัญหา IP Overlap และ Routing Error ได้ด้วยตนเอง
4. **IP Addressing & Subnetting**
    - ฝึกการวางแผน IP Address ให้เหมาะสมกับแต่ละ VLAN
    - เข้าใจการใช้ Subnet /24 และ /30 สำหรับ WAN Link
    - สามารถตรวจสอบและแก้ไขปัญหา IP Conflict ได้
5. **Network Services (Server Configuration)**
    - ตั้งค่า Server ให้ทำหน้าที่หลายบริการพร้อมกัน
        - DHCP Server
        - DNS Server
        - Mail Server
        - Web Server(HTTP)
    - เข้าใจการทำงานของ `ip helper-address`
    - เรียนรู้การทดสอบ Service จาก Client จริง
6. **Network Security Fundamentals**
    - เข้าใจแนวคิด **Defense**
    - สามารถใช้ **Extended ACL** เพื่อควบคุมการเข้าถึงระหว่าง VLAN
    - เรียนรู้ Best Practice ของการวาง ACL ในทิศทาง Inbound
    - ใช้ **Port Security** เพื่อป้องกันการเสียบอุปกรณ์โดยไม่ได้รับอนุญาต
    - เข้าใจความแตกต่างระหว่าง “Ping ได้” และ “ถูกอนุญาตให้เข้าถึง Service”
7. **Troubleshooting Skills**
    - ฝึกการใช้คำสั่งพื้นฐาน เช่น
        - `show ip interface brief`
        - `show vlan brief`
        - `show run`
        - `show ip route`
        - `ping`
    - เรียนรู้การวิเคราะห์ปัญหาแบบเป็นขั้นตอน (Layer by Layer)
    - สามารถแก้ปัญหา DHCP ไม่แจก IP, VLAN ไม่สื่อสารกัน และ ACL Block Traffic ได้
8. **Documentation & Portfolio Skill**
    - ฝึกเขียน Documentation แบบเป็นระบบ
    - เรียนรู้การอธิบายโปรเจกต์เชิงเทคนิคให้ผู้อื่นเข้าใจ
    - เข้าใจว่าการทำ Network ไม่ใช่แค่ Config แต่ต้อง อธิบายเหตุผลของการออกแบบได้
9. **Career Insight**
    - ทำให้ผมมั่นใจมากขึ้นว่าสนใจสายงาน
        - Network Engineer
        - Cyber Security
    - เข้าใจพื้นฐานที่จำเป็นต่อการเรียนต่อและสอบ Certificate เช่น CCNA

---

>## 🧾Summary

โปรเจกต์นี้ทำให้ผมได้ฝึกคิดแบบ **Network Engineer** จริง **ตั้งแต่การออกแบบ → ตั้งค่า → ทดสอบ → แก้ปัญหา → อธิบายระบบ** ไม่ใช่แค่ “ทำให้ใช้งานได้” แต่เป็น “ทำให้ปลอดภัย และอธิบายได้ว่าทำไมต้องออกแบบแบบนี้”

---

>## 🛠️ Tools
- Cisco Packet Tracer Version 9.0.0
   - Download  :  https://www.netacad.com/resources/lab-downloads  -->  (Login ก่อน)
- Windows PC / Laptop

---

>## 📂 File

-  My-Lab_Cisco-Packet -Tacer (.pkt) View or download Lab
    - `Lab_Network.pkt` – Network Simulation
- `Lab.png` - Network Topology Diagram
- `README.md` – Project Documentation

---
>## 👤 Author
- Name : Wittawat Saesong  
- Education : Wat Suthiwararam School  
- Level : Grade 11 (M.5)  
- Interest : Network / Cyber Security  
