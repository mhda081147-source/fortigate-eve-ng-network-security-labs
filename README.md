# FortiGate & EVE-NG Network Security Labs

โปรเจกต์ฝึกปฏิบัติการตั้งค่าและตรวจสอบเครือข่ายด้วย **FortiGate VM**, **EVE-NG**, **OpenWrt** และ **Alpine Linux** โดยจำลองโครงสร้างเครือข่ายตั้งแต่ Internet, ISP Router, Firewall, Core/Access Switch จนถึงเครื่องลูกข่ายและ NAS

> หมายเหตุ: IP Address ทั้งหมดในโปรเจกต์เป็น Private IP ภายใน Lab ไม่ใช่ระบบ Production

## Topology

```mermaid
flowchart TD
    Internet --> ISP["ISP Router (OpenWrt)"]
    ISP --> FGT["FortiGate"]
    FGT --> Core["Core Switch (OpenWrt)"]
    Core --> Access01["Access01 (OpenWrt)"]
    Core --> Access02["Access02 (OpenWrt)"]
    Access01 --> Node1["Node1 - Alpine Linux"]
    Access02 --> Node2["Node2 - Alpine Linux"]
    Access01 --> NAS02["NAS02 - Alpine Linux"]
```

![EVE-NG topology](images/01-topology.png)

## Network Plan

| อุปกรณ์/เครือข่าย | IP หรือ Subnet | Gateway |
|---|---|---|
| FortiGate port1 (WAN) | `10.255.255.2/30` | `10.255.255.1` |
| FortiGate port2 (LAN/Transit) | `192.168.110.254/24` | - |
| FortiGate port3 (Management) | `192.168.10.141/24` | - |
| Server Network | `192.168.56.0/24` | `192.168.56.1` |
| Storage Network | `192.168.20.0/24` | `192.168.20.1` |
| Node1 | `192.168.56.11/24` | `192.168.56.1` |
| Node2 | `192.168.56.12/24` | `192.168.56.1` |
| NAS02 | `192.168.20.11/24` | `192.168.20.1` |

## Lab Summary

| Lab | หัวข้อ | สิ่งที่ได้ฝึก | สถานะ |
|---:|---|---|---|
| 1 | Firewall Policy | สร้าง Policy อนุญาต LAN ออก Internet | เสร็จ |
| 2 | Log & Monitor | ตรวจสอบว่า Traffic ผ่าน Policy ใด | เสร็จ |
| 3 | Address Object & Group | สร้าง Object ของ Node และจัดกลุ่ม | เสร็จ |
| 4 | Service Object | สร้าง Service Group เช่น HTTP, HTTPS, DNS และ ICMP | เสร็จ |
| 5 | Schedule | จำกัดเวลาทำงานของ Policy ด้วย `Office_Hours` | เสร็จ |
| 6 | VIP / DNAT | สร้าง VIP/DNAT และ Port Forwarding ไป NAS02 | เสร็จ |
| 7 | Static Routing | ตรวจสอบ Static Route, Route Lookup และการเข้าถึง Node/NAS | เสร็จ |
| 8 | Policy Order | ทดสอบหลัก First Match โดยสลับลำดับ Allow/Deny | เสร็จ |
| 9 | Logs & Session Table | อ่าน Accept/Deny log, NAT และ Active Session | เสร็จ |
| 10 | Troubleshooting | ไล่ตรวจ IP, Gateway, Route, Policy, Schedule และ Log | เสร็จ |

## Lab 7 — Static Routing

FortiGate มีเส้นทางหลักดังนี้

- Default route `0.0.0.0/0` ไป `10.255.255.1` ทาง `port1`
- Server network `192.168.56.0/24` ไป `192.168.110.1` ทาง `port2`
- Storage network `192.168.20.0/24` ไป `192.168.110.1` ทาง `port2`

![FortiGate static routes](images/02-static-routes.png)

ตรวจสอบ Routing Table บน Core OpenWrt และ Routing Monitor บน FortiGate เพื่อยืนยันว่าแต่ละปลายทางถูกส่งออก Interface ที่ถูกต้อง

![Core routing table](images/03-core-routing-table.png)

![FortiGate routing monitor](images/04-routing-monitor.png)

ผลทดสอบ FortiGate ติดต่อ NAS02 ใน Storage Network ได้สำเร็จ

![FortiGate ping NAS02](images/05-fortigate-ping-nas02.png)

## Lab 8 — Policy Order

สร้าง Policy สำหรับ Node1 สองกฎที่เงื่อนไขเหมือนกัน แต่ Action ต่างกัน:

- `LAB8_ALLOW_NODE1_PING` = ACCEPT
- `LAB8_BLOCK_NODE1_PING` = DENY

![Allow policy configuration](images/06-lab8-allow-policy.png)

จากนั้นย้ายกฎ Block ขึ้นด้านบน เพื่อทดสอบว่า FortiGate อ่าน Policy จากบนลงล่างและหยุดที่กฎแรกที่ตรงเงื่อนไข (First Match)

![Block policy moved to the top](images/07-lab8-block-first.png)

ผลคือ Node1 Ping `8.8.8.8` ไม่ผ่านเมื่อ Block อยู่เหนือ Allow

![Ping blocked by policy order](images/08-lab8-ping-blocked.png)

## Lab 9 — Logs & Session Table

Forward Traffic Log แสดงทั้งเหตุการณ์ Accept และ Deny พร้อมชื่อ Policy ที่ FortiGate เลือกใช้ จึงตรวจสอบสาเหตุของผลลัพธ์ได้ชัดเจน

![Forward traffic logs](images/09-forward-traffic-logs.png)

FortiView Sessions ใช้ดู Connection ที่ยังทำงานอยู่แบบ Real-time รวมถึง Source, Destination, Protocol, Bytes และ Packets

![Active ICMP session](images/10-active-session.png)

## Lab 10 — Troubleshooting

ใช้ลำดับตรวจสอบดังนี้:

1. ตรวจ IP Address และ Interface ของเครื่องต้นทาง
2. Ping Default Gateway
3. Ping FortiGate
4. ตรวจ Route Lookup
5. ตรวจ Firewall Policy และลำดับ Policy
6. ตรวจ Schedule
7. ตรวจ Forward Traffic Log เพื่อยืนยันผล

สาเหตุที่พบคือ Policy `LAN-Internet` ใช้ Schedule `Office_Hours` ซึ่งอยู่ในสถานะ Inactive นอกเวลาที่กำหนด

![Inactive Office Hours schedule](images/11-schedule-inactive-root-cause.png)

หลังเปิด Policy ทดสอบแบบ `always` Node1 สามารถ Ping Internet ได้ และ Log ยืนยันว่า Traffic ถูก Accept

![Troubleshooting test passed](images/12-troubleshooting-success.png)

![Log confirms accepted traffic](images/13-log-confirmation.png)

## Skills Practiced

- ออกแบบและจำลอง Network Topology บน EVE-NG
- ตั้งค่า Interface, Gateway และ Static Route
- สร้าง Firewall Policy, Address Object, Service และ Schedule
- วิเคราะห์ Policy Order แบบ First Match
- อ่าน Forward Traffic Log, NAT และ Session Table
- Troubleshoot แบบแยกตรวจทีละชั้น

## Documents

- [คู่มือฉบับ PDF](docs/FortiGate_EVE-NG_Labs_7-10_Manual_TH.pdf)
- [คู่มือฉบับ Word](docs/FortiGate_EVE-NG_Labs_7-10_Manual_TH.docx)

## Current Status

Lab 1-10 เสร็จแล้ว ครอบคลุม Firewall Policy, Network Objects, Schedule, VIP/DNAT, Static Routing, Policy Order, Logs, Sessions และ Troubleshooting

