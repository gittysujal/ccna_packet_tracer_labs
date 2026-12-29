# IPv4 Subnet Mastery Notes (Practical Networking Method)

A fast, binary-free reference guide to IPv4 subnetting based on the **Practical Networking Subnet Mastery** series. Designed for speed and accuracy on the **CCNA 200-301** exam and in our real-world troubleshooting.

---

## 1. The Cheat Sheet Table (`/25` – `/32`)

We only need to memorize **three rows** for the last octet. Every other CIDR (`/1`–`/24`) uses the exact same values shifted into an earlier octet.

| Row | /25 | /26 | /27 | /28 | /29 | /30 | /31 | /32 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Group Size** | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| **Subnet Mask** | .128 | .192 | .224 | .240 | .248 | .252 | .254 | .255 |
| **Usable Hosts** | 126 | 62 | 30 | 14 | 6 | 2 | 0* | 0* |

> **Quick Check:** `Group Size + Subnet Mask = 256` in every column (except `/32` = 1 + 255 = 256).
>
> **How we build the Subnet Mask row:** Start at `128`, and keep adding the next Group Size from left to right (`128 + 64 = 192`, `192 + 32 = 224`, etc.).
>
> *\*Note: `/31` is usable for point-to-point links (RFC 3021), and `/32` represents a single host route.*

### Multi-Octet Shorthand Reference
We subtract `8` for the 3rd octet, or `16` for the 2nd octet:

| Group Size | 4th Octet (Last) | 3rd Octet | 2nd Octet |
| :---: | :---: | :---: | :---: |
| 128 | `/25` | `/17` | `/9` |
| 64 | `/26` | `/18` | `/10` |
| 32 | `/27` | `/19` | `/11` |
| 16 | `/28` | `/20` | `/12` |
| 8 | `/29` | `/21` | `/13` |
| 4 | `/30` | `/22` | `/14` |
| 2 | `/31` | `/23` | `/15` |
| 1 | `/32` | `/24` | `/16` |

---

## 2. The 7-Attribute Workflow

Given any IP address and CIDR (e.g., `192.168.10.75/26`), we solve the **7 attributes** in this exact order:

1. **Network ID:** Start at `0` in the interesting octet and count up by the **Group Size** until we find the block containing our IP.
2. **Next Network:** `Network ID + Group Size` (in the interesting octet).
3. **Broadcast IP:** `Next Network - 1` (the very last address before the next block).
4. **First Usable Host:** `Network ID + 1`.
5. **Last Usable Host:** `Broadcast IP - 1`.
6. **Total IPs (Group Size):** From the Cheat Sheet row.
7. **Usable Hosts:** `Group Size - 2` (subtract Network ID and Broadcast IP).

### Worked Example: `192.168.10.75/26`
- **Interesting octet:** 4th octet (since `/26` is between `/25` and `/32`).
- **Group Size:** `64` | **Subnet Mask:** `255.255.255.192`.
- **Blocks in 4th octet:** `0`, `64`, `128`, `192` → `75` sits in the `64` block.

| Attribute | Value |
| :--- | :--- |
| **Network ID** | `192.168.10.64` |
| **First Usable Host** | `192.168.10.65` |
| **Last Usable Host** | `192.168.10.126` |
| **Broadcast IP** | `192.168.10.127` |
| **Next Network** | `192.168.10.128` |
| **Total IPs** | `64` |
| **Usable Hosts** | `62` |

---

## 3. 2nd- and 3rd-Octet Rules (The Odometer Rule)

When the CIDR is `/24` or smaller, the **interesting octet** moves left:
- **`/25` – `/32`:** 4th octet changes
- **`/17` – `/24`:** 3rd octet changes (4th octet behaves like an odometer)
- **`/9` – `/16`:** 2nd octet changes (3rd and 4th octets behave like an odometer)

### Odometer Mechanics
When we calculate **Network ID**, **First Usable**, **Last Usable**, and **Broadcast**, all octets to the right of the interesting octet roll between `0` and `255`:

- **Network ID:** `0` in all octets to the right.
- **First Usable:** `Network ID + 1` in the **4th octet** (e.g., `.0.1`, *not* `.1.0`).
- **Next Network:** Increment the **interesting octet** by the Group Size; reset octets to the right to `0`.
- **Broadcast IP:** Subtract `1` from Next Network → interesting octet drops by `1`, and all octets to the right roll back to `255`.
- **Last Usable:** `Broadcast IP - 1` in the **4th octet** (e.g., `.254`, *not* `.255`).

### Worked Example: `10.45.100.12/20`
- `/20` = 3rd octet (`20 + 8 = 28` → matches `/28` → **Group Size = 16**, Mask = `255.255.240.0`).
- Blocks of 16 in 3rd octet: `0, 16, 32, 48, 64, 80, 96, 112...` → `100` falls in `96`.

| Attribute | Value |
| :--- | :--- |
| **Network ID** | `10.45.96.0` |
| **First Usable Host** | `10.45.96.1` |
| **Last Usable Host** | `10.45.111.254` |
| **Broadcast IP** | `10.45.111.255` |
| **Next Network** | `10.45.112.0` |

---

## 4. Hosts ↔ CIDR Conversion & VLSM

### Converting Required Hosts → CIDR
To find the smallest subnet that fits a required number of usable hosts:
1. Remember we need `Required Hosts + 2` total IPs (for Network ID and Broadcast).
2. Double from right to left starting at `1` (`1, 2, 4, 8, 16, 32, 64, 128, 256...`) until the number is **≥ (Required Hosts + 2)**.
3. Count how many host bits we needed (steps taken from `1`), then **subtract from `32`**:
   `CIDR = 32 - Host Bits`

| Needed Usable Hosts | +2 (Total Needed) | Next Power of 2 (Group Size) | Host Bits | CIDR |
| :---: | :---: | :---: | :---: | :---: |
| 10 | 12 | 16 | 4 | `/28` (`32 - 4`) |
| 25 | 27 | 32 | 5 | `/27` (`32 - 5`) |
| 50 | 52 | 64 | 6 | `/26` (`32 - 6`) |
| 100 | 102 | 128 | 7 | `/25` (`32 - 7`) |
| 500 | 502 | 512 | 9 | `/23` (`32 - 9`) |

### VLSM (Variable Length Subnet Masking) Workflow
1. **Sort requirements largest to smallest** (so we don't fragment larger blocks by allocating small subnets first).
2. Start at the base network address.
3. Allocate the largest subnet first using the **Hosts → CIDR** conversion above.
4. Set the **Next Network** as the starting point for the next requirement.
5. Repeat until we have assigned all subnets.

---

## 5. Splitting Networks (Subnetting by Number of Subnets)

Each **borrowed bit** (increasing the CIDR by `+1`) **doubles the number of subnets** and cuts each subnet's size in half.

| Borrowed Bits | Total Subnets Created | CIDR Increase |
| :---: | :---: | :---: |
| 0 | 1 | `+0` |
| 1 | 2 | `+1` |
| 2 | 4 | `+2` |
| 3 | 8 | `+3` |
| 4 | 16 | `+4` |
| 5 | 32 | `+5` |

### Quick Example: Split `192.168.1.0/24` into 4 equal subnets
- We need `4` subnets → borrow **2 bits** (`2² = 4`).
- New CIDR: `/24 + 2 = /26` (Group Size = `64`).
- Resulting subnets:
  1. `192.168.1.0/26` (`.1` – `.62`, Broadcast `.63`)
  2. `192.168.1.64/26` (`.65` – `.126`, Broadcast `.127`)
  3. `192.168.1.128/26` (`.129` – `.190`, Broadcast `.191`)
  4. `192.168.1.192/26` (`.193` – `.254`, Broadcast `.255`)

---

## 6. Common Pitfalls to Watch

- **Confusing the Subnet Mask with a Host IP:** `255.255.255.192` defines the network boundary—we should not assign it as a device IP or gateway.
- **The Odometer Decrement Slip (`.110.254` vs. `.111.254`):** When finding the **Broadcast IP** from a Next Network like `10.45.112.0`, we subtract `1` from the 3rd octet *once* (`112 → 111`) to get `10.45.111.255`. For **Last Usable**, we only subtract `1` from the **4th octet** (`10.45.111.254`)—we should **not** accidentally drop the 3rd octet again to `.110.254`.
- **Forgetting `+2` for Hosts:** A request for `30` usable hosts fits in `/27` (32 total, 30 usable). A request for `32` usable hosts does **not** fit in `/27`—it needs `/26` (64 total, 62 usable).
- **Wrong First Usable in Multi-Octet Subnets:** For `10.45.96.0/20`, the first usable host is `10.45.96.1`, **not** `10.45.97.0`.
- **Checking the Wrong Octet:** We should verify which octet the CIDR actually lands in before counting by the Group Size (`/25–/32` = 4th, `/17–/24` = 3rd, `/9–/16` = 2nd).
