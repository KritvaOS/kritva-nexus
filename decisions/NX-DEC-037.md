# NX-DEC-037: AXI-3 to AXI-0 bridge and fabric bridge behaviour for memory accesses approved

| Property | Value |
|---|---|
| Label | SELECTED |
| Decided by | The owner's answers of 2026-11-16: "Approved NX-REQ-122" and "Approve all as proposed" for the behaviour of memory accesses through the fabric bridges, relayed to this repository; confirmed by approval of the pull request that adds this record |
| Date | 2026-11-16 |
| Requirements | NX-REQ-122, NX-REQ-123 |
| Task | [KOS-NEXUS-007](../tasks/KOS-NEXUS-007/TASK.md) |
| Evidence | NX-REQ-122 and NX-REQ-123 in [REQUIREMENTS.md](../requirements/REQUIREMENTS.md); sections 6.1 and 7.4 of [INTERCONNECT_SPECIFICATION.md](../architecture/INTERCONNECT_SPECIFICATION.md); [connectivity.yaml](../architecture/maps/connectivity.yaml) |

Context: NX-DEC-036 left the AXI-3 to AXI-0 bridge (NX-REQ-122) PROPOSED and the behaviour of memory accesses through the fabric bridges OPEN (NX-ARCH-OI-041).

Decisions:

1. NX-REQ-122 is SELECTED: an AXI fabric bridge from AXI-3 to AXI-0 lets the DMA controller and the boot window bridge on AXI-3 reach System SRAM on AXI-0, and no other master and no other region use it.
2. NX-REQ-123 (new) is SELECTED and records, for the bridges AXI-0 to AXI-1, AXI-0 to AXI-3 and AXI-3 to AXI-0: INCR bursts up to 16 beats within a 4 KiB boundary with FIXED and WRAP returning SLVERR; the width conversions and the clock crossing inside each bridge; AXI ordering per ID with source bits added to the ID; 8 outstanding reads and 8 outstanding writes per bridge; enforcement of the connectivity matrix before an access is issued, AxPROT passed through and secure resources unreachable; a timeout of 4096 bridge-clock cycles with SLVERR, a recorded event and an error interrupt; and SLVERR for an in-flight access at reset.
3. NX-ARCH-OI-041 is CLOSED.
4. NX-REQ-072 to NX-REQ-075 are unchanged and keep applying to the C910 APB register accesses.
5. The figures are sizing choices. The decision makes no performance, timing or security claim, and no bandwidth, latency or ordering result exists.

Alternatives considered: Approve with a different timeout; approve with longer bursts of up to 256 beats; leave NX-ARCH-OI-041 OPEN (all offered; not chosen). For the AXI-3 to AXI-0 path, attaching the boot window bridge master directly on AXI-0 was mentioned and not chosen.

Rationale: Owner answers as listed. No further rationale was recorded.

Consequences: A change to a selected value needs a new decision record. Any block specification of a fabric bridge follows NX-REQ-123.

## History

| Date | Change |
|---|---|
| 2026-11-16 | Record created with label SELECTED. |
