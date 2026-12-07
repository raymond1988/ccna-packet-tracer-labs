## Lab: First-Hop Redundancy (HSRP v2) & Single-Area OSPFv2

### Overview
This lab implements gateway redundancy on LAN A using **HSRP v2** (`192.168.10.1/24` virtual gateway) across `R1` (Active, priority `110`) and `R2` (Standby, priority `100`), paired with **OSPFv2 (Area 0)** across `R1`, `R2`, and `R3` for inter-LAN routing.

### Key Design Choices
- **HSRP Preemption:** `standby 10 preempt` on `R1` ensures `R1` reclaims the Active role after link or device recovery.
- **OSPF Passive Interfaces:** LAN-facing interfaces (`Gi0/0` / `Gi0/0/0` on `R1`/`R2`, `Gi0/0/1` on `R3`) are configured with `passive-interface` to suppress outbound OSPF Hellos (`224.0.0.5`) and prevent unauthorized neighbor adjacencies on access segments.
- **Unique Router-IDs:** Each OSPF speaker requires a distinct 32-bit Router-ID (`1.1.1.1`, `2.2.2.2`, `3.3.3.3`) to establish `FULL` adjacencies.

### Troubleshooting Summary
- **Symptom:** End-to-end `ping` between `PC0` and `PC1` failed; `show ip ospf neighbor` on `R3` showed no adjacencies.
- **Root Cause:**
  1. The `R2`–`R3` transit link was not properly matched in OSPF Area 0 on `R3` (and duplicate Router-IDs block adjacency formation).
  2. LAN A (`192.168.10.0/24`) and LAN B were omitted from the `router ospf 1` `network` statements—`passive-interface` suppresses Hellos but does not advertise subnets on its own.
- **Fix:** Corrected the `network` statements on `R1`, `R2`, and `R3` to include both the transit links and the passive LAN subnets in Area 0, and verified unique OSPF Router-IDs.

### Verification
Run on `R1`, `R2`, and `R3`:
- `show standby brief` — verify `R1` Active (`110`) and `R2` Standby (`100`) for `192.168.10.1`.
- `show ip ospf interface brief` — verify transit and passive LAN interfaces are active in Area 0.
- `show ip ospf neighbor` — verify `FULL` neighbor states across all transit links.
- `show ip route ospf` — verify remote LAN prefixes are present in the RIB.
