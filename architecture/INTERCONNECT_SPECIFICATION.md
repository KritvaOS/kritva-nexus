# Kritva Nexus Interconnect Specification

| Property | Value |
|---|---|
| Document ID | KOS-NEXUS-ARCH-002 |
| Repository | `KritvaOS/kritva-nexus` |
| Document Type | Specification |
| Status | DRAFT (NX-ARCH-GAP-001 and NX-ARCH-GAP-004 decided by the owner, sections 3, 4 and 6 SELECTED in NX-DEC-021, NX-DEC-022 and NX-DEC-035; the fabric roles, the master placement and the connectivity matrix of section 7 SELECTED in NX-DEC-036 and NX-DEC-037; the document itself has no approval record) |
| Owner | Dinesh |
| Reviewer / Approver | Dinesh (interim, not independent) |
| Version | 0.4.0-draft |
| Last Updated | 2026-11-13 |
| Authority | INPUT (not AUTHORITATIVE until the owner approves it) |
| Related Tasks / Milestones | KOS-NEXUS-007; NX-M1 |
| Related Documents | [System architecture](SYSTEM_ARCHITECTURE.md); [requirements](../requirements/REQUIREMENTS.md); [decisions](../decisions/DECISIONS.md); [A0 integration draft](A0_INTEGRATION_DRAFT.md) |

## Purpose

This document specifies the application AXI and memory-access architecture of the Nexus SoC. Its first part works on the two open items that belong to KOS-NEXUS-007: the C910 access path to the APB peripherals (NX-ARCH-GAP-001, AC-014) and the DDR4 controller ingress topology and port count (NX-ARCH-GAP-004, AC-016). For each it states the required behaviour, the options and the decision or proposal. It is written for the owner and for the engineers who will write the memory and address-map documents (KOS-NEXUS-008) and the interconnect RTL.

## 1. Status of this part

Section 3 records the owner's decisions for NX-ARCH-GAP-001 (SELECTED: NX-DEC-021 and NX-DEC-022, NX-REQ-067 to NX-REQ-075); that gap is closed with the residual items listed in 3.4. The resolution of NX-ARCH-GAP-004 and the fabric behaviour of section 6 are SELECTED (NX-DEC-035). The fabric roles and widths, the master placement, the Memory Access Crossbar and the connectivity matrix of section 7 are SELECTED (NX-DEC-036), as are the AXI-3 to AXI-0 bridge and the behaviour of memory accesses through the fabric bridges (NX-DEC-037). The owner asked that no item stay OPEN; a PROPOSED item is changed later by change request (4.6). After a decision, the owner's wording is recorded as an NX-DEC record, the requirement is updated with a changelog entry, and this document is corrected. A recommendation from an agent or another AI tool does not make a choice SELECTED. Figures are theoretical interface arithmetic or assumptions, not measured results; no timing, bandwidth or latency result exists.

Section 7 adds the connectivity matrix. The secure fabric is described by the secure address map and the two crossings of KOS-NEXUS-008.

## 2. Inputs and assumptions

| ID | Item | Source | Label |
|---|---|---|---|
| IN-1 | Four application AXI fabrics, AXI-0 (128-bit), AXI-1 (256-bit), AXI-2 (128-bit) and AXI-3 (64-bit), at 400 to 600 MHz. The count is SELECTED (NX-DEC-014); the widths and the frequency range are SELECTED (NX-DEC-036), as sizing choices, not measurements. | NX-REQ-015, NX-DEC-014; NX-REQ-050, NX-DEC-036 | SELECTED |
| IN-2 | Two AXI-to-APB interconnects (APB-0 and APB-1), 32-bit APB, 200 to 250 MHz target. The count is SELECTED (NX-DEC-015); the width and frequency target are SELECTED (NX-DEC-036). | NX-REQ-016, NX-DEC-015; NX-REQ-052, NX-DEC-036 | SELECTED |
| IN-3 | The C910 attaches to AXI-0 with a 128-bit AXI4 interface and 8 outstanding reads and writes; the C910 configuration is not confirmed. | NX-REQ-051, NX-REQ-056; NX-ARCH-OI-001 | PROPOSED |
| IN-4 | A Memory Access Crossbar (MAX) with four fabric ingress ports provides arbitration, QoS, address decode and protection toward memory. | NX-REQ-049, NX-DEC-036 | SELECTED |
| IN-5 | DDR4 is the primary system memory, targeting DDR4-3200 (3200 MT/s per pin). Data width and capacity are set in NX-REQ-076. | NX-REQ-002, NX-DEC-001; NX-REQ-064, NX-REQ-076, NX-DEC-036 | SELECTED |
| IN-6 | The normal camera, ISP and NPU path does not use DDR4 for intermediates. | NX-REQ-047 | PROPOSED |
| IN-7 | Peripheral register windows are at 0x40000000 (APB-0 peripherals) and 0x41000000 (APB-1 control) in architecture/maps/peripheral_windows.yaml. The application address map is held by KOS-NEXUS-008. | NX-REQ-052, NX-REQ-053, NX-REQ-112 | SELECTED |

## 3. C910 to APB path (NX-ARCH-GAP-001, AC-014)

### 3.1 Required behaviour

The path from a C910 load or store to an APB register, and back, carries register traffic only; DMA data does not use it. The specification of the path must define each item below. The items are requirements on the specification, not yet decisions.

| Area | What must be defined |
|---|---|
| Route and conversion | The route, where each conversion happens (width, clock, protocol), the protocol version on each side of every bridge, and whether width conversion and clock-domain crossing are in one bridge or separate blocks |
| Decode and attributes | The address decode that selects APB-0, APB-1 or neither; the access attributes (device, non-cacheable, ordered, non-speculative) |
| Ordering | Ordering across AXI IDs and across APB targets; whether the bridge serialises device accesses or lets independent targets progress |
| Bursts | Supported burst types and lengths, burst splitting, alignment, byte strobes and the behaviour for an unsupported transaction |
| Outstanding traffic | Buffering limits, backpressure, ID handling and how a response is matched to its original AXI transaction after width conversion |
| Responses | Handling of DECERR, SLVERR, downstream errors and malformed or unsupported transactions |
| Timeout | Timeout scope, the response, recovery, and whether a timed-out APB transaction can still complete later; the numerical value is proposed in 6 |
| APB errors | PSLVERR propagation and the behaviour for a target that never asserts PREADY |
| Access control | The trusted address-window decode, the allowed AxPROT attributes, default-deny for any access not explicitly allowed, and that protection is checked before an APB access is issued |
| Reset | The behaviour of in-flight transactions during bridge or peripheral reset and during clock-domain reset release |
| Placement | Where the bridges sit |

### 3.2 Options

| Option | Route | Advantages | Drawbacks |
|---|---|---|---|
| A | C910, AXI-0, an AXI fabric bridge from AXI-0 to AXI-3 (128-bit to 64-bit width conversion and a clock crossing), AXI-3 decode, then the APB-0 and APB-1 bridges as slaves of AXI-3 | Uses AXI-3 for its proposed control role; keeps register traffic out of the AXI-0 data fabric; one decode point for all peripherals | Two hops and a width and clock conversion add latency (not quantified); AXI-3 also carries peripheral and I2S DMA, so register access can contend with it unless QoS separates them |
| B | C910, AXI-0, the APB-0 and APB-1 bridges as direct slaves of AXI-0 | Shortest route for the CPU; no conversion bridge | Peripheral registers sit on the CPU and memory fabric; the bridges' clock and width conversion load AXI-0; other masters needing register access would need a path to AXI-0 |
| C | A separate peripheral or uncached port of the C910 cluster to the bridges | Isolates register traffic from the memory port | Depends on the selected C910 configuration offering such a port; UNVERIFIED and tied to NX-ARCH-OI-001 |

### 3.3 Decided route and behaviour (SELECTED)

The owner chose Option A (NX-DEC-021, NX-REQ-067) and decided the behaviour of the path (NX-DEC-022, NX-REQ-068 to NX-REQ-075). The route stays subject to the C910 configuration check (NX-ARCH-OI-001).

Route: the C910 reaches the APB-0 and APB-1 register windows through AXI-0, one AXI fabric bridge from AXI-0 to AXI-3 that performs the 128-bit to 64-bit width conversion and the clock-domain crossing with AXI4 on both sides, AXI-3 address decode and the two AXI-to-APB interconnects. The bridge is a bridge between the named fabrics, not an AXI4 to AXI3 protocol conversion. Only the C910 uses the path.

| Area | Decision | Requirement |
|---|---|---|
| Responses | An unmapped address returns DECERR, a denied access returns SLVERR and an APB PSLVERR returns SLVERR; each reaches the C910 as a bus error | NX-REQ-068 |
| Timeout | A hung APB target times out and returns SLVERR; the value, recovery and late completion are decided in section 6 (NX-DEC-035) | NX-REQ-069 |
| Masters | C910 only | NX-REQ-070 |
| Bridge structure | One bridge for width conversion and clock crossing, AXI4 both sides | NX-REQ-071 |
| Access control | Trusted address-window policy with default-deny, checked before any APB access, AxPROT attributes set per window, secure resources unreachable, policy not changeable by the application domain. AxPROT alone is not the security boundary | NX-REQ-072 |
| Ordering | Strongly ordered per APB target, one outstanding access per target, independent progress across targets | NX-REQ-073 |
| Bursts | Single-beat only; longer, FIXED and WRAP bursts return SLVERR | NX-REQ-074 |
| Reset | An in-flight access completes with SLVERR at reset; no new access until both sides are out of reset | NX-REQ-075 |

Access attributes are device-type, non-cacheable, ordered and non-speculative; this follows the ordering decision and is not a separate decision. Secure resources are never reachable on this path (NX-REQ-034). The one window related to security is the application-side window of the mailbox (NX-REQ-107, SELECTED): it is an application-domain peripheral window allowed by this policy, not a secure resource, and it gives no route to the secure map (MEMORY_ARCHITECTURE section 5.2).

### 3.4 Residual items

The gap is closed. The residual items were decided in section 6 (NX-DEC-035): the timeout value and recovery (NX-REQ-080, NX-ARCH-OI-033) and the bridge buffering, ID handling and APB version (NX-REQ-081, NX-ARCH-OI-034). The C910 configuration check (NX-ARCH-OI-001) and the address windows are handled with the address-map work (KOS-NEXUS-008).

## 4. DDR4 controller ingress (NX-ARCH-GAP-004, AC-016)

### 4.1 Demand known so far

The A0 draft documents these DDR4 consumers. All figures are the draft's workload arithmetic and do not include burst, arbitration or refresh overhead.

| Consumer | Documented traffic | Source |
|---|---|---|
| Display, three full-screen layers, XRGB8888 | 663.552 MB/s read | A0 draft 5.4 |
| Ethernet, two MACs at 1 Gbps full duplex | 500 MB/s as an upper bound (2 MACs x 2 directions x 125 MB/s); only directions that DMA to or from DDR4 count, descriptor traffic is not included | Derived here from NX-REQ-040 (1000 Mbps per MAC); not an A0 figure |
| Camera RGB888 output, only if sent to DDR4 (optional use) | 49.152 MB/s write | A0 draft 3.8 |
| C910 cluster | Not documented; budget proposed in 4.4 | NX-REQ-077 |
| NPU models, weights and large activations | Not documented; budget proposed in 4.4 | NX-REQ-077; NX-ARCH-OI-010 |
| DMA buffers, recording, other system memory | Not documented; covered by the unallocated headroom in 4.4 | NX-REQ-077; NX-ARCH-OI-011 |

The documented consumers add up to about 1.213 GB/s. The CPU and NPU, which are expected to dominate DDR4 traffic, have no documented bandwidth. Without those inputs the derivation could not be completed from documented requirements, so 4.4 proposes them as budgets and the derivation follows from the proposal.

### 4.2 Capacity

DDR4-3200 gives 6.4 GB/s of theoretical peak per 16 bits of data width. An AXI port gives its width times its clock in each direction.

| DDR4 data width | Theoretical peak | Minimum ingress ports for one direction to carry the whole peak |
|---|---|---|
| x16 | 6.4 GB/s | 1 at 128-bit and 500 MHz (8 GB/s) |
| x32 | 12.8 GB/s | 2 at 128-bit and 500 MHz; 1 at 256-bit and 500 MHz (16 GB/s) |
| x64 | 25.6 GB/s | 4 at 128-bit and 500 MHz; 2 at 256-bit and 500 MHz |

The rule is: ports = ceil(DDR4 peak bandwidth / per-direction bandwidth of one port), taking the worst case of one direction carrying the whole stream. The table values are interface peaks, not sustainable payload bandwidth. Sustained bandwidth is lower because of DDR4 efficiency, refresh, row and bank behaviour, read and write turnaround, burst length, arbitration, AXI overhead and the controller's real clocking, and none of these is assumed here. The table also assumes the port bandwidth is per direction and that the controller can sustain simultaneous read and write traffic at those rates; both are unconfirmed. The known demand of about 1.213 GB/s is below the peak of every width in the table; whether the CPU and NPU demand fits is not known.

### 4.3 Options

| Option | Topology | Advantages | Drawbacks |
|---|---|---|---|
| A | The MAX takes the four fabric ingress ports and presents one port to the DDR4 controller | Simplest; one arbitration point; matches the selected MAX (NX-REQ-049) | One port is limited to its per-direction bandwidth, which is enough only for narrow DDR4 widths or a 256-bit port |
| B | The MAX presents two ports to the controller, split by address interleave or by traffic class | Covers x32 with 128-bit ports and part of x64; keeps the MAX | Interleave or class split and controller support for multiple ports need specification; extra area and complexity |
| C | The fabrics connect directly to a multi-port DDR4 controller with no separate MAX | Fewest hops | Conflicts with the selected MAX (NX-REQ-049) if the MAX is meant to be the sole aggregation point; arbitration, QoS and protection move into the controller IP, which is not selected. A controller with one AXI ingress and internal arbitration is a different topology from a genuinely multi-port controller, and the intended topology must be stated before the options are compared |

### 4.4 Topology and sizing (SELECTED, NX-DEC-035)

The inputs that were missing in 4.1 were proposed here as sizing choices, and the owner approved them as proposed in NX-DEC-035. They are not measurements; a new decision record replaces any of them and the derivation is repeated. The Memory Access Crossbar that feeds the port is SELECTED (NX-REQ-049, NX-DEC-036).

| Input | Value | Requirement |
|---|---|---|
| DDR4 data width | x32 at DDR4-3200: 12.8 GB/s theoretical peak; capacity chosen at board level up to the 64 GiB window | NX-REQ-076 |
| Sustained fraction | 70% of the peak, so 8.96 GB/s sustained | NX-REQ-077 |
| Display | 0.664 GB/s (documented) | NX-REQ-077 |
| Ethernet | 0.500 GB/s (upper bound) | NX-REQ-077 |
| Camera, optional | 0.049 GB/s (documented) | NX-REQ-077 |
| C910 cluster | 2.0 GB/s budget | NX-REQ-077 |
| NPU | 5.0 GB/s budget | NX-REQ-077 |
| Unallocated headroom | 8.96 minus 8.213 = 0.747 GB/s | NX-REQ-077 |

Derivation with the rule of 4.2: ports = ceil(12.8 / 16) = 1, using a 256-bit port at 500 MHz (16 GB/s per direction) and the worst case of one direction carrying the whole peak. The sustained demand of 8.213 GB/s also fits one such port. Topology: Option A, the Memory Access Crossbar takes the four fabric ingress ports and presents one 256-bit AXI4 port to the DDR4 controller (NX-REQ-030). A 128-bit port at 500 MHz (8 GB/s) would not carry the x32 peak and is not proposed.

### 4.5 Arbitration (SELECTED, NX-DEC-035)

The Memory Access Crossbar arbitrates by four QoS classes in priority order: display (real-time, underflow-sensitive), Ethernet DMA, C910, then NPU and other DMA. The lowest class has starvation prevention so that the NPU budget is still served (NX-REQ-078).

### 4.6 Changing this decision

NX-REQ-030 and NX-REQ-076 to NX-REQ-078 are SELECTED (NX-DEC-035), so a change needs a new decision record that edits them and this section. Examples: a x64 interface gives ceil(25.6 / 16) = 2 ports of 256-bit, or one port at a width and clock that carry 25.6 GB/s; a different CPU or NPU budget or sustained fraction is recomputed with the same rule. AC-016 asks for the ports to be derived from documented bandwidth requirements: the derivation above is made from the SELECTED requirements NX-REQ-076 and NX-REQ-077; whether that meets AC-016 is for the owner's review.

## 5. Effect on the gaps

| Gap | Requirement | State after this part |
|---|---|---|
| NX-ARCH-GAP-001 | NX-REQ-027 | CLOSED: route NX-DEC-021, behaviour NX-DEC-022; residual items decided in section 6 (NX-DEC-035) |
| NX-ARCH-GAP-004 | NX-REQ-030 | CLOSED: resolved by the selection in section 4 (NX-DEC-035) |

## 6. Fabric behaviour and bridge details (SELECTED, NX-DEC-035)

These close the open items NX-ARCH-OI-004, NX-ARCH-OI-033 and NX-ARCH-OI-034 (NX-DEC-035).

| Area | Value | Requirement |
|---|---|---|
| Protocol and decode | AXI4 on the four application fabrics and the Memory Access Crossbar; decode by the application address map (held by KOS-NEXUS-008); an unmapped address returns DECERR | NX-REQ-079 |
| QoS | AxQOS carries the four classes of 4.5 | NX-REQ-078, NX-REQ-079 |
| Outstanding transactions | Per-master limits are set in the IP specifications; the interconnect supports at least the C910's 8 reads and 8 writes | NX-REQ-079 |
| C910-to-APB timeout | 1024 bridge-clock cycles; the bridge aborts the access, returns SLVERR, discards a later APB completion, records the event in a status register and raises an error interrupt | NX-REQ-080 |
| Bridge buffering | One outstanding access per APB target, AXI backpressure while a target is busy, the AXI ID returned on the response | NX-REQ-081 |
| APB version | APB4 (PSLVERR, PSTRB, PPROT) on APB-0 and APB-1 | NX-REQ-081 |

The timeout value of 1024 cycles and the other figures are SELECTED (NX-DEC-035); the C910 configuration check (NX-ARCH-OI-001) is handled with the address-map work.

### 6.1 Memory accesses through the fabric bridges (SELECTED, NX-DEC-037)

These values apply to the bridges AXI-0 to AXI-1, AXI-0 to AXI-3 and AXI-3 to AXI-0 (NX-REQ-123, NX-ARCH-OI-041 closed). They are sizing choices, not measurements. NX-REQ-072 to NX-REQ-075 stay as they are for the C910 APB register accesses.

| Area | Value | Requirement |
|---|---|---|
| Bursts | INCR bursts of up to 16 beats, never crossing a 4 KiB boundary; the bridge splits a burst when its width changes; FIXED and WRAP bursts return SLVERR | NX-REQ-123 |
| Width conversion | 128 to 256 bits on AXI-0 to AXI-1; 128 to 64 bits and 64 to 128 bits on the bridges between AXI-0 and AXI-3; byte strobes preserved; the clock crossing is inside each bridge | NX-REQ-123 |
| Ordering | AXI ordering per ID; the bridge adds source bits to the ID so that a response returns to its master; reads and writes are independent; no ordering between different bridges | NX-REQ-123 |
| Outstanding transactions | 8 reads and 8 writes per bridge; AXI backpressure at the limit | NX-REQ-123 |
| Protection | The connectivity matrix of section 7 is enforced before an access is issued, so a master without a listed link receives SLVERR; AxPROT is passed through unchanged; secure resources are unreachable | NX-REQ-123, NX-REQ-120 |
| Timeout | 4096 bridge-clock cycles; the bridge returns SLVERR, discards a late completion, records the event in a status register and raises an error interrupt | NX-REQ-123 |
| Reset | An in-flight access at bridge or target reset completes with SLVERR; no new access is issued until both sides are out of reset | NX-REQ-123 |

## 7. Connectivity matrix (SELECTED, NX-DEC-036)

Source: [maps/connectivity.yaml](maps/connectivity.yaml) (NX-REQ-120, SELECTED in NX-DEC-036). The five tables below are generated from that file and checked by `scripts/check_address_maps.py`. They show which master reaches which region of the application address map. A master has no path to a region that the matrix does not list for it; an access to such a region returns SLVERR and an unmapped address returns DECERR (NX-REQ-104). The matrix is a statement of the intended paths, not a measurement: no bandwidth, latency or ordering result exists, and the checker is structural only. Every row is SELECTED; the AXI-3 to AXI-0 bridge is NX-REQ-122 (NX-DEC-037).

### 7.1 Fabrics

| Fabric | Width (bits) | Role | Label | NX-REQ |
|---|---|---|---|---|
| AXI-0 | 128 | Main system, CPU and memory | SELECTED | 050 |
| AXI-1 | 256 | AI and vision | SELECTED | 050 |
| AXI-2 | 128 | Multimedia and high-speed IO | SELECTED | 050 |
| AXI-3 | 64 | General peripherals, control and DMA | SELECTED | 050 |

### 7.2 Masters

| Master | Fabric | Label | NX-REQ |
|---|---|---|---|
| C910 cluster | AXI-0 | SELECTED | 051 |
| ISP | AXI-1 | SELECTED | 051 |
| NPU | AXI-1 | SELECTED | 051 |
| Camera DMA | AXI-1 | SELECTED | 051 |
| Display compositor | AXI-2 | SELECTED | 051 |
| Ethernet MAC0 | AXI-2 | SELECTED | 051 |
| Ethernet MAC1 | AXI-2 | SELECTED | 051 |
| Storage DMA | AXI-2 | SELECTED | 051 |
| DMA controller | AXI-3 | SELECTED | 093 |
| Boot window bridge | AXI-3 | SELECTED | 113 |

Boot window bridge is the AXI master port that the secure-to-application bridge presents on AXI-3 (NX-REQ-113); it forwards only the boot-window alias and reaches System SRAM only (NX-REQ-109). The camera DMA, ISP, NPU, display, Ethernet and storage masters have no access to the peripheral register space.

### 7.3 Region attachments

| Region | Attached to | Label | NX-REQ |
|---|---|---|---|
| System SRAM | AXI-0 | SELECTED | 120 |
| Camera frame pool | AXI-1 | SELECTED | 120 |
| ISP SRAM | AXI-1 | SELECTED | 120 |
| NPU SRAM | AXI-1 | SELECTED | 120 |
| Peripheral register space | apb | SELECTED | 067 |
| OSPI NOR window | AXI-3 | SELECTED | 120 |
| OSPI PSRAM | AXI-3 | SELECTED | 120 |
| DDR4 | crossbar | SELECTED | 049 |

Attached to a fabric means the region is a slave on that fabric: System SRAM on AXI-0, the OSPI NOR window and the OSPI PSRAM controllers on AXI-3, and the camera frame pool, ISP SRAM and NPU SRAM on AXI-1 (NX-DEC-036). Crossbar means DDR4 is reached only through the Memory Access Crossbar. Apb means the peripheral register space is reached through the AXI-to-APB interconnects, from the C910 through the AXI fabric bridge from AXI-0 to AXI-3 (NX-REQ-067) and from the DMA controller on AXI-3. No region has an undefined attachment.

### 7.4 Fabric bridges

| From | To | Label | NX-REQ |
|---|---|---|---|
| AXI-0 | AXI-1 | SELECTED | 121 |
| AXI-0 | AXI-3 | SELECTED | 067 |
| AXI-3 | AXI-0 | SELECTED | 122 |

A master reaches a region that is attached to another fabric only through a bridge listed here, from the fabric of the master to the fabric of the region. AXI-0 to AXI-1 gives the C910 access to the AXI-1 local memories (NX-REQ-121). AXI-0 to AXI-3 is the C910 route of NX-REQ-067; it also carries the C910 accesses to the OSPI NOR window and the OSPI PSRAM, which sit on AXI-3. AXI-3 to AXI-0 lets the DMA controller and the boot window bridge on AXI-3 reach System SRAM on AXI-0 (NX-REQ-122, NX-DEC-037). The behaviour of NX-REQ-072 to NX-REQ-075 (default deny, ordering, single-beat bursts, reset) is defined for the APB register accesses of the C910 and is not extended to memory accesses; the behaviour of memory accesses through these bridges is in section 6.1 (NX-REQ-123).

### 7.5 Connectivity matrix

| Master | Fabric | System SRAM | Camera frame pool | ISP SRAM | NPU SRAM | Peripheral register space | OSPI NOR window | OSPI PSRAM | DDR4 |
|---|---|---|---|---|---|---|---|---|---|
| C910 cluster | AXI-0 | rw | rw | rw | rw | rw | r | rw | rw |
| ISP | AXI-1 | - | r | rw | - | - | - | - | - |
| NPU | AXI-1 | - | r | r | rw | - | - | - | rw |
| Camera DMA | AXI-1 | - | w | - | - | - | - | - | - |
| Display compositor | AXI-2 | - | - | - | - | - | - | - | r |
| Ethernet MAC0 | AXI-2 | - | - | - | - | - | - | - | rw |
| Ethernet MAC1 | AXI-2 | - | - | - | - | - | - | - | rw |
| Storage DMA | AXI-2 | - | - | - | - | - | - | - | rw |
| DMA controller | AXI-3 | rw | - | - | - | rw | r | rw | rw |
| Boot window bridge | AXI-3 | rw | - | - | - | - | - | - | - |

The cell shows the access that the master has: r for read, w for write, - for no path. The access never exceeds the permissions of the region in application_map.yaml (the OSPI NOR window is read-only, and program and erase go only through the NOR controller registers, NX-REQ-111). The C910 reaches the camera frame pool, the ISP SRAM and the NPU SRAM through the AXI-0 to AXI-1 bridge (NX-REQ-121); no other master crosses a fabric bridge to them. The links of the DMA controller and of the boot window bridge to System SRAM go through the AXI-3 to AXI-0 bridge (NX-REQ-122).
