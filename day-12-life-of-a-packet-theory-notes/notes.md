# Day 12: Life of a Packet (Theory & Observation)

**Focus:** Tracking how Layer 2 (MAC) and Layer 3 (IP) headers behave as a packet travels across networks, plus how ARP resolves the next hop.

## Key Takeaways

* **Layer 3 (IP Addresses) Stay the Same End-to-End**
  * The **Source IP** (sender) and **Destination IP** (final target) do not change as the packet crosses routers *(assuming no NAT)*.
* **Layer 2 (MAC Addresses) Change at Every Hop**
  * Each router strips the incoming Layer 2 frame header and builds a new one for the next link.
  * **Source MAC** becomes the router's outgoing interface MAC.
  * **Destination MAC** becomes the next-hop device's MAC (the next router or the final destination host).
* **ARP Behavior (Local vs. Remote Destination)**
  * **Same network:** Host sends an ARP request for the **destination host's IP**.
  * **Different network:** Host sends an ARP request for its **default gateway's IP** (the local router interface) while keeping the final host's IP in the Layer 3 Destination IP field.

## Quick Packet Flow Summary (PC-A → R1 → PC-B)

| Hop / Link | Source IP | Destination IP | Source MAC | Destination MAC |
| :--- | :--- | :--- | :--- | :--- |
| **PC-A → R1** | PC-A | PC-B | PC-A | R1 (local interface) |
| **R1 → PC-B** | PC-A | PC-B | R1 (outgoing interface) | PC-B |

*Note: Observed using Cisco Packet Tracer Simulation Mode — no `.pkt` lab file saved for this theory day.*
